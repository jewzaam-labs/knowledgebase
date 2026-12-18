# Python Web Frameworks: Runtime Behaviors

Quirks and gotchas for Python web frameworks in dev and production environments.

## FastAPI/uvicorn HTTPS with Self-Signed Certificates

When a FastAPI backend runs `make dev` with uvicorn TLS options (`--ssl-certfile`, `--ssl-keyfile`), the dev server runs HTTPS with self-signed certificates.

**Cross-origin implications**: Browser clients must manually accept the self-signed certificate before API calls from a frontend running on HTTP will work. The browser blocks mixed content (HTTPS→HTTP is allowed, HTTP→HTTPS with untrusted cert is not) and shows ERR_CERT_AUTHORITY_INVALID until the user navigates to the HTTPS endpoint directly and accepts the security warning.

**curl clients**: need the `-k` / `--insecure` flag to skip certificate validation.

**Provenance**: observed in a local Nexus development environment (FastAPI backend on `https://localhost:8000`, React frontend on `http://localhost:5173`).

This is dev-environment behavior only. Production deployments use proper certificates via ingress/route TLS termination at the platform layer (Kubernetes Ingress, OpenShift Route), not uvicorn's `--ssl-*` flags.

## uvicorn Behind a Reverse Proxy: Client Address and Scheme

uvicorn enables `proxy_headers` by default but trusts `X-Forwarded-For` / `X-Forwarded-Proto` only from the addresses in `forwarded_allow_ips`. When that option is not passed it comes from the `FORWARDED_ALLOW_IPS` environment variable, and without the variable it is `127.0.0.1,::1` (read in `uvicorn/config.py`, uvicorn 0.54.0).

Behind a Kubernetes ingress (the proxy is another pod, not loopback) the headers are therefore ignored unless the variable or option is set:

- `request.client.host` (Starlette/FastAPI) is the ingress pod's address for every request. Anything keyed on it (rate limits, login throttles, audit lines) sees all clients as one. A per-client lockout becomes a lockout for everybody.
- `request.url.scheme` is `http` even when the ingress terminates TLS, so logic such as `secure=request.url.scheme == "https"` on a cookie silently drops the `Secure` flag.

Setting `FORWARDED_ALLOW_IPS` to the ingress pod network (or `--forwarded-allow-ips` on the command line, or the `forwarded_allow_ips` argument of `uvicorn.run`) restores both. `*` trusts every peer and is only safe when nothing but the proxy can reach the port.

**Provenance**: found while reviewing a Starlette admin service deployed behind Traefik on k3s; the default was read from the installed uvicorn source.

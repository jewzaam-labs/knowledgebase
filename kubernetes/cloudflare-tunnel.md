# Cloudflare Tunnel (remotely managed)

Sources: [create a remote tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/), [DNS routing to a tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/dns/).

- A remotely managed tunnel is created in the dashboard under Networking > Tunnels. The install command shown there contains the tunnel token. In Kubernetes the connector (`cloudflared`) can run with `TUNNEL_TOKEN` set instead of running that command.
- Published application routes are added on the tunnel's Routes tab, each with a Service URL.
- Cloudflare's DNS doc says traffic reaches a tunnel through a proxied CNAME `<name>` -> `<tunnel UUID>.cfargotunnel.com`. The docs do not state whether adding a route creates that CNAME automatically.
- The `cloudflared` image runs as UID 65532.
- With `--metrics` enabled, `/ready` returns 200 only while the tunnel can serve traffic, which makes it usable as a readiness probe.

## Universal SSL covers one subdomain level

Verified 2026-12-27 against [Universal SSL limitations](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/): on a full-setup zone the free Universal certificate covers "the root domain and first-level subdomains". `sky-stage.example.dev` is covered; `sky.stage.example.dev` is not and serves no valid certificate. Fix: Advanced Certificate Manager (Total TLS or an ordered advanced certificate) or an uploaded custom certificate with the names as SANs. On a CNAME-setup zone each subdomain at any depth gets its own Universal certificate. Naming rule that avoids the cost: use a hyphen, not a dot, for the environment.

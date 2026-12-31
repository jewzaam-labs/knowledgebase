# OpenShell Sandbox Internals

Verified: 2026-08-17  
Provenance: <https://github.com/jewzaam/openshell-sandbox>, <https://github.com/NVIDIA/OpenShell>

OpenShell is a sandboxing tool that wraps container runtimes (podman, docker) with network and filesystem policies. Used for running untrusted code (e.g., Claude Code auto mode) with L4/L7 network filtering and Landlock filesystem restrictions.

## Network Topology

A sandbox has exactly one network interface — a veth at `10.200.0.2/24` — and exactly one route, `default via 10.200.0.1`. It cannot reach a podman bridge network (e.g. `172.30.0.0/24`) directly; such an attempt is refused by the host, not by whatever is listening on the far end. The only egress path is OpenShell's proxy on the gateway address (`10.200.0.1`, see Proxy Architecture below). Anything else must be named in policy and reached through that proxy.

Rootless podman puts that gateway address further out of reach for a container started with `--network host` — see [podman-rootless-networking.md](podman-rootless-networking.md#--network-host-cannot-reach-the-rootless-netns-gateway).

## Proxy Architecture

All sandbox traffic routes through an HTTP/1.1 CONNECT proxy at a host-side veth IP (e.g., `10.200.0.1:3128`). The network namespace forces all traffic through the proxy regardless of environment variables. Setting `no_proxy` has no effect — the namespace-level routing supersedes it.

OpenShell injects `ALL_PROXY=http://10.200.0.1:3128` plus lowercase `http_proxy`, `https_proxy`, `no_proxy` into sandbox processes. `ALL_PROXY` takes precedence over user-set `HTTP_PROXY`/`HTTPS_PROXY` in curl and many HTTP clients. To use a custom proxy, must unset `ALL_PROXY`/`all_proxy` and override the lowercase variants.

Pointing `https_proxy` at a dead port causes curl to fail against that port, confirming the override is honoured and that the injected `ALL_PROXY` does not win once unset. Unsetting every proxy variable instead produces `Could not resolve host` — the sandbox has no resolver of its own; DNS is performed by the proxy. An attempt to bypass the proxy by unsetting the variables therefore looks like a hard block when it is actually loss of name resolution.

The proxy is HTTP/1.1 only. gRPC (HTTP/2) cannot traverse it. Attempting to use gRPC endpoints (e.g., OTLP on port 4317) will fail silently or with protocol errors.

### Policy Protocol Field

Omitting the `protocol` field in policy endpoints gives L4-only mode (no HTTP inspection), but traffic still routes through the proxy. This is not a bypass — it only disables application-layer filtering. gRPC still fails because the proxy itself is HTTP/1.1.

**Workaround**: Use HTTP equivalents for gRPC services when possible. Example: OpenTelemetry OTLP supports both gRPC (port 4317) and HTTP (port 4318). Use the HTTP endpoint inside OpenShell sandboxes.

An endpoint declared without `protocol:` permits absolute-URI GET but refuses CONNECT: the same host:port returns `400` from the upstream service for a plain proxy-form GET (visible past L4) and `403` from OpenShell for CONNECT. Adding `protocol: rest` and `enforcement: enforce` makes CONNECT succeed.

CONNECT is not restricted to port 443 — CONNECT to a permitted host on port 80 and on port 4318 both succeeded, so a non-443 port is not itself a reason for a CONNECT rejection.

### Proxy Chaining

Tested from an attempt to obtain broader outbound HTTPS by running an HTTP proxy outside the sandbox and chaining OpenShell's proxy to it — the attempt failed, and the failure modes are informative:

- **Nested CONNECT is categorically blocked.** Given a policy that permits host:port of a second HTTP proxy, a client can establish a CONNECT tunnel to that proxy through OpenShell's proxy. Sending a further `CONNECT <target>:443` inside that tunnel gets the tunnel torn down with no response — for an inner target the policy allows (`api.anthropic.com:443`) exactly as for one it does not (`example.com:443`). This is a categorical limit on nested CONNECT, not policy enforcement on the inner request. Consequence: proxy chaining cannot carry HTTPS out of a sandbox, no matter what the policy says.

- **Absolute-URI GET inside that same tunnel is NOT blocked, and reaches unlisted hosts.** Through a tunnel to a permitted proxy, `GET http://example.com/ HTTP/1.1` returned `200` from a sandbox whose policy never named `example.com`. `GET http://deb.debian.org/debian/` (a permitted host) also returned `200`. OpenShell blocks nested CONNECT but forwards nested absolute-URI requests without applying policy to the inner target — permitting a single endpoint that happens to be an HTTP proxy is therefore a much wider grant than it appears, yielding arbitrary cleartext egress. In practice the exposure is limited by how little of the web is cleartext (one measured research corpus: 18 of 5,423 URLs were `http://`), not by the policy.

- **curl `--preproxy` does not chain HTTP to HTTP.** With `--preproxy http://<openshell-proxy> --proxy http://<second-proxy>`, curl sends `CONNECT <final-target>:443` to the preproxy and never contacts the second proxy at all; a request to a policy-permitted final target succeeded, proving the second proxy was bypassed rather than chained. `--preproxy` is a SOCKS-first mechanism. Chaining two HTTP proxies requires an external relay (for example socat's `PROXY:` address type), which does establish the tunnel correctly — the nested-CONNECT limit above is what defeats it afterwards.

### Denied vs Unreachable Host

A policy-denied host and a policy-allowed-but-dead host fail differently, and the difference is diagnostic. The L7 CONNECT proxy returns `403` immediately when a host is not in the policy. When the host IS in the policy but the upstream service is unreachable, the proxy instead returns `502 Bad Gateway` after a delay, or never answers at all. Observed both from the same endpoint at different times: an allowed collector address whose service was down produced `502` on one attempt and a total stall on another. A health check that maps both `403` and "no response" to a single "blocked" state cannot distinguish a policy problem from an outage, and will misreport a dead service on a permitted host as a policy failure.

`curl --connect-timeout` does not bound a request through the proxy — it only bounds the TCP connect to the proxy itself, which always succeeds immediately. If the proxy then stalls on an unreachable upstream, curl waits indefinitely. Measured: a request with `--connect-timeout 3` and no `--max-time` ran past 90 seconds with no response. Always set `--max-time` for reachability probes.

### Fetch Service for Hosts Outside Policy

A network policy can include an entry named `fetch-service` pointing at `172.30.0.21:8090`. It is opt-in: the operator turns it on from the host mid-session, so a policy read earlier in a session can be stale — re-read `/sandbox/source/openshell-policy.yaml` before concluding it is absent.

`GET http://172.30.0.21:8090/` returns the literal usage string `use /fetch?url=<encoded-url>`. `GET http://172.30.0.21:8090/fetch?url=<percent-encoded-url>` returns the raw page bytes — full HTML, not converted to markdown; a docs page came back at ~3 MB and needed local tag-stripping to be readable.

It exists for reaching hosts that are NOT in the network policy. The normal WebFetch path goes through the egress proxy, which answers `proxy refused the connection` for any host outside the policy — no retry or mirror changes that. The fetch service is the sanctioned way around it: it served `platform.openai.com` docs in a sandbox whose policy listed only Anthropic API hosts, an OTEL collector, package registries, and search engines. See [Policy Granularity](#policy-granularity) above for why it cannot substitute for a TLS-impersonating client.

## Network Policy Validation

The `host` field in network policy rejects:

- `"**"` — "host wildcard matches all hosts"
- TLD wildcards like `"*.com"` — "TLD wildcard not allowed; use subdomain wildcards like `*.example.com`"

Only subdomain-scoped wildcards (`*.example.com`) are accepted. No mechanism for open web egress exists in current OpenShell.

`openshell policy set` returns exit 0 immediately. Validation happens asynchronously. A policy can fail L7 validation after the command returns successfully. Check status via `openshell policy list <name>` — look for `Failed`/`Loaded`/`Effective` in the status column. Failed policies do not replace the previous effective policy.

### Policy Granularity

Network policy operates at host+port level only. No URL path filtering, no HTTP verb filtering. The L7 CONNECT proxy establishes a TLS tunnel; once up, it cannot inspect HTTP methods or paths inside the tunnel. The `access` field values (`read-only`, `full`) are OpenShell's own access tier concept, not HTTP GET vs POST filtering.

Because the CONNECT tunnel is opaque at the TLS layer, client-side TLS fingerprint impersonation (e.g. a Chrome-impersonating HTTP client) survives the tunnel intact — the proxy cannot see or alter the client hello. Practical consequence, observed running [claude-skill-cited-research](https://github.com/jewzaam/claude-skill-cited-research) inside an [openshell-sandbox](https://github.com/jewzaam/openshell-sandbox) container: a search library that impersonates a browser's TLS handshake to avoid anti-bot challenges keeps working through an OpenShell CONNECT proxy that allowlists the target hosts. It cannot be routed instead through the sandbox's host-side fetch service, since that issues plain GETs on the caller's behalf and would substitute its own (non-impersonated) TLS fingerprint, reintroducing the anti-bot challenge.

## Control-Plane Ports Are Blocked Unconditionally

Five ports are refused for every sandbox regardless of policy, `allowed_ips`, address range, or hostname:

```rust
// crates/openshell-supervisor-network/src/proxy.rs
const BLOCKED_CONTROL_PLANE_PORTS: &[u16] = &[
    2379,  // etcd client
    2380,  // etcd peer
    6443,  // Kubernetes API server
    10250, // kubelet API
    10255, // kubelet read-only
];
```

The check runs in all three destination-validation paths — `validate_allowed_ips_for_resolved_addrs`, `validate_declared_endpoint_resolved_addrs`, and `resolve_and_check_trusted_gateway` — so none of these reaches a Kubernetes API server:

- an endpoint naming the IP literal, with or without `allowed_ips`
- an endpoint naming a hostname that resolves to it, including a tailnet name
- `host.containers.internal:6443`, despite that alias otherwise bypassing the SSRF tiers

It arrived in `834f8aa1` (2026-03-23, "security hardening batch 1", SEC-005) as *"defense-in-depth for the allowed_ips feature"* — the stated concern being that a broad CIDR such as `10.0.0.0/8` would unintentionally expose control-plane services. A later commit (`f1fc87e1`, #1560) added a trust tier that does relax RFC1918 for operator-declared hostnames, and deliberately preserved the port block.

There is no configuration knob, and adding one is the wrong shape: OpenShell is deployed with the gateway and sandboxes inside a Kubernetes cluster, where the party authoring the sandbox policy is frequently the party the cluster is being protected from. A policy-level opt-in would be written by exactly the wrong actor. Reachability, not authorization, is the grant being withheld — a sandbox that can reach the API server presents whatever credential it can find, including an in-cluster pod's projected ServiceAccount token, so read-only RBAC on an intended identity does not bound the exposure.

### Consequence for cluster access from a sandbox

`kubectl` against a standard cluster cannot work from inside a sandbox. It fails at the proxy before TLS, so the error is a bare `Unable to connect to the server: Forbidden` with no Kubernetes `Status` body.

A host-side TCP forwarder on an unblocked port defeats the block (the port is checked, the destination is not), but only in the podman-on-a-host deployment where such a host exists — and it is a *wider* hole than it appears, because `host.containers.internal` cannot be port-filtered by policy, so the forwarder becomes reachable from every sandbox on that host regardless of each one's policy.

### Denial envelopes distinguish the two rejections

Both return `403`, and the JSON body says which layer refused:

```json
{"error":"policy_denied","detail":"GET 10.0.0.5:9000/health not permitted by policy"}
{"error":"ssrf_denied","detail":"GET 10.0.0.5:6443 blocked: allowed_ips check failed"}
```

`policy_denied` means no endpoint matched. `ssrf_denied` means an endpoint matched and destination validation refused the address or port. An endpoint whose `host` is an IP literal gets that address implicitly allowlisted (`implicit_allowed_ips_for_ip_host`), which is why a blocked control-plane port on a declared IP reports an `allowed_ips` failure despite no `allowed_ips` appearing in the policy.

## Exec Session Stability

`sandbox exec` TTY sessions drop during idle periods. `--timeout 0` is the default (no timeout), so it is not an exec-level timeout. The gRPC stream between CLI and gateway/supervisor is suspected of being reaped. No keepalive configuration is exposed. Workaround: background process writing ENQ byte to stdout every 30s.

### Exec stdin is buffered until EOF

`sandbox exec` does not stream stdin to the remote command. It reads stdin to EOF and only then launches the command. Measured with `{ printf a; sleep 2; printf b; } | openshell sandbox exec --name <sb> -- cat`: both bytes arrived together after the 2 second sleep, 1.2 ms apart. A plain `printf 'hi\n' | ... -- cat` returns output normally, so the command does run and its output does come back — the difference is timing, not capability.

The documented 4 MiB stdin ceiling (`stdin payload exceeds 4194304 byte limit`) is consistent with this buffering — a buffer size, not a cap layered on a live stream.

Consequence: any request/response protocol carried over the exec stream deadlocks, because neither side can proceed until the other finishes writing. rsync over exec is the concrete case — a wrapper that discards rsync's hostname argument and runs `openshell sandbox exec --name <sb> -- "$@"` hangs in both directions. Push writes the file list and changed bytes to stdin; pull's local receiver keeps its stdin open for checksums; exec launches nothing until EOF. `rsync -avn` produced no output within a 15 second timeout.

Bulk file movement belongs on `openshell sandbox upload` and `openshell sandbox download`, which take a path and a destination and manage the transfer themselves. Exec suits one-shot commands whose stdin is small: `find`, `tar`, `mkdir`, `rm`, `test`, `bash -c`.

Only stdin buffering has been measured. Nothing is established about stdout streaming itself; the delayed output above is explained by the remote `cat` receiving nothing until EOF, not by output buffering.

## Network Policy Discovery

No container-side policy file exists in a current sandbox at `/etc/openshell/policy.yaml` — that path does not exist; `/etc/openshell/` contains only `auth/` and `tls/` subdirectories. A session cannot read its own effective policy from inside the container unless something outside places a copy there (e.g., `/sandbox/source/openshell-policy.yaml`, uploaded from the host per the project's own `CLAUDE.md`). The host can still inject **additional** policy entries beyond any uploaded copy — the proxy enforces the union — so an uploaded policy file should not be trusted as exhaustive; verify access empirically.

Structure: YAML with `network_policies:` mapping named policies to `{endpoints, binaries}` pairs. Each endpoint has `host`, `port`, and optional L7 fields (`protocol`, `enforcement`, `access`, `rules`).

## CLIs That Resolve Their Schema Remotely

A CLI that fetches its command schema at runtime is unusable when that host is outside the policy, and the breakage is not limited to real API calls — help and schema subcommands fail identically, so there is no offline way to check what a command even accepts.

The `gws` Google Workspace CLI fetches `https://www.googleapis.com/discovery/v1/apis/<service>/<version>/rest` on every service invocation. Without `googleapis.com` in the policy:

```text
$ gws tasks tasks list --params '{"tasklist":"@default"}'
error[discovery]: error sending request for url (https://www.googleapis.com/discovery/v1/apis/tasks/v1/rest): client error (Connect): tunnel error: unsuccessful
```

`gws tasks --help` and `gws schema tasks.tasks.list` fail the same way. Only the static top-level `gws --help` and `gws auth status` (cached token, no discovery) still work. Service notes: <https://github.com/jewzaam/gws-cli-notes>.

## Host Access from Containers

`host.containers.internal` resolves to `169.254.1.2` inside podman containers. This is the standard hostname for reaching the host machine from a container. However, it is NOT directly reachable from inside the sandbox — all traffic is forced through the L7 proxy at `10.200.0.1:3128`. Connections to `host.containers.internal:<port>` only succeed if the proxy allows them per policy.

Example:

```bash
# Inside sandbox, send OTLP to host collector
# Requires network policy with { host: "host.containers.internal", ports: [4318] }
export OTEL_EXPORTER_OTLP_ENDPOINT=http://host.containers.internal:4318
```

### Accessing the OTEL Stack

When the host runs an OTEL collector + Loki stack (e.g., [claude-otel-stack](https://github.com/jewzaam/claude-otel-stack)):

| Service | Endpoint | Access |
|---------|----------|--------|
| OTEL collector | `host.containers.internal:4318` | HTTP OTLP ingest |
| Loki | `host.containers.internal:3100` | Query API (GET only) |
| Grafana | `host.containers.internal:3000` | Blocked by policy |

**L7 enforcement quirk**: POST to Loki's `/loki/api/v1/query_range` is denied with `"POST /loki/api/v1/query_range not permitted by policy"`. Use GET with `--data-urlencode` parameters instead:

```bash
curl -s -G 'http://host.containers.internal:3100/loki/api/v1/query_range' \
  --data-urlencode 'query={service_name="claude-code"} | event_name="api_request"' \
  --data-urlencode "start=$START_NS" \
  --data-urlencode "end=$NOW_NS" \
  --data-urlencode 'limit=5000'
```

**Query range limit**: Loki enforces a 30-day max range (`query length: ... limit: 30d1h`). Compute start/end as nanosecond-epoch timestamps within that window:

```bash
NOW_NS=$(python3 -c "import time; print(int(time.time() * 1e9))")
START_NS=$(python3 -c "import time; print(int((time.time() - 30*24*3600) * 1e9))")
```

Structured metadata fields (e.g., `event_name`, `session_id`, `cost_usd`, `model`, `query_source`) work as filter targets in LogQL from inside the sandbox, consistent with the [otel-native-telemetry](https://github.com/jewzaam/knowledgebase/blob/main/claude-code/otel-native-telemetry.md) documentation.

### Tailscale MagicDNS Resolution

A `<name>.<tailnet>.ts.net` host in the network policy resolves and works from inside a sandbox, because name resolution happens host-side at the L7 proxy and the host is on the tailnet — no Tailscale `100.x` address is needed inside the sandbox. Verified against a tailnet-exposed OTLP collector: with the host in policy the endpoint answered `405 Method Not Allowed` to a GET (correct for an OTLP HTTP receiver), and the same tailnet host when absent from the policy answered `403`.

## Container Identification

OpenShell sandbox containers use labels for identification:

- `openshell.ai/sandbox-name` — user-facing sandbox name
- `openshell.ai/sandbox-id` — UUID assigned by OpenShell

Container names follow the pattern `openshell-default--<sandbox-name>-<sandbox-uuid>` but should not be hardcoded. Use label-based lookup via `podman ps -a --format json | jq` filtering on the `openshell.ai/sandbox-name` label.

Gateway 0.1.13 rejects sandbox names longer than 19 characters: `Client specified an invalid argument: name exceeds maximum length (25 > 19)` (seen 2026-12-31 creating `dar-streamtest-1798745843`). The openshell-sandbox project avoids it by never deriving the name: it mints `sb-<12 random hex>` (15 characters) from `/dev/urandom` and keeps the user-facing name in its own manifest. Its code comment calls 19 "OpenShell's DNS label limit"; the allowed charset (presumably lowercase DNS-label characters) is unverified.

## Package Installation via apt

`apt-get install` cannot succeed inside a sandbox: there is no `sudo`, `/usr` is `read_only` in the filesystem policy, and `/var` appears in neither the read-only nor read-write lists, so `/var/lib/apt`, `/var/cache`, and `/var/lib/dpkg/status` are all inaccessible.

Discovery and extraction still work, by redirecting all of apt's state directories to a writable path. Verified sequence, given a policy allowing `deb.debian.org` on 80 and 443:

```bash
mkdir -p /tmp/apt/lists/partial /tmp/apt/cache/archives/partial
A="-o Dir::State=/tmp/apt -o Dir::State::Lists=/tmp/apt/lists
   -o Dir::Cache=/tmp/apt/cache -o Dir::State::status=/tmp/apt/status
   -o Debug::NoLocking=1"
apt-get $A update            # fetched ~10 MB
apt-cache $A search '^ripgrep$'
cd /tmp/apt && apt-get $A download ripgrep && dpkg -x ./*.deb /tmp/apt/root
/tmp/apt/root/usr/bin/rg --version   # runs
```

`Dir::State` must be overridden too, not just `Dir::State::Lists` and `Dir::Cache` — without it apt fails on `/var/lib/apt/extended_states`. This makes a read-only Debian mirror grant genuinely useful: a session can identify a package, confirm it is the right one, extract a working binary, and use it directly from the extracted path, without ever needing install permission.

### Xvfb extracted this way starts but cannot activate its keyboard

The same `apt-get download` + `dpkg -x` sequence applied to `xvfb` plus its
runtime libs (`libunwind8 libgl1 libpixman-1-0 libxfont2 libglvnd0 libglx0
libfontenc1 libglx-mesa0 xkb-data x11-xkb-utils libxkbfile1`) produces an
`Xvfb` binary that runs, but every invocation exits with:

```text
Fatal server error: Failed to activate virtual core keyboard
```

The server invokes `xkbcomp` using a compiled-in directory
(`XkbBinDirectory`, format string `"%s%sxkbcomp"`) that points under
`/usr/bin`, not wherever the extraction landed the binary. Passing `-xkbdir
<extracted>/usr/share/X11/xkb` does not fix it — that flag only redirects the
keymap data path, not the `xkbcomp` lookup. `-xkbcompdir` and `-kb` are both
"Unrecognized option" for this build (Debian trixie, xorg 21.1.16). There is
no flag on this build that relocates the `xkbcomp` search path, so Xvfb
obtained this way cannot be made to start. Tkinter (or any X11 app) cannot be
exercised against a real display inside an OpenShell sandbox by this route;
Xvfb needs to be baked into the sandbox image instead.

## Uploaded Host State That Does Not Run in the Sandbox

### An uploaded `.venv` is unusable

The host builds the virtualenv against the host interpreter; the sandbox image ships a different one. Compiled extensions carry the host ABI tag (`*.cpython-314-x86_64-linux-gnu.so` against a sandbox Python 3.13) and the venv has no `pip` module, so any Makefile target starting with `python -m pip install -e .` dies:

```text
.venv/bin/python: No module named pip
make: *** [Makefile:36: install-dev] Error 1
```

Where `make check` depends on an `install-dev` target, the whole check pipeline is unreachable through make. Work around it with the sandbox's own system interpreter — `python3 -m pip install --user <dev deps>` into `~/.local`, then run the individual steps (format, lint, typecheck, test, coverage) by hand. A dependency pinned to a `git+https://github.com/...` URL cannot be installed at all, since GitHub is not in the network policy.

### `git commit` fails on SSH commit signing

```text
error: cannot run ssh-keygen: No such file or directory
error:
fatal: failed to write commit object
```

The uploaded global git config enables SSH commit signing (`gpg.format=ssh`, `commit.gpgsign=true`) and `ssh-keygen` is not in the sandbox image. Any test that shells out to `git commit` fails, which reads as a broken test suite when it is purely environmental. To run such a suite, neutralize the global config for that invocation: `GIT_CONFIG_GLOBAL=/dev/null` plus `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `GIT_COMMITTER_NAME`, `GIT_COMMITTER_EMAIL`. In one Python repo this turned "5 failed, 53 errors" into a fully green suite with no code changes.

A narrower override disables only the signing key and leaves the rest of the global config — including `user.name`/`user.email` — intact, so the identity variables are not needed: `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=commit.gpgsign GIT_CONFIG_VALUE_0=false`. Observed turning 44 collection errors into a green suite in a Python repo whose test fixtures create throwaway git repos.

### `/sandbox/.env` carries OTEL resource attributes into tests

`/sandbox/.env` sets `OTEL_RESOURCE_ATTRIBUTES` (project path, `host.name`, `sandbox.source`, `sandbox.openshell_name`, `sandbox.profile`) alongside the other OTEL keys. Any code that reads that file as a telemetry-environment fallback picks up `OTEL_RESOURCE_ATTRIBUTES` even when the caller deliberately unset it. A test asserting "`OTEL_RESOURCE_ATTRIBUTES` is absent from the child environment" passes on the host and fails inside the sandbox, and the failure is purely environmental — the same test fails on unmodified code. Check `/sandbox/.env` before debugging any test that asserts on environment-variable absence.

## POSIX Semaphores Are Unavailable

Anything that reaches for `multiprocessing.Semaphore` dies:

```text
PermissionError: [Errno 13] Permission denied
  File ".../multiprocessing/synchronize.py", line 57, in __init__
    sl = self._semlock = _multiprocessing.SemLock(
```

flake8 hits this in its default parallel mode — run `flake8 -j 1`. Expect the same shape from any tool that forks a process pool by default; the fix is always to force single-process operation.

## Sandbox JWT Token Delivery

Tokens are NOT bind-mounted from the host. The JWT lives at `/etc/openshell/auth/sandbox.jwt` inside the container overlay (not a writable volume). `OPENSHELL_SANDBOX_TOKEN_FILE` env var points there.

`podman cp` can write to the overlay on a stopped container; the change persists until the container is removed. `podman restart` resets the overlay — must stop, cp, then start (not restart).

## Provider-Injected Credentials and the CLI

Observed on OpenShell 0.1.13 gateways with a 0.1.9 CLI, Kubernetes driver.

- **The sandbox sees a placeholder, not the secret.** A provider credential
  declared with env var `CLAUDE_CODE_OAUTH_TOKEN` appeared inside the sandbox
  as `openshell[:]resolve[:]env[:]` (colons bracketed here, see below) followed
  by more characters (66 in total); the
  proxy swaps the real value on egress to the endpoints in the provider
  profile. `claude -p` run directly through `sandbox exec` completed a request
  with it, and a scan of the sandbox environment and filesystem found no raw
  token. The same variable is not inherited by a `claude -p` that Claude Code
  starts from its Bash tool; see
  [Anthropic OAuth tokens](../claude-code/oauth-tokens.md).
- **The placeholder prefix in any request text is refused with a 403, and the
  session cannot recover.** The sandbox proxy scans request bodies, and any
  text that starts with the placeholder prefix (the `openshell`, `resolve`, `env`
  words joined by colons, then an env var name) is checked as a credential. A
  prefix with no valid name after it, or a stale form of a real one, is
  answered with `403 credential_placeholder_in_request_body` ("A credential
  placeholder in the request body cannot be forwarded", reason `invalid_token`
  or `known_unavailable`). This happens even where body rewriting is off, and
  it covers prose: a doc, a diff, a tool result or a model reply that merely
  mentions the prefix. A coding agent resends its whole conversation on every
  request, so after one occurrence every later request of that session
  fails the same way; a one-shot job fails at once and a long session is lost
  until its history is trimmed or the session is restarted. Observed in a
  review run over a PR whose documentation quoted the prefix (every review
  agent got the 403), and upstream as
  [ai-openshell/openshell#5832](https://github.com/ai-openshell/openshell/issues/5832),
  with a fix proposed in
  [#6516](https://github.com/ai-openshell/openshell/pull/6516) that was not
  merged or in a release (v0.1.15) when this was written. Until then, write the
  prefix with bracketed colons (`openshell[:]resolve[:]env[:]`, as in this
  file) in anything a sandboxed agent will read, and keep tools that print the
  environment (`env`, `printenv`) away from the model, because the real
  placeholder is in the sandbox environment. Bracketing is only a convention
  that keeps the text from matching the scan; a reader must unbracket it to use
  the value.
- **A snap-packaged CLI cannot upload from `/tmp`.** `openshell` installed as a
  snap (`readlink -f "$(which openshell)"` gives `/usr/bin/snap`) runs with its
  own private `/tmp`: `openshell sandbox upload <name> /tmp/x/dir /sandbox/source`
  fails with `local path does not exist: /tmp/x/dir` for a directory that
  exists. Stage uploads under a non-hidden directory in `$HOME`.
- **Supervisor activity summaries match a "denied" grep.** The sandbox log
  carries periodic lines such as
  `Flushed activity summary to gateway denied_action_count=0 network_activity_count=8`.
  `grep -i denied` counts them even when nothing was denied; match a nonzero
  `denied_action_count` or the actual deny entries instead.

## Sandbox Profiles

`sandbox.sh --profile <name>` controls which credentials, env vars, and network policy a sandbox receives. Profile stored in `manifest.json` so `--refresh` inherits it without re-specifying.

| Profile | Auth | Env var groups | Network policy | Skipped uploads | OTEL |
|---------|------|----------------|----------------|-----------------|------|
| (none/default) | Vertex AI | all groups | `code.yaml` | none | push + Prometheus/Loki read |
| `personal` | `ANTHROPIC_API_KEY` | ANTHROPIC + CLAUDE + OTEL only | `personal.yaml` | gcloud, gws | push-only, tagged `sandbox.profile=personal` |

Personal profile also strips Jira and Prometheus/Loki sections from the sandbox system prompt (`config/sandbox-claude.md`) at upload time. The OTEL collector endpoint (port 4318) is write-only by design — sandbox pushes telemetry but cannot query it — so sharing a collector between work and personal sandboxes does not leak data. Resource attribute `sandbox.profile=personal` enables Grafana filtering.

## Gateway Dev Script Config Override

`tasks/scripts/gateway.sh` in the OpenShell repo writes `ttl_secs = 3600` into the generated `gateway.toml` on every `mise run gateway`. Commit `e4bcfdfa` changed the compiled code default in `defaults.rs` from 3600 to 0 (no expiry) for local single-player gateways, but the script hardcodes the old value. The fix at the code level never takes effect because the script-generated config overrides it. Fix: change `ttl_secs = 3600` to `ttl_secs = 0` in `tasks/scripts/gateway.sh` line 330.

## CLI v0.1.13: `gateway add --local` and `sandbox upload`

- `openshell gateway add <url> --local --name <n>` first tries to import a bundle from `OPENSHELL_LOCAL_TLS_DIR` (default under `~/.local/state/openshell/tls`); otherwise it requires the client certificate already at `$XDG_CONFIG_HOME/openshell/gateways/<n>/mtls/{ca.crt,tls.crt,tls.key}`. Copy the certs there first and point `OPENSHELL_LOCAL_TLS_DIR` at a missing directory.
- `openshell sandbox upload` shells out to `ssh`; an image without `openssh-client` fails with `upload SSH transport failed: No such file or directory`.

## v0.1.13: Reaching an In-Cluster Service from a Sandbox

These notes come from routing sandbox traffic to a Kubernetes Service, a Tailscale egress `ExternalName` that resolves to a pod IP. The docs cited are in the `v0.1.13` tag (`docs/how-it-works/`).

- **No DNS search domains.** The sandbox's DNS answers only the exact host named in a policy rule, with a placeholder address ("The sandbox applies no DNS search domains, so request each hostname exactly as your rules name it", `policies/network-rules.mdx`). A short name such as `svc.ns.svc` fails with `Name or service not known`. Use the full `svc.ns.svc.cluster.local` in both the rule and the client URL.
- **Proxy env is stripped.** Workload processes are mediated transparently: `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` and the other proxy variables are removed (`crates/openshell-sandbox/src/process.rs`). Python `urllib` and similar clients therefore resolve the name themselves, so the rule above applies to them too.
- **Private addresses.** An endpoint with an exact hostname may reach the private addresses its name resolves to. `allowed_ips` narrows that further, for example to the pod CIDR (`10.42.0.0/16` on k3s). A provider endpoint and a policy endpoint on the same host and port must agree on `tls` and `allowed_ips`.
- **Plain HTTP keeps credential injection.** Credential preparation also runs on plaintext forward-proxy requests (`providers/profiles.mdx`). A provider credential reaches the sandbox only as a placeholder env var, and the proxy writes the real value into the request. Only `tls: skip` endpoints get no credential rewrite.
- **A profile id is immutable in practice.** `profile import` of an id that already exists leaves the stored definition unchanged, and a profile cannot be deleted while a provider uses it. To change an endpoint, import the profile under a new id and create a provider with a new name.
- **`--provider` is repeatable** on `sandbox create`, so a second provider (for a second service key) can be attached alongside the first.

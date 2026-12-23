# Cloudflare Tunnel (remotely managed)

Sources: [create a remote tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/), [DNS routing to a tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/dns/).

- A remotely managed tunnel is created in the dashboard under Networking > Tunnels. The install command shown there contains the tunnel token. In Kubernetes the connector (`cloudflared`) can run with `TUNNEL_TOKEN` set instead of running that command.
- Published application routes are added on the tunnel's Routes tab, each with a Service URL.
- Cloudflare's DNS doc says traffic reaches a tunnel through a proxied CNAME `<name>` -> `<tunnel UUID>.cfargotunnel.com`. The docs do not state whether adding a route creates that CNAME automatically.
- The `cloudflared` image runs as UID 65532.
- With `--metrics` enabled, `/ready` returns 200 only while the tunnel can serve traffic, which makes it usable as a readiness probe.

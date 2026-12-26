# Cookie Scoping: `__Host-` Prefix, Path and Same-Site

Facts that decide whether two services can share one host name. Found while designing a multi-user web service on a home k3s cluster where privileged pages and ordinary services were considered for one host (source repo is not public).

## Prefix requirements

From [MDN Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie):

- `__Host-`: must be set with `Secure` by an HTTPS page, must not have a `Domain` attribute, and `Path` must be `/`. The cookie is therefore sent to every path on that host and cannot be limited to one path prefix.
- `__Secure-`: requires only `Secure`. No `Path` or `Domain` requirement.
- Browsers without prefix support accept prefixed cookies unconditionally, so the guarantees need a supporting browser.

## Path-limited cookies

A cookie limited with `Path=/admin/` cannot use `__Host-` (it can use `__Secure-`). It then loses the `__Host-` guarantee that a sibling host, or a plain-HTTP host under the same registered domain, cannot set or overwrite it (the guarantee itself follows from the `Domain`-less, `Secure` rules; MDN does not spell out the overwrite scenario).

## Same-site

- Hosts under the same registered domain are same-site; MDN defines cross-site as a different registrable domain and/or scheme ([MDN Cookies guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)). Not verified: that `SameSite` cookies do not stop requests from a plain-HTTP sibling host. MDN's definition counts a scheme mismatch as cross-site, which points the other way; browser behavior was not tested. State-changing requests should still carry an `Origin` check or CSRF token.

## Consequence for host layout

To keep a privileged session cookie away from other services, give the privileged pages their own host name. Path-based separation on a shared host forces a choice between a cookie sent to every service (`__Host-`, `Path=/`) and a path-limited cookie without the `__Host-` guarantee.

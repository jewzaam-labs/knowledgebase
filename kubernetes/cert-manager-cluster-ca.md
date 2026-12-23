# cert-manager: One Cluster CA That Issues Into Several Namespaces

Observed while giving a workload its own client certificate for a gateway whose
server certificate comes from a different namespace (cert-manager 1.22,
Kubernetes 1.31).

## Namespaced issuers cannot serve other namespaces

- A `Certificate` is issued into its own namespace, and a namespaced `Issuer`
  reads its CA key Secret from that same namespace. A CA created by a Helm
  chart as an `Issuer` in the chart's namespace therefore cannot sign a
  certificate for a workload in another namespace, and copying the CA key
  Secret across namespaces would spread the key.
- A `ClusterIssuer` of type `ca` reads its Secret from the **cluster resource
  namespace**, which is the cert-manager namespace unless
  `--cluster-resource-namespace` is set.

Working chain:

```text
ClusterIssuer (selfSigned)
  -> Certificate isCA: true, namespace cert-manager, secretName <ca>-tls
  -> ClusterIssuer (ca: secretName <ca>-tls)
       -> Certificate in any namespace (server, client, operator) with issuerRef kind ClusterIssuer
```

Each issued Secret carries `ca.crt` equal to that CA, so a client can verify a
server certificate issued by the same CA and the other way round.

## Details that matter

- Set `privateKey.rotationPolicy: Never` on the CA Certificate. cert-manager
  defaults to a new key on every renewal, which would stop every certificate
  signed earlier from verifying.
- Argo CD sync waves order the objects inside one Application: the self-signed
  issuer first, then the CA Certificate, then the CA ClusterIssuer, then the
  leaf Certificates. Argo CD's built-in health checks wait for each to be
  `Ready`.
- A Secret that already exists under the target `secretName` but was not
  created by cert-manager is not adopted silently; delete it once so
  cert-manager issues a fresh one (this also drops the old key).
- **Anyone who can create a `Certificate` can ask a ClusterIssuer for any
  subject.** cert-manager's chart aggregates Certificate edit rights into the
  built-in `edit` and `admin` roles (`global.rbac.aggregateClusterRoles`,
  default true). In a cluster whose tenant namespaces bind `edit`, a tenant
  could request a certificate whose subject has a privileged organizational
  unit (for example `OU=operator` for an mTLS gateway that trusts the CA). Set
  `global.rbac.aggregateClusterRoles: false`; Argo CD, which is cluster-admin,
  is unaffected. No approver policy exists by default.
- The CA key lives in the Secret in the cert-manager namespace, so it must be
  covered by whatever backs up cluster Secrets.

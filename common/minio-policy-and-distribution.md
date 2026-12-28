# MinIO: Policy Wildcards, `mc` Output and Distribution

Observed 2026-12-27 while building a multi-tenant service on MinIO (source repo is not public).

## Policy `Resource` wildcards

- `*` also matches `/`. So `arn:aws:s3:::prefix-*/previews/*` also matches key `originals/previews/x` in bucket `prefix-<id>`: the first `*` can span bucket-name characters up to a `/` inside the key path.
- Pin a fixed-length bucket part with `?` (exactly one character each), for example 36 characters of `?` and `-` for a uuid, instead of `*`.
- MinIO's matcher (`wildcard.Match` in [minio/pkg](https://github.com/minio/pkg)) supports `*` and `?`. Verified in source only; not verified on a running MinIO.

## `mc admin user info` and idempotent scripts

- `mc admin user info <alias> <user>` prints lines `AccessKey: ...`, `Status: ...`, `PolicyName: <comma list>`, `MemberOf: ...` (format from `userMessage.String` in minio/mc `cmd/admin-user-add.go`).
- `mc admin policy attach` fails when the policy is already attached. An idempotent script reads the `PolicyName` line and attaches only when the policy is missing.

## Getting a MinIO binary or image

- `dl.min.io` answered HTTP 410 for client and server binaries.
- `quay.io/minio/minio:RELEASE.2025-07-23T15-54-02Z` answered 401 to an anonymous token request for the manifest.
- Workarounds seen: copy an image already cached on a node to GHCR with `skopeo copy --preserve-digests` (`podman push` recompresses layers and changes the digest); `bitnamilegacy/minio` pinned by digest for CI; build from source.

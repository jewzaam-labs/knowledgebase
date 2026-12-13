# Node Named Pipes on Windows

- Node cannot set an ACL on a named pipe it creates.
- Named-pipe names are enumerable by other local users, so the pipe name is not
  a secret and cannot serve as an access token.

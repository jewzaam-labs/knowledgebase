# Google OIDC `sub` claim

- The `sub` claim is a large decimal string. Treat it as a string, not a number.
- It is the same for every OAuth client of one Google account. Google documents it as the account identifier.

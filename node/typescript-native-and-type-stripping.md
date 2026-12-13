# Node 26 Type Stripping and TypeScript 7

Observed on Node 26 while building a Discord bot and agent runner on Windows 11
(2026-12).

- Node runs `.ts` files directly by type stripping. ESM needs
  `"type": "module"` in `package.json`; only erasable syntax works (no enums or
  parameter properties); imports use the `.ts` extension.
- TypeScript 7.0.x (the native compiler) installs fine with
  `npm --ignore-scripts`: the platform binary arrives through
  `optionalDependencies` (`@typescript/typescript-<platform>`), not an install
  script.
- `tsconfig.json` for type-check-only use needs `allowImportingTsExtensions`
  and `noEmit`.
- `node --test` supports `--experimental-test-coverage`,
  `--test-coverage-lines=N` (threshold) and `--test-coverage-exclude`.

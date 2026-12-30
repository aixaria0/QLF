# QLF

QLF brings protocol models, logic specifications and interactive formal-methods exploration into a dedicated application workspace. Its client/server structure gives research interfaces, application data and maintenance tasks a common home.

## Research scope

This is a separate application workspace. Refer to the canonical QLF specification for machine-checked formal results.

Reviewed source baseline: [`e9d41dc2e5ca`](https://github.com/aixaria0/QLF/tree/e9d41dc2e5ca3117ce949c3f7d1cb2976b12ba32). This records the source state before this documentation change.

## Repository structure

| Path | Role |
| --- | --- |
| `src/` | Client application source tree |
| `server/` | Server component source tree |
| `migrations/` | Database migration files |
| `public/` | Public-facing application assets |
| `scripts/` | Project-maintenance scripts |
| `package.json`, `package-lock.json` | Package definition and locked dependency graph |
| `vite.config.ts`, `tsconfig.json` | Application build and TypeScript configuration |

The root retains project visuals under `screenshots/`.

## Package-defined script inventory

The reviewed package declares these script identifiers: `dev`, `build`, `db:migrate`, `build:dev`, `preview`, `typecheck`, `check:auth`, `test`, `lint`, `format`.

The package manifest is the source of truth for command definitions.

## Verification

The source layout and package manifest are recorded at the baseline above. Build and test results have not been recorded for that revision.

## License

No license file was identified in the reviewed repository root. Consult the repository's applicable licensing terms before reuse or redistribution.

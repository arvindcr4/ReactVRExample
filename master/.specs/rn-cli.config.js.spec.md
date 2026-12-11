---
predictable: spec
---
## Specification Details
- **ID:** SPEC-002
- **Name:** rn-cli.config.js

### Description
`rn-cli.config.js` — Rn-cli. This project's call graph records DIRECT calls only, so a function passed to a container, destructured into an exported binding, or reached through a dynamic lookup is not one it can see. Within that limit it records no call to this module. No requirements recorded yet — 6 operations were examined and no obligation was decided about them.

### Declarations

`rn-cli.config.js` — Declares 1 function: `getRoots`() (internal).

`config` — Declares 5 operations:
- `getProjectRoots`() — no requirement inferred
- `getBlacklistRE`() — no requirement inferred
- `getAssetExts`() — no requirement inferred
- `getPlatforms`() — no requirement inferred
- `getProvidesModuleNodeModules`() — no requirement inferred

### Notation

On the cards: `internal` — nothing outside this file can reach the operation (a `private` member, or a declaration the module does not export), so a requirement here is not addressed to anybody outside it. `no requirement inferred` — no requirement on this page is about the operation. Either nothing was decided about it, or what was decided is not addressed to a caller (see `internal`); neither means nothing is needed. Where the analysis could not finish, the description above says so by name.

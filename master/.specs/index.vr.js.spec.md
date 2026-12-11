---
predictable: spec
---
## Specification Details
- **ID:** SPEC-001
- **Name:** index.vr.js

### Description
`index.vr.js` — Index. This project's call graph records DIRECT calls only, so a function passed to a container, destructured into an exported binding, or reached through a dynamic lookup is not one it can see. Within that limit it records no call to this module. At least one of its operations is exported. No requirements recorded yet — 3 operations were examined and no obligation was decided about them.

### Types

`app` — Declares 3 operations: `constructor`(`props`), `componentDidMount`() and `render`().

# V1.1.0
Add mongodb as an engine.

# V1.0.0

## Overview
Major rewrite of the internals, commands and storage format. Needs a migration when updating (supplied in the upgrade process).

## Commands
`sider db start` is split into two commands: `sider db clone` and `sider db start`.

`sider snapshot add -e` is split out into it's own command: `sider snapshot empty`.

Settings can now be made on the snapshots as well (previously only on engine and database).

`sider db list` and `sider snapshot list` now has a dynamic table that ellipsizes if the terminal width is too small.

Completion is pure bash - stopping the annoying delay of using the npm tabtab package.

## Internals

### New storage format
Unified the format for storage on disk. All data are kept in `spec.json` files and the actual datadir is always in a subfolder named `/files`.

### Simplified .siderrc
Removed the possibility to set what subfolders dbs, snapshots and engines stored their data. Now it's only
possible to specify the root-folder which sider owns completely.

### Less dependencies:
commanderjs has been ditched for a home-grown solution.
cli-table has been ditched for a dynamic home-grown solution.
tabtab has been replaced by a pure bash solution.


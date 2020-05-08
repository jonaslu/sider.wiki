# Migrations
Migrations will be included as a step when upgrading
but can be run manually later.

## v0.0.8 -> v1.0.0
**What changed**: There is only one setting in the .siderrc and that
where all data is stored. The option to set snapshotsFolder,
dbsFolder, engineFolder are gone - it's all under the same
roof now.

Dbs no longer store the snapshot name as a subfolder and
instead keeps this in the spec.json file.

Snapshots no longer stores the engine name as a subfolder
and keeps this in the spec.json file.

Engines store their settings as spec.json instead of
config.json.

There are also some command changes.
sider snapshot add -e is replaced by
sider snapshot empty.

Snapshots can take settings.

sider db start <dbname> <snapshotname>
is replaced by sider db clone and
sider db start.

To run it:
`sider migrate`

## v0.0.1 -> v0.0.2
**What changed**: Port is no longer included in the db path, but stored as a config parameter.
This script gets the port and stores it in the db config then moving
the files in the port folder to a level above.

To run it:
`curl -sS https://raw.githubusercontent.com/jonaslu/sider/master/migrations/v0.0.1-v0.0.2/index.js | node`
NOTE: this is not yet updated for version 1.0.0 and kept here for reference. Will be updated in the future.

# Implementing your own engine
Technically sider handles the juggling of paths and configs. It stores loaded
dumps as snapshots, copies files to run as dbs and merges configs. Then it
launches docker with those files bind-mounted in.

## Assumptions
Sider is built upon one assumptions: there is one data-file or data-folder that
can be used repeatedly via docker (for now).

## Three methods you should know about
In order to add your missing engine to sider you need to implement three methods for that specific engine.

## Loading a database
```javascript
load(dumpBasePath, snapshotStoreFolder, config)
```
This is where files gets imported into sider.
The engine will know about any conversion that
needs to be done and should probably do some
basic sanity checking on the given files
or folders (such as the files having the
right extension and format).

The load method takes three arguments: where the file(s)
are currently located on the file-system, the output folder
where any processed files are put (this is where you'd
put them when done sanitizing and copying them).

The config parameter is not yet used but will in the future
contain any settings done on the engine affecting the import
(such as version).

No return values are expected.

## Get default config
```javascript
getConfig(storedSettings)
```

Handles merging of default config with
any stored settings on that engine.

The getConfig has one argument: any stored
settings on the engine (done by running
`sider engine setconf <engine> <some=setting>).

Expected to return the merged stored settings
with any default settings. These settings
are used for merging with db settings and
cli settings when passed back starting the database.

## Starting a database
```javascript
start(dbPath, dbName, config)
```

The magic of actually starting the database. This is where you'd figure out
the docker incantation for running a database against a given data-folder provided by sider.

Takes three arguments: the path to where the data-files are located on
disk (sider copies the snapshot folder on start). If you're using
docker this would be the folder mounted in as a docker volume at
the correct database data-directory.

The second parameter is the name of the database. This should
be used for naming a docker-container so it's identifiable via
the `docker ps` command. This is useful for any external access
and manipulation of the running container via docker commands.

The third parameter is the resulting config of merging the
engine defaults given in `getConfig` with any database or
command-line overrides. The engine should perform some validation
on the given parameters issuing warnings or errors.

The method is expected to return promise that resolves when
the user shuts down the engine (presses ctrl+c).

## Stopping
```javascript
stop(dbName, config)
```

If your database does not listen to the SIGINT (ctrl+c) signal
there is a stop method you can implement to do
any custom shutdown.

# File permissions and using docker host volumes
Whatever user you're using to run sider with has
to have permissions to the files in the snapshot and
db folder.

On Linux this is currently for implemented engines this is done via
running docker as the sider invoked user and
mounting in /etc/group and /etc/passwd into the
container (as per https://stackoverflow.com/a/45959754).

This will give any written files the correct permissions
on the host side.

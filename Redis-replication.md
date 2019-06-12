If you don't have the dump.rdb locally and can't get it it's possible via [rump](https://github.com/stickermule/rump) to stream the contents of the live database into a local sider snapshot (that can be used as the base for db:s later on).

# Installation
Make sure you have go installed and the go-binary folder on your path.

Then do:
```
go get github.com/stickermule/rump
```

# Setup a local emtpy sider snapshot
`sider snapshot add -e redis <snapshot-name>`

# Live stream the data into sider
In another terminal (not the sider one since it's listening for the ctrl+c shutdown event), run this:

```
rump -from redis://<remote-redis-address>:<remote-redis-port>" -to redis://127.0.0.1:<sider-snapshot-port>
```

When rump is finished streaming the data from the remote redis database, hit ctrl+c in the sider terminal.
The data is now safely stored locally in the empty snapshot and can be used to start up dbs.

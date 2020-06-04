Postgres and Mariadb tries to read off a unix-socket when running locally unless specified otherwise.

This means that if you run sider with a postgres database and type `psql` you'll be greeted with the error-message:
```
$ psql
psql: error: could not connect to server: could not connect to server: No such file or directory
	Is the server running locally and accepting
	connections on Unix domain socket "/run/postgresql/.s.PGSQL.5432"?
```

To work around this you can tell postgres to always try to connect to localhost instead of via the socket via the enviroment variable: `PGHOST=localhost`. Add that to your .bashrc and you can type `psql` without the `-h localhost`.

With MariaDB you can specify this via `mysql --protocol=TCP` and if you export it as an alias in your .bashrc you can now connect to sider without having to type `-h localhost` here either:
```
alias mysql='mysql --protocol=TCP'
```
# XCA Flatpak

Flatpak package of [XCA](https://hohnstaedt.de/xca/), the X Certificate and
Key management tool.

## Remote databases

Besides local SQLite files, XCA can store its data in a remote database
(see [Remote Databases](https://www.hohnstaedt.de/xca-doc/html/database.html#remote-databases)
in the XCA documentation). This Flatpak ships the following Qt SQL drivers:

| Database | Qt driver | Client library |
|---|---|---|
| MariaDB / MySQL | `QMYSQL` | MariaDB Connector/C |
| PostgreSQL | `QPSQL` | libpq |
| Microsoft SQL Server | `QODBC` | unixODBC + FreeTDS |

Kerberos (GSSAPI) authentication is not available. The Microsoft ODBC Driver
for SQL Server can't be shipped because of its license; the open source
FreeTDS driver is used instead.

### Driver options

XCA passes extra connection options to the driver. They are read from a file
in XCA's settings directory, which for the Flatpak is:

```
~/.var/app/de.hohnstaedt.xca/data/xca/
```

The directory is also shown in *Help → About*. When XCA is used from the
command line (`--no-gui`), it uses
`~/.var/app/de.hohnstaedt.xca/data/de.hohnstaedt.xca/` instead.

The file is named after the driver, optionally followed by a dash and the
host exactly as entered in the connection dialog (including the port, if
given). The host-specific file is used first:

```
QPSQL-db.example.com:5432.options
QPSQL.options
```

The content is a `;`-separated list of `key=value` pairs. Alternatively, set
the `XCA_<driver>_OPTIONS` environment variable:

```
flatpak override --user --env=XCA_QPSQL_OPTIONS="sslmode=verify-full" de.hohnstaedt.xca
```

Any certificate file referenced in the options must be in a place that the
Flatpak can read, e.g. in your home directory.

### Encrypting the connection

Not every driver encrypts the connection, or checks the server certificate,
by default. As XCA stores private keys in the database, you should make sure
that the connection is encrypted and that the server certificate is verified.

#### MariaDB / MySQL (`QMYSQL`)

TLS is used if the server supports it, but the server certificate is **not**
verified. To verify it, create `QMYSQL.options`:

```
MYSQL_OPT_SSL_CA=/home/user/certs/db-ca.pem;MYSQL_OPT_SSL_VERIFY_SERVER_CERT=TRUE
```

The driver is built against MariaDB Connector/C, so `MYSQL_OPT_SSL_MODE` is
not available.

#### PostgreSQL (`QPSQL`)

libpq uses `sslmode=prefer`: TLS is used if the server supports it, the server
certificate is **not** verified, and an unencrypted connection is accepted if
TLS isn't available. To require TLS and verify the certificate and host name,
create `QPSQL.options`:

```
sslmode=verify-full;sslrootcert=/home/user/certs/db-ca.pem
```

All [libpq connection parameters](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-PARAMKEYWORDS)
can be used.

#### Microsoft SQL Server (`QODBC` with FreeTDS)

FreeTDS does **not** encrypt the connection by default. The driver is
registered as `FreeTDS`. Define a data source in `~/.odbc.ini`:

```ini
[xca]
Driver = FreeTDS
Server = sql.example.com
Port = 1433
Database = xca
Encryption = require
ServerCertificate = /home/user/certs/db-ca.pem
```

and enter the data source name (`xca`) in the *DSN* field of XCA's
connection dialog. `Encryption = require` turns on encryption;
`ServerCertificate` makes FreeTDS verify the server certificate against the
given CA. Without `ServerCertificate` the certificate is not verified.

Instead of a data source, a connection string can be entered in the *DSN*
field:

```
DRIVER={FreeTDS};SERVER=sql.example.com;PORT=1433;DATABASE=xca;Encrypt=yes;ServerCertificate=/home/user/certs/db-ca.pem
```

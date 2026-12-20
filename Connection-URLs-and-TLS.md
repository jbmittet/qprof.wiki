# Connection URLs and TLS

Quote URLs in the shell: they usually contain `?` and `&`. The engine is
detected from the URL scheme; use `--engine` when the scheme is not one of the
recognized ones. `DATABASE_URL` is read automatically. For passwords, see
[Credentials and password managers](Credentials-and-Password-Managers).

## URL formats and examples

```sh
# MySQL (and MariaDB, wire-compatible)
qprof --url 'mysql://user:pass@db.internal:3306/app'
qprof --url 'mariadb://user:pass@db.internal:3306/app'

# PostgreSQL
qprof --url 'postgres://user:pass@db.internal:5432/app'
qprof --url 'postgresql://user:pass@db.internal:5432/app'

# Environment variable instead of --url
DATABASE_URL='postgres://user:pass@db.internal:5432/app' qprof

# Force the engine when the scheme is non-standard (keyword/value DSN)
qprof --engine postgres --url 'host=/var/run/postgresql user=me dbname=app'
```

More details:

- **Special characters** in passwords must be percent-encoded:
  `p@ss:w/rd` → `p%40ss%3Aw%2Frd`.
- **IPv6** hosts: `mysql://user:pass@[::1]:3306/app`.
- **MySQL Unix socket**:
  `mysql://user:pass@localhost/app?socket=%2Ftmp%2Fmysql.sock`
  (`prefer_socket` is true by default; add `&prefer_socket=false` to force TCP).
- **PostgreSQL Unix socket**:
  `postgres:///app?host=%2Fvar%2Frun%2Fpostgresql&user=me`, or the
  keyword/value DSN shown above.
- `--engine mysql` also works for MariaDB if you prefer not to use the
  `mariadb://` scheme.

## TLS

Both drivers are built with TLS support (native-tls; on Linux this generally
needs the platform OpenSSL libraries).

```sh
# PostgreSQL: verify the CA and the hostname
qprof --url 'postgres://user:pass@db:5432/app?sslmode=verify-full&sslrootcert=%2Fetc%2Fssl%2Fca.pem'

# PostgreSQL: use the system trust store
qprof --url 'postgres://user:pass@db:5432/app?sslmode=require'

# MySQL: any SSL option enforces TLS; trust a private CA
qprof --url 'mysql://user:pass@db:3306/app?root_cert_path=%2Fetc%2Fssl%2Fca.pem'

# MySQL: enable TLS with the system trust store and normal hostname validation
qprof --url 'mysql://user:pass@db:3306/app?danger_skip_domain_validation=false'
```

- PostgreSQL accepts
  `sslmode=disable|allow|prefer|require|verify-ca|verify-full`. The underlying
  driver supports only `disable`/`prefer`/`require`; `allow` is treated as
  `prefer`, `verify-full` maps to `require` with full CA + hostname validation,
  and `verify-ca` validates the CA chain while skipping hostname validation
  (useful over SSH tunnels or raw IPs). `sslrootcert` adds every PEM
  certificate in a file or multi-certificate CA bundle (such as AWS RDS/Aurora
  `global-bundle.pem`) to the platform trust store. PEM client certificates
  (`sslcert`/`sslkey`) are not supported by native-tls and produce a clear
  error.
- MySQL is **unencrypted unless the URL contains an SSL option**. Any SSL
  parameter enables TLS:
  - `root_cert_path` adds a PEM/DER CA bundle (multiple PEM certificates
    allowed) to the platform trust store; use this for a private CA.
  - `danger_skip_domain_validation=false` enables TLS with the system roots and
    keeps normal hostname validation (the parameter name is unfortunate).
  - `pkcs12_path` + `pkcs12_pass` supply a client identity.
  - `danger_skip_domain_validation=true` / `danger_accept_invalid_certs=true`
    disable checks and are for testing only.

  A server with `require_secure_transport=ON` therefore needs one of these
  parameters.
- Cloud providers usually publish the CA to download; either point
  `sslrootcert` (PostgreSQL) / `root_cert_path` (MySQL) at it, or rely on public
  roots with `sslmode=require` / the MySQL validation parameter above.

## Not supported

Connection handling is CLI-only: there is no in-TUI connection dialog, password
prompt, `.pgpass`/`.my.cnf` support, or built-in SSH tunnel. Use a proxy or
local port-forward for private networks.

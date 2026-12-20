# Credentials and password managers

`qprof` intentionally never stores credentials in `qprof.toml` (or in saved
views), so you can interpolate passwords at launch time from any password
manager CLI or OS keychain. Prefer `DATABASE_URL="..." qprof` over
`--url "..."` to keep the resolved password out of `ps` process arguments.

For the URL syntax itself, see [Connection URLs and TLS](Connection-URLs-and-TLS).

**1Password CLI (`op`):**

```sh
qprof --url "mysql://user:$(op read 'op://engineering/mysql_prod_ro/password')@123.234.33.22:3306/app"

# Via DATABASE_URL, or with `op run` if the full URL is stored in a field:
DATABASE_URL="mysql://user:$(op read 'op://engineering/mysql_prod_ro/password')@123.234.33.22:3306/app" qprof
DATABASE_URL="op://engineering/mysql_prod_ro/url" op run -- qprof
```

**Bitwarden CLI (`bw`):**

```sh
DATABASE_URL="mysql://user:$(bw get password mysql_prod_ro)@123.234.33.22:3306/app" qprof
```

**LastPass CLI (`lpass`):**

```sh
DATABASE_URL="mysql://user:$(lpass show --password mysql_prod_ro)@123.234.33.22:3306/app" qprof
```

**macOS Keychain (`security`):**

```sh
# Store once (prompts for the password):
security add-generic-password -a user -s qprof-mysql-prod -w

# Connect:
DATABASE_URL="mysql://user:$(security find-generic-password -a user -s qprof-mysql-prod -w)@123.234.33.22:3306/app" qprof
```

**Linux Secret Service / GNOME Keyring (`secret-tool`):**

```sh
# Store once (prompts for the password):
secret-tool store --label="qprof mysql prod" service qprof-mysql-prod username user

# Connect:
DATABASE_URL="mysql://user:$(secret-tool lookup service qprof-mysql-prod username user)@123.234.33.22:3306/app" qprof
```

> **Special characters in passwords:** If a generated password contains
> URL-reserved characters (`@`, `/`, `:`, `?`, `#`, `%`), percent-encode it
> inline before interpolating (stripping any trailing newline first), e.g.:
>
> ```sh
> DATABASE_URL="mysql://user:$(op read 'op://engineering/mysql_prod_ro/password' | tr -d '\r\n' | jq -sRr @uri)@123.234.33.22:3306/app" qprof
> ```

## Credential exposure

Credentials passed on the command line are visible in shell history and the
process list. The TUI header redacts passwords in `scheme://user:pass@host`
URLs, secret query parameters, and keyword/value DSNs (`password=` /
`sslpassword=`). Prefer a dedicated read-only account (see
[Server setup and permissions](Server-Setup-and-Permissions)) and
`DATABASE_URL`.

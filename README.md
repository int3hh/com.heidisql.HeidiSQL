# HeidiSQL Flatpak

A Flatpak manifest for [HeidiSQL](https://www.heidisql.com/), built from the
upstream **`lazarus`** branch (the cross-platform Lazarus/FreePascal port) using
the Qt6 widgetset — the same FreePascal + KDE runtime stack the PeaZip Flatpak
uses.

> The default `master` branch is Delphi/VCL and **cannot** be compiled on Linux.
> This manifest therefore pulls the `lazarus` branch, which is what upstream
> ships their Linux `.deb`/`.rpm`/`.tar.gz` builds from.

## What gets built

| Module               | Provides                | Why |
| -------------------- | ----------------------- | --- |
| mariadb-connector-c  | `libmariadb.so.3`       | MariaDB / MySQL driver |
| libpq (PostgreSQL)   | `libpq.so.5`            | PostgreSQL driver |
| freetds              | `libsybdb.so.5`         | Microsoft SQL Server driver |
| qt6pas               | `libQt6Pas.so.6`        | Lazarus LCL ↔ Qt6 bridge |
| heidisql             | the application         | built with `lazbuild --widgetset=qt6` |

SQLite needs no module — `libsqlite3.so.0` is already in the runtime.

### How drivers are found at runtime

On Linux HeidiSQL discovers DB client libraries by parsing `/sbin/ldconfig -p`.
The runtime's `/etc/ld.so.conf` already lists `/app/lib`, so the launcher
(`heidisql.sh`) runs `ldconfig` once at startup to regenerate the cache; after
that every bundled library in `/app/lib` shows up in `ldconfig -p` and HeidiSQL
auto-selects it. If you ever need to point at a specific library by hand, use
*Session manager → Advanced → Library*.

## Building

You need `flatpak` and `flatpak-builder`:

```sh
flatpak install -y flathub org.kde.Sdk//6.10 org.kde.Platform//6.10 \
                          org.freedesktop.Sdk.Extension.freepascal//24.08

flatpak-builder --user --install --force-clean build-dir com.heidisql.HeidiSQL.yml
flatpak run com.heidisql.HeidiSQL
```

(`flatpak-builder` installs the required SDK extension automatically if it is
listed in a configured remote; the explicit `flatpak install` above just makes
the first run faster.)

## Notes & known limitations

- **SSH tunnels**: HeidiSQL shells out to an `ssh` client for tunnelled
  connections. The KDE runtime does not ship OpenSSH, so tunnels work only if
  you add an `openssh-client` module (not included here to keep the build lean).
- **Encrypted SQLite** (SQLite Multiple Ciphers / `sqlite3mc`) is not bundled;
  plain SQLite works out of the box.
- **Interbase/Firebird**: `fbclient` is not bundled. Install Firebird on the
  host and grant access, or add a module for it.
- The `heidisql` git source is pinned to a specific `lazarus`-branch commit. Bump
  the `commit:` field (and the `<release>` in the metainfo) to update.
- Tarball checksums for the C libraries are pinned; bump both the `url:` and
  `sha256:` together when updating a dependency.

## Files

- `com.heidisql.HeidiSQL.yml` — the Flatpak manifest
- `com.heidisql.HeidiSQL.desktop` — desktop entry
- `com.heidisql.HeidiSQL.metainfo.xml` — AppStream metadata

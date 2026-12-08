# DokuWiki for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[DokuWiki](https://www.dokuwiki.org/dokuwiki) — a simple,
versatile open-source wiki that stores pages, revisions and
media as plain text files, with no database needed — for
TerraMaster NAS devices running TOS 7.0+.

Single container, no external database. Packaged from the
official DokuWiki container image,
`dokuwiki/dokuwiki:2026-07-14d` (package version is
2026.07.14). All wiki data is stored in the TOS data folder.

## License

DokuWiki is licensed under the **GPL-2.0** license (see
`upstream-LICENSE.txt`). There is no commercial carve-out in
the shipped image.

## First run

No account is pre-created. On first use, run the web
installer to create the administrator account and set the
access policy — complete it immediately, before exposing
the port beyond your LAN, since until the installer
finishes anyone who can reach the port could claim the
setup. No mail server is included; password-reset and
notification mail need an external SMTP server.

Only the web interface port is published (18135 → 8080).

## Package contents

The submitted package (`dokuwiki-fe2131art.tar.gz`, attached
to this repository's Releases) follows the TOS 7 Application
Development Guide: `config.ini`, `dokuwiki-fe2131art.lang`,
`dokuwiki-fe2131art.svg` and `docker-compose.yml` at the
archive root. Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- DokuWiki project:
  https://www.dokuwiki.org/dokuwiki

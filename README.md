# remark42 for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for remark42 1.19.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/umputun/remark42
Help / documentation: https://github.com/umputun/remark42
Publisher: fe2131-art

## Package contents

The submitted package (`remark42-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `remark42-fe2131art.lang`, `remark42-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: no OAuth provider, email auth, SMTP or notification channel is configured in this package, so Remark42 sends nothing out. Only if an administrator configures them does it connect to OAuth providers (Google, GitHub, Facebook, Microsoft, Apple, X, Patreon, Discord, Telegram, Yandex or a custom provider, including fetching avatar images), an SMTP mail server, or Telegram, Slack or webhook notification endpoints. No analytics or telemetry. Anonymous commenting is enabled and REMARK_URL is a localhost placeholder; plain HTTP, trusted LAN only as packaged. Root-start exemption: the container starts as root only so the upstream /init.sh can chown the data folder to the app user (uid 1001) and drop privileges via su-exec before running the Remark42 server, which does not run as root

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: no OAuth provider, email auth, SMTP or notification channel is configured in this package, so Remark42 sends nothing out. Only if an administrator configures them does it connect to OAuth providers (Google, GitHub, Facebook, Microsoft, Apple, X, Patreon, Discord, Telegram, Yandex or a custom provider, including fetching avatar images), an SMTP mail server, or Telegram, Slack or webhook notification endpoints. No analytics or telemetry. Anonymous commenting is enabled and REMARK_URL is a localhost placeholder; plain HTTP, trusted LAN only as packaged.

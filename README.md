# headscale for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for headscale v0.29.8-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/juanfont/headscale
Help / documentation: https://github.com/juanfont/headscale
Source repository: https://github.com/fe2131-art/tos-headscale
Publisher: fe2131-art

## Package contents

The submitted package (`headscale-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `headscale-fe2131art.lang`, `headscale-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-headscale#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the BSD-3-Clause licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-headscale (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: at startup and every 3 hours Headscale fetches the DERP relay map from https://controlplane.tailscale.com/derpmap/default (the upstream default) and Tailscale clients connect to those DERP relays when direct connections fail; the server does not start if no DERP map can be loaded. Only if the administrator configures them in config.yaml does it contact an OpenID Connect provider or Let's Encrypt. The update check is disabled and logtail is off; no analytics or telemetry. There is no web UI and no default account; plain HTTP with the placeholder server_url http://127.0.0.1:18506, trusted LAN only, own domain with an HTTPS reverse proxy before production use.

## Licence

Upstream licence: BSD-3-Clause
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: at startup and every 3 hours Headscale fetches the DERP relay map from https://controlplane.tailscale.com/derpmap/default (the upstream default) and Tailscale clients connect to those DERP relays when direct connections fail; the server does not start if no DERP map can be loaded. Only if the administrator configures them in config.yaml does it contact an OpenID Connect provider or Let's Encrypt. The update check is disabled and logtail is off; no analytics or telemetry. There is no web UI and no default account; plain HTTP with the placeholder server_url http://127.0.0.1:18506, trusted LAN only, own domain with an HTTPS reverse proxy before production use.

# wbo for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for wbo 2.18.52,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/lovasoa/whitebophir
Help / documentation: https://github.com/lovasoa/whitebophir
Publisher: fe2131-art

## Package contents

The submitted package (`wbo-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `wbo-fe2131art.lang`, `wbo-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no third-party API calls and sends no data off the NAS; the optional Cloudflare Turnstile check is not configured. Root-start exemption: the wrapper must start as root to chown the TOS data folder to the node user; it then drops privileges and the server runs as the unprivileged node user (uid 1000).

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no third-party API calls and sends no data off the NAS; the optional Cloudflare Turnstile check is not configured.

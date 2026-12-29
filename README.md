# mqttx for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for mqttx 1.14.1,
packaged unmodified from the official upstream Docker image.
Official site: https://mqttx.app
Help / documentation: https://github.com/emqx/MQTTX
Source repository: https://github.com/fe2131-art/tos-mqttx
Publisher: fe2131-art

## Package contents

The submitted package (`mqttx-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `mqttx-fe2131art.lang`, `mqttx-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-mqttx#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-mqttx (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry, performs no update checks, and makes no automatic external request of its own. Google Tag Manager is off in this Docker build, there is no AI feature in the web build, and the page loads no CDN assets. When you open the web UI it connects to nothing by itself. Your browser connects directly to the MQTT broker you choose over WebSocket (ws/wss) when you press Connect; the server never proxies the connection. The suggested default broker is broker.emqx.io (EMQX public test broker); the broker you connect to sees your connection details, credentials, subscribed topics and published messages. Connections and credentials are stored only in your browser localStorage, never on the NAS. Links to mqttx.app, emqx.com and GitHub in the UI are clicked by you, not fetched automatically. There is no login, so anyone who can reach port 19744 can open the client, so keep it on a trusted LAN only. It runs as a non-root user (1000:1000), serves static files only, and stores nothing on the server. Plain HTTP by design; trusted LAN only.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry, performs no update checks, and makes no automatic external request of its own. Google Tag Manager is off in this Docker build, there is no AI feature in the web build, and the page loads no CDN assets. When you open the web UI it connects to nothing by itself. Your browser connects directly to the MQTT broker you choose over WebSocket (ws/wss) when you press Connect; the server never proxies the connection. The suggested default broker is broker.emqx.io (EMQX public test broker); the broker you connect to sees your connection details, credentials, subscribed topics and published messages. Connections and credentials are stored only in your browser localStorage, never on the NAS. Links to mqttx.app, emqx.com and GitHub in the UI are clicked by you, not fetched automatically. There is no login, so anyone who can reach port 19744 can open the client, so keep it on a trusted LAN only. It runs as a non-root user (1000:1000), serves static files only, and stores nothing on the server. Plain HTTP by design; trusted LAN only.

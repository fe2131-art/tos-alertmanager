# Alertmanager for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Prometheus Alertmanager](https://github.com/prometheus/alertmanager)
— the Prometheus project's alert handling service, which
receives, groups, deduplicates and silences alerts and
routes notifications — for TerraMaster NAS devices
running TOS 7.0+.

Single container, no external database. Packaged from
the official Alertmanager container image,
`prom/alertmanager:v0.35.1`. Silences and the
notification log are stored in the TOS data folder
(snapshotted every minute); alerts themselves are held
in memory and are lost on restart. Only the web UI /
API port is published; clustering is disabled for a
single instance. The included configuration only
notifies a placeholder webhook on localhost, so real
receivers require editing the configuration file inside
the container, and configuration changes are not stored
in the TOS data folder.

## License

Alertmanager is licensed under the **Apache License
2.0**; see `upstream-LICENSE.txt`.

## First run

Open the app from the TOS desktop. There is no login
and the connection is unencrypted HTTP, so anyone who
can reach the port can view and send alerts and create
or delete silences. Use it only on a trusted LAN, never
expose it to the internet. The first download is about
44 MB.

## Package contents

The submitted package
(`alertmanager-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `alertmanager-fe2131art.lang`
and `alertmanager-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both packages
deterministically; the resulting sha256 values match
the submitted release assets.

## Links

- Upstream: https://github.com/prometheus/alertmanager
- Official site: https://prometheus.io/docs/alerting/latest/alertmanager/

# Changelog

## 1.1.0 (2026-12-19)

- Traefik runs as `nobody` instead of root. Its certificates move from the volume `internal-proxy_data` to
  `/srv/internal-proxy/data`; the upgrade carries them over and removes the volume, so nothing is issued again.
  Files mounted through `internal_proxy_volumes`, such as a private CA or a script a DNS provider runs, must be
  readable by that user, and a script executable.
- A change of Traefik's own settings recreates it even when the run that wrote them failed: the compose file carries
  their hash.
- An empty `internal_proxy_https_port` publishes no HTTPS port, for a proxy reached through another, such as an SNI
  router.
- A volume in `internal_proxy_volumes` is refused unless it is `/host/path:/container/path`.
- README: backends named by their container, a recipe for sharing 443, the memory limit's option.

## 1.0.0 (2026-12-19)

- Traefik as a Compose stack, deployed by the compose_app role, that serves a host's internal services over HTTPS as
  `<name>.<domain>`, reaching them over the Docker networks it joins; plain HTTP redirects to HTTPS.
- One wildcard certificate, `*.<domain>`, from Let's Encrypt by the DNS-01 challenge through any of Traefik's DNS
  providers: nothing from the internet reaches the proxy, and the names stay out of the certificate logs.
- New routes without a restart; header aliases dropped and encoded characters in paths refused on every entry point.
- Metrics on the host's loopback; Traefik pinned, updated by Renovate.
- Molecule tests against Pebble, Let's Encrypt's test CA, and its DNS test server, with a client outside the host.

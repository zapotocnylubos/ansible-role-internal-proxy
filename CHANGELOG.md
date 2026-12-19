# Changelog

## 1.0.0 (2026-12-19)

- Traefik as a Compose stack, deployed by the compose_app role, that serves a host's internal services over HTTPS as
  `<name>.<domain>`, reaching them over the Docker networks it joins; plain HTTP redirects to HTTPS.
- One wildcard certificate, `*.<domain>`, from Let's Encrypt by the DNS-01 challenge through any of Traefik's DNS
  providers: nothing from the internet reaches the proxy, and the names stay out of the certificate logs.
- New routes without a restart; header aliases dropped and encoded characters in paths refused on every entry point.
- Metrics on the host's loopback; Traefik pinned, updated by Renovate.
- Molecule tests against Pebble, Let's Encrypt's test CA, and its DNS test server, with a client outside the host.

# Changelog

## 1.2.1 (2026-12-26)

- Traefik 3.7.23, which fixes three vulnerabilities, in the Compress middleware, in TCP routers that terminate TLS and
  in its provider for Kubernetes; the role uses none of them.
- On upgrade, the proxy is recreated: its services are away for seconds. The certificates stay.

## 1.2.0 (2026-12-21)

- `internal_proxy_acme_certificates_duration`, how long the CA's certificates last, in hours (default 2160, Let's
  Encrypt's 90 days), so that certificates of a CA that issues shorter ones, such as a private one's of a day, are
  renewed in time. The proxy is recreated once on upgrade, as its settings now carry the value.
- README: the way back to 1.0 without issuing again, what to do when no certificate comes, what refusing encoded
  characters in paths means for an application, that Tailscale clients before 1.104 on Windows and on Linux with
  systemd-resolved resolve the Headscale recipe's names only with `override_local_dns`, and that behind the SNI
  router plain HTTP is not answered.
- Tests: renewal on its own, header aliases dropped, the SNI router's recipe end to end, the way back to 1.0 and the
  upgrade from it with the real release, and the proxy's health at the end.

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

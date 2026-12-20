# Ansible role: internal_proxy

[![CI](https://github.com/zapotocnylubos/ansible-role-internal-proxy/actions/workflows/ci.yml/badge.svg)](https://github.com/zapotocnylubos/ansible-role-internal-proxy/actions/workflows/ci.yml)

A host's internal services over HTTPS by name, such as `https://monitoring.internal.example.com`, with no port to
remember and a certificate every browser trusts. Meant for services reached over a VPN: the certificate comes from
Let's Encrypt by the DNS-01 challenge, so nothing from the internet has to reach the host.

The proxy is [Traefik](https://traefik.io/traefik/) as a Compose stack, deployed by
[`zapotocnylubos.compose_app`](https://github.com/zapotocnylubos/ansible-role-compose-app). It joins the Docker
networks of the stacks behind it and reaches them there by name, so they publish nothing themselves.

## What you get

- **One name per service, one certificate for all.** Each route is `<name>.<domain>`, served with one wildcard
  certificate, `*.<domain>`. The names never reach the public certificate logs, and a new one needs no new
  certificate.
- **No inbound connection for the certificate.** Traefik sets the challenge's record through your DNS provider's API
  (Cloudflare, Route 53, any of [Traefik's providers](https://doc.traefik.io/traefik/https/acme/#providers)) and renews
  on its own.
- **Plain HTTP redirects** to the same name over HTTPS, without a port.
- **New routes without a restart.** Traefik watches its routes; only a change of its own settings recreates it.
- **Safe defaults on every entry point:** headers whose names only alias another (`X_Auth_User` for `X-Auth-User`) are
  dropped, and paths with encoded characters a backend could read differently are refused.
- Backends over HTTP, or HTTPS with a certificate of their own, self-signed if you say so. Metrics for Prometheus on the
  host's loopback. A pinned version, updated by Renovate. Safe to run again.

## Requirements

- Docker Engine 28 or later with the Compose plugin 2.33 or later, for example from
  [`zapotocnylubos.docker`](https://github.com/zapotocnylubos/ansible-role-docker).
- The stacks behind the proxy deployed first: the proxy joins their networks, which must exist.
- A domain at a DNS provider with an API, and a token that can edit its records.
- The names resolving to the host's address in the VPN, for the devices that use them: see
  [Recipes](#recipes).

## Install

```yaml
# requirements.yml
roles:
  - name: zapotocnylubos.internal_proxy
    src: git+https://github.com/zapotocnylubos/ansible-role-internal-proxy.git
    version: v1.1.0
  - name: zapotocnylubos.compose_app
    src: git+https://github.com/zapotocnylubos/ansible-role-compose-app.git
    version: v1.0.0
collections:
  - name: community.docker
    version: 5.4.2
```

## Quick start

A Grafana in the stack `monitoring`, on its network `monitoring`, served as `https://monitoring.internal.example.com`,
with the certificate through Cloudflare:

```yaml
# host_vars/monitor.yml
internal_proxy_domain: internal.example.com
internal_proxy_routes:
  - name: monitoring
    backend: http://monitoring-grafana-1:3000   # the container grafana of the stack monitoring
internal_proxy_networks:
  - name: monitoring
internal_proxy_acme_email: admin@example.com
internal_proxy_acme_dns_provider: cloudflare
internal_proxy_secrets:
  cf_token: "{{ vault_cloudflare_dns_token }}"
internal_proxy_environment:
  CF_DNS_API_TOKEN_FILE: /run/secrets/cf_token
```

```yaml
# playbook.yml
- name: Monitor
  hosts: monitor
  become: true
  roles:
    - monitoring              # the stacks first
    - zapotocnylubos.internal_proxy
```

The Cloudflare token needs **Zone → DNS → Edit** on the domain's zone, and nothing else. Keep it in Vault.

## Options

| Variable                               | Default        | What it does                                                          |
| -------------------------------------- | -------------- | --------------------------------------------------------------------- |
| `internal_proxy_domain`                | required       | The domain the services are named under; the certificate is `*.<domain>`. |
| `internal_proxy_routes`                | `[]`           | Each: `name`, one label under the domain; `backend`, an `http://` or `https://` URL; `insecure` to accept a backend's self-signed certificate. |
| `internal_proxy_networks`              | `[]`           | The backends' Docker networks, each a `name`.                         |
| `internal_proxy_bind_address`          | `""`           | The address the ports are published on; empty for every address.      |
| `internal_proxy_https_port`            | `443`          | The host port for HTTPS; empty for none.                              |
| `internal_proxy_http_port`             | `80`           | The host port that redirects to HTTPS; empty for none.                |
| `internal_proxy_acme_email`            | required       | The address Let's Encrypt knows the account by.                       |
| `internal_proxy_acme_dns_provider`     | required       | Traefik's DNS provider, such as `cloudflare`.                         |
| `internal_proxy_secrets`               | `{}`           | Secrets, each mounted at `/run/secrets/<name>`, for a provider's `*_FILE` variable. |
| `internal_proxy_environment`           | `{}`           | The proxy's environment, such as the provider's settings.            |
| `internal_proxy_acme_resolvers`        | `[]`           | DNS servers, `host:port`, asked whether the challenge's record is visible. |
| `internal_proxy_acme_propagation_check`| `true`         | Wait until the record is on the zone's own servers. Off only for a test DNS server. |
| `internal_proxy_acme_ca_server`        | Let's Encrypt  | The ACME directory, such as Let's Encrypt's staging one while trying things out. |
| `internal_proxy_volumes`               | `[]`           | More read-only mounts, `/host/path:/container/path`.                  |
| `internal_proxy_version`               | pinned         | Traefik's exact version.                                              |
| `internal_proxy_memory_limit`          | `256m`         | The proxy's memory limit.                                             |

The stack is `internal-proxy` in `/srv/internal-proxy`, its service `proxy`, its network `internal-proxy`. Inside, it
listens for HTTPS on 8443.

**Name backends by their container**, `<stack>-<service>-1`, or another name unique across the networks the proxy
joins: a service name such as `app` that two stacks both use resolves to either of them.

## Recipes

**Keep it to the VPN** with [`zapotocnylubos.baseline`](https://github.com/zapotocnylubos/ansible-role-baseline):
publish on every address and let the firewall admit the VPN's interface alone.

```yaml
baseline_firewall_open:
  - port: 443
    from:
      - tailscale0
  - port: 80
    from:
      - tailscale0
```

**Resolve the names in the VPN only**, with
[`zapotocnylubos.headscale`](https://github.com/zapotocnylubos/ansible-role-headscale): Headscale answers them for
the devices on the network, and nobody else learns them.

```yaml
# group_vars/all.yml, where the Headscale server reads it
headscale_config_overrides:
  dns:
    extra_records:
      - name: monitoring.internal.example.com
        type: A
        value: 100.64.0.3        # the host's address in the network: tailscale ip -4 on it
```

Public DNS records pointing at the VPN address work too, but tell everyone the names.

**Share 443 with other services** through
[`zapotocnylubos.sni_router`](https://github.com/zapotocnylubos/ansible-role-sni-router), which passes the names on
without decrypting them. The proxy then publishes nothing and answers wherever the router does, so do this only where
the router is reachable by those who may use these services.

```yaml
internal_proxy_https_port: ""
internal_proxy_http_port: ""
sni_router_routes:
  - names:
      - "*.internal.example.com"
    backend: internal-proxy-proxy-1:8443
sni_router_networks:
  - name: internal-proxy
```

**Try it on Let's Encrypt's staging CA** first, whose limits are far higher; its certificates are not trusted by
browsers:

```yaml
internal_proxy_acme_ca_server: https://acme-staging-v02.api.letsencrypt.org/directory
```

**Watch it** with [`zapotocnylubos.monitoring`](https://github.com/zapotocnylubos/ansible-role-monitoring): the metrics
are on `http://127.0.0.1:8406/metrics`, for `monitoring_agent_scrape_targets`, and an uptime check on one of the names
also alerts before the certificate expires.

## Good to know

- **The certificate is issued on the first route.** With no routes there is nothing to serve and nothing is asked for.
  A new name under the domain is covered by the certificate already there.
- **Let's Encrypt's limits** allow five certificates for the same names a week. The certificate lives in
  `/srv/internal-proxy/data`, which survives redeploys; the role dumps it before each change, to
  `/var/backups/compose-app/internal-proxy/`.
- **One host, one proxy.** Each host serves its own services; another host's are reached through its own proxy, so no
  traffic crosses the VPN twice.
- **The proxy ties the stacks together.** A network with the proxy on it cannot be removed: remove it from
  `internal_proxy_networks` and apply first.
- **Configuration** is in `/srv/internal-proxy/config`: `traefik.yml`, read at start, and `dynamic/routes.yml`,
  watched. A change of `traefik.yml` recreates the proxy, also on the run after one that failed.
- **Traefik runs as `nobody`** (65534), with no capabilities; its data directory is that user's. Files mounted
  through `internal_proxy_volumes` must be readable by it, and a script a DNS provider runs executable.
- **Upgrading from 1.0** moves the certificates from the volume `internal-proxy_data` to the data directory and
  removes the volume, so nothing is issued again. The proxy is recreated once.

## Development

```sh
bin/setup                   # the pinned tools in .venv, the collections, and the roles it uses
.venv/bin/yamllint .
.venv/bin/ansible-lint
.venv/bin/molecule test     # a host with Docker inside, Pebble and a client beside it: needs Docker
```

Molecule runs a Debian 13 host with Docker inside, with stub backends on networks of their own, and beside it
[Pebble](https://github.com/letsencrypt/pebble), Let's Encrypt's test CA, its DNS test server, which the challenge's
records are set on through Traefik's `exec` provider, and a client that reaches the proxy through its published ports.
The tests cover:
- the wildcard certificate by DNS-01, trusted through Pebble's root, and only the wildcard in it;
- a route by name, with its Host and the scheme passed on, and a backend with a self-signed certificate;
- the redirect from HTTP, unknown names, and encoded characters refused;
- a route added without a restart, and removed again; a change of Traefik's own settings, or of a secret, recreating
  it;
- the certificates carried over from 1.0's volume, which is then removed;
- Traefik as `nobody`, and both ports left unpublished;
- a name that is not one label, a bad volume, a missing DNS provider and a network that does not exist, refused;
- the metrics, check mode on a fresh host and on a converged one, and idempotence.

## License

MIT

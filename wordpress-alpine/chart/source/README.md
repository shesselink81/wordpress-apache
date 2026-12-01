# WordPress Alpine Helm Chart

A production-ready **WordPress Helm chart** running on **Alpine Linux**, using:

- **WordPress FPM**
- **Nginx**
- **Init container (WP-CLI)**
- **MariaDB**
- Optional **Memcached**
- Optional **Ingress (Traefik compatible)**

📦 Helm repo:  
https://wp.charts.hessel.cloud/

📦 Helm Chart:  
https://artifacthub.io/packages/helm/wordpress-alpine/wordpress-alpine

## 🚀 Quick Start

### Add the Helm Repository

```bash
helm install my-wordpress oci://ghcr.io/shesselink81/charts/wordpress-alpine
```

🧠 Architecture

This chart deploys:

- WordPress PHP-FPM (Alpine)
- Nginx as frontend
- Init container using WP-CLI (WordPress setup & config)
- MariaDB (Alpine)
- Optional Memcached (via dependency)
- Persistent volumes for:
- - WordPress files
- - Database data

🐳 Container Images
| Component     | Image                                            |
| ------------- | ------------------------------------------------ |
| WordPress FPM | `ghcr.io/shesselink81/wordpress-alpine:7.1.5.1` |
| Nginx         | `ghcr.io/shesselink81/nginx-alpine:7.1.5.1`     |
| Init (WP-CLI) | `wordpress:cli-php8.6`                           |
| Database      | `mariadb:12.3.4`                                 |

# PHP version
8.4.28  Patched version PHP2shell CVE's

⚙️ Configuration

All configuration is done via values.yaml.

Example values.yaml:
```yaml
env:
  wp:
    admin_user: admin
    debug: 'false'
    domainname: wp.example.com
    locale: en_US
    scheme: https
    title: My WordPress Site
    url: ${scheme}://${domainname}
    version: 7.1.5

hostAliases:
  enabled: false
  entries:
    - ip: "10.10.10.10"
      hostnames:
        - "wordpress.local"

httproute:
  enabled: true
  gateway:
    name: traefik-gateway
    namespace: traefik
  hostnames:
    - wp.example.com
  path: /

mariadb:
  auth:
    enabled: true
  enabled: true

secrets:
  mariadb:
    rootPassword: db-root-pw
    userPassword: db-user-pw
  wordpress:
    password: admin

wordpress:
  auth:
    username: db-user
  init:
    enabled: true
```

## 🔒 Cilium Network Policies (optional)

Set `networkPolicy.enabled: true` to deploy `CiliumNetworkPolicy` (cilium.io/v2) objects for this release. They are only rendered when the cluster serves `cilium.io/v2` (with `helm template`, pass `--api-versions cilium.io/v2`). All selectors use the release's `app.kubernetes.io/instance`, so releases never allow each other implicitly.

| Policy | Rendered when | Allows |
|---|---|---|
| `<fullname>-web` | always | ingress from `networkPolicy.ingress.fromEndpoints` to nginx (8080 + `nginx.service.port`); egress to the release's MariaDB (3306) and memcached (11211) when enabled, DNS, gateway loopback, `egress.otel`, internet, `egress.externalDatabase`, `extraEgress` |
| `<fullname>-mariadb` | `mariadb.enabled` | ingress 3306 from the web pod + `networkPolicy.mariadb.extraFromEndpoints` |
| `<fullname>-memcached` | `memcached.enabled` | ingress 11211 from the web pod |
| `<fullname>-restart` | `wordpress.restartCronJob.enabled` | egress to the API server (6443) |

```yaml
networkPolicy:
  enabled: true
  ingress:
    fromEndpoints:
      - matchLabels:
          io.kubernetes.pod.namespace: traefik
          app.kubernetes.io/name: traefik
  egress:
    otel:
      - endpoints:
          - matchLabels:
              io.kubernetes.pod.namespace: monitoring
              app.kubernetes.io/name: alloy
        ports: ["4317", "4318"]
    internet:
      enabled: true
      toFQDNs: []          # e.g. [{matchPattern: "*.wordpress.org"}]; requires egress.dns.proxy: true
    externalDatabase: []   # raw egress rules when using externalDatabase.host
  mariadb:
    extraFromEndpoints:    # e.g. phpmyadmin
      - matchLabels:
          app.kubernetes.io/name: phpmyadmin
```

Note: once enabled, the selected pods are default-deny in the directions these policies cover; add anything else (extra integrations, other clients) via `extraIngress` / `extraEgress`.

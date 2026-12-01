# wordpress-images

Custom WordPress Docker images (PHP-FPM alpine + nginx alpine)

Docker Compose example:
```console
git clone https://github.com/shesselink81/wordpress-apache.git
cd wordpress-apache/wordpress-alpine
docker compose up -d
```
Helm Chart:
<https://wp.charts.hessel.cloud/> (classic repo) or `oci://ghcr.io/shesselink81/charts/wordpress-alpine` (OCI)

Docker images:
<https://github.com/shesselink81?tab=packages&repo_name=wordpress-apache>

Version info:

* Wordpress version:  7.1
* PHP version:        8.5

Installed php extensions:

* memcached

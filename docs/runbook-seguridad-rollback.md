# Runbook de seguridad, despliegue y rollback — sigeinvGDC

- **Versión:** 1.0 (2026-11-24) · **Rama:** `Dev-branch`
- **Alcance:** entorno local/staging. **Producción (172.17.11.31) solo se toca con aprobación explícita del responsable.**
- **Companion:** [`SECURITY.md`](../SECURITY.md) (waivers W1/W2 y riesgos R1–R9).

## 1. Pre-requisitos de despliegue

| Elemento | Valor mínimo | Verificación |
|---|---|---|
| PHP | **8.3.37** (release de seguridad 2026-11-19) | `php -v` |
| Composer | **≥ 2.10.3** (CVE-2026-59944) | `composer --version` |
| Laravel | ≥ 13.27.0 (instalado: 13.44.1) | `composer show laravel/framework` |
| `.env` | `APP_ENV=production`, `APP_DEBUG=false`, `LOG_LEVEL=warning` | revisión manual |
| TLS | Activo (ver §4) | `curl -I https://…` |

## 2. Despliegue

```bash
git fetch --all --tags
git checkout <tag-o-commit>            # commit verificado (gpg/ssh signature si aplica)
composer install --no-dev --prefer-dist --no-progress
php scripts/verify-sbom.php            # SBOM ↔ lock 1:1
composer audit --locked                # 0 advisories
cp .env.example .env                   # solo si no existe; luego ajustar valores reales
php artisan key:generate --force        # solo si APP_KEY está vacía (ver §5)
php artisan config:cache
php artisan route:cache                 # solo si routes/*.php no usa closures
php artisan view:cache
php artisan migrate --force             # tras backup de BD (§6)
vendor/bin/pint --test
vendor/bin/phpunit                     # 29 tests en verde
```

> **Producción (proxy corporativo):** ejecutar composer con
> `COMPOSER_ALLOW_SUPERUSER=1 COMPOSER_MAX_PARALLEL_HTTP=1` — el proxy
> `172.16.1.8:3128` agota el CONNECT con descargas paralelas (error
> `curl error 28 … Proxy CONNECT aborted due to timeout`; ver §10).

### Smoke test post-despliegue

```bash
curl -sI https://<host>/login            # 200 + CSP + nosniff + sin X-Powered-By
curl -sI http://<host>/                  # 302 a /login sin sesión
curl -s -o /dev/null -w '%{http_code}\n' https://<host>/admin/auditoria   # 302 sin sesión
```
Y un escritura real: crear una incidencia de prueba desde un usuario con `crear-ticket` y verificarla en `/incidencias/gestion`, luego eliminarla.

> **Ejecutado en local (2026-11-24):** `php artisan serve` + `curl -I http://127.0.0.1:8000/login` → **200** con CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, `COOP` y **sin** `X-Powered-By`; `GET /` sin sesión → **302** a `/login`.

## 3. Actualización de dependencias (SCA)

```bash
composer update                         # o paquete concreto: composer update laravel/framework --with-dependencies
composer CycloneDX:make-sbom --output-file=docs/sbom/composer-sbom.json --output-format=JSON --output-reproducible
php scripts/verify-sbom.php
composer audit --locked
vendor/bin/phpunit
git add composer.lock docs/sbom/composer-sbom.json && git commit -m "chore: actualización de dependencias + SBOM"
```
Cualquier advisory nuevo se evalúa: bump → waiver §7 de la skill con compensación y fecha de revisión.

## 4. Habilitación de TLS (cierra R1)

1. Emitir certificado (CA institucional) y montar en nginx con redirect 80 → 443 y cabecera `X-Forwarded-Proto: https` hacia PHP-FPM.
2. **Proxy de confianza:** `app/Http/Middleware/TrustProxies.php` tiene `$proxies = ['127.0.0.1', '::1']`. Sin eso, `X-Forwarded-Proto` se ignora, `request()->secure()` es `false` y **no se emite HSTS** aunque haya TLS (verificado: es la topología nginx→php-fpm en loopback). Si el proxy estuviera en otra IP, ampliar la allowlist explícitamente — **nunca** `'*'`.
3. En `.env`: `SESSION_SECURE_COOKIE=true`, `APP_URL=https://<host>`.
4. Verificar: HSTS (`max-age=31536000; includeSubDomains`), cookie `laravel_session` con `Secure` + `HttpOnly`, sin `X-Powered-By`.
5. `php artisan config:cache` y smoke test con `curl -k -I https://…`.

**Verificación local realizada (2026-11-25, sin tocar producción):** proxy TLS
con certificado autofirmado delante de `artisan serve` + cabecera
`X-Forwarded-Proto: https` → `curl -k -I https://127.0.0.1:8443/login` devolvió
**200** con `Strict-Transport-Security: max-age=31536000; includeSubDomains`,
`laravel_session=…; secure; httponly; samesite=lax` y **sin** `X-Powered-By`.
Cobertura automatizada: `SecurityHeadersTest::test_hsts_when_trusted_proxy_forwards_https`
y `::test_secure_cookie_and_hsts_when_tls_is_configured`.

## 5. Rotación de `APP_KEY`

1. **Impacto:** invalida todas las cookies/sesiones encriptadas (todos los usuarios se desconectan) y cualquier dato cifrado con la clave anterior (avatares cifrados, etc.). Programar en ventana de mantenimiento.
2. `php artisan key:generate --show > /tmp/nueva-clave` (o generar con `openssl rand -base64 32`).
3. Back `.env` → sustituir `APP_KEY` → `php artisan config:cache`.
4. Verificar login y `Encrypter` sin excepciones; si había cifrado previo, migrar datos antes de rotar.
5. Registrar el evento (fecha, responsable) en el log de cambios.

## 6. Backup y rollback

**Backup antes de migrar:**
```bash
mysqldump --single-transaction -u<user> -p <db> > backup_$(date +%F_%H%M).sql
tar czf storage_backup_$(date +%F_%H%M).tar.gz storage/app/public
```

**Rollback de código:**
```bash
git checkout <commit-anterior>          # p. ej. 82a7086 (estado previo a la migración)
composer install --no-dev
php artisan config:cache && php artisan route:cache && php artisan view:cache
php artisan migrate:rollback            # solo si hubo migraciones en el release
```
**Rollback de BD:** `mysql < backup_*.sql` (en ventana, con la app parada).

**Rollback verificado en local el 2026-11-24:** worktree en `cfb3542` (estado previo al F6) + `composer install --no-dev` + `config:cache` → *Laravel Framework 13.42.0* y configuración cacheada sin errores; worktree eliminado. `migrate:rollback` **no** se ejecutó (sin ventana de BD de prueba; pendiente con entorno de staging).

## 7. Respuesta a incidentes

1. **Aislar:** bloquear IP/ruta en nginx (`deny`), o `php artisan down --retry=…` si es sistemático.
2. **Preservar:** `storage/logs/laravel.log` + `activity_log` (no purgar; contiene IP/UA).
3. **Notificar:** responsable del proyecto + equipo de seguridad (canal en §6 de `SECURITY.md`); plazo de acuse 5 días hábiles.
4. **Evaluar:** ¿credenciales? → rotar `APP_KEY` (§5) y contraseñas afectadas; ¿permisos? → revisar roles con `php artisan permission:cache-reset` y auditoría de `model_has_roles`.
5. **Corregir:** rama `Dev-branch`, tests primero (TDD), CI en verde antes de merge.
6. **Post-mortem:** sin culpables, con línea de tiempo, causa raíz y acción preventiva con fecha.

## 8. Mantenimiento programado

| Tarea | Frecuencia | Comando/acceso |
|---|---|---|
| `composer audit --locked` + gitleaks + pint + phpunit | cada PR (CI) | `.github/workflows/ci.yml` |
| Purga de `activity_log` (retención 12 meses, R6) | diario (scheduler) | `activitylog:clean --days=365 --force` — programado en `app/Console/Kernel.php` |
| Actualizar PHP del servidor (backports oficiales Ubuntu) | mensual (tras cada release de PHP, 3er jueves) | `apt-get update && apt-get install --only-upgrade php8.3*` — verificar los CVEs de la release en `zcat /usr/share/doc/php8.3-common/changelog.Debian.gz` (evidencia en §10); **sin PPA de terceros** |
| Actualizar Composer del servidor (≥2.10.3) | mensual | `COMPOSER_ALLOW_SUPERUSER=1 composer self-update --2` (rollback: `composer self-update --rollback`) |
| Rotación `APP_KEY` | anual o ante incidente | §5 |
| Revisar waivers W1 (2026-12-13), W2 (2027-02-13), R1–R9 | fechas en `SECURITY.md` | — |
| Backup BD | diario | `mysqldump` (§6) |

## 9. Límites de recursos y timeouts recomendados en el despliegue (R8)

La aplicación valida en su borde (`ValidatePostSize`, reglas de Livewire,
allowlist del reporte masivo), pero el tope real lo pone el runtime. Valores
recomendados para nginx + PHP-FPM (fuera de alcance de este ciclo: se aplican
en el servidor, no en el repo):

| Parámetro | Valor recomendado | Motivo |
|---|---|---|
| nginx `client_max_body_size` | `8m` | Avatares/subidas; coincide con `upload_max_filesize` |
| nginx `fastcgi_read_timeout` | `60s` | Exportes Excel/PDF grandes |
| nginx `server_tokens` | `off` | No revelar versión de nginx |
| nginx (estáticos) | `add_header X-Content-Type-Options nosniff always;` | Los assets no pasan por el middleware de Laravel |
| php.ini `post_max_size` / `upload_max_filesize` | `8m` | Límite de cuerpo (gate 14) |
| php.ini `max_execution_time` | `60s` | Timeouts |
| php.ini `expose_php` | `Off` | Refuerza la eliminación de `X-Powered-By` |
| php.ini `session.cookie_secure` / `httponly` / `samesite` | `1` / `1` / `Lax` | Solo con TLS activo (R1) |
| nginx `limit_req` (zona `/login`) | `10 r/s burst=20` | Refuerzo externo del rate limit de aplicación (CA-6) |

## 10. Registro de despliegues

| Fecha | Commit | De → a | Resultado | Notas |
|---|---|---|---|---|
| **2026-11-30** | `e9857c8` | Mantenimiento **R7+R9** (sin ventana de mantenimiento) | ✅ PHP `8.3.6-0ubuntu0.24.04.13` → **`.14`** = backport oficial de Ubuntu de upstream **8.3.37** (**13/13 CVEs** del 2026-11-19 verificados en changelog: RCE de sesión `CVE-2026-126714`/`115560`, FPM smuggling `CVE-2026-129289`, etc.) · Composer **2.10.0 → 2.11.3** · módulos PHP idénticos (56/56) · `php-fpm8.3 -t` OK + `active` · smoke `/login` **200**+CSP, `/` **302`, assets `/build` y `/livewire` **200** · **`laravel.log` 20→20 ERROR, 0 WARNING** · SBOM 148:1:1 · `composer audit` 0 (bajo PHP nuevo) | **Repo oficial Ubuntu, sin PPA de terceros** (Launchpad bloqueado desde el servidor — innecesario). Backup estado: `/var/backups/sigeinvGDC-phpupg-20261130-071340/`. Sync docs-only `b12247b..e9857c8`. Rollback PHP: los debs `.13` no estaban en cache (same-source security patch, riesgo mínimo); Composer: `composer self-update --rollback` (vuelve a 2.10.0). R7/R9 quedan abiertos **solo en local** → **cerrados también en local el mismo día** (Laragon PHP 8.3.37 oficial + Composer 2.11.3; ver SECURITY.md R7/R9) |
| **2026-11-30** | `b12247b` | `82a7086` (Laravel 10.50.2, PHP 8.3.6) → **producción 172.17.11.31** (Laravel **13.44.1**) | ✅ `php artisan migrate` = *Nothing to migrate* · smoke `/login` **200** + CSP, `/` **302**, assets `/build` y `/livewire` **200** · `composer audit` 0 · SBOM 148:1:1 · CI verde en `main` y `Dev-branch` · **0 errores** en `laravel.log` desde el despliegue | Backups: `/var/backups/sigeinvGDC-20261130-061042/` (`db.sql.gz` + `app-previo.tar.gz` sin `node_modules`, permisos `700`). Ventana en mantenimiento ≈20 min (`php artisan down` → `up`). `LOG_LEVEL` `debug`→`warning` (§1). **Sesiones invalidadas** por `serialization=json` (ADR-001) → todos los usuarios deben re-login. `route:cache` omitido (closures en `routes/web.php`). Composer con `COMPOSER_MAX_PARALLEL_HTTP=1` (§2). Paquetes: `http-kernel v7.4.25`, `mailer/routing v7.4.24` (5 CVEs de §5 de `SECURITY.md`). Desviaciones abiertas: **R1** (sin TLS), **R7** (PHP 8.3.6), **R9** (Composer 2.10.0). Rollback: §6 (`git checkout 82a7086` + `composer install --no-dev` + restaurar `db.sql.gz` si hace falta) |

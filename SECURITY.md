# SECURITY.md — sigeinvGDC

> **Alcance:** repositorio local, rama `Dev-branch` y **despliegues aprobados por el responsable** a producción (172.17.11.31). Último despliegue aprobado: **2026-11-30** (`b12247b`, Laravel 13.44.1 — runbook §10).
> **Última revisión:** 2026-11-30 · **Próxima revisión global:** 2027-02-24

## 1. Versiones soportadas

| Componente | Versión en el proyecto | Mínimo recomendado | Notas |
|---|---|---|---|
| PHP | **8.3.37 (local, 2026-11-30)** · CI fija **8.3.37** · **8.3.6-0ubuntu0.24.04.14 = backport de upstream 8.3.37 (producción, 2026-11-30)** | **8.3.37** (release de seguridad 2026-11-19, fuente: php.net releases 8.3) | Local: build oficial `windows.php.net` **8.3.37** (SHA-256 verificado) en Laragon — Apache (`mod_php.conf`) y CLI, paridad 49/49 módulos + Xdebug 3.5.3, `artisan test` 32/110 en verde. Producción: paquete **oficial de Ubuntu** `.14` con los **13/13 CVEs de 8.3.37** verificados en changelog — `php -v` muestra `8.3.6` por el versionado Ubuntu (ver R7). Soporte de seguridad 8.3 hasta 2027-12-31 |
| Laravel | **13.44.1** (local, CI y **producción desde 2026-11-30**) | ≥ **13.27.0** (GHSA-f9x3-7vq9-cph6; NVD cita 13.29.0 — ver §5) | Soporte de seguridad hasta 2028-03-17 |
| Composer | **2.11.3 (local y producción, 2026-11-30)** | **≥ 2.10.3** | CVE-2026-59944 resuelto en ambos entornos con `composer self-update --2` (rollbacks: local `composer.phar.bak-2.9.4`, producción `composer self-update --rollback` → 2.10.0); el CI instala el Composer actual de `setup-php` |
| gitleaks (CI) | **8.30.1** | 8.30.1 | Descarga verificada por SHA-256 en el workflow |
| PHPUnit | 12.5.44 | ≥ 12.5 | Sin advisories |

## 2. Modelo de seguridad (resumen)

- **Autenticación:** sesión por cookie (`laravel_session`, `HttpOnly`, `SameSite=Lax`, `expire_on_close=true`). El login es una acción Livewire; no hay endpoints de autenticación por token expuestos.
- **Contraseñas:** bcrypt con coste **12** (`config/hashing.php`), salt único por usuario, verificación timing-safe de Laravel (`Hash::check`).
- **Autorización:** `spatie/laravel-permission` + `->can()` en rutas + `authorize()` en controladores + `abort_if(Gate::denies())` en componentes Livewire + `@can` en la UI. Matriz completa en [`docs/matriz-permisos.md`](docs/matriz-permisos.md).
- **Rate limiting:** 5 intentos fallidos/minuto por `identificador + IP` (`RateLimiter::for('login')` + `LoginThrottle`); el 6.º recibe **429**.
- **Cabeceras:** CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`; HSTS solo sobre TLS; `X-Powered-By` eliminado (`header_remove` en `public/index.php`).
- **CSRF:** middleware `PreventRequestForgery` activo en el grupo web (Laravel 13).
- **CORS:** allowlist explícita (`APP_URL` / `CORS_ALLOWED_ORIGINS`), métodos y cabeceras acotados.
- **Secretos:** `.env` fuera de git; `gitleaks` limpio en repo e historial.
- **Dependencias:** `composer audit --locked` → **0 advisories** (2026-11-30, tras el bump de symfony de §5). SBOM CycloneDX en [`docs/sbom/composer-sbom.json`](docs/sbom/composer-sbom.json) (148 componentes, 1:1 con `composer.lock`).

## 3. Waivers activos

| ID | Regla | Justificación | Compensación | Revisión |
|---|---|---|---|---|
| **W1** | Dominio E — secretos nunca en el repositorio | `encriptar.py` contiene una contraseña real **solo en disco local**. Verificado el 2026-11-13: el fichero **nunca estuvo en git** (excluido por `*.py`, sin historial y ausente del remoto). El riesgo de filtración pública no existió. | Borrar el fichero local y rotar la credencial si se usa en algún servicio (backlog). No se versiona ningún valor. | **2026-12-13** |
| **W2** | Dominio A — MFA en superficie administrativa | MFA (TOTP) fuera del alcance de este ciclo por decisión del usuario. | Rate limiting + bcrypt ≥ 12 + autorización por endpoint + registro de accesos fallidos. | **2027-02-13** |

## 4. Riesgos residuales (propuestos, pendientes de confirmación del usuario)

| ID | Riesgo | Impacto | Mitigación actual | Revisión |
|---|---|---|---|---|
| R1 | Producción sin TLS (HTTP en puerto 80) | Credenciales y sesión viajan en claro en la red interna; `SESSION_SECURE_COOKIE=false` y no se emite HSTS | Red interna segmentada; cookie `HttpOnly` + `SameSite=Lax`; CSP con `unsafe-*` limitada a Livewire (ver R2). **Ruta de activación verificada en local (2026-11-25)**: `TrustProxies` con allowlist loopback + `SESSION_SECURE_COOKIE=true` → HSTS y cookie `Secure` de punta a punta (runbook §4, tests en `SecurityHeadersTest`). Al habilitar TLS en producción: certificado nginx + `X-Forwarded-Proto` + esos dos settings | 2027-02-24 |
| R2 | CSP con `script-src 'unsafe-inline' 'unsafe-eval'` | Reduce la defensa en profundidad frente a XSS | Salidas Blade escapadas; `{!! !!}` auditados y endurecidos (`e()`, `JSON_HEX_*`); SRI en los CDN. Plan: CSP con nonce cuando Livewire 3 lo permita | 2027-02-24 |
| R3 | MFA ausente | Robo de credenciales → acceso administrativo | Ver W2 | 2027-02-13 |
| R4 | SAST/DAST parciales | Hallazgos no detectados automáticamente | `php -l` (167 ficheros), grep dirigido (SQL crudo, eval/exec, deserialización, `verify=false`), **SAST one-off PHPStan 2.3.7 nivel 1 → 0 hallazgos** (app/routes/scripts; mágicas Eloquent/Livewire excluidas), ZAP baseline local (0 FAIL / 6 WARN revisados). Larastan excluido del CI por decisión del usuario; DAST autenticado contra staging no ejecutado (no hay staging y producción no se toca) | 2027-02-24 |
| R5 | Permisos de `dependencias` reutilizan `ver-departamentos` | Granularidad menor de la deseada | Aceptado en F1 §4.7; sin ampliación de alcance en este ciclo | 2027-02-24 |
| R6 | `activity_log` guarda IP y user-agent | Dato personal en logs de auditoría | Acceso restringido a `admin-auditoria` (ruta, controlador, componente y UI); exportaciones con el mismo permiso; **retención automatizada a 12 meses** (`activitylog:clean --days=365` programado en `app/Console/Kernel.php` + test) | 2027-02-24 |
| R7 | **Resuelto — local + producción (2026-11-30)** ✅ | Producción: `8.3.6-0ubuntu0.24.04.14` = **backport oficial de Ubuntu** de la release 8.3.37 (2026-11-19): **13/13 CVEs** verificados en el changelog instalado (RCE de sesión, FPM smuggling/status, Date UAF, Phar, SOAP…), **sin PPA de terceros**. Local: build oficial `windows.php.net` **8.3.37** (SHA-256 `07984bdc…` verificado) en Laragon — Apache (`mod_php.conf` → 8.3.37, banner `PHP/8.3.37`) y CLI, paridad 49/49 módulos + Xdebug 3.5.3, `artisan test` **32/110 en verde**, `laravel.log` 0 ERROR | Cerrado. Rollback local: `mod_php.conf.bak-8.3.30` (o carpeta 8.3.36) + reiniciar Apache; CI ya fijaba 8.3.37 | **Cerrado 2026-11-30** |
| R8 | Límites de recursos dependen de PHP/nginx | Agotamiento de recursos por payloads grandes; headers en estáticos fuera de la app | `ValidatePostSize` + validación estricta del reporte masivo + paginación; revisar `post_max_size`/`client_max_body_size`/`expose_php=Off`/headers en despliegue | 2027-02-24 |
| R9 | **Resuelto — local + producción (2026-11-30)** ✅ | Riesgo de permisos/rutas en `vendor/bin` al instalar paquetes con binarios enlazados fuera del paquete (es **herramienta de build**, no runtime). Producción y local: `composer self-update --2` → **2.11.3** (≥2.10.3); verificado con `composer audit` (0 advisories) y `verify-sbom` 148:1:1 en producción | Cerrado. Rollbacks: local `composer.phar.bak-2.9.4`; producción `composer self-update --rollback` (→2.10.0); el CI ya usa ≥2.10.3 | **Cerrado 2026-11-30** |

## 5. CVEs considerados (verificación en fuentes primarias, 2026-11-24)

| CVE | GHSA | Severidad | Afecta | Estado en el proyecto |
|---|---|---|---|---|
| **CVE-2026-114509** | [GHSA-f9x3-7vq9-cph6](https://github.com/advisories/GHSA-f9x3-7vq9-cph6) | Crítica (CVSS 4.0: 9.2) | `laravel/framework` `<10.50.4`, `11.x <11.56.1`, `12.x <12.68.0`, `13.x <13.27.0` (GHSA) | **No afectado**: 13.44.1. ⚠️ NVD describe el parche de 13.x como 13.29.0; GHSA y las releases oficiales indican **13.27.0**. La discrepancia no cambia el estado (13.44.1 > ambas) |
| **CVE-2026-59944** | [GHSA-96h3-5x6v-m776](https://github.com/advisories/GHSA-96h3-5x6v-m776) | Media (CVSS 3.1: 6.1) | `composer/composer` `2.3.0 – <2.10.3` (y `1.0 – <2.2.30`) | ⚠️ **Herramienta local 2.9.4 afectada** (ver R9); el runtime de la app no lo usa. CI con Composer actual |
| CVE-2026-17544 | [GHSA-x692-q9x7-8c3f](https://github.com/php/php-src/security/advisories/GHSA-x692-q9x7-8c3f) | NVD CVSS 3.1 **9.8 Crítica** · GHSA **High** (CVSS 4.0 8.1) | PHP `8.4.x <8.4.24`, `8.5.x <8.5.9` | **No aplica a 8.3.x** (verificado en NVD: rangos 8.4/8.5) |
| CVE-2026-7263 | [GHSA-4jhr-8w89-j733](https://github.com/php/php-src/security/advisories/GHSA-4jhr-8w89-j733) | Alta (NVD CVSS 3.1: 7.5) | PHP `8.4.x <8.4.21`, `8.5.x <8.5.6` | **No aplica a 8.3.x** |
| CVE-2026-6104 | [GHSA-74r9-qxhc-fx53](https://github.com/php/php-src/security/advisories/GHSA-74r9-qxhc-fx53) | ⚠️ NVD **Crítica** (CVSS 3.1 9.1) vs GHSA **Moderate** (6.3) | PHP `8.4.x <8.4.21`, `8.5.x <8.5.6` | **No aplica a 8.3.x**. Discrepancia NVD↔GHSA documentada |

> Los GHSA de PHP citados son **advisories del repositorio `php/php-src`** (visibles en GitHub) y **no** están en la GitHub Advisory Database global; por eso no aparecen en `composer audit` ni en Dependabot.
> No se citan CVEs de los 65 avisos del baseline F2 porque el `composer.lock` actual ya no los contiene (`composer audit` = 0). El baseline histórico queda en [`PLAN.md`](PLAN.md) §6.b.
>
> **2026-11-25 (publicados) / 2026-11-30 (resueltos):** 5 advisories de symfony detectados por `composer audit` durante el despliegue a producción — **CVE-2026-133743** (`symfony/http-kernel`, headers reenviados → URLs de `asset()`/`absolute_url()`), **CVE-2026-133751** y **CVE-2026-133755** (`symfony/mailer`, bypass de `require_tls` / confianza tras STARTTLS ante MITM) y **CVE-2026-133746** y **CVE-2026-133754** (`symfony/routing`, `UrlGenerator` puede generar URLs hacia otro host). **Corregidos con bump a `http-kernel v7.4.25`, `mailer v7.4.24`, `routing v7.4.24`** (commit `b12247b`, runbook §10); `composer audit` = 0 en local, CI y producción.

## 6. Reporte de vulnerabilidades

- **Canal:** GitHub Security Advisories del repositorio (`KingWolfRaudi/sigeinvGDC` → *Security* → *Report a vulnerability*).
- **No** abrir issues públicos con detalles de explotación ni datos reales.
- **Plazo objetivo:** acuse en 5 días hábiles; evaluación y plan en 30 días.

## 7. Artefactos de verificación

- SBOM: `docs/sbom/composer-sbom.json` (CycloneDX 1.5, 148 componentes, generado 2026-11-24, regenerado 2026-11-30 tras el bump de symfony, sincronizado 1:1 con `composer.lock`).
- DAST local: `docs/seguridad/zap-baseline.html`, `.json`, `.md` (ZAP 2.17.0, 2026-11-24, **0 FAIL / 6 WARN**).
- Tests: `docs/seguridad/phpunit.xml` (32 tests, 110 assertions).
- Runbook: `docs/runbook-seguridad-rollback.md` (despliegue, rotación de `APP_KEY`, TLS, rollback, incidentes).
- Verificación SBOM en CI: `scripts/verify-sbom.php`.
- Informe del gate F6: `docs/seguridad/informe-gate-F6.md`.
- CI: `.github/workflows/ci.yml` (pint + phpunit + composer audit + gitleaks; Actions por commit SHA) — **en verde el 2026-11-30** en `main` y `Dev-branch` sobre `b12247b`; el run de `main` sobre `ca868d3` falló en `composer audit` por los advisories symfony de §5 (resueltos en `b12247b`).

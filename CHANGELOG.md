# Changelog

Todos los cambios notables en `vv-engineering-kit` se documentan en este archivo siguiendo [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y [Semantic Versioning](https://semver.org/lang/es/).

## [1.1.0] - 2026-12-29

### Added
- Plan base ejecutable de Apache JMeter en `perf/sample-rest-api.jmx` (parametrizado con `${__P(...)}`, aserción HTTP 200 y SLA de latencia sin listeners pesados).
- Diagrama Mermaid del flujo completo de **CI Quality Gates V&V** en `README.md`.
- `CHANGELOG.md` y `CONTRIBUTING.md` para evolución continua del kit.
- Validación XML automática de planes `.jmx` dentro del workflow `CI Quality Gate`.

### Changed
- Actualizado el badge de GitHub Actions y referencias al usuario `franzinga`.
- Habilitado oficialmente como **GitHub Template Repository**.

## [1.0.0] - 2026-12-16

### Added
- Playbook integral de Verificación y Validación (14 módulos) en `docs/PLAYBOOK_VV_PROFESIONAL.md`.
- Guía completa de Apache JMeter (25 capítulos) en `docs/GUIA_COMPLETA_JMETER.md`.
- Plantillas ISO/IEC/IEEE 29119 (`TEST_PLAN.md`, `RELEASE_REPORT.md`), plantilla de PR y reporte de defectos.
- Scripts CLI Non-GUI `perf/run-jmeter.ps1` y `perf/run-jmeter.sh` con generación de Dashboard HTML (APDEX/p95).
- Workflow inicial `CI Quality Gate` en GitHub Actions.

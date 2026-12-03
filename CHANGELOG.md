# Changelog — Econfia-Frontend

Versionado semántico (`vMAYOR.MENOR.PARCHE`). Cada versión desplegada tiene su
etiqueta en git, su fila en el registro SGSI-CC-07 y el mismo número en
`package.json`.

## v1.0.1 — 2026-12-03 — CC-015 (urgente)

Corrección de seguridad (defecto de la versión v1.0.0, hallazgo V-01).

- Resultados: los PDF consolidado completo y resumen se descargan enviando el
  token de la sesión, en lugar de abrir la dirección sin autenticación. Requiere
  el backend v1.0.1.

## v1.0.0 — 2026-12-03 — versión base

Versión en producción al iniciar el control de versiones (commit 10ae979).

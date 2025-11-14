# Pragmáticos IA Doble

Proyecto maestro de diseño técnico y coordinación entre:
- ChatGPT (coordinador)
- Cursor (IA técnica + editor)
- Backend en Directus (VPS Contabo 144.91.101.107, puerto 8060 clonado con Directus 11)

## Objetivo

Definir y versionar:
- Esquema de colecciones en Directus
- Flujos (flows) de tickets e historial
- Integraciones futuras (Dataico, Wompi, etc.)
- Prompts técnicos usados con Cursor

## Estado actual (resumen rápido)

- Colecciones clave en Directus:
  - `tickets`
  - `tickets_estados`
  - `historial`
  - `equipos`, `clientes`, etc.

- `tickets.estado` → relación Many-to-One con `tickets_estados`.
- `tickets_estados` tiene: `nombre`, `codigo`, `es_terminal`, `orden`, `descripcion`, `color`.

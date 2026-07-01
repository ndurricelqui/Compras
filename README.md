# Tablero de Compras — Pampero Córdoba

Dashboard de compras en un solo archivo HTML. Cruza pedidos de Trello con el stock real de Google Sheets.

## Cómo abrir en otra PC

Es un archivo autónomo, no requiere instalar nada:

- **Opción A (recomendada):** activá GitHub Pages en este repo (Settings → Pages → Branch: `main`) y abrí la URL. `index.html` se sirve solo.
- **Opción B:** descargá `index.html` y abrilo con doble clic en cualquier navegador.

## Configuración

Al abrirlo por primera vez pide conectar:

- **Trello:** API Key, Token y Board ID.
- **Google Sheets:** ID de la hoja y GID del stock.

Estos datos se guardan en el `localStorage` del navegador, así que en cada PC/navegador nuevo hay que ingresarlos una vez.

## Dependencias

- [Chart.js](https://cdn.jsdelivr.net/npm/chart.js) — se carga desde CDN (requiere conexión a internet).

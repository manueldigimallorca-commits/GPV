# Changelog · GPV v5

Todas las versiones relevantes de la app. La versión activa se declara en `sw.js` (`VERSION`) y en `<meta name="app-version">` de `index.html`.

## v5.0.3 — 2026-12-19

- Texto de portada: se elimina "Móvil" → *"Selecciona el archivo CDM de tu cartera…"*.
- Misma corrección en las instrucciones de `LEEME.txt`.
- Versión `v5.0.3` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.2 — 2026-12-19

- **Nombre de la app: `GPV`** (antes "Cartera GPV"): título, cabecera, manifest (`name` y `short_name`), pie de ajustes, copia de seguridad (`app: "GPV"`) y QR.
- **Repositorio renombrado a `GPV`**: nueva URL fija https://manueldigimallorca-commits.github.io/GPV/ y QR regenerado (`qr-gpv.png` / `qr-gpv.svg`) apuntando a esa URL.
- **Identificadores renombrados** (la app aún no se había distribuido):
  - almacenamiento: `gpv5_dealers_db`, `gpv5_dealers_meta`, `gpv5_recents`, prefijos `gpv5_notes_` y `gpv5_alias_`;
  - caché del service worker: `gpv-v5-static-*`;
  - `id` del manifest: `./index.html?app=gpv-v5`;
  - copia de seguridad: `gpv_backup_AAAA-MM-DD_HHmm.json`.
- Versión `v5.0.2` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.1 — 2026-12-19

- **Repositorio nuevo** `CarteraGPV-v5` con documentación (`README.md`, `CHANGELOG.md`) y publicación en GitHub Pages.
- **Identificador aislado** para no compartir datos ni caché con la app antigua en el mismo origen de GitHub Pages:
  - almacenamiento: claves `cgpv5_dealers_db`, `cgpv5_dealers_meta`, `cgpv5_recents`, prefijos `cgpv5_notes_` y `cgpv5_alias_`;
  - caché del service worker: prefijo `cartera-gpv-v5-*`;
  - manifest: `id: "./index.html?app=cartera-gpv-v5"`.
- Se elimina la limpieza de claves antiguas (`digi_*`) para no tocar los datos de la app anterior.

## v5.0.0 — 2026-12-19

- **Portada**:
  - "Ventas actuales" toma de la hoja `Portada` del CDM la cifra `Proy` de cada producto (Fibra, TV, Pospago, Prepago).
  - El porcentaje junto a cada producto es el cumplimiento sobre la **proyección** (`Cump`), no sobre el ACT.
  - El botón "Editar/Añadir objetivos" pasa a **"Ver objetivos"** y abre una tabla de solo lectura con objetivo, proyección y % de cada servicio.
  - Se elimina el sistema de objetivos manuales (formulario, almacenamiento y campos en copias de seguridad). Las copias antiguas siguen siendo compatibles.
  - Compatibilidad: si el Excel no trae `Portada`, se muestran los totales `ACT` y se avisa al abrir "Ver objetivos".
- **Lector de Excel**:
  - Selección de hoja `Base General` por nombre (con detección alternativa por cabeceras) en lugar de leer siempre la primera hoja.
  - Nuevo parser `parsePortadaSheet()` que localiza valores por etiqueta (`Proy`, `Obj`, `Cump`) y no por celdas fijas.
  - Datos de portada guardados en `meta.portada` (persisten al recargar y en la copia de seguridad).
- **Compatibilidad**: probado con el CDM de diciembre (`Base General`: 180 distribuidores, 202 columnas; `Portada`: 4 servicios) y con el modelo antiguo de octubre.
- **PWA**: versión `v5.0.1` en `sw.js`, `index.html` y `assets/app.css`; paquete offline completo sin CDNs.

## Base heredada — v4.7.1 (de `Visita-GPV`)

La v5 parte del paquete offline de la v4.7.1:

- Sin dependencias externas: Tailwind compilado, Public Sans local, SheetJS 0.20.3 local.
- Service worker con precarga completa y verificación de coherencia de versión HTML/CSS/SW.
- Funciones de cartera: búsqueda por ID/nombre/CP/rótulo, ficha táctica del distribuidor, evolución de ventas, copia de seguridad y restauración, uso sin conexión.

> Cambios anteriores de la etapa v4 (marca "Cartera GPV" sin DIGI, iconos GPV, búsqueda con teclado completo, correcciones de la v3) están documentados en `LEEME.txt`.

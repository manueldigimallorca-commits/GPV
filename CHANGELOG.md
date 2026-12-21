# Changelog · GPV v5

Todas las versiones relevantes de la app. La versión activa se declara en `sw.js` (`VERSION`) y en `<meta name="app-version">` de `index.html`.

## v5.0.14 — 2026-12-21

- **Ventana "Objetivos" más limpia en móvil**: columnas y tipografía ajustadas para que las cabeceras (`Objetivo`, `Proyección`, `% objetivo`) y las cifras no se partan ni se peguen en pantallas estrechas.
- **Nueva fila "Variable"** debajo de Prepago, destacada en azul oscuro con la etiqueta en amarillo y el porcentaje en grande:
  - Media ponderada de los porcentajes de cumplimiento de Portada: Fibra 50 %, Pospago 25 % y Prepago 25 % (TV no pondera).
  - Si falta algún servicio, el peso se reparte entre los disponibles; sin datos suficientes muestra `—`.
- Versión `v5.0.14` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.13 — 2026-12-19

- **Bloque "Avisos" en la ficha del dealer**, debajo de sus datos y antes de "Evolución de ventas":
  - Solo aparece si el dealer tiene alguna alerta; usa exactamente las mismas reglas y umbrales que el modal "Prioridades".
  - Muestra cada aviso con su motivo (ventas a cero con M-1, objetivo bajo con Proy/Obj, bonos altos con Prepago bajo).
- **Punto ámbar** junto al nombre de los dealers con avisos en las sugerencias del buscador y en "Recientes".
- Versión `v5.0.13` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.12 — 2026-12-19

- **Píldora "Objetivo X · Y %"** en la cabecera de cada tarjeta de producto de la ficha:
  - Solo aparece si el dealer tiene objetivo > 0 en ese producto.
  - `%` = `Proy / Obj` calculado con los valores sin redondear del Excel (coincide con el `Cump` del CDM).
  - Colores por nivel como en portada: verde ≥85 %, teal ≥60 %, azul <60 %.
  - El número de objetivo se formatea con 2 decimales si es <1, 1 decimal si es <10 y entero si es ≥10.
- **Periodo del CDM en la portada**: se obtiene de la fecha de modificación interna del Excel (respaldo: fecha del archivo) y se muestra como `CDM Dic 2026 · Importado: …`.
- **Botón "Prioridades (N)"** en la portada, con modal agrupado por tipo de alerta:
  1. **Ventas a cero con actividad previa**: ACT = 0 y M-1 > 0 (36 dealers en el CDM de diciembre).
  2. **Objetivo bajo (< 60 %)**: solo productos con proyección > 0 (18 dealers).
  3. **Bonos altos con Prepago bajo**: Bonos ≥ 100 y Prepago ≤ 5 (6 dealers).
  - Pulsar un dealer abre su ficha. Las visitas no se incluyen en las alertas.
- Versión `v5.0.12` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.11 — 2026-12-19

- **Ceros con color en "Evolución de ventas"** (opción A):
  - **Rojo** (`#b42318`) cuando el valor es 0 y el producto tiene actividad en algún periodo (`ACT`, `M-1`, `M-2`, `M-3` o `LY` > 0); es una señal real (p. ej. caída a cero).
  - **Gris** cuando el valor es 0 y el producto no tiene actividad en ningún periodo (todo 0), para no llenar la ficha de rojo.
  - Los valores > 0 y `s/d` se mantienen como antes.
- Versión `v5.0.11` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.10 — 2026-12-19

- **Nueva tarjeta "Bonos activados mes en curso"** en "Evolución de ventas", justo debajo de Prepago:
  - Con Fibra habilitada: Fibra · Móvil pospago · Prepago · **Bonos** · TV.
  - Sin Fibra habilitada: Prepago · **Bonos** · Móvil pospago · Fibra · TV.
  - El valor por dealer se lee de la columna **`Recuento`** (columna `GE`) de `Base General`: es el mismo campo que el pivote `Ventas Coord` muestra como "Bonos activados" (suma 7.110 en el CDM de diciembre). En blanco → 0.
  - Si el Excel no trae esa columna (formato antiguo `CDM Movil`), la tarjeta se oculta.
  - Las carteras guardadas antes de esta versión muestran "—" y avisan de recargar el Excel para ver los bonos (el dato no estaba guardado).
- Versión `v5.0.10` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.9 — 2026-12-19

- Se quita la etiqueta **"Servicio TV"** de la tarjeta de TV en "Evolución de ventas".
- Versión `v5.0.9` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.8 — 2026-12-19

- **"Fibra Smart" → "Fibra"** en la ficha del distribuidor y en el resumen de WhatsApp.
- **Orden de las tarjetas de "Evolución de ventas"** según `Acceso a Fibra` del dealer (las cuatro se muestran siempre):
  - **Con Fibra habilitada:** Fibra · Móvil pospago · Prepago · TV.
  - **Sin Fibra habilitada:** Prepago · Móvil pospago · Fibra · TV.
- Versión `v5.0.8` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.7 — 2026-12-19

- **Proyecciones redondeadas**: los valores `Proy` (Fibra, TV, Pospago y Prepago) se redondean al entero más cercano al leer el Excel y también al mostrarlos, por lo que desaparecen los decimales/con coma en la ficha, en el resumen de WhatsApp y en carteras ya guardadas.
- Versión `v5.0.7` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.6 — 2026-12-19

- **Ficha del distribuidor**: Fibra Smart y TV se muestran **siempre**, aunque el dealer no tenga acceso a Fibra ni ventas de TV (puede haber vendido en el pasado y el dato interesa). Se elimina la vista compacta "Sin acceso comercial a Fibra".
- **Comparativa de ventas**: se oculta temporalmente (`#dTacticalAlert`) y deja de renderizarse. También se retira la nota de comparativas del resumen de WhatsApp.
- La ayuda desplegable de la ficha explica solo el significado de ACT, PROY, M-1, M-2, M-3, LY y s/d.
- Versión `v5.0.6` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.5 — 2026-12-19

- **Corregido el contador de 180**: al abrir la app se descarta automáticamente la cartera guardada por versiones anteriores (no tenía el filtro de activos aplicado y no es posible reconstruirlo sin el Excel). La app pide cargar de nuevo el Excel; a partir de ahí solo se guardan y cuentan los activos (118 con el CDM de diciembre).
- Cada cartera guardada incluye ahora `filterSchema: 1` y el estado `st` de cada distribuidor.
- **Actualizaciones automáticas**: el service worker toma el control en cuanto el paquete está completo (`skipWaiting`) y la página se recarga sola al estar en la portada; si hay una ficha abierta, avisa para no interrumpir la visita.
- Versión `v5.0.5` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

## v5.0.4 — 2026-12-19

- **Solo distribuidores activos**: el lector filtra por la columna `Status Dealer` (`Activ` / `Inactiv`). Con el CDM de diciembre carga **118 activos** (antes 180), coincidiendo con "Número dealers" de `Portada`. Si el Excel no trae la columna, carga todas las filas.
- **Ventas actuales**: la cifra principal de cada producto vuelve a ser el **ACT** (suma de la cartera activa de `Base General`). Con el CDM de diciembre: Fibra 22 · TV 0 · Pospago 38 · Prepago 635.
- **% objetivo**: se mantiene el `Cump` de `Portada` (porcentaje sobre la proyección).
- **Objetivo numérico**: debajo del % se muestra el objetivo a alcanzar (`Obj` de `Portada`): Fibra 35 · TV 9 · Pospago 96 · Prepago 1232.
- Ajuste de la rejilla de portada para que los valores y el objetivo no se corten en móviles estrechos.
- Versión `v5.0.4` en `sw.js`, `index.html`, `assets/app.css` y `LEEME.txt`.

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

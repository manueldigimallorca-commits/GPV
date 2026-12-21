# GPV

Aplicación web (PWA) para consultar la cartera de distribuidores antes de una visita: ventas, previsiones, objetivos y alertas tácticas. Funciona sin conexión y guarda los datos solo en el dispositivo.

**Demo / pruebas:** https://manueldigimallorca-commits.github.io/GPV/

> La app **no incluye ningún Excel ni cartera precargada**. Cada comercial carga su propio CDM desde la pantalla de inicio.

## Acceso rápido (QR)

![QR de GPV](qr-gpv.png)

- **Enlace fijo:** https://manueldigimallorca-commits.github.io/GPV/
- **Archivos del QR:** [`qr-gpv.png`](qr-gpv.png) (para enviar) y [`qr-gpv.svg`](qr-gpv.svg) (vectorial, para imprimir).
- El QR apunta siempre a la URL de GitHub Pages. Aunque se actualicen versiones de la app, **el QR no cambia y sigue siendo válido**.
- También se puede compartir el QR desde la URL pública: https://manueldigimallorca-commits.github.io/GPV/qr-gpv.png

---

## Novedades de la v5

### Portada desde la hoja `Portada` del CDM

- Las tarjetas de **Ventas actuales** muestran, por producto, las ventas **ACT** de la cartera activa (`Base General`). A su lado, el **% objetivo** es el `Cump` de la hoja `Portada` (calculado sobre la proyección, no sobre el ACT) y debajo aparece el **objetivo numérico** a alcanzar (`Obj` de `Portada`).
- El enlace **Ver objetivos** abre una tabla de solo lectura con objetivo, proyección y % de cada servicio (Fibra, TV, Pospago y Prepago). Los objetivos ya no se editan a mano: vienen del CDM.
- Debajo de la tabla, la fila **Variable** muestra la media ponderada de los % de cumplimiento: **Fibra 50 %, Pospago 25 % y Prepago 25 %** (TV no pondera).
- La hoja se localiza por su nombre (`Portada`) y cada valor por su etiqueta (`Proy Fibra`, `Obj fibra`, `Cump fibra`, etc.), no por celdas fijas.
- Si el Excel no trae hoja `Portada` (modelos antiguos), la portada muestra la suma de `ACT` como antes y "Ver objetivos" avisa de que no hay objetivos.

### Datos de cartera

- Solo se cargan los distribuidores **activos**: se filtra por la columna **`Status Dealer`** (se incluyen los que empiezan por `Activ`; se excluyen los `Inactiv`). Si el Excel no trae esa columna, se cargan todos.
- La cartera se lee de la hoja **`Base General`** (se busca por nombre; si no existe, se detecta una hoja con `ID` y `Nombre distribuidor`).
- Mapeo de columnas por cabecera, no por posición fija.
- Compatible con el CDM de diciembre: **118 distribuidores activos** (de 180 filas) y 202 columnas.

### Ficha, periodo y prioridades

- **Píldora "Objetivo X · Y %"** en la cabecera de cada tarjeta de producto (solo si el dealer tiene objetivo > 0). El % es `Proy/Obj` con los valores sin redondear del Excel.
- **Periodo del CDM** visible en la portada (`CDM Dic 2026 · Importado: …`), tomado de la fecha de modificación del Excel.
- **Prioridades (N)**: modal en la portada con tres grupos de alertas: ventas a cero con actividad previa (ACT = 0 y M-1 > 0), objetivo bajo (< 60 % con proyección > 0) y bonos altos con Prepago bajo (Bonos ≥ 100 y Prepago ≤ 5).
- **Avisos en la ficha**: si el dealer tiene alguna alerta, se muestra un bloque "Avisos" debajo de sus datos con el mismo detalle. En el buscador y en recientes, los dealers con avisos llevan un punto ámbar.

### Identificador aislado (no mezclar con la app antigua)

GitHub Pages sirve todos los proyectos bajo el mismo origen (`manueldigimallorca-commits.github.io`), por lo que `localStorage` y `Cache Storage` se comparten entre rutas. Para que la app nueva no lea datos ni caché de versiones anteriores:

| Recurso | v5 |
|---|---|
| Base de datos local | `gpv5_dealers_db` |
| Metadatos | `gpv5_dealers_meta` |
| Recientes | `gpv5_recents` |
| Notas | prefijo `gpv5_notes_` |
| Rótulos | prefijo `gpv5_alias_` |
| Caché del service worker | `gpv-v5-static-<VERSION>` |
| `id` del manifest | `./index.html?app=gpv-v5` |

La app nueva no borra ni modifica las claves de la app antigua (no hay migración automática; los datos antiguos quedan intactos en el dispositivo).

---

## Uso

1. Abre la URL de la app en el móvil (HTTPS o `localhost`).
2. Pulsa **Cargar mi Excel** y elige el archivo CDM (`.xlsx`).
3. La portada y el buscador se activan con tu cartera.
4. Ajustes (⚙️) → exportar/importar copia de seguridad, cambiar Excel o borrar los datos del dispositivo.
5. Menú del navegador → **Añadir a pantalla de inicio** (o el botón de instalación cuando aparece).

La app admite búsqueda por **ID, nombre, código postal o rótulo**, con teclado completo (letras y números).

---

## Excel

El Excel **no se guarda en el repositorio** (ver `.gitignore`: `datos/`, `*.xlsx`, `*.xls`, `*.csv`). Se usa únicamente en local para pruebas y desarrollo.

La app acepta los **dos formatos de CDM** que hay en circulación, sin cambiar nada:

### Formato nuevo (CDM con varias hojas)

- **`Base General`**: cartera de distribuidores. Columnas relevantes: `Coordinador`, `Comercial Db5`, `ID`, `Nombre distribuidor`, `Código postal`, `Status Dealer`, `Acceso a Fibra`, `Fecha firma`, `MUNICIPIO`, `Nombre Subzona`, `Tipo huella.1`, `Categoría Fibra 2026`, `Categoría Prepago 2026`, `Fibra`, `Movil`, `Prepago`, `Digi Tv`, `Proy …`, `… M-1/M-2/M-3/LY` y `Recuento`.
- **`Recuento`** (columna `GE`): bonos activados del mes en curso por dealer. Es el mismo campo que el pivote `Ventas Coord` muestra como "Bonos activados". Se muestra en la ficha en la tarjeta "Bonos activados mes en curso" (debajo de Prepago). En blanco se muestra 0; no hay histórico mensual de bonos en el CDM.
- **`Portada`**: bloques por servicio con `Proy`, `Obj` y `Cump` (Fibra, Móvil/Pospago, Prepago y TV). La fila de etiquetas va encima de la fila de valores.
- Filtra por **`Status Dealer`**: solo se cargan los `Activ`; los `Inactiv` se excluyen.

### Formato antiguo (una sola hoja `CDM Movil`, 40 columnas)

- Carga todos los distribuidores del archivo (ese formato no trae columna de estado, por lo que no se puede filtrar activos/inactivos).
- No trae hoja `Portada`: la portada muestra solo las ventas actuales (ACT) y "Ver objetivos" avisa de que no hay objetivos.
- El comercial se identifica igualmente por la columna `Comercial Db5`.

### Varios comerciales

- Cada comercial carga **su propio Excel** en su móvil/navegador. El mismo enlace y QR sirven para todos; los datos quedan guardados solo en cada dispositivo.
- La app lee `Comercial Db5` y `Coordinador` y muestra el nombre del comercial en la cabecera de la cartera.
- Si en un mismo dispositivo se carga el Excel de otro comercial, avisa antes de sustituir la cartera.
- Probado con: **Manuel Coso** (CDM Dic, formato nuevo: 118 activos + Portada) e **Ihos Moreno** (CDM Nov, formato antiguo: 108 dealers, sin Portada).

El lector (SheetJS) se ejecuta íntegramente en el navegador; el archivo no se envía a ningún servidor.

---

## Estructura

```
GPV/
├── index.html                Aplicación completa
├── manifest.webmanifest      Manifest PWA
├── sw.js                     Service worker (paquete offline por versión)
├── LEEME.txt                 Instrucciones para comerciales
├── README.md                 Este archivo
├── CHANGELOG.md              Historial de cambios
├── .nojekyll                 Necesario para GitHub Pages
├── .gitignore                Excluye datos/ y Excel
├── .opencode/                Configuración del proyecto (agentes/skills)
├── assets/
│   ├── app.css               Estilos propios
│   ├── utilities.css         Utilidades Tailwind compiladas (sin CDN)
│   ├── vendor/xlsx.full.min.js  SheetJS local
│   └── fonts/                Public Sans local + licencias
├── styles/utilities.css      Fuente para recompilar Tailwind
├── icons/                    Iconos PWA
└── datos/                    (local, ignorado por git) Excel de pruebas
```

No hay peticiones a CDNs ni a terceros: todo el paquete se sirve desde la propia carpeta y queda cacheado para uso sin conexión.

---

## Desarrollo y actualizaciones

- **Versión**: se declara en `sw.js` (`VERSION`) y debe coincidir con:
  - `<meta name="app-version" content="vX.Y.Z">` en `index.html`
  - las hojas enlazadas `assets/utilities.css?v=vX.Y.Z` y `assets/app.css?v=vX.Y.Z`
  - el comentario inicial de `assets/app.css` (`/* gpv-style:vX.Y.Z */`) y `--gpv-style-version`
  - Si algo no coincide, el service worker no se activa (protección contra mezclar versiones).
- Tras cambiar el HTML o CSS hay que subir la versión para que los móviles reciban la nueva caché.
- Las actualizaciones del service worker esperan confirmación para no interrumpir una visita en curso.
- Para regenerar utilidades Tailwind (si se añaden clases nuevas que no estén en `utilities.css`):

  ```
  npx --yes tailwindcss@3.4.19 -c tools/tailwind.config.cjs -i styles/utilities.css -o assets/utilities.css --minify
  ```

- Prueba local:

  ```
  python -m http.server 8000
  ```

  y abre `http://localhost:8000/`.

- Pruebas de la app (si existen en `tests/`):

  ```
  node --test tests/app.test.cjs
  ```

---

## Publicación

- Repositorio: https://github.com/manueldigimallorca-commits/GPV
- GitHub Pages se sirve desde la rama `main`, carpeta raíz (`/`), con `.nojekyll`.
- URL pública: https://manueldigimallorca-commits.github.io/GPV/

> **Importante:** los archivos de `datos/` (Excel reales) están en `.gitignore` y no deben subirse nunca al repositorio.

---

## Privacidad

- La cartera, los objetivos leídos del Excel, las notas, los rótulos y el historial se guardan solo en `localStorage` del navegador del dispositivo.
- No hay cuentas, servidores ni sincronización.
- La copia de seguridad (`.json`) se descarga localmente y se restaura solo si el usuario la importa.
- La app avisa si se carga un Excel de otro comercial en un dispositivo que ya tiene una cartera.

---

## Licencias de terceros

Ver `assets/vendor/LICENSE.txt`, `assets/vendor/SOURCES.txt`, `assets/vendor/TAILWIND-LICENSE.txt` y `assets/fonts/LICENSE.txt`. Incluye SheetJS CE (Apache-2.0), utilidades Tailwind CSS (MIT) y fuente Public Sans (SIL OFL 1.1).

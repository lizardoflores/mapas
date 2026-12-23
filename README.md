# Paradas en Ruta - Editor de POIs (v10)

## Cambios incluidos
1. **Columna izquierda permanente (`.left-sidebar`):** Mantiene siempre visibles en pantalla tanto el formulario de edición de POIs como el listado completo con filtros.
2. **Corrección de conexión a Firebase:**
   - Se cambió la importación del SDK de Firebase a la versión estable `11.6.1` (antes `13.5.1`).
   - Se añadió exclusión de `gstatic.com/firebasejs` en el Service Worker (`sw.js`).
   - Se agregó respaldo automático por room (`hacia-puerto-montt` y `hacia-la-serena`) en caso de que las reglas de seguridad de Firebase bloqueen la lectura de la raíz `/rooms` (`PERMISSION_DENIED`).
3. **Vista por defecto:** Google Maps Satélite + Roads (`lyrs=y`).
4. **Zoom máximo:** Al seleccionar un POI desde el mapa o desde la lista, se cargan sus datos en el editor y se hace zoom máximo (`maxZoom: 20`).

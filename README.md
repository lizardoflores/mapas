# Paradas en Ruta - PWA Colaborativa para Android (v3)

## Cambios incluidos
1. **Sentido simplificado:** Opciones exclusivas `Norte-Sur` y `Sur-Norte` en formulario y filtro superior.
2. **Rutas / Grupos predeterminados:** Lista desplegable con **Hacia Puerto Montt** (`hacia-puerto-montt`) y **Hacia La Serena** (`hacia-la-serena`), manteniendo soporte para códigos personalizados.
3. **Selector de 8 mapas base:** OpenStreetMap, Google Maps (Calles, Satélite + Calles, Satélite Puro), Esri Satélite, Carto Voyager, Carto Nocturno y OpenTopoMap.
4. **Menú unificado de Configuración (Engranaje):** Agrupa el selector de mapa base, la selección de ruta/grupo, el enlace de invitación y las herramientas de respaldo `.json` / `.kml`.

## Despliegue
1. Reemplace `index.html`, `manifest.json` y `sw.js` en su repositorio de GitHub Pages.
2. En su dispositivo Android, recargue la página **dos veces seguidas** para activar `sw.js` v3.

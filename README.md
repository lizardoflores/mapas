# Paradas en Ruta - Editor de POIs (v9)

## Cambios incluidos
1. Ventana de edición de POIs (`#persistentEditor`) siempre visible en pantalla.
2. Carga automática en tiempo real de todos los `rooms` presentes en Firebase (`rooms/{roomId}/paradas/{poiId}`).
3. Vista satelital híbrida de Google Maps (`lyrs=y`: satélite + roads) configurada por defecto.
4. Eliminado el flujo de creación de nuevos POIs (botón `+`, pulsación larga y formulario de alta).
5. Listado de POIs mantenido con filtros por room, tipo, sentido y búsqueda.
6. Al seleccionar un POI desde el mapa o la lista, sus datos se cargan directamente en la ventana de edición.
7. Al seleccionar un POI, el mapa realiza zoom máximo (`maxZoom: 20`) sobre su ubicación.

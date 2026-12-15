# Paradas en Ruta — edición móvil v4

PWA optimizada para teléfonos Android y iPhone. Se mantienen la estructura de datos, las rutas/grupos y la sincronización Firebase de la versión original.

## Mejoras
- Interfaz móvil con controles táctiles más grandes, superficies translúcidas y adaptación a las áreas seguras.
- Paneles inferiores con desplazamiento mejorado y altura adaptada a la pantalla.
- Cierre de paneles tocando el fondo, con Escape o botón Atrás del teléfono.
- Gestión de foco y atributos accesibles para los paneles.
- Campos de formulario con tamaño de texto que evita el zoom automático en iOS.
- Service Worker más tolerante: evita fallar al precargar recursos externos y mantiene Firebase y los mapas en red.
- Manifest actualizado para instalación como aplicación.

## Despliegue
1. Reemplazar `index.html`, `manifest.json` y `sw.js` en el repositorio publicado.
2. Publicar mediante HTTPS (por ejemplo, GitHub Pages).
3. Android: abrir en Chrome → menú → **Instalar aplicación** o **Añadir a pantalla de inicio**.
4. iPhone: abrir en Safari → Compartir → **Añadir a pantalla de inicio**.
5. Si ya estaba instalada la versión anterior, cerrar y volver a abrir la aplicación con conexión para actualizar el Service Worker.

## Consideraciones
- La geolocalización requiere permiso del navegador y HTTPS.
- La sincronización colaborativa requiere conexión a Internet.
- El mapa base requiere conexión; esta versión no descarga mapas completos para uso sin conexión.

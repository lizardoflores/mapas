# Paradas en Ruta - Edición Móvil Nativa (v8)

## Cambios incluidos en v8
1. **Separación total de hojas de estilo por ventana modal:**
   - **Lista de selección de POIs (`#listSheet`):** Namespace exclusivo `.poi-list-*` (`60vw` ancho x `70dvh` alto, alineado en la esquina inferior izquierda, con fuente ampliada).
   - **Agregar / Editar POI (`#createSheet`):** Namespace exclusivo `.poi-form-*` (ancho completo responsivo hasta `560px`, `border-radius: 26px 26px 0 0`, controles y botones independientes).
   - **Configuración (`#settingsSheet`):** Namespace exclusivo `.cfg-*` (ancho completo responsivo hasta `560px`, secciones y controles independientes).
   - **Confirmar Eliminación (`#deleteSheet`):** Namespace exclusivo `.del-modal-*`.
2. **Eliminación de regla residual:** Se eliminó la regla duplicada `.bottom-sheet` introducida en v7 que interfería con el dimensionamiento de los paneles modales.

# Paradas en Ruta - Edición Móvil Nativa (v4)

## Mejoras funcionales y de experiencia móvil (Android)
1. **Gestos nativos y navegación Android:** Cierre de paneles inferiores arrastrando hacia abajo (`swipe-to-dismiss`), soporte para el botón/gesto **Atrás** del sistema (`popstate`), bloqueo de recarga accidental (`overscroll-behavior: none`) y vibración háptica (`navigator.vibrate`).
2. **Tarjeta HUD "Más Cercana" en tiempo real:** Calcula automáticamente la parada filtrada más próxima a tu GPS, mostrando distancia en metros/kilómetros y botones directos de **Waze** y **Google Maps** a un toque.
3. **Modo Seguimiento GPS y Pantalla Activa (Wake Lock):** Mantiene la cámara centrada en el vehículo hasta que arrastres manualmente el mapa, más un botón superior para evitar que la pantalla se apague durante el viaje.
4. **Creación precisa por pulsación larga y edición completa:** Mantener presionado el mapa (550 ms) abre el formulario con anillo visual (evitando toques accidentales), autodetección de `Sentido` y opción para editar o compartir paradas existentes.
5. **Búsqueda y orden dinámico en lista:** Filtro instantáneo por nombre/km y alternancia entre orden por **KM** o **Distancia GPS**, con acceso directo a Waze por ítem.
6. **Service Worker Network-First (`v4`):** Actualiza `index.html` automáticamente al haber conexión sin requerir recargas dobles.

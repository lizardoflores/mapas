# Paradas en Ruta - PWA Colaborativa para Android

Aplicación web progresiva (PWA) para Android configurada con el proyecto Firebase `mapas-90c5f` y mapa base OpenStreetMap.

## 1. Contenido del Paquete
- `index.html`: Aplicación completa con credenciales Firebase integradas, listado interactivo de paradas (`Lista (N)`), filtros por `TIPO PARADA` y `SENTIDO`, sincronización en tiempo real y exportación `.json` / `.kml`.
- `manifest.json`: Configuración de instalación en pantalla de inicio en modo pantalla completa (`standalone`).
- `sw.js`: Service Worker (`v2`) con limpieza automática de caché anterior.
- `README.md`: Instrucciones de despliegue y verificación.

---

## 2. Verificación en Firebase Console (Reglas de Realtime Database)

1. Abra https://console.firebase.google.com/ y seleccione el proyecto **mapas-90c5f**.
2. Vaya a **Compilación > Realtime Database**.
3. Verifique que la URL en la cabecera sea `https://mapas-90c5f-default-rtdb.firebaseio.com`.
4. En la pestaña **Reglas**, asegúrese de que las reglas estén publicadas (botón **Publicar**) con permisos para `rooms`:
   ```json
   {
     "rules": {
       "rooms": {
         "$roomId": {
           ".read": true,
           ".write": true
         }
       }
     }
   }
   ```

---

## 3. Actualización en GitHub Pages

1. Suba y reemplace los archivos `index.html`, `manifest.json` y `sw.js` en la raíz de su repositorio de GitHub (`main`).
2. Espere 1 minuto a que GitHub Pages complete el despliegue.

---

## 4. Limpieza de Caché e Instalación en Android

1. Abra la URL de GitHub Pages en su navegador Android.
2. Recargue la página **dos veces seguidas** (la primera activa el Service Worker `v2` y elimina la versión anterior; la segunda carga el nuevo `index.html` con Firebase activo).
3. Verifique que el indicador superior izquierdo muestre el punto verde con `Grupo: ruta-chile`.
4. Si aún no la instaló como app, abra el menú del navegador y seleccione **Agregar a la pantalla principal / Instalar**.

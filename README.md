# Paradas en Ruta - PWA Colaborativa para Android

Aplicación web progresiva (PWA) diseñada exclusivamente para dispositivos móviles Android, con alojamiento gratuito en GitHub Pages y sincronización multiusuario en tiempo real mediante Firebase Realtime Database (Plan Spark gratuito).

## 1. Contenido del Paquete
- `index.html`: Interfaz móvil Android, mapa Leaflet/OpenStreetMap, formulario de paradas (`LUGAR`, `TIPO PARADA`, `KM`, `GPS`, `SENTIDO`), sincronización en la nube y exportación `.json` / `.kml`.
- `manifest.json`: Configuración de instalación en pantalla de inicio en modo pantalla completa (`standalone`).
- `sw.js`: Service Worker para caché de interfaz y funcionamiento offline con respaldo local.
- `README.md`: Guía de implementación y despliegue.

---

## 2. Configurar Sincronización Multiusuario (Firebase Spark - $0)

1. Ingrese a https://console.firebase.google.com/ con su cuenta de Google y cree un proyecto nuevo (Plan **Spark**, 100% gratuito).
2. En el menú lateral izquierdo, vaya a **Compilación > Realtime Database** y presione **Crear base de datos**.
3. Elija la ubicación más cercana y seleccione **Comenzar en modo de prueba** (habilita lectura y escritura inmediata por código de grupo).
   - *Nota de seguridad opcional:* En la pestaña **Reglas** de Realtime Database puede restringir el acceso por sala:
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
4. Vaya a **Configuración del proyecto** (ícono de engranaje arriba a la izquierda) > sección **Tus apps** > ícono Web (`</>`).
5. Registre la aplicación web y copie el bloque `firebaseConfig`.
6. Abra `index.html`, ubique las líneas `360–368` y reemplace los valores de `firebaseConfig` con los de su proyecto.

---

## 3. Despliegue Gratuito en GitHub Pages

1. Cree un repositorio público en GitHub (por ejemplo: `paradas-ruta`).
2. Suba los archivos `index.html`, `manifest.json` y `sw.js` en la carpeta raíz del repositorio (rama `main`).
3. Diríjase a **Settings > Pages**.
4. En **Source**, seleccione **Deploy from a branch**, elija la rama `main`, carpeta `/ (root)` y presione **Save**.
5. Espere 1 a 2 minutos. Su aplicación quedará publicada en:
   `https://<su-usuario>.github.io/<nombre-repositorio>/`

---

## 4. Instalación en Android (Sin Chrome)

Abra la URL publicada en el navegador de su dispositivo Android y siga la ruta correspondiente:

- **Brave:** Menú (`⋮`) > **Agregar a la pantalla principal** > **Instalar**.
- **Microsoft Edge:** Menú (`≡`) > **Agregar al teléfono** > **Instalar**.
- **Samsung Internet:** Menú (`≡`) > **Agregar página a** > **Pantalla de inicio**.
- **Firefox:** Menú (`⋮`) > **Instalar**.
- **Opera / Opera GX:** Menú (`⋮`) > **Pantalla de inicio**.

**Nota para Xiaomi / HyperOS:** Si el ícono no se crea automáticamente en el escritorio, abra **Ajustes > Aplicaciones > [Su navegador] > Otros permisos > Accesos directos en pantalla de inicio** y seleccione **Permitir siempre**.

---

## 5. Uso y Compartir Datos entre Usuarios

1. **Crear o unirse a un grupo:** Toque el botón superior derecho de **Grupo (ícono de personas)**, escriba su alias y un **Código de Grupo** (ejemplo: `ruta-sur-2026`) y presione **Aplicar y Conectar**.
2. **Invitar a otros dispositivos:** Dentro del mismo panel de grupo, presione **Compartir Enlace de Invitación (Android)** para enviarlo por WhatsApp. Al abrir ese enlace, el otro teléfono se conectará automáticamente a la misma sala.
3. **Registrar paradas:**
   - Presione **+ Agregar Parada** para usar su ubicación GPS actual, o toque directamente cualquier punto del mapa.
   - Complete **LUGAR**, **TIPO PARADA**, **KM**, **SENTIDO** (`Norte-Sur` o `Sur-Norte` desde Santiago) y **GPS** (acepta pegar coordenadas directamente desde Google Maps, ej. `-37.628405, -72.115413`).
4. **Respaldo y Google Earth / Maps:** Desde el menú superior derecho (`⋮`) puede exportar toda la base a `.json` o `.kml` (con metadatos extendidos de KM, Tipo y Sentido) o importar un archivo `.json` previo.

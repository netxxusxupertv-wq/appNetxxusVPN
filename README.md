# MisMods – Tienda de APKs para Android TV

App tienda roja y negra para Android TV. Mostrá tus mods en una grilla navegable con control remoto.

---

## Cómo instalar y compilar

### 1. Requisitos
- Android Studio (versión Hedgehog o superior)
- JDK 8 o superior
- Cuenta en GitHub (gratuita)

### 2. Abrir el proyecto
1. Abrí Android Studio
2. Seleccioná **File → Open**
3. Navegá a la carpeta `MisMods` y abrila

### 3. Subir tus APKs y el JSON a GitHub
1. Creá un repositorio nuevo en github.com (puede ser público o privado)
2. Subí el archivo `apps.json` que está en la raíz del proyecto
3. Subí tus archivos `.apk` a una carpeta `/apks/` del repo
4. Para cada APK en GitHub, copiá el link "Raw" del archivo
5. Pegá esos links en el campo `"apkUrl"` del `apps.json`

### 4. Conectar tu JSON a la app
1. Abrí `MainActivity.java`
2. Buscá esta línea al principio:
   ```
   private static final String APPS_JSON_URL = "https://raw.githubusercontent.com/...";
   ```
3. Reemplazá la URL por la URL **Raw** de tu `apps.json` en GitHub
   Ejemplo: `https://raw.githubusercontent.com/tunombre/tumirepo/main/apps.json`

### 5. Compilar la APK
1. En Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**
2. El APK generado queda en: `app/build/outputs/apk/debug/app-debug.apk`
3. Copiá ese APK a un pendrive e instalalo en tu Android TV

---

## Cómo agregar una nueva app al catálogo

Solo editá `apps.json` en GitHub y agregá un objeto nuevo:

```json
{
  "name": "Nombre de tu mod",
  "description": "Qué hace este mod",
  "version": "1.0.0",
  "category": "Video",
  "size": "35 MB",
  "apkUrl": "https://raw.githubusercontent.com/tunombre/repo/main/apks/tu_mod.apk",
  "iconUrl": ""
}
```

La tienda se actualiza sola la próxima vez que se abre. No necesitás recompilar la app.

---

## Estructura del proyecto

```
MisMods/
├── apps.json                          ← Tu catálogo de mods (subir a GitHub)
└── app/src/main/
    ├── AndroidManifest.xml            ← Permisos y configuración TV
    ├── java/com/mismods/store/
    │   ├── MainActivity.java          ← Pantalla principal
    │   ├── adapters/AppAdapter.java   ← Las cards del grid
    │   ├── models/AppItem.java        ← Modelo de datos
    │   └── utils/DownloadHelper.java  ← Sistema de descarga
    └── res/
        ├── layout/activity_main.xml   ← Layout del header + grid
        ├── layout/item_app_card.xml   ← Layout de cada card
        ├── values/colors.xml          ← Paleta rojo y negro
        └── drawable/                  ← Botones, bordes, íconos
```

---

## Requisitos del dispositivo

- Android TV con Android 5.0 o superior
- Conexión a internet para cargar el catálogo
- **Fuentes desconocidas habilitadas** en Configuración → Seguridad

---

## Habilitar instalación de APKs en el TV

En tu Android TV:
1. Configuración → Preferencias del dispositivo → Seguridad y restricciones
2. Activar **Fuentes desconocidas** para tu app MisMods
3. Confirmar cuando pregunte

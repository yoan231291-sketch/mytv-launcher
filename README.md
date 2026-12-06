# MyTV Launcher

Launcher para Fire TV / Android TV con **obras de arte de fondo que cambian solas** (pinturas de dominio público del Art Institute of Chicago y la National Gallery of Art de Washington) y acceso directo a Stremio, Netflix, Disney+, YouTube, Apple TV y Prime Video.

```
docs/            → la interfaz (GitHub Pages)  https://yoan231291-sketch.github.io/mytv-launcher/
docs/art.js      → lista de obras de arte del fondo
docs/cities.js   → apps del menú (edítalo aquí y la TV se actualiza sola)
android/         → app nativa: WebView a pantalla completa + abre apps reales
.github/workflows→ compila el APK y lo publica en Releases (tag "latest")
scripts/         → instalación en la TV por ADB (Wi-Fi)
```

## Instalar en la TV
1. TV: **Configuración → Mi Fire TV → Opciones de desarrollador → Depuración ADB: Sí**.
   (Si no ves "Opciones de desarrollador": Mi Fire TV → Acerca de → presiona OK 7 veces sobre el nombre.)
2. IP de la TV: **Mi Fire TV → Acerca de → Red**.
3. En la Mac: `./scripts/firetv-setup.sh <IP> --clean` y acepta el aviso en la TV.

Deshacer todo: `./scripts/firetv-setup.sh <IP> --restore`

## Control remoto
| Botón | Acción |
|---|---|
| ▲ ▼ | Obra anterior / siguiente |
| ◄ ► | Elegir app · OK la abre |
| ⏩ / ⏪ | Obra siguiente / anterior |
| ⏯ | Mostrar u ocultar el menú |
| ☰ | Todas las apps |
| Atrás | Ocultar menú / cerrar |

## Cómo funciona como inicio en Fire TV
Fire OS no permite cambiar el launcher. MyTV incluye un servicio de accesibilidad que detecta cuando aparece el inicio de Amazon (Home o encendido) y abre MyTV encima. No lee el contenido de la pantalla.

## Obras de arte
Una obra por minuto, en orden barajado sin repetir hasta ver todas. `docs/art.js` tiene la lista (id de imagen IIIF, título, artista, fecha).

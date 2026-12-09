# Soccer Stats ⚽

**Organiza torneos, equipos y partidos desde una sola plataforma.** Soccer Stats es una aplicación web adaptable a móviles y una app Android para administrar competiciones de fútbol y videojuegos, registrar resultados y consultar su evolución.

<p align="center">
  <a href="https://soccer-stats-api.onrender.com/"><strong>🌐 Abrir demo web</strong></a>
  ·
  <a href="https://soccer-stats-api.onrender.com/downloads/soccer-stats.apk"><strong>📱 Descargar APK</strong></a>
  ·
  <a href="https://github.com/luisrendcn/soccerstats-api"><strong>💻 Ver código</strong></a>
</p>

<p align="center">
  <img src="assets/cover.svg" alt="Ilustración de Soccer Stats: fútbol, torneos, equipos y resultados" width="100%" />
</p>

## Capturas de la aplicación

Estas capturas muestran vistas móviles de la interfaz en inglés. La instancia pública actual no tiene torneos, equipos ni partidos cargados, por eso las listas aparecen vacías. Por privacidad, oculté el teléfono de contacto que aparecía en las capturas de inicio y solicitud de acceso. La captura repetida de torneos se incluye una sola vez.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/public-dashboard.png" alt="Inicio público de Soccer Stats" width="230" /><br /><sub>Inicio público</sub></td>
    <td align="center"><img src="assets/screenshots/tournaments-empty.png" alt="Vista de torneos sin registros" width="230" /><br /><sub>Torneos</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/teams-empty.png" alt="Vista de equipos sin registros" width="230" /><br /><sub>Equipos</sub></td>
    <td align="center"><img src="assets/screenshots/role-request.png" alt="Formulario para solicitar un rol en la app" width="230" /><br /><sub>Solicitud de acceso y registro de equipo</sub></td>
  </tr>
</table>
## El problema que resuelve

En torneos comunitarios o amateur, la información suele quedar repartida entre hojas de cálculo, chats y publicaciones: quién juega, cuándo se juega, cómo quedó el partido y cómo va la tabla. Esto dificulta mantener los datos al día y compartir una referencia común para participantes y espectadores.

Soccer Stats reúne esa gestión en una aplicación: los organizadores administran competiciones, equipos y encuentros; quienes visitan la web pueden consultar la información pública desde el navegador, sin instalar nada ni iniciar sesión.

## Qué permite hacer

- Crear torneos de fútbol o de videojuegos, con formato de liga o eliminación clásica tipo Copa del Mundo.
- Registrar equipos y sus plantillas de jugadores.
- Programar partidos, consultar el calendario y llevar el registro de resultados.
- Consultar tablas de posiciones y detalles de cada torneo.
- Asociar canales y transmisiones de Twitch a torneos de videojuegos.
- Solicitar acceso con un rol de trabajo. Los administradores pueden revisar solicitudes y gestionar usuarios; las acciones disponibles dependen del rol aprobado.
- Usar la interfaz en español o inglés.

## Prueba la aplicación

- **Demo web:** [soccer-stats-api.onrender.com](https://soccer-stats-api.onrender.com/)
- **Torneos:** [abrir la sección de torneos](https://soccer-stats-api.onrender.com/tournaments)
- **Descarga Android:** [APK disponible, versión 1.0.22 (versionCode 23)](https://soccer-stats-api.onrender.com/downloads/soccer-stats.apk)
- **Todas las versiones y notas:** [GitHub Releases](https://github.com/luisrendcn/soccerstats-api/releases)

### Instalar en Android

1. Abre el enlace del APK desde un dispositivo Android o escanea este QR.
2. Descarga el archivo y ábrelo desde las notificaciones o la carpeta de descargas.
3. Si Android lo solicita, permite la instalación para el navegador o gestor de archivos que abrió el APK y continúa.

<p align="center">
  <a href="https://soccer-stats-api.onrender.com/downloads/soccer-stats.apk">
    <img src="assets/qr-install.png" alt="Código QR para descargar Soccer Stats para Android" width="220" />
  </a><br />
  <sub>Escanea para descargar Soccer Stats v1.0.22 para Android.</sub>
</p>

> La instalación móvil se distribuye como APK desde el servidor del proyecto; no está publicada en Google Play. La demo está alojada en un plan gratuito y puede tardar un poco en responder después de un periodo sin visitas. En este momento la instancia pública no tiene torneos ni equipos cargados, por eso esas secciones muestran estados vacíos.

## Tecnologías

| Capa | Tecnologías |
| --- | --- |
| Interfaz web | React 18, TypeScript, Vite, Tailwind CSS, Radix UI |
| Datos en el cliente | TanStack Query, React Hook Form, Zod |
| Servidor y API | Node.js 22, Express, TypeScript |
| Persistencia | PostgreSQL en Neon, Drizzle ORM |
| Sesión y autenticación | Passport.js, express-session |
| Aplicación Android | Capacitor 8 sobre el cliente web |
| Visualización | Recharts |

## Cómo se conectan las partes

```mermaid
flowchart LR
    V[Visitante en navegador] --> W[Cliente React / Vite]
    A[App Android] --> W
    W -->|API HTTP| S[Servidor Express]
    S --> D[(PostgreSQL en Neon)]
    S --> T[Integración de transmisiones Twitch]
```

El mismo cliente web funciona en escritorio y móvil. Para Android, Capacitor lo empaqueta como aplicación nativa y la app consulta el backend publicado.

## Ejecutar en local

Requiere Node.js 22 y una base de datos PostgreSQL configurada.

```bash
npm ci
```

Copia `.env.example` como `.env`, completa las variables necesarias para tu entorno (incluida la conexión a la base de datos) y arranca el servidor de desarrollo:

```bash
npm run dev
```

Guías del proyecto: [despliegue](DEPLOYMENT.md) · [compilar APK](README_APK.md) · [configurar Android](APK_GUIDE.md).

## Versión Android

El backend anuncia y sirve Soccer Stats 1.0.22 (versionCode 23). El historial de [GitHub Releases](https://github.com/luisrendcn/soccerstats-api/releases) aún conserva como último tag la versión 1.0.5, anterior a este APK.

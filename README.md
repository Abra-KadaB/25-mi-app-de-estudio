# EST25 - Mi App de Estudio

App de estudio de la Escuela Secundaria Técnica #25, basada en el Programa Sintético Fase 6 (SEP). Áreas: Alumnos, Maestros y Directivos.

Proyecto de Miguel Angel Ortega Almazan. Director: Carlos Silva Gonzales.

En vivo: https://abra-kadab.github.io/25-mi-app-de-estudio/

## Qué incluye

- Portada con escudo EST25 y logo DGEST; selector de áreas Alumnos / Maestros / Directivos (Maestros y Directivos con contraseña, cambiable desde Directivos → Gestión).
- Alumnos: Mi semana (anillo de avance %, semanas 1–40, grados 1º–3º), Explorar y Mi avance. Campos formativos con color propio: Lenguajes, Saberes y Pensamiento Científico, Ética, Naturaleza y Sociedades, y De lo Humano y lo Comunitario.
- Maestros: Dejar tarea (se guarda en el dispositivo con localStorage).
- Directivos: Tablero, Gestión (contraseñas, GA4 pendiente) y Ruta de actualización hacia 2030.
- PWA instalable: `manifest.webmanifest`, ícono EST25 (`icon.svg`) y service worker básico (`sw.js`) para uso sin conexión. Botón «Descargar / Instalar en mi móvil» (Android: instalador del navegador; iPhone: Compartir → Añadir a pantalla de inicio).

# Flawless Dance Company — URBAN ENERGY

## Decisión
Sitio de una sola página, sin backend, con el sitio público y un panel administrativo de demostración en el mismo `index.html`. La web pública funciona en GitHub Pages; la administración persiste en `localStorage` y no es infraestructura segura.

## Arquitectura
- **Fuente de verdad del build:** `/tmp/opencode/flawless/parts/` (CSS, HTML y JS por módulos). No forma parte del despliegue.
- **Ensamblado:** `python3 /tmp/opencode/flawless/parts/build.py` genera `index.html`.
  - Sin flags: incrusta logo y fotos WebP como data URIs (modo publicación).
  - `--dev`: deja rutas relativas a `images/` para iterar en local.
- **Imágenes:** 9 fotos reales optimizadas a WebP en `/tmp/opencode/flawless/opt/` (≈950 KB en total). Se referencian desde clases `.ph-*` y `.logo-img`; el build reemplaza las URLs por base64.
- **Tipografía:** Anton y Space Grotesk desde Google Fonts, con fallbacks del sistema.
- **Sin dependencias:** no GSAP, Lenis ni frameworks. Animaciones con CSS e IntersectionObserver.

## Datos de la demo
- Clave `localStorage`: `flawless_urban_2026_v2`.
- Migración desde `fdc_demo_v1`; eventos sin estado se normalizan a `published`.
- Entidades: `students` (con `guardians[]` y tallas), `auth` por ID de estudiante, `staff`, `events`, `comms`, `leads`.
- Eventos con `status: published | draft`; solo los publicados y futuros aparecen en la agenda pública.
- Los datos iniciales son ficticios. No ingresar información real de menores.

## Identidad y contenido
- Carbón `#111111`, hueso `#F5F1E9`, verde ácido `#D7FF00`, naranja `#FF4B24`, violeta `#7455FF`; rojo real del logotipo `#E11D2E`.
- Se conserva el logotipo real y las fotos entregadas por la academia.
- El equipo muestra a Edwin y Danilo como profesores, con sus fotografías reales confirmadas. Las trayectorias y especialidades se mantienen marcadas como pendientes; no se inventaron datos biográficos.
- La vista Equipo del panel de demostración usa los mismos nombres, con teléfono, correo y horario ficticios señalados en las observaciones de cada registro.
- Contenido de eventos, horarios y valores marcado como demostración.

## Panel administrativo
- El resumen de autorizaciones del panel general usa un donut SVG con separación entre estados y un centro aislado para el porcentaje verificado. La leyenda muestra estado, cantidad y porcentaje; los colores son semánticos: verde verificado, azul firmado, ámbar aceptado y rojo pendiente.
- El bloque se adapta por el ancho real de la tarjeta con `@container`: composición horizontal en tarjetas amplias y vertical en móvil. En pantallas menores de 360 px se oculta el contador secundario de registros para preservar la legibilidad.
- El `aria-label` del gráfico resume los cuatro conteos y se recalcula con los datos de `localStorage`; al cambiar una autorización y volver al panel, el resumen se actualiza sin alterar las cantidades.

## Límites y siguiente fase
La demo no tiene autenticación, permisos, cifrado, auditoría ni copias de seguridad. Para producción se requiere backend, base de datos, roles, integración oficial de WhatsApp/correo, política de tratamiento de datos y revisión legal. Antes de publicar deben verificarse las autorizaciones de imagen de todas las personas fotografiadas, en especial menores.

El `og:image` usa una ruta relativa; al desplegar en un dominio definitivo debe reemplazarse por una URL absoluta para previsualizaciones sociales correctas.

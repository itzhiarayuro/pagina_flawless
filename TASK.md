# TASK — Rediseño Flawless Dance Company (URBAN ENERGY)

## Objetivo
Reemplazar la página de la academia por una experiencia de una sola página, autocontenida y publicable en GitHub Pages, con sitio público y panel administrativo de demostración.

## Criterios de aceptación
- [x] Un único `index.html` con HTML semántico, CSS y JS embebidos; sin backend ni archivos requeridos en tiempo de ejecución.
- [x] Fotos reales de la academia optimizadas e incrustadas; logotipo real conservado.
- [x] Dirección de arte carbón / hueso / verde ácido / naranja / violeta; Anton + Space Grotesk.
- [x] Secciones públicas: hero, academia, programas, galería con lightbox, equipo, agenda con calendario y filtros, formulario de interés, footer.
- [x] Panel demo: dashboard, estudiantes, familias, equipo, autorizaciones, eventos con borrador/publicado, comunicaciones, sistema (respaldo/importación/limpieza).
- [x] El estado publicado/borrador de un evento se refleja de inmediato en la web pública.
- [x] Botón ADMIN visible y táctil en todos los anchos, incluso con el menú móvil abierto.
- [x] Sin desbordamiento horizontal de 320 a 1920 px; tablas convertidas a tarjetas en móvil; modales adaptables.
- [x] Navegación por teclado, foco visible, `prefers-reduced-motion`, validación, confirmaciones y estados vacíos.
- [x] Contenido provisional claramente marcado; no se inventaron nombres ni perfiles de docentes.
- [x] Advertencias de tratamiento de datos de menores (Ley 1581 de 2012) y distinción explícita entre demo local y producción segura.

## Equipo docente
- [x] Edwin y Danilo aparecen en la sección “El equipo detrás del movimiento” con sus fotografías reales.
- [x] Ambos se presentan como profesores; trayectorias y especialidades quedan marcadas como pendientes sin inventar información.
- [x] Composición de dos tarjetas con desplazamiento editorial en escritorio y apilado limpio en móvil.
- [x] La vista Equipo del panel de demostración incluye a Edwin y Danilo como profesores, con contacto y horario marcados como ficticios.

## Rediseño del resumen de autorizaciones
- [x] Donut SVG con centro legible, sin solapamiento entre porcentaje, etiqueta y gráfico.
- [x] Leyenda con indicador, estado, cantidad y porcentaje; colores semánticos consistentes.
- [x] Composición horizontal en escritorio y vertical en móvil, sin desbordamiento entre 320 y 1920 px.
- [x] Conteos y porcentajes calculados desde los datos existentes; actualización verificada tras cambiar una autorización.

## Verificación
Pruebas automatizadas con Playwright/Chromium en 320, 360, 375, 390, 430, 768, 1024, 1280, 1440 y 1920 px, más pruebas de CRUD, formulario público, modales, menú y `file://`. Resultado: sin errores de consola ni desbordamiento.

## Fuera de alcance
Autenticación real, base de datos compartida, firma electrónica, envío automático de WhatsApp/correo, pagos y cumplimiento legal certificado.

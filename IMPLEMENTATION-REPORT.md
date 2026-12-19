# CTF Writeups · Etapa 1

18 de diciembre de 2026 · Rama local `main` · Base limpia `0ed5ff1ca969370cce110acc21c3c8cea9c3fd40`

[Inicio a 1440 px](docs/etapa-1/after-home-1440.png) · [Inicio a 390 px](docs/etapa-1/after-home-390.png) · [Lectura a 320 px](docs/etapa-1/after-report-320.png)

La portada presenta un archivo de retos con una ilustración topográfica original y las cubiertas completas de las máquinas. Los informes reservan el ancho de lectura para las evidencias y sitúan el índice a la derecha en escritorio. La marca VA, los destinos, los SVG de Lucide y la interacción de «Sitios» siguen el sistema de VillaArreola. La propuesta visual de CTF queda disponible para revisión.

## Alcance y resultados

| Hallazgo | Cambio y comprobación local |
| --- | --- |
| T1 | Las ocho rutas del sitemap local abren con 200 y canónico propio. Se conservan inicio, THM, los tres informes y `/ctf/otro-reto`. HTB enlaza la página independiente de prueba sin contarla entre las fichas. CiberLabs explica que aún está vacío. Una URL desconocida devuelve 404 con `noindex`. |
| T2 | Una cabecera, un `main`, un h1 y un pie en las nueve páginas. Salto al contenido, zoom habilitado, una columna móvil, espacio para la barra inferior del catálogo y navegación por anclas con índice plegable. Se comprobó que las secciones quedan bajo la cabecera. |
| T3 | En la base, con Skypack bloqueado y también al permitirlo, `zzzzzz` dejaba las tres fichas visibles. Falló la carga del módulo secundario. El filtro local busca título, plataforma, resumen y etiquetas. En inicio y THM, OSINT devuelve tres resultados, W1seGuy uno y `zzzzzz` ninguno. Limpiar devuelve las tres fichas y el foco al campo. Los enlaces y el índice funcionan sin JavaScript. |
| T4 | Las fechas de la colección usan UTC. «Otro reto» carecía de fecha editorial y se eliminó la fecha de compilación como supuesta publicación. Se probaron el recurso de respaldo de portada, los metadatos sociales y las integraciones opcionales. |

Se verificaron por HTTPS los destinos de Knowledge Base, Cheatsheets, HomeLab, Portfolio y GitHub con 200 y título esperado. LinkedIn respondió 999 a la consulta automática. Se conservó la URL del perfil usada en Portfolio. Las comprobaciones de las páginas modificadas corresponden exclusivamente a la versión local.

## Contenidos y servicios

- Los árboles Git de `src/content` y `public/images` siguen intactos, con identificadores `95f8edbbf2d01a1f2d86c12dd0a2519d4481ba71` y `1f17564d38eba79ebd9908cf6c46b0e44f16101e`. El texto de los tres artículos coincide al normalizar espacios y excluir controles. También coinciden sus enlaces, número de imágenes y los 41 identificadores no vacíos. Al presentar el HTML se ajustaron los encabezados vacíos, el texto alternativo y las mayúsculas de `BricksHeist-0.webp`.
- Sin identificadores configurados, la compilación local omite los scripts de terceros y el contenedor de comentarios. Una compilación temporal con `PUBLIC_GA_MEASUREMENT_ID` y `PUBLIC_CUSDIS_APP_ID` ficticios con formato válido permitió verificar la inicialización de GA4 y los cuatro hilos de Cusdis, con el slug original como `data-page-id` y URL canónica. La prueba con respuestas simuladas interceptó cinco cargas de GA4 y cuatro de Cusdis. No se enviaron comentarios ni se validó la recepción de datos en cuentas reales.
- Se conservaron el flujo de publicación existente, los Markdown, los recursos originales y los scripts de Notion. Sin sincronización de Notion, cambios de Etapa 2 ni despliegue. El piloto opcional de botón de copia por sección queda fuera de esta entrega. El índice ofrece enlaces normales a cada sección.

## Pruebas

`npm run build` generó nueve páginas. El verificador Astro 0.9.12 ejecutado desde un directorio temporal con la configuración estricta de Astro y los tipos generados revisó 17 archivos sin errores ni advertencias. El build mostró el aviso de Browserslist sobre datos antiguos.

Playwright 1.66.1 en Windows, Chromium 161 y Firefox 162 sin interfaz. Sin desbordamiento horizontal del documento a 320 × 480, 390 × 844, 640 × 360, 720 × 450, 768 × 1024, 844 × 390, 1024 × 768 y 1440 × 900. Se verificaron teclado, Escape, Ctrl+K, enlaces directos, movimiento reducido, almacenamiento restringido y navegación sin JS. Chromium también se probó a 320 px con DPR 2, 120 ms de latencia y 130 kB/s, portadas fallidas y copia de texto de prueba con selección manual al denegar el portapapeles. Windows normaliza los saltos de línea a CRLF.

axe-core 4.14.1 en Chromium a 320 y 1440 px sobre las nueve páginas. Cero fallos graves o críticos en las reglas ejecutadas. No se evaluaron lector de pantalla, Safari/iOS físico, zoom nativo, estudios con participantes ni métricas de campo.

## Comparación local

Tras observar variabilidad en las cargas de Astro Preview, se repitió la comparación alternando el orden de las dos versiones en servidores locales idénticos sin compresión. Chromium 161, 1440 × 900, DPR 1, tema oscuro, terceros bloqueados, CPU y red sin limitar. Cinco contextos fríos por versión y plantilla, con una segunda visita en caliente por contexto. Mediana y rango en milisegundos de `loadEventEnd`. Las capturas enlazadas corresponden al mismo catálogo con servicios externos bloqueados.

| Vista | HTML en bytes antes → después | Fría antes → después | Caliente antes → después | 1440 px | 320 px |
| --- | --- | --- | --- | --- | --- |
| Inicio | 22 925 → 19 292 | 50 (49–143) → 49 (19–64) | 17 (12–19) → 16 (15–17) | [Antes](docs/etapa-1/before-home-1440.png) · [Después](docs/etapa-1/after-home-1440.png) | [Antes](docs/etapa-1/before-home-320.png) · [Después](docs/etapa-1/after-home-320.png) |
| THM | 34 856 → 19 236 | 49 (48–51) → 46 (23–48) | 17 (16–18) → 17 (14–18) | [Antes](docs/etapa-1/before-thm-1440.png) · [Después](docs/etapa-1/after-thm-1440.png) | [Antes](docs/etapa-1/before-thm-320.png) · [Después](docs/etapa-1/after-thm-320.png) |
| W1seGuy | 19 608 → 22 623 | 69 (16–76) → 75 (72–81) | 25 (24–26) → 16 (15–19) | [Antes](docs/etapa-1/before-report-1440.png) · [Después](docs/etapa-1/after-report-1440.png) | [Antes](docs/etapa-1/before-report-320.png) · [Después](docs/etapa-1/after-report-320.png) |
| 404 | 17 300 → 9 047 | 57 (56–62) → 32 (17–35) | 14 (13–16) → 12 (9–14) | [Antes](docs/etapa-1/before-missing-1440.png) · [Después](docs/etapa-1/after-missing-1440.png) | [Antes](docs/etapa-1/before-missing-320.png) · [Después](docs/etapa-1/after-missing-320.png) |

El JS incluido en HTML pasa de 284 a 1 926 bytes en los catálogos y de 427 a 2 565 en W1seGuy. La versión anterior dependía de un módulo externo bloqueado durante la medición. Ahora el HTML incluye el comportamiento local y los enlaces del índice. La lectura carga 23 324 bytes adicionales de Fira Code en WOFF2 local. El LCP mediano en frío pasó de 80 a 68 ms en ambos catálogos, de 108 a 104 ms en W1seGuy y de 96 a 44 ms en 404. El CLS máximo observado en esta serie fue 0,051. Son mediciones locales breves.

La búsqueda a 320 px alcanzó un p95 de 34 ms en inicio y 34,3 ms en THM en Chromium, y 9 ms en ambas vistas en Firefox. Se midieron 30 entradas por vista desde el evento hasta el segundo frame. La búsqueda original sin módulo operativo carecía de un resultado comparable.

## Revisión y reversión

Para revisar el sitio con el contenido local se puede ejecutar `npm run build` y después `npm run preview`. Para revertir esta entrega, retirar únicamente los cambios de esta revisión en CTF, restaurar las plantillas y el manifiesto de dependencias del corte inicial y recompilar con los mismos contenidos. Comprobar otra vez las rutas y los enlaces entrantes.

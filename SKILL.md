---
name: reportes-tecnicos-corporativos
description: Genera manuales técnicos, informes de ingeniería y reportes corporativos sobrios en formato de publicación editorial (sin estética de plantilla web ni "AI slop").
---

# Reportes y Manuales Técnicos Corporativos

Usa esta guía cada vez que debas redactar y maquetar un manual técnico, informe de sistemas, especificación o reporte corporativo destinado a imprimirse o distribuirse en PDF.

## 1. Tono y Redacción (Cero estilo blog o tutorial)

Voz impersonal y técnica: Redacta en tercera persona o infinitivo ("Configurar el tipo...", "El procedimiento valida..."). Nunca tutees al lector ("No necesitas...", "tu módulo", "tu pantalla").

Títulos sobrios: Evita encabezados promocionales o conversacionales ("Cómo funciona en 4 pasos", "Así llega al celular", "Código listo para copiar", "Reglas rápidas"). Sustitúyelos por títulos descriptivos ("Propósito y flujo general", "Ejemplos de implementación T-SQL", "Reglas operativas y diagnóstico").

Precisión terminológica: Elimina adjetivos de relleno ("rápida", "inmediato", "sencillo", "directa") y anglicismos informales ("custom" → "personalizado", "switch" → "control", "badge" → "etiqueta").

Sin guiones largos decorativos (—): No uses guiones largos en encabezados, subtítulos ni pies de página.

## 2. Estructura del Documento

Encabezado superior limpio: Logotipo institucional a la izquierda y únicamente el Mes y Año (ej. Diciembre 2026) a la derecha. Sin textos largos de departamento ni versiones amontonadas arriba.

Bloque de título: Título principal conciso y subtítulo descriptivo de una sola línea.

Ficha técnica compacta: Tabla breve estilo especificación (Sistema, Punto de entrada, Consola, Audiencia, etc.) integrada al inicio, sin crear una portada vacía aparte.

Secciones numeradas: Numeración limpia con dos dígitos (01, 02, 03...) en color de acento institucional, seguida del título sin líneas divisorias largas debajo.

Flujo natural: No fuerces "una sección por página" ni encojas imágenes para encajar en una sola hoja; deja que el contenido fluya de forma natural.

## 3. Reglas Visuales y de Maquetación (Anti "AI Slop")

Tipografía: Sans-serif corporativa limpia (Segoe UI, Calibri, Helvetica Neue, Arial, sans-serif) para títulos y cuerpo (11pt, interlineado 1.5). Fuente monoespaciada (Consolas, Courier New) para código y parámetros (9.5pt).

Paleta sobria: Fondo blanco puro (#FFFFFF), texto negro/grafito (#09090B / #27272A), grises neutros (#52525B, #E4E4E7, #F4F4F5) y un único color de acento institucional discreto (ej. azul petróleo #0F4C5C) reservado para numeración de secciones, subtítulos de nivel 3 y código en línea.

Cero estética SaaS / web:

Prohibido usar tarjetas redondeadas con sombras (box-shadow: none).

Prohibido usar píldoras de color (PASO 1, etiquetas redondeadas) o cajas resaltadas en dorado/beige.

Prohibido colocar líneas horizontales largas (border-bottom) debajo de cada título de sección.

Prohibido usar barras gruesas de color a la izquierda de bloques de código o notas.

Tablas estilo publicación (Booktabs):

Borde superior e inferior sólido (1.5px solid #18181B).

Encabezado con fondo gris muy suave (#F4F4F5) y texto oscuro en negrita (evitar encabezados azul oscuro pesados).

Separadores horizontales finos (1px solid #E4E4E7) entre filas y sin bordes verticales innecesarios.

Diagramas de flujo: Representar procesos paso a paso en una cuadrícula sobria de columnas con líneas finas y etiquetas tipográficas limpias (PASO 01, PASO 02...), nunca con tarjetas flotantes.

Bloques de código y notas: Fondo gris claro (#F4F4F5), borde fino completo (1px solid #E4E4E7), sin barras de título decorativas encima del bloque.

Imágenes y capturas:

Conservar siempre la relación de aspecto natural (width: 100%; height: auto;).

Añadir borde fino (1px solid #D4D4D8), subtítulo breve debajo de cada captura y pie de figura numerado (Figura 1., Figura 2....).

Criterio de tamaño según legibilidad: evaluar cada captura antes de decidir su disposición. Una captura de escritorio con interfaz densa, texto pequeño o tablas no debe colocarse al lado de otra imagen ni reducirse hasta volverse ilegible; va sola a ancho completo o en una fila propia. Solo agrupar capturas en cuadrículas (escritorio en 2 columnas, móviles verticales en filas de 3 columnas) cuando a ese tamaño el contenido principal siga siendo legible: diálogos simples, pantallas con poco texto o pasos visuales claros. Si al agrupar una captura pierde legibilidad, separarla, usar menos columnas (2 o 1) o una fila por imagen. La legibilidad prevalece sobre la simetría de la cuadrícula.

## 4. Veracidad de los datos y referencias

No inventar datos bajo ninguna circunstancia:

No inventar códigos de documento, versiones, fechas de vigencia, autores ni numeración de control (por ejemplo "MAN-DEV-NOTIF-002 | Versión 1.0 (vigencia 30 de diciembre de 2026)") si no fueron proporcionados. Si la ficha técnica requiere un campo sin dato confirmado, omitir la fila o marcarlo como "Pendiente"; nunca rellenarlo con valores plausibles.

No escribir marcadores ni rutas internas de archivos adjuntos en el documento (por ejemplo "@pasted-image-1.png", "pasted-image-1.png", rutas locales o hashes). Las imágenes se insertan como figuras reales con su pie numerado; si el archivo no está disponible, omitir la captura e indicarlo al usuario, sin citar el marcador.

Toda cifra, fecha, nombre de servidor, usuario, ruta o identificador debe provenir de la solicitud o de una fuente verificada. Ante datos faltantes, usar estados explícitos como "No aplica" o "Pendiente", no ejemplos inventados.

Antes de entregar, revisar el documento final para confirmar que cada dato y cada figura corresponde a información real.

## 5. Lista de Verificación antes de Entregar

[ ] ¿El encabezado superior muestra solo el logo y Mes Año?

[ ] ¿Se eliminó todo tuteo, tono de tutorial y relleno verbal?

[ ] ¿Hay cero sombras, cero tarjetas redondeadas y cero líneas largas bajo los títulos?

[ ] ¿Todas las tablas usan estilo booktabs con encabezados grises limpios?

[ ] ¿Cada grupo de capturas tiene su pie de figura numerado y tamaño legible?

[ ] ¿La ficha técnica contiene solo datos reales, sin códigos, versiones ni vigencias inventadas?

[ ] ¿Se eliminaron marcadores de archivos adjuntos como @pasted-image-1.png?

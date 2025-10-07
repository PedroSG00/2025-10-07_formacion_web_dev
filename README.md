---
# Teoría y Documentación de HTML Semántico (basado en index.html)

Este documento explica de forma teórica y didáctica las etiquetas HTML empleadas en el proyecto, su función, y las buenas prácticas de semántica web.

---

# 💻 Formación Web Dev – HTML
**Fecha:** 07/10/2025  


## 1. Estructura básica de un documento HTML

- `<!DOCTYPE html>`: Define el tipo de documento y la versión de HTML (HTML5).
- `<html lang="es">`: Elemento raíz. El atributo `lang` indica el idioma principal del contenido.
- `<head>`: Contiene metadatos, título, enlaces a recursos externos (favicon, CSS, scripts), codificación (`<meta charset>`), y configuración de viewport para responsive.
- `<body>`: Todo el contenido visible de la página web.

---

## 2. Etiquetas semánticas principales

- `<header>`: Encabezado de la página o sección. Suele contener el logo, título, menú de navegación, etc.
- `<nav>`: Zona de navegación. Agrupa enlaces de navegación principales.
- `<main>`: Contenido principal único de la página. Solo debe haber uno por documento.
- `<section>`: Agrupa contenido relacionado temáticamente. Útil para dividir el contenido en bloques lógicos.
- `<article>`: Contenido independiente y autocontenible (ej: una experiencia laboral, un post, un producto).
- `<footer>`: Pie de página. Incluye información de contacto, derechos de autor, enlaces secundarios, etc.

**Ventajas de la semántica:**
- Mejora la accesibilidad (lectores de pantalla, navegación por teclado).
- Facilita el SEO (los buscadores entienden mejor la estructura).
- Hace el código más legible y mantenible.

---

## 3. Etiquetas de texto y contenido

- `<h1>`, `<h2>`, `<h3>`...: Encabezados jerárquicos. Solo debe haber un `<h1>` por página.
- `<p>`: Párrafo de texto.
- `<strong>`: Da importancia semántica al texto (no solo negrita visual).
- `<em>`: Enfatiza el texto (no solo cursiva visual).
- `<a>`: Enlace. Puede ser interno (ancla) o externo (con `target="_blank"`).
- `<ul>`, `<li>`: Listas no ordenadas y sus elementos.

---

## 4. Etiquetas genéricas y de agrupación

- `<div>`: Contenedor genérico de bloque. Útil para agrupar elementos cuando no hay una etiqueta semántica más adecuada. No aporta significado por sí mismo.
- `<span>`: Contenedor genérico en línea. Sirve para aplicar estilos o scripts a partes concretas de un texto.

**Recomendación:**
Usar `<div>` y `<span>` solo cuando no exista una etiqueta semántica específica para el caso.

---

## 5. Imágenes y recursos

- `<img>`: Inserta imágenes. Usar siempre los atributos `alt` (accesibilidad) y `title` (información adicional).
- `<link rel="icon">`: Define el icono de la pestaña (favicon).

---

## 6. Comentarios en HTML

Los comentarios (`<!-- ... -->`) ayudan a documentar el código y a separar visualmente las secciones. No se muestran en la web.

---

## 7. Buenas prácticas de HTML semántico

- Usar etiquetas semánticas siempre que sea posible.
- Mantener una jerarquía clara de encabezados (`<h1>`, `<h2>`, ...).
- Separar el contenido en secciones lógicas y autocontenidas.
- Añadir descripciones alternativas a las imágenes (`alt`).
- Utilizar comentarios para explicar partes complejas o educativas.
- Evitar el abuso de `<div>` y `<span>`.
- Validar el HTML para evitar errores de estructura.

---

## 8. Accesibilidad y SEO

- El uso correcto de etiquetas semánticas mejora la experiencia de usuarios con discapacidad.
- Los motores de búsqueda comprenden mejor el contenido y la estructura.
- Los atributos como `alt`, `title`, y el uso de enlaces descriptivos son fundamentales.

---

## 9. Recursos recomendados

- [Documentación HTML MDN](https://developer.mozilla.org/es/docs/Web/HTML)

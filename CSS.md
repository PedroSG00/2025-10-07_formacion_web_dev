# Introducción a CSS: Clases, IDs y Buenas Prácticas

Este documento es una guía básica para comenzar a trabajar con CSS, centrándose en el uso de clases, IDs, la prioridad de las reglas y la selección de elementos anidados.

---

## 1. ¿Qué es una clase en CSS?

- Se define con un punto (`.`) seguido del nombre de la clase.
- Se usa para aplicar estilos a uno o varios elementos.
- Ejemplo:

```css
.titulo {
  color: blue;
  font-size: 2rem;
}
```

```html
<h2 class="titulo">Soy un título</h2>
```

---

## 2. ¿Qué es un ID en CSS?

- Se define con una almohadilla (`#`) seguida del nombre del ID.
- Debe ser único en la página (solo un elemento por ID).
- Ejemplo:

```css
#principal {
  background-color: #f0f0f0;
}
```

```html
<div id="principal">Contenido principal</div>
```

---

## 3. Buenas prácticas

- Usa clases para estilos reutilizables y IDs solo para elementos únicos.
- No repitas el mismo ID en varios elementos.
- Nombra las clases e IDs de forma descriptiva y en minúsculas (ej: `.boton-primario`).
- Evita usar estilos en línea (en el atributo `style`).
- Separa el CSS en archivos externos siempre que sea posible.

---


## 4. Prioridad de las reglas (Especificidad)

- Si varios estilos aplican a un mismo elemento, se sigue esta prioridad:
  1. Estilos en línea (`style="..."`) – más fuerte
  2. IDs (`#ejemplo`)
  3. Clases y atributos (`.clase`, `[type="text"]`)
  4. Elementos (`div`, `h1`, etc.)
- Si hay empate, gana la regla que aparece más abajo en el CSS.

---

## 5. ¿Está tu CSS enlazado al HTML?

Antes de empezar a escribir reglas, asegúrate de que tu archivo CSS está correctamente enlazado al HTML con una línea como esta dentro del `<head>`:

```html
<link rel="stylesheet" href="./css/style.css">
```

Si el CSS no está enlazado, los estilos no se aplicarán. Puedes comprobarlo haciendo cambios simples (por ejemplo, cambiar el color de fondo del `body`) y recargando la página.

---

---

## 6. Seleccionar clases dentro de clases (anidamiento)

- Puedes seleccionar elementos con varias clases o clases dentro de otras clases:

```css
.card .titulo {
  color: green;
}
```

```html
<div class="card">
  <h2 class="titulo">Título dentro de card</h2>
</div>
```

- También puedes combinar varias clases:

```css
.boton.primario {
  background: orange;
}
```

```html
<button class="boton primario">Botón principal</button>
```

---

## 7. Recursos útiles

- [Guía CSS MDN](https://developer.mozilla.org/es/docs/Web/CSS)
- [Especificidad en CSS](https://developer.mozilla.org/es/docs/Web/CSS/Specificity)
- [Selectores CSS](https://developer.mozilla.org/es/docs/Web/CSS/CSS_selectors)

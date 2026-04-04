# 🧑‍💻 Portafolio Personal — PFO1

Trabajo Práctico N°1 de la materia **Desarrollo Web** (IFTS N°29).  
Landing page de portafolio personal construida con HTML5 y CSS3. Es un proyecto enfocado en mostrar mi trabajo futuro y poder vender mis servicios profesionalmente. 
El proyecto está pensado para escalar: la estructura está preparada para sumar JavaScript, un backend y una base de datos en etapas futuras.

🔗 **URL publicada VERCEL:** `https://portafolio-pfo1.vercel.app/` 

🔗 URL GITHUB PAGES: https://sebasvitcop.github.io/portafolio-pfo1/

---

## Checklist — Práctica Formativa Obligatoria 1

### Estructura del Proyecto

- [x] Archivo `index.html` ubicado en la raíz.
- [x] Carpeta `css` que contenga el archivo `styles.css`.
- [x] (Opcional) Carpeta `img` para recursos gráficos.
- [x] Archivo `README.md` creado, que incluye una breve descripción del TP y este checklist.

### Repositorio y Publicación

- [x] Repositorio en GitHub creado.
- [x] Proyecto subido al repositorio.
- [x] Proyecto publicado en Vercel.
- [x] En el `README.md` se indica la URL de Vercel (ver arriba).

### Uso de Google Fonts

- [x] Enlace a Google Fonts incluido en la sección `<head>` del HTML.
- [x] La tipografía importada se aplica en el sitio.
- [x] **¿Por qué elegí esas fuentes?**  
  Elegí **Syne** para los títulos por su estilo claro y limpio. **DM Sans** como tipografía de cuerpo porque es legible, neutral y profesional en pantallas de distintos tamaños.

### HTML

- [x] El documento inicia con `<!DOCTYPE html>` y usa `lang="es"`.
- [x] Se incluyen las metaetiquetas obligatorias: `charset` y `viewport`.
- [x] Se definió un título descriptivo: `Mi Portafolio Personal`.
- [x] Se vincularon correctamente `css/styles.css` y Google Fonts.

#### Secciones obligatorias

- [x] `<header>` con logo del sitio.
- [x] `<nav>` con barra de navegación y 5 enlaces (mínimo 3 requeridos).
- [x] `<section id="sobre-mi">` con párrafo descriptivo e imagen con `alt`.
- [x] `<section id="tarjetas">` con 3 tarjetas, cada una con imagen y texto, organizadas con **CSS Grid**.
- [x] `<section id="habilidades">` con listado y tabla de tecnologías.
- [x] `<section id="contacto">` con formulario: Nombre, Apellido, Email, Teléfono y botón de submit.
- [x] `<section id="peliculas">` con 3 películas, imagen y descripción cada una. (proximamente esto será otra sección orientada a mi trabajo y skills)
- [x] `<footer>` con enlaces a redes sociales.
- [x] Se insertaron comentarios explicativos en el HTML (hay 8 en total).

### CSS

- [x] Existe `styles.css` con estilos personalizados.
- [x] Se usan selectores por **clases** e **IDs** en todo el archivo.
- [x] La tipografía de Google Fonts se aplica a través de variables CSS (`--font-display`, `--font-body`).

#### Layout y Organización

- [x] La sección `#tarjetas` usa **CSS Grid** (`grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`).
- [x] **¿Qué ventajas encontré?**  
  Grid me permitió definir columnas responsivas con una sola línea usando `auto-fit` + `minmax`, sin necesidad de media queries adicionales. Las tarjetas se reorganizan solas según el ancho disponible.

#### Estilización de Componentes

- [x] Estilos personalizados en tablas (`.skills-table`), botones (`.btn`), enlaces y formulario (`.contact-form`).
- [x] Imágenes y contenedores usan unidades relativas: `%`, `rem`, `clamp()`, `vw`.
- [x] Se implementaron **animaciones y transiciones**:
  - `@keyframes floatIn` en la imagen del hero (entrada suave al cargar la página).
  - `transition` en cards (`translateY(-6px)` al hacer hover).
  - `transition` en botones (cambio de fondo y sombra).
  - `transition` en imagen de películas (desaturación → color al hacer hover).
- [x] **¿Por qué estas animaciones?**  
  El `floatIn` del hero da vida a la página sin ser intrusivo. Los hover en cards y botones dan feedback visual inmediato al usuario y hacen la experiencia más interactiva sin necesitar JavaScript.

### Consideraciones Adicionales

- [x] El diseño es responsivo (mobile: menú hamburguesa, columnas apiladas).
- [x] Atributos `alt` en todas las imágenes.
- [x] Comentarios en el código que describen decisiones de diseño y mejoras futuras.

---

## Estructura del proyecto

```
portfolio/
├── index.html
├── README.md
├── css/
│   └── styles.css
└── img/          ← agregar imágenes propias aquí
    ├── avatar.png
    ├── proyecto1.png
    ├── proyecto2.png
    ├── proyecto3.png
    ├── pelicula1.jpg
    ├── pelicula2.jpg
    └── pelicula3.jpg
```

---

## Roadmap / Mejoras futuras

- [ ] Agregar `/js/main.js` con validación del formulario y animaciones de scroll.
- [ ] Conectar formulario a un backend (Node.js + Express) o a Formspree.
- [ ] Integrar una base de datos para cargar proyectos dinámicamente.
- [ ] Agregar modo claro / oscuro con toggle.

# GlowQueen · Spa & Beauty

Landing page responsive para **GlowQueen**, un centro de estética y bienestar, construida con **HTML5**, **SCSS (Sass)**, **JavaScript** y **Vite**.


## Características

- Diseño fiel con fondo dividido (tono cálido `#faf8f5` y verde menta `#a9d6cb`).
- Cabecera con logotipo, menú de navegación, iconos de búsqueda y carrito, y accesos *Sign In* / *Sign Up*.
- Sección *hero* principal con imagen destacada, botones de acción (*Book Now* y *Watch Video*), tarjetas de testimonios con efecto translúcido y bloque de estadísticas.
- Adaptación completa a escritorio, tablet y móvil con menú desplegable interactivo.
- Código estructurado y compilación automática de estilos mediante Sass.

## Estructura del proyecto

```text
├── css/
│   ├── style.css
│   └── style.css.map
├── img/
│   ├── Search.svg
│   ├── ShoppingBag.svg
│   ├── beauty-woman-skin-care-beautiful-female-hand-touch-8B5MWG9 1.png
│   ├── comillas.svg
│   ├── flor.svg
│   ├── icon1.svg
│   ├── icon2.svg
│   └── icon3.svg
├── js/
│   └── main.js
├── scss/
│   └── style.scss
├── index.html
├── package.json
├── package-lock.json
└── .gitignore
```

## Instalación y uso

1. Clona el repositorio:

   ```bash
   git clone https://github.com/patriciaescudero31/Spa-Beauty.git
   cd Spa-Beauty
   ```

2. Instala las dependencias:

   ```bash
   npm install
   ```

3. Comandos disponibles:

   ```bash
   # Iniciar servidor de desarrollo con Vite
   npm run dev

   # Compilar SCSS a CSS
   npm run sass

   # Vigilar cambios en SCSS y recompilar automáticamente
   npm run sass:watch

   # Compilar SCSS y generar la build de producción en dist/
   npm run build

   # Previsualizar la build de producción
   npm run preview
   ```

## Tecnologías

- HTML5
- SCSS / CSS3 (Flexbox, CSS Grid, `clamp()`, media queries)
- JavaScript (ES Modules)
- Vite
- Sass

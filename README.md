# The Digital Architect - Landing Page

Landing page personal para freelancer de automatizaciones y agentes de IA con estética Tron Legacy.

## Características

- **Estética**: Tron Legacy / Futurista / Neon cyan & purple
- **Animación**: Canvas con light cycles y trails persistentes
- **Tipografía**: Space Grotesk (display) + Manrope (body)
- **Responsive**: Mobile-first
- **Stack**: HTML + CSS + Vanilla JS (sin build required)

## Estructura de Archivos

```
├── index.html      # Landing principal
├── styles.css     # Todos los estilos
├── README.md      # Este archivo
└── DESIGN.md     # Sistema de diseño
```

## Personalización

### Datos de Contacto
En `index.html`, busca y替换a:

```html
<!-- Línea ~635: Email de contacto -->
<a href="mailto:TU@EMAIL.COM" ...>

<!-- Línea ~640: Link de calendario (Cal.com, Calendly, etc) -->
<a href="https://CAL.COM/TU-USER" ...>
```

### Información Personal
En `index.html`:

```html
<!-- Avatar (~línea 87): Tus iniciales -->
<div class="about-avatar">DA</div>

<!--Stats (~líneas 97-102): Tus números -->
<div class="stat-value">50+</div>  <!-- Proyectos -->
<div class="stat-value">24/7</div>  <!-- Disponibilidad -->
<div class="stat-value">100%</div>  <!-- Enfoque -->
```

### Testimonios
En `index.html` (~líneas 434-472), reemplaza:

```html
<div class="testimonial-avatar">MR</div>  <!-- Iniciales -->
<h4 class="testimonial-name">María Rodríguez</h4>  <!-- Nombre -->
<span class="testimonial-role">CEO, TechFlow</span>  <!-- Rol/Empresa -->
<p class="testimonial-text">"Tu testimonio aquí..."</p>
```

### Pricing
En `index.html` (~líneas 498-552), modifica precios:

```html
<span class="price-amount">$1,500</span>
<span class="price-amount">$3,000</span>
<span class="price-amount">$800</span>  <!-- Mensual -->
```

### Colores
En `styles.css` (~líneas 3-30), variables CSS:

```css
:root {
  /* Neons principales */
  --primary: #00f0ff;        /* Cyan neon */
  --secondary: #ff3d00;      /* Orange/rojo */
  --accent-purple: #b400ff;  /* Purple */

  /* Fondos */
  --surface: #050508;       /* Background base */
  --surface-card: #0c0c10; /* Cards/sections */
}
```

### Canvas Animation
En `index.html` script (~líneas 40-200), parámetros:

```javascript
const pathCount = 6;        /* Número de light cycles */
const trailLength = 80;       /* Longitud del trail */
const glowDots = 50;        /* Partículas flotantes */
```

### SEO
En `index.html` (~líneas 4-9):

```html
<meta name="description" content="Tu descripción...">
<title>Tu Nombre | Tu Título</title>
```

## Correr Local

```bash
# Con Python (incluido en macOS)
python -m http.server 8000

# O simplemente abrir index.html en navegador
open index.html
```

## Deploy

Simple - cualquier hosting estático:
- Vercel, Netlify, GitHub Pages
- o simplemente subir archivos a cualquier servidor

## Tech Stack Utilizado

- **HTML5** semántico
- **CSS3** con custom properties
- **Canvas API** para animaciones
- **Vanilla JS** (sin frameworks)
- **Google Fonts**: Space Grotesk + Manrope

---

*Diseño inspirada en Tron Legacy con neons, glows y animaciones de light cycles.*
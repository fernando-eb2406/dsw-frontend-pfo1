# Práctica Formativa Obligatoria 1 (PFO1) - Landing de Portafolio

Este repositorio contiene el código de mi primer portafolio web personal, desarrollado como parte de los requisitos de la Práctica Formativa Obligatoria 1.

---

## URL del Proyecto Desplegado

Link de Vercel:[Landing page](https://dsw-frontend-pfo1.vercel.app/)

## Decisiones Técnicas y de Diseño

- **Estructura Semántica**: Se aplicó HTML5 utilizando etiquetas contenedoras clave (`<header>`, `<nav>`, `<main>`, `<section>`, y `<footer>`) para mejorar la accesibilidad y la indexación estructural.
- **Tipografía**: Se importó la fuente `Poppins` desde Google Fonts debido a su alta legibilidad en pantallas digitales tanto para títulos como para bloques de texto.
- **Maquetación**: Se combinó **Flexbox** en la barra de navegación, la cabecera del perfil y el bloque de intereses personales para estructurar los elementos lineales. Se utilizó **CSS Grid** en la sección de habilidades para armar una cuadrícula adaptativa automática (`auto-fit`).
- **Diseño Responsivo**: Se incorporaron Media Queries para asegurar la correcta visualización del contenido en dispositivos móviles y tablets inferiores a 768px, reorganizando las columnas en bloques verticales únicos.
- **Interactividad**: Se implementaron transiciones CSS (`transition`) en los enlaces del menú, el botón de contacto y el enlace a GitHub para suavizar el comportamiento ante el evento `:hover` del usuario.

## Declaración de Uso de Inteligencia Artificial

En cumplimiento con las consignas de la práctica, se detalla el uso ético e iterativo de IA generativa:

- **Herramientas utilizadas**: Gemini.
- **Finalidad**: Generación de la plantilla estructural base para HTML/CSS y optimización sintáctica de las reglas de diseño fluido (Flexbox/Grid).
- **Plan utilizado**: Plan Gratuito.
- **Experiencia previa**: Conocimientos intermedios en maquetación nativa HTML/CSS.
- **Criterio de revisión y adaptación**: La IA propuso la estructura base. Ajusté manualmente los selectores de las variables de color CSS (`:root`), agregué las validaciones requeridas a las etiquetas `<label>` del formulario y modifiqué los breakpoints de las Media Queries para corregir errores visuales de desborde de texto en la visualización móvil de la sección de habilidades.

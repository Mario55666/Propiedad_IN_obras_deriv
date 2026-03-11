# Infografía Interactiva: Propiedad Intelectual y Obras Derivadas

Una experiencia web interactiva, accesible y de diseño editorial que traduce la revisión sistemática de literatura *"Propiedad Intelectual y la generación de Obras Derivadas"* en un formato visual estructurado. Este proyecto equilibra el rigor académico con una interfaz moderna y optimizada para el aprendizaje, ideal para profesionales y estudiantes del ecosistema del diseño.

**Autor:** Mg. Mario Rafael Quiroz Martínez (UTP)
**Publicación Original:** [Emergentes — Revista Científica (Vol. 4 No. 3)](https://doi.org/10.60112/erc.v4i3.238)

---

## 🎯 Características Principales

### 1. Diseño Editorial y Sistema Tipográfico
- **Jerarquía Semiótica:** Uso de un sistema tipográfico fuerte que combina *Bebas Neue* (Display), *Playfair Display* (Serif) y *DM Sans* (Body) para guiar la lectura y reducir la carga cognitiva.
- **Design Tokens:** Implementación de variables CSS (`:root`) para mantener una consistencia visual absoluta en la paleta de colores (Ink, Jade, Violet, Cream).

### 2. Accesibilidad (A11y) y UX Cuidada
- **Navegación por Teclado:** Soporte completo con estados `focus-visible` y un enlace *Skip Nav* oculto para lectores de pantalla.
- **Inclusividad Visual:** Implementación de `@media (prefers-reduced-motion: reduce)` para respetar a los usuarios con sensibilidad vestibular, desactivando animaciones cuando es necesario.
- **Orientación Espacial:** Barra de progreso de lectura pegajosa (sticky) que retroalimenta la profundidad del *scroll*.

### 3. Visualización de Datos Avanzada
- Integración con **Chart.js** para representar el análisis cuantitativo del corpus mediante gráficos interactivos:
  - Evolución temporal (Gráfico de barras combinadas).
  - Tipología documental (Gráfico de dona).
  - Enfoques metodológicos (Gráfico de radar).
  - Comparativa de la legislación actual vs. el marco ideal.

### 4. Arquitectura de la Información y Metodología
El contenido está estructurado siguiendo estándares de investigación académica:
- **Diagrama PRISMA:** Flujo visual del proceso de selección de la literatura.
- **Framework PICO:** Desglose del marco de búsqueda.
- **Acordeón Interactivo de RQ:** Preguntas de investigación (Research Questions) presentadas mediante micro-interacciones para no saturar al lector.

---

## 🚀 Tecnologías Utilizadas

* **HTML5:** Estructura semántica (`<article>`, `<section>`, `<nav>`, `<main>`).
* **CSS3:** Flexbox, CSS Grid, variables, animaciones por fotogramas (`@keyframes`) y *scroll-reveal*.
* **JavaScript (Vanilla):** Uso de `IntersectionObserver` para animaciones condicionales, contadores dinámicos y seguimiento de navegación activa.
* **Librerías Externas:** [Chart.js (v4.4.1)](https://www.chartjs.org/) cargado vía CDN.
* **Fuentes:** Google Fonts.

---

## 📂 Uso e Instalación

El proyecto está diseñado como un **Single-Page Application (SPA) estático**, compilado en un único archivo para máxima portabilidad y facilidad de despliegue.

1. Clona o descarga el repositorio.
2. Abre el archivo `index.html` en cualquier navegador web moderno (Chrome, Firefox, Safari, Edge).
3. No requiere compilación de dependencias ni un entorno de servidor local (Node.js/npm no son estrictamente necesarios), a menos que desees modularizar el código a futuro.

---

## 📚 Cita Académica

Si este recurso o el artículo original te resulta útil para tu propia investigación o docencia, por favor cítalo de la siguiente manera:

> Quiroz Martínez, M. R. (2024). Propiedad Intelectual y la generación de Obras Derivadas: Una Revisión Sistemática Literatura en el contexto de la Evolución Digital. *Emergentes — Revista Científica*, 4(3), 579–602. [https://doi.org/10.60112/erc.v4i3.238](https://doi.org/10.60112/erc.v4i3.238)

---

## 📄 Licencia

El contenido académico de este proyecto se distribuye bajo **Licencia Creative Commons BY**.
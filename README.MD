# 🐾 Patitas Felices - Fundación de Bienestar Animal

Un proyecto de maquetación web enfocado en la creación de una experiencia visual atractiva, accesible y completamente responsive utilizando **únicamente HTML5 y CSS3 nativo (Zero JavaScript)**.

## 🛠️ Tecnologías Utilizadas

Este proyecto fue desarrollado como un reto técnico de maquetación pura, demostrando que es posible crear interfaces dinámicas, carruseles y validaciones visuales sin depender de lenguajes de scripting.

* ![HTML5](https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) **HTML5 Semántico**
* ![CSS3](https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white) **CSS3 (Flexbox, Grid, Keyframes, Pseudo-clases)**
* 🚫 **Cero JavaScript**

## 🎨 Diseño y UI/UX

El diseño visual de "Patitas Felices" fue cuidadosamente planificado para transmitir esperanza, profesionalismo y calidez. Se implementó una paleta de colores equilibrada que se mantiene coherente en todas las subpáginas:
* 🟡 **Crema (`#FAF7ED`)**: Fondo principal que aporta calidez y reduce la fatiga visual.
* 🔵 **Azul Petróleo (`#176380`)**: Utilizado para textos, bordes estructurales y transmitir confianza.
* 🟢 **Turquesa (`#6BB3AA`)**: Color secundario para detalles calmantes y fondos interactivos.
* 🟠 **Naranja (`#F08B44`)**: Color de acento estratégico, utilizado exclusivamente para los botones de Llamado a la Acción (CTA) guiando al usuario a adoptar o donar.

## 🗺️ Navegación y Estructura del Sitio

La navegación está pensada para ser intuitiva. Los usuarios pueden explorar la página principal haciendo scroll y utilizar los botones de acción para adentrarse en las distintas áreas de la fundación.

### 🏠 Landing Page (Inicio)
Es una página de desplazamiento único (Single Page) compuesta por:
* **Banner y Navbar**: Encabezado de bienvenida.
* **Carrusel de Categorías**: Animado con CSS puro, rota cada 3 segundos mostrando secciones de *Animales*, *Voluntariado* y *Actividades*.
* **Labor y Botones de Acción**: Accesos directos a Donaciones, Contacto y Voluntariado (Redirigen al formulario general).
* **Carrusel de Procesos**: Muestra los esfuerzos de *Rescate* y *Rehabilitación*.
* **Nosotros**: Tarjetas en formato Grid detallando nuestra Misión, Visión e Historia.
* **Testimonios y Footer**: Pie de página universal presente en todo el ecosistema web.


### 🐶 Catálogo de Mascotas
Al hacer clic en "Adoptar", el usuario llega al catálogo general.
* Implementado con **CSS Grid** responsive.
* Muestra 8 tarjetas de animales disponibles.
* Cada tarjeta es interactiva (efectos *hover*) y redirige al perfil individual de la mascota.

### 📄 Perfil Individual del Animal
Una plantilla reutilizable para cada mascota rescatada.
* **Layout Asimétrico**: Fotografía vertical en alta calidad y panel de información detallado (Historia, Salud, Comportamiento).
* **CTA Principal**: Botón gigante de "¡Adóptame!" que abre el formulario de contacto en una nueva pestaña.
* **Carrusel de Relacionados**: Un tercer carrusel responsivo al final de la página que muestra otros 4 animales disponibles para incentivar la adopción.

### ✉️ Formulario de Contacto Centralizado
Una página independiente que centraliza todas las intenciones del usuario (Adopción, Donación, Voluntariado) a través de un menú desplegable `<select>`. Cuenta con validaciones visuales hechas enteramente con seudo-clases de CSS (`:focus`, `:valid`, `:invalid`).

## 🚀 Cómo instalar y probar el proyecto

Para explorar esta maqueta en tu entorno local, sigue estos pasos:

1. **Clona este repositorio** en tu máquina local usando la terminal:
   ```bash
   git clone [https://github.com/Resbaloso/PatitasFelices.git]

### 📍  Para acceder al (low-fi wireframes)

Click en el enlace a continuación: [https://www.figma.com/design/pgoysc12FHNFEdNpbUbm9S/WireFrame-PatitasNosequemonda?node-id=0-1&t=cEVoPOMETdlnGZUx-1]
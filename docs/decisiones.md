# Decisiones de Diseño

## Introducción

Durante el diseño de la aplicación Campus Connect se tomaron diferentes decisiones con el objetivo de desarrollar una interfaz intuitiva, accesible y fácil de mantener. Estas decisiones se basan en principios de ingeniería de software y en las recomendaciones de accesibilidad WCAG 2.2 nivel AA.

---

## 1. Organización de la interfaz

### Decisión

Se diseñó una interfaz sencilla con una barra de navegación superior y un menú lateral para facilitar el acceso a las principales funcionalidades.

### Principio aplicado

Abstracción.

### Justificación

Se agruparon las funciones relacionadas para que el usuario pueda identificar rápidamente las diferentes secciones del sistema.

### Cualidades de software

- Usabilidad.
- Modificabilidad.

---

## 2. Uso de componentes reutilizables

### Decisión

Se utilizarán botones, formularios, tarjetas y barras de navegación reutilizables en todas las pantallas.

### Principio aplicado

Modularidad.

### Justificación

Cada componente puede reutilizarse en diferentes vistas sin necesidad de volver a diseñarlo.

### Cualidades de software

- Reutilización.
- Mantenibilidad.

---

## 3. Separación de responsabilidades

### Decisión

Cada pantalla tendrá una función específica, evitando mezclar diferentes procesos dentro de una misma vista.

### Principio aplicado

Separación de responsabilidades.

### Justificación

Esto facilita el mantenimiento y mejora la organización del sistema.

### Cualidades de software

- Bajo acoplamiento.
- Alta cohesión.

---

## 4. Diseño accesible

### Decisión

Se implementarán criterios de accesibilidad WCAG 2.2 AA en toda la interfaz.

### Principio aplicado

Diseño centrado en el usuario.

### Justificación

Todos los usuarios podrán utilizar la aplicación, incluyendo personas con discapacidad visual o movilidad reducida.

### Cualidades de software

- Accesibilidad.
- Usabilidad.

---

## 5. Navegación

### Decisión

La aplicación utilizará una navegación sencilla mediante menú principal, breadcrumbs y navegación por teclado.

### Principio aplicado

Consistencia.

### Justificación

Permite que el usuario siempre conozca su ubicación dentro del sistema.

### Cualidades de software

- Facilidad de uso.
- Aprendizaje rápido.

---

## 6. Rendimiento

### Decisión

Las imágenes serán optimizadas y los recursos se cargarán de forma eficiente.

### Principio aplicado

Optimización de recursos.

### Justificación

Permite un mejor funcionamiento incluso en conexiones lentas.

### Cualidades de software

- Eficiencia.
- Rendimiento.

---

## Conclusión

Las decisiones tomadas durante el diseño de Campus Connect buscan construir una aplicación web moderna, accesible y fácil de mantener. La aplicación sigue principios fundamentales de la ingeniería de software y las recomendaciones de accesibilidad WCAG 2.2 AA, garantizando una mejor experiencia para todos los usuarios.
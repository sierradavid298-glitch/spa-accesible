# Análisis de Requisitos

## 1. Caso de estudio

### Nombre del proyecto

Campus Connect

### Tipo de aplicación

Sistema de Gestión Académica (Single Page Application - SPA).

### Descripción

Campus Connect es una aplicación web de tipo Single Page Application (SPA) diseñada para facilitar la gestión académica de estudiantes, profesores y administradores desde una única plataforma. La aplicación permite iniciar sesión, consultar materias, revisar calificaciones, gestionar tareas, actualizar el perfil y acceder a información académica mediante una interfaz accesible, intuitiva y fácil de usar.

### Objetivo

Diseñar una interfaz web accesible que facilite la gestión académica mediante una navegación sencilla, componentes reutilizables y una experiencia de usuario adecuada, cumpliendo con los criterios de accesibilidad WCAG 2.2 nivel AA.

---

## 2. Roles de usuario

### Rol 1: Estudiante con discapacidad visual

**Descripción:** Estudiante con baja visión que utiliza un lector de pantalla o necesita ampliar el tamaño del texto.

**Necesidades de accesibilidad:**

- Alto contraste entre texto y fondo.
- Compatibilidad con lectores de pantalla.
- Posibilidad de aumentar el tamaño de la fuente.
- Navegación mediante teclado.

---

### Rol 2: Profesor con movilidad reducida

**Descripción:** Profesor que presenta dificultades para utilizar el mouse y depende principalmente del teclado.

**Necesidades de accesibilidad:**

- Navegación completa mediante la tecla TAB.
- Botones grandes y fáciles de seleccionar.
- Indicadores visibles del foco del teclado.
- Atajos de navegación cuando sea posible.

---

### Rol 3: Administrador con conexión lenta

**Descripción:** Administrador que accede al sistema desde una conexión de baja velocidad.

**Necesidades de accesibilidad:**

- Carga rápida de las páginas.
- Imágenes optimizadas.
- Interfaz sencilla y ligera.
- Contenido disponible aunque la conexión sea limitada.

---

### Rol 4: Visitante

**Descripción:** Usuario nuevo que desea conocer la plataforma y registrarse.

**Necesidades de accesibilidad:**

- Interfaz intuitiva.
- Formularios claros.
- Mensajes de error comprensibles.
- Navegación sencilla y organizada.

---

## 3. Historias de usuario

### Historia de usuario 1

**Como** estudiante con discapacidad visual, **quiero** iniciar sesión utilizando únicamente el teclado, **para** acceder fácilmente a mi información académica.

**Criterio de accesibilidad (WCAG 2.2 AA):**

- Todos los elementos del formulario deben ser accesibles mediante la tecla TAB.

---

### Historia de usuario 2

**Como** estudiante, **quiero** consultar mis materias y horarios, **para** organizar mejor mis actividades académicas.

**Criterio de accesibilidad (WCAG 2.2 AA):**

- La información debe presentarse con encabezados claros y una estructura semántica.

---

### Historia de usuario 3

**Como** profesor con movilidad reducida, **quiero** publicar tareas utilizando solo el teclado, **para** gestionar mis cursos sin depender del mouse.

**Criterio de accesibilidad (WCAG 2.2 AA):**

- Todos los botones deben mostrar un indicador visible de foco (Focus).

---

### Historia de usuario 4

**Como** profesor, **quiero** calificar actividades, **para** registrar el desempeño de los estudiantes.

**Criterio de accesibilidad (WCAG 2.2 AA):**

- Los formularios deben mostrar mensajes de error claros y comprensibles.

---

### Historia de usuario 5

**Como** administrador, **quiero** administrar usuarios del sistema, **para** controlar el acceso a la plataforma.

**Criterio de accesibilidad (WCAG 2.2 AA):**

- La interfaz debe mantener un contraste mínimo de 4.5:1 entre texto y fondo.

---

### Historia de usuario 6

**Como** estudiante con baja visión, **quiero** aumentar el tamaño del texto, **para** leer el contenido sin dificultad.

**Criterio de accesibilidad (WCAG 2.2 AA):**

- El contenido debe poder ampliarse hasta un 200 % sin perder funcionalidad.

---

### Historia de usuario 7

**Como** visitante, **quiero** registrarme fácilmente en la plataforma, **para** comenzar a utilizar los servicios académicos.

**Criterio de accesibilidad (WCAG 2.2 AA):**

- Todos los campos del formulario deben contar con etiquetas descriptivas.

---

### Historia de usuario 8

**Como** administrador, **quiero** generar reportes académicos, **para** obtener información del funcionamiento del sistema.

**Criterio de accesibilidad (WCAG 2.2 AA):**

- Los reportes deben ser compatibles con lectores de pantalla y tecnologías de asistencia.

---

## 4. Priorización de funcionalidades (Técnica MoSCoW)

| Funcionalidad | Prioridad | Justificación |
| --- | --- | --- |
| Iniciar sesión | Must Have | Es indispensable para acceder al sistema. |
| Consultar materias | Must Have | Permite al estudiante acceder a la información académica. |
| Consultar calificaciones | Must Have | Es una función principal del sistema. |
| Gestionar tareas | Should Have | Es importante para profesores y estudiantes, pero el sistema puede funcionar temporalmente sin ella. |
| Editar perfil | Should Have | Permite mantener actualizada la información personal. |
| Generar reportes | Could Have | Aporta valor al administrador, pero no es esencial para el funcionamiento básico. |
| Cambiar tema claro/oscuro | Could Have | Mejora la experiencia del usuario, pero no es una función crítica. |
| Chat entre usuarios | Won't Have | No será implementado en esta versión del proyecto. |

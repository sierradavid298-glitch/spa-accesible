# Guía de Estilos

## 1. Objetivo

La presente guía de estilos define los elementos visuales y de interacción que se utilizarán en la aplicación Campus Connect. Su propósito es garantizar una interfaz consistente, accesible y fácil de usar, siguiendo las recomendaciones de accesibilidad WCAG 2.2 nivel AA.

---

# 2. Paleta de colores

| Elemento | Color | Código HEX |
|----------|--------|------------|
| Color principal | Azul | #1565C0 |
| Color secundario | Azul claro | #42A5F5 |
| Fondo | Blanco | #FFFFFF |
| Fondo secundario | Gris claro | #F5F5F5 |
| Texto principal | Negro | #212121 |
| Texto secundario | Gris oscuro | #616161 |
| Éxito | Verde | #2E7D32 |
| Advertencia | Naranja | #EF6C00 |
| Error | Rojo | #D32F2F |

---

# 3. Tipografía

**Fuente principal**

Roboto

**Tamaño mínimo**

16 px

**Títulos**

- H1: 32 px
- H2: 24 px
- H3: 20 px

**Texto normal**

16 px

**Peso**

- Títulos: Bold
- Texto: Regular

---

# 4. Espaciado

Se utilizará un sistema de espaciado basado en múltiplos de 8 px.

Ejemplos:

- 8 px
- 16 px
- 24 px
- 32 px
- 40 px

---

# 5. Botones

## Botón principal

- Fondo azul (#1565C0)
- Texto blanco
- Bordes redondeados de 8 px

## Botón secundario

- Fondo blanco
- Borde azul
- Texto azul

---

# 6. Formularios

Los formularios deberán incluir:

- Etiquetas descriptivas.
- Mensajes de error claros.
- Campos con borde visible.
- Navegación mediante teclado.

---

# 7. Componentes de la interfaz

La aplicación utilizará los siguientes componentes:

- Barra de navegación.
- Menú lateral.
- Tarjetas (Cards).
- Botones.
- Formularios.
- Tablas.
- Breadcrumbs.
- Footer.

---

# 8. Accesibilidad

Para cumplir con WCAG 2.2 AA se implementarán las siguientes características:

- Contraste mínimo de 4.5:1.
- Navegación completa mediante teclado.
- Indicadores visibles de foco (Focus).
- Compatibilidad con lectores de pantalla.
- Texto escalable hasta un 200 %.
- Uso de landmarks ARIA.
- Skip Links.
- Breadcrumbs semánticos.

---

# 9. Estados de los componentes

Los botones y campos del formulario tendrán los siguientes estados:

- Normal
- Hover
- Focus
- Active
- Disabled
- Error
- Loading
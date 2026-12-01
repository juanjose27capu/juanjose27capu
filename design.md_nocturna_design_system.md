# NOCTURNA — Design System & Visual Guidelines (DESIGN.md)

Documentación oficial del sistema de diseño, lineamientos visuales, arquitectura de componentes, tokens cromáticos y tipográficos implementados en la plataforma web de recomendaciones nocturnas **NOCTURNA**.

---

## 1. Visión y Concepto del Producto

- **Nombre del Producto:** NOCTURNA
- **Propósito:** Plataforma web y catálogo curado interactivo de experiencias y establecimientos nocturnos (cocktail bars, speakeasies, clubs, rooftops, vinotecas y eventos).
- **Enfoque de Privacidad:** Calificaciones agregadas y anónimas; fotografías de ambientación arquitectónica y espacial (sin personas identificables ni datos sensibles).
- **Estética Dominante:** Fusión de **Liquid Glass & Neon UI** con acentos tipográficos **Retro 3D / Vaporwave** en títulos y elementos de marca.

---

## 2. Tokens de Color (Paleta Cromática Oficial)

La paleta se compone de 5 colores obligatorios integrados armónicamente sobre un fondo ultra oscuro carbón:

| Token / Nombre | Hex | Rol y Uso en la Interfaz |
| :--- | :--- | :--- |
| `color-bg-base` (Negro Carbón) | `#262624` | Fondo principal del sitio, fondos de tarjetas Liquid Glass con opacidad (`rgba(38,38,36,0.75)`). |
| `color-primary` (Rosa Intenso) | `#F23D91` | Botones de acción principal (CTA), chips activos, acentos interactivos y capas de sombra 3D. |
| `color-accent-neon` (Magenta Neón) | `#D930BD` | Resplandor neón perimetral (`box-shadow`), bordes luminosos translúcidos y acentos hover. |
| `color-highlight` (Amarillo Dorado) | `#F2C335` | Puntuaciones numéricas, estrellas de valoración, estados de verificación y primera capa de extrusión 3D. |
| `color-secondary` (Coral) | `#F25749` | Badges de categorías, tags de alerta o destacados y capa media de sombreado 3D. |

### Fondos y Superficies Secundarias
- **Superficie Base Profunda:** `#181816` / `#1f1f1d`
- **Superficie Liquid Glass Card:** `rgba(38, 38, 36, 0.65)` con `backdrop-filter: blur(16px)`
- **Borde de Vidrio Neón Sutil:** `rgba(242, 61, 145, 0.18)` a `rgba(217, 48, 189, 0.4)`
- **Glow Neón Hover:** `0 0 24px rgba(242, 61, 145, 0.35), 0 0 48px rgba(217, 48, 189, 0.18)`

---

## 3. Tipografía y Jerarquía Visual

Inspirada en la identidad gráfica Retro Pop / Vaporwave 3D combinada con un sans-serif técnico y limpio para garantizar legibilidad absoluta.

### Fuentes Principales
1. **Titulares y Marca (Display / 3D Retro):** `Fredoka` o `Syne` (pesos 800/900 Ultra-Bold)
   - Uso: Logotipo "NOCTURNA", títulos destacados del Hero, cabeceras de tarjetas.
   - Característica distintiva: Extrusión isométrica multicapa en CSS `text-shadow`.
2. **Textos Funcionales y UI (Body & UI):** `Plus Jakarta Sans` o `Inter`
   - Uso: Menús de navegación, descripciones, fichas técnicas, badges, metadatos y botones secundarios.
   - Pesos: Regular (400), Medium (500), Semi-bold (600).

### Escala Tipográfica y Proporciones
- **Hero Title:** `text-4xl` a `text-6xl` (36px - 60px) | `line-height: 1.1`
- **Logotipo Principal:** `text-2xl` (24px - 28px) | `letter-spacing: 0.05em`
- **Títulos de Sección / Panel:** `text-2xl` a `text-3xl` (24px - 30px)
- **Títulos de Tarjetas en Catálogo:** `text-lg` a `text-xl` (18px - 20px)
- **Cuerpo de Texto / Descripciones:** `text-sm` a `text-base` (14px - 16px) | `line-height: 1.6`
- **Metadatos, Badges y Horarios:** `text-xs` a `text-sm` (12px - 13px) | `letter-spacing: 0.02em`

### Fórmula de Sombra Tipográfica 3D (Vaporwave Layered Shadow)
```css
/* Títulos destacados multicapa */
.text-retro-3d {
  color: #FFFFFF;
  text-shadow:
    1px 1px 0px #F2C335,
    2px 2px 0px #F2C335,
    3px 3px 0px #F25749,
    4px 4px 0px #F25749,
    5px 5px 0px #F23D91,
    6px 6px 0px #F23D91,
    7px 7px 0px #D930BD,
    8px 8px 12px rgba(217, 48, 189, 0.4);
}
```

---

## 4. Arquitectura de Layout y Estructura

### A. Barra Superior (Navbar Sticky)
- **Contenedor:** Ancho completo con padding horizontal contenido (max 1440px).
- **Efecto:** Liquid Glass oscuro con desenfoque de fondo (`backdrop-filter: blur(12px)`).
- **Elementos:**
  1. Logotipo con icono y texto en gradiente 3D.
  2. Pestañas de categorías: *Todos, Bares & Speakeasy, Clubs & Boliches, Rooftops & Gastro, Shows & Eventos*.
  3. Buscador en tiempo real (`<input type="search">`) con icono de lupa.
  4. Indicador de badge de confianza ("100% Anónimo & Verificado").

### B. Sección Hero & Métricas Rápidas
- Titular de alto impacto con palabras clave animadas o con relieve.
- Subtítulo explicativo conciso.
- Indicadores métricos tipo pill (Promedio Nocturno, Lugares Verificados, Abiertos Hoy).

### C. Catálogo en Línea Horizontal (Vista Principal)
- **Distribución:** Tarjetas individuales alineadas horizontalmente (`display: flex`, `flex-direction: row`).
- **Desplazamiento:** Scroll horizontal nativo fluido con soporte para botones de navegación previo/siguiente (`<` / `>`).
- **Separación:** `gap: 20px` a `24px` consistente entre tarjetas.
- **Sin solapamiento:** Las tarjetas nunca se superponen ni se apilan en cuadrícula en la vista inicial.

### D. Ficha de Detalle en Doble Panel (Al hacer Clic)
- **Panel Izquierdo (Galería Visual):**
  - Fotografía principal a gran escala con bordes redondeados (`rounded-2xl`).
  - Tira o mosaico inferior de imágenes secundarias de apoyo ambiental.
- **Panel Derecho (Información y Ficha Técnica):**
  - Nombre del establecimiento y categoría.
  - Puntuación numérica general y estrellas doradas.
  - Dirección física, zona geográfica y horarios nocturnos detallados.
  - Descripción de atmósfera y código estético.
  - Lista de servicios destacados y botón para volver al catálogo horizontal.

---

## 5. Estados e Interacciones

### 1. Estado Hover (Tarjeta de Catálogo)
- Elevación mediante `transform: translateY(-8px) scale(1.02)`.
- Incremento del resplandor neón: `border-color: rgba(242, 61, 145, 0.6)`.
- Sombra perimetral vibrante en tonos magenta (`#D930BD`) y rosa (`#F23D91`).
- Transición suave: `transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1)`.

### 2. Estado Clic (Selección)
- Activación inmediata de la vista detallada con transición de fundido/deslizamiento (`opacity` y `transform`).
- Preservación del estado para permitir retornar al punto exacto del catálogo con el botón "Volver al catálogo".

---

## 6. Principios y Restricciones de Contenido

1. **Privacidad Garantizada:** Nunca incluir imágenes de rostros reconocibles ni datos personales de visitantes o autores de valoraciones.
2. **Ambiente Inmersivo:** Todas las fotografías deben reflejar iluminación nocturna, barras, arquitectura interior, escenografías y luces de neón.
3. **Consistencia Cromática:** No utilizar tonos azules fríos o violetas claros fuera de la paleta establecida de 5 colores.

---
name: Nocturna Glow
colors:
  surface: '#131312'
  surface-dim: '#131312'
  surface-bright: '#393937'
  surface-container-lowest: '#0e0e0d'
  surface-container-low: '#1c1c1a'
  surface-container: '#20201e'
  surface-container-high: '#2a2a28'
  surface-container-highest: '#353533'
  on-surface: '#e5e2df'
  on-surface-variant: '#e0bec7'
  inverse-surface: '#e5e2df'
  inverse-on-surface: '#31302e'
  outline: '#a78991'
  outline-variant: '#594048'
  surface-tint: '#ffb0ca'
  primary: '#ffb0ca'
  on-primary: '#640035'
  primary-container: '#ff489b'
  on-primary-container: '#58002e'
  inverse-primary: '#b90067'
  secondary: '#ffb4aa'
  on-secondary: '#690003'
  secondary-container: '#900c0c'
  on-secondary-container: '#ff9a8d'
  tertiary: '#ffade6'
  on-tertiary: '#5e0051'
  tertiary-container: '#f148d2'
  on-tertiary-container: '#530047'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffd9e3'
  primary-fixed-dim: '#ffb0ca'
  on-primary-fixed: '#3e001f'
  on-primary-fixed-variant: '#8d004d'
  secondary-fixed: '#ffdad5'
  secondary-fixed-dim: '#ffb4aa'
  on-secondary-fixed: '#410001'
  on-secondary-fixed-variant: '#900c0c'
  tertiary-fixed: '#ffd7ef'
  tertiary-fixed-dim: '#ffade6'
  on-tertiary-fixed: '#3a0031'
  on-tertiary-fixed-variant: '#850073'
  background: '#131312'
  on-background: '#e5e2df'
  surface-variant: '#353533'
  accent-neon: '#D930BD'
  highlight-gold: '#F2C335'
  bg-base: '#262624'
  bg-deep: '#181816'
  bg-surface: '#1F1F1D'
  glass-surface: rgba(38, 38, 36, 0.65)
  border-neon-subtle: rgba(242, 61, 145, 0.18)
  border-neon-active: rgba(217, 48, 189, 0.4)
typography:
  display-hero:
    fontFamily: Plus Jakarta Sans
    fontSize: 56px
    fontWeight: '800'
    lineHeight: 64px
    letterSpacing: -0.02em
  display-hero-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '800'
    lineHeight: 44px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  title-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '600'
    lineHeight: 18px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.25rem
  gutter-desktop: 2rem
  margin: 1rem
  margin-desktop: 3rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

# NOCTURNA — Design System & Visual Guidelines (DESIGN.md)

## 1. Visión y Concepto del Producto
- **Nombre del Producto:** NOCTURNA
- **Propósito:** Plataforma web y catálogo curado interactivo de experiencias y establecimientos nocturnos (cocktail bars, speakeasies, clubs, rooftops, vinotecas y eventos).
- **Enfoque de Privacidad:** Calificaciones agregadas y anónimas; fotografías de ambientación arquitectónica y espacial (sin personas identificables ni datos sensibles).
- **Estética Dominante:** Fusión de **Liquid Glass & Neon UI** con acentos tipográficos **Retro 3D / Vaporwave** en títulos y elementos de marca.

## 2. Tokens de Color (Paleta Cromática Oficial)
- `color-bg-base`: `#262624` (Negro Carbón)
- `color-primary`: `#F23D91` (Rosa Intenso)
- `color-accent-neon`: `#D930BD` (Magenta Neón)
- `color-highlight`: `#F2C335` (Amarillo Dorado)
- `color-secondary`: `#F25749` (Coral)
- Fondos secundarios: `#181816` / `#1f1f1d`
- Liquid Glass Card: `rgba(38, 38, 36, 0.65)` con `backdrop-filter: blur(16px)`
- Borde neón sutil: `rgba(242, 61, 145, 0.18)` a `rgba(217, 48, 189, 0.4)`

## 3. Tipografía y Jerarquía Visual
- **Titulares y Marca (Display / 3D Retro):** `Fredoka` (800/900 Ultra-Bold) con extrusión en capas `text-shadow`.
- **Textos Funcionales y UI (Body & UI):** `Plus Jakarta Sans` o `Inter`.
```css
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

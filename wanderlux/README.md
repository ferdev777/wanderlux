# WanderLux — Agencia de Viajes de Lujo

Landing page visualmente impactante para agencia de viajes. Construida con **Astro 4** — sin frameworks JS, rendimiento máximo.

## Stack

- **Framework:** Astro 4
- **Tipografías:** Bebas Neue (display) + Cormorant Garamond (serif) + DM Sans (body)
- **Imágenes:** Unsplash (via URL, sin descarga)
- **Animaciones:** CSS puro + Intersection Observer
- **Cursor:** Custom cursor dorado animado

## Secciones

1. **Hero** — Full screen cinematográfico con ticker animado
2. **Destinos** — Grid asimétrico con 5 destinos de lujo
3. **Experiencias** — Layout editorial de dos columnas con servicios
4. **Testimonios** — Strip de imágenes + cards de clientes
5. **Contacto** — CTA dramático + formulario completo
6. **Footer** — Completo con links, redes y datos

## Setup

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev

# Build producción
npm run build

# Preview build
npm run preview
```

## Paleta

| Token      | Color     | Uso                    |
|------------|-----------|------------------------|
| `--black`  | `#0a0a0a` | Fondo principal        |
| `--gold`   | `#c9a96e` | Acento principal       |
| `--coral`  | `#e8614a` | Acento hover/CTA       |
| `--cream`  | `#f5ede0` | Texto destacado        |
| `--mist`   | `#d4ccc2` | Texto secundario       |

## Customización

- **Logo/nombre:** Buscar `WanderLux` y `WL` en los componentes
- **Destinos:** Editar array en `src/components/Destinations.astro`
- **Servicios:** Editar array en `src/components/Experiences.astro`
- **Testimonios:** Editar array en `src/components/Testimonials.astro`
- **Contacto:** Editar datos en `src/components/Contact.astro`
- **Colores:** Variables CSS en `src/styles/global.css`

## Deploy

Compatible con Vercel, Netlify, GitHub Pages. Para deploy estático:

```bash
npm run build
# La carpeta /dist contiene el sitio listo para subir
```

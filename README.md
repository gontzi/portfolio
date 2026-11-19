# Portfolio · gontzi.dev

Mi portfolio personal: quién soy, en qué trabajo y cómo contactarme.

**→ [gontzi.dev](https://gontzi.dev)**

## Qué hay dentro

- **Inicio**: presentación, proyectos destacados (Té y Tinta, Bombo, Pídemelo), experiencia y contacto.
- **Página de cada proyecto** en `/work/[slug]`.
- **Info** (`/info`): enlaces y servicios.
- Todo el contenido vive en [`src/data/portfolio.json`](src/data/portfolio.json), así que cambiar textos o proyectos no obliga a tocar componentes.

## Stack

[Astro](https://astro.build) 5 · Tailwind CSS · sin frameworks de cliente.

## Desarrollo

```bash
pnpm install
pnpm dev       # http://localhost:4321
pnpm build     # genera dist/
```

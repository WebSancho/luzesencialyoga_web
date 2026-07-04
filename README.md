# Luz Esencial Yoga

Landing page estática para el estudio de yoga "Luz Esencial" en San Agustín del Guadalix.

## Contenido

- `index.html` — página completa (HTML + Tailwind vía CDN, sin build).
- `DESIGN.md` — guía de estilo (colores, tipografía, espaciado).

## Publicar en GitHub

```bash
git init
git add index.html DESIGN.md README.md .gitignore
git commit -m "Initial commit: Luz Esencial Yoga landing page"
git branch -M main
git remote add origin https://github.com/<tu-usuario>/<nombre-repo>.git
git push -u origin main
```

## Publicar en Vercel

1. Entra a [vercel.com](https://vercel.com) e inicia sesión con tu cuenta de GitHub.
2. "Add New Project" → selecciona el repositorio recién subido.
3. Framework Preset: **Other** (no requiere build, es HTML estático).
4. Deja Build Command y Output Directory vacíos.
5. Click en "Deploy".

No se necesita configuración adicional: `index.html` se sirve directamente desde la raíz.

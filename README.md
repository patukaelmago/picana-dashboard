# Panel Picaña · Pulpo

Panel con los admins, links y datos de Picaña y Pulpo, separados en dos pestañas.

- Se publica con GitHub Pages desde `main` (raíz del repo): https://picana-rosario.github.io/picana-dashboard/
- Los links están en el array `BRANDS` dentro de `index.html`. Un acceso sin `url` se muestra como pendiente.
- "Login" = página donde cada uno entra con su cuenta. "Público" = carta o tienda que ven los clientes.

## Agregar una marca nueva (por ejemplo Sucre)
1. Sumar su tema en `THEMES` (colores, fuente y logo).
2. Poner su logo en `assets/`.
3. Agregar su entrada en `BRANDS` con `theme` apuntando a ese tema.

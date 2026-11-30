# Carteles publicitarios

Los 10 carteles de la pista usan imágenes de esta carpeta.

## Archivos usados actualmente

- `01-puente-alto.png`
- `02-puente-alto.png`
- `03-puente-alto.png`
- `04-puente-alto.png`
- `05-puente-alto.png`
- `06-puente-alto.png`
- `07-puente-alto.png`
- `08-puente-alto.png`
- `09-puente-alto.png`
- `10-puente-alto.png`

Los SVG originales quedaron como referencia/respaldo, pero ya no se cargan en la pista.

## Editar un cartel

1. Abre el PNG que quieras cambiar, por ejemplo `01-puente-alto.png`.
2. Reemplaza la imagen con tu diseño.
3. Guarda con el **mismo nombre**.
4. Recarga la página con `Ctrl + F5` para evitar la caché.

Tamaño recomendado: **1024 × 384 píxeles**.  
Si tu imagen tiene otra proporción, el juego la ajusta automáticamente con barras laterales para no estirarla.

## Cambiar el nombre de un archivo

Si renombras una imagen, actualiza su ruta en `src/game/track.ts`, dentro de `AD_BOARDS`:

```ts
{ at: 0.05, side: 1, title: 'PUENTE ALTO', subtitle: 'STREET RACING', color: '#22d3ee', image: '/carteles/01-puente-alto.png' }
```

Los campos `title`, `subtitle` y `color` solo se usan si la imagen no carga.

# Guía de Uso: Marquesina Infinita

¡Bienvenidos! En este proyecto hemos modularizado los estilos para reducir la carga visual y que sea más fácil de entender y editar. Aquí explicamos cómo interactúan el HTML y la lógica central de la animación.

## 1. El archivo `index.html`
El HTML funciona como el esqueleto de nuestro proyecto. Su estructura es muy limpia:
- **Contenedor:** Cada marquesina se envuelve en un div con la clase `.tira-movimiento`.
- **Elementos:** Dentro de este contenedor, simplemente colocamos las etiquetas `<img>` de los logos o paisajes. ¡No necesitas duplicar el contenido manualmente! Las funciones de CSS se encargan del efecto infinito.
- **Clases específicas:** Para darle un estilo diferente a cada marquesina, agregamos una segunda clase (como `.logos-diseno` o `.paisajes`). Usaremos esta segunda clase en los otros archivos CSS para personalizar cada bloque.

## 2. El núcleo mágico: `base-infinito.css`
Este archivo es el "motor" de la animación. Aquí ocurre toda la lógica matemática del desplazamiento, lograda 100% con CSS moderno, sin usar JavaScript:

- **Variables CSS (Custom Properties):** Define los valores por defecto de la marquesina (`--w` para ancho, `--h` para alto, `--d` para la duración, `--n` para la cantidad de elementos visibles).
- **Posicionamiento:** Usa `display: flex` y `overflow: hidden` para mantener los elementos en línea y evitar que aparezca una barra de desplazamiento en la página.
- **Nuevas funciones CSS:**
  - `sibling-count()`: Cuenta automáticamente cuántas imágenes hay en el HTML. Si agregas o eliminas un logo en el HTML, el CSS recalcula todo por sí solo.
  - `sibling-index()`: Identifica la posición de cada imagen (la 1ra, la 2da, etc.) para crear un "retraso" perfecto en la animación, logrando que entren en pantalla secuencialmente.
- **Movimiento:** Utiliza `offset` y `offset-distance` (dentro de la animación `@keyframes marquesina`) para crear la ruta horizontal por la que viajan las imágenes.

### ¿Cómo personalizo una marquesina?
Gracias a esta separación, **NO** necesitas modificar `base-infinito.css` para hacer cambios. Si quieres cambiar la velocidad o el tamaño de los logos de diseño, solo tienes que ir a su archivo correspondiente (por ejemplo, `efecto-disenio.css`) y modificar los valores de sus variables CSS. ¡La base se encargará del resto! Te invito a crear tu propia version de marquesina, solo recuerda que el CSS aplica en cascada, por lo que `base-infinito.css` deberá encontrarse primero y luego tu `efecto-nuevo.css`

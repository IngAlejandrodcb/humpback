# Humpback and shoal

**Pruébalo:** [descarga el ZIP](https://github.com/IngAlejandrodcb/humpback/archive/refs/heads/main.zip), descomprímelo y abre `index.html` en tu navegador. No hay que instalar nada.

![Una ballena jorobada cruza un gran banco de peces plateados](preview.jpg)

Una ballena jorobada nada entre un banco enorme de peces, filmada como un documental. No es un video: todo se dibuja en tu navegador con [Three.js](https://threejs.org), en un solo archivo, `index.html`. Sin modelos 3D y sin fotos.

- **La ballena** se modela con funciones matemáticas y su piel se genera al cargar la página.
- **El banco** tiene entre 25.000 y 83.000 peces, según el equipo. Cada uno reacciona a sus vecinos y a la ballena.
- **El agua** pierde color con la distancia, con rayos de sol, cáusticas y la superficie vista desde abajo.

## Controles

| Acción | Control |
| --- | --- |
| Mirar alrededor | Arrastrar |
| Acercarse o alejarse | Rueda |
| Cambiar de plano | Flechas |
| Pausar | Espacio |
| Pantalla completa | F |
| Ocultar los controles | H |

## Calidad

La página elige la calidad según el equipo y baja la resolución si va justo. Para forzarla, agrega `?q=low`, `?q=medium`, `?q=high` o `?q=ultra` a la dirección.

Necesita WebGL 2 y conexión a internet, porque descarga Three.js de una CDN.

Hecho con Claude.

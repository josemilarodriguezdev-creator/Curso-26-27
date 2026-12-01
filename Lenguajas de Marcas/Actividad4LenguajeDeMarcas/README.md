# Proyecto de Lenguaje de Marcas — 1.º DAM

## Estructura

- `index.html`: única página principal del proyecto.
- `actividad1.html`: práctica de modelo de cajas y ficha técnica.
- `actividad2.html`: práctica de Flexbox (HardwareHub).
- `actividad3.html`: práctica de CSS Grid (TechHardware).
- `principal.css`: estilos de la página principal.
- `actividad1.css`, `actividad2.css`, `actividad3.css`: estilos propios de cada práctica.

## Cómo abrirlo

Abre `index.html` con un navegador. Desde el menú lateral o las tarjetas puedes acceder a las tres actividades. Cada actividad incluye un enlace para volver al inicio.

## Decisión sobre los estilos

Se emplean hojas CSS externas. Es preferible a escribir CSS en línea o dentro de cada HTML porque separa contenido y presentación, facilita la lectura y el mantenimiento, permite reutilizar reglas y evita repetir bloques de estilos. En este proyecto se mantiene un CSS independiente por actividad para que las reglas específicas de Flexbox o Grid no interfieran entre sí; la portada tiene `principal.css`.

La carpeta contiene exactamente un archivo llamado `index.html`. Las demás páginas tienen nombres distintos, por lo que se respeta el requisito de una sola página de entrada.

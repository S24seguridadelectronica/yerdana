# Reglas del proyecto: Landing Calzado Yerdana (Mocasín Siena)

## Antes de empezar (obligatorio)
Antes de modificar index.html, estilos.css o agregar cualquier sección, componente, botón, imagen o formulario, lee la skill `responsive-css-yerdana`:
`.agents/skills/responsive-css-yerdana/SKILL.md`
Si tu herramienta no carga skills automáticamente, abre y lee ese archivo manualmente y síguelo.

## Estructura del proyecto
- index.html: estructura de la página.
- estilos.css: todos los estilos propios (enlazado después del script de Tailwind).
- configuracion.js: datos editables (precio, WhatsApp, colores, fotos, tallas, textos de envío y cambios).
- script.js: lógica (selectores de color y talla, cantidad, modal, envío a WhatsApp).
- imagenes/: fotografías.
- La página usa Tailwind CSS por CDN con colores personalizados "yerdana-*".

## Regla principal: cada cambio debe ser responsive
Cada vez que agregues o modifiques algo en la página:
1. Revisa y actualiza estilos.css para que se vea bien en todos los tamaños: celulares desde 280px (vertical y horizontal), plegables, tablets, laptops, monitores y 4K.
2. Trabaja mobile-first: estilos base para celular y @media (min-width) para ampliar. Breakpoints: 360, 480, 640, 768, 1024, 1280 y 1536px.
3. No debe haber scroll horizontal en ningún ancho.
4. Botones y elementos táctiles de al menos 44x44px; inputs con font-size mínimo de 16px.
5. Imágenes con aspect-ratio o tamaño definido y object-fit correcto, para que el diseño no salte al cargar.
6. Mantén :focus-visible, contraste mínimo 4.5:1 y prefers-reduced-motion.
7. La barra fija inferior móvil y el modal no deben tapar contenido (usar 100dvh y env(safe-area-inset-bottom)).
8. Si agregas una sección nueva, crea su bloque de estilos en estilos.css respetando el orden y los comentarios existentes.

## Reglas de código
- Los estilos propios van en estilos.css, organizado por secciones con comentarios. No crear bloques <style> en index.html.
- No duplicar con CSS lo que ya resuelve una clase de Tailwind.
- Precio, fotos, tallas, medidas y textos de envío o cambios se editan solo en configuracion.js.
- No cambiar IDs, atributos onclick/onchange/onsubmit ni nombres de funciones sin actualizar todas sus referencias en index.html y script.js.
- configuracion.js se carga siempre antes que script.js (scripts clásicos, sin type="module").
- No inventar precios, tallas, medidas, tiempos ni políticas: los textos entre corchetes [Completar...] los llena el dueño.
- Evitar !important salvo que sea imprescindible, y justificarlo con un comentario.

## Al terminar cada tarea
Informa: archivos modificados, qué se ajustó en estilos.css para mantener el diseño responsive y qué anchos conviene probar manualmente (por ejemplo 360, 390, 768 y 1280px).

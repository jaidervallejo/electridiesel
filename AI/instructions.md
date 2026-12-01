Actúa como desarrollador frontend senior. Construye una página web informativa, responsive y optimizada para SEO, tomando como referencia visual principal la imagen adjunta. usa ![Imagen de referencia](./electridiesel-complete.png) como referencia. Debe ser lo mas parecido posible, la parte movil aparece al lado derecho de la imagen.

Antes de programar:
1. Analiza la imagen: estructura, orden y distribución de secciones, colores, jerarquía visual, tipografías aproximadas, tarjetas, botones y espacios.
2. Si ya existe un proyecto, revisa su estructura y sigue sus convenciones. Si no existe, crea uno nuevo con Astro.
3. No uses una plantilla prediseñada de Astro: crea un diseño propio, inspirado lo más fielmente posible en la imagen.
4. No inventes información real del negocio. Usa textos e imágenes provisionales fáciles de reemplazar.
5. Respeta las instrucciones específicas de este prompt aunque algún detalle no se vea con claridad en la imagen.
6. Mantén la accesibilidad, el rendimiento y la optimización SEO como prioridades.
7. Los conjuntos de marcas y demás datos deben estar en archivos de datos o variables independientes, no hardcodeados en los componentes visuales. Hardcoding lo menos posible, que todo esté bien organizado, si necesitas crear carpetas adelante.

OBJETIVO
Crear una página de una sola vista para un negocio de repuestos y servicios. Debe parecerse visualmente a la referencia y funcionar correctamente en escritorio, tablet y móvil. Será informativa: las personas interesadas en comprar o cotizar contactarán al negocio mediante WhatsApp.

TECNOLOGÍA
- Usa Astro y CSS personalizado.
- Mantén JavaScript al mínimo, solo para las interacciones necesarias.
- No uses React, CMS ni dependencias innecesarias.
- No es obligatorio usar Tailwind.
- El sitio debe poder compilarse como sitio estático y publicarse en un hosting estático común.
- Organiza el código en componentes reutilizables y mantenibles.

ESTILO Y RESPONSIVIDAD
- Mantén la paleta de la imagen de referencia, especialmente sus tonos oscuros, amarillo y blanco.
- Define los colores mediante variables CSS.
- Conserva en lo posible la composición, la jerarquía y el estilo de la referencia; evita un diseño genérico.
- Usa espacios para imágenes provisionales donde todavía no haya imágenes reales, conservando proporciones adecuadas.
- Adapta la composición a móvil: sin desbordamientos, textos legibles, botones cómodos de pulsar y navegación adecuada.
- No agregues colores, efectos ni elementos decorativos que no encajen con la referencia.

ESTRUCTURA Y ORDEN
Reproduce las secciones visibles en la imagen y organiza la página así, ajustando los nombres de las secciones a los de la referencia cuando corresponda:

1. Encabezado y navegación.
2. Portada o sección principal, si aparece en la imagen.
3. Sección de slogan, antes de la sección de repuestos/marcas.
   - Incluye una frase genérica provisional relacionada con la confianza, la calidad o la disponibilidad de repuestos.
   - Debe tener una presentación visual destacada, coherente con la imagen, y adaptarse bien a móvil.
   - Deja el texto en un lugar fácil de editar.
4. Sección de repuestos organizada por marca.
5. Sección de servicios.
6. Sección de misión y visión.
7. Sección “¿Por qué elegirnos?” con un texto provisional coherente con el negocio.
8. Sección para solicitar cotización o contactar por WhatsApp, inmediatamente después de “¿Por qué elegirnos?”.
9. Pie de página.

Si la imagen muestra otras secciones importantes, consérvalas y ubícalas de forma coherente. No elimines elementos relevantes de la referencia.

REPUESTOS POR MARCA
- Presenta una tarjeta por cada marca de repuestos.
- Al pulsar una tarjeta, abre un diálogo/modal accesible dentro de la misma página, sin navegar a otra URL.
- El diálogo debe mostrar el nombre de la marca y un listado elegante de algunos de sus productos.
- Solo debe estar abierto un diálogo a la vez.
- El usuario debe poder cerrar el diálogo mediante un botón claramente visible, haciendo clic fuera del diálogo si es apropiado y pulsando Escape.
- El diálogo debe ser accesible por teclado y lector de pantalla. Gestiona correctamente el foco y usa elementos semánticos, como `<dialog>`, cuando sea compatible con la implementación.
- En móvil, adapta el diálogo al espacio disponible; puede ocupar casi todo el ancho o presentarse como un panel inferior, pero debe seguir siendo fácil de cerrar y leer.
- No hardcodees marcas ni productos dentro de los componentes visuales. Guárdalos en un archivo de datos independiente, por ejemplo `src/data/brands.js`.
- La estructura de datos debe permitir añadir, editar o quitar marcas y productos sin modificar la presentación.
- Cada producto debe poder tener, como mínimo, nombre y descripción breve. Deja la estructura preparada para incluir imágenes u otros datos posteriormente.
- Usa contenido provisional claramente identificable.
- Las tarjetas deben indicar de forma comprensible que se pueden abrir para consultar los productos.

SERVICIOS
- Conserva la presentación de servicios de la imagen de referencia lo más fielmente posible.
- Los servicios son informativos y no deben desplegar contenido ni abrir ventanas.
- Usa contenido provisional fácil de reemplazar.

MISIÓN Y VISIÓN
- Incluye una sección que presente la misión y la visión del negocio.
- Usa textos provisionales editables; no inventes afirmaciones específicas de la empresa.
- Diseña la sección con el mismo lenguaje visual de la referencia.

“¿POR QUÉ ELEGIRNOS?” Y COTIZACIÓN
- Incluye una sección titulada “¿Por qué elegirnos?” antes de la sección de cotización por WhatsApp.
- Añade un texto provisional coherente con un negocio de repuestos y servicios, sin afirmar datos no proporcionados, como años de experiencia, garantías o cantidad de clientes.
- A continuación, incluye una llamada a solicitar cotización mediante WhatsApp.

WHATSAPP
- Crea un componente reutilizable e independiente para los botones o enlaces de WhatsApp, ya que aparecerán en varias secciones.
- El componente debe aceptar al menos el teléfono, el mensaje y el texto visible del botón. Permite personalizar su variante visual cuando sea necesario.
- Deja teléfono y mensajes provisionales centralizados en una configuración fácil de cambiar.
- Genera enlaces en formato `https://wa.me/NUMERO?text=MENSAJE`, codificando correctamente el mensaje para URL.
- En los productos, el mensaje debe poder incluir el nombre de la marca o del producto.
- En otras secciones, usa un mensaje general de cotización.
- No afirmes que el mensaje se envía automáticamente: el visitante debe confirmarlo dentro de WhatsApp.

SEO, ACCESIBILIDAD Y RENDIMIENTO
- Usa HTML semántico y un solo H1 principal; organiza correctamente los demás encabezados.
- Añade título SEO, descripción, metadatos Open Graph y una etiqueta canónica preparada para completar cuando se defina el dominio.
- Incluye `robots.txt` y `sitemap.xml` si encajan con la configuración del proyecto.
- No inventes ciudad, dirección, teléfono, reseñas, certificaciones ni datos estructurados del negocio. Deja los datos preparados para completarlos después.
- Añade textos alternativos útiles a las imágenes informativas; marca como decorativas las imágenes que no aporten información.
- Asegura contraste legible, foco visible, navegación por teclado y controles accesibles.
- Optimiza las imágenes y utiliza carga diferida cuando corresponda.
- Evita JavaScript, animaciones y recursos externos innecesarios.

ENTREGA Y VERIFICACIÓN
- Implementa la página completa; no te limites a proponer un diseño o entregar fragmentos.
- Verifica que el proyecto compile y corrige los errores.
- Al terminar, indica:
  1. Qué archivos creaste o modificaste.
  2. Cómo ejecutar el proyecto localmente.
  3. Dónde reemplazar textos e imágenes.
  4. Dónde administrar marcas y productos.
  5. Dónde cambiar el teléfono y los mensajes de WhatsApp.
  6. Dónde editar los datos SEO.
- Si la imagen contiene algo ilegible o algún detalle admite varias interpretaciones, toma una decisión razonable, déjala fácil de cambiar y explica brevemente qué asumiste.

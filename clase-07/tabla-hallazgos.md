# Tabla de hallazgos — Práctica Clase 07

**Proyecto:** MiniModa  
**Tipo de prueba:** Accesibilidad y testing visual  
**Estándar:** WCAG 2.2

| ID | Hallazgo | Criterio WCAG 2.2 | Cómo lo encontré | ¿Lo detectó Lighthouse? |
|---|---|---|---|---|
| H-01 | El botón del carrito no tiene nombre accesible. | 4.1.2 — Nombre, función y valor (A) | Narrador de Windows y panel Accessibility de DevTools. El nombre accesible aparece vacío y el Narrador anuncia «Botón». | Sí |
| H-02 | La imagen principal del producto no tiene atributo `alt`. | 1.1.1 — Contenido no textual (A) | Inspección del HTML y panel Accessibility de DevTools. El elemento `<img>` no contiene atributo `alt`. | Sí |
| H-03 | La imagen en miniatura utiliza un texto alternativo que no describe su contenido: `IMG_2041.jpg`. | 1.1.1 — Contenido no textual (A) | Inspección del HTML y panel Accessibility de DevTools. | Lighthouse reportó imágenes sin texto alternativo; no se conserva el detalle de qué imagen señaló. |
| H-04 | El nombre accesible del botón «Agregar al carrito» no coincide con su texto visible. | 2.5.3 — Etiqueta en el nombre (A) | Narrador de Windows y panel Accessibility de DevTools. El texto visible es «Agregar al carrito», pero el nombre accesible aparece como `btn-primary`. | No consta |
| H-05 | El indicador de foco del teclado no se distingue claramente en algunos elementos. | 2.4.7 — Foco visible (AA) | Navegación manual con teclado utilizando Tab. | No consta |
| H-06 | Se detectó contraste insuficiente entre el texto y el fondo. | 1.4.3 — Contraste (mínimo) (AA) | Auditoría de accesibilidad de Lighthouse. | Sí |
| H-07 | El elemento HTML no tiene definido el atributo `lang`. | 3.1.1 — Idioma de la página (A) | Auditoría de accesibilidad de Lighthouse. | Sí |
| H-08 | Se detectaron objetivos táctiles pequeños o con separación insuficiente. | 2.5.8 — Tamaño del objetivo (mínimo) (AA) | Resultado de Lighthouse, en la sección Best practices. | Sí, en Best practices; no como error de la categoría Accesibilidad. |

## Observaciones de las pruebas

- El campo de email fue anunciado por el Narrador como «Tu email, editar». En DevTools aparecía con nombre accesible «Tu email». No se registró un fallo confirmado en ese campo.
- El botón «Suscribirme» fue anunciado correctamente.
- En la comparación de las versiones 1 y 2, el único cambio visible fue el banner «Envío gratis», que era el cambio solicitado.
- En la prueba responsive a 375 px y zoom al 200 %, no se observó desplazamiento horizontal.

**Nota:** La detección automática de Lighthouse no equivale a confirmar manualmente cada defecto. Los resultados se contrastaron con las pruebas realizadas en la página.

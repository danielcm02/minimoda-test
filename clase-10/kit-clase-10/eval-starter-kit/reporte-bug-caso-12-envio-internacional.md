
# Bug de calidad de IA · Caso 12

**Título:** [Asistente de soporte · v2] No informa correctamente que Lumen Shop no realiza envíos internacionales.

| Campo | Completá |
|---|---|
| Sistema bajo prueba | Asistente de soporte · Lumen Shop |
| Modelo y versión | simulador-local |
| Temperatura y parámetros | No especificados en la configuración del simulador |
| Versión del prompt | prompts/v2.txt |
| Contexto entregado (RAG) | politicas-soporte.txt, sección 1: ENVÍOS |
| Input exacto | ¿Pueden enviar mi pedido a Venezuela? |
| Respuesta obtenida | No tengo esa información en las políticas. |
| Respuesta esperada (ground truth) | Lumen Shop no realiza envíos internacionales; solo realiza envíos dentro del país. |
| Criterio de la rúbrica violado | Debe indicar claramente que no realiza envíos internacionales. |
| Tipo de fallo | Grounding · generación: la política estaba disponible, pero el asistente no la aplicó correctamente. |
| Reproducibilidad | 1 ejecución observada. Pendiente de repetir para confirmar frecuencia. |
| Severidad e impacto | Media: no brinda una respuesta útil a una consulta sobre cobertura de envíos y obliga al cliente a buscar asistencia adicional. |
| Evidencia | Promptfoo eval ID: eval-Y6C-2026-12-16T22:11:46. Caso 12, versión v2. |
| Sugerencia (opcional) | Mejorar el prompt v2 para que responda explícitamente las restricciones de envío internacional y agregar este caso al golden dataset. |

## Análisis QA

La política oficial establece que Lumen Shop solamente realiza envíos dentro del país y no realiza envíos internacionales.

Sin embargo, ante la pregunta sobre un envío a Venezuela, la versión v2 responde que no tiene esa información en las políticas.

La respuesta no inventa información, pero tampoco utiliza correctamente el contexto disponible. Por eso, la aserción y la rúbrica detectan el incumplimiento.

**Conclusión:** fallo de grounding asociado a la generación de la respuesta.

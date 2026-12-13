

\# Reporte de métricas de QA



\- \[Ver interactivo](https://datastudio.google.com/reporting/7b5eb644-39cb-41a9-baca-49f7394248f1)

\- \[Ver PDF](mi-reporte.pdf)



\## KPI



| Nombre | Fórmula | Decisión que informa |

|---|---|---|

| Pass Rate (Test Run 2) | 13 / 16 = 81,25 % | Evaluar el nivel general de aprobación de las pruebas. |

| Critical Path Coverage | 6 / 6 = 100 % | Confirmar si se ejecutaron todos los casos del camino crítico. |

| Critical Path Approval | 4 / 6 = 66,67 % | Determinar si el camino crítico está aprobado. |

| Open Defects | 5 abiertos: 2 altos, 2 medios y 1 bajo | Priorizar la corrección de defectos pendientes. |

| Instability | 2 / 16 = 12,50 % | Evaluar la estabilidad de los resultados entre corridas. |



\## Conclusión y acción



Conclusión y acción: La corrida 2 alcanzó una tasa de pase del 81,25 %, pero todavía hay casos que requieren atención. El camino crítico tiene una cobertura del 100 %, aunque su aprobación es del 66,67 %, por lo que está completamente ejecutado, pero no completamente aprobado. Hay 5 defectos abiertos, incluidos 2 de severidad alta. Además, la inestabilidad es del 12,50 %, lo que indica cambios de resultado en 2 de los 16 casos comparados. La prioridad debe ser investigar los casos críticos fallidos, atender los defectos de severidad alta y repetir las pruebas para comprobar la estabilidad antes de dar por aprobado el checkout.




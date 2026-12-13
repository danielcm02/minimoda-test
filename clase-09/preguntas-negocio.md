\# Preguntas de negocio — Checkout MiniModa



\## 1. Decisión que se quiere tomar



Determinar si el proceso de Checkout de MiniModa está suficientemente probado y estable para considerarlo aprobado o si requiere nuevas pruebas y correcciones antes de darlo por bueno.



\## 2. Quién toma la decisión



El equipo de QA, con participación del Product Owner (PO) si debe tomarse una decisión de aprobación o no aprobación (Go/No-Go).



\## 3. Preguntas de negocio y KPI



\### Pregunta 1



\*\*¿Qué porcentaje de los casos ejecutados en la segunda corrida pasó correctamente?\*\*



\- KPI: Pass Rate (Test Run 2).

\- Numerador: 13 casos pasados.

\- Denominador: 16 casos ejecutados.

\- Resultado: 81,25 %.

\- Meta de ejemplo: ≥ 95 %.



\### Pregunta 2



\*\*¿Se ejecutaron todos los casos del camino crítico y cuántos fueron aprobados?\*\*



\- KPI 1: Critical Path Coverage.

&#x20; - Numerador: 6 casos críticos ejecutados.

&#x20; - Denominador: 6 casos críticos planificados.

&#x20; - Resultado: 100 %.

\- KPI 2: Critical Path Approval.

&#x20; - Numerador: 4 casos críticos pasados.

&#x20; - Denominador: 6 casos críticos ejecutados.

&#x20; - Resultado: 66,67 %.

\- Meta de ejemplo: 100 % de cobertura y 100 % de aprobación.



\### Pregunta 3



\*\*¿Cuántos defectos continúan abiertos y qué severidad tienen?\*\*



\- KPI: Open Defects.

\- Numerador: 5 defectos abiertos.

\- Denominador: No aplica; es un conteo.

\- Desglose: 2 de severidad alta, 2 media y 1 baja.

\- Meta de ejemplo: 0 defectos abiertos de severidad alta.



\### Pregunta 4



\*\*¿Los resultados de las pruebas se mantienen estables entre ambas corridas?\*\*



\- KPI: Instability.

\- Numerador: 2 casos con cambios de resultado.

\- Denominador: 16 casos comparados.

\- Resultado: 12,50 %.

\- Meta de ejemplo: 0 % de inestabilidad.



\## 4. Decisión que informa el reporte



Los resultados permiten identificar qué aspectos del Checkout requieren atención antes de considerarlo aprobado: los casos críticos fallidos, los defectos abiertos y los cambios de resultado entre corridas.


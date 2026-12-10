# Clase 08 — SQL para QA

**Práctica:** Investigar bugs con SQL en MiniModa v1.

## Objetivo

Utilizar consultas SQL compatibles con SQLite para analizar los datos de MiniModa v1, investigar posibles defectos y documentar los resultados obtenidos.

## Actividades realizadas

### Reto 1 — Consultas SQL

Resolución de 10 consultas para explorar los datos de clientes, productos, pedidos, ventas, inventario y pagos.

### Reto 2 — Investigación del cupón MODA15

Análisis de las diferencias en el cálculo del descuento, comparando los resultados por versión, canal y aplicación del envío.

### Reto 3 — Investigación de stock negativo

Análisis cronológico de las unidades pagadas de Campera Puffer Rosa para comprobar si las ventas superaron el inventario inicial.

### Reto 4 — Documentación del defecto

Registro en Qase del defecto:

**Stock negativo en Campera Puffer Rosa después de registrar pedidos pagados.**

- ID: D-1
- Estado: Open
- Severidad: Major
- Causa raíz: pendiente de investigación.

## Evidencias

Las capturas de las consultas SQL y del registro del defecto se encuentran en la carpeta [`evidencias/`](evidencias/).

El informe de investigación está disponible en [`evidencias/informe-bug-stock-negativo.md`](evidencias/informe-bug-stock-negativo.md).

## Herramientas utilizadas

- SQLite
- SQL
- PowerShell
- Qase
- GitHub

## Resultado

Se identificaron inconsistencias en el cálculo del descuento MODA15 y un inventario negativo en Campera Puffer Rosa. Los resultados fueron documentados mediante consultas SQL, evidencias y un registro de defecto en Qase.
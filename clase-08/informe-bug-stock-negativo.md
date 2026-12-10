# Informe de bug — Stock negativo en Campera Puffer Rosa

## 1. Síntoma

El producto Campera Puffer Rosa (ID 7, SKU MM-CAM-07) presenta un stock actual de -3 unidades en la base de datos MiniModa v1.

## 2. Regla de negocio

No se debe vender más unidades de las disponibles. El stock actual nunca debe ser negativo.

## 3. Hipótesis

Se registraron pedidos pagados por una cantidad de unidades superior al stock inicial disponible del producto.

## 4. Consulta SQL

```sql
SELECT
    p.id AS pedido_id,
    p.creado_en AS fecha_hora,
    i.cantidad AS unidades,
    SUM(i.cantidad) OVER (
        ORDER BY p.creado_en, p.id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS unidades_acumuladas,
    pr.stock_inicial,
    pr.stock_inicial - SUM(i.cantidad) OVER (
        ORDER BY p.creado_en, p.id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS stock_restante
FROM pedidos p
JOIN items i ON i.pedido_id = p.id
JOIN productos pr ON pr.id = i.producto_id
WHERE i.producto_id = 7
  AND p.estado = 'pagado'
ORDER BY p.creado_en, p.id;
```

## 5. Resultado obtenido

- Stock inicial: 12 unidades.
- Pedidos pagados analizados: 11.
- Unidades acumuladas: 15.
- Stock actual registrado: -3.

| Pedido | Unidades | Acumulado | Stock restante |
|---|---:|---:|---:|
| 1114 | 2 | 12 | 0 |
| 1115 | 1 | 13 | -1 |
| 1116 | 1 | 14 | -2 |
| 1117 | 1 | 15 | -3 |

El pedido 1114 alcanza las 12 unidades disponibles. El pedido 1115 es el primero que supera el inventario.

## 6. Impacto

El inventario del producto queda inconsistente, con un stock registrado de -3 unidades. Esto puede provocar que el sistema muestre información incorrecta sobre la disponibilidad del producto y permita nuevas ventas sin existencias suficientes.

El impacto sobre compras reales de clientes no ha sido comprobado en esta práctica.

## 7. Conclusión

La consulta confirma que las unidades incluidas en pedidos pagados superan el stock inicial en 3 unidades.

El primer pedido que supera la disponibilidad es el 1115, registrado el 14/11/2026 a las 23:15:02 UTC (20:15:02 en Argentina).

Los pedidos 1115, 1116 y 1117 se registraron en un intervalo de tres segundos. Este patrón merece investigación, pero los datos consultados no permiten confirmar la causa técnica del defecto.

**Causa raíz:** pendiente de investigación.
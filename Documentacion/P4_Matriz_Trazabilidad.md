# P4. MATRIZ DE TRAZABILIDAD

**Proyecto:** Laboratorio 10 – Calidad de Software  
**Responsable:** Leonardo Ruben Arce Mayhua

## 1. Matriz de requisitos y pruebas

| Requisito | Criterio de aceptación | Prueba asociada | Versión | Ejecución | Resultado | Incidencia |
|---|---|---|---|---|---|---|
| RQ-01: Sin descuento | Un monto de S/ 99 debe retornar S/ 99. | test_menor | Corregida | Ejecución local final | Aprobado | Ninguna |
| RQ-02: Con descuento | S/ 100 debe retornar S/ 90 y S/ 101 debe retornar S/ 91. | test_umbral y test_mayor | Corregida | Ejecución local final | Aprobado | INC-01 (cerrada) |
| RQ-03: Rechazo de negativos | Un monto de S/ -1 debe generar ValueError. | test_negativo | Corregida | Ejecución local final | Aprobado | Ninguna |

## 2. Trazabilidad de la versión inicial

| Requisito | Pruebas ejecutadas | Resultado observado | Incidencia |
|---|---|---|---|
| RQ-01 | test_menor | Aprobado | Ninguna |
| RQ-02 | test_umbral y test_mayor | Parcial: test_umbral falló y test_mayor aprobó | INC-01 |
| RQ-03 | test_negativo | Aprobado | Ninguna |

## 3. Trazabilidad de la versión corregida

| Requisito | Pruebas ejecutadas | Resultado observado | Estado |
|---|---|---|---|
| RQ-01 | test_menor | Aprobado | Validado |
| RQ-02 | test_umbral y test_mayor | Ambas aprobadas | Validado |
| RQ-03 | test_negativo | Aprobado | Validado |

## 4. Resultado de la trazabilidad

- Requisitos evaluados: 3.
- Requisitos validados: 3.
- Trazabilidad validada: 3/3 × 100 = 100 %.

**Conclusión:** Los tres requisitos funcionales fueron comprobados mediante sus respectivas pruebas automatizadas. La incidencia INC-01 relacionada con el límite de aplicación del descuento fue corregida y las pruebas asociadas fueron ejecutadas nuevamente.
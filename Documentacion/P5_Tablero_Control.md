# P5. TABLERO DE CONTROL DE CALIDAD

**Proyecto:** Laboratorio 10 – Calidad de Software  
**Responsable:** Leonardo Ruben Arce Mayhua

## 1. Indicadores de calidad

| Indicador | Línea base (inicial) | Valor final (corregido) | Meta |
|---|---:|---:|---:|
| Pruebas aprobadas | 3/4 = 75 % | 4/4 = 100 % | 100 % |
| Trazabilidad validada | 2/3 = 66.7 %* | 3/3 = 100 %* | 100 % |
| Defectos altos abiertos | 1 | 0 | 0 |
| Hallazgos de Ruff | No registrado | 0 | 0 |

*Los valores de trazabilidad son los valores de referencia del laboratorio. Deben confirmarse con las evidencias reales de la matriz P4.*

## 2. Análisis de resultados

### Indicador 1: Pruebas aprobadas

En la versión inicial aprobaron tres de las cuatro pruebas, lo que representa un 75 %. La prueba test_umbral detectó un error cuando el monto era exactamente S/ 100. Después de corregir la condición del programa, las cuatro pruebas aprobaron, alcanzando el 100 %.

### Indicador 2: Trazabilidad validada

La matriz de trazabilidad permite relacionar los tres requisitos funcionales con sus pruebas y evidencias. En la versión corregida, los tres requisitos quedaron validados, siempre que se conserven sus evidencias de ejecución.

### Indicador 3: Defectos altos abiertos

Inicialmente se identificó un defecto de severidad alta relacionado con la aplicación del descuento. Después de modificar la condición de monto > 100 a monto >= 100 y repetir las pruebas, la incidencia INC-01 quedó cerrada.

### Indicador 4: Análisis estático

En la versión corregida se ejecutó Ruff y el resultado fue: All checks passed!. Por lo tanto, se registran cero hallazgos en el análisis estático final. El resultado de la versión inicial no fue registrado.

## 3. Decisión de liberación

**Estado: Pendiente de confirmación documental.**

La versión corregida cumple con los resultados locales conocidos de pruebas automatizadas y análisis estático. Sin embargo, antes de autorizar la liberación del piloto se debe confirmar que la matriz de trazabilidad y las evidencias corresponden a la misma versión final y que todos los controles requeridos están documentados.

## 4. Evidencias

- Pruebas iniciales: `evidencias/version_inicial/pruebas_iniciales.png`
- Pruebas corregidas: `evidencias/version_corregida/pruebas_corregidas.png`
- Ruff corregido: `evidencias/version_corregida/ruff_corregido.png`
- Matriz de trazabilidad: `documentacion/P4_Matriz_Trazabilidad.md`
- Incidencia: `documentacion/P3_Incidencia.md`
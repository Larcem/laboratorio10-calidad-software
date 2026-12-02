# P5. TABLERO DE CONTROL DE CALIDAD

## 1. Datos generales

- **Proyecto:** Laboratorio 10 – Implementación de Modelo de Calidad de Software.
- **Responsable:** Leonardo Ruben Arce Mayhua.
- **Versión evaluada:** 1.0 – Versión corregida.
- **Herramientas:** Python, unittest, Ruff y GitHub Actions.

## 2. Indicadores de calidad

| Indicador | Línea base (inicial) | Valor final (corregido) | Meta |
|---|---:|---:|---:|
| Pruebas aprobadas | 3/4 = 75 % | 4/4 = 100 % | 100 % |
| Trazabilidad validada | 2/3 = 66.7 % | 3/3 = 100 % | 100 % |
| Defectos altos abiertos | 1 | 0 | 0 |
| Hallazgos de Ruff | No registrado | 0 | 0 |

## 3. Análisis de indicadores

### 3.1. Pruebas automatizadas

En la versión inicial se aprobaron tres de las cuatro pruebas, alcanzando un 75 %. La prueba `test_umbral` detectó un error cuando el monto de compra era exactamente S/ 100, debido a que el programa no aplicaba el descuento correspondiente.

Después de corregir la condición de comparación, las cuatro pruebas aprobaron, alcanzando el 100 % establecido como meta.

### 3.2. Trazabilidad validada

La matriz P4 relaciona los tres requisitos funcionales con sus respectivas pruebas y resultados. En la versión corregida se validaron los tres requisitos, obteniendo un resultado de 100 % de trazabilidad.

### 3.3. Defectos altos abiertos

En la evaluación inicial se identificó un defecto de severidad alta relacionado con el límite de aplicación del descuento. Después de corregir la condición y ejecutar nuevamente las pruebas, la incidencia INC-01 quedó cerrada. Por lo tanto, el número de defectos altos abiertos es cero.

### 3.4. Análisis estático

Se utilizó Ruff para evaluar el código fuente. En la versión corregida se obtuvo el resultado `All checks passed!`, lo que indica que no se encontraron hallazgos en el análisis estático ejecutado.

El resultado de Ruff correspondiente a la versión inicial no fue registrado, por lo que no se establece una comparación numérica para ese momento.

### 3.5. Automatización de controles

Se configuró GitHub Actions mediante el archivo `calidad.yml`. El flujo automatiza la instalación de Ruff y la ejecución del análisis estático y las pruebas unitarias.

La ejecución del flujo finalizó correctamente, permitiendo comprobar los controles automatizados sobre el repositorio.

## 4. Evidencias de los indicadores

- Pruebas iniciales: `evidencias/version_inicial/pruebas_iniciales.png`.
- Pruebas corregidas: `evidencias/version_corregida/pruebas_corregidas.png`.
- Análisis estático final: `evidencias/version_corregida/ruff_corregido.png`.
- Ejecución automatizada: `evidencias/version_corregida/github_actions.png`.
- Matriz de trazabilidad: `documentacion/P4_Matriz_Trazabilidad.md`.
- Registro de incidencia: `documentacion/P3_Incidencia.md`.

## 5. Evaluación general

Los resultados finales muestran que se alcanzaron las metas establecidas para las pruebas automatizadas, la trazabilidad, los defectos altos abiertos y el análisis estático. Además, la automatización mediante GitHub Actions permitió ejecutar los controles de calidad de manera integrada con el repositorio.

## 6. Decisión de liberación

**DECISIÓN: LIBERACIÓN APROBADA.**

Se aprueba la liberación de la versión corregida del piloto debido a que se alcanzaron los objetivos de calidad establecidos: cuatro pruebas automatizadas aprobadas, tres requisitos validados, cero defectos altos abiertos y cero hallazgos de Ruff.

La aprobación considera que las evidencias registradas corresponden a la misma versión final evaluada y que la ejecución de GitHub Actions finalizó correctamente.
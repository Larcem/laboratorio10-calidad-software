# P6. ACTA DE REVISIÓN Y MEJORA

## 1. Datos generales

- **Proyecto:** Laboratorio 10 – Implementación de Modelo de Calidad de Software.
- **Responsable de la revisión:** Leonardo Ruben Arce Mayhua.
- **Versión revisada:** 1.0 – Versión corregida.
- **Fecha de revisión:** 02/12/2026.
- **Tipo de revisión:** Revisión de calidad del piloto.

## 2. Objetivo de la revisión

Evaluar los resultados obtenidos durante la implementación del proceso de calidad de software, verificando el cumplimiento de los requisitos funcionales, las pruebas automatizadas, el análisis estático, la trazabilidad y el registro de incidencias.

## 3. Evaluación de criterios

| Criterio | Resultado | Evidencia | Observación |
|---|---|---|---|
| Requisitos funcionales | Cumple | P4 – Matriz de trazabilidad | Los tres requisitos tienen pruebas asociadas. |
| Pruebas automatizadas | Cumple | Ejecución de unittest | Las cuatro pruebas aprobaron en la versión corregida. |
| Corrección de defectos | Cumple | P3 – Incidencia INC-01 | Se corrigió la condición del límite de descuento. |
| Análisis estático | Cumple | Ejecución de Ruff | No se encontraron problemas en la versión corregida. |
| Trazabilidad | Pendiente de verificación documental | P4 – Matriz de trazabilidad | Se deben comprobar los enlaces o rutas de las evidencias. |
| Automatización con GitHub Actions | Pendiente de verificación | Workflow de GitHub Actions | Se debe confirmar una ejecución exitosa del flujo. |

## 4. Hallazgos identificados

### Hallazgo 01: Error en el límite de aplicación del descuento

- **Descripción:** La versión inicial no aplicaba el descuento cuando el monto era exactamente S/ 100.
- **Causa:** Se utilizó el operador mayor que (>) en lugar de mayor o igual que (>=).
- **Corrección:** Se modificó la condición para incluir el monto límite de S/ 100.
- **Resultado:** Las cuatro pruebas automatizadas aprobaron después de la corrección.
- **Estado:** Cerrado.

### Hallazgo 02: Consolidación de evidencias

- **Descripción:** Es necesario verificar que las capturas de las pruebas, Ruff y GitHub Actions estén guardadas y relacionadas con la misma versión corregida.
- **Acción de mejora:** Organizar las evidencias y registrar sus rutas o enlaces en la documentación.
- **Estado:** Pendiente de verificación.

## 5. Acciones de mejora

| Acción | Responsable | Plazo | Estado |
|---|---|---|---|
| Organizar las evidencias de las versiones inicial y corregida | Estudiante | Antes de la entrega | Pendiente |
| Verificar la matriz de trazabilidad con sus evidencias | Estudiante | Antes de la entrega | Pendiente |
| Confirmar la ejecución exitosa de GitHub Actions | Estudiante | Antes de la entrega | Pendiente |
| Revisar que todos los documentos estén en el repositorio | Estudiante | Antes de la entrega | Pendiente |

## 6. Decisión de liberación

**Decisión: LIBERACIÓN PENDIENTE DE CONFIRMACIÓN.**

La versión corregida cumple con los resultados locales conocidos: las cuatro pruebas automatizadas aprobaron y Ruff finalizó sin hallazgos. Además, se corrigió la incidencia relacionada con el límite de aplicación del descuento.

Sin embargo, antes de autorizar la liberación del piloto se debe verificar que las evidencias estén completas, que la trazabilidad esté respaldada documentalmente y que GitHub Actions tenga una ejecución exitosa correspondiente a la versión final.

La liberación se autorizará cuando se cumplan todos los criterios establecidos en el laboratorio.

## 7. Conclusión de la revisión

La implementación del proceso permitió identificar y corregir un defecto funcional que afectaba el cálculo del descuento. La ejecución de las pruebas después de la corrección permitió comprobar el comportamiento esperado del programa. Como mejora, se establece la necesidad de mantener organizadas las evidencias y verificar todos los controles antes de realizar la liberación definitiva.
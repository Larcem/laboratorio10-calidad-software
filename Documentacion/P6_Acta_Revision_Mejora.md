# P6. ACTA DE REVISIÓN Y MEJORA

## 1. Datos generales

- **Proyecto:** Laboratorio 10 – Implementación de Modelo de Calidad de Software.
- **Responsable de la revisión:** Leonardo Ruben Arce Mayhua.
- **Versión revisada:** 1.0 – Versión corregida.
- **Fecha de revisión:** 02/12/2026.
- **Tipo de revisión:** Revisión de calidad del piloto.

## 2. Objetivo de la revisión

Evaluar los resultados obtenidos durante la implementación del proceso de calidad de software, verificando el cumplimiento de los requisitos funcionales, las pruebas automatizadas, el análisis estático, la trazabilidad y la automatización de controles mediante GitHub Actions.

## 3. Evaluación de criterios

| Criterio | Resultado | Evidencia | Observación |
|---|---|---|---|
| Requisitos funcionales | Cumple | P4 – Matriz de trazabilidad | Los tres requisitos tienen pruebas asociadas y resultados aprobados. |
| Pruebas automatizadas | Cumple | unittest | Las cuatro pruebas aprobaron en la versión corregida. |
| Corrección de defectos | Cumple | P3 – Incidencia INC-01 | Se corrigió el error en el límite de aplicación del descuento. |
| Análisis estático | Cumple | Ruff | El análisis final terminó sin hallazgos. |
| Trazabilidad | Cumple | P4 – Matriz de trazabilidad | Los tres requisitos fueron relacionados con sus pruebas y resultados. |
| Automatización | Cumple | GitHub Actions | El flujo de integración y controles finalizó correctamente. |

## 4. Hallazgos identificados

### Hallazgo 01: Error en el límite de aplicación del descuento

- **Descripción:** La versión inicial no aplicaba el descuento cuando el monto era exactamente S/ 100.
- **Causa:** Se utilizó el operador mayor que (>) en lugar de mayor o igual que (>=).
- **Corrección aplicada:** Se modificó la condición para incluir el monto límite de S/ 100.
- **Resultado:** Las cuatro pruebas automatizadas aprobaron después de la corrección.
- **Estado:** Cerrado.

### Hallazgo 02: Necesidad de mantener las evidencias organizadas

- **Descripción:** Para facilitar futuras revisiones, es importante conservar las evidencias de cada versión y relacionarlas con los documentos del proceso.
- **Acción de mejora:** Mantener las capturas de pruebas, Ruff y GitHub Actions organizadas dentro del repositorio.
- **Estado:** Implementado como parte de la organización de la entrega.

## 5. Acciones de mejora

| Acción de mejora | Responsable | Plazo | Estado |
|---|---|---|---|
| Mantener actualizadas las pruebas automatizadas ante cambios en el código | Estudiante | Durante futuras modificaciones | Recomendado |
| Conservar las evidencias de cada ejecución | Estudiante | Durante el desarrollo | Implementado |
| Mantener el flujo de GitHub Actions para verificar los cambios | Estudiante | En futuras actualizaciones | Implementado |
| Revisar la trazabilidad cuando se agreguen nuevos requisitos | Estudiante | En futuras modificaciones | Recomendado |

## 6. Decisión de liberación

**DECISIÓN: LIBERACIÓN APROBADA.**

La versión corregida cumple con los criterios de aceptación establecidos para el piloto. Las cuatro pruebas automatizadas finalizaron correctamente, los tres requisitos funcionales fueron validados, la incidencia INC-01 fue cerrada y Ruff no reportó hallazgos.

Asimismo, GitHub Actions permitió automatizar la ejecución de las pruebas y el análisis estático, finalizando correctamente.

Por lo tanto, se autoriza la liberación de la versión corregida del programa como resultado del proceso de calidad implementado en el laboratorio.

## 7. Conclusiones de la revisión

La implementación del proceso permitió identificar un defecto funcional durante la evaluación inicial y corregirlo mediante una modificación en la condición de aplicación del descuento. La repetición de las pruebas permitió comprobar que el programa cumplía con los requisitos establecidos.

También se comprobó la utilidad de las herramientas de análisis estático y automatización para mejorar el control de calidad del software. Finalmente, se establecieron acciones de mejora orientadas a conservar las evidencias, mantener las pruebas y verificar los cambios futuros del programa.
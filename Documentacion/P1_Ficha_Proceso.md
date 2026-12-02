# P1. FICHA DEL PROCESO DE CALIDAD DE SOFTWARE

## 1. Datos generales

- **Nombre del proceso:** Implementación y control de calidad de software.
- **Versión:** 1.0
- **Responsable:** Leonardo Ruben Arce Mayhua.
- **Modelo de referencia:** CMMI – Nivel de madurez 3 (Definido).
- **Proyecto:** Laboratorio 10 – Calidad de Software.

## 2. Objetivo

Establecer un proceso organizado para verificar la calidad de un programa de cálculo de descuentos, mediante la definición de requisitos, ejecución de pruebas automatizadas, análisis estático, registro de defectos y evaluación de resultados.

## 3. Alcance

El proceso comprende el desarrollo y evaluación de una función en Python encargada de calcular el total de una compra aplicando un descuento de S/ 10 cuando el monto sea igual o superior a S/ 100. También contempla el rechazo de montos negativos.

## 4. Diagnóstico inicial y brechas

- **Brecha 1:** No se contaba inicialmente con un proceso documentado para registrar los requisitos, actividades y criterios de aceptación.
- **Brecha 2:** La versión inicial del programa contenía un defecto en la condición de aplicación del descuento y no existía un registro formal de su corrección.

## 5. Entradas del proceso

- Requisitos funcionales del programa.
- Código fuente inicial (`total.py`).
- Casos de prueba (`test_total.py`).
- Herramientas Python, unittest, Ruff y GitHub Actions.

## 6. Secuencia de actividades y responsables

| Actividad | Responsable | Resultado |
|---|---|---|
| Definir requisitos y alcance | Estudiante | Requisitos documentados |
| Preparar el repositorio | Estudiante | Repositorio GitHub |
| Implementar el programa | Estudiante | Código inicial |
| Ejecutar pruebas | Estudiante | Resultados de pruebas |
| Registrar defectos | Estudiante | Incidencia INC-01 |
| Corregir el defecto | Estudiante | Código corregido |
| Repetir controles | Estudiante | Pruebas aprobadas |
| Evaluar resultados | Estudiante | Indicadores y acta |

## 7. Criterios de aceptación

- Las compras menores a S/ 100 no reciben descuento.
- Las compras iguales o superiores a S/ 100 reciben un descuento de S/ 10.
- Los montos negativos generan una excepción ValueError.
- Las cuatro pruebas automatizadas deben aprobar.
- Ruff debe finalizar sin hallazgos.
- Los requisitos deben estar relacionados con sus respectivas pruebas y evidencias.

## 8. Salidas del proceso

- Código fuente corregido.
- Resultados de las pruebas automatizadas.
- Resultados del análisis estático.
- Registro de incidencias.
- Matriz de trazabilidad.
- Indicadores de calidad.
- Acta de revisión y decisión de liberación.

## 9. Adaptación del proceso

Se aplicó una adaptación didáctica de prácticas de calidad relacionadas con CMMI. El proceso se desarrolló individualmente, utilizando GitHub como repositorio y herramientas gratuitas para las pruebas y el análisis estático. La revisión independiente y la adopción organizacional sostenida quedan fuera del alcance de este piloto.
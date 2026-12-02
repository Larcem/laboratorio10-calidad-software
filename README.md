# Laboratorio 10 – Implementación de Modelo de Calidad de Software

## 1. Datos del estudiante

- **Estudiante:** Leonardo Ruben Arce Mayhua
- **Curso:** Calidad de Software
- **Proyecto:** Implementación de un proceso de calidad para un programa de cálculo de descuentos.

## 2. Descripción del proyecto

El proyecto consiste en implementar y validar un proceso de calidad de software mediante un programa desarrollado en Python. El programa calcula el total de una compra y aplica un descuento de S/ 10 cuando el monto es igual o superior a S/ 100. También rechaza los montos negativos.

Durante la evaluación inicial se identificó un defecto en la condición de aplicación del descuento. Posteriormente, se corrigió el código y se volvieron a ejecutar las pruebas automatizadas.

## 3. Herramientas utilizadas

- Python 3.12.
- unittest para pruebas automatizadas.
- Ruff para análisis estático.
- Git y GitHub para control de versiones.
- GitHub Actions para automatización de controles.

## 4. Estructura del proyecto

- `total.py`: implementación del programa.
- `test_total.py`: pruebas automatizadas.
- `.github/workflows/calidad.yml`: flujo de integración y control de calidad.
- `documentacion/`: plantillas P1, P2, P3, P4, P5 y P6.
- `evidencias/`: capturas de las ejecuciones inicial y corregida.

## 5. Resultados obtenidos

| Control | Resultado |
|---|---|
| Pruebas iniciales | 3 de 4 aprobadas |
| Pruebas corregidas | 4 de 4 aprobadas |
| Análisis estático final | Ruff sin hallazgos |
| Incidencia INC-01 | Corregida |
| GitHub Actions | Ejecución exitosa |

## 6. Documentación

Los documentos del proceso de calidad se encuentran en la carpeta `documentacion/`:

1. P1 – Ficha de proceso.
2. P2 – Tablero Kanban.
3. P3 – Registro de incidencia.
4. P4 – Matriz de trazabilidad.
5. P5 – Tablero de control.
6. P6 – Acta de revisión y mejora.

## 7. Evidencias

Las capturas de las pruebas y controles se encuentran en la carpeta `evidencias/`.

**Repositorio GitHub:** [Agregar enlace del repositorio]

**Ejecución GitHub Actions:** [Agregar enlace de la ejecución exitosa]

## 8. Decisión de liberación

La decisión de liberación se encuentra documentada en el acta P6, considerando los resultados de las pruebas, el análisis estático, la trazabilidad y las evidencias de la versión final.
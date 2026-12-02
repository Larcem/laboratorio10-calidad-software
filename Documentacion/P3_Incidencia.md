# P3. REGISTRO DE INCIDENCIA

**ID:** INC-01  
**Requisito asociado:** RQ-02 – Aplicación del descuento.  
**Prueba asociada:** test_umbral.  
**Versión inicial:** 1.0  
**Estado:** Cerrada.

### 1. Descripción del defecto
Se identificó un error en la función `total(monto)`, debido a que la condición utilizada para aplicar el descuento era `monto > 100`. Esto ocasionaba que las compras de exactamente S/ 100 no recibieran el descuento correspondiente.

### 2. Pasos para reproducir
1. Ejecutar la función `total(100)`.
2. Comparar el resultado obtenido con el resultado esperado.
3. Ejecutar la prueba automatizada `test_umbral`.

### 3. Resultados
- **Entrada:** S/ 100.
- **Resultado esperado:** S/ 90.
- **Resultado observado:** S/ 100.
- **Severidad:** Alta.
- **Tipo de defecto:** Error en una condición lógica.

### 4. Cambio correctivo
Se modificó la condición `monto > 100` por `monto >= 100`, permitiendo aplicar el descuento también cuando la compra es exactamente S/ 100.

### 5. Repetición de pruebas
Después de realizar la corrección se ejecutaron nuevamente las pruebas automatizadas mediante `python -m unittest -v`.

**Resultado:** 4 de 4 pruebas aprobadas (100 %).

También se ejecutó `python -m ruff check`, obteniendo el resultado `All checks passed!`.

### 6. Cierre de incidencia
La incidencia INC-01 se considera cerrada porque el defecto fue corregido y la prueba que inicialmente fallaba ahora se ejecuta satisfactoriamente.
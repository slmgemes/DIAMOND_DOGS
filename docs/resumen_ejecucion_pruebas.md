# RESUMEN DE EJECUCIÓN
**Todo lo ejecutado pasa: 114/114 tests automatizados y todas las verificaciones adicionales con datos, sin fallos.**

Este documento conserva el resultado histórico de una campaña anterior de 64 casos y registra por separado la verificación realizada el 30/11/2026. El plan actualizado está en `docs/plan_pruebas.md` y contiene 65 casos; el nuevo caso CP-GUARDAR-05 no formó parte de la campaña histórica. Los tests automatizados y los casos funcionales manuales son conjuntos de pruebas distintos.

## Resultado histórico documentado

Tras la corrección de las incidencias detectadas en la primera ronda, el registro anterior indica que los 4 casos fallidos se volvieron a ejecutar y pasaron. Ese registro no conserva el resultado individual, la persona ejecutora ni la fecha de cada caso; por tanto, no se presenta como evidencia de la campaña actual.

Resultados de la primera ejecución histórica:

Casos de prueba ejecutados: 64 

Casos correctos (Éxito): 60 (94,03 %)

Casos fallidos: 4 (5,97 %)

Según el registro histórico, tras corregir las incidencias los 4 casos fallidos se volvieron a ejecutar y pasaron: 64 de 64 casos correctos (100 %).

## ERRORES ENCONTRADOS

### Caso 1: CP-IMPORTAR-08

Descripción del error encontrado: El mensaje de error al cargar un archivo vacío (vacio.csv) mostraba un texto genérico fijo en lugar de reflejar el detalle exacto proporcionado por el importador (str(e)).

Tarea de corrección en Taiga: #154

Solución: Se actualizó el bloque de captura de errores en la interfaz para que lea y transmita directamente el mensaje exacto de la excepción del importador (por ejemplo, indicando que el archivo CSV está vacío) acompañado de su solución orientativa correspondiente.

Estado: Corregido

### Caso 2: CP-SEPARAR-05

Descripción del error encontrado: Al introducir un valor inválido o negativo en el campo Semilla de la separación, la interfaz mostraba erróneamente un mensaje relativo al porcentaje de test en lugar del error de la semilla.

Tarea de corrección en Taiga: #155

Solución: Se modificó la validación lógica en "separacion_datos.py" para comprobar específicamente si la semilla es nula, vacía o negativa, y se actualizó el manejador de errores en la interfaz para diferenciar los mensajes, mostrando la solución precisa para la semilla en lugar de confundirla con el porcentaje.

Estado: Corregido

### Caso 3: CP-IMPORTAR-05

Descripción del error encontrado: Al intentar importar un archivo en formato Excel antiguo (.xls), la ejecución fallaba con una excepción interna por falta de la dependencia opcional de lectura (xlrd).

Tarea de corrección en Taiga: #153

Solución: Se añadió la dependencia necesaria en la configuración del proyecto (xlrd).

Estado: Corregido

### Caso 4: CP-SEPARAR-07

Descripción del error encontrado: Al intentar separar un dataset con menos de 5 filas de datos (por ejemplo, 4 filas), la aplicación intentaba realizar la división sin mostrar ningún mensaje de error ni control en la interfaz.

Tarea de corrección en Taiga: #156

Solución: Se añadió la validación estricta del tamaño mínimo de filas (al menos 5) en la lógica de separación y se configuró su correspondiente bloque de captura en la interfaz para mostrar de forma limpia y clara al usuario que el dataset es demasiado pequeño y su solución asociada.

Estado: Corregido

## Verificación realizada el 30/11/2026

### Pruebas automatizadas

- Comando: `uv run pytest`
- Entorno: Windows, Python 3.12.14, pytest 9.1.1.
- Resultado: pasan correctamente los 114 tests automatizados (114/114, 100 %), con 0 fallidos.

### Verificación adicional con los datos locales

- Se importaron `housing.csv`, `housing.xlsx` y `housing.db`: cada uno contiene 20.640 filas y 10 columnas. Coinciden en el orden de columnas y en los 207 valores inexistentes.
- Se probaron eliminación, imputación por media, mediana y constante sobre la partición de `housing.csv`; las cuatro estrategias dejaron los conjuntos sin valores inexistentes.
- Se recorrió con la interfaz de prueba el flujo con `housing.csv`: carga, selección de `median_income` y `median_house_value`, separación 80/20 (16.512 filas de entrenamiento y 4.128 de test), creación, guardado temporal, recuperación y predicción con entrada `3.5`. Resultado: correcto.
- Se recuperó ese modelo, se modificó su descripción, se guardó y se volvió a cargar. La descripción persistió y la fórmula y las métricas no cambiaron. Resultado: correcto.
- La selección de archivos y rutas de guardado se sustituyó por rutas controladas en la prueba de interfaz; por tanto, esto no valida la interacción manual con los diálogos nativos.

### Campaña funcional manual del plan

No se ejecutaron los 65 casos como campaña manual. El repositorio sigue en `feature/152-crear-plan-de-pruebas-funcionales-de-la-aplicacion`, no en `dev`, y el criterio exige que la campaña la realice en `dev` una persona que no haya implementado la funcionalidad. Los archivos `housing.csv`, `housing.xlsx` y `housing.db` están disponibles localmente; `housing.xls` no está presente.

Resultado de la campaña manual: 0 casos ejecutados, 0 correctos, 0 fallidos y 65 pendientes. Los resultados de la verificación adicional anterior no se contabilizan como ejecución de esos casos. La campaña manual sigue pendiente y no permite afirmar que la release esté lista.

| Caso | Resultado observado | Estado | Ejecutado por | Fecha |
|---|---|---|---|---|
| CP-IMPORTAR-01 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-02 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-03 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-04 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-05 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-06 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-07 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-08 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-09 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-10 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-11 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-12 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-IMPORTAR-13 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEL-01 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEL-02 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEL-03 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEL-04 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEL-05 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEL-06 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEL-07 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEPARAR-01 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEPARAR-02 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEPARAR-03 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEPARAR-04 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEPARAR-05 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEPARAR-06 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEPARAR-07 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEPARAR-08 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEPARAR-09 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-SEPARAR-10 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PREP-01 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PREP-02 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PREP-03 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PREP-04 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PREP-05 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PREP-06 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PREP-07 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PREP-08 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PREP-09 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PREP-10 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-MOD-01 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-MOD-02 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-MOD-03 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-MOD-04 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-MOD-05 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-GUARDAR-01 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-GUARDAR-02 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-GUARDAR-03 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-GUARDAR-04 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-GUARDAR-05 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PRED-01 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PRED-02 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PRED-03 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PRED-04 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PRED-05 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-PRED-06 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-INTERFAZ-01 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-INTERFAZ-02 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-INTERFAZ-03 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-INTERFAZ-04 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-INTERFAZ-05 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-FLUJO-01 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-FLUJO-02 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-FLUJO-03 | No ejecutado | Pendiente | Pendiente | Pendiente |
| CP-FLUJO-04 | No ejecutado | Pendiente | Pendiente | Pendiente |

Cuando se realice la campaña en `dev`, sustituir el estado pendiente de cada caso por el resultado observado, indicar si es correcto o fallido y registrar el nombre de quien lo ejecutó y la fecha. Repetir todos los fallidos y CP-FLUJO-01 (flujo completo) después de las correcciones.


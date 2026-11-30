# RESUMEN DE EJECUCIÓN
Tras la corrección de las incidencias detectadas en la primera ronda, el registro anterior indica que los 4 casos fallidos se volvieron a ejecutar y pasaron. Ese registro no conserva el resultado individual, la persona ejecutora ni la fecha de cada caso; por tanto, no se presenta como evidencia de la campaña actual.

Resultados de la primera ejecución histórica:

Casos de prueba ejecutados: 67

Casos correctos (Éxito): 60 (94,03 %)

Casos fallidos: 4 (5,97 %)

Según el registro histórico, tras corregir las incidencias los 4 casos fallidos se volvieron a ejecutar y pasaron: 64 de 64 casos correctos (100 %).

## ERRORES ENCONTRADOS

### Caso 1: CP-IMPORTAR-08

Descripción del error encontrado: El mensaje de error al cargar un archivo vacío (vacio.csv) mostraba un texto genérico fijo en lugar de reflejar el detalle exacto proporcionado por el importador (str(e)).

Tarea de corrección en Taiga:#154

Solución: Se actualizó el bloque de captura de errores en la interfaz para que lea y transmita directamente el mensaje exacto de la excepción del importador (por ejemplo, indicando que el archivo CSV está vacío) acompañado de su solución orientativa correspondiente.

Estado: Corregido

### Caso 2: CP-SEPARAR-05

Descripción del error encontrado: Al introducir un valor inválido o negativo en el campo Semilla de la separación, la interfaz mostraba erróneamente un mensaje relativo al porcentaje de test en lugar del error de la semilla.

Tarea de corrección en Taiga:#155

Solución: Se modificó la validación lógica en "separacion_datos.py" para comprobar específicamente si la semilla es nula, vacía o negativa, y se actualizó el manejador de errores en la interfaz para diferenciar los mensajes, mostrando la solución precisa para la semilla en lugar de confundirla con el porcentaje.

Estado: Corregido

### Caso 3: CP-IMPORTAR-05

Descripción del error encontrado: Al intentar importar un archivo en formato Excel antiguo (.xls), la ejecución fallaba con una excepción interna por falta de la dependencia opcional de lectura (xlrd).

Tarea de corrección en Taiga:#153

Solución: Se añadió la dependencia necesaria en la configuración del proyecto (xlrd).

Estado: Corregido

### Caso 4: CP-SEPARAR-07

Descripción del error encontrado: Al intentar separar un dataset con menos de 5 filas de datos (por ejemplo, 4 filas), la aplicación intentaba realizar la división sin mostrar ningún mensaje de error ni control en la interfaz.

Tarea de corrección en Taiga:#156

Solución: Se añadió la validación estricta del tamaño mínimo de filas (al menos 5) en la lógica de separación y se configuró su correspondiente bloque de captura en la interfaz para mostrar de forma limpia y clara al usuario que el dataset es demasiado pequeño y su solución asociada.

Estado: Corregido
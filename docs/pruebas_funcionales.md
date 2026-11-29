# Datos de prueba
Los archivos de datos válidos utilizados en la ejecución de este plan de pruebas no se encuentran almacenados en el repositorio del proyecto. Para la correcta ejecución, quien realice las pruebas debe colocarlos previamente en la carpeta local data/ del proyecto. Los escenarios de error que requieran archivos vacíos o con formatos no válidos no necesitan ficheros previos, ya que los propios pasos de cada caso detallan cómo crearlos de forma local.

## 1. Archivos con datos válidos:

### Dataset CSV (housing.csv)

Formato: CSV delimitado por comas (.csv).

Número de filas y columnas: 20.640 filas y 10 columnas.

Columnas utilizadas en las pruebas:

Entradas (features): median_income, housing_median_age, total_rooms.

Salida (target): median_house_value.

Columnas con valores inexistentes o no numéricos: Contiene valores nulos (NaN) en ciertas celdas de la columna total_bedrooms para probar los casos de preprocesado, y la columna categórica de texto ocean_proximity para verificar las validaciones de tipo no numérico.

### Dataset Excel (housing.xlsx)

Formato: Libro de Microsoft Excel (.xlsx).

Número de filas y columnas: 20.640 filas y 10 columnas.

Columnas utilizadas en las pruebas: Mismas especificaciones y nombres de columnas que el archivo CSV (median_income, housing_median_age, total_rooms como entradas y median_house_value como salida).

Columnas con valores inexistentes o no numéricos: Coincide con la distribución de celdas vacías en total_bedrooms y la columna de texto ocean_proximity.

### Dataset Excel (housing.xls):

Formato: Libro de Microsoft Excel antiguo (.xls).

Número de filas y columnas: 20.640 filas y 10 columnas.

Columnas utilizadas en las pruebas: Mismas especificaciones y nombres de columnas que el archivo CSV (median_income, housing_median_age, total_rooms como entradas y median_house_value como salida).

Columnas con valores inexistentes o no numéricos: Coincide con la distribución de celdas vacías en total_bedrooms y la columna de texto ocean_proximity.

### Dataset SQLite (housing.db)

Formato: Base de datos SQLite (.sqlite / .db).

Número de filas y columnas: Tabla única con 20.640 filas y 10 columnas.

Columnas utilizadas en las pruebas: Mismas variables e idénticos nombres de columna que en los formatos anteriores.

Columnas con valores inexistentes o no numéricos: Presencia de valores nulos equivalentes en la columna total_bedrooms y texto en ocean_proximity.

### Archivo de Modelo Guardado (modelo.model.json)

Formato: Archivo estructurado en formato JSON (".model.json").

Descripción almacenada: ""hola"".

Variables del modelo: 
    - Columnas de entrada (features): "total_bedrooms", "total_rooms".
    - Columna de salida (target): "median_income".

Estructura de datos y métricas del modelo entrenado:
    - Conjunto de entrenamiento: 16.338 filas (ECM: 2.4417, $R^2$: 0.3147).
    - Conjunto de test: 4.095 filas (ECM: 2.6257, $R^2$: 0.3060).
    - Fórmula matemática: median_income = -0.0064 * total_bedrooms + 0.0013 * total_rooms + 3.8453.

### Dataset Reducido de Prueba (housing_pequeno.xlsx):

Formato: Libro de Microsoft Excel (.xlsx).

Número de filas y columnas: 3 filas de datos (más la fila de cabecera) y 10 columnas.

Columnas utilizadas en las pruebas: Mismas especificaciones, tipos y nombres de columnas que el archivo original (housing.xlsx).

Objetivo y comportamiento en pruebas: Diseñado específicamente para validar los casos límite de validación en la interfaz y en el módulo de separación de datos (por ejemplo, comprobar que la aplicación detecta correctamente que el dataset tiene menos de 5 filas y muestra el mensaje de error y su solución correspondiente, impidiendo continuar con el flujo).

## 2. Archivos para escenarios de error y casos límite

### Dataset temporal con valores nulos (todo_nulos.csv)

Formato: CSV delimitado por comas (".csv"), creado localmente en la carpeta "data/" antes de ejecutar la prueba correspondiente (no se almacena en el repositorio).

Número de filas y columnas: 5 filas y 2 columnas.

Columnas utilizadas en las pruebas:
    - Entrada (feature): "x".
    - Salida (target): "y".

Columnas con valores inexistentes o no numéricos: La columna "x" contiene el 100 % de sus celdas vacías ("NaN") en las 5 filas, mientras que la columna "y" contiene valores numéricos enteros del "1" al "5". Se utiliza específicamente en el caso "CP-PREP-09" para comprobar que el sistema impide eliminar filas cuando dicha acción dejaría vacío el conjunto de entrenamiento o el de test.

### Dataset vacío (vacio.xlsx):

Formato: Libro de Microsoft Excel (.xlsx), generado localmente o colocado en la carpeta data/ del proyecto para escenarios de error.

Estructura y contenido: Archivo estructurado como libro de Excel que contiene una hoja (Hoja1) pero se encuentra completamente vacío o corrupto (sin registros ni datos válidos en sus celdas).

Propósito en las pruebas: Se utiliza en los casos de prueba de manejo de errores de carga (por ejemplo, al intentar importar un archivo vacío o con formato de datos incorrecto/inexistente) para comprobar que la aplicación detecta la anomalía, muestra un mensaje claro y evita que el sistema falle inesperadamente.  

### Dataset de base de datos dañado o corrupto (corrupto.db)

Formato: Base de datos (`.db`), colocado localmente en la carpeta `data/` del proyecto para escenarios de error (no se almacena en el repositorio).

Estructura y contenido: Archivo con formato de base de datos que se encuentra dañado, corrupto o con una estructura ilegible que no cumple con el esquema de tablas esperado.

Propósito en las pruebas: Se utiliza en los casos de prueba de manejo de errores de carga (por ejemplo, al intentar importar un archivo de base de datos corrupto) para comprobar que la aplicación detecta la anomalía, muestra un mensaje claro y evita fallos inesperados en el sistema.

# Pruebas

## CP-SEL

### CP-SEL-01. Visualización y disponibilidad de los selectores de columnas
Historia: #11

Objetivo: Comprobar que tras cargar los datos correctamente, los selectores de entrada y salida aparecen y se muestran listos para su uso.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto.

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.csv.    

Localizar el selector etiquetado como "Columnas de entrada" y comprobar que permita selección única y múltiple.

Localizar el selector etiquetado como "Columna de salida" y comprobar que es de selección única.

Resultado esperado: Ambos selectores muestran de manera automática todas las columnas disponibles en housing.csv. El selector de entrada permite marcar uno o varios elementos y el de salida solo permite uno.

### CP-SEL-02. Actualización de los selectores al cargar un nuevo dataset
Historia: #11

Objetivo: Verificar que al importar un nuevo archivo, los selectores se limpian y se actualizan con las columnas del nuevo conjunto.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.xlsx (ver sección "Datos de prueba"), situados en la carpeta data/ del proyecto. Archivo
housing.db (ver sección "Datos de prueba"), situados en la carpeta data/ del proyecto.

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.xlsx.

Seleccionar "Columnas de entrada" y "Columna de salida" y darle al botón "Confirmar selección".

Pulsar el botón "Seleccionar archivo" de nuevo.

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.db.

Observar los selectores "Columnas de entrada" y "Columna de salida" y comprobar que las selecciones anteriores ya no están.

Resultado esperado: Las selecciones anteriores quedan completamente borradas y los selectores muestran exclusivamente las columnas correspondientes al nuevo archivo housing.db.

### CP-SEL-03. Selección válida de múltiples entradas y una salida
Historia: #11

Objetivo: Comprobar que el usuario puede seleccionar varias variables independientes y una dependiente, confirmando con éxito la selección.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.db (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto; columnas de entrada: median_income y housing_media_age; columna de salida: median_house_value.

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.db.

En el selector "Columnas de entrada", marcar las casillas correspondientes a median_income y housing_media_age.

En el selector "Columna de salida", elegir la opción median_house_value.

Pulsar el botón "Confirmar selección".

Resultado esperado: Aparece un mensaje de éxito en la interfaz indicando las columnas seleccionadas correctamente, y se habilitan los controles del siguiente paso (separación de datos).

### CP-SEL-04. Modificación libre de la selección previa antes de confirmar
Historia: #11

Objetivo: Verificar que el usuario puede cambiar de opinión y modificar las columnas marcadas las veces que desee antes de pulsar el botón de confirmación.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/.

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.csv.

En el selector "Columnas de entrada", marcar temporalmente una columna incorrecta (por ejemplo, total_rooms).

Desmarcar total_rooms y marcar la columna correcta median_income.

Pulsar el botón "Confirmar selección".

Resultado esperado: La aplicación registra únicamente las opciones definitivas (median_income), sin guardar rastro de la selección descartada previa.

### CP-SEL-05. Conflicto por seleccionar la misma columna como entrada y salida
Historia: #11

Objetivo: Comprobar que la aplicación impide utilizar una misma columna simultáneamente como variable predictora y objetivo.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.xlsx (ver sección "Datos de prueba"), situado en la carpeta data/; columna seleccionada en ambos campos: median_income.

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.xlsx.

En el selector "Columnas de entrada", marcar median_income y otra más (por ejemplo, total_rooms).

En el selector "Columna de salida", elegir la misma columna median_income.

Pulsar el botón "Confirmar selección".

Resultado esperado: Al marcar como columna de salida una columna que ya se eligió como entrada, el programa simplemente borra esa selección de las columnas elegidas como entrada. En este caso, al confirmar la selección, quedará la columna total_rooms de entrada y median_income de salida.

### CP-SEL-06. Intento de confirmación con campos vacíos (Escenario de error)
Historia: #11

Objetivo: Verificar que la interfaz rechaza la confirmación si no se ha escogido al menos una columna de entrada y una de salida.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.db (ver sección "Datos de prueba"), situado en la carpeta data/; ninguna columna seleccionada.

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.db.

Dejar vacíos los selectores "Columnas de entrada" y "Columna de salida".

Pulsar directamente el botón "Confirmar selección".

Resultado esperado: La aplicación muestra un mensaje de error advirtiendo que falta por seleccionar las columnas obligatorias de entrada o salida, manteniendo bloqueados los pasos posteriores.

### CP-SEL-07. Selección de una columna no numérica como entrada o salida (Escenario de error)
Historia: #11

Objetivo: Comprobar que la aplicación detecta e impide el uso de variables con formato de texto/categórico para el entrenamiento del modelo lineal.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/; columna no numérica elegida: ocean_proximity.

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.csv.

En el selector "Columnas de entrada" o "Columna de salida", marcar la columna de texto ocean_proximity.

Pulsar el botón "Confirmar selección".

Resultado esperado: La interfaz muestra un mensaje de error específico indicando que la columna seleccionada no es numérica y por tanto no se puede emplear en el modelo de regresión lineal.

## CP-PREP

### CP-PREP-01. Detección automática cuando existen valores nulos en las columnas seleccionadas
Historia: #26

Objetivo: Comprobar que tras separar los datos, el sistema detecta y muestra el recuento de valores inexistentes por columna de forma independiente para entrenamiento y test.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto; entrada: total_bedrooms (columna con nulos); salida: median_house_value.

Pasos:

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.csv.

En el selector "Columnas de entrada", marcar total_bedrooms.

En el selector "Columna de salida", elegir median_house_value.

Pulsar el botón "Confirmar selección".

En el campo "Porcentaje de test", introducir 20 y pulsar el botón "Separar datos".

Observar la sección de preprocesado de valores inexistentes y el estado del botón "Crear modelo".

Resultado esperado: La interfaz informa del número exacto de valores inexistentes detectados en total_bedrooms desglosado por conjunto (entrenamiento y test). El botón "Crear modelo" permanece deshabilitado mientras no se traten los nulos.

### CP-PREP-02. Detección automática cuando no existen valores inexistentes
Historia: #26

Objetivo: Verificar que si las columnas elegidas no tienen valores nulos, la aplicación lo indica y permite continuar directamente a crear el modelo sin preprocesar.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.xlsx (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto; La columna con nulos es "total_bedrooms", elegir cualquier otra, por ejemplo: entrada: median_income (sin nulos); salida: median_house_value (sin nulos).

Pasos:

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.xlsx.

En el selector "Columnas de entrada", marcar median_income.

En el selector "Columna de salida", elegir median_house_value.

Pulsar el botón "Confirmar selección".

En el campo "Porcentaje de test", introducir 20 y pulsar el botón "Separar datos".

Observar la sección de preprocesado y el botón "Crear modelo".

Resultado esperado: La interfaz muestra un mensaje indicando que no existen valores inexistentes en las columnas seleccionadas y el botón "Crear modelo" se habilita directamente sin exigir preprocesado.

### CP-PREP-03. Tratamiento de valores inexistentes mediante eliminación de filas
Historia: #26

Objetivo: Comprobar que la estrategia de eliminación suprime las filas afectadas en ambos conjuntos, actualiza los contadores y habilita la creación del modelo sin alterar el archivo en disco.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.db (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto; entrada: total_bedrooms; salida: median_house_value.

Pasos:

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.db.

Seleccionar total_bedrooms como entrada y median_house_value como salida, y pulsar "Confirmar selección".

Introducir 20 en "Porcentaje de test" y pulsar "Separar datos".

En las opciones de preprocesado, seleccionar la estrategia "Eliminar filas".

Pulsar el botón "Aplicar preprocesado".

Resultado esperado: Se muestra un mensaje de éxito indicando el número de filas eliminadas en el conjunto de entrenamiento y en el de test. Los valores inexistentes pasan a 0, el botón "Crear modelo" se habilita y el archivo original housing.db en data/ conserva intactas sus 20.640 filas.

### CP-PREP-04. Tratamiento de valores inexistentes rellenando con la media
Historia: #26

Objetivo: Verificar que la imputación por media rellena todos los valores nulos de entrenamiento y test, informando de los valores sustituidos y habilitando el modelado.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto; entrada: total_bedrooms; salida: median_house_value.

Pasos:

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.csv.

Seleccionar total_bedrooms como entrada y median_house_value como salida, y pulsar "Confirmar selección".

Introducir 20 en "Porcentaje de test" y pulsar "Separar datos".

Seleccionar la estrategia "Rellenar con la media".

Comprobar que el campo de valor constante permanece deshabilitado y pulsar "Aplicar preprocesado".

Resultado esperado: Aparece un mensaje de éxito detallando cuántos valores fueron rellenados en entrenamiento y cuántos en test. El contador de nulos pasa a 0 en ambos conjuntos y el botón "Crear modelo" queda habilitado.

### CP-PREP-05. Tratamiento de valores inexistentes rellenando con la mediana
Historia: #26

Objetivo: Comprobar que la imputación por mediana rellena correctamente los valores nulos en ambos conjuntos y habilita el siguiente paso del flujo.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.xlsx (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto; entrada: total_bedrooms; salida: median_house_value.

Pasos:

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.xlsx.

Seleccionar total_bedrooms como entrada y median_house_value como salida, y pulsar "Confirmar selección".

Introducir 20 en "Porcentaje de test" y pulsar "Separar datos".

Seleccionar la estrategia "Rellenar con la mediana".

Pulsar el botón "Aplicar preprocesado".

Resultado esperado: La interfaz muestra un mensaje de éxito indicando el total de valores rellenados en entrenamiento y en test, sin modificar el número total de filas de ninguno de los conjuntos, y habilita el botón "Crear modelo".

### CP-PREP-06. Tratamiento de valores inexistentes rellenando con un valor constante
Historia: #26

Objetivo: Verificar que el campo de valor constante solo se habilita al marcar dicha opción y sustituye los nulos por el número indicado.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.db (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto; entrada: total_bedrooms; salida: median_house_value; valor constante: 0.

Pasos:

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.db.

Seleccionar total_bedrooms como entrada y median_house_value como salida, y pulsar "Confirmar selección".

Introducir 20 en "Porcentaje de test" y pulsar "Separar datos".

Comprobar que el campo de texto para valor constante está deshabilitado antes de elegir la opción.

Seleccionar la estrategia "Rellenar con un valor constante".

Escribir 0 en el campo de valor constante habilitado y pulsar "Aplicar preprocesado".

Resultado esperado: El campo de valor constante se habilita únicamente al seleccionar su opción. Tras aplicar, se muestra un mensaje de éxito indicando los valores rellenados en ambos conjuntos y se habilita "Crear modelo".

### CP-PREP-07. Reinicio del preprocesado al repetir la separación o cambiar columnas
Historia: #26

Objetivo: Comprobar que si se vuelve a ejecutar la separación de datos o se cambian las columnas tras haber preprocesado, el sistema exige volver a aplicar el preprocesado.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto; entrada: total_bedrooms; salida: median_house_value.

Pasos:

Pulsar el botón "Seleccionar archivo", ir a data/ y seleccionar housing.csv.

Seleccionar total_bedrooms como entrada y median_house_value como salida, y pulsar "Confirmar selección".

Introducir 20 en "Porcentaje de test" y pulsar "Separar datos".

Seleccionar "Rellenar con la media" y pulsar "Aplicar preprocesado" (verificando que se habilita "Crear modelo").

Cambiar el "Porcentaje de test" a 25 y pulsar de nuevo "Separar datos".

Observar la sección de preprocesado y el botón "Crear modelo".

Resultado esperado: Al repetir la separación, se vuelven a detectar los valores inexistentes de la nueva partición y el botón "Crear modelo" vuelve a deshabilitarse hasta que se aplique nuevamente el preprocesado.

### CP-PREP-08. Valor constante no numérico o vacío (Escenario de error)
Historia: #26

Objetivo: Verificar que la aplicación rechaza un valor constante no numérico o vacío, muestra un error y permite corregir el dato.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.xlsx (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto; entrada: total_bedrooms; salida: median_house_value; valor constante no válido: abc.

Pasos:

Pulsar el botón "Seleccionar archivo", ir a data/ y seleccionar housing.xlsx.

Seleccionar total_bedrooms como entrada y median_house_value como salida, y pulsar "Confirmar selección".

Introducir 20 en "Porcentaje de test" y pulsar "Separar datos".

Seleccionar la estrategia "Rellenar con un valor constante".

Dejar el campo vacío y pulsar "Aplicar preprocesado".

Intentar escribir abc en el campo de valor constante y pulsar "Aplicar preprocesado".

Escribir 100 y pulsar "Aplicar preprocesado".

Resultado esperado: En el paso de dejar vacío el campo de valor constante se muestra un mensaje de error indicando que el valor constante debe ser numérico, sin aplicar cambios y manteniendo "Crear modelo" deshabilitado. Al intentar escribir un valor no válido (en este caso abc), el campo no lo permite. Luego, tras corregir el valor a 100, el preprocesado se aplica con éxito.

### CP-PREP-09. Eliminación de filas que dejaría vacío un conjunto (Escenario de error)
Historia: #26

Objetivo: Comprobar que el sistema impide aplicar la eliminación de filas si dicha operación deja vacío el conjunto de entrenamiento o el de test.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo temporal todo_nulos.csv (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto; entrada: "x", salida: "y".

Pasos:

Crear el archivo data/todo_nulos.csv con columnas x,y, donde todas las celdas de x estén vacías y y contenga números del 1 al 5.

Pulsar el botón "Seleccionar archivo", ir a data/ y seleccionar todo_nulos.csv.

Seleccionar x como entrada y y como salida, y pulsar "Confirmar selección".

Introducir 20 en "Porcentaje de test" y pulsar "Separar datos".

Seleccionar la estrategia "Eliminar filas" y pulsar "Aplicar preprocesado".

Resultado esperado: La interfaz muestra un mensaje de advertencia/error indicando que eliminar las filas dejaría vacío el conjunto de entrenamiento o de test. No se aplica el cambio, la aplicación sigue operativa y permite elegir otra estrategia (como rellenar con un valor constante).

### CP-PREP-10. Cambio de estrategia de preprocesado tras haber aplicado una previamente
Historia: #26

Objetivo: Comprobar que el usuario puede modificar la estrategia de preprocesado y volver a aplicarla sobre los datos separados originales después de haber ejecutado otra estrategia previa.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/ del proyecto; entrada: total_bedrooms; salida: median_house_value.

Pasos:

Pulsar el botón "Seleccionar archivo", ir a data/ y seleccionar housing.csv.

Seleccionar total_bedrooms como entrada y median_house_value como salida, y pulsar "Confirmar selección".

Introducir 20 en "Porcentaje de test" y pulsar "Separar datos".

Seleccionar la estrategia "Eliminar filas" y pulsar "Aplicar preprocesado".

Comprobar el mensaje de éxito con el recuento de filas eliminadas.

Cambiar la selección a la estrategia "Rellenar con la media" y pulsar nuevamente "Aplicar preprocesado".

Resultado esperado: El sistema aplica la nueva estrategia sobre el conjunto separado original (recuperando las filas que habían sido descartadas en el paso 4), muestra el nuevo mensaje de éxito indicando los valores rellenados con la media y mantiene habilitado el botón "Crear modelo".

## CP-MOD

### CP-MOD-01. Habilitación correcta del botón "Crear modelo"

Historia: #16

Objetivo: Comprobar que el botón "Crear modelo" permanece deshabilitado hasta que se cumplen todas las precondiciones y se habilita correctamente al completarlas.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.xlsx (ver sección "Datos de prueba"), situado en la carpeta data/.

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.xlsx.

Seleccionar columnas de entrada y salida válidas y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Observar el estado del botón "Crear modelo".

Resultado esperado: El botón "Crear modelo" aparece inicialmente deshabilitado. Se habilita únicamente cuando las columnas están confirmadas, los datos separados y el preprocesado de nulos completado.

### CP-MOD-02. Creación exitosa de un modelo de regresión múltiple y visualización de resultados

Historia: #16

Objetivo: Verificar la creación correcta de un modelo de regresión lineal con varias variables y la visualización de su gráfico de valores reales frente a predichos, fórmula y métricas.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.db (ver sección "Datos de prueba"), situado en la carpeta data/; entradas: "median_income", "housing_median_age"; salida: "median_house_value".

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.db.

Seleccionar columnas de entrada "median_income" y "housing_median_age" y columna de salida "median_house_value" y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

Comprobar el mensaje de éxito en la interfaz.

Revisar el gráfico de valores reales frente a predichos (verificando la presencia de puntos de entrenamiento y de test diferenciados por color/leyenda y la recta de identidad).

Consultar el bloque de la fórmula del modelo y el panel de métricas ($R^2$ y ECM) para entrenamiento y test.

Resultado esperado: Se muestra un mensaje de éxito indicando que el modelo se ha creado. El gráfico muestra los conjuntos diferenciados con su leyenda y ejes etiquetados como "Valor real" y "Valor predicho". La fórmula se muestra en el formato correcto con los nombres de las columnas y coeficientes redondeados, y se despliegan claramente las métricas $R^2$ y ECM diferenciadas por conjunto.

### CP-MOD-03. Actualización de resultados al crear un nuevo modelo

Historia: #16

Objetivo: Comprobar que al entrenar un nuevo modelo, este sustituye por completo al anterior actualizando el gráfico, la fórmula y las métricas en la interfaz.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/; entradas seleccionadas: "median_income","housing_median_age" y salida: "median_house_value"; nueva entrada seleccionada: "total_rooms".

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.csv.

Seleccionar columnas de entrada "median_income" y "housing_median_age" y columna de salida "median_house_value" y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

Revisar el gráfico de valores reales frente a predichos y la fórmula y métricas.

Modificar las columnas de entrada seleccionadas (por ejemplo, cambiar a "total_rooms").

Confirmar selección, separar datos de nuevo y re-preprocesar si es necesario.

Pulsar de nuevo el botón "Crear modelo".

Resultado esperado: La interfaz actualiza de forma inmediata el gráfico de ajuste, la fórmula matemática y las métricas ($R^2$ y ECM), reflejando los resultados del nuevo modelo generado y descartando el anterior.

### CP-MOD-04. Formato correcto de la fórmula con coeficientes negativos

Historia: #16

Objetivo: Verificar que los coeficientes negativos se muestran correctamente restando, sin generar expresiones erróneas del tipo "+ -".

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.xlsx (ver sección "Datos de prueba"), situado en la carpeta data/; variables seleccionadas que produzcan un coeficiente negativo (por ejemplo, "total_rooms" y "median_income" de entrada y "median_house_value" de salida).

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.xlsx.

Seleccionar columna de entrada "total_rooms" y "median_income" y columna de salida válida(por ejemplo, "median_house_value") y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

Examinar el texto de la fórmula generada en la pantalla.

Resultado esperado: La fórmula muestra los coeficientes negativos precedidos directamente del signo menos (ej. "- <coef_n> * <entrada_n>"), evitando por completo dobles signos como "+ -".

### CP-MOD-05. Creación exitosa de un modelo de regresión simple y visualización de resultados

Historia: #16

Objetivo: Verificar la creación correcta de un modelo de regresión lineal simple (una sola variable) y la visualización de su gráfico de ajuste, fórmula y métricas.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.db (ver sección "Datos de prueba"), situado en la carpeta data/; entrada: "median_income"; salida: "median_house_value".

Pasos:

Pulsar el botón "Seleccionar archivo".    

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.db.

Seleccionar columna de entrada "median_income" y columna de salida válida(por ejemplo, "median_house_value") y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

Comprobar el mensaje de éxito en la interfaz.

Revisar el gráfico integrado en la ventana (verificando que muestra los puntos del conjunto de entrenamiento, los nombres correctos en los ejes, los puntos del conjunto de test diferenciados por color/leyenda y la recta de ajuste del modelo).

Consultar el bloque de la fórmula del modelo (formato: "<salida> = <coef_1> * <entrada_1> + <término_independiente>") y el panel de métricas ($R^2$ y ECM) para entrenamiento y test.

Resultado esperado: Se muestra un mensaje de éxito indicando que el modelo se ha creado. El gráfico muestra la recta de ajuste junto con los puntos reales de entrenamiento y test diferenciados. La fórmula y las métricas se muestran correctamente diferenciadas por conjunto.

## CP-PRED

### CP-PRED-01. Habilitación automática de la sección de predicción al crear un modelo

Historia: #22

Objetivo: Comprobar que la sección de predicción se habilita de forma automática al crear un modelo y permanece deshabilitada u oculta si no lo hay.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/.

Pasos:

Observar si la sección de predicción está habilitada en la interfaz antes de entrenar un modelo.

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.csv.

Seleccionar columnas de entrada y de salida válidas y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

Observar nuevamente el estado de la sección de predicción.

Resultado esperado: La sección de predicción aparece inicialmente deshabilitada u oculta. Tan pronto como se crea un modelo, la sección se habilita automáticamente.

### CP-PRED-02. Habilitación automática de la sección de predicción al cargar un modelo

Historia: #22

Objetivo: Comprobar que la sección de predicción se habilita de forma automática al cargar un modelo y permanece deshabilitada u oculta si no lo hay.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo modelo.model.json (ver sección "Datos de prueba"), situado en la carpeta data/

Pasos:

Observar la sección de predicción en la interfaz antes de cargar un modelo.

Pulsar el botón "Cargar modelo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar modelo.model.json.

Observar nuevamente el estado de la sección de predicción.

Resultado esperado: La sección de predicción aparece inicialmente deshabilitada u oculta. Tan pronto como se carga un modelo, la sección se habilita automáticamente.

### CP-PRED-03. Generación dinámica de campos según las variables del modelo

Historia: #22

Objetivo: Verificar que la interfaz genera automáticamente un campo de entrada por cada variable de entrada del modelo y los actualiza si se cambia de modelo.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.xlsx (ver sección "Datos de prueba"), situado en la carpeta data/; entradas: "median_income" y "housing_median_age"; salida: "median_house_value". Archivo modelo.model.json (ver sección "Datos de prueba"), situado en la carpeta data/.

Pasos:

Observar la sección de predicción en la interfaz antes de entrenar un modelo.

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.xlsx.

Seleccionar columnas de entrada "median_income" y "housing_median_age" y de salida "median_house_value" y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

Observar los campos de entrada de la sección de predicción y el estado de resultados anteriores.

Pulsar el botón "Cargar modelo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar modelo.model.json.

Observar nuevamente el estado de la sección de predicción.

Resultado esperado: Se generan tantos campos como variables de entrada tenga el modelo activo, etiquetados claramente con el nombre de cada columna. Al cambiar de modelo, los campos se regeneran adaptándose a las nuevas variables y se borra cualquier resultado de predicción previo.

### CP-PRED-04. Realización exitosa de una predicción con soporte de punto y coma decimal

Historia: #22

Objetivo: Comprobar que el sistema calcula correctamente la predicción aceptando números decimales tanto con punto como con coma, mostrando el resultado formateado.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.db (ver sección "Datos de prueba"), situado en la carpeta data/; entrada: "median_income"; valores de entrada introducidos: 3.5 (con punto) o 3,5 (con coma).

Pasos:

Observar la sección de predicción en la interfaz antes de entrenar un modelo.

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.db.

Seleccionar columna de entrada "median_income" y columna de salida válida y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

En el campo de entrada correspondiente a median_income, introducir 3.5.

Pulsar el botón "Realizar predicción".

Borrar el valor, introducir 3,5 y pulsar de nuevo "Realizar predicción".

Resultado esperado: La aplicación calcula el resultado con éxito en ambos casos (punto y coma), mostrando la salida en el formato <salida> = <valor_predicho>, redondeada con el mismo número de decimales que la fórmula del modelo.

### CP-PRED-05. Manejo de errores por campos vacíos (Escenario de error)

Historia: #22

Objetivo: Verificar que la interfaz detecta e informa si el usuario intenta realizar una predicción dejando algún campo de entrada sin rellenar.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/.

Pasos:

Observar la sección de predicción en la interfaz antes de entrenar un modelo.

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.csv.

Seleccionar columnas de entrada y de salida válidas y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

Dejar uno o varios campos de entrada de la predicción completamente vacíos.

Pulsar el botón "Realizar predicción".

Resultado esperado: La interfaz muestra un mensaje de error indicando claramente qué variables o campos faltan por rellenar, sin bloquear la aplicación.

### CP-PRED-06. Manejo de errores por valores no numéricos (Escenario de error)

Historia: #22

Objetivo: Comprobar que la aplicación rechaza la introducción de caracteres no numéricos en los campos de predicción y muestra una advertencia.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.xlsx (ver sección "Datos de prueba"), situado en la carpeta data/; valor de entrada no válido: texto como abc o símbolos erróneos.

Pasos:

Observar la sección de predicción en la interfaz antes de entrenar un modelo.

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.xlsx.

Seleccionar columnas de entrada y de salida válidas y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

Introducir un valor no numérico (ej. abc) en uno de los campos de entrada de la predicción.

Pulsar el botón "Realizar predicción".

Resultado esperado: La interfaz avisa de la presencia de valores no númericos en el campo para realizar predicciones. La aplicación sigue operativa permitiendo corregir el dato y reintentar la acción.

## CP-INTERFAZ

### CP-INTERFAZ-01. Indicación inicial de arranque y barra de estado del sistema
Historia: #37

Objetivo: Comprobar que al iniciar la aplicación se muestra una indicación clara de cómo empezar y que la barra de estado refleja en todo momento el archivo cargado, el estado del modelo y los cambios sin guardar.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/.

Pasos:

Abrir la aplicación y observar la pantalla principal.

Localizar la zona de mensajes o instrucciones iniciales de bienvenida.

Comprobar la barra de estado de la aplicación.

Cargar un dataset (ej. housing.csv) y observar la barra de estado.

Crear un modelo y modificar algún parámetro o descripción sin guardar, observando la barra de estado.

Resultado esperado: Al iniciar, se muestra una indicación clara de cómo empezar (cargar un dataset o un modelo guardado). La barra de estado refleja dinámicamente el archivo cargado, la existencia del modelo y la advertencia de cambios sin guardar.

### CP-INTERFAZ-02. Consistencia y claridad de los mensajes de error y ausencia de trazas técnicas
Historia: #37

Objetivo: Verificar que los mensajes de error e información se muestran de forma coherente en toda la aplicación y explican el fallo de manera comprensible sin mostrar trazas de Python.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.xlsx (ver sección “Datos de prueba”), situado en la carpeta data/ del proyecto. Archivo vacio.xlsx (ver sección “Datos de prueba”), situado en la carpeta data/ del proyecto. Archivo corrupto.db (ver sección “Datos de prueba”), situado en la carpeta data/ del proyecto.

Pasos:

Forzar intencionadamente varios errores controlados de importación:

    - Pulsar el botón "Seleccionar archivo", en el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar vacio.xlsx y observar el error.

    - Pulsar el botón "Seleccionar archivo", en el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar corrupto.db.

Forzar intencionadamente varios errores controlados del trabajo con los datos:

    - Pulsar el botón "Seleccionar archivo", en el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.xlsx.

    - Elegir la columna "ocean_proximity" como entrada o salida, darle a "Confirmar selección" y observar el error.

    - Elegir columnas de entrada y salida válidas.

    - Al separar introduce un número menor a 1 o mayor a 99 y observa el error.

Observar la ubicación, formato y redacción del mensaje emergente o de la zona fija de error para todos ellos.

Resultado esperado: El mensaje de error aparece en la misma ubicación y con el mismo formato visual que otros avisos de la app. El texto indica claramente qué ha fallado y cómo solucionarlo, sin mostrar código, trazas de excepciones de Python ni jerga técnica de librerías.

### CP-INTERFAZ-03. Indicador de progreso y respuesta de la ventana durante operaciones largas
Historia: #37

Objetivo: Comprobar que durante la carga de un archivo grande, la interfaz muestra un indicador de curso, la ventana sigue respondiendo y se bloquean los botones incompatibles.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección "Datos de prueba"), situado en la carpeta data/.

Pasos:

Observar la sección de predicción en la interfaz antes de entrenar un modelo.

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.csv.

Durante el proceso de carga, intentar mover la ventana del sistema operativo y comprobar el cursor o indicador visual.

Intentar pulsar otros botones de acción principal en la interfaz mientras se ejecuta la carga.

Resultado esperado: Aparece un indicador visual claro de que la operación está en curso. La ventana no se bloquea ni muestra el estado de "no responde" en el sistema operativo, permitiendo moverla, y los botones que podrían iniciar operaciones incompatibles permanecen deshabilitados hasta que finaliza la carga.

### CP-INTERFAZ-04. Visualización fluida y navegación en tablas grandes (más de 20.000 filas)
Historia: #37

Objetivo: Verificar que la tabla de datos muestra con fluidez un dataset de más de 20.000 filas sin bloqueos y permite acceder a cualquier fila.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.db (ver sección "Datos de prueba"), situado en la carpeta data/.

Pasos:

Observar la sección de predicción en la interfaz antes de entrenar un modelo.

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.db.

Visualizar la tabla de datos resultante en la interfaz.

Utilizar la barra de desplazamiento (scroll) o los controles de paginación/carga progresiva para recorrer rápidamente el contenido desde la primera hasta la última fila.

Resultado esperado: La tabla se muestra correctamente. El desplazamiento es fluido, no se producen bloqueos ("congelamientos") en la interfaz y el usuario puede acceder y visualizar de forma completa todas las filas del dataset de 20.640 registros aplicando la técnica documentada en el proyecto.

### CP-INTERFAZ-05. Adaptabilidad de la distribución de la ventana y compatibilidad con resolución 1366x768
Historia: #37

Objetivo: Comprobar que la ventana es redimensionable y que todos sus elementos se reorganizan correctamente sin cortes ni superposiciones en una pantalla de 1366 x 768 píxeles.

Precondiciones: La aplicación está abierta y configurada con una resolución de pantalla de 1366 x 768 píxeles (o ventana ajustada a dichas dimensiones).

Datos de prueba: Archivo housing.csv (ver sección “Datos de prueba”), situado en la carpeta data/ del proyecto.

Pasos:

Ajustar la ventana de la aplicación a una resolución exacta de 1366 x 768 píxeles.

Navegar por las diferentes secciones de la interfaz (carga, selección, separación, preprocesado, modelado y predicción).

Redimensionar la ventana a diferentes tamaños intermedios y volver a ampliarla.

Resultado esperado: Todos los elementos de la interfaz son completamente visibles y utilizables en la resolución de 1366x768 píxeles, sin que queden textos cortados, campos inaccesibles o botones superpuestos. Al redimensionar, los componentes se reorganizan de manera fluida.

## CP-FLUJO

### CP-FLUJO-01. Funcionamiento del flujo completo secuencial y habilitación progresiva

Historia: #37 (Mejora de la interfaz gráfica y experiencia de usuario)

Objetivo: Comprobar que la barra de flujo superior guía al usuario de forma progresiva habilitando cada fase únicamente al completar la anterior.

Precondiciones: La aplicación está abierta y se acaba de iniciar con un dataset nuevo cargado.

Datos de prueba: Archivo housing.db (ver sección “Datos de prueba”), situado en la carpeta data/.

Pasos:

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.db.

Seleccionar columnas de entrada y de salida válidas y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

Ir a la sección final de predicción.

Resultado esperado: La barra de flujo superior marca visualmente como completado o activo cada paso a medida que se avanza. Ningún paso posterior está interactivo ni accesible hasta que se concluye y valida el paso inmediatamente anterior.

### CP-FLUJO-02. Navegación hacia atrás y revalidación de pasos dependientes

Historia: #37

Objetivo: Verificar que al retroceder en el flujo para modificar una decisión anterior, la interfaz invalida coherentemente los pasos dependientes posteriores.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.csv (ver sección “Datos de prueba”), situado en la carpeta data/.

Pasos:

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.csv.

Seleccionar columnas de entrada y de salida válidas y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

Ir a la sección final de predicción.

Modificar una de las columnas de entrada seleccionadas y pulsar de nuevo "Confirmar selección".

Observar el estado de los bloques de separación, modelado y predicción en la barra de flujo y en la interfaz principal.

Resultado esperado: Al cambiar la selección, los bloques dependientes (separación, modelo entrenado y predicciones anteriores) se reinician o se desactivan visualmente en la barra de flujo, exigiendo volver a realizar la separación y el preprocesado para garantizar la coherencia de los datos.

### CP-FLUJO-03. Carga directa de un modelo existente omitiendo pasos intermedios

Historia: #24 y #37

Objetivo: Comprobar que la barra de flujo y la interfaz permiten cargar un modelo guardado previamente desde disco sin necesidad de repetir las operaciones de carga, selección, preprocesado o entrenamiento.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo modelo.model.json (ver sección "Datos de prueba"), situado en la carpeta data/

Pasos:

Observar los indicadores de la barra de flujo superior antes de cargar un modelo.

Pulsar el botón "Cargar modelo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar modelo.model.json.

Observar los indicadores de la barra de flujo superior y el estado de la sección de predicción.

Resultado esperado: La barra de flujo superior marca automáticamente como disponible la fase de predicción (y visualización del modelo), saltándose los pasos intermedios de entrenamiento o preprocesado, y habilitando de inmediato los campos de entrada para predecir.

### CP-FLUJO-04. Sobrescritura de estado al cargar un modelo cuando ya existe un modelo creado

Historia: #22, #24 y #37

Objetivo: Verificar que si la aplicación ya tiene un modelo activo (creado en la sesión) y el usuario decide cargar un modelo diferente desde disco, la barra de flujo y los campos de entrada se actualizan por completo con la nueva estructura.

Precondiciones: La aplicación está abierta y no hay ningún dataset cargado.

Datos de prueba: Archivo housing.xlsx (ver sección "Datos de prueba"), situado en la carpeta data/. Archivo modelo.model.json (ver sección "Datos de prueba"), situado en la carpeta data/.

Pasos:

Observar los indicadores de la barra de flujo superior antes de entrenar un modelo.

Pulsar el botón "Seleccionar archivo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar housing.xlsx.

Seleccionar columnas de entrada y de salida válidas y confirmar la selección.

Realizar la separación en conjuntos de entrenamiento y test (con un porcentaje válido entre 1 y 99).

Asegurarse de que no quedan valores inexistentes (aplicando el preprocesado si fuera necesario).

Pulsar el botón "Crear modelo".

Observar el estado de los bloques de separación, modelado y predicción en la barra de flujo y en la interfaz principal.

Pulsar el botón "Cargar modelo".

En el explorador de archivos, ir a la carpeta data/ del proyecto y seleccionar modelo.model.json.

Observar el estado de los bloques de separación, modelado y predicción en la barra de flujo y en la interfaz principal.

Resultado esperado: El modelo anterior queda completamente descartado. La barra de flujo se actualiza reflejando el nuevo modelo cargado, y los campos de entrada de la predicción se regeneran de forma dinámica adaptándose a las variables del archivo recién importado.
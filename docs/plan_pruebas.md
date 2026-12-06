# Resumen de ejecución

Resultados de la primera ejecución de pruebas:

- Casos de prueba ejecutados: 64 (todos menos CP-FLUJO-03, que se añadió después y se ejecutó en la segunda ejecución)
- Casos correctos: 60 (93,75 %)
- Casos fallidos: 4 (6,25 %)

Errores encontrados:

| Caso | Error | Tarea en Taiga | Estado |
|---|---|---|---|
| CP-IMPORTAR-05 | Faltaba la dependencia `xlrd` para leer archivos `.xls` | #153 | Corregido |
| CP-IMPORTAR-08 | El mensaje de archivo vacío era genérico | #154 | Corregido |
| CP-SEPARAR-05 | Con una semilla no válida se mostraba un error del porcentaje | #155 | Corregido |
| CP-SEPARAR-07 | Con menos de 5 filas no se mostraba ningún error | #156 | Corregido |

Resultados de la segunda ejecución (los 4 casos fallidos y el caso de flujo completo, CP-FLUJO-03):

- Casos de prueba ejecutados: 5
- Casos correctos: 5 (100 %)
- Casos fallidos: 0

# Datos de prueba
Los archivos de datos válidos utilizados en la ejecución de este plan de pruebas no se encuentran almacenados en el repositorio del proyecto. Para la correcta ejecución, quien realice las pruebas debe colocarlos previamente en la carpeta local data/ del proyecto. Los escenarios de error que requieran archivos vacíos o con formatos no válidos no necesitan ficheros previos, ya que los propios pasos de cada caso detallan cómo crearlos de forma local.

## 1. Archivos con datos válidos

### Dataset CSV (housing.csv)

**Formato:** CSV delimitado por comas (`.csv`).

**Número de filas y columnas:** 20.640 filas y 10 columnas.

**Columnas utilizadas en las pruebas:** longitude, latitude, housing_median_age, total_rooms, total_bedrooms, population, households, median_income, median_house_value, ocean_proximity.

**Columnas con valores inexistentes o no numéricos:** Contiene valores nulos (NaN) en ciertas celdas de la columna `total_bedrooms` para probar los casos de preprocesado, y la columna categórica de texto `ocean_proximity` para verificar las validaciones de tipo no numérico.

### Dataset Excel (housing.xlsx)

**Formato:** Libro de Microsoft Excel (`.xlsx`).

**Número de filas y columnas:** 20.640 filas y 10 columnas.

**Columnas utilizadas en las pruebas:** longitude, latitude, housing_median_age, total_rooms, total_bedrooms, population, households, median_income, median_house_value, ocean_proximity.

**Columnas con valores inexistentes o no numéricos:** Coincide con la distribución de celdas vacías en `total_bedrooms` y la columna de texto `ocean_proximity`.

### Dataset Excel (housing.xls)

**Formato:** Libro de Microsoft Excel antiguo (`.xls`).

**Número de filas y columnas:** 20.640 filas y 10 columnas.

**Columnas utilizadas en las pruebas:** longitude, latitude, housing_median_age, total_rooms, total_bedrooms, population, households, median_income, median_house_value, ocean_proximity.

**Columnas con valores inexistentes o no numéricos:** Coincide con la distribución de celdas vacías en `total_bedrooms` y la columna de texto `ocean_proximity`.

### Dataset SQLite (housing.db)

**Formato:** Base de datos SQLite (`.sqlite` / `.db`).

**Número de filas y columnas:** Tabla única con 20.640 filas y 10 columnas.

**Columnas utilizadas en las pruebas:** longitude, latitude, housing_median_age, total_rooms, total_bedrooms, population, households, median_income, median_house_value, ocean_proximity.

**Columnas con valores inexistentes o no numéricos:** Presencia de valores nulos equivalentes en la columna `total_bedrooms` y texto en `ocean_proximity`.

### Archivo de Modelo Guardado (modelo.model.json)

**Formato:** Archivo estructurado en formato JSON (`.model.json`).

**Descripción almacenada:** `"hola"`.

**Variables del modelo:**
- Columnas de entrada (features): `"total_bedrooms"`, `"total_rooms"`.
- Columna de salida (target): `"median_income"`.

**Estructura de datos y métricas del modelo entrenado:**
- Conjunto de entrenamiento: 16.512 filas (ECM: 2.47, $R^2$: 0.3187).
- Conjunto de test: 3.921 filas (ECM: 2.51, $R^2$: 0.2871).
- Fórmula matemática: `median_income = -0.0066 * total_bedrooms + 0.0013 * total_rooms + 3.8472`.

**Cómo crearlo:** con la aplicación abierta y sin ningún dataset cargado:

1. Pulsar el botón "Seleccionar archivo", ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
2. En el selector "Columnas de entrada", marcar `total_bedrooms` y `total_rooms`.
3. En el selector "Columna de salida", elegir `median_income`.
4. Pulsar el botón "Confirmar selección".
5. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
6. Elegir la opción "Eliminar las filas que contengan valores inexistentes" y pulsar el botón "Aplicar preprocesado".
7. Pulsar el botón "Crear modelo".
8. En el campo "Descripción (opcional)", escribir `hola`.
9. Pulsar el botón "Guardar modelo", ir a la carpeta `data/` del proyecto, escribir el nombre `modelo` y pulsar "Guardar".

### Libro de Excel vacío (vacio.xlsx)

**Formato:** libro de Microsoft Excel (`.xlsx`) sin ningún dato, creado localmente en la carpeta `data/` en los pasos de `CP-INTERFAZ-02` (no se almacena en el repositorio).

**Número de filas y columnas:** 0 filas y 0 columnas.

**Propósito en las pruebas:** comprobar que la aplicación muestra un mensaje de error claro, sin trazas de Python, al cargar un Excel vacío.

### Base de datos dañada (corrupto.db)

**Formato:** archivo con extensión `.db` que en realidad contiene texto, creado localmente en la carpeta `data/` en los pasos de `CP-INTERFAZ-02` (no se almacena en el repositorio).

**Contenido:** la frase `esto no es una base de datos`.

**Propósito en las pruebas:** comprobar que la aplicación muestra un mensaje de error claro, sin trazas de Python, al cargar una base de datos dañada.

### Archivo vacío (vacio.csv)

**Formato:** CSV (`.csv`) de 0 bytes, creado localmente en la carpeta `data/` en los pasos de `CP-IMPORTAR-08` (no se almacena en el repositorio).

**Número de filas y columnas:** 0 filas y 0 columnas.

**Propósito en las pruebas:** comprobar que la aplicación muestra un mensaje de error que indica que el archivo está vacío y sigue funcionando.

### Archivo dañado (danado.xlsx)

**Formato:** archivo con extensión `.xlsx` que en realidad contiene texto, creado localmente en la carpeta `data/` en los pasos de `CP-IMPORTAR-09` (no se almacena en el repositorio).

**Contenido:** la frase `esto no es un archivo de Excel`.

**Propósito en las pruebas:** comprobar que la aplicación muestra un mensaje de error que indica que el archivo está dañado y sigue funcionando.

### Base de datos con dos tablas (dos_tablas.db)

**Formato:** base de datos SQLite (`.db`), creada localmente en la carpeta `data/` en los pasos de `CP-IMPORTAR-10` (no se almacena en el repositorio).

**Contenido:** dos tablas: `casas` (columna `precio`, 1 fila) y `barrios` (columna `nombre`, 0 filas).

**Propósito en las pruebas:** comprobar que la aplicación muestra un mensaje de error que indica que la base de datos tiene más de una tabla.

### Base de datos sin tablas (sin_tablas.db)

**Formato:** base de datos SQLite (`.db`) válida pero sin ninguna tabla, creada localmente en la carpeta `data/` en los pasos de `CP-IMPORTAR-11` (no se almacena en el repositorio).

**Propósito en las pruebas:** comprobar que la aplicación muestra un mensaje de error que indica que la base de datos no contiene tablas.

### Dataset de 4 filas (cuatro_filas.csv)

**Formato:** CSV delimitado por comas (`.csv`), creado localmente en la carpeta `data/` en los pasos de `CP-SEPARAR-07` (no se almacena en el repositorio).

**Número de filas y columnas:** 4 filas de datos (más la cabecera) y 2 columnas.

**Columnas utilizadas en las pruebas:** `total_rooms` (entrada) y `population` (salida). No tiene valores inexistentes ni columnas no numéricas.

**Propósito en las pruebas:** comprobar que la aplicación no separa un dataset con menos de 5 filas.

### Dataset de 5 filas (cinco_filas.csv)

**Formato:** CSV delimitado por comas (`.csv`), creado localmente en la carpeta `data/` en los pasos de `CP-SEPARAR-08` (no se almacena en el repositorio).

**Número de filas y columnas:** 5 filas de datos (más la cabecera) y 2 columnas.

**Columnas utilizadas en las pruebas:** `total_rooms` (entrada) y `population` (salida). No tiene valores inexistentes ni columnas no numéricas.

**Propósito en las pruebas:** comprobar que la aplicación no realiza una separación que dejaría vacío uno de los conjuntos.

### Copias de los datasets válidos (housing.sqlite y datos de canción.csv)

**Formato:** `housing.sqlite` es una copia de `housing.db` con la extensión `.sqlite` (se crea en los pasos de `CP-IMPORTAR-04`). `datos de canción.csv` es una copia de `housing.csv` dentro de la carpeta `data/pruebas año/` (se crea en los pasos de `CP-IMPORTAR-07`). Ninguna se almacena en el repositorio.

**Número de filas y columnas:** los mismos que el archivo original (20.640 filas y 10 columnas).

**Propósito en las pruebas:** comprobar que la aplicación carga bases de datos con la extensión `.sqlite` y archivos cuya ruta contiene espacios, tildes y la letra ñ.

### Dataset con todos los valores de entrada nulos (todo_nulos.csv)

**Formato:** CSV delimitado por comas (`.csv`), creado localmente en la carpeta `data/` en los pasos de `CP-PREPROCESAR-09` (no se almacena en el repositorio).

**Número de filas y columnas:** 5 filas de datos (más la cabecera) y 2 columnas.

**Columnas utilizadas en las pruebas:** `x` (entrada), con todas sus celdas vacías, e `y` (salida), con los valores del 1 al 5.

**Propósito en las pruebas:** comprobar que la aplicación no permite eliminar las filas con valores inexistentes cuando eso dejaría vacío el conjunto de entrenamiento o el de test.

# Pruebas

## CP-IMPORTAR

### CP-IMPORTAR-01. Carga de un archivo CSV

**Historia:** #10

**Objetivo:** comprobar que la aplicación carga un archivo CSV y muestra todos sus datos en la tabla.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto.
3. Seleccionar el archivo `housing.csv` y pulsar "Abrir".

**Resultado esperado:**

- Junto a los botones aparece la ruta completa del archivo, terminada en `data\housing.csv`.
- La barra de estado muestra "Archivo: housing.csv (20.640 filas)".
- La tabla tiene 10 columnas, con estos títulos en este orden: `longitude`, `latitude`, `housing_median_age`, `total_rooms`, `total_bedrooms`, `population`, `households`, `median_income`, `median_house_value` y `ocean_proximity`.
- La primera fila tiene `longitude` = -122.23, `median_house_value` = 452600 y `ocean_proximity` = NEAR BAY.
- Al bajar hasta el final de la tabla, la última fila tiene `longitude` = -121.24, `median_house_value` = 89400 y `ocean_proximity` = INLAND.
- Desaparece el mensaje "Sin datos. Selecciona un archivo para empezar." y aparece la sección "2. Seleccionar columnas".

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martín Salvador)

### CP-IMPORTAR-02. Carga de un archivo Excel

**Historia:** #10

**Objetivo:** comprobar que la aplicación carga un archivo Excel (.xlsx) y muestra todos sus datos en la tabla.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.xlsx` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto.
3. Seleccionar el archivo `housing.xlsx` y pulsar "Abrir".

**Resultado esperado:**

- Junto a los botones aparece la ruta completa del archivo, terminada en `data\housing.xlsx`.
- La barra de estado muestra "Archivo: housing.xlsx (20.640 filas)".
- La tabla tiene 10 columnas, con estos títulos en este orden: `longitude`, `latitude`, `housing_median_age`, `total_rooms`, `total_bedrooms`, `population`, `households`, `median_income`, `median_house_value` y `ocean_proximity`.
- La primera fila tiene `longitude` = -122.23, `median_house_value` = 452600 y `ocean_proximity` = NEAR BAY.
- Al bajar hasta el final de la tabla, la última fila tiene `longitude` = -121.24, `median_house_value` = 89400 y `ocean_proximity` = INLAND.
- Desaparece el mensaje "Sin datos. Selecciona un archivo para empezar." y aparece la sección "2. Seleccionar columnas".

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-IMPORTAR-03. Carga de una base de datos SQLite (.db)

**Historia:** #10

**Objetivo:** comprobar que la aplicación carga una base de datos SQLite con una sola tabla, sin indicar el nombre de la tabla, y muestra todos sus datos.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.db` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto. Contiene una única tabla, `california_housing_dataset`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto.
3. Seleccionar el archivo `housing.db` y pulsar "Abrir".

**Resultado esperado:**

- La aplicación no pide el nombre de ninguna tabla.
- Junto a los botones aparece la ruta completa del archivo, terminada en `data\housing.db`.
- La barra de estado muestra "Archivo: housing.db (20.640 filas)".
- La tabla tiene 10 columnas, con estos títulos en este orden: `longitude`, `latitude`, `housing_median_age`, `total_rooms`, `total_bedrooms`, `population`, `households`, `median_income`, `median_house_value` y `ocean_proximity`.
- La primera fila tiene `longitude` = -122.23, `median_house_value` = 452600 y `ocean_proximity` = NEAR BAY.
- Al bajar hasta el final de la tabla, la última fila tiene `longitude` = -121.24, `median_house_value` = 89400 y `ocean_proximity` = INLAND.
- Desaparece el mensaje "Sin datos. Selecciona un archivo para empezar." y aparece la sección "2. Seleccionar columnas".

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-IMPORTAR-04. Carga de una base de datos SQLite con extensión .sqlite

**Historia:** #10

**Objetivo:** comprobar que la aplicación también carga bases de datos SQLite con la extensión `.sqlite`.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** copia del archivo `housing.db` (ver sección "Datos de prueba") con el nombre `housing.sqlite`, creada en la carpeta `data/` del proyecto en los pasos 1 a 4.

**Pasos:**

1. Abrir la carpeta `data/` del proyecto en el Explorador de archivos de Windows.
2. En el menú "Vista", activar "Mostrar" → "Extensiones de nombre de archivo", para que se vean las extensiones.
3. Hacer clic derecho sobre `housing.db`, pulsar "Copiar" y, en un hueco vacío de la carpeta, clic derecho → "Pegar". Aparece el archivo `housing - copia.db`.
4. Hacer clic derecho sobre `housing - copia.db`, pulsar "Cambiar nombre", escribir `housing.sqlite` y pulsar Enter. Si Windows pregunta si se quiere cambiar la extensión, pulsar "Sí".
5. En la aplicación, pulsar el botón "Seleccionar archivo".
6. En el explorador de archivos, ir a la carpeta `data/` del proyecto.
7. Seleccionar el archivo `housing.sqlite` y pulsar "Abrir".

**Resultado esperado:**

- Junto a los botones aparece la ruta completa del archivo, terminada en `data\housing.sqlite`.
- La barra de estado muestra "Archivo: housing.sqlite (20.640 filas)".
- La tabla tiene 10 columnas, con estos títulos en este orden: `longitude`, `latitude`, `housing_median_age`, `total_rooms`, `total_bedrooms`, `population`, `households`, `median_income`, `median_house_value` y `ocean_proximity`.
- La primera fila tiene `longitude` = -122.23, `median_house_value` = 452600 y `ocean_proximity` = NEAR BAY.
- Al bajar hasta el final de la tabla, la última fila tiene `longitude` = -121.24, `median_house_value` = 89400 y `ocean_proximity` = INLAND.
- Desaparece el mensaje "Sin datos. Selecciona un archivo para empezar." y aparece la sección "2. Seleccionar columnas".

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-IMPORTAR-05. Carga de un archivo Excel antiguo (.xls)

**Historia:** #10

**Objetivo:** comprobar que la aplicación también carga archivos Excel con la extensión antigua `.xls`.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado. Si hay que crear `housing.xls`, se necesita Microsoft Excel o LibreOffice Calc.

**Datos de prueba:** archivo `housing.xls` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto. Si no se tiene preparado, se crea en los pasos 1 a 4 a partir de `housing.xlsx`; si ya está en `data/`, se empieza directamente en el paso 5.

**Pasos:**

1. Abrir el archivo `housing.xlsx` de la carpeta `data/` del proyecto con Microsoft Excel de escritorio (o LibreOffice Calc).
2. Pulsar "Archivo" → "Guardar como" y elegir la carpeta `data/` del proyecto.
3. En "Tipo", elegir "Libro de Excel 97-2003 (*.xls)". En LibreOffice: "Excel 97–2003 (.xls)".
4. Dejar el nombre `housing`, pulsar "Guardar" y, si aparece un aviso de compatibilidad, pulsar "Continuar" (en LibreOffice, "Usar el formato Excel 97–2003"). Cerrar el programa.
5. En la aplicación, pulsar el botón "Seleccionar archivo".
6. En el explorador de archivos, ir a la carpeta `data/` del proyecto.
7. Seleccionar el archivo `housing.xls` y pulsar "Abrir".

**Resultado esperado:**

- Junto a los botones aparece la ruta completa del archivo, terminada en `data\housing.xls`.
- La barra de estado muestra "Archivo: housing.xls (20.640 filas)".
- La tabla tiene 10 columnas, con estos títulos en este orden: `longitude`, `latitude`, `housing_median_age`, `total_rooms`, `total_bedrooms`, `population`, `households`, `median_income`, `median_house_value` y `ocean_proximity`.
- La primera fila tiene `longitude` = -122.23, `median_house_value` = 452600 y `ocean_proximity` = NEAR BAY.
- Al bajar hasta el final de la tabla, la última fila tiene `longitude` = -121.24, `median_house_value` = 89400 y `ocean_proximity` = INLAND.
- Desaparece el mensaje "Sin datos. Selecciona un archivo para empezar." y aparece la sección "2. Seleccionar columnas".

**Resultado real:** Caso de prueba fallido (2026-11-29; Laura Martin Salvador)

**Descripción del error encontrado:** Al intentar importar un archivo en formato Excel antiguo (.xls), la ejecución fallaba con una excepción interna por falta de la dependencia opcional de lectura (xlrd).

**Tarea de corrección en Taiga:** #153

**Solución:** Se añadió la dependencia necesaria en la configuración del proyecto (xlrd).

**Resultado real (2ª prueba):** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-IMPORTAR-06. Las columnas numéricas se importan como números

**Historia:** #10

**Objetivo:** comprobar que las columnas numéricas se importan con tipo numérico y no como texto, viendo cómo se ordenan en la tabla.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En la tabla, hacer clic una vez en el título de la columna `median_income`.
4. Hacer clic otra vez en el título de la columna `median_income`.

**Resultado esperado:**

- Después del paso 3, la columna queda ordenada de menor a mayor: el primer valor es 0.4999.
- Después del paso 4, la columna queda ordenada de mayor a menor: el primer valor es 15.0001.
- (Si la columna se hubiera importado como texto, el primer valor del paso 4 sería 9.9071, porque los textos se ordenan carácter a carácter y "9" va después de "1".)

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-IMPORTAR-07. Carga de un archivo con espacios, tildes y ñ en la ruta

**Historia:** #10

**Objetivo:** comprobar que la aplicación carga un archivo cuya ruta contiene espacios, tildes y la letra ñ.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** copia de `housing.csv` (ver sección "Datos de prueba") con el nombre `datos de canción.csv`, dentro de una carpeta nueva `pruebas año`, creada en los pasos 1 a 5.

**Pasos:**

1. Abrir la carpeta `data/` del proyecto en el Explorador de archivos de Windows.
2. En el menú "Vista", activar "Mostrar" → "Extensiones de nombre de archivo".
3. En un hueco vacío de la carpeta, hacer clic derecho → "Nuevo" → "Carpeta", escribir `pruebas año` y pulsar Enter.
4. Hacer clic derecho sobre `housing.csv`, pulsar "Copiar", entrar en la carpeta `pruebas año` y, en un hueco vacío, clic derecho → "Pegar".
5. Hacer clic derecho sobre el archivo copiado, pulsar "Cambiar nombre", escribir `datos de canción.csv` y pulsar Enter.
6. En la aplicación, pulsar el botón "Seleccionar archivo".
7. En el explorador de archivos, ir a la carpeta `data/pruebas año/` del proyecto, seleccionar `datos de canción.csv` y pulsar "Abrir".

**Resultado esperado:**

- No aparece ningún mensaje de error.
- Junto a los botones aparece la ruta completa, terminada en `data\pruebas año\datos de canción.csv`, con la ñ y la tilde escritas correctamente.
- La barra de estado muestra "Archivo: datos de canción.csv (20.640 filas)".
- La tabla tiene 10 columnas, con estos títulos en este orden: `longitude`, `latitude`, `housing_median_age`, `total_rooms`, `total_bedrooms`, `population`, `households`, `median_income`, `median_house_value` y `ocean_proximity`.
- La primera fila tiene `longitude` = -122.23, `median_house_value` = 452600 y `ocean_proximity` = NEAR BAY.
- Al bajar hasta el final de la tabla, la última fila tiene `longitude` = -121.24, `median_house_value` = 89400 y `ocean_proximity` = INLAND.
- Desaparece el mensaje "Sin datos. Selecciona un archivo para empezar." y aparece la sección "2. Seleccionar columnas".

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-IMPORTAR-08. Carga de un archivo vacío

**Historia:** #10

**Objetivo:** comprobar que la aplicación muestra un mensaje de error descriptivo al cargar un archivo sin datos y sigue funcionando.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `vacio.csv`, de 0 bytes, creado en la carpeta `data/` del proyecto en los pasos 1 a 4.

**Pasos:**

1. Abrir la carpeta `data/` del proyecto en el Explorador de archivos de Windows.
2. En el menú "Vista", activar "Mostrar" → "Extensiones de nombre de archivo".
3. En un hueco vacío de la carpeta, hacer clic derecho → "Nuevo" → "Documento de texto". Aparece `Nuevo documento de texto.txt`.
4. Sin abrirlo, cambiarle el nombre a `vacio.csv` (escribir el nombre y pulsar Enter). Si Windows pregunta si se quiere cambiar la extensión, pulsar "Sí".
5. En la aplicación, pulsar el botón "Seleccionar archivo".
6. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `vacio.csv` y pulsar "Abrir".
7. Pulsar el botón "Seleccionar archivo", seleccionar `housing.csv` en la carpeta `data/` y pulsar "Abrir".

**Resultado esperado:**

- Después del paso 6, aparece un mensaje de error que indica que el archivo no contiene datos (está vacío).
- Después del paso 6, la tabla sigue mostrando "Sin datos. Selecciona un archivo para empezar." y no aparece la sección "2. Seleccionar columnas".
- Después del paso 7, `housing.csv` se carga con normalidad: la barra de estado muestra "Archivo: housing.csv (20.640 filas)".

**Resultado real:** Caso de prueba fallido (2026-11-29; Laura Martin Salvador)

**Descripción del error encontrado:** El mensaje de error al cargar un archivo vacío (vacio.csv) mostraba un texto genérico fijo en lugar de reflejar el detalle exacto proporcionado por el importador (str(e)).

**Tarea de corrección en Taiga:** #154

**Solución:** Se actualizó el bloque de captura de errores en la interfaz para que lea y transmita directamente el mensaje exacto de la excepción del importador (por ejemplo, indicando que el archivo CSV está vacío) acompañado de su solución orientativa correspondiente.

**Resultado real (2ª prueba):** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-IMPORTAR-09. Carga de un archivo dañado

**Historia:** #10

**Objetivo:** comprobar que la aplicación muestra un mensaje de error que indica que el archivo está dañado cuando su contenido no corresponde a su extensión, y sigue funcionando.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `danado.xlsx`, que en realidad contiene texto, creado en la carpeta `data/` del proyecto en los pasos 1 a 5.

**Pasos:**

1. Abrir la carpeta `data/` del proyecto en el Explorador de archivos de Windows.
2. En el menú "Vista", activar "Mostrar" → "Extensiones de nombre de archivo".
3. En un hueco vacío de la carpeta, hacer clic derecho → "Nuevo" → "Documento de texto". Aparece `Nuevo documento de texto.txt`.
4. Abrirlo con doble clic, escribir `esto no es un archivo de Excel`, guardar con Ctrl+S y cerrar el Bloc de notas.
5. Cambiar el nombre del archivo a `danado.xlsx` y pulsar Enter. Si Windows pregunta si se quiere cambiar la extensión, pulsar "Sí".
6. En la aplicación, pulsar el botón "Seleccionar archivo".
7. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `danado.xlsx` y pulsar "Abrir".
8. Pulsar el botón "Seleccionar archivo", seleccionar `housing.csv` en la carpeta `data/` y pulsar "Abrir".

**Resultado esperado:**

- Después del paso 7, aparece un mensaje de error que indica que el archivo Excel está dañado o no se puede leer.
- Después del paso 7, la tabla sigue mostrando "Sin datos. Selecciona un archivo para empezar." y no aparece la sección "2. Seleccionar columnas".
- Después del paso 8, `housing.csv` se carga con normalidad: la barra de estado muestra "Archivo: housing.csv (20.640 filas)".

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-IMPORTAR-10. Carga de una base de datos SQLite con dos tablas

**Historia:** #10

**Objetivo:** comprobar que la aplicación muestra un mensaje de error que indica que la base de datos contiene más de una tabla, y sigue funcionando.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado. 

**Datos de prueba:** archivo `dos_tablas.db`, con dos tablas (`casas` y `barrios`), creado en la carpeta `data/` del proyecto en los pasos 1 a 3.

**Pasos:**

1. En el Explorador de archivos de Windows, abrir la carpeta del proyecto: la que contiene la carpeta `data/` (no entrar en `data/`). Hacer clic derecho en un hueco vacío y pulsar "Abrir en Terminal".
2. Copiar este comando, pegarlo en la terminal y pulsar Enter:
   `uv run python -c "import sqlite3; c=sqlite3.connect('data/dos_tablas.db'); c.execute('CREATE TABLE casas (precio REAL)'); c.execute('CREATE TABLE barrios (nombre TEXT)'); c.execute('INSERT INTO casas VALUES (100.0)'); c.commit(); c.close()"`
3. Comprobar que en la carpeta `data/` ha aparecido el archivo `dos_tablas.db`. Cerrar la terminal.
4. En la aplicación, pulsar el botón "Seleccionar archivo".
5. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `dos_tablas.db` y pulsar "Abrir".
6. Pulsar el botón "Seleccionar archivo", seleccionar `housing.csv` en la carpeta `data/` y pulsar "Abrir".

**Resultado esperado:**

- Después del paso 5, aparece un mensaje de error que indica que la base de datos contiene 2 tablas y se esperaba solo una.
- Después del paso 5, la tabla sigue mostrando "Sin datos. Selecciona un archivo para empezar." y no aparece la sección "2. Seleccionar columnas".
- Después del paso 6, `housing.csv` se carga con normalidad: la barra de estado muestra "Archivo: housing.csv (20.640 filas)".

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-IMPORTAR-11. Carga de una base de datos SQLite sin tablas

**Historia:** #10

**Objetivo:** comprobar que la aplicación muestra un mensaje de error que indica que la base de datos no contiene ninguna tabla, y sigue funcionando.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado. 

**Datos de prueba:** archivo `sin_tablas.db`, una base de datos SQLite válida pero sin ninguna tabla, creado en la carpeta `data/` del proyecto en los pasos 1 a 3.

**Pasos:**

1. En el Explorador de archivos de Windows, abrir la carpeta del proyecto: la que contiene la carpeta `data/` (no entrar en `data/`). Hacer clic derecho en un hueco vacío y pulsar "Abrir en Terminal".
2. Copiar este comando, pegarlo en la terminal y pulsar Enter:
   `uv run python -c "import sqlite3; c=sqlite3.connect('data/sin_tablas.db'); c.execute('CREATE TABLE t (x INTEGER)'); c.execute('DROP TABLE t'); c.commit(); c.close()"`
3. Comprobar que en la carpeta `data/` ha aparecido el archivo `sin_tablas.db`. Cerrar la terminal.
4. En la aplicación, pulsar el botón "Seleccionar archivo".
5. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `sin_tablas.db` y pulsar "Abrir".
6. Pulsar el botón "Seleccionar archivo", seleccionar `housing.csv` en la carpeta `data/` y pulsar "Abrir".

**Resultado esperado:**

- Después del paso 5, aparece un mensaje de error que indica que la base de datos no contiene tablas.
- Después del paso 5, la tabla sigue mostrando "Sin datos. Selecciona un archivo para empezar." y no aparece la sección "2. Seleccionar columnas".
- Después del paso 6, `housing.csv` se carga con normalidad: la barra de estado muestra "Archivo: housing.csv (20.640 filas)".

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-IMPORTAR-12. Cancelar la selección de archivo

**Historia:** #10

**Objetivo:** comprobar que si se cierra el explorador de archivos sin elegir ninguno, la aplicación no muestra errores y mantiene los datos cargados.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. Pulsar otra vez el botón "Seleccionar archivo".
4. En el explorador de archivos, pulsar "Cancelar" sin seleccionar ningún archivo.

**Resultado esperado:**

- Después del paso 4, no aparece ningún mensaje de error.
- Junto a los botones aparece la ruta completa del archivo, terminada en `data\housing.csv`.
- La barra de estado muestra "Archivo: housing.csv (20.640 filas)".
- La tabla tiene 10 columnas, con estos títulos en este orden: `longitude`, `latitude`, `housing_median_age`, `total_rooms`, `total_bedrooms`, `population`, `households`, `median_income`, `median_house_value` y `ocean_proximity`.
- La primera fila tiene `longitude` = -122.23, `median_house_value` = 452600 y `ocean_proximity` = NEAR BAY.
- Al bajar hasta el final de la tabla, la última fila tiene `longitude` = -121.24, `median_house_value` = 89400 y `ocean_proximity` = INLAND.
- La sección "2. Seleccionar columnas" sigue visible.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-IMPORTAR-13. Cargar un segundo archivo cuando ya hay uno cargado

**Historia:** #10

**Objetivo:** comprobar que al cargar un archivo nuevo se sustituyen los datos anteriores y se borra la selección de columnas hecha con el archivo anterior.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivos `housing.csv` y `housing.xlsx` (ver sección "Datos de prueba"), situados en la carpeta `data/` del proyecto.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `median_income`.
4. En el selector "Columna de salida", elegir `median_house_value`.
5. Pulsar el botón "Confirmar selección".
6. Pulsar el botón "Seleccionar archivo".
7. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.xlsx` y pulsar "Abrir".

**Resultado esperado:**

- Después del paso 5, aparece el mensaje "Selección confirmada" con la entrada `median_income` y la salida `median_house_value`.
- Después del paso 7, la ruta junto a los botones termina en `data\housing.xlsx` y la barra de estado muestra "Archivo: housing.xlsx (20.640 filas)".
- Después del paso 7, desaparece el mensaje "Selección confirmada", y los selectores "Columnas de entrada" y "Columna de salida" aparecen vacíos.
- Después del paso 7, los campos y el botón de la sección "3. Separar datos" están ocultos.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

## CP-SELECCIONAR

### CP-SELECCIONAR-01. Visualización y disponibilidad de los selectores de columnas

**Historia:** #11

**Objetivo:** Comprobar que tras cargar los datos correctamente, los selectores de entrada y salida aparecen y se muestran listos para su uso.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.csv`.
3. Localizar el selector etiquetado como "Columnas de entrada" y comprobar que permita selección única y múltiple.
4. Localizar el selector etiquetado como "Columna de salida" y comprobar que es de selección única.

**Resultado esperado:**

- Ambos selectores muestran de manera automática todas las columnas disponibles en `housing.csv`.
- El selector de entrada permite marcar uno o varios elementos y el de salida solo permite uno.

**Resultado real:** Caso de prueba exitoso (2026-11-27; Salim Melouka)

### CP-SELECCIONAR-02. Actualización de los selectores al cargar un nuevo dataset

**Historia:** #11

**Objetivo:** Verificar que al importar un nuevo archivo, los selectores se limpian y se actualizan con las columnas del nuevo conjunto.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.xlsx` y archivo `housing.db` (ver sección "Datos de prueba"), situados en la carpeta `data/` del proyecto.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.xlsx`.
3. Seleccionar "Columnas de entrada" y "Columna de salida" y darle al botón "Confirmar selección".
4. Pulsar el botón "Seleccionar archivo" de nuevo.
5. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.db`.
6. Observar los selectores "Columnas de entrada" y "Columna de salida" y comprobar que las selecciones anteriores ya no están.

**Resultado esperado:**

- Las selecciones anteriores quedan completamente borradas y los selectores muestran exclusivamente las columnas correspondientes al nuevo archivo `housing.db`.

**Resultado real:** Caso de prueba exitoso (2026-11-27; Salim Melouka)

### CP-SELECCIONAR-03. Selección válida de múltiples entradas y una salida

**Historia:** #11

**Objetivo:** Comprobar que el usuario puede seleccionar varias variables independientes y una dependiente, confirmando con éxito la selección.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.db` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; columnas de entrada: `median_income` y `housing_median_age`; columna de salida: `median_house_value`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.db`.
3. En el selector "Columnas de entrada", marcar las casillas correspondientes a `median_income` y `housing_median_age`.
4. En el selector "Columna de salida", elegir la opción `median_house_value`.
5. Pulsar el botón "Confirmar selección".

**Resultado esperado:**

- Aparece un mensaje de éxito en la interfaz indicando las columnas seleccionadas correctamente, y se habilitan los controles del siguiente paso (separación de datos).

**Resultado real:** Caso de prueba exitoso (2026-11-27; Salim Melouka)

### CP-SELECCIONAR-04. Modificación libre de la selección previa antes de confirmar

**Historia:** #11

**Objetivo:** Verificar que el usuario puede cambiar de opinión y modificar las columnas marcadas las veces que desee antes de pulsar el botón de confirmación.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.csv`.
3. En el selector "Columnas de entrada", marcar temporalmente una columna incorrecta (por ejemplo, `total_rooms`).
4. Desmarcar `total_rooms` y marcar la columna correcta `median_income`.
5. Pulsar el botón "Confirmar selección".

**Resultado esperado:**

- La aplicación registra únicamente las opciones definitivas (`median_income`), sin guardar rastro de la selección descartada previa.

**Resultado real:** Caso de prueba exitoso (2026-11-27; Salim Melouka)

### CP-SELECCIONAR-05. Conflicto por seleccionar la misma columna como entrada y salida

**Historia:** #11

**Objetivo:** Comprobar que la aplicación impide utilizar una misma columna simultáneamente como variable predictora y objetivo.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.xlsx` (ver sección "Datos de prueba"), situado en la carpeta `data/`; columna seleccionada en ambos campos: `median_income`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.xlsx`.
3. En el selector "Columnas de entrada", marcar `median_income` y otra más (por ejemplo, `total_rooms`).
4. En el selector "Columna de salida", elegir la misma columna `median_income`.
5. Pulsar el botón "Confirmar selección".

**Resultado esperado:**

- Al marcar como columna de salida una columna que ya se eligió como entrada, el programa simplemente borra esa selección de las columnas elegidas como entrada. En este caso, al confirmar la selección, quedará la columna `total_rooms` de entrada y `median_income` de salida.

**Resultado real:** Caso de prueba exitoso (2026-11-27; Salim Melouka)

### CP-SELECCIONAR-06. Intento de confirmación con campos vacíos (Escenario de error)

**Historia:** #11

**Objetivo:** Verificar que la interfaz rechaza la confirmación si no se ha escogido al menos una columna de entrada y una de salida.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.db` (ver sección "Datos de prueba"), situado en la carpeta `data/`; ninguna columna seleccionada.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.db`.
3. Dejar vacíos los selectores "Columnas de entrada" y "Columna de salida".
4. Pulsar directamente el botón "Confirmar selección".

**Resultado esperado:**

- La aplicación muestra un mensaje de error advirtiendo que falta por seleccionar las columnas obligatorias de entrada o salida, manteniendo bloqueados los pasos posteriores.

**Resultado real:** Caso de prueba exitoso (2026-11-27; Salim Melouka)

### CP-SELECCIONAR-07. Selección de una columna no numérica como entrada o salida (Escenario de error)

**Historia:** #11

**Objetivo:** Comprobar que la aplicación detecta e impide el uso de variables con formato de texto/categórico para el entrenamiento del modelo lineal.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/`; columna no numérica elegida: `ocean_proximity`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.csv`.
3. En el selector "Columnas de entrada" o "Columna de salida", marcar la columna de texto `ocean_proximity`.
4. Pulsar el botón "Confirmar selección".

**Resultado esperado:**

- La interfaz muestra un mensaje de error específico indicando que la columna seleccionada no es numérica y por tanto no se puede emplear en el modelo de regresión lineal.

**Resultado real:** Caso de prueba exitoso (2026-11-27; Salim Melouka)

## CP-SEPARAR

### CP-SEPARAR-01. Separación válida con los valores por defecto

**Historia:** #41

**Objetivo:** comprobar que, tras confirmar la selección, la aplicación separa los datos con los porcentajes y la semilla por defecto y muestra el número de filas de cada conjunto.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto. No se modifica ningún valor de la separación.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `total_rooms`.
4. En el selector "Columna de salida", elegir `population`.
5. Pulsar el botón "Confirmar selección".
6. Sin cambiar ningún campo, pulsar el botón "Separar datos".

**Resultado esperado:**

- Después del paso 5, en la sección "3. Separar datos", el campo "Test (%)" muestra `20`, el campo "Entrenamiento (%)" muestra `80` y el campo "Semilla" muestra `42`.
- Después del paso 6, aparece el mensaje "División realizada correctamente." y debajo "Entrenamiento: 16512 filas" y "Test: 4128 filas".
- En la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
- El botón "Crear modelo" está disponible.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-SEPARAR-02. El porcentaje de entrenamiento se calcula automáticamente

**Historia:** #41

**Objetivo:** comprobar que al cambiar el porcentaje de test, el de entrenamiento se calcula solo como el complementario y la separación usa esos porcentajes.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; porcentaje de test `30`; semilla `42`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `total_rooms`.
4. En el selector "Columna de salida", elegir `population`.
5. Pulsar el botón "Confirmar selección".
6. En el campo "Test (%)", borrar el valor actual y escribir `30`.
7. Hacer clic en el campo "Entrenamiento (%)" e intentar escribir en él.
8. Pulsar el botón "Separar datos".

**Resultado esperado:**

- Después del paso 6, el campo "Entrenamiento (%)" muestra `70` sin haberlo escrito.
- En el paso 7, el campo "Entrenamiento (%)" no permite escribir.
- Después del paso 8, aparece el mensaje "División realizada correctamente." y debajo "Entrenamiento: 14448 filas" y "Test: 6192 filas".

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-SEPARAR-03. Separación con los porcentajes límite válidos (1 y 99)

**Historia:** #41

**Objetivo:** comprobar que la aplicación acepta los porcentajes de test límite 1 y 99 y separa los datos correctamente.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; porcentajes de test `1` y `99`; semilla `42`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `total_rooms`.
4. En el selector "Columna de salida", elegir `population`.
5. Pulsar el botón "Confirmar selección".
6. En el campo "Test (%)", borrar el valor actual y escribir `1`.
7. Pulsar el botón "Separar datos".
8. En el campo "Test (%)", borrar el valor actual y escribir `99`.
9. Pulsar el botón "Separar datos".

**Resultado esperado:**

- Después del paso 6, el campo "Entrenamiento (%)" muestra `99`.
- Después del paso 7, aparece el mensaje "División realizada correctamente." y debajo "Entrenamiento: 20433 filas" y "Test: 207 filas".
- Después del paso 8, el campo "Entrenamiento (%)" muestra `1`.
- Después del paso 9, aparece el mensaje "División realizada correctamente." y debajo "Entrenamiento: 206 filas" y "Test: 20434 filas".
- En ningún paso aparece un mensaje de error.

(Con el 99 % el test tiene 20434 filas porque el número de filas de test se redondea hacia arriba: 20640 × 0,99 = 20433,6.)

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-SEPARAR-04. Separación con porcentajes de test no válidos (0, 100 y vacío)

**Historia:** #41

**Objetivo:** comprobar que la aplicación rechaza un porcentaje de test que no está entre 1 y 99, muestra un mensaje de error y no realiza la separación.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; en el campo "Test (%)" se prueban tres valores: `0`, `100` y dejarlo vacío; semilla `42`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `total_rooms`.
4. En el selector "Columna de salida", elegir `population`.
5. Pulsar el botón "Confirmar selección".
6. En el campo "Test (%)", borrar el valor actual y escribir `0`.
7. Pulsar el botón "Separar datos".
8. En el campo "Test (%)", borrar el valor actual y escribir `100`.
9. Pulsar el botón "Separar datos".
10. En el campo "Test (%)", borrar el valor actual y dejarlo vacío.
11. Pulsar el botón "Separar datos".

**Resultado esperado:**

- Después de los pasos 7, 9 y 11, aparece un mensaje de error que indica que el porcentaje de test debe ser un número entre 1 y 99.
- En ninguno de esos pasos aparece el mensaje "División realizada correctamente." ni el número de filas de los conjuntos.
- La sección "4. Preprocesar: valores inexistentes" no se muestra y el botón "Crear modelo" no está disponible.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-SEPARAR-05. Separación con una semilla no válida

**Historia:** #41

**Objetivo:** comprobar que la aplicación rechaza una semilla que no es un número entero, muestra un mensaje de error que indica que el problema es la semilla y no realiza la separación.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; porcentaje de test `20`; en el campo "Semilla" se prueban tres valores: `-1`, `9.5` y dejarlo vacío.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `total_rooms`.
4. En el selector "Columna de salida", elegir `population`.
5. Pulsar el botón "Confirmar selección".
6. Comprobar que el campo "Test (%)" tiene el valor `20`.
7. En el campo "Semilla", borrar el valor actual y escribir `-1`.
8. Pulsar el botón "Separar datos".
9. En el campo "Semilla", borrar el valor actual y escribir `9.5`.
10. Pulsar el botón "Separar datos".
11. En el campo "Semilla", borrar el valor actual y dejarlo vacío.
12. Pulsar el botón "Separar datos".

**Resultado esperado:**

- Después de los pasos 8 y 10, aparece un mensaje de error que indica que la semilla debe ser un número entero (mayor o igual que 0).
- Después del paso 12, aparece un mensaje de error que indica que el campo de la semilla no puede estar vacío.
- El mensaje no menciona el porcentaje de test, porque el porcentaje es correcto.
- En ninguno de esos pasos aparece el mensaje "División realizada correctamente." ni el número de filas de los conjuntos.
- La sección "4. Preprocesar: valores inexistentes" no se muestra y el botón "Crear modelo" no está disponible.

**Resultado real:** Caso de prueba fallido (2026-11-29; Ander Cotelo Castro)

**Descripción del error encontrado:** Al introducir un valor inválido o negativo en el campo Semilla de la separación, la interfaz mostraba erróneamente un mensaje relativo al porcentaje de test en lugar del error de la semilla.

**Tarea de corrección en Taiga:** #155

**Solución:** Se modificó la validación lógica en "separacion_datos.py" para comprobar específicamente si la semilla es nula, vacía o negativa, y se actualizó el manejador de errores en la interfaz para diferenciar los mensajes, mostrando la solución precisa para la semilla en lugar de confundirla con el porcentaje.

**Resultado real (2ª prueba):** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-SEPARAR-06. La misma semilla produce siempre la misma separación

**Historia:** #41

**Objetivo:** comprobar que con el mismo dataset, el mismo porcentaje y la misma semilla la separación produce los mismos conjuntos, y que con otra semilla los conjuntos cambian.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; porcentaje de test `20`; semillas `42` y `7`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `total_rooms`.
4. En el selector "Columna de salida", elegir `population`.
5. Pulsar el botón "Confirmar selección".
6. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`.
7. Pulsar el botón "Separar datos".
8. Pulsar el botón "Crear modelo" y anotar la fórmula que aparece.
9. Pulsar otra vez el botón "Separar datos", sin cambiar ningún campo.
10. Pulsar el botón "Crear modelo" y anotar la fórmula.
11. En el campo "Semilla", borrar el valor actual y escribir `7`.
12. Pulsar el botón "Separar datos".
13. Pulsar el botón "Crear modelo" y anotar la fórmula.

**Resultado esperado:**

- Después de los pasos 8 y 10, la fórmula es la misma: `population = 0.4486 * total_rooms + 241.2803`.
- Después del paso 13, la fórmula es distinta: `population = 0.4491 * total_rooms + 244.8243`.
- En los pasos 7, 9 y 12 el número de filas es el mismo ("Entrenamiento: 16512 filas" y "Test: 4128 filas"), porque solo cambian las filas que van a cada conjunto, no cuántas.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-SEPARAR-07. Separación de un dataset con menos de 5 filas

**Historia:** #41

**Objetivo:** comprobar que la aplicación no separa un dataset con menos de 5 filas y muestra un mensaje de error que lo explica.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `cuatro_filas.csv`, con 4 filas de datos, creado en la carpeta `data/` del proyecto en los pasos 1 a 4; porcentaje de test `20`; semilla `42`.

**Pasos:**

1. Abrir la carpeta `data/` del proyecto en el Explorador de archivos de Windows y activar en el menú "Vista" → "Mostrar" → "Extensiones de nombre de archivo".
2. En un hueco vacío, hacer clic derecho → "Nuevo" → "Documento de texto" y abrirlo con doble clic.
3. Escribir exactamente estas 5 líneas (la primera es el encabezado), guardar con Ctrl+S y cerrar el Bloc de notas:
   ```
   total_rooms,population
   880,322
   7099,2401
   1467,496
   1274,558
   ```
4. Cambiar el nombre del archivo a `cuatro_filas.csv` y pulsar Enter. Si Windows pregunta si se quiere cambiar la extensión, pulsar "Sí".
5. En la aplicación, pulsar el botón "Seleccionar archivo", ir a la carpeta `data/` del proyecto, seleccionar `cuatro_filas.csv` y pulsar "Abrir".
6. En el selector "Columnas de entrada", marcar `total_rooms`.
7. En el selector "Columna de salida", elegir `population`.
8. Pulsar el botón "Confirmar selección".
9. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".

**Resultado esperado:**

- Después del paso 5, la barra de estado muestra "Archivo: cuatro_filas.csv (4 filas)".
- Después del paso 9, aparece un mensaje de error que indica que el dataset tiene 4 filas y se necesitan al menos 5 para separarlo.
- El mensaje no menciona el porcentaje de test, porque el porcentaje es correcto.
- No aparece el mensaje "División realizada correctamente." y el botón "Crear modelo" no está disponible.

**Resultado real:** Caso de prueba fallido (2026-11-29; Ander Cotelo Castro)

**Descripción del error encontrado:** Al intentar separar un dataset con menos de 5 filas de datos (por ejemplo, 4 filas), la aplicación intentaba realizar la división sin mostrar ningún mensaje de error ni control en la interfaz.

**Tarea de corrección en Taiga:** #156

**Solución:** Se añadió la validación estricta del tamaño mínimo de filas (al menos 5) en la lógica de separación y se configuró su correspondiente bloque de captura en la interfaz para mostrar de forma limpia y clara al usuario que el dataset es demasiado pequeño y su solución asociada.

**Resultado real (2ª prueba):** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-SEPARAR-08. Separación que dejaría vacío uno de los conjuntos

**Historia:** #41

**Objetivo:** comprobar que la aplicación no realiza la separación cuando, con el porcentaje elegido, uno de los conjuntos quedaría vacío, y muestra un mensaje de error que lo explica.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `cinco_filas.csv`, con 5 filas de datos, creado en la carpeta `data/` del proyecto en los pasos 1 a 4; porcentajes de test `20` y `99`; semilla `42`.

**Pasos:**

1. Abrir la carpeta `data/` del proyecto en el Explorador de archivos de Windows y activar en el menú "Vista" → "Mostrar" → "Extensiones de nombre de archivo".
2. En un hueco vacío, hacer clic derecho → "Nuevo" → "Documento de texto" y abrirlo con doble clic.
3. Escribir exactamente estas 6 líneas (la primera es el encabezado), guardar con Ctrl+S y cerrar el Bloc de notas:
   ```
   total_rooms,population
   880,322
   7099,2401
   1467,496
   1274,558
   1627,565
   ```
4. Cambiar el nombre del archivo a `cinco_filas.csv` y pulsar Enter. Si Windows pregunta si se quiere cambiar la extensión, pulsar "Sí".
5. En la aplicación, pulsar el botón "Seleccionar archivo", ir a la carpeta `data/` del proyecto, seleccionar `cinco_filas.csv` y pulsar "Abrir".
6. En el selector "Columnas de entrada", marcar `total_rooms`.
7. En el selector "Columna de salida", elegir `population`.
8. Pulsar el botón "Confirmar selección".
9. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
10. En el campo "Test (%)", borrar el valor actual y escribir `99`.
11. Pulsar el botón "Separar datos".

**Resultado esperado:**

- Después del paso 9, aparece el mensaje "División realizada correctamente." y debajo "Entrenamiento: 4 filas" y "Test: 1 filas".
- Después del paso 11, aparece un mensaje de error que indica que, con 5 filas y un 99 % de test, algún conjunto quedaría vacío.
- El mensaje del paso 11 no dice que el porcentaje esté fuera de rango, porque 99 es un porcentaje válido.
- Después del paso 11 no aparece "División realizada correctamente." ni el número de filas de los conjuntos.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-SEPARAR-09. Orden del flujo: la separación depende de la selección y la sustituye todo lo posterior

**Historia:** #41

**Objetivo:** comprobar que la separación solo se puede hacer después de confirmar la selección, que repetirla descarta el modelo creado con la separación anterior, y que cambiar la selección obliga a separar de nuevo.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; porcentaje de test `20`; semilla `42`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. Sin confirmar ninguna selección, comprobar si aparece la sección "3. Separar datos".
4. En el selector "Columnas de entrada", marcar `total_rooms`.
5. En el selector "Columna de salida", elegir `population`.
6. Pulsar el botón "Confirmar selección".
7. Pulsar el botón "Separar datos".
8. Pulsar el botón "Crear modelo".
9. Pulsar otra vez el botón "Separar datos".
10. En el selector "Columna de salida", elegir `households` y pulsar el botón "Confirmar selección".

**Resultado esperado:**

- En el paso 3, no se puede separar: la sección "3. Separar datos" no se muestra o su botón "Separar datos" está deshabilitado.
- Después del paso 7, aparece "División realizada correctamente." y el botón "Crear modelo" está disponible.
- Después del paso 8, aparecen la fórmula `population = 0.4486 * total_rooms + 241.2803`, la tabla de métricas y el gráfico.
- Después del paso 9, desaparecen la fórmula, la tabla de métricas y el gráfico del paso 8; vuelve a aparecer "División realizada correctamente." y el botón "Crear modelo" está disponible para crear un modelo nuevo.
- Después del paso 10, desaparece el resultado de la separación ("División realizada correctamente." y el número de filas) y el botón "Crear modelo" no está disponible hasta pulsar de nuevo "Separar datos".

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-SEPARAR-10. Separación con varias columnas de entrada

**Historia:** #41

**Objetivo:** comprobar que la separación funciona igual cuando se eligen varias columnas de entrada (regresión múltiple).

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; columnas de entrada `total_rooms` y `households`; columna de salida `population`; porcentaje de test `20`; semilla `42`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `total_rooms` y `households`.
4. En el selector "Columna de salida", elegir `population`.
5. Pulsar el botón "Confirmar selección".
6. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".

**Resultado esperado:**

- Después del paso 5, aparece "Selección confirmada" con "Entrada: total_rooms, households" y "Salida: population".
- Después del paso 6, aparece el mensaje "División realizada correctamente." y debajo "Entrenamiento: 16512 filas" y "Test: 4128 filas".
- En la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
- El botón "Crear modelo" está disponible.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

## CP-PREPROCESAR

### CP-PREPROCESAR-01. Detección automática cuando existen valores nulos en las columnas seleccionadas

**Historia:** #26

**Objetivo:** Comprobar que tras separar los datos, el sistema detecta y muestra el recuento de valores inexistentes por columna de forma independiente para entrenamiento y test.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; entrada: `total_bedrooms` (columna con nulos); salida: `median_house_value`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.csv`.
3. En el selector "Columnas de entrada", marcar `total_bedrooms`.
4. En el selector "Columna de salida", elegir `median_house_value`.
5. Pulsar el botón "Confirmar selección".
6. En el campo "Test (%)", introducir 20 y pulsar el botón "Separar datos".
7. Observar la sección de preprocesado de valores inexistentes y el estado del botón "Crear modelo".

**Resultado esperado:**

- Después del paso 6, en la sección "4. Preprocesar: valores inexistentes" aparece el texto "Se han detectado valores inexistentes (NaN):" seguido de la línea específica "Entrada 'total_bedrooms' (Test): 207 nulos". No aparece ninguna línea correspondiente al conjunto de entrenamiento porque, al aplicar la separación con la configuración actual(semilla=42), los nulos de dicha columna se concentran en el subconjunto de test.
- El botón "Crear modelo" se mantiene deshabilitado (estado no disponible) hasta que se aplique una estrategia de preprocesado para tratar dichos valores nulos.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-PREPROCESAR-02. Detección automática cuando no existen valores inexistentes

**Historia:** #26

**Objetivo:** Verificar que si las columnas elegidas no tienen valores nulos, la aplicación lo indica y permite continuar directamente a crear el modelo sin preprocesar.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.xlsx` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; la columna con nulos es `total_bedrooms`, elegir cualquier otra, por ejemplo: entrada: `median_income` (sin nulos); salida: `median_house_value` (sin nulos).

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.xlsx`.
3. En el selector "Columnas de entrada", marcar `median_income`.
4. En el selector "Columna de salida", elegir `median_house_value`.
5. Pulsar el botón "Confirmar selección".
6. En el campo "Test (%)", introducir 20 y pulsar el botón "Separar datos".
7. Observar la sección de preprocesado y el botón "Crear modelo".

**Resultado esperado:**

- Después del paso 6, en la sección de preprocesado aparece el mensaje textual: "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
- El botón "Crear modelo" se habilita automáticamente de forma inmediata, permitiendo avanzar al siguiente paso del flujo sin necesidad de seleccionar ninguna estrategia de limpieza o imputación.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-PREPROCESAR-03. Tratamiento de valores inexistentes mediante eliminación de filas

**Historia:** #26

**Objetivo:** Comprobar que la estrategia de eliminación suprime las filas afectadas en ambos conjuntos, actualiza los contadores y habilita la creación del modelo sin alterar el archivo en disco.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.db` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; entrada: `total_bedrooms`; salida: `median_house_value`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.db`.
3. Seleccionar `total_bedrooms` como entrada y `median_house_value` como salida, y pulsar "Confirmar selección".
4. Introducir 20 en "Test (%)" y pulsar "Separar datos".
5. En las opciones de preprocesado, seleccionar la estrategia "Eliminar las filas que contengan valores inexistentes".
6. Pulsar el botón "Aplicar preprocesado".

**Resultado esperado:**

- Tras el paso 6, se muestra un mensaje de éxito que indica: "¡Ya no quedan valores inexistentes (NaN) en los datasets!" y se muestra a cuantas filas se aplicó el preprocesado: "Filas eliminadas — Entrenamiento: 0, Test: 207".
- El botón "Crear modelo" pasa a estar habilitado.
- Al verificar el archivo original "housing.db" en la carpeta "data/", este mantiene intactas sus 20.640 filas originales (la eliminación se realiza exclusivamente en memoria sobre las particiones de entrenamiento y test).

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-PREPROCESAR-04. Tratamiento de valores inexistentes rellenando con la media

**Historia:** #26

**Objetivo:** Verificar que la imputación por media rellena todos los valores nulos de entrenamiento y test, informando de los valores sustituidos y habilitando el modelado.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; entrada: `total_bedrooms`; salida: `median_house_value`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.csv`.
3. Seleccionar `total_bedrooms` como entrada y `median_house_value` como salida, y pulsar "Confirmar selección".
4. Introducir 20 en "Test (%)" y pulsar "Separar datos".
5. Seleccionar la estrategia "Rellenar con la media de cada columna".
6. Comprobar que el campo "Valor constante" permanece deshabilitado y pulsar "Aplicar preprocesado".

**Resultado esperado:**

- Tras el paso 6, se muestra un mensaje de éxito que indica: "¡Ya no quedan valores inexistentes (NaN) en los datasets!" y se muestra a cuantas filas se aplicó el preprocesado: "Valores rellenados con la media — Total entrenamiento: 0, Total test: 207".
- El botón "Crear modelo" pasa a estar habilitado.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-PREPROCESAR-05. Tratamiento de valores inexistentes rellenando con la mediana

**Historia:** #26

**Objetivo:** Comprobar que la imputación por mediana rellena correctamente los valores nulos en ambos conjuntos y habilita el siguiente paso del flujo.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.xlsx` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; entrada: `total_bedrooms`; salida: `median_house_value`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.xlsx`.
3. Seleccionar `total_bedrooms` como entrada y `median_house_value` como salida, y pulsar "Confirmar selección".
4. Introducir 20 en "Test (%)" y pulsar "Separar datos".
5. Seleccionar la estrategia "Rellenar con la mediana de cada columna".
6. Pulsar el botón "Aplicar preprocesado".

**Resultado esperado:**

- Tras el paso 6, se muestra un mensaje de éxito que indica: "¡Ya no quedan valores inexistentes (NaN) en los datasets!" y se muestra a cuantas filas se aplicó el preprocesado: "Valores rellenados con la mediana — Total entrenamiento: 0, Total test: 207".
- El botón "Crear modelo" pasa a estar habilitado.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-PREPROCESAR-06. Tratamiento de valores inexistentes rellenando con un valor constante

**Historia:** #26

**Objetivo:** Verificar que el campo "Valor constante" solo se habilita al marcar dicha opción y sustituye los nulos por el número indicado.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.db` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; entrada: `total_bedrooms`; salida: `median_house_value`; valor constante: 0.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.db`.
3. Seleccionar `total_bedrooms` como entrada y `median_house_value` como salida, y pulsar "Confirmar selección".
4. Introducir 20 en "Test (%)" y pulsar "Separar datos".
5. Comprobar que el campo "Valor constante" está deshabilitado antes de elegir la opción.
6. Seleccionar la estrategia "Rellenar con un valor constante".
7. Escribir 0 en el campo "Valor constante" habilitado y pulsar "Aplicar preprocesado".

**Resultado esperado:**

- En el paso 5, el campo de entrada de texto para la constante permanece inactivo y bloqueado. Al marcar la opción de valor constante en el paso 6, el campo se activa inmediatamente.
- Tras introducir el número 0 y pulsar "Aplicar preprocesado", se muestra un mensaje de éxito que indica: "¡Ya no quedan valores inexistentes (NaN) en los datasets!" y se muestra a cuantas filas se aplicó el preprocesado: "Valores rellenados con constante (0) — Total entrenamiento: 0, Total test: 207".
- El botón "Crear modelo" se habilita de forma correcta.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-PREPROCESAR-07. Reinicio del preprocesado al repetir la separación o cambiar columnas

**Historia:** #26

**Objetivo:** Comprobar que si se vuelve a ejecutar la separación de datos o se cambian las columnas tras haber preprocesado, el sistema exige volver a aplicar el preprocesado.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; entrada: `total_bedrooms`; salida: `median_house_value`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo", ir a `data/` y seleccionar `housing.csv`.
2. Seleccionar `total_bedrooms` como entrada y `median_house_value` como salida, y pulsar "Confirmar selección".
3. Introducir 20 en "Test (%)" y pulsar "Separar datos".
4. Seleccionar "Rellenar con la media de cada columna" y pulsar "Aplicar preprocesado" (verificando que se habilita "Crear modelo").
5. Cambiar el "Test (%)" a 25 y pulsar de nuevo "Separar datos".
6. Observar la sección de preprocesado y el botón "Crear modelo".

**Resultado esperado:**

- En el paso 4, tras aplicar el preprocesado, se muestra un mensaje de éxito que indica: "¡Ya no quedan valores inexistentes (NaN) en los datasets!" y se muestra a cuantas filas se aplicó el preprocesado: "Valores rellenados con la media — Total entrenamiento: 0, Total test: 207".
- El botón "Crear modelo" queda habilitado.
- Inmediatamente después de pulsar "Separar datos" con el nuevo porcentaje en el paso 5, el sistema invalida el preprocesado previo: se recalculan los valores inexistentes para la nueva partición: "Se han detectado valores inexistentes (NaN):
Entrada 'total_bedrooms' (Test): 207 nulos" y el botón "Crear modelo" vuelve automáticamente al estado deshabilitado, exigiendo aplicar de nuevo una estrategia de limpieza antes de continuar.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-PREPROCESAR-08. Valor constante no numérico o vacío (Escenario de error)

**Historia:** #26

**Objetivo:** Verificar que la aplicación rechaza un valor constante no numérico o vacío, muestra un error y permite corregir el dato.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.xlsx` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; entrada: `total_bedrooms`; salida: `median_house_value`; valor constante no válido: `abc`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo", ir a `data/` y seleccionar `housing.xlsx`.
2. Seleccionar `total_bedrooms` como entrada y `median_house_value` como salida, y pulsar "Confirmar selección".
3. Introducir 20 en "Test (%)" y pulsar "Separar datos".
4. Seleccionar la estrategia "Rellenar con un valor constante".
5. Borrar el 0 del campo "Valor constante" para dejarlo vacío y pulsar "Aplicar preprocesado".
6. Intentar escribir `abc` en el campo "Valor constante" y pulsar "Aplicar preprocesado".
7. Escribir 100 y pulsar "Aplicar preprocesado".

**Resultado esperado:**

- Al pulsar con el campo vacío en el paso 5, aparece un aviso flotante en pantalla indicando el error y la solución: "Error: Se requiere un valor constante para esta estrategia. Solución: Escribe un número en el campo «Valor constante»." y el botón "Crear modelo" sigue deshabilitado.
- Al intentar escribir letras como `abc` en el paso 6, el campo numérico restringe la entrada.
- Tras corregir el valor introduciendo 100 en el paso 7, el sistema procesa la solicitud con éxito: "¡Ya no quedan valores inexistentes (NaN) en los datasets!", mostrando el mensaje de imputación: "Valores rellenados con constante (100.0) — Total entrenamiento: 0, Total test: 207" y habilitando el botón "Crear modelo".

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-PREPROCESAR-09. Eliminación de filas que dejaría vacío un conjunto (Escenario de error)

**Historia:** #26

**Objetivo:** Comprobar que el sistema impide aplicar la eliminación de filas si dicha operación deja vacío el conjunto de entrenamiento o el de test.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo temporal `todo_nulos.csv` (ver sección "Datos de prueba"), creado en la carpeta `data/` del proyecto en el paso 1; entrada: `x`; salida: `y`.

**Pasos:**

1. Abrir la carpeta `data/` del proyecto en el Explorador de archivos de Windows, activar en el menú "Vista" → "Mostrar" → "Extensiones de nombre de archivo", hacer clic derecho → "Nuevo" → "Documento de texto" y abrirlo con doble clic. Escribir exactamente estas 6 líneas, guardar con Ctrl+S y cerrar el Bloc de notas. Cambiar el nombre del archivo a `todo_nulos.csv` y, si Windows pregunta, pulsar "Sí".
   ```
   x,y
   ,1
   ,2
   ,3
   ,4
   ,5
   ```
2. Pulsar el botón "Seleccionar archivo", ir a `data/` y seleccionar `todo_nulos.csv`.
3. Seleccionar `x` como entrada y `y` como salida, y pulsar "Confirmar selección".
4. Introducir 20 en "Test (%)" y pulsar "Separar datos".
5. Seleccionar la estrategia "Eliminar las filas que contengan valores inexistentes" y pulsar "Aplicar preprocesado".

**Resultado esperado:**

- Tras ejecutar el paso 5, la aplicación detecta que esta estrategia eliminaría todas las filas y muestra un mensaje de error explícito en la interfaz y una solución: "Error: La eliminación de filas dejaría vacío el conjunto de entrenamiento o el de test. Solución: Elige otra estrategia (rellenar con la media, la mediana o un valor constante) para no perder todas las filas."
- No se aplican cambios destructivos sobre los datos, la aplicación permanece estable y permite al usuario cambiar de estrategia para resolver el caso.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-PREPROCESAR-10. Cambio de estrategia de preprocesado tras haber aplicado una previamente

**Historia:** #26

**Objetivo:** Comprobar que el usuario puede modificar la estrategia de preprocesado y volver a aplicarla sobre los datos separados originales después de haber ejecutado otra estrategia previa.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; entrada: `total_bedrooms`; salida: `median_house_value`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo", ir a `data/` y seleccionar `housing.csv`.
2. Seleccionar `total_bedrooms` como entrada y `median_house_value` como salida, y pulsar "Confirmar selección".
3. Introducir 20 en "Test (%)" y pulsar "Separar datos".
4. Seleccionar la estrategia "Eliminar las filas que contengan valores inexistentes" y pulsar "Aplicar preprocesado".
5. Comprobar el mensaje de éxito con el recuento de filas eliminadas.
6. Cambiar la selección a la estrategia "Rellenar con la media de cada columna" y pulsar nuevamente "Aplicar preprocesado".

**Resultado esperado:**

- En el paso 5, se muestra el mensaje de éxito: "¡Ya no quedan valores inexistentes (NaN) en los datasets!
" y uno indicando las filas eliminadas: "Filas eliminadas — Entrenamiento: 0, Test: 207".
- Al cambiar de estrategia y pulsar "Aplicar preprocesado" en el paso 6, el sistema parte de nuevo de los datos separados originales y procesa la imputación por media, mostrando el mensaje: "Valores rellenados con la media — Total entrenamiento: 0, Total test: 207".
- El botón "Crear modelo" se mantiene habilitado de manera correcta.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

## CP-MODELO

### CP-MODELO-01. Habilitación correcta del botón "Crear modelo"

**Historia:** #16

**Objetivo:** Comprobar que el botón "Crear modelo" permanece deshabilitado hasta que se cumplen todas las precondiciones y se habilita correctamente al completarlas.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.xlsx` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.xlsx`.
3. En el selector "Columnas de entrada", marcar `total_rooms`; en el selector "Columna de salida", elegir `population`, y pulsar el botón "Confirmar selección".
4. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
5. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
6. Observar el estado del botón "Crear modelo".

**Resultado esperado:**

- El botón "Crear modelo" aparece inicialmente deshabilitado. Se habilita únicamente cuando las columnas están confirmadas, los datos separados y el preprocesado de nulos completado.

**Resultado real:** Caso de prueba exitoso (2026-11-27; Laura Martin Salvador)

### CP-MODELO-02. Creación exitosa de un modelo de regresión múltiple y visualización de resultados

**Historia:** #16

**Objetivo:** Verificar la creación correcta de un modelo de regresión lineal con varias variables y la visualización de su gráfico de valores reales frente a predichos, fórmula y métricas.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.db` (ver sección "Datos de prueba"), situado en la carpeta `data/`; entradas: `"median_income"`, `"housing_median_age"`; salida: `"median_house_value"`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.db`.
3. Seleccionar columnas de entrada `"median_income"` y `"housing_median_age"` y columna de salida `"median_house_value"` y confirmar la selección.
4. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
5. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
6. Pulsar el botón "Crear modelo".
7. Comprobar el mensaje de éxito en la interfaz.
8. Revisar el gráfico de valores reales frente a predichos (verificando la presencia de puntos de entrenamiento y de test diferenciados por color/leyenda y la recta de identidad).
9. Consultar el bloque de la fórmula del modelo y el panel de métricas ($R^2$ y ECM) para entrenamiento y test.

**Resultado esperado:**

- Después del paso 6, aparece el mensaje "Modelo creado correctamente.".
- Aparece la fórmula `median_house_value = 43342.2840 * median_income + 1748.5735 * housing_median_age - 11029.7493`.
- En la tabla de métricas aparecen: R² = 0.5128 (entrenamiento) y 0.4941 (test); ECM = 6,513,066,873.62 (entrenamiento) y 6,629,874,283.05 (test).
- El gráfico tiene el eje horizontal "Valor real" y el vertical "Valor predicho", los puntos "Entrenamiento" y "Test" en colores distintos y la línea "Valor real = valor predicho" en la leyenda.

**Resultado real:** Caso de prueba exitoso (2026-11-27; Laura Martin Salvador)

### CP-MODELO-03. Actualización de resultados al crear un nuevo modelo

**Historia:** #16

**Objetivo:** Comprobar que al entrenar un nuevo modelo, este sustituye por completo al anterior actualizando el gráfico, la fórmula y las métricas en la interfaz.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/`; entradas seleccionadas: `"median_income"`, `"housing_median_age"` y salida: `"median_house_value"`; nueva entrada seleccionada: `"total_rooms"`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.csv`.
3. Seleccionar columnas de entrada `"median_income"` y `"housing_median_age"` y columna de salida `"median_house_value"` y confirmar la selección.
4. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
5. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
6. Pulsar el botón "Crear modelo".
7. Revisar el gráfico de valores reales frente a predichos y la fórmula y métricas.
8. En el selector "Columnas de entrada", desmarcar `median_income` y `housing_median_age`, marcar `total_rooms` y pulsar el botón "Confirmar selección".
9. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
10. Pulsar de nuevo el botón "Crear modelo".

**Resultado esperado:**

- Después del paso 6, aparece la fórmula `median_house_value = 43342.2840 * median_income + 1748.5735 * housing_median_age - 11029.7493`.
- Después del paso 10, la fórmula cambia a `median_house_value = 7.1240 * total_rooms + 188373.0867`.
- Después del paso 10, la tabla de métricas cambia a: R² = 0.0180 (entrenamiento) y 0.0180 (test); ECM = 13,127,789,800.23 (entrenamiento) y 12,868,608,472.63 (test).
- Después del paso 10, el gráfico cambia: el eje horizontal es `total_rooms`, el vertical `median_house_value` y en la leyenda aparece "Recta del modelo". Ya no se ve nada del modelo anterior.

**Resultado real:** Caso de prueba exitoso (2026-11-27; Laura Martin Salvador)

### CP-MODELO-04. Formato correcto de la fórmula con coeficientes negativos

**Historia:** #16

**Objetivo:** Verificar que los coeficientes negativos se muestran correctamente restando, sin generar expresiones erróneas del tipo `"+ -"`.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.xlsx` (ver sección "Datos de prueba"), situado en la carpeta `data/`; variables seleccionadas que produzcan un coeficiente negativo (por ejemplo, `"total_rooms"` y `"median_income"` de entrada y `"median_house_value"` de salida).

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.xlsx`.
3. En el selector "Columnas de entrada", marcar `total_rooms` y `median_income`; en el selector "Columna de salida", elegir `median_house_value`, y pulsar el botón "Confirmar selección".
4. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
5. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
6. Pulsar el botón "Crear modelo".
7. Examinar el texto de la fórmula generada en la pantalla.

**Resultado esperado:**

- Después del paso 6, aparece la fórmula `median_house_value = -0.1629 * total_rooms + 41970.7396 * median_income + 44747.0323`.
- El coeficiente negativo aparece con un solo signo menos delante (`-0.1629`) y en ninguna parte de la fórmula aparece `+ -`.
- En la tabla de métricas aparecen: R² = 0.4770 (entrenamiento) y 0.4588 (test); ECM = 6,991,326,571.52 (entrenamiento) y 7,091,376,214.42 (test).

**Resultado real:** Caso de prueba exitoso (2026-11-27; Laura Martin Salvador)

### CP-MODELO-05. Creación exitosa de un modelo de regresión simple y visualización de resultados

**Historia:** #16

**Objetivo:** Verificar la creación correcta de un modelo de regresión lineal simple (una sola variable) y la visualización de su gráfico de ajuste, fórmula y métricas.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.db` (ver sección "Datos de prueba"), situado en la carpeta `data/`; entrada: `"median_income"`; salida: `"median_house_value"`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.db`.
3. En el selector "Columnas de entrada", marcar `median_income`; en el selector "Columna de salida", elegir `median_house_value`, y pulsar el botón "Confirmar selección".
4. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
5. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
6. Pulsar el botón "Crear modelo".
7. Comprobar el mensaje de éxito en la interfaz.
8. Revisar el gráfico integrado en la ventana (verificando que muestra los puntos del conjunto de entrenamiento, los nombres correctos en los ejes, los puntos del conjunto de test diferenciados por color/leyenda y la recta de ajuste del modelo).
9. Consultar el bloque de la fórmula del modelo (formato: `"<salida> = <coef_1> * <entrada_1> + <término_independiente>"`) y el panel de métricas ($R^2$ y ECM) para entrenamiento y test.

**Resultado esperado:**

- Después del paso 6, aparece el mensaje "Modelo creado correctamente.".
- Aparece la fórmula `median_house_value = 41933.8494 * median_income + 44459.7292`.
- En la tabla de métricas aparecen: R² = 0.4770 (entrenamiento) y 0.4589 (test); ECM = 6,991,447,170.18 (entrenamiento) y 7,091,157,771.77 (test).
- El gráfico tiene el eje horizontal `median_income` y el vertical `median_house_value`, los puntos "Entrenamiento" y "Test" en colores distintos y la línea "Recta del modelo" en la leyenda.

**Resultado real:** Caso de prueba exitoso (2026-11-27; Laura Martin Salvador)

## CP-GUARDAR

### CP-GUARDAR-01. Guardar un modelo con descripción

**Historia:** #21

**Objetivo:** comprobar que un modelo creado se guarda en un archivo `.model.json` con su descripción, aunque no se escriba la extensión, y que la aplicación confirma dónde se ha guardado.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado. En la carpeta `data/` del proyecto no existe ningún archivo `modelo_poblacion.model.json`.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; columna de entrada `total_rooms`; columna de salida `population`; porcentaje de test `20`; semilla `42`; descripción `Modelo de prueba: población según habitaciones`; nombre del archivo `modelo_poblacion`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `total_rooms`.
4. En el selector "Columna de salida", elegir `population`.
5. Pulsar el botón "Confirmar selección".
6. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
7. Pulsar el botón "Crear modelo".
8. En el campo "Descripción (opcional)", escribir `Modelo de prueba: población según habitaciones`.
9. Pulsar el botón "Guardar modelo".
10. En la ventana "Guardar modelo", ir a la carpeta `data/` del proyecto, escribir el nombre `modelo_poblacion` (sin extensión) y pulsar "Guardar".
11. Abrir la carpeta `data/` en el Explorador de archivos de Windows, hacer clic derecho sobre `modelo_poblacion.model.json` → "Abrir con" → "Bloc de notas".

**Resultado esperado:**

- Después del paso 7, la barra de estado muestra "Modelo: creado" y "Cambios sin guardar".
- En el paso 9, no aparece ningún aviso sobre la descripción y se abre directamente la ventana "Guardar modelo".
- Después del paso 10, aparece el mensaje "Modelo guardado en: …" con la ruta completa, terminada en `data\modelo_poblacion.model.json`.
- Después del paso 10, la barra de estado muestra "Modelo: creado (modelo_poblacion.model.json)" y "Todo guardado".
- En el paso 11, el archivo existe con la extensión `.model.json` añadida automáticamente, y contiene la descripción `Modelo de prueba: población según habitaciones` (con la tilde bien escrita), las columnas `total_rooms` y `population` y la fórmula `population = 0.4486 * total_rooms + 241.2803`.
- El archivo no contiene las filas del dataset: solo la información del modelo.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-GUARDAR-02. Guardar un modelo sin descripción

**Historia:** #21

**Objetivo:** comprobar que, al guardar un modelo sin descripción (o con solo espacios), la aplicación avisa y pregunta si se quiere continuar; que con "No" no se guarda nada y con "Sí" el modelo se guarda.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado. En la carpeta `data/` del proyecto no existe ningún archivo `modelo_sin_descripcion.model.json`.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; columna de entrada `total_rooms`; columna de salida `population`; porcentaje de test `20`; semilla `42`; descripción vacía y descripción de tres espacios; nombre del archivo `modelo_sin_descripcion`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `total_rooms`.
4. En el selector "Columna de salida", elegir `population`.
5. Pulsar el botón "Confirmar selección".
6. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
7. Pulsar el botón "Crear modelo".
8. Sin escribir nada en el campo "Descripción (opcional)", pulsar el botón "Guardar modelo".
9. En la ventana de aviso, pulsar "No".
10. Hacer clic en el campo "Descripción (opcional)", pulsar tres veces la barra espaciadora y pulsar el botón "Guardar modelo".
11. En la ventana de aviso, pulsar "No".
12. Borrar los tres espacios del campo "Descripción (opcional)", para que quede vacío, y pulsar el botón "Guardar modelo".
13. En la ventana de aviso, pulsar "Sí".
14. En la ventana "Guardar modelo", ir a la carpeta `data/` del proyecto, escribir el nombre `modelo_sin_descripcion` y pulsar "Guardar".

**Resultado esperado:**

- En los pasos 8, 10 y 12, antes de abrirse la ventana para guardar, aparece una ventana de aviso con el título "Advertencia: Descripción vacía", el texto "El modelo no tiene descripción. ¿Quieres continuar sin descripción?" y los botones "Sí" y "No".
- Después de los pasos 9 y 11, la ventana de aviso se cierra, no se abre la ventana "Guardar modelo", no aparece ningún mensaje y la barra de estado sigue mostrando "Cambios sin guardar".
- Después del paso 13, se abre la ventana "Guardar modelo".
- Después del paso 14, aparece el mensaje "Modelo guardado en: …" con la ruta completa, terminada en `data\modelo_sin_descripcion.model.json`, y la barra de estado muestra "Modelo: creado (modelo_sin_descripcion.model.json)" y "Todo guardado".
- En la carpeta `data/` existe el archivo `modelo_sin_descripcion.model.json`.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-GUARDAR-03. Guardar sobre un archivo que ya existe

**Historia:** #21

**Objetivo:** comprobar que, al guardar con el nombre de un archivo que ya existe, la aplicación pide confirmación antes de sobrescribirlo; que con "No" el archivo no cambia y con "Sí" se sustituye por el modelo actual.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado. En la carpeta `data/` del proyecto no existe ningún archivo `modelo_sobrescribir.model.json`.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; columna de entrada `total_rooms`; columna de salida `population`; porcentaje de test `20`; semilla `42`; descripciones `Versión 1` y `Versión 2`; nombre del archivo `modelo_sobrescribir`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `total_rooms`.
4. En el selector "Columna de salida", elegir `population`.
5. Pulsar el botón "Confirmar selección".
6. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
7. Pulsar el botón "Crear modelo".
8. En el campo "Descripción (opcional)", escribir `Versión 1`.
9. Pulsar el botón "Guardar modelo", ir a la carpeta `data/` del proyecto, escribir el nombre `modelo_sobrescribir` y pulsar "Guardar".
10. En el campo "Descripción (opcional)", borrar el texto y escribir `Versión 2`.
11. Pulsar el botón "Guardar modelo" y, en la ventana "Guardar modelo", pulsar "Guardar" sin cambiar la carpeta ni el nombre.
12. En la ventana "Sobrescribir archivo", pulsar "No".
13. Abrir `data/modelo_sobrescribir.model.json` con el Bloc de notas (clic derecho → "Abrir con" → "Bloc de notas"), mirar la descripción y cerrar el Bloc de notas.
14. Pulsar el botón "Guardar modelo" y, en la ventana "Guardar modelo", pulsar "Guardar" sin cambiar la carpeta ni el nombre.
15. En la ventana "Sobrescribir archivo", pulsar "Sí".
16. Abrir otra vez `data/modelo_sobrescribir.model.json` con el Bloc de notas y mirar la descripción.

**Resultado esperado:**

- Después del paso 9, aparece el mensaje "Modelo guardado en: …" y la barra de estado muestra "Todo guardado".
- Después del paso 10, la barra de estado muestra "Cambios sin guardar".
- En los pasos 11 y 14, la ventana "Guardar modelo" se abre ya en la carpeta `data/` con el nombre `modelo_sobrescribir.model.json` escrito.
- En los pasos 11 y 14, aparece una sola ventana de confirmación, con el título "Sobrescribir archivo", el texto "El archivo ya existe:", la ruta terminada en `modelo_sobrescribir.model.json`, la pregunta "¿Quieres sobrescribirlo?" y los botones "Sí" y "No".
- Después del paso 12, no aparece ningún mensaje y la barra de estado sigue mostrando "Cambios sin guardar".
- En el paso 13, la descripción del archivo sigue siendo `Versión 1`.
- Después del paso 15, aparece el mensaje "Modelo guardado en: …" con la ruta terminada en `data\modelo_sobrescribir.model.json`, y la barra de estado muestra "Todo guardado".
- En el paso 16, la descripción del archivo es `Versión 2`.
- En la carpeta `data/` hay un solo archivo `modelo_sobrescribir.model.json` (no se ha creado una copia con otro nombre).

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-GUARDAR-04. Aviso de cambios sin guardar al cargar otro dataset o modelo

**Historia:** #21

**Objetivo:** comprobar que, si el modelo actual tiene cambios sin guardar, la aplicación avisa antes de cargar otro dataset u otro modelo; que con "No" se mantiene todo como estaba, con "Sí" se carga lo nuevo, y que sin cambios pendientes no aparece el aviso.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado. En la carpeta `data/` del proyecto no existe ningún archivo `modelo_cambios.model.json`.

**Datos de prueba:** archivos `housing.csv` y `housing.xlsx` (ver sección "Datos de prueba"), situados en la carpeta `data/` del proyecto; columna de entrada `total_rooms`; columna de salida `population`; porcentaje de test `20`; semilla `42`; descripciones `Original` y `Modificada`; nombre del archivo `modelo_cambios`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
3. En el selector "Columnas de entrada", marcar `total_rooms`.
4. En el selector "Columna de salida", elegir `population`.
5. Pulsar el botón "Confirmar selección".
6. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
7. Pulsar el botón "Crear modelo".
8. En el campo "Descripción (opcional)", escribir `Original`.
9. Pulsar el botón "Guardar modelo", ir a la carpeta `data/` del proyecto, escribir el nombre `modelo_cambios` y pulsar "Guardar".
10. En el campo "Descripción (opcional)", borrar el texto y escribir `Modificada`.
11. Pulsar el botón "Seleccionar archivo", seleccionar `housing.xlsx` en la carpeta `data/` y pulsar "Abrir".
12. En la ventana "Cambios sin guardar", pulsar "No".
13. Pulsar el botón "Cargar modelo", seleccionar `modelo_cambios.model.json` en la carpeta `data/` y pulsar "Abrir".
14. En la ventana "Cambios sin guardar", pulsar "No".
15. Pulsar el botón "Cargar modelo", seleccionar `modelo_cambios.model.json` en la carpeta `data/` y pulsar "Abrir".
16. En la ventana "Cambios sin guardar", pulsar "Sí".
17. Pulsar el botón "Seleccionar archivo", seleccionar `housing.xlsx` en la carpeta `data/` y pulsar "Abrir".

**Resultado esperado:**

- Después del paso 9, la barra de estado muestra "Todo guardado", y después del paso 10 muestra "Cambios sin guardar".
- En el paso 11, aparece una ventana con el título "Cambios sin guardar", el texto "Se descartarán los cambios sin guardar del modelo actual. ¿Quieres cargar el nuevo dataset?" y los botones "Sí" y "No".
- Después del paso 12, no cambia nada: la barra de estado sigue mostrando "Archivo: housing.csv (20.640 filas)" y "Cambios sin guardar", y siguen visibles la fórmula `population = 0.4486 * total_rooms + 241.2803` y la descripción `Modificada`.
- En los pasos 13 y 15, aparece una ventana con el título "Cambios sin guardar", el texto "Se descartarán los cambios sin guardar del modelo actual. ¿Quieres cargar el modelo seleccionado?" y los botones "Sí" y "No".
- Después del paso 14, no cambia nada: siguen visibles el dataset `housing.csv`, el modelo creado y la descripción `Modificada`.
- Después del paso 16, aparece "Modelo cargado correctamente." con la fórmula `population = 0.4486 * total_rooms + 241.2803` y la descripción `Original` (la modificación no guardada se ha descartado). La tabla de datos ya no se muestra, y la barra de estado muestra "Archivo: ninguno", "Modelo: cargado (modelo_cambios.model.json)" y "Todo guardado".
- En el paso 17, no aparece la ventana "Cambios sin guardar", porque el modelo no tiene cambios pendientes. `housing.xlsx` se carga directamente: la barra de estado muestra "Archivo: housing.xlsx (20.640 filas)" y "Modelo: ninguno".

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

## CP-CARGAR-MODELO

### CP-CARGAR-MODELO-01. Carga directa de un modelo existente omitiendo pasos intermedios

**Historia:** #24 y #37

**Objetivo:** Comprobar que la barra de flujo y la interfaz permiten cargar un modelo guardado previamente desde disco sin necesidad de repetir las operaciones de carga, selección, preprocesado o entrenamiento.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `modelo.model.json` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Observar los indicadores de la barra de flujo superior antes de cargar un modelo.
2. Pulsar el botón "Cargar modelo".
3. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `modelo.model.json`.
4. Observar los indicadores de la barra de flujo superior y el estado de la sección de predicción.

**Resultado esperado:**

- La barra de flujo superior marca automáticamente como disponible la fase de predicción (y visualización del modelo), saltándose los pasos intermedios de entrenamiento o preprocesado, y habilitando de inmediato los campos de entrada para predecir.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

### CP-CARGAR-MODELO-02. Sobrescritura de estado al cargar un modelo cuando ya existe un modelo creado

**Historia:** #22, #24 y #37

**Objetivo:** Verificar que si la aplicación ya tiene un modelo activo (creado en la sesión) y el usuario decide cargar un modelo diferente desde disco, la barra de flujo y los campos de entrada se actualizan por completo con la nueva estructura.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.xlsx` (ver sección "Datos de prueba"), situado en la carpeta `data/`. Archivo `modelo.model.json` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Observar los indicadores de la barra de flujo superior antes de entrenar un modelo.
2. Pulsar el botón "Seleccionar archivo".
3. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.xlsx`.
4. En el selector "Columnas de entrada", marcar `total_rooms`; en el selector "Columna de salida", elegir `population`, y pulsar el botón "Confirmar selección".
5. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
6. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
7. Pulsar el botón "Crear modelo".
8. Observar el estado de los bloques de separación, modelado y predicción en la barra de flujo y en la interfaz principal.
9. Pulsar el botón "Cargar modelo".
10. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `modelo.model.json`.
11. Observar el estado de los bloques de separación, modelado y predicción en la barra de flujo y en la interfaz principal.

**Resultado esperado:**

- El modelo anterior queda completamente descartado. La barra de flujo se actualiza reflejando el nuevo modelo cargado, y los campos de entrada de la predicción se regeneran de forma dinámica adaptándose a las variables del archivo recién importado.
- La sección "6. Predecir" continúa disponible con un campo por cada columna de entrada del modelo.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Laura Martin Salvador)

## CP-PREDECIR

### CP-PREDECIR-01. Habilitación automática de la sección de predicción al crear un modelo

**Historia:** #22

**Objetivo:** Comprobar que la sección de predicción se habilita de forma automática al crear un modelo y permanece deshabilitada u oculta si no lo hay.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Observar si la sección de predicción está habilitada en la interfaz antes de entrenar un modelo.
2. Pulsar el botón "Seleccionar archivo".
3. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.csv`.
4. En el selector "Columnas de entrada", marcar `total_rooms`; en el selector "Columna de salida", elegir `population`, y pulsar el botón "Confirmar selección".
5. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
6. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
7. Pulsar el botón "Crear modelo".
8. Observar nuevamente el estado de la sección de predicción.

**Resultado esperado:**

- La sección de predicción aparece inicialmente deshabilitada u oculta. Tan pronto como se crea un modelo, la sección se habilita automáticamente.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-PREDECIR-02. Habilitación automática de la sección de predicción al cargar un modelo

**Historia:** #22

**Objetivo:** Comprobar que la sección de predicción se habilita de forma automática al cargar un modelo y permanece deshabilitada u oculta si no lo hay.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `modelo.model.json` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Observar la sección de predicción en la interfaz antes de cargar un modelo.
2. Pulsar el botón "Cargar modelo".
3. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `modelo.model.json`.
4. Observar nuevamente el estado de la sección de predicción.

**Resultado esperado:**

- La sección de predicción aparece inicialmente deshabilitada u oculta. Tan pronto como se carga un modelo, la sección se habilita automáticamente.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-PREDECIR-03. Generación dinámica de campos según las variables del modelo

**Historia:** #22

**Objetivo:** Verificar que la interfaz genera automáticamente un campo de entrada por cada variable de entrada del modelo y los actualiza si se cambia de modelo.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.xlsx` (ver sección "Datos de prueba"), situado en la carpeta `data/`; entradas: `"median_income"` y `"housing_median_age"`; salida: `"median_house_value"`. Archivo `modelo.model.json` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Observar la sección de predicción en la interfaz antes de entrenar un modelo.
2. Pulsar el botón "Seleccionar archivo".
3. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.xlsx`.
4. Seleccionar columnas de entrada `"median_income"` y `"housing_median_age"` y de salida `"median_house_value"` y confirmar la selección.
5. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
6. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
7. Pulsar el botón "Crear modelo".
8. Observar los campos de entrada de la sección de predicción y el estado de resultados anteriores.
9. Pulsar el botón "Cargar modelo".
10. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `modelo.model.json`.
11. Observar nuevamente el estado de la sección de predicción.

**Resultado esperado:**

- En el paso 1, la sección "6. Predecir" no se muestra.
- Después del paso 7, la sección "6. Predecir" muestra dos campos: `median_income` y `housing_median_age`.
- Después del paso 10, aparece "Modelo cargado correctamente." y la sección "6. Predecir" muestra solo dos campos: `total_bedrooms` y `total_rooms`. Los campos `median_income` y `housing_median_age` ya no aparecen.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-PREDECIR-04. Realización exitosa de una predicción con soporte de punto y coma decimal

**Historia:** #22

**Objetivo:** Comprobar que el sistema calcula correctamente la predicción aceptando números decimales tanto con punto como con coma, mostrando el resultado formateado.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.db` (ver sección "Datos de prueba"), situado en la carpeta `data/`; entrada: `"median_income"`; valores de entrada introducidos: 3.5 (con punto) o 3,5 (con coma).

**Pasos:**

1. Observar la sección de predicción en la interfaz antes de entrenar un modelo.
2. Pulsar el botón "Seleccionar archivo".
3. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.db`.
4. En el selector "Columnas de entrada", marcar `median_income`; en el selector "Columna de salida", elegir `median_house_value`, y pulsar el botón "Confirmar selección".
5. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
6. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
7. Pulsar el botón "Crear modelo".
8. En el campo de entrada correspondiente a `median_income`, introducir 3.5.
9. Pulsar el botón "Realizar predicción".
10. Borrar el valor, introducir 3,5 y pulsar de nuevo "Realizar predicción".

**Resultado esperado:**

- En el paso 1, la sección "6. Predecir" no se muestra.
- Después del paso 7, aparece la fórmula `median_house_value = 41933.8494 * median_income + 44459.7292` y la sección "6. Predecir" muestra el campo `median_income`.
- Después del paso 9, aparece `median_house_value = 191228.2020`.
- Después del paso 10, aparece el mismo resultado, `median_house_value = 191228.2020`, porque `3,5` se interpreta igual que `3.5`.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-PREDECIR-05. Manejo de errores por campos vacíos (Escenario de error)

**Historia:** #22

**Objetivo:** Verificar que la interfaz detecta e informa si el usuario intenta realizar una predicción dejando algún campo de entrada sin rellenar.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Observar la sección de predicción en la interfaz antes de entrenar un modelo.
2. Pulsar el botón "Seleccionar archivo".
3. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.csv`.
4. En el selector "Columnas de entrada", marcar `total_rooms`; en el selector "Columna de salida", elegir `population`, y pulsar el botón "Confirmar selección".
5. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
6. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
7. Pulsar el botón "Crear modelo".
8. Dejar uno o varios campos de entrada de la predicción completamente vacíos.
9. Pulsar el botón "Realizar predicción".

**Resultado esperado:**

- La interfaz muestra un mensaje de error indicando claramente qué variables o campos faltan por rellenar, sin bloquear la aplicación.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

### CP-PREDECIR-06. Manejo de errores por valores no numéricos (Escenario de error)

**Historia:** #22

**Objetivo:** Comprobar que la aplicación rechaza la introducción de caracteres no numéricos en los campos de predicción y muestra una advertencia.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.xlsx` (ver sección "Datos de prueba"), situado en la carpeta `data/`; valor de entrada no válido: texto como `abc` o símbolos erróneos.

**Pasos:**

1. Observar la sección de predicción en la interfaz antes de entrenar un modelo.
2. Pulsar el botón "Seleccionar archivo".
3. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.xlsx`.
4. En el selector "Columnas de entrada", marcar `total_rooms`; en el selector "Columna de salida", elegir `population`, y pulsar el botón "Confirmar selección".
5. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
6. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
7. Pulsar el botón "Crear modelo".
8. Introducir un valor no numérico (ej. `abc`) en uno de los campos de entrada de la predicción.
9. Pulsar el botón "Realizar predicción".

**Resultado esperado:**

- La interfaz avisa de la presencia de valores no numéricos en el campo para realizar predicciones. La aplicación sigue operativa permitiendo corregir el dato y reintentar la acción.

**Resultado real:** Caso de prueba exitoso (2026-11-30; Ander Cotelo Castro)

## CP-INTERFAZ

### CP-INTERFAZ-01. Indicación inicial de arranque y barra de estado del sistema

**Historia:** #37

**Objetivo:** Comprobar que al iniciar la aplicación se muestra una indicación clara de cómo empezar y que la barra de estado refleja en todo momento el archivo cargado, el estado del modelo y los cambios sin guardar.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Abrir la aplicación y observar la pantalla principal.
2. Localizar la zona de mensajes o instrucciones iniciales de bienvenida.
3. Comprobar la barra de estado de la aplicación.
4. Pulsar el botón "Seleccionar archivo", ir a la carpeta `data/` del proyecto, seleccionar `housing.csv`, pulsar "Abrir" y observar la barra de estado.
5. En el selector "Columnas de entrada", marcar `total_rooms`; en el selector "Columna de salida", elegir `population`, y pulsar el botón "Confirmar selección".
6. Pulsar el botón "Separar datos" y después el botón "Crear modelo", y observar la barra de estado.
7. En el campo "Descripción (opcional)", escribir `prueba` sin guardar y observar la barra de estado.

**Resultado esperado:**

- Al iniciar, se muestra una indicación clara de cómo empezar (cargar un dataset o un modelo guardado). La barra de estado refleja dinámicamente el archivo cargado, la existencia del modelo y la advertencia de cambios sin guardar.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-INTERFAZ-02. Consistencia y claridad de los mensajes de error y ausencia de trazas técnicas

**Historia:** #37

**Objetivo:** Verificar que los mensajes de error e información se muestran de forma coherente en toda la aplicación y explican el fallo de manera comprensible sin mostrar trazas de Python.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** archivo `housing.xlsx` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto. Archivos `vacio.xlsx` y `corrupto.db` (ver sección "Datos de prueba"), creados en la carpeta `data/` del proyecto en los pasos 1 y 2.

**Pasos:**
1. Abrir Microsoft Excel, crear un libro en blanco y, sin escribir nada, guardarlo en la carpeta `data/` del proyecto con el nombre `vacio.xlsx`.
2. Abrir la carpeta `data/` en el Explorador de archivos de Windows, activar en el menú "Vista" → "Mostrar" → "Extensiones de nombre de archivo", hacer clic derecho → "Nuevo" → "Documento de texto", escribir dentro `esto no es una base de datos`, guardar y cerrar. Cambiar el nombre del archivo a `corrupto.db` y, si Windows pregunta, pulsar "Sí".
3. Forzar intencionadamente varios errores controlados de importación:
- Pulsar el botón "Seleccionar archivo", en el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `vacio.xlsx` y observar el error.
- Pulsar el botón "Seleccionar archivo", en el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `corrupto.db`.
4. Forzar intencionadamente varios errores controlados del trabajo con los datos:
- Pulsar el botón "Seleccionar archivo", en el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.xlsx`.
- Elegir la columna `ocean_proximity` como entrada o salida, darle a "Confirmar selección" y observar el error.
- En el selector "Columnas de entrada", marcar `total_rooms`; en el selector "Columna de salida", elegir `population`, y pulsar el botón "Confirmar selección".
- En el campo "Test (%)", borrar el valor actual, escribir `100`, pulsar el botón "Separar datos" y observar el error.
5. Observar la ubicación, formato y redacción del mensaje emergente o de la zona fija de error para todos ellos.

**Resultado esperado:**

- El mensaje de error aparece en la misma ubicación y con el mismo formato visual que otros avisos de la app. El texto indica claramente qué ha fallado y cómo solucionarlo, sin mostrar código, trazas de excepciones de Python ni jerga técnica de librerías.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-INTERFAZ-03. Indicador de progreso y respuesta de la ventana durante operaciones largas

**Historia:** #37

**Objetivo:** Comprobar que durante la carga de un archivo grande, la interfaz muestra un indicador de curso, la ventana sigue respondiendo y se bloquean los botones incompatibles.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Observar la sección de predicción en la interfaz antes de entrenar un modelo.
2. Pulsar el botón "Seleccionar archivo".
3. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.csv`.
4. Durante el proceso de carga, intentar mover la ventana del sistema operativo y comprobar el cursor o indicador visual.
5. Intentar pulsar otros botones de acción principal en la interfaz mientras se ejecuta la carga.

**Resultado esperado:**

- Aparece un indicador visual claro de que la operación está en curso. La ventana no se bloquea ni muestra el estado de "no responde" en el sistema operativo, permitiendo moverla, y los botones que podrían iniciar operaciones incompatibles permanecen deshabilitados hasta que finaliza la carga.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-INTERFAZ-04. Visualización fluida y navegación en tablas grandes (más de 20.000 filas)

**Historia:** #37

**Objetivo:** Verificar que la tabla de datos muestra con fluidez un dataset de más de 20.000 filas sin bloqueos y permite acceder a cualquier fila.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.db` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Observar la sección de predicción en la interfaz antes de entrenar un modelo.
2. Pulsar el botón "Seleccionar archivo".
3. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.db`.
4. Visualizar la tabla de datos resultante en la interfaz.
5. Utilizar la barra de desplazamiento (scroll) o los controles de paginación/carga progresiva para recorrer rápidamente el contenido desde la primera hasta la última fila.

**Resultado esperado:**

- La tabla se muestra correctamente. El desplazamiento es fluido, no se producen bloqueos ("congelamientos") en la interfaz y el usuario puede acceder y visualizar de forma completa todas las filas del dataset de 20.640 registros aplicando la técnica documentada en el proyecto.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

### CP-INTERFAZ-05. Adaptabilidad de la distribución de la ventana y compatibilidad con resolución 1366x768

**Historia:** #37

**Objetivo:** Comprobar que la ventana es redimensionable y que todos sus elementos se reorganizan correctamente sin cortes ni superposiciones en una pantalla de 1366 x 768 píxeles.

**Precondiciones:** La aplicación está abierta y configurada con una resolución de pantalla de 1366 x 768 píxeles (o ventana ajustada a dichas dimensiones).

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto.

**Pasos:**

1. Ajustar la ventana de la aplicación a una resolución exacta de 1366 x 768 píxeles.
2. Navegar por las diferentes secciones de la interfaz (carga, selección, separación, preprocesado, modelado y predicción).
3. Redimensionar la ventana a diferentes tamaños intermedios y volver a ampliarla.

**Resultado esperado:**

- Todos los elementos de la interfaz son completamente visibles y utilizables en la resolución de 1366x768 píxeles, sin que queden textos cortados, campos inaccesibles o botones superpuestos. Al redimensionar, los componentes se reorganizan de manera fluida.

**Resultado real:** Caso de prueba exitoso (2026-11-29; Salim Melouka)

## CP-FLUJO

### CP-FLUJO-01. Funcionamiento del flujo completo secuencial y habilitación progresiva

**Historia:** #37 (Mejora de la interfaz gráfica y experiencia de usuario)

**Objetivo:** Comprobar que la barra de flujo superior guía al usuario de forma progresiva habilitando cada fase únicamente al completar la anterior.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.db` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.db`.
3. En el selector "Columnas de entrada", marcar `total_rooms`; en el selector "Columna de salida", elegir `population`, y pulsar el botón "Confirmar selección".
4. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
5. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
6. Pulsar el botón "Crear modelo".
7. Ir a la sección final de predicción.

**Resultado esperado:**

- La barra de flujo superior marca visualmente como completado o activo cada paso a medida que se avanza. Ningún paso posterior está interactivo ni accesible hasta que se concluye y valida el paso inmediatamente anterior.

**Resultado real:** Caso de prueba exitoso (2026-11-28; Salim Melouka)

### CP-FLUJO-02. Navegación hacia atrás y revalidación de pasos dependientes

**Historia:** #37

**Objetivo:** Verificar que al retroceder en el flujo para modificar una decisión anterior, la interfaz invalida coherentemente los pasos dependientes posteriores.

**Precondiciones:** La aplicación está abierta y no hay ningún dataset cargado.

**Datos de prueba:** Archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo".
2. En el explorador de archivos, ir a la carpeta `data/` del proyecto y seleccionar `housing.csv`.
3. En el selector "Columnas de entrada", marcar `total_rooms`; en el selector "Columna de salida", elegir `population`, y pulsar el botón "Confirmar selección".
4. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
5. Comprobar que en la sección "4. Preprocesar: valores inexistentes" aparece el mensaje "No se han detectado valores inexistentes en el conjunto de entrenamiento ni de test. Puede continuar sin preprocesar."
6. Pulsar el botón "Crear modelo".
7. Ir a la sección final de predicción.
8. Modificar una de las columnas de entrada seleccionadas y pulsar de nuevo "Confirmar selección".
9. Observar el estado de los bloques de separación, modelado y predicción en la barra de flujo y en la interfaz principal.

**Resultado esperado:**

- Al cambiar la selección, los bloques dependientes (separación, modelo entrenado y predicciones anteriores) se reinician o se desactivan visualmente en la barra de flujo, exigiendo volver a realizar la separación y el preprocesado para garantizar la coherencia de los datos.

**Resultado real:** Caso de prueba exitoso (2026-11-28; Salim Melouka)

### CP-FLUJO-03. Flujo completo: cargar, crear, guardar, cargar, modificar la descripción y predecir

**Historia:** #10, #11, #41, #16, #21, #24 y #22

**Objetivo:** comprobar que se puede recorrer el flujo completo de la aplicación: cargar un dataset, crear un modelo, guardarlo, cargarlo, modificar su descripción y hacer una predicción con el modelo cargado.

**Precondiciones:** la aplicación está abierta y no hay ningún dataset cargado. En la carpeta `data/` del proyecto no existe ningún archivo `modelo_flujo.model.json`.

**Datos de prueba:** archivo `housing.csv` (ver sección "Datos de prueba"), situado en la carpeta `data/` del proyecto; columna de entrada `total_rooms`; columna de salida `population`; porcentaje de test `20`; semilla `42`; descripciones `Modelo completo` y `Modelo completo modificado`; nombre del archivo `modelo_flujo`; valor para predecir `total_rooms` = `1000`.

**Pasos:**

1. Pulsar el botón "Seleccionar archivo", ir a la carpeta `data/` del proyecto, seleccionar `housing.csv` y pulsar "Abrir".
2. En el selector "Columnas de entrada", marcar `total_rooms`.
3. En el selector "Columna de salida", elegir `population`.
4. Pulsar el botón "Confirmar selección".
5. Comprobar que el campo "Test (%)" tiene el valor `20` y el campo "Semilla" tiene el valor `42`, y pulsar el botón "Separar datos".
6. Pulsar el botón "Crear modelo".
7. En el campo "Descripción (opcional)", escribir `Modelo completo`.
8. Pulsar el botón "Guardar modelo", ir a la carpeta `data/` del proyecto, escribir el nombre `modelo_flujo` y pulsar "Guardar".
9. Pulsar el botón "Cargar modelo", seleccionar `modelo_flujo.model.json` en la carpeta `data/` y pulsar "Abrir".
10. En el campo "Descripción (opcional)", borrar el texto y escribir `Modelo completo modificado`.
11. Pulsar el botón "Guardar modelo", ir a la carpeta `data/`, escribir el nombre `modelo_flujo` y pulsar "Guardar". En la ventana "Sobrescribir archivo", pulsar "Sí".
12. En el campo `total_rooms` de la sección "6. Predecir", escribir `1000` y pulsar el botón "Realizar predicción".
13. Abrir `data/modelo_flujo.model.json` con el Bloc de notas (clic derecho → "Abrir con" → "Bloc de notas") y mirar la descripción.

**Resultado esperado:**

- Después del paso 6, aparece la fórmula `population = 0.4486 * total_rooms + 241.2803`.
- Después del paso 8, aparece el mensaje "Modelo guardado en: …" con la ruta terminada en `data\modelo_flujo.model.json`, y la barra de estado muestra "Todo guardado".
- Después del paso 9, aparece "Modelo cargado correctamente." con la misma fórmula y la descripción `Modelo completo`, y la barra de estado muestra "Modelo: cargado (modelo_flujo.model.json)".
- Después del paso 10, la barra de estado muestra "Cambios sin guardar".
- Después del paso 11, aparece "Modelo guardado en: …" y la barra de estado muestra "Todo guardado".
- Después del paso 12, aparece `population = 689.8687`.
- En el paso 13, la descripción del archivo es `Modelo completo modificado`.

**Resultado real:** Caso de prueba exitoso (2026-12-06; Salim Melouka)

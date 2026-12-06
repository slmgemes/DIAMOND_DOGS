# PRÁCTICA INGENIERÍA DE SOFTWARE(LUNES)

Este proyecto consiste en el desarrollo de una aplicación en Python para el procesamiento, análisis y modelado de datos. Su objetivo es proporcionar una interfaz interactiva que permita acceder a los modelos de regresión lineal y múltiple (que se pueden almacenar para acceder a ellos de manera posterior), evaluar sus resultados y hacer predicciones en base a ellos.

## FUNCIONALIDADES INCLUIDAS

Esta versión final incluye la carga y preparación de datos, la creación y evaluación del modelo, su guardado y carga, y la realización de predicciones:

**- Importación de datos:** Soporte para archivos CSV, Excel (.xlsx, .xls) y bases de datos SQLite (.sqlite, .db).

**- Visualización:** Tabla integrada para la inspección rápida de los datos importados.

**- Selección de columnas:** Elección de variables de entrada (features) y de salida (target).

**- Separación de datos:** División configurable en conjuntos de entrenamiento y test mediante porcentajes y semillas de reproducibilidad.

**- Preprocesamiento de valores nulos:** Detección automática de celdas vacías y aplicación de estrategias (eliminación de filas, imputación por media, mediana o valor constante numérico) de forma no destructiva, permitiendo cambiar de método libremente sin alterar el archivo original en disco.

**- Creación del modelo:** Entrenamiento de un modelo de regresión lineal (simple o múltiple) únicamente con el conjunto de entrenamiento. El botón "Crear modelo" solo aparece cuando se han confirmado las columnas, se han separado los datos y no quedan valores inexistentes.

**- Fórmula del modelo:** Se muestra con los nombres de las columnas seleccionadas y los coeficientes redondeados a 4 decimales.

**- Métricas de evaluación:** Coeficiente de determinación (R²) y error cuadrático medio (ECM), calculados en entrenamiento y en test y mostrados en una tabla.

**- Gráfico del ajuste:** Integrado en la aplicación. En regresión simple muestra los puntos de entrenamiento y test junto con la recta del modelo; en regresión múltiple, los valores reales frente a los predichos junto con la recta en la que ambos coinciden.

**- Descripción del modelo:** Campo de texto opcional disponible al crear el modelo para registrar en qué consiste y con qué propósito se creó. La descripción forma parte de la estructura de datos del modelo junto con sus columnas, fórmula, coeficientes y métricas, siguiendo los campos definidos en el prototipo JSON de persistencia.

**- Guardado de modelos:** El botón "Guardar modelo" almacena el modelo en un archivo `.model.json`. La aplicación pide confirmación si la descripción está vacía o si el archivo ya existe.

**- Carga de modelos:** Permite abrir archivos `.model.json`, consultar la fórmula, las columnas, las métricas y la descripción, y modificarla y guardar de nuevo el modelo sin volver a crearlo.

**- Predicción:** Con un modelo creado o cargado, se introducen los valores de las variables de entrada y el botón "Realizar predicción" muestra el resultado con el formato `<salida> = <valor>`.

## REQUISITOS

- **Python >= 3.12**
- **uv:** Administrador de paquetes y entornos virtuales de Python. En caso de no tenerlo instalado:
  - **[Windows]** Ejecuta en PowerShell:
    ```powershell
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    ```
  - **[macOS y Linux]** Ejecuta en terminal:
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```
    o bien:
    ```bash
    wget -qO- https://astral.sh/uv/install.sh | sh
    ```

## USO DE LA APLICACIÓN

### INSTALAR ENTORNO Y EJECUTAR LA APLICACIÓN

Puedes poner en marcha la aplicación de dos maneras distintas:

#### Opción A: Clonando el repositorio con Git

1. Clona el repositorio e ingresa a la carpeta del proyecto:

```bash
   git clone https://github.com/slmgemes/DIAMOND_DOGS.git
   cd DIAMOND_DOGS
```
2. Instala el entorno y todo lo que requiere la aplicación:

```bash
    uv sync
```
3. Arranca la aplicación ejecutando:

```bash
    uv run python src/diamond_dogs/interfaz.py
```
#### Opción B: Descargando una Release (ZIP)

1. Descarga el archivo comprimido (.zip) de la última release publicada en GitHub y descomprímelo en tu ordenador.

2. Abre una terminal y entra en la carpeta descomprimida del proyecto (por ejemplo):

```bash
    cd DIAMOND_DOGS
```
3. Instala el entorno y todas las dependencias necesarias:

```bash
    uv sync
```
4. Arranca la aplicación ejecutando:

```bash
    uv run python src/diamond_dogs/interfaz.py
```

### FORMATO Y CARACTERÍSTICAS DE LOS DATOS ADMITIDOS

Para que cualquier usuario pueda preparar sus propios conjuntos de datos sin errores de importación, los archivos que se importen deben cumplir los siguientes requisitos:

- **Formatos y extensiones soportados:**
  - **Archivos CSV** (`.csv`): la primera fila debe contener obligatoriamente los nombres de las columnas.
  - **Archivos Excel** (`.xlsx` y `.xls`): la primera fila debe contener obligatoriamente los nombres de las columnas.
  - **Bases de datos SQLite** (`.sqlite` y `.db`): la base de datos debe contener **una única tabla**. Si no tiene tablas o contiene más de una, la aplicación mostrará un error indicando el motivo.

- **Tipos de datos y columnas:**
  - Las columnas seleccionadas como **entrada** (*features*) y **salida** (*target*) deben ser estrictamente **numéricas** (enteros o decimales). El dataset puede contener columnas de texto o categóricas (se mostrarán en la tabla de visualización), pero no podrán seleccionarse para entrenar el modelo.
  - Los **valores inexistentes** (celdas vacías o `NaN`) están permitidos al importar el archivo; la aplicación los detecta automáticamente y permite tratarlos antes de entrenar.

- **Archivos vacíos o dañados:** No se admiten archivos sin filas de datos ni ficheros cuyo contenido interno no corresponda con su extensión.

### REGLAS Y CONSIDERACIONES AL TRABAJAR CON LA APLICACIÓN

#### 1. Selección de columnas

- **Una única columna de salida y una o varias de entrada:** El selector **"Columnas de entrada"** permite elegir una variable (regresión simple) o varias (regresión múltiple). El selector **"Columna de salida"** permite elegir una sola variable objetivo.
- **No se puede repetir la misma columna:** Una variable no puede ser entrada y salida a la vez. Si seleccionas como salida una columna que ya estaba marcada como entrada, la aplicación la desmarca automáticamente de las entradas.

#### 2. Separación de datos (Entrenamiento y Test)

- **Porcentaje de test entre 1 y 99:** El porcentaje destinado a test debe ser un número entre `1` y `99`. El porcentaje de entrenamiento se calcula automáticamente como el complementario (`100 - Test`).
- **Semilla de reproducibilidad:** Debe ser un número entero mayor o igual que `0` (por defecto `42`). Usar la misma semilla sobre el mismo dataset y porcentaje garantiza obtener exactamente la misma partición de filas en cada ejecución; cambiarla genera una división aleatoria distinta.
- **Tamaño mínimo del dataset:** El conjunto de datos debe tener **al menos 5 filas** para poder dividirse. Además, tras aplicar el porcentaje elegido, **ninguno de los dos conjuntos (entrenamiento o test) puede quedar vacío** (con 0 filas).

#### 3. Preprocesamiento de valores inexistentes

- Tras separar los datos, el sistema analiza si hay valores nulos en las columnas seleccionadas e informa del recuento exacto tanto en entrenamiento como en test. Si no existen valores inexistentes, se puede pasar directamente a crear el modelo.
- **Estrategias disponibles:**
  - **Eliminar las filas que contengan valores inexistentes:** Borra las filas que contienen valores nulos en ambos conjuntos. Si eliminar dichas filas dejara vacío el conjunto de entrenamiento o el de test, la aplicación bloquea la operación y avisa al usuario para que elija otro método.
  - **Rellenar con la media de cada columna:** Sustituye los valores inexistentes por la media aritmética calculada sobre el conjunto de entrenamiento.
  - **Rellenar con la mediana de cada columna:** Sustituye los valores inexistentes por la mediana calculada sobre el conjunto de entrenamiento.
  - **Rellenar con un valor constante:** Sustituye los valores inexistentes por el número indicado manualmente por el usuario.
- **Carácter no destructivo:** Todas las operaciones se aplican en memoria sobre una copia de la partición original, sin modificar nunca el archivo en disco. Se puede cambiar de estrategia y volver a pulsar **"Aplicar preprocesado"** tantas veces como se quiera.

#### 4. Resultados del modelo: fórmula, métricas y gráfico

Al pulsar **"Crear modelo"**, se entrena una regresión lineal exclusivamente con el conjunto de entrenamiento y se muestran tres elementos:
- **Fórmula del modelo:** Expresión matemática con los nombres de las columnas y los coeficientes redondeados a 4 decimales (por ejemplo: `salida = a * entrada_1 + b`). Si un coeficiente es negativo, se representa directamente con el signo `-`.
- **Métricas de evaluación (en entrenamiento y en test):**
  - **$R^2$ (Coeficiente de determinación):** Indica qué proporción de la variabilidad de la variable de salida explica el modelo (cuanto más próximo a `1`, mejor ajuste).
  - **$ECM$ (Error Cuadrático Medio):** Mide el promedio de los errores al cuadrado entre los valores reales y los predichos (cuanto más próximo a `0`, menor error).
- **Gráfico del ajuste:**
  - **Regresión simple (1 columna de entrada):** Muestra la nube de puntos reales de entrenamiento y test diferenciados por color/leyenda junto con la **recta de ajuste** del modelo.
  - **Regresión múltiple (2 o más columnas de entrada):** Muestra una gráfica de **valor real frente a valor predicho** para ambos conjuntos junto con la **recta de identidad** (diagonal donde la predicción coincide exactamente con el valor real).

#### 5. Predicciones

- La sección de predicción permite introducir nuevos valores para cada variable de entrada del modelo activo y calcular el valor estimado de la variable de salida.
- Admite números decimales escritos tanto con **punto** (`.`) como con **coma** (`,`), y valida que no queden campos vacíos ni contengan texto no numérico.

#### 6. Persistencia y seguridad del formato `.model.json`

- Los modelos se guardan y recuperan en archivos con extensión **`.model.json`**.
- **¿Por qué JSON y no `pickle` o `joblib`?** Se ha elegido el formato de texto estructurado **JSON** porque almacena únicamente datos planos (columnas, coeficientes, término independiente, métricas y descripción) y **no ejecuta código arbitrario** al abrir el archivo, eliminando los riesgos de seguridad asociados a `pickle` o `joblib`.

### GUÍA DE USO PASO A PASO

La interfaz cuenta con una **barra de estado** (que muestra en todo momento el archivo cargado, el estado del modelo y si hay cambios sin guardar) y una **barra de flujo superior** que muestra y habilita cada fase de forma secuencial:

### Flujo normal (importando un archivo de datos)

1. **Cargar datos:** Pulsa el botón **"Seleccionar archivo"** y elige un fichero `.csv`, `.xlsx`, `.xls`, `.db` o `.sqlite`. Los datos aparecerán en la tabla interactiva.
2. **Seleccionar columnas:** Elige una o varias **"Columnas de entrada"** y una **"Columna de salida"**, y pulsa **"Confirmar selección"**.
3. **Separar datos:** Indica el porcentaje en **"Test (%)"** (entre 1 y 99) y la **"Semilla"**, y pulsa **"Separar datos"**.
4. **Preprocesar:** Si se detectan valores nulos, selecciona una estrategia (o escribe el valor constante si corresponde) y pulsa **"Aplicar preprocesado"**.
5. **Crear modelo:** Pulsa **"Crear modelo"** para visualizar la fórmula, la tabla de métricas ($R^2$ y $ECM$) y el gráfico del ajuste.
6. **Describir y guardar modelo (opcional):** Escribe una descripción en el campo **"Descripción (opcional)"** y pulsa **"Guardar modelo"** para almacenarlo como `.model.json`. Si el archivo ya existe, la aplicación pedirá confirmación antes de sobrescribirlo.
7. **Predecir:** Rellena los campos generados dinámicamente para cada variable de entrada y pulsa **"Realizar predicción"**.

### Navegación hacia atrás y revalidación

- Si en cualquier momento retrocedes para **cargar un nuevo dataset**, **cambiar las columnas seleccionadas** o **repetir la separación de datos**, la aplicación invalida automáticamente los pasos posteriores dependientes (borrando el preprocesado, el modelo entrenado y las predicciones anteriores) para evitar inconsistencias. Deberás volver a ejecutar los pasos siguientes desde ese punto.
- Si tienes un modelo creado con **cambios sin guardar** (por ejemplo, tras modificar su descripción) e intentas cargar otro archivo o modelo, la aplicación mostrará un aviso de confirmación para evitar perder cambios accidentalmente.

### Carga directa de un modelo guardado (`.model.json`)

1. Pulsa el botón **"Cargar modelo"** en la pantalla inicial (o en cualquier momento) y selecciona un archivo `.model.json`.
2. **Pasos que se omiten:** Al no haber dataset cargado, se omiten automáticamente los pasos de selección de columnas, separación de datos, preprocesado y entrenamiento, saltando directamente al estado de modelo listo.
3. **Qué muestra y qué permite hacer:**
   - Muestra las columnas de entrada y salida, la **fórmula**, las **métricas ($R^2$ y $ECM$)** guardadas y su **descripción** (que puedes editar y volver a guardar con **"Guardar modelo"**).
   - **No muestra el gráfico del ajuste**, ya que el archivo `.model.json` guarda únicamente los parámetros y métricas del modelo y no las filas del dataset original.
   - Habilita directamente la sección **"6. Predecir"** para realizar predicciones inmediatas con el botón **"Realizar predicción"**.

## LIMITACIONES CONOCIDAS

- En las bases de datos SQLite solo se admite una tabla por archivo.
- Las columnas de texto o categóricas no se pueden usar como entrada ni como salida del modelo.
- Si el conjunto de test tiene una sola fila, el R² de test no se puede calcular y se muestra `nan` (con un único valor el R² no está definido).
- Un modelo cargado desde `.model.json` no muestra el gráfico del ajuste, porque el archivo no guarda las filas del dataset.
- El gráfico de regresión múltiple muestra el valor real frente al predicho, no la relación con cada variable de entrada por separado.
# CÓMO CONTRIBUIR

## 1. USO DEL REPOSITORIO

- **Prohibición de subir archivos de datos:** Queda estrictamente prohibido incluir o hacer `commit` de la carpeta `data/`, de los datasets (`.csv`, `.xlsx`, `.xls`, `.db`, `.sqlite`) y de los modelos guardados (`.model.json`).
- **Uso de la carpeta local `data/`:** Cada desarrollador guarda los datasets y modelos en la carpeta `data/` de su copia local del proyecto. Esta carpeta está incluida en `.gitignore`, por lo que Git la ignora y nunca se sube al repositorio.

## 2. RAMAS


- **main:** Contiene exclusivamente código estable y listo, solo recibe cambios de dev cuando se va a publicar una release.
- **dev:** Es la rama principal de integración del desarrollo diario que funciona.
- **Ramas feature:** Ramas de trabajo de los desarrolladores, tienen que funcionar antes de fusionarlas en dev (pruebas en local y última ejecución de GitHub Actions correctas, ver sección 6.3)
- **Ramas fix:** Ramas que se utilizan para solucionar cualquier error que pueda tener el proyecto.
- **Ramas docs:** Utilizadas cuando se cambia la documentación del proyecto.
- **Ramas refactor:** Utilizadas para mejorar la estructura o la legibilidad del código sin cambiar lo que hace (sin añadir funcionalidades ni corregir errores).

**¡NO HACER COMMITS DIRECTAMENTE EN MAIN O DEV!**

### Nombres:
Las ramas feature deben utilizar el prefijo del tipo de rama seguidas del número de la tarea o historia a la que pertenecen y una breve descripción en minúsculas separada por guiones.

Las ramas fix deben utilizar el prefijo del tipo de rama seguidas del número de la tarea que están arreglando (si pertenece a una en específico) y una breve descripción en minúsculas separada por guiones.

Las ramas docs llevarán de prefijo el tipo de rama seguido por una breve descripción.

Las ramas refactor llevan de prefijo el tipo de rama seguido del número de la tarea (si pertenece a una en específico) y una breve descripción en minúsculas separada por guiones.

Ejemplo: `feature/15-importar-datos`, `fix/42-error-xls`, `docs/actualiza-readme`

## 3. TRABAJO CON LAS RAMAS

### 1. Crear una nueva rama de trabajo:
- Posicionarse en dev y actualizar con lo que hay en el repositorio:

```bash
git checkout dev
git pull origin dev
```

- Crear nueva rama saliendo de dev:

```bash
git checkout -b <tipo-de-rama/numero-descripcion>
```

### 2. Actualizar tu rama de trabajo:
- Posicionarte en tu rama de trabajo:

```bash
git checkout <tipo-de-rama/numero-descripcion>
```

- Conseguir los cambios de dev y fusionarlos:

```bash
git fetch origin
git merge origin/dev
```

### 3. Subir tu rama:
- Hacer un commit de tu rama y subirlo al repositorio (con git add . se añaden todos los archivos; para uno en concreto, escribe su nombre):

```bash
git add . 
git commit -m "escribe el mensaje del commit"
git push origin <tipo-de-rama/numero-descripcion>
```

- Al hacer push, GitHub Actions ejecuta las pruebas automáticamente sobre tu rama. Comprueba en la pestaña Actions del repositorio que la última ejecución de tu rama ha terminado correctamente (✔ verde). Si falla, corrígelo y vuelve a subir.

- Si las pruebas pasan en local y la última ejecución de GitHub Actions de tu rama es correcta, fusiónala a dev y súbela al repositorio (reglas completas en la sección 6.3):

```bash
git checkout dev
git merge <tipo-de-rama/numero-descripcion>
git push origin dev
```

- Tras subir dev, comprueba en la pestaña Actions que la ejecución sobre dev también termina correctamente (ver sección 6.3).

### 4. Borrar tu rama (cuando acabes una tarea/historia):
- Una vez dev se haya fusionado y subido al repositorio borra tu rama local:

```bash
git branch -d <tipo-de-rama/numero-descripcion>
```

- Bórrala también en el repositorio:

```bash
git push origin --delete <tipo-de-rama/numero-descripcion>
```

## 4. MENSAJES DE LOS COMMITS

tipo: descripción breve en imperativo y en minúsculas

Posibles tipos de commits:

- **feat:** Nueva funcionalidad para el usuario.
- **fix:** Corrección de un error en el código.
- **docs:** Cambios únicamente en la documentación.
- **test:** Añadir o corregir pruebas automatizadas.
- **refactor:** Cambios en el código que no corrigen errores ni añaden funcionalidades (refactorización).

Ejemplos:

- `feat: añade la predicción con el modelo cargado`
- `fix: corrige el error al importar archivos .xls`
- `docs: añade pruebas al plan de pruebas`

## 5. PROCEDIMIENTO PARA AÑADIR O ACTUALIZAR DEPENDENCIAS:

### 1. Añadir una dependencia:

```bash
uv add nombre-paquete
```

### 2. Añadir una dependencia de desarrollo:

```bash
uv add --dev nombre-paquete
```

### 3. Eliminar una dependencia:

```bash
uv remove nombre-paquete
```

### 4. Sincronizar entorno:

```bash
uv sync
```

### 5. Actualizar una dependencia a su última versión:

```bash
uv lock --upgrade-package nombre-paquete
uv sync
```

### 6. Subir los cambios de dependencias:

Después de añadir, actualizar o eliminar una dependencia, hay que subir `pyproject.toml` y `uv.lock` en el mismo commit:

```bash
git add pyproject.toml uv.lock
git commit -m "feat: añade la dependencia nombre-paquete"
```

Si no se sube el `uv.lock` actualizado, GitHub Actions falla.

## 6. PRUEBAS AUTOMATIZADAS Y REGLAS DE FUSIÓN

### 1. Ejecución de las pruebas
Para ejecutar el conjunto de pruebas del proyecto desde la raíz del repositorio:

```bash
uv run pytest
```

Para ejecutar solo las pruebas de un archivo:

```bash
uv run pytest tests/test_separacion_datos.py
```

Además, GitHub Actions ejecuta estas mismas pruebas automáticamente, en un entorno limpio, 
cada vez que se suben cambios a cualquier rama (flujo definido en .github/workflows/tests.yml).
El resultado de cada ejecución se consulta en la pestaña Actions del repositorio.
Qué hace cada paso del flujo, cómo localizar la rama y la prueba que ha fallado
y los fallos que pasan en local pero fallan en GitHub están documentados en [docs/integracion-continua.md](docs/integracion-continua.md).

### 2. Cómo añadir pruebas nuevas
Ubicación y formato: Las pruebas se deben crear en la carpeta tests/ con el nombre test_<modulo>.py 
Cada función de prueba debe empezar por test_ (`def test_codigo_a_probar():`).

Importaciones: Se debe importar el código desde el paquete creado con uv init --package que es diamond_dogs. Por ejemplo: `from diamond_dogs.separacion_datos import separar_datos`.

Datos sin archivos en el repositorio: Está prohibido subir archivos a la carpeta data/ para realizar pruebas. 
Los datos se deben definir directamente en el código del test usando variables 
o mediante el uso de carpetas temporales usando tmp_path de pytest, 
la cual elimina los archivos creados automáticamente al terminar la prueba.

Uso de `tmp_path`: Cuando una función test necesita crear o modificar archivos, 
se pasa `tmp_path` como argumento a la función test. 
Esto genera una carpeta temporal única en el sistema que `pytest` borra automáticamente al finalizar la ejecución.

### 3. Cuáles son las reglas de fusión
Estas reglas se basan en el resultado de GitHub Actions además de en las pruebas en local.

Rama de trabajo → dev:
Antes de fusionar cualquier rama de trabajo (feature, fix, docs o refactor) en dev, 
se debe actualizar la rama con los últimos cambios de dev. 
La fusión solo se autoriza si se cumplen las dos condiciones:
- Las pruebas pasan en local mediante uv run pytest (el 100 % de los tests con éxito).
- La última ejecución de GitHub Actions sobre esa rama ha terminado correctamente.

Después de fusionar en dev:
Tras cada fusión en dev, se comprueba que la ejecución de GitHub Actions sobre dev 
también termina correctamente. Si falla:
- Se crea en Taiga una tarea de corrección.
- Se corrige en su rama fix.
- No se fusiona ninguna otra rama en dev hasta que la corrección esté fusionada y dev vuelva a estar en verde.

dev → main:
dev solo se fusiona en main si su última ejecución en GitHub Actions ha terminado correctamente.

## 7. PROCEDIMIENTO DE RELEASE

Para publicar una nueva versión del proyecto, se debe seguir estrictamente este procedimiento en orden:

### 1. Situarse en la rama dev y actualizarla con el repositorio remoto:

```bash
git checkout dev
git pull origin dev
```

### 2. Asegurarse de que todas las pruebas automatizadas pasan correctamente en la rama `dev`, tanto en local como en GitHub Actions (la última ejecución sobre dev debe estar en verde):

```bash
uv run pytest
```

### 3. Comprobar que el README.md y el campo version del archivo pyproject.toml reflejan exactamente la versión que se va a publicar:

Si el README.md no describe las funcionalidades de la versión, actualizarlo en una rama docs y fusionarla en dev antes de continuar.

Si la versión no es correcta, corregirla en una rama docs creada desde dev (por ejemplo, para la versión 0.2.0):

```bash
git checkout -b docs/version-0.2.0
```

Cambiar a mano el campo version en pyproject.toml y actualizar el archivo uv.lock, que también guarda la versión del proyecto:

```bash
uv lock
uv run pytest
git add pyproject.toml uv.lock
git commit -m "docs: actualiza la versión a 0.2.0"
git push origin docs/version-0.2.0
```

Si no se sube el uv.lock actualizado, GitHub Actions falla.
Fusionar la rama en dev siguiendo la sección 3 y comprobar que la ejecución de GitHub Actions sobre dev termina correctamente.

### 4. Fusión de dev en main y subida al repositorio:

```bash
git checkout main
git pull origin main
git merge dev
git push origin main
```
### 5. Creación y subida de la etiqueta (Tag) (Por ejemplo la versión 0.2.0):

```bash
git tag -a v0.2.0 -m "Versión 0.2.0"
git push origin v0.2.0
```
### 6. Creación de la Release en GitHub:

- Obtener la lista de commits desde la versión anterior (por ejemplo, de v0.1.0 a v0.2.0):

```bash
git log v0.1.0..v0.2.0 --oneline
```

- Acceder a la sección Releases del repositorio en GitHub.
- Hacer clic en Draft a new release y seleccionar la etiqueta recién subida.
- Indicar como título de la release el nombre de la versión.
- Redactar las notas de la release incluyendo:
  - Una descripción breve de la aplicación y el estado actual del proyecto.
  - Las funcionalidades incluidas (agrupadas a partir de los commits feat) y las correcciones (fix).
  - Las funcionalidades pendientes para próximas versiones, si las hay.
  - Un enlace directo al README.md de la versión publicada (ej. https://github.com/slmgemes/DIAMOND_DOGS/blob/v0.2.0/README.md).
- Marcar la casilla Set as a pre-release en caso de que aún se encuentre en fase de desarrollo.
- Publicar la Release haciendo clic en el botón Publish release.

### 7. Comprobación de la descarga del código fuente:
- Descargar el archivo comprimido del código fuente.
- Descomprimirlo en una carpeta nueva y limpia en el equipo local.
- Comprobar que funciona siguiendo los pasos descritos en el README.md.
- La carpeta data/ no está en el repositorio: para probar la aplicación, usar un dataset de la carpeta data/ local.

## 8. ESTILO DE CÓDIGO

- **PEP 8:** El código debe seguir la guía de estilo PEP 8 (4 espacios de sangría, dos líneas en blanco entre funciones, espacios alrededor de los operadores, etc.).

- **Nombres:** Las variables, funciones, métodos y módulos pueden estar en español o en inglés, en minúsculas y con palabras separadas por guiones bajos (`snake_case`, por ejemplo `separar_datos` o `features`). Las clases usan `CamelCase`: cada palabra empieza por mayúscula y van juntas, sin guiones bajos (por ejemplo, `ImportadorDatos` o `DatosModelo`).

- **Docstrings de funciones:** Todas las funciones públicas tienen un docstring con formato NumPy:
  - Una primera frase que explica qué hace la función.
  - `Parameters`: cada parámetro con su tipo y qué es.
  - `Returns`: qué devuelve y de qué tipo.
  - `Raises`: qué errores puede lanzar y en qué caso.
  - Si una sección no aplica (por ejemplo, la función no recibe parámetros o no devuelve nada), no se pone.

- **Docstrings de clases:** Cada clase tiene un docstring con formato NumPy justo debajo de su definición:
  - Una primera frase que explica para qué sirve la clase.
  - `Attributes`: cada atributo con su tipo y qué guarda.
  - `Methods`: cada método público con una línea que explica qué hace.

- **Docstrings de métodos:** Los métodos de una clase se documentan igual que las funciones (frase inicial, `Parameters`, `Returns` y `Raises`), con una diferencia:
  - El parámetro `self` no se documenta.

- **Separación entre lógica e interfaz:** La lógica va en módulos independientes dentro de `src/diamond_dogs/`, sin importar ninguna librería de interfaz. El archivo `interfaz.py` solo llama a esas funciones y muestra los resultados.
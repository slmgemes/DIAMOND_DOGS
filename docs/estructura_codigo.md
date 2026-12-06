# Estructura del código

## 1. Módulos de la aplicación

El código de la aplicación está en `src/diamond_dogs/` y se divide en dos partes:

- **Módulos de lógica:** trabajan con los datos y el modelo. No importan ninguna librería de interfaz, así que se pueden probar con pytest sin abrir la ventana.
- **Interfaz gráfica** (`interfaz.py`): muestra la ventana, recoge lo que hace el usuario y llama a los módulos de lógica.

## 2. Responsabilidad de cada módulo

| Módulo | Responsabilidad |
|---|---|
| `importador.py` | Lee archivos CSV, Excel y SQLite y los devuelve como `DataFrame` (clase `ImportadorDatos`). |
| `tabla_datos.py` | Prepara los datos para mostrarlos en la tabla. |
| `seleccion.py` | Comprueba que las columnas de entrada y salida elegidas son válidas. |
| `separacion_datos.py` | Separa los datos en entrenamiento y test. |
| `preprocesado.py` | Detecta los valores inexistentes y los trata (eliminar filas o rellenar con media, mediana o un valor constante). |
| `crear_modelo.py` | Entrena el modelo y calcula la fórmula, las métricas (R² y ECM) y los datos del gráfico. |
| `persistencia_modelos.py` | Guarda y carga los modelos en archivos `.model.json`. |
| `prediccion.py` | Calcula la predicción con los valores que introduce el usuario. |
| `flujo_de_trabajo.py` | Calcula qué pasos están disponibles y el texto de la barra de estado. |
| `interfaz.py` | Interfaz gráfica con NiceGUI (clase `Gui`). |

## 3. Relación entre la interfaz y la lógica

Cada botón de la interfaz llama a un módulo de lógica:

| Acción en la interfaz | Módulo que usa |
|---|---|
| "Seleccionar archivo" | `importador.py` y `tabla_datos.py` |
| "Confirmar selección" | `seleccion.py` |
| "Separar datos" | `separacion_datos.py` |
| "Aplicar preprocesado" | `preprocesado.py` |
| "Crear modelo" | `crear_modelo.py` |
| "Guardar modelo" y "Cargar modelo" | `persistencia_modelos.py` |
| "Realizar predicción" | `prediccion.py` |
| Barra de flujo y barra de estado | `flujo_de_trabajo.py` |

Si una función de lógica detecta un error, devuelve un mensaje y la interfaz se lo muestra al usuario.

# Manual técnico — Fundamentos de Python y NumPy para análisis de datos

Repositorio: https://github.com/LCastillo9806/mlds-m1u1-python-numpy · Módulo 1 · Introducción al análisis y visualización de datos con Python · Unidad 1 · Python y NumPy para análisis de datos

## 1. Propósito

Este manual explica cómo instalar el entorno, obtener los datos y ejecutar los notebooks del repositorio, y documenta su estructura técnica y los problemas conocidos.

## 2. Estructura del repositorio

```text
mlds-m1u1-python-numpy/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_introduccion_jupyter_notebooks.ipynb
│   ├── 02_taller_python_parte1_tipos_colecciones.ipynb
│   ├── 03_taller_python_parte2_control_funciones.ipynb
│   ├── 04_taller_python_parte3_archivos.ipynb
│   ├── 05_taller_numpy.ipynb
│   ├── 06_quiz1_fizzbuzz.ipynb
│   ├── 07_quiz2_numpy_normalizacion.ipynb
│   ├── 08_tarea1_pedidos_materiales_costos.ipynb
├── figuras/            # figuras extraídas de las salidas y diagramas
└── docs/
    ├── INFORME.md / INFORME.pdf
    └── MANUAL_TECNICO.md / MANUAL_TECNICO.pdf
```

## 3. Requisitos

- Python 3.10 o superior (los notebooks se ejecutaron originalmente en Google Colab con Python 3.10).
- Navegador web y cuenta de Google para ejecutar en Colab, o Jupyter Lab en local.

| Paquete | Uso |
|---|---|
| `numpy` | cómputo numérico con arreglos |
| `matplotlib` | visualización 2D/3D |
| `jupyter` | entorno de notebooks |

## 4. Ejecución en Google Colab (recomendada)

1. Abre el notebook con el botón *Abrir en Colab* (tabla siguiente).
2. Ejecuta las celdas en orden (`Entorno de ejecución → Ejecutar todas`).
3. Si una celda instala paquetes con `!pip install`, reinicia el entorno cuando Colab lo solicite.
4. Las celdas de envío al calificador del curso (`session`, `rlxcrypt`, UNCode) solo funcionaban con credenciales del curso: puedes omitirlas.

| Notebook | Colab |
|---|---|
| 01_introduccion_jupyter_notebooks.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/01_introduccion_jupyter_notebooks.ipynb) |
| 02_taller_python_parte1_tipos_colecciones.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/02_taller_python_parte1_tipos_colecciones.ipynb) |
| 03_taller_python_parte2_control_funciones.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/03_taller_python_parte2_control_funciones.ipynb) |
| 04_taller_python_parte3_archivos.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/04_taller_python_parte3_archivos.ipynb) |
| 05_taller_numpy.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/05_taller_numpy.ipynb) |
| 06_quiz1_fizzbuzz.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/06_quiz1_fizzbuzz.ipynb) |
| 07_quiz2_numpy_normalizacion.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/07_quiz2_numpy_normalizacion.ipynb) |
| 08_tarea1_pedidos_materiales_costos.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/08_tarea1_pedidos_materiales_costos.ipynb) |

## 5. Ejecución local

```bash
git clone https://github.com/LCastillo9806/mlds-m1u1-python-numpy.git
cd mlds-m1u1-python-numpy
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Las celdas propias de Colab (`google.colab.drive.mount`, `files.upload`) deben reemplazarse por rutas locales al ejecutar fuera de Colab.

## 6. Datos

| Conjunto | Fuente |
|---|---|
| ejemplo.txt, shakespeare.txt, game_of_thrones.json, restaurantes.json, user-data.csv | Archivos de ejemplo del curso (se descargan dentro del notebook o se suben a Colab). |

Los datos no se versionan en el repositorio: se descargan desde las celdas de cada notebook o deben ubicarse junto a él.

## 7. Descripción técnica de los notebooks

### `01_introduccion_jupyter_notebooks.ipynb`

Introducción a Jupyter Notebooks y Google Colab — Celdas de texto (Markdown, LaTeX, HTML) y de código, autocompletado, instalación de librerías y carga de archivos locales o desde Google Drive.

| Elemento | Valor |
|---|---|
| Celdas de código | 15 |
| Celdas de texto | 30 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 0 |
| Librerías importadas | `google`, `matplotlib`, `numpy` |
| Funciones definidas | — |

### `02_taller_python_parte1_tipos_colecciones.ipynb`

Python I — variables, tipos y colecciones — Comentarios, entrada/salida, cadenas, operadores numéricos y lógicos, listas, tuplas, conjuntos y diccionarios.

| Elemento | Valor |
|---|---|
| Celdas de código | 146 |
| Celdas de texto | 41 |
| Celdas ejecutadas | 2 |
| Figuras en las salidas | 0 |
| Librerías importadas | — |
| Funciones definidas | — |

### `03_taller_python_parte2_control_funciones.ipynb`

Python II — control de flujo y funciones — Condicionales, ciclos `while`/`for`, `range`, comprensiones de listas/conjuntos/diccionarios, funciones, `lambda`, `map` y `filter`.

| Elemento | Valor |
|---|---|
| Celdas de código | 54 |
| Celdas de texto | 29 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 0 |
| Librerías importadas | `IPython` |
| Funciones definidas | `mi_funcion`, `suma_y_resta`, `potencia`, `funcion_parametros_variables`, `devuelve_varios`, `inverso` |

### `04_taller_python_parte3_archivos.ipynb`

Python III — carga de archivos — Formatos de archivo, conexión de Colab con Google Drive, lectura/escritura de texto, JSON (Game of Thrones, restaurantes), CSV y pickle.

| Elemento | Valor |
|---|---|
| Celdas de código | 27 |
| Celdas de texto | 32 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 0 |
| Librerías importadas | `csv`, `google`, `json`, `oauth2client`, `pickle`, `pprint`, `pydrive` |
| Funciones definidas | — |

### `05_taller_numpy.ipynb`

NumPy — computación numérica — Creación y atributos de `ndarray`, números aleatorios, indexado, operaciones, transformaciones, combinación, separación e iteración sobre arreglos.

| Elemento | Valor |
|---|---|
| Celdas de código | 214 |
| Celdas de texto | 83 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 0 |
| Librerías importadas | `IPython`, `numpy` |
| Funciones definidas | — |

### `06_quiz1_fizzbuzz.ipynb`

Quiz 1 — FizzBuzz y FizzBuzz extendido — Implementación del clásico FizzBuzz y de una versión generalizada con reglas configurables.

| Elemento | Valor |
|---|---|
| Celdas de código | 6 |
| Celdas de texto | 12 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 0 |
| Librerías importadas | — |
| Funciones definidas | `FizzBuzz`, `FizzBuzzN` |

### `07_quiz2_numpy_normalizacion.ipynb`

Quiz 2 — normalización y matriz diagonal — Normalización de arreglos y construcción de matrices diagonales con operaciones de NumPy.

| Elemento | Valor |
|---|---|
| Celdas de código | 8 |
| Celdas de texto | 15 |
| Celdas ejecutadas | 4 |
| Figuras en las salidas | 0 |
| Librerías importadas | `numpy` |
| Funciones definidas | `normalizacion`, `matriz_diagonal` |

### `08_tarea1_pedidos_materiales_costos.ipynb`

Tarea 1 — conteo de pedidos, materiales y costos — Caso de un pequeño negocio en crecimiento: conteo de pedidos por ID de producto, cálculo del material requerido y de los costos totales con operaciones vectorizadas de NumPy.

| Elemento | Valor |
|---|---|
| Celdas de código | 8 |
| Celdas de texto | 15 |
| Celdas ejecutadas | 3 |
| Figuras en las salidas | 0 |
| Librerías importadas | `numpy` |
| Funciones definidas | `conteo_pedidos`, `cantidad_material`, `costo_pedido` |

## 8. Problemas conocidos y solución

La ejecución guardada de los notebooks no contiene celdas con error.

- `ModuleNotFoundError`: instala el paquete indicado con `pip install <paquete>` o revisa `requirements.txt`.
- `FileNotFoundError`: ejecuta primero la celda de descarga de datos o ajusta la ruta del archivo.
- Versiones: los notebooks se escribieron en 2023; si una API cambió (p. ej. parámetros obsoletos de scikit-learn o pandas), consulta el aviso `FutureWarning` y ajusta el argumento.

# Fundamentos de Python y NumPy para análisis de datos

> **Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia**  
> Módulo 1 · Introducción al análisis y visualización de datos con Python · Unidad 1 · Python y NumPy para análisis de datos

![Python](https://img.shields.io/badge/Python-informational?style=flat-square) ![numpy](https://img.shields.io/badge/numpy-informational?style=flat-square) ![matplotlib](https://img.shields.io/badge/matplotlib-informational?style=flat-square)

Primera unidad del diplomado: construye la base de programación en Python que se usa en el resto del programa. Recorre tipos de datos, colecciones, control de flujo, funciones, lectura de archivos (texto, JSON, CSV, pickle) y el manejo de arreglos multidimensionales con NumPy, cerrando con una tarea aplicada de cálculo de pedidos, materiales y costos resuelta con operaciones vectorizadas.

![Flujo de trabajo](figuras/00_flujo.png)

## Contenido

| # | Notebook | Tipo | Descripción | Colab |
|---|---|---|---|---|
| 1 | [`01_introduccion_jupyter_notebooks.ipynb`](notebooks/01_introduccion_jupyter_notebooks.ipynb) | Notebook | **Introducción a Jupyter Notebooks y Google Colab.** Celdas de texto (Markdown, LaTeX, HTML) y de código, autocompletado, instalación de librerías y carga de archivos locales o desde Google Drive. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/01_introduccion_jupyter_notebooks.ipynb) |
| 2 | [`02_taller_python_parte1_tipos_colecciones.ipynb`](notebooks/02_taller_python_parte1_tipos_colecciones.ipynb) | Taller guiado | **Python I — variables, tipos y colecciones.** Comentarios, entrada/salida, cadenas, operadores numéricos y lógicos, listas, tuplas, conjuntos y diccionarios. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/02_taller_python_parte1_tipos_colecciones.ipynb) |
| 3 | [`03_taller_python_parte2_control_funciones.ipynb`](notebooks/03_taller_python_parte2_control_funciones.ipynb) | Taller guiado | **Python II — control de flujo y funciones.** Condicionales, ciclos `while`/`for`, `range`, comprensiones de listas/conjuntos/diccionarios, funciones, `lambda`, `map` y `filter`. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/03_taller_python_parte2_control_funciones.ipynb) |
| 4 | [`04_taller_python_parte3_archivos.ipynb`](notebooks/04_taller_python_parte3_archivos.ipynb) | Taller guiado | **Python III — carga de archivos.** Formatos de archivo, conexión de Colab con Google Drive, lectura/escritura de texto, JSON (Game of Thrones, restaurantes), CSV y pickle. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/04_taller_python_parte3_archivos.ipynb) |
| 5 | [`05_taller_numpy.ipynb`](notebooks/05_taller_numpy.ipynb) | Taller guiado | **NumPy — computación numérica.** Creación y atributos de `ndarray`, números aleatorios, indexado, operaciones, transformaciones, combinación, separación e iteración sobre arreglos. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/05_taller_numpy.ipynb) |
| 6 | [`06_quiz1_fizzbuzz.ipynb`](notebooks/06_quiz1_fizzbuzz.ipynb) | Quiz | **Quiz 1 — FizzBuzz y FizzBuzz extendido.** Implementación del clásico FizzBuzz y de una versión generalizada con reglas configurables. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/06_quiz1_fizzbuzz.ipynb) |
| 7 | [`07_quiz2_numpy_normalizacion.ipynb`](notebooks/07_quiz2_numpy_normalizacion.ipynb) | Quiz | **Quiz 2 — normalización y matriz diagonal.** Normalización de arreglos y construcción de matrices diagonales con operaciones de NumPy. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/07_quiz2_numpy_normalizacion.ipynb) |
| 8 | [`08_tarea1_pedidos_materiales_costos.ipynb`](notebooks/08_tarea1_pedidos_materiales_costos.ipynb) | Tarea | **Tarea 1 — conteo de pedidos, materiales y costos.** Caso de un pequeño negocio en crecimiento: conteo de pedidos por ID de producto, cálculo del material requerido y de los costos totales con operaciones vectorizadas de NumPy. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m1u1-python-numpy/blob/main/notebooks/08_tarea1_pedidos_materiales_costos.ipynb) |

## Conclusiones

- Se consolidó la base de Python necesaria para todo el diplomado: estructuras de datos, funciones y E/S de archivos.
- NumPy permite expresar cálculos de negocio (pedidos × materiales × costos) como productos y sumas de arreglos, más cortos y rápidos que los ciclos explícitos.
- Colab + Google Drive resultó ser el entorno de trabajo estándar del programa.

## Documentación

| Documento | Markdown | PDF |
|---|---|---|
| Informe técnico (resultados, figuras y conclusiones) | [INFORME.md](docs/INFORME.md) | [INFORME.pdf](docs/INFORME.pdf) |
| Manual técnico (instalación, ejecución, datos, solución de problemas) | [MANUAL_TECNICO.md](docs/MANUAL_TECNICO.md) | [MANUAL_TECNICO.pdf](docs/MANUAL_TECNICO.pdf) |

## Ejecución rápida

**En Google Colab:** usa el botón *Abrir en Colab* de cada notebook en la tabla de contenido.

**En local:**

```bash
git clone https://github.com/LCastillo9806/mlds-m1u1-python-numpy.git
cd mlds-m1u1-python-numpy
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

## Datos

| Conjunto | Fuente |
|---|---|
| ejemplo.txt, shakespeare.txt, game_of_thrones.json, restaurantes.json, user-data.csv | Archivos de ejemplo del curso (se descargan dentro del notebook o se suben a Colab). |

## Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.

## Parte del diplomado

Índice general: [diplomado-ml-datascience-unal](https://github.com/LCastillo9806/diplomado-ml-datascience-unal). Otros repositorios del mismo módulo:

- [mlds-m1u2-pandas-analisis-datos](https://github.com/LCastillo9806/mlds-m1u2-pandas-analisis-datos) — Análisis y preparación de datos con Pandas
- [mlds-m1u3-estadistica-inferencial-modelado](https://github.com/LCastillo9806/mlds-m1u3-estadistica-inferencial-modelado) — Estadística inferencial y modelado estadístico con Python
- [mlds-m1u4-visualizacion-matplotlib-seaborn](https://github.com/LCastillo9806/mlds-m1u4-visualizacion-matplotlib-seaborn) — Visualización de datos con Matplotlib y Seaborn
- [mlds-m1u5-visualizacion-geoespacial-plotly](https://github.com/LCastillo9806/mlds-m1u5-visualizacion-geoespacial-plotly) — Visualización interactiva y geoespacial: Plotly, GeoPandas y Folium
- [analisis-espacial-salivazo-cana](https://github.com/LCastillo9806/analisis-espacial-salivazo-cana) — Análisis espacial y exploratorio del salivazo (*Aeneolamia varia*) en caña de azúcar

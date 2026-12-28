# Informe técnico — Fundamentos de Python y NumPy para análisis de datos

| Campo | Detalle |
|---|---|
| Autor | Luis Alberto Castillo Sanabria |
| Programa | Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia |
| Módulo | Módulo 1 · Introducción al análisis y visualización de datos con Python |
| Unidad | Unidad 1 · Python y NumPy para análisis de datos |
| Periodo | 2023 |
| Repositorio | https://github.com/LCastillo9806/mlds-m1u1-python-numpy |

## 1. Resumen

Primera unidad del diplomado: construye la base de programación en Python que se usa en el resto del programa. Recorre tipos de datos, colecciones, control de flujo, funciones, lectura de archivos (texto, JSON, CSV, pickle) y el manejo de arreglos multidimensionales con NumPy, cerrando con una tarea aplicada de cálculo de pedidos, materiales y costos resuelta con operaciones vectorizadas.

## 2. Objetivos

- Dominar la sintaxis de Python y sus estructuras de datos nativas.
- Leer y escribir datos en formatos de texto, JSON, CSV y pickle.
- Crear, indexar, transformar y combinar arreglos `ndarray` con NumPy.
- Resolver problemas aplicados con operaciones vectorizadas en lugar de ciclos.

## 3. Metodología

El trabajo se desarrolló en notebooks de Jupyter ejecutados en Google Colab, siguiendo el flujo de la figura. Cada notebook combina explicación conceptual, código y salidas (tablas y gráficas), de modo que el análisis es reproducible.

![Figura 1](../figuras/00_flujo.png)

*Figura 1. Flujo de trabajo de la unidad (diagrama elaborado para este informe).*

Herramientas principales: `numpy`, `matplotlib`.

## 4. Desarrollo y resultados

### 4.1 Introducción a Jupyter Notebooks y Google Colab

**Tipo:** Notebook · **Notebook:** [`01_introduccion_jupyter_notebooks.ipynb`](../notebooks/01_introduccion_jupyter_notebooks.ipynb)

Celdas de texto (Markdown, LaTeX, HTML) y de código, autocompletado, instalación de librerías y carga de archivos locales o desde Google Drive.

### 4.2 Python I — variables, tipos y colecciones

**Tipo:** Taller guiado · **Notebook:** [`02_taller_python_parte1_tipos_colecciones.ipynb`](../notebooks/02_taller_python_parte1_tipos_colecciones.ipynb)

Comentarios, entrada/salida, cadenas, operadores numéricos y lógicos, listas, tuplas, conjuntos y diccionarios.

### 4.3 Python II — control de flujo y funciones

**Tipo:** Taller guiado · **Notebook:** [`03_taller_python_parte2_control_funciones.ipynb`](../notebooks/03_taller_python_parte2_control_funciones.ipynb)

Condicionales, ciclos `while`/`for`, `range`, comprensiones de listas/conjuntos/diccionarios, funciones, `lambda`, `map` y `filter`.

### 4.4 Python III — carga de archivos

**Tipo:** Taller guiado · **Notebook:** [`04_taller_python_parte3_archivos.ipynb`](../notebooks/04_taller_python_parte3_archivos.ipynb)

Formatos de archivo, conexión de Colab con Google Drive, lectura/escritura de texto, JSON (Game of Thrones, restaurantes), CSV y pickle.

### 4.5 NumPy — computación numérica

**Tipo:** Taller guiado · **Notebook:** [`05_taller_numpy.ipynb`](../notebooks/05_taller_numpy.ipynb)

Creación y atributos de `ndarray`, números aleatorios, indexado, operaciones, transformaciones, combinación, separación e iteración sobre arreglos.

### 4.6 Quiz 1 — FizzBuzz y FizzBuzz extendido

**Tipo:** Quiz · **Notebook:** [`06_quiz1_fizzbuzz.ipynb`](../notebooks/06_quiz1_fizzbuzz.ipynb)

Implementación del clásico FizzBuzz y de una versión generalizada con reglas configurables.

### 4.7 Quiz 2 — normalización y matriz diagonal

**Tipo:** Quiz · **Notebook:** [`07_quiz2_numpy_normalizacion.ipynb`](../notebooks/07_quiz2_numpy_normalizacion.ipynb)

Normalización de arreglos y construcción de matrices diagonales con operaciones de NumPy.

### 4.8 Tarea 1 — conteo de pedidos, materiales y costos

**Tipo:** Tarea · **Notebook:** [`08_tarea1_pedidos_materiales_costos.ipynb`](../notebooks/08_tarea1_pedidos_materiales_costos.ipynb)

Caso de un pequeño negocio en crecimiento: conteo de pedidos por ID de producto, cálculo del material requerido y de los costos totales con operaciones vectorizadas de NumPy.

## 5. Conclusiones

1. Se consolidó la base de Python necesaria para todo el diplomado: estructuras de datos, funciones y E/S de archivos.
2. NumPy permite expresar cálculos de negocio (pedidos × materiales × costos) como productos y sumas de arreglos, más cortos y rápidos que los ciclos explícitos.
3. Colab + Google Drive resultó ser el entorno de trabajo estándar del programa.

## 6. Datos

| Conjunto | Fuente |
|---|---|
| ejemplo.txt, shakespeare.txt, game_of_thrones.json, restaurantes.json, user-data.csv | Archivos de ejemplo del curso (se descargan dentro del notebook o se suben a Colab). |

## 7. Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.

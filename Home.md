# Práctica 1 — Comparación de Algoritmos de Ordenamiento (ST0245)

  Proyecto de la asignatura **Estructuras de Datos (ST0245)** en el que se comparan
  experimentalmente los tiempos de ejecución de tres algoritmos de ordenamiento sobre
  un dataset de 100,000 palabras aleatorias en inglés.

  ---

  ## Objetivo

  Medir y comparar el rendimiento de **QuickSort**, **HeapSort** y **AVL Tree (Inorder)**
  ordenando el mismo conjunto de datos generado aleatoriamente, e interpretar los
  resultados en función de la complejidad teórica de cada algoritmo.

  ---

  ## Algoritmos evaluados

  | Algoritmo | Archivo | Estado |
  |-----------|---------|--------|
  | Quick Sort | `src/quick_sort.cpp` | Pendiente |
  | Heap Sort | `src/heap_sort.cpp` | Pendiente |
  | AVL Inorder | `src/avl_inorder.cpp` | Pendiente |

  ---

  ## Arquitectura general

  El proyecto se divide en dos responsabilidades:

  - **Generador de dataset** (`src/dataset/`): lee `data/words_alpha.txt`,
    baraja las palabras con Fisher-Yates (`std::shuffle` + `std::mt19937_64` +
    `std::seed_seq` de 256 bits de entropía) y guarda 100,000 palabras aleatorias
    en `data/dataset.txt`.

  - **Orquestador** (`src/main.cpp`): invoca el generador, ejecuta cada algoritmo
    de ordenamiento y mide su tiempo con `std::chrono::high_resolution_clock`.

  ---

  ## Recursos

  - [Diagrama de flujo](docs/flowchart.md)
  - [Bugs conocidos](BUGS.md)
  - [README](README.md)


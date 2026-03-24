# Diagrama de flujo — Práctica 1 EDA

```mermaid
flowchart TD
    A((Inicio)) --> B["create_random_dataset()"]

    B --> C["Abrir data/words_alpha.txt\n(UTF-8, convertido de UTF-16 LE — BUG-001 corregido)"]
    C --> C1{Archivo abierto?}
    C1 -- No --> ERR1["Error: no se pudo abrir\nRetornar vacío"]
    C1 -- Sí --> D["Leer líneas en vector\nstd::getline → file_vector"]

    D --> E["Barajar con Fisher-Yates\nstd::shuffle + mt19937_64\nseed_seq con 8 valores de random_device"]

    E --> VAL{"size >= 100 000?"}
    VAL -- No --> ERR2["Error: palabras insuficientes\nRetornar vacío"]
    VAL -- Sí --> F["new_file_vector = primeros 100 000 elementos"]

    F --> G["Abrir data/dataset.txt"]
    G --> G1{Archivo abierto?}
    G1 -- No --> ERR3["Error: no se pudo abrir\nRetornar vacío"]
    G1 -- Sí --> H["Escribir 100 000 palabras\nen data/dataset.txt"]

    H --> MAIN["main.cpp\ndataset = new_file_vector"]

    MAIN --> QS_COPY["qs_data = dataset (copia)"]
    MAIN --> HS_COPY["hs_data = dataset (copia)"]
    MAIN --> RBT_INIT["Red-Black Tree\nusa dataset original"]

    %% QuickSort
    QS_COPY --> T1_START["chrono::now() — inicio QS"]
    T1_START --> QS["quick_sort(qs_data, 0, n-1)"]
    QS --> MT["mediana_tres(arr, low, high)\nOrdena arr[low], arr[mid], arr[high]\nDeja mediana en arr[high] como pivote"]
    MT --> PART["particionar(arr, low, high)\nEsquema Lomuto\nRetorna índice final del pivote"]
    PART --> QS_REC["Llamadas recursivas\nquick_sort(low, pi-1)\nquick_sort(pi+1, high)"]
    QS_REC --> T1_END["chrono::now() — fin QS"]
    T1_END --> QS_MEM["estimate_memory_mb_quick\nsizeof vector + capacity de cada string"]

    %% HeapSort
    HS_COPY --> T2_START["chrono::now() — inicio HS"]
    T2_START --> HS_BUILD["build_max_heap — O(n)\nRecorre nodos no-hoja de n/2-1 a 0"]
    HS_BUILD --> HS_HEAPIFY["heapify(arr, n, i) — O(log n)\nRepara subárbol: compara con hijos 2i+1 y 2i+2"]
    HS_HEAPIFY --> HS_SORT["heap_sort — O(n log n)\nExtrae máximo n veces: swap(arr[0], arr[i])"]
    HS_SORT --> T2_END["chrono::now() — fin HS"]
    T2_END --> HS_MEM["estimate_memory_mb\nsizeof string + capacity por elemento\n(BUG-002 corregido: retorna double)"]

    %% Red-Black Tree
    RBT_INIT --> RBT_ROOT["root = nil, nil es negro"]
    RBT_ROOT --> T3_START["chrono::now() — inicio RBT"]
    T3_START --> RBT_INS["insert(key) por cada palabra\nInserción BST estándar"]
    RBT_INS --> RBT_FIX["insert_fixup\nRecolorear y rotar para mantener\nlas propiedades del RBT"]
    RBT_FIX --> RBT_IN["inorder() — O(n)\nRecorrido en orden → resultado ordenado"]
    RBT_IN --> T3_END["chrono::now() — fin RBT"]
    T3_END --> RBT_MEM["estimate_memory_mb\nsizeof(RBNode) × n nodos"]

    %% Resultados
    QS_MEM  --> RES
    HS_MEM  --> RES
    RBT_MEM --> RES

    RES["Imprimir tiempos (ms) y memoria (MB)\nde los tres algoritmos"]
    RES --> VER["Verificación: primeras 10 palabras\nde cada resultado ordenado"]
    VER --> ANAL["Análisis comparativo\nQuickSort: mejor localidad de caché\nHeapSort: O(n log n) garantizado, más cache misses\nRBT: más memoria (3 punteros + color por nodo)"]
    ANAL --> Z((Fin))
```

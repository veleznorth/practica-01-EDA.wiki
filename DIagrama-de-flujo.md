```mermaid
flowchart TD
    A((Inicio)) --> B["Crear dataset.txt"]

    B --> C["Abrir words_alpha.txt"]
    C --> C1{Archivo abierto?}
    C1 -- No --> ERR1["Error: no se pudo abrir\nRetornar vacío"]
    C1 -- Sí --> D["Leer líneas en vector\nstd::getline"]

    D -. "⚠ BUG-001: archivo en UTF-16 LE\ncausa lectura corrupta — ver BUGS.md" .-> D

    D --> VAL{"size >= 100 000?"}
    VAL -- No --> ERR2["Error: palabras insuficientes\nRetornar vacío"]
    VAL -- Sí --> E["Barajar con Fisher-Yates\nstd::shuffle + mt19937_64\nseed_seq 256 bits"]

    E --> F["Seleccionar primeros 100 000 elementos"]
    F --> G["Abrir data/dataset.txt"]
    G --> G1{Archivo abierto?}
    G1 -- No --> ERR3["Error: no se pudo guardar\nRetornar vacío"]
    G1 -- Sí --> H["Escribir 100 000 palabras\nen dataset.txt"]

    H --> MAIN["main.cpp"]

    MAIN --> T1["Medir QuickSort\nstd::chrono"]
    MAIN --> T2["Medir HeapSort\nstd::chrono"]
    MAIN --> T3["Medir AVL\nstd::chrono"]

    T1 -. pendiente .-> QS["quick_sort.cpp\nQuick Sort"]
    T3 -. pendiente .-> AV["avl_inorder.cpp\nAVL Inorder"]

    T2 --> HS1["readDataset()\nCargar dataset.txt en vector"]
    HS1 --> HS1D{Archivo\nabierto?}
    HS1D -- No --> HS_ERR["Error: dataset\nno encontrado"]
    HS1D -- Sí --> HS2["Copiar dataset\nen vector de trabajo"]
    HS2 --> HS3["buildMaxHeap()\nrecorrer nodos no-hoja — O(n)"]
    HS3 --> HS4["heapify()\nreparar subárbol raíz i — O(log n)"]
    HS4 --> HS5["heapSort()\nextraer máximo n veces — O(n log n)"]
    HS5 --> HS6["std::chrono\nmedir tiempo de ejecución"]
    HS6 --> HS7["Estimar memoria\nsizeof(string) × n — O(1) auxiliar"]
    HS7 --> HS8["runHeapSort()\nimprimir reporte en consola"]
    HS8 --> HS_OUT["heap_sort.cpp\n✓ listo"]

    T1 --> RES["Imprimir resultados\ncout: X ms por algoritmo"]
    HS_OUT --> RES
    T3 --> RES

    RES --> Z((Fin))
```

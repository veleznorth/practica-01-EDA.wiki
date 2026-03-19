flowchart TD
    subgraph PREP["Preparación del dataset"]
        A((Inicio)) --> B["Crear dataset.txt"]
        B --> C["Leer words_alpha.txt"]
        C --> D["Randomizar words_alpha.txt"]
        D --> E["Guardar contenido aleatorio en dataset.txt"]
    end

    subgraph MAIN["Ejecución principal"]
        F["main.cpp"]
    end

    subgraph IMP["Implementaciones"]
        direction LR
        G["quick_sort.cpp - Quick Sort Implementation"]
        H["heap_sort.cpp - Heap Sort Implementation"]
        I["avl_inorder.cpp - AVL with Inorder Traversal"]
    end

    E --> F
    F --> G
    F --> H
    F --> I
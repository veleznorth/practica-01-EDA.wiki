```mermaid
flowchart TD
    A((Inicio)) --> B["Crear dataset.txt"]
    B --> C["Leer words_alpha.txt"]
    C --> D["Randomizar words_alpha.txt"]
    D --> E["Guardar contenido aleatorio en dataset.txt"]
    E --> F["main.cpp"]

    J["Implementaciones"]
    G["quick_sort.cpp - Quick Sort Implementation"]
    H["heap_sort.cpp - Heap Sort Implementation"]
    I["avl_inorder.cpp - AVL with Inorder Traversal"]

    F --> J
    J --> G
    J --> H
    J --> I
```
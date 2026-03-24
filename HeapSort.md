# HeapSort — Implementación

Módulo encargado de ordenar alfabéticamente un dataset de 100,000
palabras usando un Binary Max-Heap implementado sobre
`std::vector<std::string>`.

---

## Archivos

| Archivo           | Descripción                        |
|-------------------|------------------------------------|
| `src/heap_sort.h` | Declaraciones públicas del módulo  |
| `src/heap_sort.cpp` | Implementación completa           |

---

## Funciones

### `heapify(arr, n, i)`
Repara el subárbol con raíz en el índice `i` para que cumpla
la propiedad de Max-Heap: el padre siempre es mayor o igual
que sus hijos. Si el mayor no es la raíz, intercambia y
desciende recursivamente.

- **Parámetros:** `arr` — vector activo, `n` — tamaño del heap,
  `i` — índice de la raíz del subárbol
- **Complejidad:** O(log n)

---

### `build_max_heap(arr)`
Convierte el vector desordenado en un Max-Heap válido.
Recorre desde el último nodo no-hoja (`n/2 - 1`) hasta la raíz,
aplicando `heapify()` en cada posición.

- **Complejidad:** O(n)

---

### `heap_sort(arr)`
Ordena el vector in-place de menor a mayor (A → Z).

**Algoritmo:**
1. Llamar `build_max_heap()` — el mayor queda en `arr[0]`
2. Intercambiar `arr[0]` con el último elemento no ordenado
3. Reducir el heap en 1 y restaurar con `heapify()`
4. Repetir hasta que el heap tenga tamaño 1

- **Complejidad temporal:** O(n log n) — mejor, promedio y peor caso
- **Complejidad espacial:** O(1) — in-place, sin copias extra

---

### `estimate_memory_mb(arr)`
Estima la memoria ocupada por el vector en megabytes.
HeapSort no usa estructuras auxiliares, por lo que la memoria
es únicamente la del vector de palabras.
```
Memoria ≈ Σ (sizeof(string) + word.capacity()) para cada palabra
```

- **Complejidad espacial auxiliar:** O(1)

---

## Integración con main.cpp
```cpp
// main.cpp crea una copia para no modificar el dataset original
std::vector<std::string> heap_dataset = dataset;

auto inicio_heap = std::chrono::high_resolution_clock::now();
heap_sort(heap_dataset);
auto fin_heap = std::chrono::high_resolution_clock::now();

auto tiempo_heap = std::chrono::duration_cast
    <std::chrono::milliseconds>(fin_heap - inicio_heap).count();

std::cout << "HeapSort : " << tiempo_heap << " ms" << std::endl;
std::cout << "HeapSort : " << estimate_memory_mb(heap_dataset)
          << " MB estimados" << std::endl;
```

---

## Análisis comparativo

| Característica       | HeapSort       | QuickSort      | RBT Inorder    |
|----------------------|----------------|----------------|----------------|
| Mejor caso           | O(n log n)     | O(n log n)     | O(n log n)     |
| Caso promedio        | O(n log n)     | O(n log n)     | O(n log n)     |
| Peor caso            | O(n log n)    | O(n²)          | O(n log n)     |
| Espacio auxiliar     | O(1)          | O(log n)       | O(n)           |
| Estructura usada     | Max-Heap       | Vector         | Árbol RBT      |
| In-place             | Sí            | Sí             | No             |

**Ventaja principal de HeapSort:** garantiza O(n log n) en todos
los casos y no necesita memoria adicional, a diferencia del árbol
RBT que requiere O(n) extra para los nodos.

---

## Bugs relacionados

| ID      | Descripción                                           | Estado    |
|---------|-------------------------------------------------------|-----------|
| BUG-002 | `estimate_memory_mb` declarada `void` en `heap_sort.h`| Cerrado  |

Ver [Bugs conocidos](Bugs-conocidos) para el detalle completo.

---

## Commits

| Commit | Descripción |
|--------|-------------|
| 1) `feat: add heap_sort skeleton` | Estructura base de archivos |
| 2) `feat: add heapify and build_max_heap` | Construcción del Max-Heap O(n) |
| 3) `feat: add heap_sort` | Algoritmo completo O(n log n) |
| 4) `feat: add estimate_memory_mb` | Estimación de memoria O(1) |
| 5) `feat: integrate heap_sort into main` | Conexión con el orquestador |
| 6) `fix: correct return type of estimate_memory_mb` | Corrección BUG-002 |
```



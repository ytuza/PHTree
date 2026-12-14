# PHTree

Prototipo en C++ de un PH-tree, un índice multidimensional que organiza los puntos por los prefijos de bits de sus coordenadas. El código incluye inserción, búsqueda exacta y una exploración de consultas de vecinos.

## Ejemplo de inserción y búsqueda

Guarda este ejemplo como `ejemplo.cpp` junto a [phtree.h](PHTree/phtree.h). Cada fila representa una coordenada y cada columna un nivel de bits.

```cpp
#include <iostream>
#include "phtree.h"

int main() {
    m_bool first{{0, 0}, {0, 0}};
    m_bool second{{0, 1}, {0, 0}};
    PHtree tree(2, first);

    std::cout << std::boolalpha << tree.insert(&second) << '\n';

    PHtree* node = nullptr;
    m_bool key = tree.fxc(&second);
    std::cout << tree.find(&key, &node) << '\n';
}
```

Desde esa carpeta, con GCC en Linux, ejecuta:

```bash
g++ -std=c++11 ejemplo.cpp -o ejemplo
./ejemplo
```

La inserción y la búsqueda imprimen `true` en líneas separadas.

## Código y proyecto original

[PHTree.sln](PHTree.sln) abre el proyecto original en Visual Studio. [main.cpp](PHTree/main.cpp) genera datos aleatorios y llama a `knn`. En una prueba con GCC en Linux, ese programa se detuvo durante la carga de datos. El ejemplo pequeño de arriba comprueba la inserción y la búsqueda exacta.

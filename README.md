# Practica: Recorridos de Arboles Binarios - UTA

**Universidad Tecnica de Ambato** **Carrera:** Ingenieria de Software  
**Asignatura:** Estructura de Datos  
**Curso:** Tercero B  
**Estudiante:** Cristian Sivinta  

---

## 1. Descripcion General del Proyecto

El presente repositorio contiene el desarrollo integro de la practica sobre **Arboles Binarios de Busqueda (BST)**. El objetivo principal de este proyecto es implementar, analizar y optimizar los algoritmos fundamentales de recorrido de estructuras de datos no lineales. 

El proyecto fue codificado paralelamente en los lenguajes **C++** y **Java**, asegurando la comprension de la gestion de memoria, la recursividad y el uso de estructuras de datos dinamicas abstractas como las Colas (Queues).

---

## 2. Marco Teorico y Logica de Recorridos

Para la resolucion de la practica, se implementaron dos enfoques principales de recorrido de grafos y arboles:

1. **Busqueda en Profundidad (DFS - Depth First Search):** Se basa en la recursividad para llegar a las hojas del arbol antes de retroceder.
   * **Preorden (Raiz -> Izquierda -> Derecha):** Util para clonar arboles o imprimir jerarquias estructuradas.
   * **Inorden (Izquierda -> Raiz -> Derecha):** En un BST, este recorrido devuelve los elementos ordenados ascendentemente.
   * **Postorden (Izquierda -> Derecha -> Raiz):** Fundamental para eliminar arboles de la memoria, ya que procesa a los hijos antes que a los padres.
2. **Busqueda en Anchura (BFS - Breadth First Search):** * Recorre el arbol nivel por nivel, de izquierda a derecha. Requiere el uso de una estructura de datos tipo Cola (FIFO - First In, First Out) para encolar los nodos descubiertos.

---

## 3. Resolucion de Ejercicios Practicos

A continuacion, se documenta la solucion tecnica aplicada a cada uno de los 5 ejercicios planteados en la guia academica:

### Ejercicio 1: Recorridos Base y Prueba de Escritorio
Se construyo en memoria el arbol base propuesto (Raiz: 10). Se programaron las funciones para verificar que los resultados computacionales coincidieran con los calculos manuales:
* **Preorden:** 10 5 2 7 15 12 20
* **Inorden:** 2 5 7 10 12 15 20
* **Postorden:** 2 7 5 12 20 15 10
* **BFS:** 10 5 15 2 7 12 20

### Ejercicio 2: Expansion de la Estructura Dinamica
Se simulo el crecimiento de la estructura insertando 4 nuevos nodos (1, 3, 18, 25). La solucion implico el rastreo manual de punteros para ubicarlos correctamente como hijos de los nodos hoja existentes, validando que los recorridos se actualizaran dinamicamente sin alterar la logica de las funciones base.

### Ejercicio 3: Metrica - Conteo Total de Nodos
Se desarrollo la funcion recursiva `countNodes`. La logica aplicada establece un caso base (`if nodo == null return 0`) y un caso recursivo que retorna `1` (representando el nodo actual) mas la suma de los nodos de su subarbol izquierdo y su subarbol derecho.

### Ejercicio 4: Metrica - Identificacion de Hojas
Se desarrollo la funcion recursiva `countLeaves`. A diferencia del conteo total, esta funcion evalua si el nodo actual carece de hijos (`izquierda == null && derecha == null`). Solo en ese caso retorna `1`, filtrando exitosamente los nodos internos y sumando unicamente las terminaciones del arbol.

### Ejercicio 5: Aplicacion a un Sistema Web (Caso Real)
Se modelo la arquitectura de modulos de un sistema de software utilizando una estructura `NodoString`. El arbol jerarquiza un "Sistema Web" en submoldulos como "Usuarios" e "Inventario". La solucion analitica es la siguiente:
* **Mostrar Menu Principal:** Se debe usar **Preorden**, ya que permite listar la categoria padre inmediatamente seguida de sus subcategorias correspondientes, simulando una interfaz de lista desplegable.
* **Procesar Modulos Internos:** Se debe usar **Postorden**, garantizando que las dependencias inferiores (ej. Registrar, Buscar) se inicialicen en memoria antes de intentar cargar el modulo general (Usuarios).
* **Mostrar Modulos por Nivel:** Se debe usar **BFS**, ideal para renderizar mapas de sitio progresivos donde el usuario ve primero la estructura macro y luego los detalles.

---

## 4. Optimizaciones Tecnicas y Buenas Practicas

Durante el desarrollo, se identificaron y corrigieron vulnerabilidades de recursos, llevando el codigo a un estandar profesional:

* **Gestion de Memoria Dinamica (C++):** Se detecto que la creacion de arboles con `new` generaba fugas de memoria (Memory Leaks). Para solucionarlo, se implemento la funcion `liberarArbol()`, la cual emplea un recorrido Postorden para ejecutar la directiva `delete` de manera segura desde las hojas hasta la raiz.
* **Cierre de Flujos (Java):** Se soluciono la advertencia de fuga de recursos (*Resource Leak*) detectada por el compilador, agregando el cierre explicito del flujo de entrada estandar (`scanner.close()`) al finalizar el ciclo de vida del programa.

---

## 5. Instrucciones de Compilacion y Ejecucion

Los archivos fuente se encuentran en la raiz del repositorio. Para ejecutar el proyecto, siga estos pasos desde la terminal de comandos:

### Entorno C++
```bash
# Compilacion
g++ main.cpp -o recorridos
# Ejecucion (Windows)
.\recorridos.exe
# Ejecucion (Linux/Mac)
./recorridos

```
### Entorno JAVA
```bash
# Compilacion
javac Main.java
# Ejecucion
java Main

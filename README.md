# 🧮 Algorithms in Java

[![Java](https://img.shields.io/badge/Java-17+-red)](https://www.oracle.com/java/)
[![Maven](https://img.shields.io/badge/Maven-3.8+-blue)](https://maven.apache.org/)
[![JUnit](https://img.shields.io/badge/JUnit-5-green)](https://junit.org/junit5/)
[![License](https://img.shields.io/badge/License-Apache%202.0-yellow.svg)](https://opensource.org/licenses/Apache-2.0)

Implementações de algoritmos clássicos e estruturas de dados em Java com análise de complexidade, testes unitários e documentação detalhada.

---

## 📚 Categorias de Algoritmos

### 1. 🔄 Sorting (Ordenação)
- [x] **QuickSort** - O(n log n) médio, O(n²) pior caso
- [x] **MergeSort** - O(n log n) garantido, estável
- [x] **HeapSort** - O(n log n), in-place

### 2. 🔍 Searching (Busca)
- [x] **Binary Search** - O(log n)
- [x] **Jump Search** - O(√n)

### 3. 🌐 Graph Algorithms
- [x] **Dijkstra** - Menor caminho: O((V+E) log V)
- [x] **BFS (Breadth-First Search)** - O(V + E)
- [x] **DFS (Depth-First Search)** - O(V + E)

### 4. 💡 Dynamic Programming
- [x] **0/1 Knapsack** - O(n * W)
- [x] **Longest Common Subsequence (LCS)** - O(m * n)

### 5. 📝 String Algorithms
- [x] **KMP (Knuth-Morris-Pratt)** - O(n + m)
- [x] **Rabin-Karp** - O(n + m) médio

### 6. 🌳 Tree Algorithms
- [x] **Binary Search Tree (BST)** - O(log n) médio
- [x] **AVL Tree** (self-balancing) - O(log n) garantido

### 7. #️⃣ Hashing
- [x] **Custom HashMap** - O(1) médio

### 8. 🔄 Backtracking
- [x] **N-Queens Problem** - O(N!)
- [x] **Sudoku Solver** - O(9^m) onde m = células vazias

### 9. 🎯 Greedy Algorithms
- [x] **Huffman Coding** - O(n log n)
- [x] **Activity Selection** - O(n log n)

### 10. 💾 Cache Algorithms
- [x] **LRU Cache** - O(1) get/put
- [x] **LFU Cache** - O(1) get/put

---

## 📊 Tabela de Complexidade

| Algoritmo | Tempo Médio | Tempo Pior | Espaço | In-Place | Estável |
|-----------|-------------|------------|--------|----------|---------|
| **QuickSort** | O(n log n) | O(n²) | O(log n) | ✅ | ❌ |
| **MergeSort** | O(n log n) | O(n log n) | O(n) | ❌ | ✅ |
| **HeapSort** | O(n log n) | O(n log n) | O(1) | ✅ | ❌ |
| **Binary Search** | O(log n) | O(log n) | O(1) | N/A | N/A |
| **Jump Search** | O(√n) | O(√n) | O(1) | N/A | N/A |
| **Dijkstra** | O((V+E) log V) | O((V+E) log V) | O(V) | N/A | N/A |
| **BFS** | O(V + E) | O(V + E) | O(V) | N/A | N/A |
| **DFS** | O(V + E) | O(V + E) | O(V) | N/A | N/A |
| **Knapsack** | O(n * W) | O(n * W) | O(n * W) | N/A | N/A |
| **LCS** | O(m * n) | O(m * n) | O(m * n) | N/A | N/A |
| **KMP** | O(n + m) | O(n + m) | O(m) | N/A | N/A |
| **Rabin-Karp** | O(n + m) | O(n * m) | O(1) | N/A | N/A |
| **LRU Cache** | O(1) | O(1) | O(capacity) | N/A | N/A |

---

## 🚀 Como Usar

### Pré-requisitos
- Java 17 ou superior
- Maven 3.8+

### Build do Projeto

```bash
# Clone o repositório
git clone https://github.com/tharsis-soares/algorithms-java.git
cd algorithms-java

# Compile o projeto
mvn clean compile

# Execute os testes
mvn test

# Gere o JAR
mvn package
```

---

## 💻 Exemplos de Uso

### QuickSort

```java
import com.tharsis.algorithms.sorting.QuickSort;

public class Example {
    public static void main(String[] args) {
        QuickSort sorter = new QuickSort();
        int[] arr = {64, 34, 25, 12, 22, 11, 90};
        
        sorter.sort(arr);
        
        // Resultado: [11, 12, 22, 25, 34, 64, 90]
        System.out.println(Arrays.toString(arr));
    }
}
```

### Binary Search

```java
import com.tharsis.algorithms.searching.BinarySearch;

BinarySearch search = new BinarySearch();
int[] sortedArray = {1, 3, 5, 7, 9, 11, 13, 15};

int index = search.searchIterative(sortedArray, 7);
System.out.println("Elemento encontrado no índice: " + index); // 3
```

### Dijkstra (Menor Caminho)

```java
import com.tharsis.algorithms.graph.Dijkstra;
import java.util.*;

Dijkstra dijkstra = new Dijkstra();

// Grafo: lista de adjacência [vértice destino, peso]
List<List<int[]>> graph = new ArrayList<>();
for (int i = 0; i < 5; i++) {
    graph.add(new ArrayList<>());
}

graph.get(0).add(new int[]{1, 4});
graph.get(0).add(new int[]{2, 1});
graph.get(1).add(new int[]{3, 1});
graph.get(2).add(new int[]{1, 2});
graph.get(2).add(new int[]{3, 5});

int[] distances = dijkstra.findShortestPath(graph, 0);
dijkstra.printSolution(distances, 0);
```

### LRU Cache

```java
import com.tharsis.algorithms.cache.LRUCache;

LRUCache cache = new LRUCache(2); // Capacidade 2

cache.put(1, 1);
cache.put(2, 2);
cache.get(1);       // retorna 1
cache.put(3, 3);    // remove key 2
cache.get(2);       // retorna -1 (não encontrado)
cache.put(4, 4);    // remove key 1
cache.get(1);       // retorna -1
cache.get(3);       // retorna 3
cache.get(4);       // retorna 4
```

### Knapsack (0/1)

```java
import com.tharsis.algorithms.dynamic.Knapsack;

Knapsack knapsack = new Knapsack();

int[] weights = {10, 20, 30};
int[] values = {60, 100, 120};
int capacity = 50;

int maxValue = knapsack.solveDP(weights, values, capacity);
System.out.println("Valor máximo: " + maxValue); // 220
```

---

## 🧪 Testes

Todos os algoritmos possuem testes unitários completos usando JUnit 5.

```bash
# Executar todos os testes
mvn test

# Executar teste específico
mvn test -Dtest=QuickSortTest

# Executar com cobertura
mvn test jacoco:report
```

### Estrutura de Testes

```
src/test/java/
└── com/tharsis/algorithms/
    ├── sorting/
    │   ├── QuickSortTest.java
    │   ├── MergeSortTest.java
    │   └── HeapSortTest.java
    ├── searching/
    │   ├── BinarySearchTest.java
    │   └── JumpSearchTest.java
    └── ...
```

---

## 📖 Recursos de Aprendizado

Cada classe de algoritmo contém:
- ✅ **Documentação Javadoc** completa
- ✅ **Análise de complexidade** (tempo e espaço)
- ✅ **Comentários explicativos** no código
- ✅ **Casos de uso práticos**
- ✅ **Variações do algoritmo** quando aplicável

---

## 🎯 Objetivos do Projeto

Este projeto foi criado para:

1. **Demonstrar conhecimento profundo** de estruturas de dados e algoritmos
2. **Servir como referência** para entrevistas técnicas
3. **Praticar boas práticas** de código Java
4. **Documentar implementações** de algoritmos clássicos

---

## 🏆 Algoritmos Mais Usados em Entrevistas

| Empresa | Algoritmos Favoritos |
|---------|---------------------|
| **Google** | BFS, DFS, Dynamic Programming, Binary Search |
| **Facebook/Meta** | Graph algorithms, Backtracking, Sliding Window |
| **Amazon** | Sorting, Searching, Tree algorithms, LRU Cache |
| **Microsoft** | Dynamic Programming, Graph, String matching |
| **Apple** | Tree algorithms, Binary Search, Greedy |

---

## 📚 Referências

- **Introduction to Algorithms** (CLRS) - Thomas H. Cormen et al.
- **The Algorithm Design Manual** - Steven Skiena
- **LeetCode** - Plataforma de prática
- **GeeksforGeeks** - Tutoriais e explicações

---

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para:
- Reportar bugs
- Sugerir novos algoritmos
- Melhorar documentação
- Adicionar testes

---

## 📝 Licença

Este projeto está sob a licença Apache 2.0. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👤 Autor

**Tharsis Soares**
- GitHub: [@tharsis-soares](https://github.com/tharsis-soares)
- LinkedIn: [linkedin.com/in/tharsis-soares](https://linkedin.com/in/tharsis-soares)
- Email: tharsissoares@hotmail.com

---

## ⭐ Mostre seu Apoio

Se este projeto te ajudou de alguma forma, considere dar uma ⭐ no repositório!

---

**Última atualização:** Janeiro 2026
# algorithms-java

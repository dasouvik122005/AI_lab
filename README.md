# Artificial Intelligence Laboratory (`R23_YCS5101`) — Questions & Answers

**JIS University — End Semester Practical Examination (ODD 2026)**  
**Subject:** Artificial Intelligence Laboratory | **Time:** 2 Hrs | **Max. Marks:** 40  
**Instruction:** Attempt Any TWO Questions

---

## Q.1. Breadth First Search (BFS) and Depth First Search (DFS)

**Question:**  
Write a Python program to implement the Breadth First Search (BFS) and Depth First Search (DFS) algorithms on a graph of at least 7 nodes. Display the order of traversal from a given start node.

**Answer:**  
This program constructs an undirected graph with 7 nodes (`A` through `G`) using an adjacency list and prints both BFS and DFS traversal orders starting from node `'A'`.

### Code

```python
from collections import deque

# Graph representation with 7 nodes (A to G)
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F', 'G'],
    'D': ['B'],
    'E': ['B'],
    'F': ['C'],
    'G': ['C']
}

def bfs(graph, start_node):
    visited = set()
    queue = deque([start_node])
    traversal_order = []

    visited.add(start_node)

    while queue:
        current = queue.popleft()
        traversal_order.append(current)

        for neighbor in graph[current]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return traversal_order

def dfs(graph, start_node, visited=None, traversal_order=None):
    if visited is None:
        visited = set()
    if traversal_order is None:
        traversal_order = []

    visited.add(start_node)
    traversal_order.append(start_node)

    for neighbor in graph[start_node]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited, traversal_order)

    return traversal_order

# Execution
start = 'A'
print(f"Starting Node: {start}")
print("BFS Traversal Order:", " -> ".join(bfs(graph, start)))
print("DFS Traversal Order:", " -> ".join(dfs(graph, start)))
```

### Expected Output

```text
Starting Node: A
BFS Traversal Order: A -> B -> C -> D -> E -> F -> G
DFS Traversal Order: A -> B -> D -> E -> C -> F -> G
```

---

## Q.2. A* Search Algorithm

**Question:**  
Write a Python program to implement the A* search algorithm to find the shortest path between a source and a goal node in a weighted graph. Use suitable heuristic values and display:
- **(a)** The path found from source to goal.
- **(b)** The total cost of the path.
- **(c)** The order in which nodes are expanded.

**Answer:**  
This implementation uses a priority queue (`heapq`) with edge weights $g(n)$ and admissible heuristic values $h(n)$ to compute the shortest path, total cost, and exact node expansion sequence.

### Code

```python
import heapq

# Weighted graph: {node: [(neighbor, cost), ...]}
graph = {
    'A': [('B', 1), ('C', 4)],
    'B': [('C', 2), ('D', 5), ('E', 12)],
    'C': [('D', 2)],
    'D': [('E', 3)],
    'E': []
}

# Heuristic values h(n) estimating distance to goal 'E'
heuristics = {
    'A': 7,
    'B': 6,
    'C': 4,
    'D': 2,
    'E': 0
}

def a_star_search(graph, heuristics, start, goal):
    # Priority queue stores tuples: (f_cost, g_cost, current_node, path)
    open_list = [(heuristics[start], 0, start, [start])]
    visited = set()
    expanded_order = []

    while open_list:
        f_cost, g_cost, current, path = heapq.heappop(open_list)

        if current in visited:
            continue

        visited.add(current)
        expanded_order.append(current)

        # Check if goal is reached
        if current == goal:
            return path, g_cost, expanded_order

        for neighbor, weight in graph[current]:
            if neighbor not in visited:
                new_g = g_cost + weight
                new_f = new_g + heuristics[neighbor]
                heapq.heappush(open_list, (new_f, new_g, neighbor, path + [neighbor]))

    return None, float('inf'), expanded_order

# Execution
source, goal = 'A', 'E'
path, total_cost, expanded = a_star_search(graph, heuristics, source, goal)

print(f"(a) Shortest Path from {source} to {goal}: {' -> '.join(path)}")
print(f"(b) Total Cost of the Path: {total_cost}")
print(f"(c) Order of Node Expansion: {' -> '.join(expanded)}")
```

### Expected Output

```text
(a) Shortest Path from A to E: A -> B -> C -> D -> E
(b) Total Cost of the Path: 8
(c) Order of Node Expansion: A -> B -> C -> D -> E
```

---

## Q.3. K-Nearest Neighbours (KNN) on the Iris Dataset

**Question:**  
Using Python (`scikit-learn`), load the Iris dataset and perform the following:
- **(a)** Split the data into 80% training and 20% testing sets.
- **(b)** Train a K-Nearest Neighbours (KNN) classifier.
- **(c)** Predict the test data and display the accuracy.
- **(d)** Display the confusion matrix.

**Answer:**  
This script uses `scikit-learn` to load the Iris dataset, perform an 80/20 train-test split, train a KNN classifier, and output both accuracy and the confusion matrix.

### Code

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score, confusion_matrix

# Load the Iris dataset
iris = load_iris()
X, y = iris.data, iris.target

# (a) Split data into 80% training and 20% testing sets
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, random_state=42
)

# (b) Train a K-Nearest Neighbours (KNN) classifier (with k=3)
knn = KNeighborsClassifier(n_neighbors=3)
knn.fit(X_train, y_train)

# (c) Predict test data and display accuracy
y_pred = knn.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print(f"Model Accuracy: {accuracy * 100:.2f}%\n")

# (d) Display the confusion matrix
cm = confusion_matrix(y_test, y_pred)
print("Confusion Matrix:")
print(cm)
```

### Expected Output

```text
Model Accuracy: 100.00%

Confusion Matrix:
[[10  0  0]
 [ 0  9  0]
 [ 0  0 11]]
```

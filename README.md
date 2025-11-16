# Parallel Matrix Computation Pipeline Using Taskflow

## 1. Project Title
Parallel Matrix Computation Pipeline Using Taskflow (Tile-Based Matrix Multiplication + Task Graph Execution)

## 2. Introduction
This project demonstrates a modern parallel computing workflow using the Taskflow C++17 library. It implements tile-based (blocked) matrix multiplication and matrix addition inside a task dependency graph. The objective is to combine algorithmic optimization (tiling), concurrency (parallel tile execution), and structured scheduling (Taskflow DAG) to achieve fast, scalable, and correct matrix computations.

The system performs:
1. Task A — Random matrix generation  
2. Task B — Tile-based parallel matrix multiplication  
3. Task C — Tile-based parallel matrix addition  
4. Task D — Numerical verification, sequential baseline, and performance summary  

The method integrates blocked matrix multiplication, parallel C++ execution, and task-graph orchestration.

## 3. Method Overview
Naive matrix multiplication is slow due to poor data locality. Blocked (tiled) GEMM restructures the algorithm to operate on small submatrices that fit into CPU cache. Each tile computes:
C(I, J) += A(I, K) × B(K, J)

Tiles are independent, allowing parallel execution. Taskflow expresses this as a Task Dependency Graph where parallelizable tile tasks are executed using subflows.

## 4. Installation Instructions

Install dependencies:
```bash
sudo apt update
sudo apt install g++ cmake git graphviz
```
Clone this repository:
```bash
git clone <your_repo_url> parallel-taskflow-pipeline
cd parallel-taskflow-pipeline
```

Download Taskflow:
```bash
mkdir -p 
cd deps
git clone https://github.com/taskflow/taskflow.git deps/taskflow
```

Build (g++):
```bash
g++ -std=c++17 main.cpp -I deps/taskflow -pthread -O3 -o taskflow_matrix
```

Or using CMake:
```bash
mkdir build && cd build
cmake ..
cmake --build .
```
## 5. Usage
Default:
```bash
./taskflow_matrix
```

Options: <br>
-n <size>   Matrix dimension <br>
-t <tile>   Tile size <br>
-s <seed>   Random seed <br>
--no-dot    Disable DAG output <br>

Example:
```bash
./taskflow_matrix -n 1024 -t 128 -s 42
```

## 6. Real-World Applications
- HPC dense linear algebra  
- Scientific computing  
- CPU tensor kernels in ML frameworks  
- DAG execution engines  
- Performance-engineered C++ workloads  

## 7. Features
- Taskflow DAG (A → {B, C} → D)
- Tile-based parallel GEMM
- Tile-based parallel matrix addition
- Subflow-based parallelism
- Sequential baseline verification
- Timing and speedup computation
- DOT graph export
- Fully configurable tile & matrix sizes

## 8. Algorithm Explanation
- Blocked GEMM: <br>
C(I,J) = ΣK A(I,K) × B(K,J) <br>
Reduces cache misses; improves throughput; used in BLAS/MKL. <br>


- Parallelism: <br>
One task per tile. Taskflow schedules tile tasks across CPU cores. <br>


- Verification: <br>
Sequential GEMM used as a reference.
Floating-point tolerance 1e-6.

## 9. Example Output Summary
Matrix N=512, tile=64 <br>
A: Generated matrices <br>
C: Blocked addition complete <br>
B: Blocked multiplication complete <br>

Speedup, timing breakdown, and verification results printed. <br>

DOT graph saved to taskflow_graph.dot <br>

## 10. Learning Resources

Blocked Matrix Multiplication:
https://www.youtube.com/watch?v=tzYvXWNY0lU

Parallel Matrix Multiply in C++:
https://www.youtube.com/watch?v=oi1bqrkGZSA

Task-Based Parallelism:
https://www.youtube.com/watch?v=cNwU8jJf9p0

Taskflow basics:
https://github.com/taskflow/taskflow/tree/master/examples

Modern C++ concurrency:
https://www.youtube.com/watch?v=F6Ipn7gCOsY

CPU cache-friendly programming:
https://www.youtube.com/watch?v=WDIkqP4JbkE

## 11. References
Taskflow docs: https://taskflow.github.io/taskflow/
Goto & van de Geijn (GEMM optimization)
BLIS, OpenBLAS, MKL literature


## 13. License
For academic and educational use.

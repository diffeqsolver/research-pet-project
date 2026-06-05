# Adaptive Mesh Refinement (AMR) Load Balancing Simulation

This repository (`research-pet-project`) contains educational guides and a lightweight simulation environment to build physical, mathematical, and computational intuition for **Adaptive Mesh Refinement (AMR)** and associated **parallel load balancing/scheduling algorithms** on multi-processor architectures.

---

## 1. Adaptive Mesh Refinement & Load Balancing

In parallel scientific computing, solving Partial Differential Equations (PDEs) on high-resolution grids is computationally expensive. **Adaptive Mesh Refinement (AMR)** solves this by dynamically allocating high-resolution patches only in regions with steep gradients (e.g., shock waves, combustion fronts) while keeping the rest of the grid coarse. 

While AMR reduces cells, it introduces a critical computational bottleneck: **dynamic load balancing**. Once the grid is refined, we must distribute the resulting grid blocks across $P$ processors. We face a trade-off between two competing factors:

1. **Computational Load Imbalance**: Distributing workloads equally across processors so that no single processor becomes a bottleneck.
2. **Boundary Communication Overhead**: If neighboring blocks are assigned to different processors, they must exchange boundary data (guard cells) over the network (e.g., MPI), causing latency.

The total parallel execution makespan for a step can be modeled as:
$$\text{Makespan} = \max_{p} \left( T_{\text{comp}}(p) + T_{\text{comm}}(p) \right)$$

---

## 2. Partitioning Heuristics

This simulator explores the performance and spatial profiles of two classical scheduling methodologies:

* **Largest Processing Time (LPT)**: A greedy bin-packing algorithm that sorts blocks by computational weight and assigns them to the processor with the lowest current load. This achieves near-perfect load balance but ignores spatial locality, leading to fragmented domains and high communication cost.
* **Hilbert Space-Filling Curve (SFC)**: A partitioner that maps 2D grid coordinates onto a 1D Hilbert curve. Sorting blocks along this curve groups them into contiguous spatial bands on processors, which dramatically reduces communication boundaries at the cost of a slightly higher load imbalance.

---

## 3. Repository Structure

This repository is organized into two sequential Jupyter notebooks:

### [Notebook 1: Finite Differences & AMR Intuition](1_fdm_and_amr_intuition.ipynb)
* **Foundations of Finite Difference Methods (FDM)**: Mathematical derivation of forward, backward, and central differences using Taylor series expansions.
* **1D Heat Diffusion Uniform Grid Solver**: Solves the 1D heat equation using the FTCS (Forward-Time Central-Space) explicit scheme, illustrating stability limitations (Fourier number constraint $F \le 0.5$).
* **Transition to AMR**: Building the conceptual motivation for local refinement in the presence of localized physics.

### [Notebook 2: 2D AMR Load Balancing Simulator](2_amr_load_balancing_simulator.ipynb)
* **2D AMR Grid Simulator**: A recursive grid generator that simulates a 2D mesh refining itself around a moving diagonal shock wave, creating blocks of varying size.
* **Adjacency boundary graph**: Computes the exact boundary overlap lengths between neighboring blocks to calculate communication costs.
* **Heuristic Solvers**: Implements LPT and Hilbert Curve schedulers.
* **Side-by-Side Visualizations & Metrics**: Renders comparative plots of the partitioned grids and computes total makespan under varying communication cost factors ($\beta$).

---

## 4. Getting Started

### Prerequisites
You need a standard Python environment with the following dependencies installed:
```bash
pip install numpy matplotlib jupyter
```

### Running the Notebooks
To start the Jupyter interface and run the simulations:
```bash
jupyter notebook
```
Or open the folder directly in VS Code (with the Jupyter extension installed) and run the notebooks.

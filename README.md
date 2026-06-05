# Adaptive Mesh Refinement (AMR) Load Balancing Simulator

This repository contains educational resources and a lightweight simulation environment to build physical, mathematical, and computational intuition for **Adaptive Mesh Refinement (AMR)** and the **dynamic load balancing/scheduling problem** on multi-processor computer architectures.

---

## 1. The Research Landscape & Novelty (SOTA)

In parallel scientific computing, solving Partial Differential Equations (PDEs) on high-resolution grids is computationally expensive. **Adaptive Mesh Refinement (AMR)** resolves this by dynamically allocating high-resolution patches only in regions with steep gradients (e.g., shock waves, flame fronts) while keeping the rest of the grid coarse. 

While AMR reduces cells, it introduces a critical bottleneck: **dynamic load balancing**. Once the grid is refined, how do we distribute the resulting blocks across $P$ processors in real-time?

Most current machine learning (ML) research at the intersection of AI and AMR is focused on **Mesh Control** (deciding when and where to refine/coarsen). There is a significant **ML Load Balancing Gap**: using small, fast models to schedule grid-blocks to processors. 
* **Classical Partitioners** like METIS or Space-Filling Curves (SFCs) are extremely fast ($O(N)$ or $O(N \log N)$), which is a hard requirement because load balancing runs repeatedly in the inner loop of the solver.
* **Heavy Graph Neural Networks (GNNs)** have been proposed but are too slow for real-time inference in fast PDE solvers.
* **Our Research Focus**: Developing tiny, microsecond-scale decision-making heuristics that balance the trade-off between computational workload imbalance and inter-processor communication overhead.

---

## 2. Key Research Challenges

To establish a contribution in this area, we must solve three core problems:

### A. The Real-Time Constraint (Inference Overhead)
If a classical SFC takes 1 ms to partition a mesh, and an ML model takes 50 ms but saves 10 ms of computation time, it results in a net performance loss. The scheduling algorithm must execute in microsecond or low-millisecond timescales.

### B. The Variable State/Action Space
In AMR, the number of grid blocks $N$ and processors $P$ scales dynamically. Mapping blocks to processors directly makes the action space $O(N \times P)$, which is too large for small models. The scheduling agent must learn to score localized block-processor features to scale independently of $N$ and $P$.

### C. Communication-Aware Scheduling
Standard greedy schedulers (like Largest Processing Time) ignore spatial locality, causing massive MPI boundary communication costs. Space-Filling Curves preserve spatial locality but balance load poorly when block workloads are highly heterogeneous (e.g., concentrated near a shock wave). The scheduler must balance both makespan components:
$$\text{Makespan} = \max_{p} \left( T_{\text{comp}}(p) + T_{\text{comm}}(p) \right)$$

---

## 3. Repository Structure

This repository is organized into two sequential Jupyter notebooks designed to build intuition from the ground up:

### [Notebook 1: Finite Differences & AMR Intuition](1_fdm_and_amr_intuition.ipynb)
* **Foundations of Finite Difference Methods (FDM)**: Mathematical derivation of forward, backward, and central differences using Taylor series expansions.
* **1D Heat Diffusion Uniform Grid Solver**: Solves the 1D heat equation using the FTCS (Forward-Time Central-Space) explicit scheme, illustrating stability limitations (Fourier number constraint $F \le 0.5$).
* **Transition to AMR**: Building the conceptual motivation for local refinement in the presence of dynamic localized physics.

### [Notebook 2: 2D AMR Load Balancing Simulator](2_amr_load_balancing_simulator.ipynb)
* **2D AMR Grid Simulator**: A recursive grid generator that simulates a 2D mesh refining itself around a moving diagonal shock wave, creating blocks of sizes $4 \times 4$, $2 \times 2$, and $1 \times 1$ in physical space.
* **Adjacency boundary graph**: Computes the exact boundary overlap lengths between neighboring blocks to calculate communication costs.
* **Baselines**:
  * **LPT (Largest Processing Time)**: A greedy scheduler that achieves near-perfect load balance but creates fragmented, high-communication partitions.
  * **Hilbert Curve Space-Filling Curve (SFC)**: Maps 2D blocks to 1D, producing contiguous spatial bands on processors (high locality, low communication) at the cost of slight load imbalance.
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
Or open the folder directly in VS Code (with the Jupyter extension installed) and run `1_fdm_and_amr_intuition.ipynb` followed by `2_amr_load_balancing_simulator.ipynb`.

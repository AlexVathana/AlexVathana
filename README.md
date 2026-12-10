
# Alex Vathana 

### GPU Computing | HPC | AI Infrastructure | Compiler Engineering

**M.S. Computer Science @ University of Tennessee, Knoxville**

I develop and optimize high-performance computational systems at the intersection of computer architecture, parallel computing, and artificial intelligence.

My focus is on GPU programming, compiler infrastructure, and hardware-aware performance engineering for modern AI workloads.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pvathana/)

---

## Featured Projects

### [CUDA SGEMM Kernel Optimization](https://github.com/AlexVathana/sgemm_cuda/tree/main)

**C++ | CUDA | cuBLAS | GPU Performance Engineering**

High-performance CUDA matrix multiplication kernels designed to maximize computational throughput and memory efficiency.

| Performance Metric | Result |
|---|---:|
| Computational Throughput | **21.8 TFLOP/s** |
| Relative to NVIDIA cuBLAS | **~94%** |
| Throughput Improvement over Naive Kernel | **50×+** |
| Kernel Implementations Benchmarked | **10+** |

- Implemented warp-level and thread-level tiling.
- Optimized shared memory utilization and register blocking.
- Implemented vectorized memory access and memory coalescing.
- Benchmarked performance on 4096 × 4096 matrices.

### [Memory Hierarchy Simulator](https://github.com/AlexVathana/memory-hierarchy)

**C++ | Computer Architecture | Memory Systems**

A configurable memory hierarchy simulator for studying architectural performance and memory access behavior.

- Models cache hierarchies and translation lookaside buffers (TLBs).
- Explores virtual memory and address translation.
- Investigates cache configurations and memory access behavior.

## Additional Engineering Projects

### MLIR Compiler Optimization for AI Workloads

**C++ | MLIR | LLVM**

- Implemented custom compiler optimization passes using RewritePattern and PatternRewriter.
- Performed constant folding and redundant operation elimination in the arith and linalg dialects.
- Developed regression tests using FileCheck and LLVM's lit testing framework.

### CUDA Image Processing Optimization

**C++ | CUDA | Nsight Compute**

- Developed GPU-accelerated image processing kernels.
- Profiled memory bandwidth and occupancy bottlenecks.
- Achieved a **3.2× speedup** over the naive implementation through shared memory optimization.

---

## Technical Specialization

| Domain | Focus Areas |
|---|---|
| GPU Computing | CUDA, Triton, kernel optimization, GPU architecture |
| High-Performance Computing | Supercomputing, Slurm, parallel computing |
| Compiler Engineering | MLIR, LLVM, IR transformations, GPU code generation |
| AI Infrastructure | Deep learning acceleration, LLM inference, kernel fusion |
| Computer Architecture | Memory hierarchy, cache systems, hardware-aware optimization |

## Technical Stack

### Languages

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)

### GPU Computing & AI

![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Triton](https://img.shields.io/badge/Triton-222222?style=for-the-badge)
![cuBLAS](https://img.shields.io/badge/cuBLAS-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![cuDNN](https://img.shields.io/badge/cuDNN-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![ROCm](https://img.shields.io/badge/ROCm%20%2F%20HIP-ED1C24?style=for-the-badge&logo=amd&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![NVIDIA Warp](https://img.shields.io/badge/NVIDIA_Warp-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

### Compiler Infrastructure

![MLIR](https://img.shields.io/badge/MLIR-654FF0?style=for-the-badge)
![LLVM](https://img.shields.io/badge/LLVM-262D3A?style=for-the-badge&logo=llvm&logoColor=white)
![FileCheck](https://img.shields.io/badge/FileCheck-262D3A?style=for-the-badge)
![LLVM lit](https://img.shields.io/badge/LLVM_lit-262D3A?style=for-the-badge)

### HPC & Performance Engineering

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Slurm](https://img.shields.io/badge/Slurm-0071C5?style=for-the-badge)
![Nsight Compute](https://img.shields.io/badge/Nsight_Compute-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![NVTX](https://img.shields.io/badge/NVTX-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

### Development Tools

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

---

## Professional & Research Experience

### San Diego Supercomputer Center (SDSC) — CAIDA

**HPC & Network Intern | June 2026 – August 2026**

- Utilized the Expanse supercomputer for Internet-scale data analysis.
- Developed scalable Python data-processing workflows using Slurm, caching, and radix-tree indexing.

### University of Tennessee

**Robotic Simulation Research | December 2025 – March 2026**

- Developed GPU-accelerated deformable object simulations using NVIDIA Warp.
- Implemented parallel kernels for particle dynamics and mesh collision handling using Position-Based Dynamics (PBD).

### Makerbox

**Embedded Systems Research Intern | January 2025 – March 2025**

- Developed C++ software for ESP32 devices using LoRaWAN communication.
- Worked on routing algorithms for embedded wireless networks.

---

## Research Interests

- GPU architecture and microarchitecture
- AI training and inference acceleration
- GPU compilers and code generation
- High-performance computing systems
- Memory hierarchy and bandwidth optimization
- Workload-aware kernel fusion
- Hardware-software co-design

## Current Focus

Exploring techniques to reduce GPU memory traffic and improve AI inference performance through workload-aware CUDA kernel fusion and compiler-level optimization.

---

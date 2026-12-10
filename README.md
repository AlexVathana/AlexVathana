
# Alex Vathana 👋

### GPU Computing | HPC | AI Infrastructure | Compiler Engineering

**M.S. Computer Science @ University of Tennessee, Knoxville**

I develop and optimize high-performance computational systems at the intersection of computer architecture, parallel computing, and artificial intelligence.

My primary interests are GPU programming, compiler infrastructure, and hardware-aware performance engineering, with an emphasis on building efficient computational systems that power modern AI workloads.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pvathana/)

---

## Technical Specialization

| Domain | Focus Areas |
|---|---|
| GPU Computing | CUDA, Triton, parallel kernel development, GPU architecture, memory optimization |
| High-Performance Computing | Supercomputing, Slurm, scalable computing, memory systems |
| Compiler Engineering | MLIR, LLVM, IR transformations, compiler optimization, GPU code generation |
| AI Infrastructure | Deep learning acceleration, LLM inference, kernel fusion |
| Computer Architecture | Memory hierarchy, cache systems, hardware-aware performance engineering |

## Engineering Highlights

| Performance Metric | Result |
|---|---:|
| Custom CUDA SGEMM Throughput | **21.8 TFLOP/s** |
| Performance Relative to NVIDIA cuBLAS | **~94%** |
| SGEMM Throughput Improvement over Naive Kernel | **50×+** |
| CUDA Image Processing Speedup | **3.2×** |
| CUDA Kernel Implementations Benchmarked | **10+** |

## Technical Stack

### Languages

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logoColor=white)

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

- Utilized the SDSC Expanse supercomputer to analyze large-scale Internet measurement datasets.
- Developed scalable Python data-processing workflows.
- Worked with Slurm, caching mechanisms, radix-tree indexing, and Internet-scale datasets.
- Developed experience in HPC data management, storage I/O, and performance optimization.

### University of Tennessee
**Robotic Simulation Research | December 2025 – March 2026**

- Developed GPU-accelerated deformable object simulations using NVIDIA Warp.
- Implemented parallel kernels for particle dynamics and mesh collision handling.
- Modeled soft-body contact using Position-Based Dynamics (PBD).

### Makerbox
**Embedded Systems Research Intern | January 2025 – March 2025**

- Developed C++ software for ESP32 devices using LoRaWAN communication.
- Worked on routing algorithms and connectivity for embedded wireless networks.

---

## Featured Projects

### [CUDA SGEMM Kernel Optimization](https://github.com/AlexVathana/sgemm_cuda/tree/main)

**C++ | CUDA | cuBLAS | GPU Performance Engineering**

Development and optimization of high-performance matrix multiplication kernels for neural network workloads.

- Achieved approximately 21.8 TFLOP/s on 4096 × 4096 matrices.
- Reached approximately 94% of NVIDIA cuBLAS throughput.
- Achieved over 50× higher throughput than a naive CUDA kernel.
- Benchmarked more than 10 CUDA kernel implementations.
- Implemented warp-level tiling, thread-level tiling, shared memory optimization, register blocking, and vectorized memory access.

### [Memory Hierarchy Simulator](https://github.com/AlexVathana/memory-hierarchy)

**C++ | Computer Architecture | Memory Systems**

A configurable memory hierarchy simulator for studying memory access behavior and architectural performance.

- Models cache hierarchies and translation lookaside buffers (TLBs).
- Explores virtual memory and address translation.
- Investigates cache configurations and memory access behavior.

---

## Research Interests

- GPU architecture and microarchitecture
- High-performance parallel computing
- AI training and inference acceleration
- GPU compiler infrastructure
- Memory hierarchy and bandwidth optimization
- Workload-aware kernel fusion
- Hardware-software co-design

## Current Focus

Exploring techniques to reduce GPU memory traffic and improve AI inference performance through workload-aware CUDA kernel fusion and compiler-level optimization.

---

*Building efficient computational systems that power the next generation of AI.*

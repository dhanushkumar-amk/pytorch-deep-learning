# CUDA Learning Roadmap for AI Engineers

### Beginner → Interview Ready

**Goal:** Understand CUDA fundamentals, GPU computing, memory management, and PyTorch CUDA integration for AI Engineer interviews.

**Level:** Beginner  
**Focus:** AI Engineering and LLM Inference  
**Daily Study Time:** 1–1.5 Hours  
**Estimated Duration:** 5–7 Days

> This roadmap focuses on essential CUDA concepts. Advanced GPU kernel optimization is not required.

---

## Phase 1: CUDA Fundamentals

- [ ] What is CUDA?
- [ ] Why is CUDA used in AI and Deep Learning?
- [ ] CPU vs GPU
- [ ] Sequential vs Parallel Processing
- [ ] CUDA vs GPU
- [ ] CUDA Cores vs Tensor Cores
- [ ] What is the CUDA Toolkit?
- [ ] CUDA Driver vs CUDA Runtime
- [ ] CUDA vs cuDNN

### Learning Objectives

- Understand what CUDA is and how it works.
- Understand why GPUs accelerate AI workloads.
- Learn the difference between CUDA software and NVIDIA GPU hardware.
- Understand the basic CUDA software ecosystem.

---

## Phase 2: CUDA Programming Basics

- [ ] Host vs Device
- [ ] What is a CUDA Kernel?
- [ ] CUDA Threads
- [ ] CUDA Blocks
- [ ] CUDA Grids
- [ ] Thread Indexing
- [ ] `threadIdx`
- [ ] `blockIdx`
- [ ] `blockDim`
- [ ] Parallel Execution
- [ ] Basic CUDA Kernel Launch
- [ ] Kernel Launch Syntax `<<<blocks, threads>>>`

### Learning Objectives

- Understand how CUDA executes functions on GPUs.
- Learn how threads, blocks, and grids are organized.
- Understand basic GPU parallel execution.
- Write and understand one simple CUDA kernel.

> No need to study advanced kernel optimization.

---

## Phase 3: GPU Memory Basics

- [ ] CPU RAM vs GPU VRAM
- [ ] Host Memory vs Device Memory
- [ ] Host-to-Device Memory Transfer
- [ ] Device-to-Host Memory Transfer
- [ ] GPU Memory Allocation
- [ ] `cudaMalloc()`
- [ ] `cudaFree()`
- [ ] Global Memory
- [ ] Shared Memory — Basic Concept
- [ ] GPU Out-of-Memory (OOM)
- [ ] Basic GPU Memory Optimization

### Learning Objectives

- Understand how data moves between CPU and GPU.
- Learn why GPU memory is important in AI.
- Understand basic GPU memory allocation.
- Learn why CUDA OOM errors occur and how to troubleshoot them.

---

## Phase 4: CUDA with PyTorch

- [ ] CUDA Support in PyTorch
- [ ] `torch.cuda.is_available()`
- [ ] `torch.device("cuda")`
- [ ] CPU Tensors vs GPU Tensors
- [ ] Moving Tensors to GPU
- [ ] `.to("cuda")`
- [ ] `.cpu()`
- [ ] Moving PyTorch Models to GPU
- [ ] `model.to(device)`
- [ ] GPU Tensor Operations
- [ ] Matrix Multiplication on GPU
- [ ] `torch.cuda.memory_allocated()`
- [ ] `torch.cuda.memory_reserved()`
- [ ] CUDA Synchronization — Basic Concept
- [ ] GPU Monitoring with `nvidia-smi`

### Learning Objectives

- Check CUDA availability in PyTorch.
- Move tensors and models between CPU and GPU.
- Perform basic GPU computations.
- Monitor GPU memory usage.
- Understand asynchronous GPU execution at a basic level.

---

## Phase 5: CUDA in AI Engineering

- [ ] GPU Acceleration in Deep Learning
- [ ] Why Neural Networks Use GPUs
- [ ] Matrix Multiplication in Neural Networks
- [ ] GPU Training vs GPU Inference
- [ ] Batch Size and GPU Memory
- [ ] FP32 Precision
- [ ] FP16 Precision
- [ ] BF16 Precision
- [ ] Mixed Precision — Basic Concept
- [ ] CUDA in Transformer Models
- [ ] CUDA in LLM Inference
- [ ] CUDA Out-of-Memory Troubleshooting

### Learning Objectives

- Understand how CUDA accelerates neural network training.
- Learn why matrix multiplication is important in AI.
- Understand the relationship between batch size and VRAM.
- Understand basic numerical precision formats.
- Learn how CUDA supports transformer and LLM inference.

---

## Phase 6: Practical CUDA Exercises

### Project 1: PyTorch GPU Basics

- [ ] Check GPU availability.
- [ ] Create a CPU tensor.
- [ ] Move the tensor to GPU.
- [ ] Perform GPU tensor operations.
- [ ] Perform matrix multiplication.
- [ ] Move results back to CPU.

### Project 2: Neural Network GPU Inference

- [ ] Create a simple PyTorch neural network.
- [ ] Move the model to GPU.
- [ ] Create input tensors on GPU.
- [ ] Perform model inference.
- [ ] Compare CPU and GPU execution times.
- [ ] Understand the importance of synchronization when timing GPU operations.

### Project 3: GPU Memory Monitoring

- [ ] Run `nvidia-smi`.
- [ ] Check GPU utilization.
- [ ] Check GPU VRAM usage.
- [ ] Run a PyTorch model on GPU.
- [ ] Monitor GPU memory allocation.
- [ ] Understand basic CUDA OOM troubleshooting.

---

## CUDA Interview Preparation

### Fundamental Questions

- [ ] What is CUDA?
- [ ] Why is CUDA important in AI?
- [ ] What is the difference between CPU and GPU?
- [ ] What is parallel computing?
- [ ] What is the difference between CUDA and GPU?
- [ ] What are CUDA Cores and Tensor Cores?
- [ ] What is the CUDA Toolkit?
- [ ] What is cuDNN?

### Programming Questions

- [ ] What is a CUDA kernel?
- [ ] What is the difference between host and device?
- [ ] What are CUDA threads, blocks, and grids?
- [ ] How does CUDA execute operations in parallel?
- [ ] How do you launch a CUDA kernel?

### PyTorch Questions

- [ ] How do you check CUDA availability in PyTorch?
- [ ] How do you move a tensor to GPU?
- [ ] How do you move a model to GPU?
- [ ] What happens when CPU and GPU tensors are mixed in an operation?
- [ ] How do you monitor GPU memory usage?
- [ ] What is CUDA synchronization?

### AI Engineering Questions

- [ ] Why are GPUs faster for many deep learning operations?
- [ ] How does CUDA accelerate neural network training?
- [ ] How does batch size affect GPU memory?
- [ ] What is the difference between FP32 and FP16?
- [ ] What is mixed precision?
- [ ] How does CUDA help LLM inference?
- [ ] What causes CUDA Out-of-Memory errors?
- [ ] How can GPU memory usage be reduced?

---

## Recommended 7-Day Learning Plan

| Day | Topics | Duration |
|-----|--------|----------|
| Day 1 | CUDA Fundamentals | 1–1.5 Hours |
| Day 2 | CUDA Programming Basics | 1–1.5 Hours |
| Day 3 | GPU Memory Basics | 1–1.5 Hours |
| Day 4 | CUDA with PyTorch | 1–1.5 Hours |
| Day 5 | CUDA in AI Engineering | 1–1.5 Hours |
| Day 6 | Practical CUDA Exercises | 1–1.5 Hours |
| Day 7 | Interview Questions and Revision | 1–1.5 Hours |

---

## Topics Not Required for Beginner AI Engineer Interviews

The following advanced CUDA topics can be learned later:

- Advanced CUDA Kernel Optimization
- Warp Scheduling Internals
- Warp-Level Programming
- Memory Coalescing Optimization
- Shared Memory Tiling
- PTX Assembly
- Custom Attention Kernels
- Advanced Tensor Core Programming
- CUDA Streams — Advanced Usage
- Multi-GPU CUDA Programming
- NCCL Internals
- Advanced GPU Profiling

---

## Learning Priorities

| Phase | Priority |
|-------|----------|
| CUDA Fundamentals | High |
| CUDA Programming Basics | Medium |
| GPU Memory Basics | High |
| CUDA with PyTorch | Very High |
| CUDA in AI Engineering | High |
| Practical Exercises | Very High |

---

## Final Progress Tracking

- [ ] Phase 1: CUDA Fundamentals
- [ ] Phase 2: CUDA Programming Basics
- [ ] Phase 3: GPU Memory Basics
- [ ] Phase 4: CUDA with PyTorch
- [ ] Phase 5: CUDA in AI Engineering
- [ ] Phase 6: Practical Exercises
- [ ] CUDA Interview Preparation
- [ ] Final Revision

---

## Final Goal

After completing this roadmap, you should be able to:

1. Explain CUDA and GPU parallel computing.
2. Understand basic CUDA programming concepts.
3. Explain CPU and GPU memory management.
4. Run PyTorch tensors and models on NVIDIA GPUs.
5. Monitor and troubleshoot basic GPU memory issues.
6. Explain how CUDA accelerates deep learning and LLM inference.
7. Answer beginner-level CUDA interview questions confidently.

**Target:** CUDA Fundamentals + PyTorch GPU Programming + AI Engineering Applications

**Level:** Beginner to Interview Ready

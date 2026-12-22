# Deep Learning Roadmap: Practical Edition

Trimmed to what is actually used in real-world AI engineering. Research-only and rarely used topics are removed.

**Goal:** Build a strong, job-ready understanding of neural networks, training, CNNs, transformers, generative models, fine-tuning and efficient training.

**Prerequisite:** Machine Learning Fundamentals

**Daily Target:** 3-4 concepts (many are small and grouped together)

**Study Time:** 1.5-2 hours per day

**Estimated Duration:** 16-20 weeks

## Phase 1: Deep Learning Fundamentals

- [ ] What is Deep Learning? ML vs DL
- [ ] Biological vs Artificial Neurons
- [ ] Perceptron
- [ ] Multi-Layer Perceptron (MLP)
- [ ] Input, Hidden and Output Layers
- [ ] Weights, Biases and Weighted Sum
- [ ] Activation Functions (intro)
- [ ] Network Depth and Width
- [ ] Universal Approximation Theorem (intuition only)
- [ ] Representation Learning
- [ ] Deep Learning Workflow

## Phase 2: Practical Math

### Linear Algebra

- [ ] Scalars, Vectors, Matrices and Tensors
- [ ] Dot Product
- [ ] Matrix Multiplication
- [ ] Transpose
- [ ] Broadcasting
- [ ] Tensor Shapes
- [ ] Vector and Matrix Norms
- [ ] Cosine Similarity

### Calculus

- [ ] Derivatives and Partial Derivatives
- [ ] Chain Rule
- [ ] Gradients
- [ ] Computational Graphs
- [ ] Automatic Differentiation (reverse mode)

### Probability and Statistics

- [ ] Random Variables and Distributions
- [ ] Gaussian Distribution
- [ ] Bernoulli and Categorical Distributions
- [ ] Expected Value, Variance and Standard Deviation
- [ ] Conditional Probability and Bayes' Theorem
- [ ] Maximum Likelihood Estimation (MLE)

### Information Theory

- [ ] Entropy
- [ ] Cross-Entropy
- [ ] KL Divergence
- [ ] Perplexity

## Phase 3: Artificial Neural Networks

### Architecture

- [ ] Feedforward Neural Networks
- [ ] Dense Layers
- [ ] Parameter Calculation
- [ ] Forward Propagation
- [ ] Logits

### Activation Functions

- [ ] Sigmoid
- [ ] Tanh
- [ ] ReLU
- [ ] Leaky ReLU
- [ ] GELU
- [ ] Swish / SiLU
- [ ] Softmax
- [ ] Dying ReLU Problem
- [ ] Activation Function Selection

### Loss Functions

- [ ] Mean Squared Error (MSE)
- [ ] Mean Absolute Error (MAE)
- [ ] Huber Loss
- [ ] Binary Cross-Entropy
- [ ] Categorical and Sparse Categorical Cross-Entropy
- [ ] Negative Log-Likelihood Loss
- [ ] Focal Loss (class imbalance)
- [ ] Contrastive Loss
- [ ] Triplet Loss
- [ ] Loss Function Selection

## Phase 4: Training and Optimization

### Training Fundamentals

- [ ] Forward Pass and Loss Calculation
- [ ] Backpropagation (chain rule in action)
- [ ] Gradient Calculation
- [ ] Weight and Bias Updates
- [ ] Epochs, Batch Size and Iterations
- [ ] Learning Rate
- [ ] Training Loop
- [ ] Validation Loop
- [ ] Gradient Accumulation

### Optimizers

- [ ] Loss Landscape, Local Minima and Saddle Points (intuition)
- [ ] Gradient Descent
- [ ] Stochastic Gradient Descent (SGD)
- [ ] Mini-Batch Gradient Descent
- [ ] Momentum
- [ ] RMSProp
- [ ] Adam
- [ ] AdamW
- [ ] Optimizer Selection

### Learning Rate Scheduling

- [ ] Step Decay
- [ ] Cosine Annealing
- [ ] Learning Rate Warmup
- [ ] ReduceLROnPlateau
- [ ] One-Cycle Policy
- [ ] Warmup with Cosine Decay

## Phase 5: Regularization and Training Stability

### Weight Initialization

- [ ] Xavier / Glorot Initialization
- [ ] He / Kaiming Initialization
- [ ] Initialization and Gradient Flow

### Gradient Problems

- [ ] Vanishing Gradients
- [ ] Exploding Gradients
- [ ] Gradient Clipping
- [ ] Dead Neurons

### Regularization

- [ ] Overfitting and Underfitting
- [ ] L1, L2 Regularization and Weight Decay
- [ ] Dropout
- [ ] Early Stopping
- [ ] Label Smoothing
- [ ] Data Augmentation
- [ ] Mixup and CutMix

### Normalization

- [ ] Input Normalization
- [ ] Batch Normalization
- [ ] Layer Normalization
- [ ] Group Normalization
- [ ] RMSNorm
- [ ] Pre-Norm vs Post-Norm

## Phase 6: Convolutional Neural Networks (CNN)

### CNN Fundamentals

- [ ] What is a CNN?
- [ ] Image Representation and Channels
- [ ] Convolution Operation
- [ ] Kernels and Filters
- [ ] Feature Maps
- [ ] Stride
- [ ] Padding (valid and same)
- [ ] Receptive Field
- [ ] Parameter Sharing
- [ ] Convolution Output Size Calculation
- [ ] CNN Parameter Calculation

### Pooling

- [ ] Max Pooling
- [ ] Average Pooling
- [ ] Global Average Pooling
- [ ] Flattening

### Useful Convolution Types

- [ ] 1D Convolution (audio, time series, text)
- [ ] Depthwise Separable Convolution
- [ ] Dilated Convolution
- [ ] Transposed Convolution

### CNN Architectures

- [ ] LeNet and AlexNet (history and ideas)
- [ ] VGGNet
- [ ] ResNet
- [ ] Residual and Skip Connections
- [ ] MobileNet
- [ ] EfficientNet

## Phase 7: Computer Vision

### Image Classification

- [ ] Image Preprocessing
- [ ] Image Augmentation
- [ ] Multiclass and Multilabel Classification
- [ ] Feature Extraction
- [ ] Transfer Learning for Images

### Object Detection

- [ ] Object Detection Fundamentals
- [ ] Bounding Boxes
- [ ] Intersection over Union (IoU)
- [ ] Non-Maximum Suppression (NMS)
- [ ] Anchor Boxes vs Anchor-Free Detection
- [ ] Faster R-CNN (two-stage idea)
- [ ] YOLO
- [ ] DETR (overview)

### Image Segmentation

- [ ] Semantic vs Instance Segmentation
- [ ] U-Net
- [ ] Mask R-CNN
- [ ] Segment Anything Model (SAM)

### Other Vision Topics

- [ ] Vision Transformers (ViT)
- [ ] Siamese Networks and Face Recognition
- [ ] Object Tracking

### Vision Evaluation

- [ ] Mean IoU (mIoU)
- [ ] Dice Coefficient and Dice Loss
- [ ] Average Precision (AP) and mAP

## Phase 8: Recurrent Neural Networks (stepping stone, do not spend too long)

### Sequence Basics

- [ ] Sequential Data and Temporal Dependencies
- [ ] Sequence Padding and Masking
- [ ] Many-to-One, One-to-Many and Many-to-Many

### RNN, LSTM and GRU

- [ ] What is an RNN? Hidden State
- [ ] Backpropagation Through Time (BPTT)
- [ ] Vanishing and Exploding Gradients in RNNs
- [ ] Bidirectional RNN
- [ ] LSTM Architecture and Cell State
- [ ] Forget, Input and Output Gates
- [ ] Bidirectional and Stacked LSTM
- [ ] GRU (Reset and Update Gates)
- [ ] RNN vs LSTM vs GRU

### Sequence-to-Sequence

- [ ] Encoder-Decoder Architecture
- [ ] Context Vector and its Limitation
- [ ] Teacher Forcing

## Phase 9: Natural Language Processing

### Text Representation

- [ ] Text Preprocessing
- [ ] Vocabulary and Out-of-Vocabulary Tokens
- [ ] Tokenization (word, character, subword)
- [ ] Byte Pair Encoding (BPE)
- [ ] WordPiece
- [ ] Special Tokens
- [ ] Attention Masks

### Embeddings

- [ ] Embedding Layers
- [ ] Word2Vec (CBOW and Skip-Gram)
- [ ] GloVe
- [ ] FastText
- [ ] Static vs Contextual Embeddings
- [ ] Sentence Embeddings
- [ ] Semantic Similarity

### NLP Tasks

- [ ] Text Classification
- [ ] Sentiment Analysis
- [ ] Named Entity Recognition (NER)
- [ ] Machine Translation
- [ ] Text Summarization
- [ ] Question Answering
- [ ] Language Modeling and Next-Token Prediction
- [ ] Masked Language Modeling

### NLP Evaluation

- [ ] Perplexity
- [ ] BLEU
- [ ] ROUGE
- [ ] BERTScore
- [ ] Exact Match and Token-Level F1

## Phase 10: Attention Mechanisms

### Fundamentals

- [ ] What is Attention? Why Fixed Context Vectors Fail
- [ ] Query, Key and Value
- [ ] Attention Scores and Weights
- [ ] Bahdanau (Additive) Attention
- [ ] Scaled Dot-Product Attention

### Attention Variants

- [ ] Self-Attention
- [ ] Cross-Attention
- [ ] Multi-Head Attention (MHA)
- [ ] Causal (Masked) Attention
- [ ] Multi-Query and Grouped-Query Attention (MQA, GQA)
- [ ] Sliding Window Attention
- [ ] Attention Time and Memory Complexity

## Phase 11: Transformer Architecture

### Transformer Fundamentals

- [ ] What is a Transformer? (Attention Is All You Need)
- [ ] Token Embeddings
- [ ] Positional Information
- [ ] Multi-Head Self-Attention
- [ ] Feedforward Networks (FFN)
- [ ] Residual Connections and Add and Norm
- [ ] Transformer Encoder
- [ ] Transformer Decoder
- [ ] Transformer Block
- [ ] Causal and Padding Masks
- [ ] Transformer Parameter Calculation

### Positional Encoding

- [ ] Sinusoidal Positional Encoding
- [ ] Learned Positional Embeddings
- [ ] Rotary Positional Embeddings (RoPE)
- [ ] Context Length and Context Extension

### Modern Transformer Components

- [ ] Gated Linear Units (GLU, SwiGLU)
- [ ] Weight Tying
- [ ] Key-Value (KV) Caching
- [ ] FlashAttention
- [ ] Mixture of Experts (experts, routing, load balancing)
- [ ] Scaling Laws (intuition)

### Architecture Types

- [ ] Encoder-Only (BERT)
- [ ] Decoder-Only (GPT)
- [ ] Encoder-Decoder (T5)

## Phase 12: Autoencoders and Representation Learning

- [ ] What is an Autoencoder?
- [ ] Encoder and Decoder
- [ ] Latent Space and Bottleneck
- [ ] Reconstruction Loss
- [ ] Denoising Autoencoders
- [ ] Sparse Autoencoders
- [ ] Convolutional Autoencoders
- [ ] Variational Autoencoder (VAE) Basics
- [ ] Evidence Lower Bound (ELBO)
- [ ] Reparameterization Trick
- [ ] KL Divergence in VAE
- [ ] VQ-VAE
- [ ] Embedding Space
- [ ] Latent Space Interpolation

## Phase 13: Generative Deep Learning

### GANs

- [ ] What is a GAN?
- [ ] Generator and Discriminator
- [ ] Adversarial Training and Minimax Loss
- [ ] Mode Collapse and Training Instability
- [ ] Conditional GAN
- [ ] DCGAN
- [ ] Pix2Pix and CycleGAN
- [ ] StyleGAN

### Diffusion Models

- [ ] What is a Diffusion Model?
- [ ] Forward Diffusion Process
- [ ] Reverse Diffusion Process
- [ ] Noise Schedule
- [ ] Noise Prediction and Denoising Objective
- [ ] DDPM
- [ ] DDIM
- [ ] Classifier-Free Guidance
- [ ] Latent Diffusion and Stable Diffusion Architecture
- [ ] Diffusion Transformers (DiT)
- [ ] Flow Matching (overview)

### Comparison and Evaluation

- [ ] Autoregressive Generative Models
- [ ] GAN vs VAE vs Diffusion
- [ ] Inception Score (IS)
- [ ] Frechet Inception Distance (FID)
- [ ] CLIP Score
- [ ] Diversity vs Fidelity

## Phase 14: Transfer Learning and Modern Learning Paradigms

### Transfer Learning

- [ ] Pretraining
- [ ] Feature Extraction and Frozen Layers
- [ ] Partial and Full Fine-Tuning
- [ ] Domain Adaptation
- [ ] Catastrophic Forgetting

### Self-Supervised Learning

- [ ] Self-Supervised Fundamentals and Pretext Tasks
- [ ] Masked Prediction
- [ ] Contrastive Learning (positive and negative samples)
- [ ] InfoNCE Loss
- [ ] SimCLR
- [ ] DINO

### Other Useful Paradigms

- [ ] Semi-Supervised Learning and Pseudo-Labeling
- [ ] Few-Shot and Zero-Shot Learning
- [ ] Multi-Task Learning
- [ ] Active Learning
- [ ] Knowledge Distillation (teacher-student)

## Phase 15: Multimodal Deep Learning

### Fundamentals

- [ ] What is Multimodal Learning?
- [ ] Shared Embedding Spaces and Modality Alignment
- [ ] Early, Late and Intermediate Fusion
- [ ] Cross-Modal Attention
- [ ] Multimodal Contrastive Learning

### Vision-Language Models

- [ ] CLIP Architecture
- [ ] Image-Text Contrastive Learning
- [ ] BLIP-2 and Q-Former
- [ ] LLaVA Architecture (vision encoder and projector)
- [ ] Visual Question Answering

### Audio

- [ ] Audio Waveforms and Sampling Rate
- [ ] Fourier Transform and STFT
- [ ] Spectrograms and Mel Spectrograms
- [ ] MFCC
- [ ] Audio Classification
- [ ] Automatic Speech Recognition (ASR) and CTC
- [ ] Text-to-Speech (TTS)
- [ ] Wav2Vec 2.0
- [ ] Whisper Architecture

### Video

- [ ] Spatiotemporal Features
- [ ] Video Classification and Action Recognition
- [ ] Video Transformers

## Phase 16: Model Compression and Efficient Fine-Tuning

### Compression and Quantization

- [ ] Weight Pruning (structured vs unstructured)
- [ ] Low-Rank Factorization
- [ ] Floating-Point Formats (FP32, FP16, BF16, FP8)
- [ ] INT8 and INT4 Quantization
- [ ] Symmetric vs Asymmetric Quantization
- [ ] Per-Tensor, Per-Channel and Group-Wise Quantization
- [ ] Post-Training Quantization (PTQ)
- [ ] Quantization-Aware Training (QAT)
- [ ] Quantization Error

### Parameter-Efficient Fine-Tuning (PEFT)

- [ ] PEFT Overview
- [ ] Adapter Layers
- [ ] Prompt Tuning and Prefix Tuning
- [ ] LoRA
- [ ] QLoRA
- [ ] Model Merging

## Phase 17: Training at Scale

### Compute Basics

- [ ] CPU vs GPU and GPU Parallelism
- [ ] Tensor Cores
- [ ] FLOPs Calculation
- [ ] Compute-Bound vs Memory-Bound Operations
- [ ] Model Memory Calculation (weights, activations, optimizer states)

### Training Optimization

- [ ] Mixed-Precision Training (AMP and Loss Scaling)
- [ ] Gradient Checkpointing
- [ ] Kernel Fusion and torch.compile

### Distributed Training

- [ ] Data Parallelism and DDP
- [ ] Model Parallelism
- [ ] Tensor Parallelism
- [ ] Pipeline Parallelism
- [ ] Fully Sharded Data Parallelism (FSDP)
- [ ] ZeRO Stages 1, 2 and 3
- [ ] All-Reduce and Communication Overhead

## Phase 18: Evaluation, Reliability and Explainability

### Training Evaluation

- [ ] Training, Validation and Test Loss
- [ ] Learning Curves
- [ ] Generalization Gap
- [ ] Gradient and Activation Monitoring
- [ ] Hyperparameter Optimization
- [ ] Ablation Studies
- [ ] Baseline Comparison
- [ ] Error Analysis

### Model Reliability

- [ ] Prediction Confidence and Calibration
- [ ] Temperature Scaling
- [ ] Expected Calibration Error (ECE)
- [ ] Epistemic vs Aleatoric Uncertainty
- [ ] Monte Carlo Dropout and Deep Ensembles
- [ ] Out-of-Distribution Detection
- [ ] Distribution Shift
- [ ] Adversarial Examples

### Explainability

- [ ] Saliency Maps
- [ ] Grad-CAM
- [ ] Integrated Gradients
- [ ] SHAP for Neural Networks
- [ ] Attention Visualization

## Optional: Learn Only If Your Job Needs It

- [ ] Graph Neural Networks: Message Passing
- [ ] GCN and GAT
- [ ] Node Classification and Link Prediction
- [ ] Deep Q-Networks (DQN)
- [ ] Policy Gradients and PPO
- [ ] Actor-Critic Methods
- [ ] State Space Models and Mamba (overview)

## Recommended Learning Order

1. Deep Learning Fundamentals
2. Practical Math
3. Artificial Neural Networks
4. Training and Optimization
5. Regularization and Training Stability
6. Convolutional Neural Networks
7. Computer Vision
8. Recurrent Neural Networks
9. Natural Language Processing
10. Attention Mechanisms
11. Transformer Architecture
12. Autoencoders and Representation Learning
13. Generative Deep Learning
14. Transfer Learning and Modern Learning Paradigms
15. Multimodal Deep Learning
16. Model Compression and Efficient Fine-Tuning
17. Training at Scale
18. Evaluation, Reliability and Explainability

## Real-World Mini Projects

- [ ] MLP from scratch in NumPy (MNIST)
- [ ] CNN image classifier with transfer learning (ResNet or EfficientNet)
- [ ] Object detection with YOLO on a custom dataset
- [ ] Sentiment classifier: LSTM first, then fine-tune BERT
- [ ] Mini transformer (GPT-style) from scratch
- [ ] Fine-tune a small LLM with LoRA or QLoRA
- [ ] Run Stable Diffusion and Whisper for inference
- [ ] Train with mixed precision on a GPU and compare memory use

## Daily Learning Strategy

- 30 minutes: concept and intuition
- 30 minutes: the math behind it
- 30-45 minutes: code it in PyTorch
- 15 minutes: revision and self-check

### Learning Rules

- Follow the order given.
- Intuition first, then math, then code.
- Always track tensor shapes at every layer.
- Calculate trainable parameters by hand.
- Implement the basics from scratch (MLP, backprop, attention).
- Visualize loss curves, weights, gradients and activations.
- Compare similar architectures and note when to use each.
- Read original papers only for the core ones (ResNet, Attention Is All You Need, LoRA).
- Revise old topics every week.

## Progress Tracking

- [ ] Phase 1: Deep Learning Fundamentals
- [ ] Phase 2: Practical Math
- [ ] Phase 3: Artificial Neural Networks
- [ ] Phase 4: Training and Optimization
- [ ] Phase 5: Regularization and Training Stability
- [ ] Phase 6: Convolutional Neural Networks
- [ ] Phase 7: Computer Vision
- [ ] Phase 8: Recurrent Neural Networks
- [ ] Phase 9: Natural Language Processing
- [ ] Phase 10: Attention Mechanisms
- [ ] Phase 11: Transformer Architecture
- [ ] Phase 12: Autoencoders and Representation Learning
- [ ] Phase 13: Generative Deep Learning
- [ ] Phase 14: Transfer Learning and Modern Learning Paradigms
- [ ] Phase 15: Multimodal Deep Learning
- [ ] Phase 16: Model Compression and Efficient Fine-Tuning
- [ ] Phase 17: Training at Scale
- [ ] Phase 18: Evaluation, Reliability and Explainability

## Next Specializations

- Large Language Models (LLMs)
- Generative AI Engineering (RAG, prompt engineering, agents)
- LLM Fine-Tuning and Post-Training
- LLM Inference and Serving
- MLOps and Deployment (FastAPI, Docker, cloud)

**Final Goal:** Be able to build, train, fine-tune, optimize and deploy modern neural networks in real projects, then specialize in LLMs and AI Engineering.



# 1. Core Idea (One-Sentence Description)

**Secure Adaptive Edge Medical AI Accelerator**

A **hardware-accelerated FPGA edge system** that analyzes patient vital signals in real time using a **quantized neural network implemented in Verilog RTL**, while **protecting patient data using ASCON-128 authenticated encryption**, ensuring that **plaintext medical data exists only inside the FPGA programmable logic**.

---

# 2. Problem We Are Solving

Healthcare monitoring devices often send patient data to the cloud for AI analysis.

Typical flow:

```
Sensor → Internet → Cloud AI → Diagnosis
```

Problems with this approach:

### 1️⃣ Latency

Real-time health monitoring requires immediate response.

### 2️⃣ Privacy risks

Sensitive patient data travels through networks.

### 3️⃣ Power consumption

Cloud communication consumes energy.

### 4️⃣ Unreliable connectivity

Rural healthcare environments often lack stable internet.

---

# 3. Proposed Solution

We move the entire intelligence **to the edge device using FPGA hardware**.

New architecture:

```
Sensor → FPGA → AI Inference → Secure Output
```

Advantages:

* Real-time analysis
* Low power
* No cloud dependency
* Strong data privacy

---

# 4. Application Scenario

Portable health monitoring device.

Example use cases:

* Rural healthcare monitoring
* Wearable heart monitoring
* Emergency health diagnostics
* Military field medicine

The FPGA continuously analyzes patient signals and detects anomalies instantly.

---

# 5. System Overview

Full system pipeline:

```
PPG Sensor (MAX30102)
        ↓
ASCON Decryption Engine
        ↓
Feature Extraction Engine
        ↓
Early Anomaly Detection Gate
        ↓
Configurable Pipelined MLP Accelerator
        ↓
ASCON Encryption Engine
        ↓
Secure Diagnosis Output
```

Each block serves a specific function.

---

# 6. Input Data

Sensor: **MAX30102**

Measures:

* Heart rate waveform
* Blood oxygen (SpO₂)
* Pulse amplitude

From this waveform we extract **6 features**.

### Feature Vector

| Feature            | Description            |
| ------------------ | ---------------------- |
| HR                 | Heart Rate             |
| HRV                | Heart Rate Variability |
| SpO₂               | Oxygen saturation      |
| RR interval        | Time between beats     |
| Pulse amplitude    | Signal strength        |
| Motion noise level | Sensor stability       |

Input vector size:

```
6 features
```

---

# 7. AI Model

Model type:

**Multi-Layer Perceptron (MLP)**

Architecture:

```
Input Layer: 6 neurons
Hidden Layer: 32 neurons
Output Layer: 4 neurons
```

Outputs correspond to health conditions.

### Classes

| Class       | Meaning             |
| ----------- | ------------------- |
| Normal      | Healthy             |
| Tachycardia | Heart rate too high |
| Bradycardia | Heart rate too low  |
| Hypoxia     | Low oxygen level    |

---

# 8. Quantization Strategy

Neural networks normally use floating-point numbers.

Floating point is expensive in FPGA.

So we convert to:

```
INT8 fixed-point
```

Advantages:

* Faster computation
* Lower DSP usage
* Lower power
* Smaller memory footprint

This is called **quantized inference**.

---

# 9. Hardware Accelerator Architecture

The neural network is implemented using a **MAC-based accelerator**.

MAC = Multiply-Accumulate

Basic operation:

```
output = Σ (input × weight) + bias
```

Hardware components:

### 1️⃣ Input buffer

Stores incoming feature vector.

### 2️⃣ Weight memory (BRAM)

Stores neural network weights.

### 3️⃣ MAC array

Parallel multiply-accumulate units.

### 4️⃣ Activation unit

Applies ReLU activation.

### 5️⃣ Output comparator

Selects class with highest score.

---

# 10. Configurable Parallel Processing

To demonstrate hardware optimization, we design **configurable parallelism**.

Parallel MAC units:

```
P = 1
P = 4
P = 8
```

Higher parallelism → faster inference.

But also uses more hardware resources.

This lets us analyze:

```
Area vs Latency tradeoff
```

Which is highly valued in FPGA competitions.

---

# 11. Pipelined Architecture

Instead of sequential execution, we pipeline the system.

Example pipeline:

```
Stage 1: Feature Extraction
Stage 2: Layer 1 MAC
Stage 3: Activation
Stage 4: Layer 2 MAC
Stage 5: Output classification
```

While one sample is in stage 5,
another is in stage 4,
another in stage 3.

Benefits:

* Higher throughput
* Lower idle time
* Efficient hardware utilization

---

# 12. Early Anomaly Detection Gate

This is a small hardware logic block.

Purpose:

If vital signs are clearly normal, skip full AI inference.

Example rule:

```
HR between 60–100
SpO₂ > 95
HRV stable
```

Then:

```
Output = NORMAL
```

Without running the neural network.

Benefits:

* Saves power
* Reduces unnecessary computation
* Demonstrates intelligent edge design

---

# 13. Security Layer (ASCON-128)

Medical data is extremely sensitive.

We implement **ASCON-128 authenticated encryption**.

ASCON is the **NIST 2023 Lightweight Cryptography Standard**.

### Security Pipeline

Incoming data:

```
Encrypted Input
↓
ASCON Decrypt
↓
Inference
↓
ASCON Encrypt
↓
Encrypted Diagnosis
```

Plaintext data exists **only inside FPGA hardware**.

This protects against:

* Memory attacks
* Network interception
* Data tampering

---

# 14. Hardware vs Software Comparison

We will compare:

| Mode             | Description                            |
| ---------------- | -------------------------------------- |
| CPU only         | Entire inference on processor          |
| HW acceleration  | Neural network on FPGA                 |
| Full HW pipeline | Feature extraction + inference on FPGA |

Metrics:

* Latency
* Throughput
* Power consumption

Example expected improvement:

```
CPU latency: 20 ms
FPGA latency: <1 ms
Speedup: ~20x
```

---

# 15. FPGA Implementation

Target boards:

* PYNQ
* ZedBoard
* Zybo

Implementation tool:

```
Vivado RTL Flow
```

Measured metrics:

* LUT usage
* Flip-flops
* DSP blocks
* BRAM usage
* Clock frequency
* Latency
* Power

---

# 16. Expected Results

Expected performance:

| Metric            | Expected    |
| ----------------- | ----------- |
| Inference latency | <1 ms       |
| Clock frequency   | 100–150 MHz |
| Power             | <1 W        |
| Model accuracy    | >85%        |
| Speedup vs CPU    | 10–20x      |

---

# 17. Novel Contributions

Our system introduces several innovations:

### 1️⃣ Security-wrapped edge AI pipeline

Inference protected by ASCON encryption.

### 2️⃣ Hardware-accelerated medical inference

Custom Verilog RTL neural network.

### 3️⃣ Configurable parallel architecture

Adjustable MAC array.

### 4️⃣ Streaming pipeline design

High throughput edge processing.

### 5️⃣ Intelligent anomaly gate

Power-aware edge intelligence.

---

# 18. Why This Project Can Win

It satisfies every judging criterion.

### Real-world relevance

Healthcare monitoring.

### Technical complexity

Custom neural accelerator.

### Hardware design depth

Parallel MAC architecture.

### Performance improvement

FPGA acceleration vs CPU.

### Security innovation

ASCON-secured inference pipeline.

---

# 19. Final Concept

In simple terms, the project is:

**A secure FPGA-based medical AI chip that analyzes patient vital signs in real time using a custom neural network accelerator while protecting patient data with modern lightweight cryptography.**

---


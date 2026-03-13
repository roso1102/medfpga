## Secure Adaptive Edge Medical AI Accelerator

**Short description**: A secure FPGA-based edge medical AI accelerator that performs real-time inference on vital-sign features using a quantized neural network in Verilog RTL, while wrapping all sensitive data in ASCON-128 authenticated encryption so that plaintext only ever exists inside FPGA programmable logic.

---

## 1. Motivation

Modern health monitoring devices often stream raw or lightly processed patient data to the cloud:

`Sensor → Internet → Cloud AI → Diagnosis`

This creates problems:

- **Latency**: Cloud round-trips are too slow for real-time response.
- **Privacy risk**: Sensitive medical data leaves the local device.
- **Power usage**: Wireless/cloud communication is expensive on battery.
- **Connectivity issues**: Rural and field environments may not have reliable internet.

This project moves intelligence to the **edge FPGA**, keeping data local and encrypted.

---

## 2. Core Idea

- **On-device AI**: Quantized INT8 **MLP (6 → 32 → 4)** implemented as a **Verilog RTL MAC-based accelerator**.
- **End-to-end encryption**: **ASCON-128 AEAD** engine for both incoming and outgoing data.
- **Medical focus**: Real-time inference on PPG-based vital-sign features (e.g., heart rate, SpO₂).
- **Configurable performance**: Tunable MAC parallelism (`P = 1, 4, 8`) and pipelined stages to explore **area vs latency**.
- **Edge intelligence**: Early anomaly gate that can short-circuit full AI when signals are clearly normal to save power.

In short: **a secure FPGA “AI chiplet” for vital-sign analysis**.

---

## 3. System Overview

High-level data path:

```text
Encrypted PPG / Vital Data
        ↓
ASCON-128 Decryption Engine
        ↓
Feature Extraction Engine
        ↓
Early Anomaly Detection Gate
        ↓
Configurable Pipelined MLP Accelerator (INT8)
        ↓
ASCON-128 Encryption Engine
        ↓
Encrypted Diagnosis Output
```

### 3.1 Input and Features

Sensor: **MAX30102**-class PPG front-end (heart rate and SpO₂).

From the waveform we extract **6 features**:

- **HR**: Heart rate
- **HRV**: Heart rate variability
- **SpO₂**: Oxygen saturation
- **RR interval**: Time between beats
- **Pulse amplitude**: Signal strength
- **Motion noise level**: Sensor stability / quality metric

These form a 6-element input vector to the neural accelerator.

### 3.2 Neural Network

Architecture:

- **Input layer**: 6 neurons
- **Hidden layer**: 32 neurons
- **Output layer**: 4 neurons

Output classes:

- **Normal**
- **Tachycardia**
- **Bradycardia**
- **Hypoxia**

All weights/activations are **quantized to INT8 fixed-point** for efficient FPGA implementation.

---

## 4. Hardware Accelerator Architecture

Key RTL blocks:

- **Input buffer**: Captures and buffers the 6-feature vector.
- **Weight / bias memories (BRAM)**: Stores quantized parameters for both layers.
- **MAC array**: Parallel multiply–accumulate units with configurable parallelism `P ∈ {1, 4, 8}`.
- **Activation unit**: Applies ReLU (or similar simple) activation.
- **Output comparator**: Selects the class with the highest score.
- **Early anomaly detection gate**: Bypass logic that outputs NORMAL without full inference when data is clearly safe.
- **ASCON-128 encrypt/decrypt cores**: Wrap all sensitive data entering and leaving the FPGA.

The design is **pipelined**:

- **Stage 1**: Feature extraction
- **Stage 2**: Layer 1 MAC
- **Stage 3**: Activation
- **Stage 4**: Layer 2 MAC
- **Stage 5**: Output classification

Multiple samples can be in different stages simultaneously, improving throughput.

---

## 5. Security Layer (ASCON-128)

- Uses **ASCON-128**, the **NIST 2023 Lightweight Cryptography Standard**, as the AEAD scheme.
- Incoming data is **encrypted** off-chip and **decrypted only inside FPGA logic**.
- Outgoing diagnosis is **re-encrypted before leaving** the FPGA.

Security benefits:

- **No plaintext vital data in external memory or on buses**.
- Protection against **network interception** and **data tampering**.
- Demonstrates best practices for **privacy-preserving edge AI**.

---

## 6. Target Platforms

Planned FPGA boards:

- **PYNQ**
- **ZedBoard**
- **Zybo**

Toolchain:

- **Vivado RTL flow** (synthesis, implementation, and bitstream generation).

---

## 7. Repository Layout (planned)

This is an initial sketch; see `roadmap.md` for concrete milestones.

- **`context.md`**: High-level concept and design motivation (this document’s source).
- **`README.md`**: Project overview (you are here).
- **`roadmap.md`**: Detailed development phases and task breakdown.
- **`/rtl/`**:
  - **`/mlp_accel/`**: MLP MAC array, activation, control.
  - **`/feature_extract/`**: Fixed-point feature extraction logic.
  - **`/anomaly_gate/`**: Early anomaly detection gates.
  - **`/ascon/`**: ASCON-128 encryption/decryption cores.
  - **`/top/`**: Top-level FPGA integration modules.
- **`/sim/`**:
  - Testbenches for each RTL block and system-level verification.
- **`/sw/`**:
  - Scripts, test stimulus generation, Python/NumPy reference models.
- **`/docs/`**:
  - Additional design notes, figures, and evaluation results.

This structure can evolve as the design matures.

---

## 8. Performance & Evaluation

We will compare:

- **CPU-only** baseline: All inference on a general-purpose processor.
- **HW-accelerated** mode: Neural network on FPGA, feature extraction on CPU.
- **Full HW pipeline**: Feature extraction + inference on FPGA (plus ASCON).

Key metrics:

- **Latency** (per inference)
- **Throughput**
- **Power consumption**
- **Resource utilization** (LUT, FF, DSP, BRAM)

Expected target metrics (subject to change after implementation):

- **Inference latency**: `< 1 ms`
- **Clock frequency**: `100–150 MHz`
- **Power**: `< 1 W`
- **Model accuracy**: `> 85%`
- **Speedup vs CPU**: `10–20×`

---

## 9. How to Use This Repository

Until the RTL and scripts are added, this repository primarily documents the **architecture and plan** for the accelerator.

Planned usage flow (once implementation is in place):

- **1. Generate trained and quantized model parameters** (weights/biases) from Python/ML code.
- **2. Export parameters to a hardware-friendly format** (e.g., `.mem` or `.hex` files).
- **3. Build the RTL design in Vivado** for a supported FPGA board.
- **4. Run simulations** (ModelSim/Vivado xsim) to verify functional correctness against the Python reference model.
- **5. Deploy to FPGA** and stream encrypted test data through the ASCON + MLP pipeline.
- **6. Collect performance and power measurements**, and compare against CPU-only implementations.

For a detailed step-by-step development plan, see **`roadmap.md`**.

---

## 10. Roadmap

The full development roadmap, including phases, milestones, and priority tasks, is documented in **`roadmap.md`**.

If you are joining the project, start by reading:

- **`context.md`** for the original idea and problem framing.
- **`roadmap.md`** for the current development status and next steps.


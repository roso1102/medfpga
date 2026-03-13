## Project Roadmap

This roadmap breaks the project into concrete phases, from concept to FPGA deployment and evaluation. It is meant to be practical: you can pick a phase and see exactly what needs to be done next.

---

## Phase 0 – Repository & Tooling Setup

**Goal**: Create a clean, reproducible environment for hardware and software development.

- **0.1 Choose primary FPGA board**
  - Decide initial target (e.g., PYNQ vs ZedBoard vs Zybo).
  - Capture board-specific constraints: available BRAM, DSP blocks, clocking resources.
- **0.2 Initialize project structure**
  - Create base directories:
    - `rtl/`, `sim/`, `sw/`, `docs/`.
  - Add initial `README.md`, `roadmap.md`, and `context.md` (done).
- **0.3 Toolchain and versions**
  - Fix and document Vivado version and any other tools (ModelSim/xsim, Python, etc.).
  - Create a minimal `requirements.txt` or environment spec for Python utilities.
- **0.4 CI / basic checks (optional but recommended)**
  - Set up basic scripts for:
    - Linting / formatting RTL (if desired).
    - Running a minimal simulation as a sanity test.

---

## Phase 1 – Algorithm & Model Definition (Software Level)

**Goal**: Lock down the **ML model**, **quantization scheme**, and **reference behavior** before committing to RTL.

- **1.1 Dataset & feature definition**
  - Collect or mock PPG / vital-sign data representative of:
    - Normal, tachycardia, bradycardia, hypoxia.
  - Implement feature extraction in Python:
    - HR, HRV, SpO₂, RR interval, pulse amplitude, motion noise level.
- **1.2 MLP model training**
  - Implement MLP (6 → 32 → 4) in a framework (PyTorch, TensorFlow, or plain NumPy).
  - Train on the dataset; evaluate accuracy and confusion matrix.
- **1.3 Quantization strategy**
  - Define fixed-point format (e.g., signed INT8 with a chosen Q format).
  - Quantize weights, biases, and activations; measure accuracy drop.
  - Export quantized parameters to files suitable for hardware (`.mem`, `.hex`, or custom).
- **1.4 Reference implementation**
  - Write a **golden Python reference** that:
    - Uses the same fixed-point math as the planned RTL.
    - Produces exact expected outputs for a set of test vectors.
  - Save canonical test vectors and expected outputs for later RTL verification.

**Exit criteria**:

- Trained and quantized MLP with acceptable accuracy.
- Fixed-point format frozen.
- Stable reference implementation and test corpus.

---

## Phase 2 – RTL MLP Accelerator

**Goal**: Implement and verify the **MLP accelerator RTL** (without ASCON or feature extraction).

- **2.1 Define MLP hardware interface**
  - Decide on input/output protocol (e.g., simple valid/ready handshake or AXI-Stream-like).
  - Define configuration parameters for:
    - Number of inputs/outputs.
    - Parallelism `P ∈ {1, 4, 8}`.
- **2.2 Implement core MAC unit**
  - Verilog RTL for a multiply–accumulate unit supporting INT8 operands and appropriate accumulator width.
  - Parameterize for reuse across layers.
- **2.3 Implement MAC array with configurable parallelism**
  - Design MAC array and scheduler:
    - `P = 1` (minimal hardware, maximum cycles).
    - `P = 4` and `P = 8` for higher throughput.
  - Explore resource–latency trade-offs.
- **2.4 Implement layers and control**
  - Dense layer module:
    - Reads inputs and weights from BRAM.
    - Performs MAC operations.
    - Adds bias and applies activation (e.g., ReLU).
  - Top-level MLP module:
    - Connects layer 1 and layer 2.
    - Holds/streams intermediate activations.
- **2.5 Comparator and classification**
  - Implement module to pick argmax of 4 outputs.
  - Define encoding for classes (normal, tachycardia, bradycardia, hypoxia).
- **2.6 Testbench and verification**
  - Build a SystemVerilog/Verilog testbench that:
    - Feeds the RTL with the canonical test vectors from Phase 1.
    - Checks outputs bit-for-bit against the Python fixed-point reference.
  - Simulate for:
    - `P = 1`
    - `P = 4`
    - `P = 8`

**Exit criteria**:

- RTL MLP accelerator passes testbench against golden reference for all `P` configurations.
- Basic resource and timing estimates from synthesis for the chosen FPGA.

---

## Phase 3 – Feature Extraction & Early Anomaly Gate

**Goal**: Move feature extraction logic and the early anomaly gate into hardware.

- **3.1 Hardware-friendly feature extraction spec**
  - Translate Python feature extraction into:
    - Low-complexity, fixed-point, streaming operations.
  - Define the windowing strategy (e.g., number of samples per feature vector).
- **3.2 RTL feature extraction**
  - Implement modules that:
    - Accept a stream of raw PPG samples.
    - Maintain required state (counters, min/max, averages, etc.).
    - Emit the 6-feature vector when ready.
- **3.3 Early anomaly detection gate**
  - Implement simple threshold-based gate:
    - E.g., `60 ≤ HR ≤ 100`, `SpO₂ > 95`, HRV stability condition.
  - If conditions are met:
    - Bypass MLP and directly output NORMAL.
  - If not, pass feature vector to the MLP accelerator.
- **3.4 Verification**
  - Testbench generating realistic or synthetic PPG waveforms.
  - Check:
    - Correct feature values (within tolerance) vs Python reference.
    - Correct early gate decisions.
    - Correct end-to-end behavior when combined with the MLP.

**Exit criteria**:

- Feature extraction + early gate RTL matches software reference on representative signals.
- Demonstrable reduction in MLP invocations when signals are clearly normal.

---

## Phase 4 – ASCON-128 Security Integration

**Goal**: Integrate **ASCON-128 AEAD** cores so that all external data is encrypted.

- **4.1 ASCON-128 core selection/design**
  - Decide whether to:
    - Use an existing open-source ASCON-128 RTL core, or
    - Implement a custom lightweight variant (time–resource trade-off).
  - Validate licensing and suitability for academic/competition use.
- **4.2 ASCON interface definition**
  - Define how encrypted data enters and leaves the FPGA:
    - Streaming vs memory-mapped.
    - Key and nonce management (fixed for demo vs configurable).
  - Define the interfaces between:
    - Decrypt core → feature extraction.
    - MLP/classification → encrypt core.
- **4.3 Integrate decrypt → pipeline → encrypt**
  - Connect blocks in this order:
    - Encrypted input → ASCON decrypt → feature extraction → early gate → MLP accelerator → ASCON encrypt → encrypted output.
- **4.4 Security verification (functional)**
  - Create software harness (Python or C) that:
    - Runs ASCON in software as golden reference.
    - Verifies that decrypted/encrypted data from RTL matches reference.

**Exit criteria**:

- ASCON-128 cores correctly encrypt and decrypt data in testbench.
- Full pipeline can be driven with encrypted input and produce encrypted output matching software reference.

---

## Phase 5 – SoC Integration & Firmware (Board Bring-Up)

**Goal**: Run the complete design on real FPGA hardware with a simple host/firmware interface.

- **5.1 SoC integration strategy**
  - Decide integration style:
    - PL-only accelerator driven by a soft/hard CPU (e.g., Zynq PS on PYNQ/ZedBoard).
    - Simple custom interface to PC over UART/Ethernet for demo purposes.
- **5.2 RTL top-level for board**
  - Wrap the pipeline in a board-specific top module:
    - Clock/reset generation.
    - AXI / AXI-Stream / custom bus connection to the processing system.
    - On-chip BRAM/ROM for weights and test vectors (if needed).
- **5.3 Firmware / host code**
  - Implement software on the CPU/host that:
    - Loads keys/nonces.
    - Sends encrypted data to the FPGA.
    - Reads encrypted diagnosis results and decrypts/prints them for the user (or vice versa depending on demo).
- **5.4 On-board testing**
  - Run end-to-end tests:
    - Push test vectors through the hardware.
    - Compare outputs to full software pipeline running on the CPU.

**Exit criteria**:

- Design runs stably on the target board.
- Multiple end-to-end test cases passing with correct classification and encryption behavior.

---

## Phase 6 – Evaluation, Optimization, and Documentation

**Goal**: Quantify performance, refine trade-offs, and finalize documentation for presentation/competition.

- **6.1 Performance measurement**
  - Measure:
    - Latency per inference (for each `P` value).
    - Throughput (samples per second).
    - Resource usage (LUT, FF, DSP, BRAM).
    - Power consumption (estimations from tools and, if possible, board-level measurements).
- **6.2 CPU vs FPGA comparison**
  - Implement CPU-only baseline:
    - Same quantized MLP and feature extraction in software.
  - Measure:
    - Latency and throughput on CPU.
    - Power on CPU platform (if feasible).
  - Compute **speedup** and **energy savings** vs hardware.
- **6.3 Optimization passes**
  - Explore:
    - Different `P` configurations and clock frequencies.
    - BRAM and DSP sharing strategies.
    - Pipeline depth versus timing closure.
- **6.4 Documentation & artifacts**
  - Update:
    - `README.md` with final performance numbers.
    - `docs/` with block diagrams, pipeline diagrams, and trade-off plots.
  - Prepare:
    - Slides/poster/demo script for presentations.
    - A short write-up emphasizing:
      - Edge security (ASCON).
      - Configurable parallel architecture.
      - Medical relevance and real-time performance.

**Exit criteria**:

- Clear, quantified story of:
  - Latency, throughput, power, and accuracy.
  - Area vs performance trade-offs for different `P`.
  - Security benefits of on-device ASCON-wrapped inference.
- Project is ready to be submitted/presented.

---

## How to Use This Roadmap

- **New contributor**: Start by reading `context.md` and the **Phase 1** tasks to understand the model and reference flow.
- **Hardware-focused contributor**: Focus on **Phase 2–4**, especially MAC array design, pipelining, and ASCON integration.
- **System/demo-focused contributor**: Focus on **Phase 5–6**, getting the design running on board and polishing evaluation and documentation.

As the project progresses, tick off completed bullets and add notes/links to specific commits or design documents next to each item.


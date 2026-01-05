

### Page 1: **Home.md** (Main Page)

```markdown
# Welcome to GpuCracker Wiki

**GpuCracker** is an advanced cryptographic recovery and analysis tool written in C++ and CUDA. The current version (**v42.3**) marks a complete transition to **Native CUDA**, removing OpenCL dependencies for BIP39 operations and delivering maximum performance on NVIDIA GPUs.

### 🚀 Key Features
* **Extreme Speed:** Native CUDA implementation (PTX Assembly) for high-performance BigInt mathematical operations.
* **Multiple Operation Modes:**
  * **Mnemonic (BIP39):** Fast seed scanning (12-24 words).
  * **AKM (Advanced Key Mode):** Optimized for "Puzzle Transactions" (Bitcoin Challenge), supporting specific bit ranges (e.g., bit 66, 71).
  * **Brainwallet AI:** Intelligent password generation using Markov Chains.
  * **Check Mode:** Rapid validation from files, pipes, or sockets.
  * **XPRV Scan:** Address derivation from Extended Private Keys.
* **Multi-Coin Support:** Bitcoin (Legacy, Segwit, Bech32) and Ethereum.
* **Smart Tuning:** Automatic hardware detection with optimized block/thread suggestions.

### 🛠️ System Requirements
* **GPU:** NVIDIA Graphics Card (Compute Capability 5.0+).
* **Drivers:** CUDA 12.4 or newer.
* **OS:** Windows 10/11 or Linux.

```

---

### Page 2: **Installation.md** (Installation & Build Guide)

```markdown
# Installation and Build Guide

### Prerequisites
1. **Visual Studio 2022** (with "Desktop development with C++").
2. **NVIDIA CUDA Toolkit 12.4**.
3. **External Libraries:**
   * OpenSSL 3.0 (required for Host functions).
   * Vulkan SDK (optional, for future compatibility).

### Building (Windows)
1. Open the solution file `CudaHighPerformanceApp.sln`.
2. Ensure `CUDA 12.4.props` is correctly imported in the `.vcxproj` file.
   * *Note:* The project uses the `v143` Platform Toolset.
3. Select the **Release | x64** configuration.
4. Click **Build Solution**.

### Troubleshooting
* **Error: `nvcc exited with code 1`**: This occurs if the CUDA compiler tries to process incompatible C++ headers (like OpenSSL).
  * **Solution:** Ensure that the `mode_akm.h` file has the `#ifndef __CUDACC__` guard active to hide host-only logic from NVCC.

```

---

### Page 3: **Usage-Guide.md** (Modes & Commands)

```markdown
# Modes of Operation

GpuCracker is modular. Select the desired mode using the `--mode` argument.

## 1. Mnemonic Mode (BIP39)
Generates and checks mnemonic phrases.
* **Command:** `--mode mnemonic`
* **Key Options:**
  * `--words 12`: Phrase length (12, 15, 18, 24).
  * `--mnemonic-order`:
    * `random`: Completely random seeds.
    * `sequential`: Numerical increment (+1).
    * `schematic`: Repetitive patterns.

## 2. AKM Mode (Puzzle)
Specialized for finding private keys within a specific bit range (Bitcoin Puzzle).
* **Command:** `--mode akm`
* **Key Options:**
  * `--akm-bit 71`: Sets the target bit (searches range $2^{70}$ to $2^{71}-1$).
  * `--profile auto-linear`: Automatic search strategy.
  * `--continue HEX`: Resumes search from a specific offset (e.g., `502A...`).

## 3. Check Mode (Scanner)
Validates external inputs (files, Python scripts, etc.).
* **Command:** `--mode check`
* **Sources:**
  * `--file seeds.txt`: Reads line-by-line.
  * `--exec "python script.py"`: Pipes output from another program in real-time.
  * `--entropy-str "my_pass"`: Checks a single string.

## 4. Brainwallet (AI & Standard)
Generates passwords based on dictionaries or AI models.
* **Command:** `--brainwallet MODE`
* **Modes:**
  * `clever`: Uses `word_ai.txt` to learn and generate similar words (Markov Chains).
  * `random`, `alpha`, `num`, `hex`.

```

---

### Page 4: **Performance-Tuning.md** (Optimization)

```markdown
# GPU Performance Tuning

GpuCracker allows fine-tuning of the CUDA kernel to maximize VRAM and CUDA core utilization.

### Critical Parameters
* `--blocks N`: Number of CUDA blocks (e.g., 1024, 2048, 16384).
* `--threads N`: Threads per block (e.g., 256, 512, 1024).
* `--points N`: Hashes calculated per thread (Loop Unrolling).

### Optimization Strategy
1. **Low-End Cards (Low VRAM):**
   * Use fewer blocks (`--blocks 512`) and moderate points (`--points 128`).
2. **High-End Cards (RTX 30xx/40xx):**
   * Maximize blocks (`--blocks 4096+`) and use high points (`--points 512`).
3. **GTX 1060 Example:**
   * Optimal settings found: `--blocks 1028 --threads 1028 --points 512` (~14.6 T/s).

### Smart Tuning
The tool automatically detects your GPU architecture and suggests settings. Look for the `[REC]` (Recommendation) log message at startup.

```
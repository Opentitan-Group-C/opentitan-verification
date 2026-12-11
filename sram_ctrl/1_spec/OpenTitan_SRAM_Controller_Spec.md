# OpenTitan SRAM Controller (`sram_ctrl`) Specification

---

## Spec Notes

| Attribute | Details |
| :--- | :--- |
| **Module Name** | `sram_ctrl` (SRAM Controller) |
| **Project** | OpenTitan |
| **Maintainer** | lowRISC |
| **Target Architecture** | Earl Grey / Darjeeling Top-level Designs |
| **Bus Protocol** | TileLink-Uncached-Lite (TL-UL) |
| **Cryptographic Primitives** | PRINCE Cipher (128-bit key, 64-bit block size in CTR mode), S&P Address Scrambling Network |
| **Document Status** | Final Specification |
| **Classification** | Hardware Technical Specification |

---

## Overview

The OpenTitan SRAM Controller (`sram_ctrl`) provides a secure, managed interface between the system interconnect (TL-UL bus) and physical SRAM memory instances. Beyond simple memory transaction translation, `sram_ctrl` incorporates multi-layered defense-in-depth mechanisms to protect sensitive data, prevent unauthorized code execution, and detect physical or bus-level tampering.

```
                               Processor / System Bus (TL-UL)
                                             │
                                             ▼
                               ┌───────────────────────────┐
                               │   SRAM Controller         │
                               │   (`sram_ctrl`)           │
                               │  - Data/Address Scramble  │
                               │  - Execution Control      │
                               │  - Readback Integrity     │
                               │  - Terminal Hardening     │
                               └─────────────┬─────────────┘
                                             │
                                             ▼
                               ┌───────────────────────────┐
                               │      Physical SRAM        │
                               │    (`prim_ram_1p_adv`)    │
                               └───────────────────────────┘
```

### Key Functions

1. **Memory Access Management**: Translates system TL-UL read, write, and sub-word partial transactions into memory-macro operations.
2. **Data Scrambling**: Encrypts stored data using a lightweight PRINCE cipher operating in Counter (CTR) mode with a 128-bit key and 64-bit nonce derived from the One-Time Programmable (OTP) controller.
3. **Address Scrambling**: Transforms logical addresses into physical SRAM addresses using a Substitution-Permutation (S&P) diffusion network to prevent layout-based physical attacks.
4. **Scrambling Key Rotation**: Manages key requests and renewal handshakes with the OTP controller, blocking SRAM accesses while key derivation is in progress and implicitly wiping prior memory state.
5. **LFSR-Based Memory Initialization**: Overwrites the SRAM memory array with pseudo-random LFSR data (or logical zeros if `SecZeroInit` is set) and valid integrity bits upon reset or software command.
6. **Instruction Execution Control**: Enforces strict hardware and software controls on instruction fetches (`ifetch`) from SRAM to prevent unauthorized code execution.
7. **Readback Integrity Mode**: Performs an optional internal read-after-write comparison to detect silent memory cell degradation or physical fault injection.
8. **Security Hardening & Terminal State**: On detecting bus, ECC, readback, or initialization integrity errors, cryptographically reverses the scrambling nonce, isolates physical memory, asserts a continuous `fatal_error` alert, and latches into an un-clearable terminal state until system reset.

---

## Registers

The `sram_ctrl` register bank spans 44 bytes from offset `0x0` through `0x28`, structured as eleven 32-bit word-aligned registers.

### Register Map Summary

| Offset | Register Name | Reset Default | Reset Mask | Access Type | Description & Lock Gating |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0x0` | `ALERT_TEST` | `0x80000000` | `0x80000001` | `wo` / `rw0c` | Alert Test Register (self-locked via bit 31 `regwen`) |
| `0x4` | `STATUS` | `0x00000000` | `0x000001FF` | `ro` | SRAM status and terminal error flags |
| `0x8` | `EXEC_REGWEN` | `0x00000001` | `0x00000001` | `rw0c` | Write-once lock register for `EXEC` |
| `0xC` | `EXEC` | `0x00000009` | `0x0000000F` | `rw` | SRAM instruction execution enable (gated by `EXEC_REGWEN`) |
| `0x10` | `CTRL_REGWEN` | `0x00000001` | `0x00000001` | `rw0c` | Write-once lock register for `CTRL` |
| `0x14` | `CTRL` | `0x00000000` | `0x00000003` | `wo` | SRAM control commands (gated by `CTRL_REGWEN`) |
| `0x18` | `SCR_KEY_ROTATED` | `0x00000009` | `0x0000000F` | `rw1c` | Clearable sticky scrambling key request status |
| `0x1C` | `READBACK_REGWEN` | `0x00000001` | `0x00000001` | `rw0c` | Write-once lock register for `READBACK` |
| `0x20` | `READBACK` | `0x00000009` | `0x0000000F` | `rw` | Readback security enable (gated by `READBACK_REGWEN`) |
| `0x24` | `RMW_INTG_CHECK_REGWEN` | `0x00000001` | `0x00000001` | `rw0c` | Write-once lock register for `RMW_INTG_CHECK` |
| `0x28` | `RMW_INTG_CHECK` | `0x00000009` | `0x0000000F` | `rw` | RMW integrity check enable (gated by `RMW_INTG_CHECK_REGWEN`) |

---

### Detailed Register Specifications

#### 1. `ALERT_TEST` (Offset: `0x0`)
Allows firmware to test alert propagation to the system alert handler by injecting a synthetic `fatal_error` event.

| Bits | Type | Reset | Name | Description |
| :--- | :--- | :--- | :--- | :--- |
| 31 | `rw0c` | `0x1` | `regwen` | Write 0 to disable alert testing until reset. Once cleared, writes to `fatal_error` are ignored. |
| 30:1 | — | — | *Reserved* | Reserved; reads as zero, writes ignored. |
| 0 | `wo` | `0x0` | `fatal_error` | Write 1 to trigger a single `fatal_error` alert event. |

#### 2. `STATUS` (Offset: `0x4`)
Reports real-time operational status (key derivation and memory initialization) and latched terminal fault flags.

| Bits | Type | Reset | Name | Description |
| :--- | :--- | :--- | :--- | :--- |
| 31:9 | — | — | *Reserved* | Reserved; reads as zero. |
| 8 | `ro` | `0x0` | `RMW_INTG_ERROR` | Set to 1 if integrity check of read data during sub-word RMW fails. Triggers `fatal_error`. Terminal. |
| 7 | `ro` | `0x0` | `SRAM_ALERT` | Set to 1 if a multi-bit encoding error is detected inside the RAM macro. Triggers `fatal_error`. Terminal. |
| 6 | `ro` | `0x0` | `READBACK_ERROR` | Set to 1 if an SRAM readback verification check fails. Triggers `fatal_error`. Terminal. |
| 5 | `ro` | `0x0` | `INIT_DONE` | Set to 1 when hardware memory initialization (`CTRL.INIT`) completes. |
| 4 | `ro` | `0x0` | `SCR_KEY_SEED_VALID` | Set to 1 if scrambling key was derived from a valid seed in OTP. |
| 3 | `ro` | `0x0` | `SCR_KEY_VALID` | Set to 1 when a valid scrambling key/nonce has been obtained from OTP. |
| 2 | `ro` | `0x0` | `ESCALATED` | Set to 1 if an escalation request was received. Resets scrambling keys and blocks memory. Terminal. |
| 1 | `ro` | `0x0` | `INIT_ERROR` | Set to 1 if hardware initialization counter reaches an invalid state. Triggers `fatal_error`. Terminal. |
| 0 | `ro` | `0x0` | `BUS_INTEG_ERROR` | Set to 1 if a fatal bus integrity fault occurs on TL-UL host interface. Triggers `fatal_error`. Terminal. |

#### 3. `EXEC_REGWEN` & `EXEC` (Offsets: `0x8`, `0xC`)
Governs instruction execution (`ifetch`) permissions from SRAM.

- `EXEC_REGWEN.EXEC_REGWEN` (Bit 0, `rw0c`, reset `0x1`): Write 0 to lock `EXEC` register until reset.
- `EXEC.EN` (Bits 3:0, `rw`, reset `0x9`): Multi-bit boolean. When `otp_en_sram_ifetch_i` = `kMultiBitBool8True`, write `kMultiBitBool4True` (`0x6`) to enable instruction fetches.

#### 4. `CTRL_REGWEN` & `CTRL` (Offsets: `0x10`, `0x14`)
Dispatches scrambling key renewal and triggers memory initialization.

- `CTRL_REGWEN.CTRL_REGWEN` (Bit 0, `rw0c`, reset `0x1`): Write 0 to lock `CTRL` register until reset.
- `CTRL.INIT` (Bit 1, `wo`, reset `0x0`): Write 1 to trigger LFSR memory initialization.
- `CTRL.RENEW_SCR_KEY` (Bit 0, `wo`, reset `0x0`): Write 1 to request a new scrambling key and nonce from OTP. If both `RENEW_SCR_KEY` and `INIT` are written simultaneously, key renewal executes first.

#### 5. `SCR_KEY_ROTATED` (Offset: `0x18`)
Provides a sticky status acknowledgement flag for software key rotation tracking.

- `SCR_KEY_ROTATED.SUCCESS` (Bits 3:0, `rw1c`, reset `0x9`): Multi-bit boolean. Software writes `kMultiBitBool4True` (`0x6`) to clear prior to key request; reading `kMultiBitBool4True` confirms a new key was received.

#### 6. `READBACK_REGWEN` & `READBACK` (Offsets: `0x1C`, `0x20`)
Enables automatic read-after-write memory verification.

- `READBACK_REGWEN.READBACK_REGWEN` (Bit 0, `rw0c`, reset `0x1`): Write 0 to lock `READBACK` register until reset.
- `READBACK.EN` (Bits 3:0, `rw`, reset `0x9`): Multi-bit boolean. Write `kMultiBitBool4True` (`0x6`) to enable readback checks. Fail-safe decoding treats any value other than `0x9` (`kMultiBitBool4False`) as enabled.

#### 7. `RMW_INTG_CHECK_REGWEN` & `RMW_INTG_CHECK` (Offsets: `0x24`, `0x28`)
Enables data integrity verification prior to sub-word write merging.

- `RMW_INTG_CHECK_REGWEN.RMW_INTG_CHECK_REGWEN` (Bit 0, `rw0c`, reset `0x1`): Write 0 to lock `RMW_INTG_CHECK` register until reset.
- `RMW_INTG_CHECK.EN` (Bits 3:0, `rw`, reset `0x9`): Multi-bit boolean. Write `kMultiBitBool4True` (`0x6`) to enable RMW integrity checks. Fail-safe decoding treats any value other than `0x9` as enabled. Must be enabled only after SRAM initialization.

---

## Interfaces and Signals

### Clock and Reset Signals

| Signal Name | Width | Direction | Description |
| :--- | :--- | :--- | :--- |
| `clk_i` | 1 | Input | Main system clock source. |
| `rst_ni` | 1 | Input | Active-low system reset signal. |
| `clk_otp_i` | 1 | Input | OTP controller clock source (for key request interface). |
| `rst_otp_ni` | 1 | Input | Active-low OTP reset signal. |

### Bus Interfaces (TL-UL)

| Interface Name | Protocol | Type | Description |
| :--- | :--- | :--- | :--- |
| `regs_tl_i` / `regs_tl_o` | TL-UL | Slave | Register bank interface for CSR access. |
| `ram_tl_i` / `ram_tl_o` | TL-UL | Slave | Memory access interface for SRAM read/write transactions. |

### Hardware Parameters (Generics)

| Parameter Name | Type / Default | Description |
| :--- | :--- | :--- |
| `InstrExec` | `bit` (default `1'b1`) | Hardware build option. If `0`, instruction execution from this SRAM instance is permanently disabled. |
| `SecZeroInit` | `bit` (default `1'b0`) | Hardware build option. If `1`, initialization writes logical zeros instead of LFSR pseudo-random patterns. |
| `MemSizeWidth` | `int` | Bit-width required to address the configured physical SRAM depth. |
| `DataWidth` | `int` (default `32`) | Width of the data bus (excluding integrity bits). |

### Inter-Module Signals

| Signal Name | Width | Direction | Connected Block | Description |
| :--- | :--- | :--- | :--- | :--- |
| `sram_otp_key_i` | struct | Input | OTP Controller | Key response struct containing 128-bit key, 64-bit nonce, key seed valid bit, and ack. |
| `sram_otp_key_o` | struct | Output | OTP Controller | Key request struct containing req signal. |
| `lc_escalate_en_i` | 4 (mbi) | Input | Lifecycle Controller | Multibit lifecycle escalation signal. When active, wipes keys and locks SRAM. |
| `lc_hw_debug_en_i` | 4 (mbi) | Input | Lifecycle Controller | Multibit debug enable signal for lifecycle execution gating. |
| `otp_en_sram_ifetch_i` | 8 (mbi) | Input | OTP Controller | Multibit execution policy signal from OTP configuration. |
| `alert_rx_i` | struct | Input | Alert Handler | Alert receiver interface (ping/ack handshake). |
| `alert_tx_o` | struct | Output | Alert Handler | Alert transmitter interface (`fatal_error` trigger). |

---

## Features List

### Feature 1: Lightweight Scrambling Mechanism Based on the PRINCE Cipher
- **Data Scrambling**: Uses PRINCE cipher in CTR mode with a 128-bit key and 64-bit nonce.
- **Address Scrambling**: Transforms logical addresses to physical SRAM macro addresses via a Substitution-Permutation (S&P) network.
- **Bijection Guarantee**: Address transformation is strictly 1-to-1 over the valid memory space, preventing aliasing.

### Feature 2: Key Request Logic for Lightweight Memory/Address Scrambling
- **OTP Handshake**: Requests fresh 128-bit keys and 64-bit nonces over dedicated inter-module interface.
- **Access Blocking**: Automatically blocks incoming memory transactions while a key request is pending.
- **Implicit Wipe**: Re-keying changes cipher state, effectively scrubbing access to previous physical SRAM contents.

### Feature 3: Alert Sender and Checking Logic for Bus Integrity Failures
- **TL-UL Integrity Check**: Verifies incoming TL-UL control, address, and write-data integrity bits.
- **Status & Alert**: Sets `STATUS.BUS_INTEG_ERROR` and triggers a continuous `fatal_error` alert.
- **One-Hot Lock Protection**: Validates register write-enable one-hot checks, firing alerts on corruption.

### Feature 4: LFSR-Based Memory Initialization
- **Pseudo-Random Filling**: Overwrites SRAM with deterministic LFSR data and valid integrity bits upon reset or software request (`CTRL.INIT`).
- **Zero-Init Option**: Supports `SecZeroInit = 1` configuration for memories requiring logical zero initialization.
- **Priority Handling**: Key renewal requests take automatic precedence over initialization commands.

### Feature 5: Access Controls to Allow / Disallow Code Execution from SRAM
- **Static Hardware Parameter**: `InstrExec = 0` permanently blocks instruction fetches at synthesis time.
- **OTP Policy Gating**: `EN_SRAM_IFETCH` OTP setting selects whether execution permission is governed by software (`EXEC` CSR) or lifecycle state (`HW_DEBUG_EN`).
- **Data Access Independence**: Denying instruction execution does not restrict normal data reads or writes.

### Feature 6: Security Hardening When Integrity Error Has Been Detected
- **Nonce Reversal**: Cryptographically reverses PRINCE CTR nonce upon any integrity fault detection.
- **Memory Isolation**: Blocks all subsequent read and write transactions at the physical RAM macro interface.
- **Latched Terminal State**: Continuously asserts `fatal_error` alert and remains locked until a hardware reset.

### Feature 7: Optional Memory Readback Mode for Detecting Memory Integrity Errors
- **Read-After-Write Verification**: Automatically performs an internal readback and comparison following every write operation.
- **Error Reporting**: Sets `STATUS.READBACK_ERROR` and raises `fatal_error` alert on mismatch.
- **Configuration Lock**: One-time lock register (`READBACK_REGWEN`) prevents runtime disabling of readback checks.

---

## Open Questions

1. **Multi-Initiator Contention During Initialization**: How does `sram_ctrl` handle simultaneous TL-UL memory access attempts from multiple hardware initiators (e.g., CPU and DMA) while an LFSR initialization sequence (`CTRL.INIT`) is actively executing? Is error response or wait-state assertion standard across all top-level targets?
2. **Post-Silicon Fault Injection Testability**: Since terminal security hardening cryptographically reverses the nonce and isolates the RAM macro permanently until reset, what dedicated test hooks exist for post-silicon validation of nonce reversal without requiring a full chip power-cycle?
3. **Physical vs Logical Zero Footprint under `SecZeroInit`**: When `SecZeroInit = 1`, logical data reads back as zero through the descrambler. What is the physical bit pattern written into the RAM cells, and does physical scrambling still apply to zero-initialized arrays?
4. **Latency Overhead of Readback Mode**: Enabling Readback Mode forces an internal read transaction after every write. What is the precise throughput penalty on back-to-back sub-word write bursts, and does it introduce pipeline stalls on the TL-UL bus adapter?
5. **RMW Integrity Check on Uninitialized Arrays**: `RMW_INTG_CHECK` reads existing memory data to recompute integrity before sub-word writes. If software attempts a sub-word write before calling `CTRL.INIT`, how does the controller differentiate between uninitialized memory noise and a genuine fault injection attack?

---

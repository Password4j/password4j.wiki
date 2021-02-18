In this page you will find advices on which configuration is better.

# Overview
| Algorithm | Should I use it? | CPU resistant | GPU/[ASIC](https://en.wikipedia.org/wiki/Application-specific_integrated_circuit) resistant | [FPGA](https://en.wikipedia.org/wiki/Field-programmable_gate_array) resistant | [SCA](https://en.wikipedia.org/wiki/Side-channel_attack) resistant | [TMTO](https://en.wikipedia.org/wiki/Space%E2%80%93time_tradeoff) resistant |
|-|-|-|-|-|-|-|
| **Message Digest** | :x: | :x: | :x: | :x: | :x: | :x: |
| **PBKDF2** | :x: | ✅  | :x: | :x: | :x: | :x: |
| **bcrypt** | :x:  | ✅  | ✅  | :x: | :x: | :x: |
| **scrypt** |  ✅ | ✅  | ✅  | ✅  | :x: | :x: |
| **Argon2** | ✅ | ✅  |✅   | ✅  | ✅ (`d`, `id`) | ✅ (`i`, `id`) |

# PBKDF2


# Message Digest
Never use it. It is shipped in this library for backward-compatibility.
In this page you will find advices on which configuration is better.

# Overview
| Algorithm | Should I use it? | CPU resistant | GPU/[ASIC](https://en.wikipedia.org/wiki/Application-specific_integrated_circuit) resistant | [FPGA](https://en.wikipedia.org/wiki/Field-programmable_gate_array) resistant | [SCA](https://en.wikipedia.org/wiki/Side-channel_attack) resistant | [TMTO](https://en.wikipedia.org/wiki/Space%E2%80%93time_tradeoff) resistant |
|-|-|-|-|-|-|-|
| **Message Digest** | :x: | :x: | :x: | :x: | :x: | :x: |
| **PBKDF2** | :x: | ✅  | :x: | :x: | :x: | :x: |
| **bcrypt** | 🟡   | ✅  | ✅  | :x: | :x: | ✅ |
| **scrypt** |  ✅ | ✅  | ✅  | 🟡   | :x: | :x: |
| **Argon2** | ✅ | ✅  |✅   | ✅  | ✅ (`d`, `id`) | ✅ (`i`, `id`) |

# PBKDF2
### Algorithm
If your JVM supports it, use SHA-512 or SHA-256 if not present.

In order to check the supported algorithms by your JVM you can use `AlgorithmFinder.getAllPBKDF2Variants()`
```java
AlgorithmFinder.getAllPBKDF2Variants().forEach(System.out::println);

// PBKDF2WithHmacSHA1
// PBKDF2WithHmacSHA224
// PBKDF2WithHmacSHA256
// PBKDF2WithHmacSHA384
// PBKDF2WithHmacSHA512
```
### Iterations
Always use a number greater or equals than 10000.

### Length
At least 256 bytes. If your algorithm produces more bytes, use a greater or equals number (_e.g._ SHA-512 produces 512 bytes so length should be at least 512).

### Responsiveness
If your application requires `n` milliseconds in order to hash a password and you don't know how many iterations to use, you can use the `SystemChecker` tool.
```java
long n = 100;
BenchmarkResult<PBKDF2Function> result = SystemChecker.benchmarkPBKDF2(n, Hmac.SHA512, 512);

int numberOfIterations = result.getPrototype().getIterations(); // 48750
long realElapsed = result.getElapsed() // 89
```
In this example a PBKDF2 implementation that hashes a password (Shannon Entropy Index = 4.80) with SHA-512 in less than 100 milliseconds must have at most 48750 iterations. The real elapsed time for this configuration is 89 milliseconds.

# bcrypt
### Minor version
Always use minor `b`.

Version `a` mis-handles characters with the 8th bit set, `x` was used by system administrators to mark those bad hashes and `y` is used for the fixed version of the algorithm. `b` solves issues with password with more than 255 characters.

### Rounds
We always recommend at least 10 rounds.

### Responsiveness
If your application requires `n` milliseconds in order to hash a password and you don't know how many rounds to use, you can use the `SystemChecker` tool.
```java
long n = 300;
BenchmarkResult<BCryptFunction> result = SystemChecker.benchmarkBcrypt(n);

int numberOfIterations = result.getPrototype().getLogarithmicRounds(); // 12
long realElapsed = result.getElapsed() // 247
```
In this example a bcrypt implementation that hashes a password (Shannon Entropy Index = 4.80) in less than 300 milliseconds must have at most 12 rounds. The real elapsed time for this configuration is 247 milliseconds.



# Message Digest
Never use it. It is shipped in this library for backward-compatibility.
**PBKDF2** (Password-Based Key Derivation Function 2) is a key derivation function with a sliding computational cost, used to reduce vulnerabilities to brute force attacks.

## How to hash passwords
Hashing passwords with PBKDF2 can be done quite easily.
```java
Hash hash = Password.hash(plainTextPassword).withPBKDF2();

hash.getResult(); // $3$42949672960256$YWJj$/WTQfTTc8Hg8GlplP0LthpgdElUG+I3MyuvK8MI4MnQ=
```
This approach takes the parameters <sup>see [Parameters section](#Parameters)</sup> from `psw4j.properties` file.
However it's possible to define parameters, salt and pepper programmatically.

### Define PBKDF2 parameters
You can define an singleton instance of PBKDF2 with 1000 iterations and SHA-512 as HMAC as a pseudorandom function that produces a key length of 256

```java
PBKDF2Function myPBKDF2 = PNKDF2Function.getInstance(Hmac.SHA512, 1000, 256);

Hash hash = Password.hash(plainTextPassword).with(myPBKDF2);

```
The HMAC is defined via `com.password4j.types.Hmac` enum. In case your JVM does not support a specific HMAC declared in this enum a `UnsupportedOperationException` is thrown.
On the other hand, if you want to use a HMAC function not listed in the enum, you can specify it as a `String`

```java
PBKDF2Function myPBKDF2 = PNKDF2Function.getInstance("HAVAL", 1000, 256);

Hash hash = Password.hash(plainTextPassword).with(myPBKDF2);

```
### Define salt

## How to check the hash

## How to update the hash

## Parameters
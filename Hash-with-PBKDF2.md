**PBKDF2** (Password-Based Key Derivation Function 2) is a key derivation function with a sliding computational cost, used to reduce vulnerabilities to brute force attacks.

## Create a PBKDF2 instance
This instance stores in an object the configuration for PBKDF2. It could be used to hash directly a password but it is not recommended.

In order to create a singleton instance:
```java
Hmac algorithm = Hmac.SHA256;
int iterations = 1000;
int keyLength = 512;

PBKDF2Function pbkdf2 = PBKDF2.getInstance(algorithm, iterations, 512);
```
The instances are always cached and identified uniquely by their parameters (algorithm, number of iterations and length of the derived key).

Here it is a short description of each argument:
<table>
  <tr>
    <td><b>algorithm</b></td>
    <td>The <i>hash-based message authentication code</i> (HMAC) to be applied to the password and the salt</td>
  </tr>
  <tr>
    <td><b>iterations</b></td>
    <td>How many times the process is repeated</td>
  </tr>
  <tr>
    <td><b>length</b></td>
    <td>The length of the derived key</td>
  </tr>
</table>

## Hash the password
This instance can be used like this
```java
Hash hash = Password.hash("password").with(pbkdf2);

storeHash(hash.getResult());
storeSalt(hash.getSalt());
```
In this case the salt is randomly auto generated and has a length of 64 bytes by default.

### Add Salt
Optionally you can use a custom salt
#### Random salt
You can specify the length of the random salt:
```java
int saltLength = 128;

Hash hash = Password.hash("password")
                    .addRandomSalt(saltLength)
                    .with(pbkdf2);
```
#### Specify salt
```java
String salt = "my salt";

Hash hash = Password.hash("password")
                    .addSalt(salt)
                    .with(pbkdf2);
```

### Add Pepper
Optionally you can use a custom pepper
```java
String pepper = "my pepper";

Hash hash = Password.hash("password")
                    .addPepper(pepper)
                    .with(pbkdf2);
```
The pepper is always prepended to the password.

## With configuration file
In order to avoid code duplication and make more readable the code, you can define the parameters in the `psw4j.properties` file
```properties
hash.pbkdf2.algorithm=SHA256
hash.pbkdf2.iterations=64000
hash.pbkdf2.length=256
```
and invoke the hash function like this:
```java
Password.hash("password").withPBKDF2();
```
Parameters are read from the `psw4j.properties` file and there's no need to explicit them in your code.
This also make the configuration portable in different systems.
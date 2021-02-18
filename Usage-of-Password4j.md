Password4j uses 3 _verbs_:
* `hash` in order to hash a plain text password
* `check` in order to check and hash against a plain text password
* `update` in order to update an hash after it is checked.

A possible statement is 

```java
Hash hash = Password.hash(plaintTextPassword)
                    .addNewRandomSalt()
                    .addPepper(somePepper)
                    .withSCrypt();       
```
which hashes a `plainTextPassword` with [scrypt](Scrypt) prepending `somePepper` and adding a randomly generated salt.

Aside from indentation, this is just a **one line of Java code!**

For more information about Password4j statements, [see here](Statements).

## The Hash object
 
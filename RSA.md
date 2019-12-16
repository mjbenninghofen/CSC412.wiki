## RSA
This is a public key system where the encryption key differs from the decryption key. If you encrypt with the public key you can only decrypt with the private key and vice versa. There is an example of this code running in [cipherDriver.py](https://github.com/mjbenninghofen/CSC412/blob/61e8fc62f20ac230dcefe750442bd8ca793db4c6/cipherDriver.py#L70).

[makeKeys](https://github.com/mjbenninghofen/CSC412/blob/61e8fc62f20ac230dcefe750442bd8ca793db4c6/Cipher/RSA.py#L14):
makeKeys is the heart of this RSA implementation. It creates both the public and private keys based on two primes q and p. First, n and phi are calculated. Phi is used here rather than Carmichael's Totient function simply because it is easier to write and the potential for oversized values (d > λ(n)) is not a great concern. Then a random prime between 1 and phi is generated and the multiplicative inverse of that prime mod phi is calculated using the extendedEuclidean algorithm. The public key is packaged up as a tuple containing e and n, and the private key with d and n. This is because of the call to getAllPrimes. phi is a very large number when and realistic values for p and q are used, so getting all the primes up to phi is very inefficient.

[makeKeysFast](https://github.com/mjbenninghofen/CSC412/blob/61e8fc62f20ac230dcefe750442bd8ca793db4c6/Cipher/RSA.py#L32):
makeKeysFast is an improvement on my naive first approach in which all the primes less than phi were calculated. Instead of that, a random value less that phi is created and tested to be prime, this is repeated until a prime is found. makeKeys took about 10 seconds using the testing values in cipherDriver.py, this takes less than half a second on my machine.

[encrypt](https://github.com/mjbenninghofen/CSC412/blob/61e8fc62f20ac230dcefe750442bd8ca793db4c6/Cipher/RSA.py#L52):
encrypt simply takes the key and n and takes each character of the given plaintext to the keyth power mod n using Python's (awesome) powermod function.

[decrypt](https://github.com/mjbenninghofen/CSC412/blob/61e8fc62f20ac230dcefe750442bd8ca793db4c6/Cipher/RSA.py#L66):
decrypt works the same way as encrypting but the values are converted to characters and appended to a string instead.
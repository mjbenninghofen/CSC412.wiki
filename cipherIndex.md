# Cipher
This module has classical ciphers like affine and Vigenere ciphers, as well as a simplified version of the DES which is guaranteed to protect your messages from attackers and an implementation of the RSA.

### Cipher
cipher.py contains the affine, Vigenere, and ADFGX systems.

The easiest way to see how to use this module is to check out this [EXAMPLE](https://github.com/mjbenninghofen/CSC412/blob/master/cipherDriver.py) which doubles as a test file for all functions in the module.

#### [affineEncrypt(a, b, plaintext)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/Cipher/cipher.py#L4):
affineEncrypt uses the equation `ax + b = c` to obscure the given message. Each character in the plaintext is used as the x value in that equation, resulting in c, a character of the ciphertext.

#### [affineDecrypt(a, b, plaintext)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/Cipher/cipher.py#L18):
affineDecrypt uses the inverse of the equation for encryption: `a_inverse * c - b = x`. This is again applied to all characters in the ciphertext to create the plaintext.

#### [vigenereEncrypt(plaintext, key)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/Cipher/cipher.py#L66):
The Vigenere cipher is fairly simple, but definitely a step up in security from the affine cipher. Instead of applying the same function to each character of the plaintext, a different offset is used for each by using a string as a key rather than two values. For example:
    key = secure
    plaintext = thisisasecretmessage

    The key is repeated as many times as required to be the length of the plaintext:
        securesecuresecurese
        thisisasecretmessage

    Then each value of the key is added to the corresponding plaintext value to create the ciphertext value:
        securesecuresecurese
        thisisasecretmessage +
      = llkmzwswgwiilqgmjeyi

#### [vigenereDecrypt](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/Cipher/cipher.py#L83):
The decryption for the Vigenere cipher is the inverse of the encryption, subtracting the key value from the ciphertext value to form the plaintext value.

### One time pads:
The following functions are used in pseudo-random bit generation for one time pads:

#### [BBS(p, q, s, numBytes](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/Cipher/cipher.py#L37):
This is the Blum Blum Shub algorithm which generates a pseudo-random string of bits numBytes * 8 bits long. It does so by creating `m = p * q` where p and q are two large primes, and using m in the equation s = (s * s) % m. The parity of this s value is then used to determine if a 1 or a 0 will be appended to the pseudo-random bitstring.

#### [xor(plaintext, bitstring)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/Cipher/cipher.py#L51):
This function xor's each character of the given plaintext with 8 bits of the given bitstring. This actually creates the ciphertext in a one time pad encryption.

#### [parityOf(x)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/Cipher/cipher.py#L59):
parityOf returns the parity of x, 1 if odd, 0 if even.

### [ADFGX](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/Cipher/cipher.py#L101):
I wrote a class for ADFGX because there is a matrix that can be reused from within one instance of the encryption system. The constructor creates this matrix and then the encrypt and decrypt functions will use it.
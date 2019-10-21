# CrypMath
This is not a math library for your favorite gang, it's really for cryptography, but because there are already so many libraries called crypto or cryptography I wanted to come up with a unique name.

This, like all the code on this repository, is written in Python3. I can promise nothing if other versions of Python are used.

### Basic
Basic is a module in the CrypMath package, it contains - as you may have guessed - basic math functions which are none the less valuable for cryptography.

The easiest way to see how to use this module is to check out this [EXAMPLE](https://github.com/mjbenninghofen/CSC412/blob/master/mathDriver.py) which doubles as a test file for all functions in the module.

#### int gcd(int A, int B):
Greatest common divisor returns the greatest value which divides both A and B. This is useful for finding whether A and B are relatively prime, in that case the greatest common divisor is one.

#### bezoutA, bezoutB, gcd, quotient1, quotient2 extendedEuclids(int A, int B):
Extended Euclids is used to find the GCD and multiplicative inverse of A mod B on paper, not spectacularly efficient for computers. The bezout coefficients are x and y in the equation `Ax + By = d` where `GCD(A, B) = d`. BezoutA is also the modular inverse of A mod B.
# CrypMath
This is not a math library for your favorite gang, it's really for cryptography, but because there are already so many libraries called crypto or cryptography I wanted to come up with a unique name.

This, like all the code on this repository, is written in Python3. I can promise nothing if other versions of Python are used.

### Basic
Basic is a module in the CrypMath package, it contains - as you may have guessed - basic math functions which are none the less valuable for cryptography.

The easiest way to see how to use this module is to check out this [EXAMPLE](https://github.com/mjbenninghofen/CSC412/blob/master/mathDriver.py) which doubles as a test file for all functions in the module.

#### [gcd(A, B)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/basic.py#L9):
Greatest common divisor returns the greatest value which divides both A and B. This is useful for finding whether A and B are relatively prime, in that case the greatest common divisor is one.

#### [extendedEuclids(A, B)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/basic.py#L28):
Extended Euclids is used to find the GCD and multiplicative inverse of A mod B on paper, not spectacularly efficient for computers. The bezout coefficients are x and y in the equation `Ax + By = d` where `GCD(A, B) = d`. BezoutA is also the modular inverse of A mod B.

#### [modInverse(a, n)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/basic.py#L62):
modInverse finds the multiplicative inverse of a (mod n) in a more efficent way that the Extended Euclidean algorithm above.

#### [primeFactorization(n)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/basic.py#L81):
primeFactorization returns a list of prime factors for the given input. It does this in a similarly to how I do it on paper, first by dividing by 2 until it is odd, then going up the integers starting at 3 until some value is found that will divide the remaining value evenly. There may be a more efficient way to do this, as the only optimization that I made was to only go up to sqrt(n) + 1 while searching for factors.

#### [fermatTotient(n)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/basic.py#L103):
Fermat's totient or phi(n) is the number of positive integers less than n which are relatively prime to n. I use it in my isPrimitiveRoot function, but it can be used for lots of things.

#### [isPrime(n, k)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/basic.py#L130):
isPrime is based off Fermat's factoring algorithm, it uses Fermat's little theorem, a^(p-1) is congruent to 1 (mod p) to determine if n is probably prime or not. k is the number of random values to test against, where they will be x in this equation:
    x^(n-1) % n = 1
if that is true, then n is probably prime, however, that will be repeated with k different values between 1 and n-1 to be more confident in the answer. I have done it this way so that later, when none of my code works, I can blame it on this. Good Luck!

#### [randomPrime(b)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/basic.py#L152):
randomPrime finds a random prime between 2^(b)-1 and 2^(b+1)-1. These bounds are guaranteed to be odd, so we can iterate through the values by two to skip all the even numbers. To ensure that the returned value is not just the first prime that is encountered, a list of all primes between the bounds is formed and then chosen from randomly.

#### [getAllPrimes(b)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/basic.py#L168):
getAllPrimes is the same algorithm from above, but it returns a list of all positive primes less than b.

#### [isPrimitiveRoot(a, n, doPrint)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/basic.py#L188):
isPrimitiveRoot determines if a is a primitive root of n. There is an optional argument to print an outline of the algorithm as it goes. First, phi(n) is calculated and the prime factorization of that value is found.
Next, a^(p) % n where p is phi(n) / a prime factor of phi(n) for each unique prime factor.
Finally, if a^(p) % n is equal to 1 we know that a is not a primitive root (mod n). If, on the other hand, none of the unique prime factors result in this outcome, a is a primitive root (mod n).

#### [isSquare(n)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/basic.py#L215):
Returns true if the given value is a square.

### [Chinese Remainder](https://github.com/mjbenninghofen/CSC412/blob/master/CrypMath/chineseRemainder.py):
There are certain things whose number is unknown. If we count them by threes, we have two left over; by fives, we have three left over; and by sevens, two are left over. How many things are there?

Originally this question was posed by Sunzi, a Chinese mathematician  in the 3rd century.

This function answers that question.

### Factoring
Four factoring algorithms so that you can put Fermat and Pollard in head to head competition.

#### [factor(n, m=0, b=5)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/factoring.py#L4):
This factor function actually contains 3 different algorithms to factor n. Use m to select between them:
m = 0 : Fermat's Factorization Method (default)
m = 1 : Pollard's Rho
m = 2 : Pollard's P-1

#### [SQUFOF(n, k, doPrint=False)](https://github.com/mjbenninghofen/CSC412/blob/673faabfd494bd782fea098d92cee1df5d339857/CrypMath/factoring.py#L62):
Shank's square forms factorization is an improvement on Fermat's Factorization method. It is not the most efficient method, but it is small enough to fit on modest calculators. This implementation is based on the algorithm section of this page: https://en.wikipedia.org/wiki/Shanks%27s_square_forms_factorization
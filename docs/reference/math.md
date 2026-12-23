# Math

[Index](README.md)

`int` and `float` are both 32-bit.

## Constants

| Name | Value | Description |
|---|---|---|
| `pi` | `3.14159265` | The ratio of a circle's circumference to its diameter. |
| `e` | `2.71828183` | Euler's number. |
| `tau` | `6.283185307179586` | A full turn in radians. |
| `inf` | `inf` | Positive infinity. |
| `nan` | `nan` | A quiet NaN. |

```python
print(pi, e)  # 3.1415927 2.7182817
```

## sqrt

```python
def sqrt(x: float) -> float
```

The square root; a ValueError for a negative number.

```python
print(sqrt(16.0))  # 4.0
```

## sin

```python
def sin(x: float) -> float
```

The sine of an angle in radians.

```python
print(sin(0.0))  # 0.0
```

## cos

```python
def cos(x: float) -> float
```

The cosine of an angle in radians.

```python
print(cos(0.0))  # 1.0
```

## tan

```python
def tan(x: float) -> float
```

The tangent of an angle in radians.

```python
print(tan(0.0))  # 0.0
```

## asin

```python
def asin(x: float) -> float
```

The angle whose sine is x, in radians.

```python
print(degrees(asin(1.0)))  # 90.0
```

## acos

```python
def acos(x: float) -> float
```

The angle whose cosine is x, in radians.

```python
print(degrees(acos(0.0)))  # 90.0
```

## atan

```python
def atan(x: float) -> float
```

The angle whose tangent is x, in radians.

```python
print(degrees(atan(1.0)))  # 45.0
```

## atan2

```python
def atan2(y: float, x: float) -> float
```

The angle of the point (x, y) from the x axis, in radians.

```python
print(degrees(atan2(1.0, 1.0)))  # 45.0
```

## hypot

```python
def hypot(x: float, y: float) -> float
```

The distance from (0, 0) to (x, y).

```python
print(hypot(3.0, 4.0))  # 5.0
```

## exp

```python
def exp(x: float) -> float
```

e to the power x.

```python
print(exp(0.0))  # 1.0
```

## log

```python
def log(x: float) -> float
```

The natural logarithm.

```python
print(round(log(e), 2))  # 1.0
```

## floor

```python
def floor(x: float) -> int
```

The largest int not above x.

```python
print(floor(2.7), floor(-2.1))  # 2 -3
```

## ceil

```python
def ceil(x: float) -> int
```

The smallest int not below x.

```python
print(ceil(2.1), ceil(-2.7))  # 3 -2
```

## round

```python
def round(x: float, digits: int = None) -> any
```

x to the nearest int (halves to even, as Python does), or a float with that many digits after the point.

```python
print(round(2.5), round(3.14159, 2))  # 2 3.14
```

## radians

```python
def radians(deg: float) -> float
```

Degrees to radians.

```python
print(radians(180.0))  # 3.1415927
```

## degrees

```python
def degrees(rad: float) -> float
```

Radians to degrees.

```python
print(degrees(pi))  # 180.0
```

## gcd

```python
def gcd(*integers: int) -> int
```

Greatest common divisor.

## lcm

```python
def lcm(*integers: int) -> int
```

Least common multiple.

## factorial

```python
def factorial(n: int) -> int
```

Factorial, with a 32-bit result.

## comb

```python
def comb(n: int, k: int) -> int
```

Binomial coefficient, with a 32-bit result.

## perm

```python
def perm(n: int, k: Optional[int] = None) -> int
```

Ordered selections. Omit k for n factorial.

## isqrt

```python
def isqrt(n: int) -> int
```

Integer square root.

## fabs

```python
def fabs(x: float) -> float
```

Absolute value.

## fma

```python
def fma(x: float, y: float, z: float) -> float
```

Fused multiply-add.

## fmod

```python
def fmod(x: float, y: float) -> float
```

Floating-point remainder with the sign of x.

## remainder

```python
def remainder(x: float, y: float) -> float
```

IEEE remainder.

## modf

```python
def modf(x: float) -> tuple[float, float]
```

Fractional and integral parts.

## trunc

```python
def trunc(x: float) -> int
```

Truncate toward zero.

## copysign

```python
def copysign(x: float, y: float) -> float
```

Magnitude of x with the sign of y.

## frexp

```python
def frexp(x: float) -> tuple[float, int]
```

Mantissa and exponent.

## ldexp

```python
def ldexp(x: float, i: int) -> float
```

Scale by a power of two.

## isclose

```python
def isclose(a: float, b: float, rel_tol: float = 0.000000001, abs_tol: float = 0.0) -> bool
```

Compare within the given tolerances.

## isfinite

```python
def isfinite(x: float) -> bool
```

Tests for a finite number.

## isinf

```python
def isinf(x: float) -> bool
```

Tests for infinity.

## isnan

```python
def isnan(x: float) -> bool
```

Tests for NaN.

## nextafter

```python
def nextafter(x: float, y: float, steps: int = 1) -> float
```

Move toward y by the given number of float32 values.

## ulp

```python
def ulp(x: float) -> float
```

Spacing of float32 values at x.

## cbrt

```python
def cbrt(x: float) -> float
```

Cube root.

## exp2

```python
def exp2(x: float) -> float
```

Two raised to x.

## expm1

```python
def expm1(x: float) -> float
```

exp(x) minus one.

## log1p

```python
def log1p(x: float) -> float
```

Natural log of one plus x.

## log2

```python
def log2(x: float) -> float
```

Base-two logarithm.

## log10

```python
def log10(x: float) -> float
```

Base-ten logarithm.

## dist

```python
def dist(p: list[T], q: list[U]) -> float
```

Euclidean distance between equal length numeric lists.

## fsum

```python
def fsum(iterable: list[T]) -> float
```

Compensated sum of a numeric list.

## prod

```python
def prod(iterable: list[T], start: T = 1) -> T
```

Product of a numeric list and a start value.

## sumprod

```python
def sumprod(p: list[T], q: list[U]) -> any
```

Sum of products from two equal length numeric lists.

## acosh

```python
def acosh(x: float) -> float
```

Inverse hyperbolic cosine.

## asinh

```python
def asinh(x: float) -> float
```

Inverse hyperbolic sine.

## atanh

```python
def atanh(x: float) -> float
```

Inverse hyperbolic tangent.

## cosh

```python
def cosh(x: float) -> float
```

Hyperbolic cosine.

## sinh

```python
def sinh(x: float) -> float
```

Hyperbolic sine.

## tanh

```python
def tanh(x: float) -> float
```

Hyperbolic tangent.

## erf

```python
def erf(x: float) -> float
```

Error function.

## erfc

```python
def erfc(x: float) -> float
```

Complementary error function.

## gamma

```python
def gamma(x: float) -> float
```

Gamma function.

## lgamma

```python
def lgamma(x: float) -> float
```

Natural log of the absolute value of Gamma.

## random

```python
def random() -> float
```

A random float from 0 up to 1.

```python
chance = random()
if chance < 0.25:
    print("rare")
```

## randint

```python
def randint(a: int, b: int) -> int
```

A random int from a to b, both included.

```python
roll = randint(1, 6)
```

## seed

```python
def seed(n: int) -> None
```

Starts the random numbers from n, so they come in the same order each time.

```python
seed(42)
first = randint(1, 100)
```

## randrange

```python
def randrange(start: int, stop: int = 0, step: int = 1) -> int
```

Selects a random member of an integer range.

## getrandbits

```python
def getrandbits(k: int) -> int
```

Up to 31 pseudorandom bits.

## uniform

```python
def uniform(a: float, b: float) -> float
```

A random float between a and b.

## choice

```python
def choice(seq: list[T]) -> T
```

Returns a random list item.

## shuffle

```python
def shuffle(x: list[T]) -> None
```

Shuffles a list in place.

## sample

```python
def sample(population: list[T], k: int) -> list[T]
```

Samples a list without replacement.

## gauss

```python
def gauss(mu: float = 0.0, sigma: float = 1.0) -> float
```

A normally distributed sample.

## normalvariate

```python
def normalvariate(mu: float = 0.0, sigma: float = 1.0) -> float
```

A normally distributed sample.

## expovariate

```python
def expovariate(lambd: float = 1.0) -> float
```

An exponentially distributed sample.

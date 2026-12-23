# Arrays (numpy)

[Index](README.md)

1-D and 2-D arrays of 32-bit floats. Examples on this page assume `import numpy as np`.

## ndarray

An array of 32-bit floats, 1-D or 2-D. Printing it shows array([...]).

```python
a = np.array([1.0, 2.0, 3.0])
print(a.sum())  # 6.0
```

## array_job

A result from an ndarray _async method. Keep this handle until the result is needed.

```python
job = np.array([4.0, 9.0]).sqrt_async()
print(job.result().get(0))  # 2.0
```

## array_job.ready

```python
def ready(self) -> bool
```

Checks an array job without waiting. True means `result()` can collect it. If a worker timed out, `result()` computes the fallback on the ARM9.

```python
job = np.array([4.0, 9.0]).sqrt_async()
print(job.ready())  # True
```

## array_job.result

```python
def result(self) -> ndarray
```

Collects the result, waiting if needed. Repeated calls return the same array.

```python
job = np.array([4.0, 9.0]).sqrt_async()
print(job.result().get(1))  # 3.0
```

## array

```python
def array(data: list[float]) -> ndarray
```

A 1-D array from a list of numbers: array([1.0, 2.0, 3.0]).

```python
a = np.array([1.0, 2.0, 3.0])
print(a)  # array([1.0, 2.0, 3.0])
```

## matrix

```python
def matrix(data: list[list[float]]) -> ndarray
```

A 2-D array from a list of rows: matrix([[1.0, 2.0], [3.0, 4.0]]).

```python
m = np.matrix([[1.0, 2.0], [3.0, 4.0]])
print(m)  # array([[1.0, 2.0], [3.0, 4.0]])
```

## zeros

```python
def zeros(rows: int, cols: int = 1) -> ndarray
```

An array of zeros. One argument makes a 1-D array; two make a 2-D one.

```python
print(np.zeros(3))  # array([0.0, 0.0, 0.0])
print(np.zeros(2, 2))  # array([[0.0, 0.0], [0.0, 0.0]])
```

## ones

```python
def ones(rows: int, cols: int = 1) -> ndarray
```

An array of ones, shaped like `zeros()`.

```python
print(np.ones(3))  # array([1.0, 1.0, 1.0])
```

## full

```python
def full(rows: int, cols: int, value: float) -> ndarray
```

A rows x cols array filled with value.

```python
print(np.full(2, 2, 7.0))  # array([[7.0, 7.0], [7.0, 7.0]])
```

## arange

```python
def arange(start: float, stop: float, step: float = 1.0) -> ndarray
```

A 1-D array from start up to (not including) stop, stepping by step.

```python
print(np.arange(0.0, 1.0, 0.25))  # array([0.0, 0.25, 0.5, 0.75])
```

## linspace

```python
def linspace(start: float, stop: float, count: int) -> ndarray
```

A 1-D array of count numbers evenly spaced from start to stop, both included.

```python
print(np.linspace(0.0, 1.0, 5))  # array([0.0, 0.25, 0.5, 0.75, 1.0])
```

## eye

```python
def eye(n: int) -> ndarray
```

The n x n identity matrix: ones down the diagonal, zeros elsewhere.

```python
print(np.eye(2))  # array([[1.0, 0.0], [0.0, 1.0]])
```

## ndarray.rows

```python
def rows(self) -> int
```

How many rows (the length, for a 1-D array).

```python
m = np.zeros(3, 2)
print(m.rows())  # 3
```

## ndarray.cols

```python
def cols(self) -> int
```

How many columns (1 for a 1-D array).

```python
m = np.zeros(3, 2)
print(m.cols())  # 2
```

## ndarray.size

```python
def size(self) -> int
```

The total number of elements.

```python
m = np.zeros(3, 2)
print(m.size())  # 6
```

## ndarray.ndim

```python
def ndim(self) -> int
```

1 for a vector, 2 for a matrix.

```python
print(np.zeros(3).ndim(), np.zeros(3, 2).ndim())  # 1 2
```

## ndarray.shape

```python
def shape(self) -> tuple[int, int]
```

(rows, cols).

```python
print(np.zeros(3, 2).shape())  # (3, 2)
```

## ndarray.get

```python
def get(self, i: int) -> float
```

The element at flat index i (negative counts from the end).

```python
a = np.array([1.0, 2.0, 3.0])
print(a.get(-1))  # 3.0
```

## ndarray.at

```python
def at(self, row: int, col: int) -> float
```

The element at (row, col).

```python
m = np.matrix([[1.0, 2.0], [3.0, 4.0]])
print(m.at(1, 0))  # 3.0
```

## ndarray.set

```python
def set(self, i: int, value: float) -> None
```

Sets the element at flat index i.

```python
a = np.zeros(3)
a.set(1, 5.0)
print(a)  # array([0.0, 5.0, 0.0])
```

## ndarray.put

```python
def put(self, row: int, col: int, value: float) -> None
```

Sets the element at (row, col).

```python
m = np.zeros(2, 2)
m.put(0, 1, 9.0)
print(m)  # array([[0.0, 9.0], [0.0, 0.0]])
```

## ndarray.reshape

```python
def reshape(self, rows: int, cols: int) -> ndarray
```

The same numbers in a new shape (rows x cols must match the size).

```python
a = np.arange(0.0, 6.0)
print(a.reshape(2, 3).shape())  # (2, 3)
```

## ndarray.copy

```python
def copy(self) -> ndarray
```

A separate copy.

```python
a = np.ones(2)
b = a.copy()
b.set(0, 5.0)
print(a, b)  # array([1.0, 1.0]) array([5.0, 1.0])
```

## ndarray.add

```python
def add(self, other: ndarray) -> ndarray
```

Element-by-element sum; both must be the same shape.

```python
a = np.array([1.0, 2.0])
print(a.add(a))  # array([2.0, 4.0])
```

## ndarray.add_async

```python
def add_async(self, other: ndarray) -> array_job
```

Submits add and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
a = np.full(2, 1, 4.0)
print(a.add_async(a).result().get(0))  # 8.0
```

## ndarray.sub

```python
def sub(self, other: ndarray) -> ndarray
```

Element-by-element difference.

```python
a = np.array([5.0, 7.0])
print(a.sub(np.array([1.0, 2.0])))  # array([4.0, 5.0])
```

## ndarray.sub_async

```python
def sub_async(self, other: ndarray) -> array_job
```

Submits sub and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
a = np.full(2, 1, 4.0)
print(a.sub_async(a).result().get(0))  # 0.0
```

## ndarray.mul

```python
def mul(self, other: ndarray) -> ndarray
```

Element-by-element product (not matrix multiply; use dot for that).

```python
a = np.array([2.0, 3.0])
print(a.mul(a))  # array([4.0, 9.0])
```

## ndarray.mul_async

```python
def mul_async(self, other: ndarray) -> array_job
```

Submits mul and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
a = np.full(2, 1, 4.0)
print(a.mul_async(a).result().get(0))  # 16.0
```

## ndarray.divide

```python
def divide(self, other: ndarray) -> ndarray
```

Element-by-element division.

```python
a = np.array([6.0, 9.0])
print(a.divide(np.array([2.0, 3.0])))  # array([3.0, 3.0])
```

## ndarray.divide_async

```python
def divide_async(self, other: ndarray) -> array_job
```

Submits divide and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
a = np.full(2, 1, 4.0)
print(a.divide_async(a).result().get(0))  # 1.0
```

## ndarray.scale

```python
def scale(self, k: float) -> ndarray
```

Every element times k.

```python
a = np.array([1.0, 2.0, 3.0])
print(a.scale(2.0))  # array([2.0, 4.0, 6.0])
```

## ndarray.scale_async

```python
def scale_async(self, k: float) -> array_job
```

Submits scale and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
a = np.full(2, 1, 4.0)
print(a.scale_async(2.0).result().get(0))  # 8.0
```

## ndarray.shift

```python
def shift(self, k: float) -> ndarray
```

k added to every element.

```python
a = np.array([1.0, 2.0, 3.0])
print(a.shift(10.0))  # array([11.0, 12.0, 13.0])
```

## ndarray.shift_async

```python
def shift_async(self, k: float) -> array_job
```

Submits shift and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
a = np.full(2, 1, 4.0)
print(a.shift_async(2.0).result().get(0))  # 6.0
```

## ndarray.dot

```python
def dot(self, other: ndarray) -> ndarray
```

Matrix product: self.cols must equal other.rows.

```python
m = np.matrix([[1.0, 2.0], [3.0, 4.0]])
print(m.dot(m))  # array([[7.0, 10.0], [15.0, 22.0]])
```

## ndarray.dot_async

```python
def dot_async(self, other: ndarray) -> array_job
```

Submits dot and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
m = np.eye(2)
print(m.dot_async(m).result().at(1, 1))  # 1.0
```

## ndarray.vdot

```python
def vdot(self, other: ndarray) -> float
```

The dot product of two equal-size arrays, as one number.

```python
a = np.array([1.0, 2.0, 3.0])
print(a.vdot(a))  # 14.0
```

## ndarray.transpose

```python
def transpose(self) -> ndarray
```

Rows and columns swapped.

```python
m = np.matrix([[1.0, 2.0], [3.0, 4.0]])
print(m.transpose())  # array([[1.0, 3.0], [2.0, 4.0]])
```

## ndarray.sum

```python
def sum(self) -> float
```

The total of every element.

```python
print(np.array([1.0, 2.0, 3.0]).sum())  # 6.0
```

## ndarray.mean

```python
def mean(self) -> float
```

The average of every element.

```python
print(np.array([1.0, 2.0, 3.0]).mean())  # 2.0
```

## ndarray.min

```python
def min(self) -> float
```

The smallest element.

```python
print(np.array([4.0, 2.0, 9.0]).min())  # 2.0
```

## ndarray.max

```python
def max(self) -> float
```

The largest element.

```python
print(np.array([4.0, 2.0, 9.0]).max())  # 9.0
```

## ndarray.prod

```python
def prod(self) -> float
```

Every element multiplied together.

```python
print(np.array([2.0, 3.0, 4.0]).prod())  # 24.0
```

## ndarray.sqrt

```python
def sqrt(self) -> ndarray
```

The square root of each element.

```python
print(np.array([4.0, 9.0]).sqrt())  # array([2.0, 3.0])
```

## ndarray.sqrt_async

```python
def sqrt_async(self) -> array_job
```

Submits sqrt and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
a = np.full(2, 1, 4.0)
print(a.sqrt_async().result().get(0))  # 2.0
```

## ndarray.sin

```python
def sin(self) -> ndarray
```

The sine of each element.

```python
print(np.array([0.0]).sin())  # array([0.0])
```

## ndarray.sin_async

```python
def sin_async(self) -> array_job
```

Submits sin and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
print(np.zeros(2).sin_async().result().get(0))  # 0.0
```

## ndarray.cos

```python
def cos(self) -> ndarray
```

The cosine of each element.

```python
print(np.array([0.0]).cos())  # array([1.0])
```

## ndarray.cos_async

```python
def cos_async(self) -> array_job
```

Submits cos and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
print(np.zeros(2).cos_async().result().get(0))  # 1.0
```

## ndarray.exp

```python
def exp(self) -> ndarray
```

e to the power of each element.

```python
print(np.array([0.0]).exp())  # array([1.0])
```

## ndarray.exp_async

```python
def exp_async(self) -> array_job
```

Submits exp and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
print(np.zeros(2).exp_async().result().get(0))  # 1.0
```

## ndarray.abs

```python
def abs(self) -> ndarray
```

The absolute value of each element.

```python
print(np.array([-1.0, 2.0]).abs())  # array([1.0, 2.0])
```

## ndarray.abs_async

```python
def abs_async(self) -> array_job
```

Submits abs and returns an array job. When no worker slot is available, the ARM9 computes the result during this call.

```python
a = np.full(2, 1, -4.0)
print(a.abs_async().result().get(0))  # 4.0
```

## ndarray.flat

```python
def flat(self) -> list[float]
```

Every element as a flat list, row by row.

```python
m = np.matrix([[1.0, 2.0], [3.0, 4.0]])
print(m.flat())  # [1.0, 2.0, 3.0, 4.0]
```

## ndarray.row

```python
def row(self, r: int) -> list[float]
```

Row r as a list of floats.

```python
m = np.matrix([[1.0, 2.0], [3.0, 4.0]])
print(m.row(1))  # [3.0, 4.0]
```

---
layout: spec
latex: true
---

# Lab 1: Intro to Python / NumPy

Submit to Autograder by 11:55 pm Thu 1/22

[Starter Code](starter_code.zip)

[Python Quick Reference](https://docs.python.org/3/tutorial/)

[NumPy Quick Reference](https://numpy.org/doc/stable/user/quickstart.html)

## Assignment Overview

For this assignment, create a new Python file named `lab_1.py` and implement the functions and class methods described below.

Your code must pass all tests in `test.py`. The autograder confirms your score for each test case. There are no hidden test cases.

## Functions

### `get_scaled_identity(dim, scale)`

Takes an integer `dim` and float `scale`, and returns an `np.array` representing an identity matrix of dimension `dim`, scaled by `scale`.

Example:

`get_scaled_identity(2, 4) -> [[4, 0], [0, 4]]`

### `is_unitary(matrix)`

Takes an `np.array` and returns `True` or `False` based on whether the matrix is unitary (i.e., the conjugate transpose multiplied by the matrix equals the identity matrix).

Example:

`is_unitary(1/np.sqrt(2) * np.array([[1, 1], [1, -1]])) -> True`

### `add_global_phase(vector, angle)`

Takes an `np.array` and float `angle`, and returns a modified array with every element multiplied by a phase of \(e^{i \cdot angle}\).

Example:

`add_global_phase(np.identity(2), np.pi/2) -> np.array([[1j, 0], [0, 1j]])`

## `VectorContainer` Class

`VectorContainer` is a class that maintains a set of `np.array` objects.

It is initialized to be empty, but arrays can be added with `VectorContainer.add_vector(name, vector)`, where `name` is a string identifier.

### `VectorContainer.get_vector(name)`

Returns the `np.array` associated with `name`. Behavior is undefined if `name` is not present in the container.

### `VectorContainer.multiply_all(matrix)`

Modifies every `np.array` in the container by left-multiplying by the provided `matrix`.

### `VectorContainer.get_largest_mag()`

Searches the container for the `np.array` with the largest magnitude and returns that magnitude.

If the container is empty, raise `VectorContainer.EmptyContainer`, which is a subtype of `Exception`.

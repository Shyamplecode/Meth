# Numerical Methods Projects

This repository contains two simple Python/Jupyter Notebook projects based on numerical methods and optimization concepts.

## Projects

### 1. Linear Equation Solver

**File:** `Project_1_Linear_Equation_Solver.ipynb`

This project solves systems of linear equations of the form:

$$
Ax=b
$$

The program first checks the properties of the coefficient matrix `A` and selects a suitable method.

**Features:**

* Matrix rank
* Determinant
* Symmetry check
* Positive-definite check
* Eigenvalues
* LU decomposition
* Cholesky decomposition
* Least-squares solution for non-square matrices
* Residual/error verification

The main idea is to use the **properties of the coefficient matrix to decide how to solve the system**.

---

### 2. Optimization Solver with Automatic Differentiation

**File:** `Project_2_Optimization_Solver_Autograd.ipynb`

This project solves basic optimization problems using an objective function provided by the user.

**Features:**

* User-defined objective function
* User-defined variables
* Initial point selection
* Gradient Descent
* Newton's Method
* Hessian calculation
* Classification of stationary points
* Simple automatic differentiation engine

The automatic differentiation engine uses the **chain rule** to calculate derivatives automatically.

Supported operations include:

* Addition and subtraction
* Multiplication and division
* Powers
* `exp()`
* `log()`
* `sqrt()`
* `sin()`
* `cos()`

---

## Requirements

Install the following Python packages:

```bash
pip install numpy sympy jupyter
```

Then open the notebooks using Jupyter:

```bash
jupyter notebook
```

## How to Use

Open either notebook and run the cells from top to bottom.

Both projects contain an **input section** where you can change the problem and experiment with different examples.

## Purpose

These projects are designed as simple educational implementations of numerical methods. The goal is not to replace professional numerical libraries, but to understand **how the methods work and how they can be combined into a small application**.

# numericalAnalysis_project
Academic project exploring numerical methods in Python. Features Bisection, Newton-Raphson, Simpson's rule, Gauss-Seidel, and the Power Method applied to temperature and population models.
# Numerical Analysis Project 2026 (Αριθμητική Ανάλυση)

## 📌 Overview
This repository contains a comprehensive Jupyter Notebook project developed for a Numerical Analysis course. The project implements fundamental numerical methods from scratch in Python, analyzing their accuracy, convergence rates, and practical applications. 

The assignment is divided into two main applied themes:
1. **Temperature Model:** Finding roots, interpolating missing data, and numerical integration.
2. **Leslie Population Model:** Solving linear systems and approximating dominant eigenvalues to study population evolution.

## 🚀 Implemented Numerical Methods

### 1. Non-Linear Equations (Root-Finding)
* **Bisection Method (Διχοτόμηση):** Implemented with linear convergence tracking.
* **Newton-Raphson Method:** Implemented and compared against bisection, demonstrating rapid quadratic convergence.

### 2. Polynomial Interpolation
* **Lagrange Interpolation:** Used to estimate missing experimental temperature data.
* **Newton's Divided Differences:** Constructed to validate the polynomial evaluation and calculate estimation errors.

### 3. Numerical Integration
* **Composite Trapezoidal Rule:** Implemented to calculate the area under the temperature curve.
* **Composite Simpson's Rule:** Compared against the Trapezoidal rule, showcasing higher accuracy and a 16x error reduction rate when doubling intervals.

### 4. Linear Systems & Iterative Solvers
* **Jacobi Method:** Analyzed for divergence on specific non-diagonally dominant matrices.
* **Gauss-Seidel Method:** Implemented to successfully solve $Ax = b$ with a comparative convergence analysis against Jacobi.

### 5. Eigenvalues & Eigenvectors
* **Power Method (Μέθοδος Δύναμης):** Implemented to find the dominant eigenvalue (λ₁) and its corresponding eigenvector.
* **Application:** Used to predict the long-term stabilization and exponential growth rate of a biological population using a Leslie matrix.

## 🛠️ Tech Stack
* **Language:** Python 3
* **Environment:** Jupyter Notebook / Google Colab
* **Libraries:** * `numpy` (Matrix operations, linear algebra, array manipulation)
    * `pandas` (Data formatting and results presentation)
    * `matplotlib` (Logarithmic error plots and convergence visualization)
    * `scipy.integrate` (Baseline validation for numerical integration)

## 📊 Key Insights
* **Convergence Comparisons:** Visualized the dramatic difference between linear (Bisection) and quadratic (Newton) convergence.
* **System Sensitivity:** Demonstrated how matrix condition numbers and structures (e.g., Identity vs. Ill-conditioned matrices) affect the success of Jacobi and Gauss-Seidel solvers.
* **Population Dynamics:** Showed that despite continuous population growth, the relative age distribution stabilizes over generations, perfectly aligning with the Leslie matrix's dominant eigenvector.

# Polynomial chaos

When the input of a model is random, what is the distribution of its output? This notebook compares ways of computing the mean, variance and density of *f(p)*, where *p* is a random variable of known distribution.

It was a pair project for the first-year probability course.

**[Open the notebook](Polyn%C3%B4me%20du%20chaos.ipynb)** (in French, with proofs, code and figures)

## Part 1: an explicit function

For *f(x) = 1/(2 + x²)* and *p* uniform on [-1, 1], the exact answer is known, so each approximation can be tested. The table gives the relative error on E[*f(p)*²]:

| Order *N* | Power series | Chebyshev | Legendre |
|---|---|---|---|
| 1 | 6.8 × 10⁻² | 1.3 × 10⁻¹ | 1.4 × 10⁻² |
| 5 | 1.5 × 10⁻³ | 8.3 × 10⁻⁵ | 1.6 × 10⁻⁶ |
| 9 | 5.7 × 10⁻⁵ | 2.8 × 10⁻⁷ | 1.6 × 10⁻¹⁰ |
| 13 | 2.5 × 10⁻⁶ | 1.4 × 10⁻⁹ | 1.7 × 10⁻¹⁴ |

Legendre polynomials converge fastest here because they are orthogonal for the uniform distribution.

<img src="images/legendre-approximation.png" width="640" alt="Approximation of f by Legendre polynomials">

## Part 2: an implicit function

Here *q = f(p)* is only defined as the solution of an equation, with *p* following the arcsine distribution. Two methods are compared on 100,000 samples:

- **Monte Carlo:** solve the equation with Newton's method for every sample.
- **Polynomial chaos:** solve once for the coefficients of *q* in the Chebyshev basis, with a matrix version of Newton's method, then evaluate the polynomial for each sample.

| | Mean of *q* | Variance of *q* | Time |
|---|---|---|---|
| Monte Carlo | -0.3157 | 0.02544 | 14.4 s |
| Polynomial chaos | -0.3165 | 0.02529 | 11.0 s |

<img src="images/density-comparison.png" width="640" alt="Density of q estimated by both methods">

*The two estimated densities overlap almost perfectly.*

## Run it

```bash
pip install numpy scipy matplotlib jupyter
jupyter notebook
```

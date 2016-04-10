Welcome to the UncertaintyWrapper wiki!

# Uncertainty theory

Uncertainty of `f_i(x_j)` can be determined with the covariance matrix, `Sx_i,x_j` and the Jacobian matrix, `J = df_i/dx_j` as

    df * df = J * S * J.T

where `J.T` is the transpose of `J`. The diagonals of `df * df` are the variance of each function and the square root of the variance is the standard deviation. For more detail see Wikipedia entry for [uncertainty propagation](https://en.wikipedia.org/wiki/Propagation_of_uncertainty#Non-linear_combinations).

# Jacobians and Derivatives

There are several methods to derive the Jacobian matrix. All of these methods require the calculation of derivatives.

## Automatic Differentiation (AD)

[Automatic Differentiation](https://en.wikipedia.org/wiki/Automatic_differentiation), also known as Algorithmic Differentiation is a method of automatically calculating derivatives. Actual AD methods vary, but usually involve overloading basic numerical operations, therefore use of AD generally requires alteration of the source code. For more detailed information and a list of AD tools by platform and application please consult the [Community Portal for Automatic Differentiation](http://www.autodiff.org/), a site that promotes auto-differentiation. The [COIN|OR](http://www.coin-or.org/) project also host several AD projects including [ADOL-C](https://projects.coin-or.org/ADOL-C) and [CppAD](https://projects.coin-or.org/CppAD).

### Univariate Taylor Series Polynomials and Matrices (UTP/M)

This methods of AD uses a property of Taylor series expansions of unitary operations to propagate derivatives. Essentially it can be shown that Taylor series can be convolved using the same algebra as the underlying functions and the derivatives will be the coefficients of the resulting Taylor series. This method (is or is not) faster than propagating analytical derivatives using the chain rule.

### Analytical Derivatives and the Chain Rule

Most analytical expressions have known derivatives, therefore derivatives of analytical expressions can be expressed using the chain rule.

### Symbolic Derivatives

Symbolic representation of functions, similar to SymPy, MAPLE, MathCAD, Mathematica and MuPAD.

# AlgoPy

UncertaintyWrapper uses [AlgoPy](https://pypi.python.org/pypi/algopy) a Python AD package by Heidelberg University professor Sebastian Walker that is based on ADOL-C and CppAD. Prof. Walker published his work on AlgoPy in the [Journal of Computational Science](http://dx.doi.org/10.1016/j.jocs.2011.10.007). The [AlgoPy documentation](https://pythonhosted.org/algopy/) is also hosted online and the [source is on GitHub](https://github.com/b45ch1/algopy).

# Numdifftools

UncertaintyWrapper attempts to use AlgoPy to automatically calculate derivatives. If the underlying function can't be overloaded, for example if it is a C/C++ or FORTRAN library, then UncertaintyWrapper falls back on [numerical differentiation](https://en.wikipedia.org/wiki/Numerical_differentiation) using [Numdifftools](https://pypi.python.org/pypi/Numdifftools) by Per A. Brodtkorb. Numdifftools conveniently wraps calls to AlgoPy so that both methods can be used interchangably in most situations. The numerical differentiation technique in Numdifftools is based on [adaptive numerical differentiation in MATLAB by John D'Errico](http://www.mathworks.com/matlabcentral/fileexchange/13490-adaptive-robust-numerical-differentiation). The [documentation for Numdifftools](http://numdifftools.readthedocs.org/en/latest/) is online and the [source is on GitHub](https://github.com/pbrod/numdifftools).

# Other tools
There are many tools that provide either uncertainty propagation, derivatives or Jacobian matrices. Attempting to benchmark and choose the best tool is an ongoing process. Notes and links are below.

## Uncertainties

* [Uncertainties](https://pypi.python.org/pypi/uncertainties) - [Docs](https://pythonhosted.org/uncertainties/) and [source](https://github.com/lebigot/uncertainties/). Uses analytical derivatives and the chain rule to propagate uncertainty.
* Quantities - Linear combinations only using analytical derivatives and the chain rule.
* Pint - Will use Uncertainties if available, otherwise performs linear combinations like Quantities.
* [mcerp](https://pypi.python.org/pypi/mcerp) - Monte-Carlo Error Propagation, by ad author Abraham Lee.
* [soerp](https://pypi.python.org/pypi/soerp) - Second Order Error Propagation by ad author Abraham Lee.

## Numerical Differentiation

* [`scipy.misc.derivative`](http://docs.scipy.org/doc/scipy/reference/generated/scipy.misc.derivative.html)
* [`statsmodels.tools.numdiff`](http://statsmodels.sourceforge.net/devel/_modules/statsmodels/tools/numdiff.html)
* [`mpmath.calculus.optimization`](http://mpmath.org/) by [Fredrik Johansson](http://fredrikj.net/) 

## Automatic Differentiation

* [ad](https://pypi.python.org/pypi/ad) - [Docs](http://pythonhosted.org/ad/user_guide.html) and [source](https://github.com/tisimst/ad). Like Uncertainties, ad computes derivatives analytically and propagates them using the chain rule.
* [PyADOLC](https://github.com/b45ch1/pyadolc) - wrappers around ADOL-C by AlgoPy author Sebastian Walker.
* [PyCppAD](https://github.com/b45ch1/pycppad) - wrappers around CppAD by AlgoPy author Sebastian Walker
* [AUDi](http://darioizzo.github.io/audi/index.html) - [Source](https://github.com/darioizzo/audi)
* [CasADi](https://github.com/casadi/casadi/wiki) - [Source](https://github.com/casadi/casadi)
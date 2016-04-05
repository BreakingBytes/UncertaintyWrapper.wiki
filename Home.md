Welcome to the UncertaintyWrapper wiki!

# Uncertainty theory

Uncertainty of `f_i(x_j)` can be determined with the covariance matrix, `Sx_i,x_j` and the Jacobian matrix, `J = df_i/dx_j` as

    df * df = J * S * J.T

where `J.T` is the transpose of `J`. The diagonals of `df * df` are the variance of each function and the square root of the variance is the standard deviation. For more detail see Wikipedia entry for [uncertainty propagation](https://en.wikipedia.org/wiki/Propagation_of_uncertainty#Non-linear_combinations).

# Jacobians and Derivatives

There are several methods to derive the Jacobian matrix. All of these methods require the calculation of derivatives.

## Automatic Differentiation (AD)

[Automatic Differentiation](https://en.wikipedia.org/wiki/Automatic_differentiation), also known as Algorithmic Differentiation is a method of automatically calculating derivatives. Actual AD methods vary, but usually involve overloading basic numerical operations, therefore use of AD generally requires alteration of the source code. For more detailed information and a list of AD tools by platform and application please consult the [Community Portal for Automatic Differentiation](http://www.autodiff.org/), a site that promotes auto-differentiation. The [COIN|OR](http://www.coin-or.org/) project also host several AD projects including [ADOL-C](https://projects.coin-or.org/ADOL-C) and [CppAD](https://projects.coin-or.org/CppAD).

### AlgoPy

UncertaintyWrapper uses [AlgoPy](https://pypi.python.org/pypi/algopy) a Python AD package by Heidelberg University professor Sebastian Walker that is based on ADOL-C and CppAD. Prof. Walker published his work on AlgoPy in the [Journal of Computational Science](http://dx.doi.org/10.1016/j.jocs.2011.10.007). The [AlgoPy documentation](https://pythonhosted.org/algopy/) is also hosted online and the [source is on GitHub](https://github.com/b45ch1/algopy).

### Numdifftools

UncertaintyWrapper attempts to use AlgoPy to automatically calculate derivatives. If the underlying function can't be overloaded, for example if it is a C/C++ or FORTRAN library, then UncertaintyWrapper falls back on [numerical differentiation](https://en.wikipedia.org/wiki/Numerical_differentiation) using [Numdifftools](https://pypi.python.org/pypi/Numdifftools) by Per A. Brodtkorb. Numdifftools conveniently wraps calls to AlgoPy so that both methods can be used interchangably in most situations. The numerical differentiation technique in Numdifftools is based on [adaptive numerical differentiation in MATLAB by John D'Errico](http://www.mathworks.com/matlabcentral/fileexchange/13490-adaptive-robust-numerical-differentiation). The [documentation for Numdifftools](http://numdifftools.readthedocs.org/en/latest/) is online and the [source is on GitHub](https://github.com/pbrod/numdifftools).

### Other tools

#### Numerical Differentiation

* `scipy.misc.derivative`
* [`statsmodels.tools.numdiff`](http://statsmodels.sourceforge.net/devel/_modules/statsmodels/tools/numdiff.html)

#### Automatic Differentiation
* Uncertainties
* Tapenade
* AUDi
* Python AD
* PyADOLC
* PyCppAD
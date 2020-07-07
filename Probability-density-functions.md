# Probability Density Function White Paper

The ADSM team has prepared a detailed explanation of all the types of Probability Density Functions (PDFs) used in ADSM.  

[Download Probability Density Functions.docx](https://github.com/NAVADMC/ADSM/raw/gh-pages/Probability%20Density%20Functions.docx)

Naming of PDF parameters is inconsistent between reference guides.
* The XML parameter file format used by NAADSM adopted its naming from the [GNU Scientific Library](http://www.gnu.org/software/gsl/manual/gsl-ref.html#Random-Number-Distributions).
* The database fields in NAADSM/ADSM adopted their naming from _Risk Analysis: A Quantitative Guide_, 2nd edition, by Vose.
* The graphical displays in ADSM use the functions from [SciPy](http://docs.scipy.org/doc/scipy/reference/stats.html).

The table below shows how the parameter names match up. In some cases, transformations are required.
* When there is an expression in the “ADSM Database” column, the expression assumes we are taking the parameters from NAADSM XML and placing them into the database when importing a NAADSM legacy scenario.
* When there is an expression in the “SciPy” column, the expression assumes we are taking the parameters from the ADSM database and creating a SciPy object. SciPy uses a mix of positional and named arguments.

PDF Type | NAADSM XML | ADSM Database | SciPy
---|---|---|---
Bernoulli | <ul><li>p</li></ul> | <ul><li>p</li></ul> | scipy.stats.bernoulli(<br> p<br>) |
Beta | <ul><li>alpha</li><li>beta</li><li>location</li><li>scale</li></ul> | <ul><li>alpha</li><li>alpha2</li><li>min</li><li>max</li></ul> | scipy.stats.beta(<br> alpha,<br> alpha2,<br> loc=min,<br> scale=max-min<br>)
Beta-pert | <ul><li>min</li><li>mode</li><li>max</li></ul> | <ul><li>min</li><li>mode</li><li>max</li></ul> | 		d = (min + 4\*mode + max)/6<br><br>alpha = 6\*((d - min)/(max - min))<br><br>beta = 6\*((max - d)/(max - min))<br><br>scipy.stats.beta(<br> alpha,<br> beta,<br> loc=min,<br> scale=max-min<br>) |
Binomial | <ul><li>n</li><li>p</li></ul> | <ul><li>s</li><li>p</li></ul> | scipy.stats.binom(<br> s,<br> p<br>) |
Discrete Uniform | <ul><li>min</li><li>max</li></ul> | <ul><li>min</li><li>max</li></ul> | scipy.stats.randint(<br> min,<br> max<br>) |
Exponential | <ul><li>mean</li></ul> | <ul><li>mean</li></ul> | scipy.stats.expon(<br> scale=mean<br>) |
Fixed Value | no parameter name | <ul><li>mode</li></ul> | Not offered in SciPy? Use a narrow uniform instead
Gamma | <ul><li>alpha</li><li>beta</li></ul> | <ul><li>alpha</li><li>beta</li></ul> | scipy.stats.gamma(<br> alpha,<br> scale=beta,<br> loc=0<br>) |
Gaussian | <ul><li>mean</li><li>stddev</li></ul> | <ul><li>mean</li><li>std_dev</li></ul> | scipy.stats.norm(<br> loc=mean,<br> scale=std_dev<br>) | 
Histogram | | |
Hypergeometric | <ul><li>d</li><li>m</li><li>n</li></ul> | <ul><li>d</li><li>m</li><li>n</li></ul> | scipy.stats.hypergeom(<br> m,<br> d,<br> n<br>) |
Inverse Gaussian | <ul><li>mu</li><li>lambda</li></ul> | <ul><li>mean</li><li>shape</li></ul> | Shape/lambda parameter not supported in SciPy? |
Logistic | <ul><li>location</li><li>scale</li></ul> | <ul><li>location</li><li>scale</li></ul> | scipy.stats.logistic(<br> loc=location,<br> scale=scale<br>) |
Log-logistic | <ul><li>location</li><li>scale</li><li>shape</li></ul> | <ul><li>location</li><li>scale</li><li>shape</li></ul> | scipy.stats.fisk(<br> shape,<br> loc=location,<br> scale=scale<br>) |
Lognormal | <ul><li>zeta</li><li>sigma</li></ul> | <ul><li>mean = exp( zeta + sigma<sup>2</sup>/2 )</li><li>std_dev = sqrt(exp( 2*zeta + sigma<sup>2</sup> ) * (exp(sigma<sup>2</sup>) - 1))</li></ul> | zeta = ln(mean²/sqrt(std_dev²+mean²))<br><br>sigma = sqrt(ln((std_dev²+mean²)/mean²))<br><br>scipy.stats.lognorm(<br> sigma,<br> scale=exp(zeta)<br>) |
Negative Binomial | <ul><li>s</li><li>p</li></ul> | <ul><li>s</li><li>p</li></ul> | scipy.stats.nbinom(<br> s,<br> p<br>) |
Pareto | <ul><li>theta</li><li>a</li></ul> | <ul><li>theta</li><li>a</li></ul> | scipy.stats.pareto(<br> theta,<br> scale=a<br>) |
Pearson V | <ul><li>alpha</li><li>beta</li></ul> | <ul><li>alpha</li><li>beta</li></ul> | scipy.stats.invgamma(<br> alpha,<br> scale=beta<br>) |
Piecewise | | |
Poisson | <ul><li>mean</li></ul> | <ul><li>mean</li></ul> | scipy.stats.poisson(<br> mean<br>) |
Triangular | <ul><li>a</li><li>c</li><li>b</li></ul> | <ul><li>min</li><li>mode</li><li>max</li></ul> | scipy.stats.triang(<br> (mode-min)/(max-min),<br> loc=min,<br> scale=max-min<br>) |
Uniform | <ul><li>a</li><li>b</li></ul> | <ul><li>min</li><li>max</li></ul> | scipy.stats.uniform(<br> loc=min,<br> scale=max-min<br>) |
Weibull | <ul><li>alpha</li><li>beta</li></ul> | <ul><li>alpha</li><li>beta</li></ul> | scipy.stats.weibull_min(<br> alpha,<br> scale=beta<br>) |


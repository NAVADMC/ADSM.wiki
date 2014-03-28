# Types of input parameters

NAADSM uses many parameters for scenario creation.  Many are require and others are optional, depending on the details associated with each scenario.  This section provides an overview of the types of parameters required to set up or alter a NAADSM scenario.  

Basic types
There are six basic types of parameters used throughout NAADSM: yes/no values, integer values, floating point numbers, probabilities, probability density functions, and relational functions.  The user interface provides hints as to which type of value is required for each parameter, and will not allow users to enter the wrong type.

## Yes/no values
Many scenario settings in NAADSM may be switched on or off.  Yes/no values (sometimes called true/false or boolean values) like this are usually set via check boxes: a check in the box indicates that the option will be enabled.

## Integer values
Various parameters require whole number values. The user interface will not allow negative or floating point numbers in fields that require integers
.
## Floating point numbers
Floating point (sometimes called real) numbers are integer or non-integer values such as 1, 2.6, 9.34, etc.  Several input parameters are floating point numbers.  

## Probabilities
Quite a few model parameters are specified as probabilities, or floating point values between 0 and 1. The user interface will not allow users to enter values outside of the range between 0 and 1 when a probability is required.

## Probability density functions
Probability density functions (pdfs) are distributions of values representative of the natural range of possible values for some parameter. Values are drawn stochastically from these distributions as a simulation runs.

## Relational functions
Relationships or relational functions (rels) are used in situations where one variable is a function of another.  


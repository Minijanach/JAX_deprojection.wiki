TBD:

normalization? ?

try with gaussian  DONE

implement surface brightness STILL NEEDS TO BE CHECKED





Maybe later: 

Fractional error.
Scale error between 0 and 1.
Average error.

**DONE:**

Figure indexing and imshow out **DONE**

Vectorize and standardize functions **DONE**

Gradients problems?
maybe as expected! See jupyter notebook. **DONE**

Adapt SSD to chi^2 by adding a 1/sigma in the square
Probe parameter space of two parameters and see how chi^2 changes and find minimum (hopefully true value):

Start with 1 true model image where parameters are known. Vary two parameters => Create parameter space for 2 parameters. 
Create new image using this changed pair of parameters and calculate chi^2.
Plot parameters on x and y axis and the corresponding chi^2 => maybe contour plot.
Add jax auto gradiant arrows of chi^2. **DONE**

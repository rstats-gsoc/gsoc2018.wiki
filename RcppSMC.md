## Background 

Sequential Monte Carlo methods, including particle filters, are a powerful simulation-based technique for approximating probability distributions and associated normalizing constants. See, e.g., [Particle Filtering Tutorial](http://www2.warwick.ac.uk/fac/sci/statistics/staff/academic-research/johansen/publications/DJ11.pdf) for one recent introduction to these methods.

There is a perception that such methods are difficult to implement and good software support is needed.

## Related work 
The majority of software support for such methods is in the form of libraries for lower-level languages ([smctc](http://www2.warwick.ac.uk/fac/sci/statistics/staff/academic-research/johansen/smctc/),[vsmc](https://github.com/zhouyan/vSMC)) or standalone programs ([libBI](http://libbi.org/getting-started.html),[biips](https://biips.github.io/)).

RcppSMC is an attempt to leverage the power of RcppSMC and smctc to combine the flexible, friendly interface of R with the speed and power of C++ in this context.

## Details of your coding project

There is considerable flexibility. The intention is that the project will begin with familiarization with SMC and RcppSMC, before the student goes on to complete some simple tasks to gain confidence and experience with the existing software before moving on to produce substantial enhancements and extensions to the existing skeleton.

Some more concrete items:

*   investigate further vectorizing algorithm internals

*   develop plugin support for RcppSMC to streamline its use through R

*   modify underlying C++ code to allow  _ancestral lines_ to be tracked (that is, to keep track of the indices selected in resampling to allow the genealogy associated with the particle filter to be tracked). Aside from being of indepent interest, this information is required to allow certain advanced SMC algorithms to be implemented -- the [particle Gibbs algorithm](http://www.stats.ox.ac.uk/~doucet/Fandrieu_doucet_holenstein_PMCMC.pdf) for example.

* provide additional template support for _conditional_ sequential Monte Carlo algorithms as a necessary step towards supporting those inferential schemes which make use of them

* provide exemplar particle Gibbs and iterated conditional SMC smoothing algorithms

## Expected impact 

A successful project will lead to a more stable, more feature complete package allowing relatively easy development of fast implementation of modern SMC algorithms within R. This could dramatically increase the use of such methods and make R more attractive to developers working with SMC-algorithms and have impact both within academia and more widely.

## Mentors 

[Dirk Eddelbuettel](http://http://dirk.eddelbuettel.com/) and 
[Adam Johansen](http://go.warwick.ac.uk/amjohansen/)

## Tests 
- Easy: install RcppSMC from CRAN and apply one or more of the example samplers to your own data set.
- Medium: implement an SMC algorithm of your choice using the RcppSMC algorithm. Turn your code into an R package that passes the R CMD check --as-cran test.
- Hard: fork the RcppSMC repository; address one of the [outstanding simple issues](https://github.com/rcppsmc/rcppsmc/issues/31) and submit a pull request containing your solution.

## Solutions of tests

Students, please post a link to your test results here.


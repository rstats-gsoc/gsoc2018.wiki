### Background

[Vowpal Wabbit](https://github.com/JohnLangford/vowpal_wabbit) (or _vw_ for short) is a machine learning system which pushes the frontier of machine learning with techniques such as online, hashing, allreduce, reductions, learning2search, active, and interactive learning. Basic and initial R integration exist, more should be added.

### Related work

The [RVowpalWabbit packgage](https://cran.rstudio.com/web/packages/RVowpalWabbit/index.html) embeds an older copy of vw. It is on CRAN and available everywhere, but no longer current.

The [rvw](https://github.com/eddelbuettel/rvw) package (on GitHub) uses an external `vw` binary. This provides a current baseline.

### Details of your coding project

Possible goals
- Extend `rvw` and complete the data import function (`vw` uses a particular format, we need one or more converters)
- More ambitious: Rethink and rework [RVowpalWabbit](https://cran.rstudio.com/web/packages/RVowpalWabbit/index.html) now that an external library `libvw` exists. Provide an updated package built against current library sources.
- For either/both: Continue best practice of benchmarking against existing `vw` code and results.

### Expected impact

Machine Learning is a very important (and, dare we say, _hot_) topic. Vowpal Wabbit is an established _high-performance_ backend with many interesting features, and the focus of ongoing research.  A tighter coupling to R would be very welcome.

### Mentors

Students, please contact mentors below after completing at least one
of the tests below.

- Dirk Eddelbuettel <edd@debian.org> is involved with the two R packages mentioned above, and then some including Rcpp.
- James Balamuta <james.balamuta@gmail.com> is graduate student and expert in R, Rcpp, and lots of other things.

### Tests

Students, please do one or more of the following tests before
contacting the mentors above.

- Easy: Add one or more additional examples or benchmarks.
- Medium: Start towards a new data.importer for `rvw`.
- Hard: Start towards a new R and `libvw` integration using Rcpp. Build a basic package that does at least one thing and benchmark / compare to reference output from one of the existing solutions.

### Solutions of tests

Students, please post a link to your test results here.

Ivan Pavlov (https://github.com/ivan-pavlov/rvw-tests2018)
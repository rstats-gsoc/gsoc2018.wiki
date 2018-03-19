## Background

The [CRAN Repository Policy](https://cran.rstudio.com/web/packages/policies.html) says to consult the packages' CRAN check page before submitting an update. For example, see the [xts check page](https://cran.rstudio.com/web/checks/check_results_xts.html). CRAN also provides check results by maintainer. This allows a maintainer to see the status of all their packages on one page. For example, here is [the CRAN check page for Joshua Ulrich](https://cran.rstudio.com/web/checks/check_results_josh.m.ulrich_at_gmail.com.html).

Package maintainers are expected to address any errors, warnings, and notes before submitting an update to CRAN.  It would be useful if package maintainers could receive a notification when the status changes for one (or more) of the checks on their package(s).

## Related work

I am not aware of any similar project. Maintainers could possibly use TravisCI, AppVeyor, etc to run checks themselves.

## Details of your coding project

The project will begin by acquiring the CRAN check results data at a few different points in time. Then the student will write functions to normalize the data into a consistent format. Next, they will write functions to find differences, while accounting for differences that may not be present in the sample data (e.g. new package, maintainer change, package orphaned/archived, package updated, etc). The student will also need to determine a suitable way to store the state of CRAN checks on disk.

Once differences are identified, the student will need to create a way for maintainers to subscribe to a notification service. Maintainers who are not subscribed should not be contacted. Then the student will work on creating and sending the notification.

## Expected impact

This project will provide interested package maintainers with updates when the status of CRAN's checks change for one of their packages. This will allow maintainers to better plan their time while working on package updates. For example, a bug fix might touch the same code related to a CRAN check note/warning/failure. A notification from this service would allow the maintainer to fix the CRAN check issue while already working on the same code, rather than at CRAN submission.

## Mentors

Students, please contact mentors below after completing at least one of the tests below.

- [Joshua Ulrich](https://github.com/joshuaulrich) (co-)author and maintainer of several R packages (quantmod, xts, microbenchmark). R mentor for GSoC 2012-2017.

## Tests

Students, please do one or more of the following tests before contacting the mentors above.

## Solutions of tests
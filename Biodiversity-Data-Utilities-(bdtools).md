## Background

Biodiversity research is evolving rapidly, progressively changing into a more collaborative and data-intensive science. The integration and analysis of large amounts of data is inevitable, as researchers increasingly address questions at broader spatial, taxonomic and temporal scales than before. There are an increasing number of scientists using R for their data analyses, however, the skill set required to handle biodiversity data in R, considerably varies. Since, the user needs to retrieve, manage and assess data with high volume and complex structure (DwC),  only users with an extremely sound R programing background can attempt this.

## Related work

In recent years, various R packages dealing with biodiversity data and specifically data cleaning have been published (e.g. finch, scrubr, biogeo, and taxize). Numerous new procedures are now available, which hopefully invites more integrative projects. The invaluable products and insights generated in our last year GSoC projects ([Ashwin’s](https://github.com/AshwinAgrawal16/BiodiversitydatacleaningGSoC17); [Thiloshon’s](https://github.com/thiloshon/Biodiversity)) serve as foundation for this project idea.

## Details of your coding project

###  Getting to know your data:
When answering any research questions using biodiversity occurrence data, first step is to download the data, usually obtained from an aggregator like GBIF. Once the data is downloaded, developing a good understanding of it’s strengths and gaps is crucial before planning and executing any data analysis. Summarizing key data fields and identifying biases in the data, is a good foundation.The development of this module would harness the ability of R user to graphically visualize and analyze complex biodiversity datasets. The primary challenges are (i) developing an impressive and useful, yet general template for summarizing biodiversity data (e.g. [1](https://doi.org/10.1093/bioinformatics/btw333), [2](http://iphylo.blogspot.co.il/2014/06/visual-analysis-of-gbif-data.html), [3](https://bdj.pensoft.net/article/5063/)); (ii) Identifying and implementing key techniques for identifying common biases in species occurrence data (e.g. [1](https://bdj.pensoft.net/article/5361/), [2](https://devpost.com/software/sampbias-7cigz5), [3](https://devpost.com/software/biogeobias)). 

### Advancing outlier analysis:
Identifying spatial, temporal, and environmental outliers can single out erroneous records. However, identifying an outlier is a subjective exercise, and not all outliers are errors. Various statistical methods and techniques will be evaluated based on virtual species and real species occurrence data. An environment for algorithm performance assessment and characterization will be established. 

### Taxonomic workflows:
Capabilities for handling and accessing taxonomic data in R are staggering, thanks to the [rOpenSci team](https://ropensci.org/). Their collection of [taxonomy packages](https://ropensci.org/packages/) opened the window for developing many exciting taxonomic workflows. In this module several workflows will be tailored around the biodiversity informatics community needs. A good example for such workflow can be found in [Thiloshon’s GSoC2017 project](https://thiloshon.wordpress.com/2017/11/19/integrating-biodiversity-data-curation-functionality-in-r/).


### Implementing parallel processing:
We hope to introduce a parallelization option in some heavy duty procedures. Thus, enabling users to fully use their multi core processors and available memory, while saving precious running time. In this module you will explore and test different parallelization techniques in R.
 
## Expected impact

By offering a collection of ready-to-use solutions for data quality assessment, we can fully harness the overwhelming synergetic quality of the R packages ecosystem.

## Mentors

Students, please contact mentors below after completing at least one of the tests below.
* Tomer Gueta  <tomer.gu@gmail.com> is the author of R package bdclean and has been working with large biodiversity datasets for several years. Part of his research is dealing with integrating data-cleaning with data analysis to enhance usability of biodiversity big-data.
* Vijay Barve <vijay.barve@gmail.com> is a biodiversity data scientist and has contributed to several R packages related to biodiversity i.e. rgbif, rvertnet, rinat, bdvis and so on.
* Yohay Carmel <yohay@technion.ac.il> Associate Professor, Faculty of Civil and Environmental Engineering, Technion. Yohay is an ecologist dealing with wide a range of biodiversity research.

## Tests
* Easy: Download 10,000 GBIF’s occurrence records of Bats in Australia (georeferenced records only), using the [‘rgbif’ R package](https://cran.r-project.org/web/packages/rgbif/index.html). 
* Medium: Build several visualizations in R that most effectively summarize the bats data you downloaded. Extra points for high aesthetics and creativity.
* Medium: Shortly review possible techniques for implementing parallel processing in R, and give us a full list of considerations for designing the most appropriate parallelization strategy.   
* Hard: Please read [Liu et al. 2017](http://onlinelibrary.wiley.com/doi/10.1111/jbi.13122/full#jbi13122-bib-0001) paper dealing with detecting outliers in species distribution data. Write a critical review on the paper and follow these [guidelines](https://www.utsc.utoronto.ca/twc/sites/utsc.utoronto.ca.twc/files/resource-files/CritReview.pdf).

## Solutions of tests

Students, please post a link to your test results here.

Gayan Seneviratna | [Github](https://github.com/guyawn/bdtools-application) | [Visualisation dashboard](https://gayan.shinyapps.io/chiroptera/)
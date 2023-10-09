Welcome to the LDAK wiki!

July 2023. LDAK now includes [TetraHer and QuantHer](https://dougspeed.com/tetraher), methods for estimating family heritability for binary and quantitative traits. We will shortly upload a preprint providing methodological details.

June 2022. We have added [LDAK-GBAT](https://dougspeed.com/ldak-gbat/), our new tool for gene-based association testing using GWAS summary statistics. Details of the tool can be found in our our paper LDAK-GBAT: fast and powerful gene-based association testing using summary statistics, published in the [American Journal of Human Genetics](https://www.sciencedirect.com/science/article/pii/S0002929722005018), with scripts from the paper provided in [Takiy's GitHub](https://github.com/takiy-berrandou/LDAK-GBAT-paper-scripts).

January 2022. We have just released version 5.2 of LDAK. This version includes [Quick PRS](https://dougspeed.com/quick-prs/), a super-fast way to construct state-of-the-art SNP-based prediction models for complex human traits that requires only summary statistics. You can obtain LDAK v5.2 from [Downloads](http://dougspeed.com/downloads/).

July 2021. Our paper, Improved genetic prediction of complex traits from individual-level data or summary statistics, has now been published in [Nature Communications](https://www.nature.com/articles/s41467-021-24485-y). The LDAK software has been updated to include the seven new [Prediction](http://dougspeed.com/prediction/) tools described in the paper.

March 2020. Our paper Evaluating and improving heritability models using summary statistics has been published in [Nature Genetics](https://www.nature.com/articles/s41588-020-0600-y.pdf) (for a free version [click here](https://rdcu.be/b3bOj)). This work represents a major update to [SumHer](http://dougspeed.com/sumher/), our tool for performing heritability analyses using summary statistics. In particular, it provides methods for [comparing heritability models](http://dougspeed.com/compare-models/) and for estimating the [selection-related parameter alpha](http://dougspeed.com/estimate-alpha/).
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

LDAK is a software package for analysing association study data. In total, it has over 30 different functions (see [Main Arguments](http://dougspeed.com/main-arguments/) for a full list). However, most likely, you will be interested in one of the following:

[Testing predictors for association](https://dougspeed.com/association-testing/) with a phenotype (either individually or jointly).

Estimating SNP heritability by [analysing individual-level data](http://dougspeed.com/reml-and-blup/)

Estimating SNP heritability, heritability enrichments, genetic correlation and the selection-related parameter alpha by [analysing summary statistics](http://dougspeed.com/sumher/)

Constructing [SNP-based prediction models](http://dougspeed.com/prediction/) (polygenic risk scores)
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

Central to LDAK is the [Heritability Model](http://dougspeed.com/heritability-model/), which describes the assumed distribution of heritability across the genome. In human genetics, it is common to assume that each SNP contributes equally. However, we have shown that it is better to use models where heritability depends on factors such as allele frequency and linkage disequilibrium (see [Publications](http://dougspeed.com/publications/) for more details).

If you are new to LDAK, I suggest you first obtain the latest version from [Downloads](http://dougspeed.com/downloads/), then read the [Advice](http://dougspeed.com/advice/). If you have any problems, or spot any errors on this website, please contact me (see [Help](http://dougspeed.com/help/) for details).
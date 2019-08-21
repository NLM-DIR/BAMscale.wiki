In this section we will use a very simple script to find OK-seq strand switched for visualization in IGV. Please note that this script is was written in R using the  [rtracklayer](https://bioconductor.org/packages/release/bioc/html/rtracklayer.html) package, so please [cite](https://academic.oup.com/bioinformatics/article/25/14/1841/225816) the package when using it.

WARNING: this is a very simplified approach for getting approximately good results, for more accurate results use the original method proposed in the paper by [Petryk et al. 2018](https://www.nature.com/articles/ncomms10208).

## Requirements

### Input data

An RFD track in bigWig format created by BAMscale. In this example we will find OK-seq strand switches obtained form [here](https://github.com/ncbi/BAMscale/wiki/Detailed-Use:-OKseq-RFD-(Replication-Fork-Directionality)-Track-Generation)

### Input script

We added an R [script](https://github.com/ncbi/BAMscale/blob/master/R/OKseq_switches.R) to the main page. This script takes as input one argument, which is the RFD track in bigWig format created by BAMscale.

### Library

You will need R, and the [rtracklayer](https://bioconductor.org/packages/release/bioc/html/rtracklayer.html) package. See page for installation. 

If you have Bioconductor already installed, then simply open an R session and run:

    BiocManager::install("rtracklayer")


Additionally the [argparse](https://cran.r-project.org/web/packages/argparse/vignettes/argparse.html) package is needed to parse the command line arguments of the script. This can be installed in an R session:

    install.packages("argparse")


## Usage example

    Rscript R/Replication_timing_segmenter.R GSE131417_GSM3227969_Repli_seq_aB_48h_NT_rep1_vs_Repli_seq_rB_0h_NT_rep1.reptime.bw

This command will create a BED file names **GSE131417_GSM3227969_Repli_seq_aB_48h_NT_rep1_vs_Repli_seq_rB_0h_NT_rep1.reptime.bed**

Here is a visualization of the output bigwig file and replication timing segments:

## Objective
Assignment 1 Data selection

Time estimated: 5hrs

Time taken: 12 hrs

Date started: 2025-01-25

Date completed: 2025-02-11


## Progress
1. ***Selecting a dataset***

Firstly there are some conditions that the dataset must fulfil:
* Has good coverage
* Not older than 10 years
* Has sufficient numbers of replicates
* Collected under interesting conditions
* Contains at least 2 classes, or conditions to enable differential expression calculation
mapped to unique human gene identifiers.
* Must be RNASeq data
* Is human cells or tissue

I first looked around on [GEO](https://www.ncbi.nlm.nih.gov/geo/) for an interesting experiment. Something that I'm really passionate about is fitness and I wanted to find something related to this for my dataset.

A dataset that I found is [GSE195585](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE195585) and the study relates to resistance training and collagen supplementation.

It also fulfils the following criteria:
* It uses human skeletal muscle tissue
* Interesting experiment as it investigates the effects of collagen peptide supplementation with resistance exercise on skeletal muscle gene expression which is a physiological response. 
* Contains 2 classes: Collagen peptide supplementation and control/ placebo
* Is RNASeq data
* Published in 2022
* Has sufficient numbers of replicates as the study was performed with 30 participants in a randomized, controlled, double-blinded trial
* I believe it measures a good amount of genes based on the platform BGISEQ-500

** Watching Lectures
Before getting started with A1, I first watched the lectures 4 and 5 as these were very important to learn how to clean the data and normalize it

# Summary of Analysis and Assignment Task

## Installing Necessary Packages

First installed and loaded several R packages (`BiocManager`, `GEOquery`, `edgeR`, `biomaRt`, and `knitr`)

## Downloading the Data

1. Downloaded the dataset and supplementary files from the GEO database.
2. Combined the gene expression data from individual sample files into a single dataframe for analysis.

## Mapping Gene IDs to HUGO Symbols

1. Checked for `NA` values and duplicated genes.
2. Using `biomaRt`, I mapped the gene IDs to HUGO symbols.

## Cleaning the Data

1. Removed rows with `NA` HUGO symbols and rows with no expression across all samples.
2. Replaced empty gene symbols with gene IDs.
3. Handled duplicated HUGO symbols by removing them.
4. Filtered out low gene counts by setting a threshold of **1 count per million (CPM)** in at least **15 samples**.

## Normalization

1. Created density plots to visualize the data before and after removing low count genes.
2. Applied **TMM normalization** to the dataset and plotted the data

{{CC-BY}}

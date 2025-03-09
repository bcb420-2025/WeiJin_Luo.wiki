## Objective
Assignment 2 - Differential Gene expression and Preliminary ORA

Time estimated: 10hrs

Time taken: 12 hrs

Date started: 2025-03-01

Date completed: 2025-03-11

## Introduction
The goal of this assignment is to do a differential gene expression analysis and ORA for the dataset that I chose in assignment 1

## Progress
1. ***Continuation from assignment 1***

Because we are building off what we did in assignment 1, there were a few things that I needed to with my assignment 1 work before I could truly get started on this assignment.

Firstly, I didn't create any MDS plots for my assignment 1 so for my assignment 2 I started off by creating a MDS for my dataset that I generated in assignment 1.

2. ***Differential expression analysis***

I initially had quite a few problems with my DE analysis when I first started working on A2 that I want to note. Firstly when I did my assignment 1, I only chose data from one time point (4h) and only extracted the data for placebo group at 4h and treatment group at 4h. This proved to be not enough data when I was doing my DE analysis. Initially, the 2 groups that I was comparing were the Placebo group at 4h and the treatment group at 4h. Doing this, I wasn't able to get any genes that pass the p-value threshold, and quite frankly, when I looked at the MDS plot, it didn't seem that there was any grouping/ patterns at all. This prompted me to take a closer look at the paper and that's when I realized that I was doing the analysis incorrectly. What I should have been doing is comparing the placebo baseline (0h) to placebo at 4h, then comparing the treatment baseline (0h) to treatment at 4h, then looking at how the treatment affected gene expression between the two groups. Thus, I needed to go back to my assignment 1 code to make some modifications to also add in the baseline data from both groups. After doing so I was able to continue assignment 2.

3. ***ORA Analysis***

I think this section when quite smoothy however it took some time learning how to use the g::Profiler in R. In the results it was nice to see that some of the pathways that the authors mentioned in the original paper that were upregulated could actually be seen in my ORA results. However, I'm not entirely certain how confidently I can say just from the ORA analysis and my findings in A2 can completely support the conclusion made by the authors, as we can see that actually both placebo and treatment have a effect on gene expression as both groups still did the resistance training but to what extent the treatment effect was isn't immediately clear just from our analysis.

## Conclusions
Overall, the assignment went well, but a key lesson was the importance of thoroughly understanding the dataset and experimental design before starting the analysis. Closer attention to the original paper could have saved significant time and effort.

{{CC-BY}}

## Objective
Assignment 3 - Data set Pathway and Network Analysis

Time estimated: 10hrs

Time taken: 12 hrs

Date started: 2025-03-23

Date completed: 2025-04-01

## Introduction
Take the ranked data that was created in Assignment #2 and perform non-thresholded pathway analysis. Once you performed pathways analysis you summarize and visualize your results using Cytoscape and the Enrichment map pipeline.

## Progress
1. ***GSEA***
* In order to create the rank file, I found the [GSEA tutorial](https://baderlab.github.io/CBW_Pathways_2023/gsea-lab.html) super helpful
* Running the GSEA analysis from R was also quite straightforward as I just re-used most of the code that I already had from the GSEA [homework assignment](https://github.com/bcb420-2025/WeiJin_Luo/wiki/Homework-Assignment:-GSEA)
* While running the GSEA was pretty easy, my results from GSEA when compared to the ORA from A2 were quite different, I touch on this some more in the assignment paper

2. ***Enrichment Map in Cytoscape***
I did the Enrichment Map section of the assignment using the Cytoscape Desktop App.

* Firstly I installed Cytoscape App, then went to App Store and installed following Apps: AutoAnnotate (v1.5.2), clusterMaker2 (v2.3.4), EnrichmentMap (v3.5.0), WikiPathways (v3.3.11), WordCloud (v3.1.4)
* After running the GSEA and inputting the GSEA output files. I initially tried using an FDR cutoff value of 0.05, however, when I looked at the results, there was only 1 node that showed up in my enrichment map. I hypothesize that maybe a cutoff value of 0.05 may be too stringent for smaller datasets or weaker signals, which could be the case for my dataset. Thus I decided to use a FDR cutoff value of 0.1
![single_node](https://github.com/user-attachments/assets/f004367d-2674-4124-8a81-15bc5973cdab)

* I also followed the instructions in the required [reading](https://q.utoronto.ca/courses/378047/files/35404405?module_item_id=6384438) to create the collapsed theme network  


3. ***Post Analysis***

For the post analysis, I decided to do option 2 and visualize a pathway that I found in my enrichment map. I initially had 2 pathways that could have analyzed, but I ended up choosing the NFR2 pathway because Cytoscape has better integration with Wikipathways and I was able to find some papers that could better explain the possible reason why I was able to see that pathway in my Enrichment Map

{{CC-BY}}

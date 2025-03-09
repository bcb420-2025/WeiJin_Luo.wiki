# Workflow
1. Download gene list from homework course GitHub
2. Go to [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) website
2. In the data sources set: Reactome, Go biologoical process, and Wiki pathways and uncheck everything else
3. In the advanced tab set the significance threshold to Benjamini hochberg
4. Upload the file and run the query

# Questions
1. What is the top term returned in each data source?
GO:BP: Immune Response

REAC: Immune System

Wiki pathways: TYROBP causal network in microglia

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

GO:BP: Immune Response: T: 2008 Q: 425

REAC: Immune System: T:2079 Q:333

Wiki pathways: TYROBP causal network in microglia: T: 60 Q: 302

How many genes from our query are found in the above genesets?

GO:BP: Immune Response: TnQ: 256

REAC: Immune System: TnQ: 218

Wiki pathways: TYROBP causal network in microglia: TnQ: 27

Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

GO:BP: antigen processing and presentation

REAC: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell

Wiki pathways: TYROBP causal network in microglia

Which of the 4 ovarian cancer expression subtypes do you think this list represents?

I would think immunoreactive.

Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?
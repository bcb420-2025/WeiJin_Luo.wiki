## Objective
Practise using GSEA

Time estimated: 2 h 

Time taken 2 h 

Date started: 2025-03-18

Date completed: 2025-03-18


## Progress
1. Firstly, I downloaded the [mesenchymal vs immuno rank](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk) file to my computer
2. Next I read through https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html on how to run GSEA from R. I chose to use the image from [baderlab workshop docker image](https://hub.docker.com/r/risserlin/workshop_base_image) since it already had GSEA pre-installed so I could save some time with the setup
3. Next I setup a [R file](https://github.com/bcb420-2025/WeiJin_Luo/blob/main/HW_GSEA/GSEA_HW.R) to run GSEA and view my output results 

## Questions:
1. Explain the reasons for using each of the above parameters.

For the maximum geneset size of 200, Large gene sets are often too broad and excluding large gene sets improves the specificity of the analysis and reduces noise.

For the minimum genset size of 15, Small gene sets may not provide enough statistical power and excluding small gene sets reduces the likelihood of false positives and improves the robustness of the results.


2. **Top gene set returned for the Mesenchymal sub type?**

HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

**What is its pvalue, ES, NES and FDR associated with it?**

Enrichment Score (ES): 0.86477774

Normalized Enrichment Score (NES): 2.5465863

FDR q-value | 0.0

**How many genes in its leading edge?**
81

**What is the top gene associated with this geneset.**
FBN1

2. **Top gene set returned for the Mesenchymal sub type?**

HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

**What is its pvalue, ES, NES and FDR associated with it?**

Enrichment Score (ES): 0.86477774

Normalized Enrichment Score (NES): 2.5465863

FDR q-value: 0.0

**How many genes in its leading edge?**
81

**What is the top gene associated with this geneset.**
FBN1

3. **Top gene set returned for the Immunoreactive subtype?**
HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE

**What is its pvalue, ES, NES and FDR associated with it?**
Enrichment Score (ES): -0.8557666

Normalized Enrichment Score (NES): -2.8944414
FDR q-value: 0.0

**How many genes in its leading edge?**
57

**What is the top gene associated with this geneset.**
PROCR

{{CC-BY}}

1. Work through the RNASeq labs from the beginning: quality assessment, trimming, read mapping, quantification, and differential expression. Use the course data provided in the materials.
2. Document every step on your own wiki as you go. Do not just link to Ryan's wiki and say "I did this." Your wiki should contain the actual commands you ran, on our systems, with your paths.
3. Produce, at minimum:
* A MultiQC report covering your raw reads and your trimmed reads. (Update from 11/23/26 - we found that the reads didn't need trimming in the labs and didn't do trimming, so you can provide raw read multiqc)
* Mapping statistics for every sample from samtools stats, combined with multiqc (this is not in Ryan's labs, but we learned it in module 2)
* A DESeq2 (or equivalent) results table of differentially expressed genes, with your significance thresholds stated explicitly.
* At least two diagnostic/result plots — e.g. PCA or sample-distance heatmap, plus an MA plot or volcano plot.
4. Go one step past the materials. Pick one of the following and do it:
* A functional enrichment analysis (GO or KEGG) on your DE gene set, and interpret the top terms biologically.
* A re-analysis with one parameter or tool swapped (different trimming stringency, different aligner, different normalization/filtering threshold), with a direct comparison of how many genes change call status and why.
* A heatmap of the top ~50 DE genes with sample clustering, interpreted against the experimental design.
Redo the same pipeline on a different set of data (maybe your own data!)


Ella to do before turning in:
- add paths to all of the multi qc info 
- add deg graphs from r studio server 
- PCA and others 
- heatmap or functional enrichment analysis 
- put a link to other git hub for the heifer project
-reflection

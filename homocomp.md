The script [**homocomp**](homotools/homocomp) implements homologous searching and visualization of the comparison. With a query gene sequence, homologous sequences can be identified in a genome. The homologous gene could be found if a related GTF is supplied. The alignment between two homologous regions are plotted.

## required data
1. a query sequence
2. a blast database

**Notes**  
The blast database can be produced by the following script.
```
makeblastdb -in <seq> --dbtype nucl
```
## run 1
If the query sequence is from a gene, [**geneseq**](homotools/geneseq) can help retrieve data. In this case, the Zm00001eb001720 sequence extracted is used to find a matched region in A188.
### scripts of run 1
```
query=wikiexample/2_geneseq/1o_geneseq/1o_geneseq.1.Zm00001eb001720.fasta
ref_db=wikiexample/1_data/blastDB/A188
prefix=1o_homocomp

perl homocomp \
	--prefix $prefix \
	--query $query \
	--db $ref_db
```

### major output files from run 1
```
1o_homocomp.5b.delta.txt
1o_homocomp.5c.filt.delta.txt
1o_homocomp.5f.uniq.filt.delta.txt
1o_homocomp.o1.alnplot.pdf
1o_homocomp.o2.filt.alnplot.pdf
1o_homocomp.o3.uniq.filt.alnplot.pdf
1o_homocomp.o4.dotplot.pdf
1o_homocomp.o5.filt.dotplot.pdf
1o_homocomp.o6.uniq.filt.dotplot.pdf
```
Files suffixed with txt are outputs of NUCmer alignments between two sequences. xxx.5b.delta.txt includes raw alignments; xxx.5c.filt.delta.txt includes alignments after filtering based on the input criteria (identity and coverage); xxx.5f.uniq.filt.delta.txt includes unique alignments after filtering based on the input criteria. These alignments are used to produced alnplots and dotplots.

Here is the alnplot of 1o_homocomp.o2.filt.alnplot.pdf:  
<img src="https://github.com/liu3zhenlab/homotools/blob/main/wikiexample/images/1o_homocomp.o2.filt.alnplot.png" alt="alnplot_1" width=450 />

## run 2
### scripts of run 2
We can add a BED file to highlight the query regions by using --qryadd. 
The parameter --dbacc can be used to add the accession/genotype of the reference/target sequence.  
We can supply a GTF gene annotation file by using --tgtf to allow to find the best matched gene in ref/target.  
```
query=wikiexample/2_geneseq/1o_geneseq/1o_geneseq.1.Zm00001eb001720.fasta
query_bed=wikiexample/2_geneseq/1o_geneseq/1o_geneseq.4.pos.adjusted.gtf.bed/Zm00001eb001720_T001.adjusted.bed
ref_db=wikiexample/1_data/blastDB/A188
ref_name=A188
target_gtf=wikiexample/1_data/gtf/A188.gtf
prefix=2o_homocomp

perl homocomp \
	--prefix $prefix \
	--query $query \
	--qryadd $query_bed \
	--db $ref_db \
	--dbacc $ref_name \
	--tgtf $target_gtf
```
### outputs from run 2 are similar to outputs from run 1
Here is the alnplot of 2o_homocomp.o2.filt.alnplot.pdf:  
<img src="https://github.com/liu3zhenlab/homotools/blob/main/wikiexample/images/2o_homocomp.o2.filt.alnplot.png" alt="alnplot_2" width=450 />

## other options

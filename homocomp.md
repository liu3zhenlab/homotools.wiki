
## required data
1. a query sequence
2. a BED file containing features of the query sequence (optional)
3. a blast database

*Notes*  
If the query sequence is a gene sequence, both 1 and 2 can be obtained from the [**geneseq**](homotools/geneseq) output.  
The blast database can be produced by the following script.
```
makeblastdb -in <seq> --dbtype nucl
```

## running code
Required datasets 1&2 can be obtained from the [**geneseq**](homotools/geneseq) output. Once we have these required data, we can run [**homocomp**](homotools/homocomp).
```
query=../2_geneseq/1o_geneseq/1o_geneseq.1.Zm00001eb001720.fasta
query_bed=../2_geneseq/1o_geneseq/1o_geneseq.4.pos.adjusted.gtf.bed
ref_db=../1_data/blastDB/A188
prefix=1o_homocomp_1

perl ../../../homocomp \
	--prefix 
	--query $query \
	--qrybed $query_bed \
	--db $ref_db
```

# input data


## outputs

## other options

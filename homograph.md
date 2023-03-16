The script **homograph** visualizes alignments of homologous sequences, determines number of haplotypes, and views the haplotype alignment graph.

## required data
1. a FASTA reference sequence
2. a BED file annotating the reference sequence with 7 columns separated by tabs
3. a directory containing FASTA sequences homologous with the reference sequence

## run
```
datadir=wikiexample/1_data/homograph
perl /homes/liu3zhen/scripts2/homotools/homograph \
	--ref $datadir/0_ref/B73.fasta \
	--genebed $datadir/0_ref/B73.bed \
	--fasdir $datadir/1_fas
```


## major output - haplotype alignment graph  
<img src="https://github.com/liu3zhenlab/homotools/blob/main/wikiexample/images/hgout.5.msa.png" alt="msa" width=450 />

The figure integrates data from multiple sources. From the top to the bottom, three areas are in the figure.
1. Rectangles stand for features (e.g., exon and CDS) annotated in the BED input based on the alignment coordinates. Colors are defined in the input BED. The underlying orange lines indicated the range of each feature, which could be split by a gap in the alignment.

2. Counts of polymorphic sites per alignment block that do not include gaps, which means that only the substitution is considered. The Y-axis unit is at the scale of log10.

3. Plotting of multiple sequence alignment. Each rectangle represents an alignment block without a gap. Light blue represents conserved regions with no substitution polymorphisms. The gradient colors from light yellow to orange indicate the divergent levels from the consensus sequences, from low divergence to high divergence, respectively. Names of taxa are prefixed with cluster groups (c_number).
	
The script [**homograph**](homotools/homograph) visualizes alignments of homologous sequences, determines number of haplotypes, and views the haplotype alignment graph.

## required data
1. a FASTA reference sequence
2. a BED file annotating the reference sequence with 7 columns separated by tabs
3. a directory containing FASTA sequences homologous with the reference sequence

## run
```
datadir=wikiexample/1_data/homograph
perl /homes/liu3zhen/scripts2/homotools/homograph \
	--threads 4 \
	--ref $datadir/0_ref/B73.fasta \
	--genebed $datadir/0_ref/B73.bed \
	--fasdir $datadir/1_fas
```
	
<img src="https://github.com/liu3zhenlab/homotools/blob/main/wikiexample/images/hgout.5.msa.png" alt="msa" width=450 />
	
The script homostack visualizes alignments among multiple homologous sequences.

## required data
1. multiple query sequences
2. BED files with highlight regions (optional)
   [format, 7 columns separated by Tab]:
   chr start(0-based) end(1-based) label height(0.01-0.1) strand(+/-) color(R compatible)

## example

### running script
Parameter --seq is for a fasta sequence input and parameter --bed is for the BED highlight file. This is a  pair. Once --bed is used for one sequence, other sequences should be paired with their own input. If no BED file for a sequence, "--bed none" can be specified.
```
seq01=/wikiexample/1_data/mads69/B73/MAD69/MAD69.3.Zm00001eb143080.fasta
bed01=/wikiexample/1_data/mads69/B73/MAD69/MAD69.2.transcripts/Zm00001eb143080_T001.adjusted.bed
seq02=/wikiexample/1_data/mads69/B97/MAD69/MAD69.3.Zm00018ab147610.fasta
bed02=/wikiexample/1_data/mads69/B97/MAD69/MAD69.2.transcripts/Zm00018ab147610_T001.adjusted.bed
seq03=/wikiexample/1_data/mads69/Ms71/MAD69/MAD69.3.Zm00035ab147480.fasta
bed03=/wikiexample/1_data/mads69/Ms71/MAD69/MAD69.2.transcripts/Zm00035ab147480_T001.adjusted.bed

perl homostack \
    --seq $seq01 --annot $bed01 \
    --seq $seq02 --annot $bed02 \
    --seq $seq03 --annot $bed03
```

### output plot
<img src="https://github.com/liu3zhenlab/homotools/blob/main/wikiexample/images/hgout.5.msa.png(https://github.com/liu3zhenlab/homotools/blob/main/wikiexample/images/hgout.5.msa.png)" alt="stackplot" width=450 />

## other options


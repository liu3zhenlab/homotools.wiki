# geneseq
In many scenarios, we have a gene name and would like to extract gene sequences, including sequences of genes, transcripts, coding regions, and/or protein sequences. I will use a maize gene as an example to show this.

## required data
1. gene name (Zm00001d002425)
2. reference genome (B73Ref4.fa)
3. gene annotation (Zea_mays.B73_RefGen_v4.46.gtf)

Once we have these required data, we can run [**geneseq**](homotools/geneseq) to extract related data.
```
# input data
gene=Zm00001d002425
source_ref=B73Ref4.fa
source_gtf=Zea_mays.B73_RefGen_v4.46.gtf
source_seq_dir=1o_geneseq

# fas extraction
geneseq --fas $source_ref \
    --gtf $source_gtf \
    --gene $gene \
```

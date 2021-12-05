# geneseq
In many scenarios, we have a gene name and would like to extract gene sequences, including sequences of genes, transcripts, and coding regions. I will use a maize gene as an example.

## required data
1. gene name (Zm00001d002425)
2. reference genome (B73Ref4.fa)
3. gene annotation (Zea_mays.B73_RefGen_v4.46.gtf)

## running code
Once we have these required data, we can run [**geneseq**](homotools/geneseq) to extract related data.
```

# input data
gene=Zm00001d002425
source_ref=B73Ref4.fa
source_gtf=Zea_mays.B73_RefGen_v4.46.gtf
source_seq_dir=1o_geneseq

# fas extraction
geneseq \
    --fas $source_ref \
    --gtf $source_gtf \
    --gene $gene \
    --prefix $source_seq_dir
```
## outputs
Four files below were extracted from reference and GTF files:
```
1o_geneseq.1.Zm00001d002425.fasta
1o_geneseq.2.Zm00001d002425.length
1o_geneseq.3.Zm00001d002425.original.bed
1o_geneseq.3.Zm00001d002425.original.gtf
```
In addition, two directories were produced. One including GTF and BED files with new coordinates adjusted to the extracted genomic sequence of the gene. The other contains genomic sequences with exon sequences capitalized and coding sequences bolded. The coding sequencing was implemented with the Markdown format with "**". Therefore, the file needs to be opened as a Markdown file to see bold highlights.
```
1o_geneseq.4.pos.adjusted.gtf.bed
1o_geneseq.5.cdna.highlighted
```

## other options
```
--othergff|o <file> : other GTF/GFF files containing other features (optional)
                      Note: multiple GTF/GFFs can be input by reusing --othergff
--cds|c <file>      : a fasta file containing coding sequences of the gene (optional)
--cdna|d <file>     : a fasta file containing transcript sequences of the gene (optional)
--protein|a <file>  : a fasta file containing protin sequences of the gene (optional)
```
These options are used to supply additional data. If any of them is supplied, the related data matching the gene or transcripts will be extracted.

```
--ext5|e <num>      : bp extension from 5' site (0)
--ext3|x <num>      : bp extension from 3' site (0)
```
These two parameters are used to extend the genomic sequence from 5' and/or 3' ends.
In many scenarios, we have a gene name and would like to extract gene sequences, including sequences of genes, transcripts, and coding regions. I will use a maize gene as an example.

## required data
1. gene name (Zm00001eb001720) # knox1
2. reference genome (B73.fasta)
3. gene annotation (B73.gtf)

## running code
Once we have these required data, we can run [**geneseq**](homotools/geneseq) to extract related data.
```
# input data
gene=Zm00001eb001720
source_ref=../1_data/genome/B73.fasta
source_gtf=../1_data/gtf/B73.gtf
source_seq_dir=1o_geneseq

# fas extraction
../../../geneseq \
    --fas $source_ref \
    --gtf $source_gtf \
    --gene $gene \
    --prefix $source_seq_dir
```
## outputs
Four files below were extracted from reference and GTF files:
```
1o_geneseq.1.Zm00001eb001720.fasta
1o_geneseq.2.Zm00001eb001720.length
1o_geneseq.3.Zm00001eb001720.original.bed
1o_geneseq.3.Zm00001eb001720.original.gtf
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

## full usage
```
Usage: geneseq --fas <fasta> --gene <genename> --gtf <GTF> [options]
- extract fasta sequence and gtf information for the input gene
- produce a new gtf with adjusted positions relative to gene fasta
- also can extract other features, cds, cdna, protein sequences of the genes
[Options]
  --fas|f <file>      : reference fasta file (required)
  --gene|i <str>      : gene name (required)
  --gtf|g <file>      : GTF file (required)
  --prefix|p <str>    : prefix name for outputs (geneseq)
  --ext5|e <num>      : bp extension from 5' site (0)
  --ext3|x <num>      : bp extension from 3' site (0)
  --othergff|o <file> : other GTF/GFF files containing other features (optional)
                        Note: multiple GTF/GFFs can be input by reusing --othergff
  --cds|c <file>      : a fasta file containing coding sequences of the gene (optional)
  --cdna|d <file>     : a fasta file containing transcript sequences of the gene (optional)
  --protein|a <file>  : a fasta file containing protin sequences of the gene (optional)
  --help|h            : help information
```

#### Output from geneseq

```
FASTA of gene sequence         : <prefix>.1.<gene>.fasta
Length of gene sequence        : <prefix>.2.<gene>.length
Annotation BED                 : <prefix>.3.<gene>.original.bed
Annotation GTF                 : <prefix>.3.<gene>.original.gtf
Pos-adusted annotations        : <prefix>.4.pos.adjusted.gtf.bed (directory)
gene sequence w/annotation     : <prefix>.5.cdna.highlighted (directory)

(optional outputs)
GFF or GTF of other features   : <prefix>.6.other.gffs  (directory)
CDS, cDNA, protein sequences   : <prefix>.7.cds.cdna.prot (directory)
```
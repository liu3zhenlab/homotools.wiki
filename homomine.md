The script homomine search for a homologous sequence and annotate all variants.

## required data
1. a valid query gene name
2. a directory storing query genomic data
   - a FASTA genome sequence, required (\<query\>.fasta)
   - a BLAST+ database of <query.fast>, required (\<query\>.fasta.n*)
   - a GTF gene annotation file, required (\<query\>.gtf)
   - A TE annotation file, optional (\<query\>.TE.gff3)  
**Note**: all file suffixes are fixed. No suffixes can be replaced by others.

3. a directory storing target genomic data
   - a FASTA genome sequence, required (\<target\>.fasta)
   - a BLAST+ database of <target.fast>, required (a set of \<target\>.fasta.n*)
   - a GTF gene annotation file, required (\<target\>.gtf)
   - A TE annotation file, optional (\<target\>.TE.gff3)

## procedure
1. Extract the gene sequence and the gene structure for the input gene ID
2. Search for the best homolog in a targeted genome, identify and annotate polymorphisms, including SNP, INDEL, and structural variation (SV)

## run
```
qrygene=Zm00001eb000510
datadir=wikiexample/1_data/homomine
perl homomine \
  --qrygene $qrygene \
  --qrydir $datadir/B73 \
  --qrybase B73 \
  --tgtdir $datadir/A188 \
  --tgtbase A188
```

## major output - a HTML output
An example HTML output can be view [Zm00001eb000510.homomine.report.html](https://github.com/liu3zhenlab/homotools/blob/main/wikiexample/images/Zm00001eb000510.homomine.report.html)
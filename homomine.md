The script homomine search for a homologous sequence and annotate all variants.

## required data
1. a query gene name
2. a directory storing query genomic data
   - a FASTA genome sequence, required (<query>.fasta)
   - a BLAST+ database of <query.fast>, required (<query>.fasta.n*)
   - a GTF gene annotation file, required (<query>.gtf)
   - A TE annotation file, optional (<query>.te.gff3)
**Note**: all file suffix are fixed. 
3. a directory storing target genomic data
   - a FASTA genome sequence, required (<target>.fasta)
   - a BLAST+ database of <target.fast>, required (<target>.fasta.n*)
   - a GTF gene annotation file, required (<target>.gtf)
   - A TE annotation file, optional (<target>.te.gff3)

## procedure

## run
```
perl homomine \
  --qrygene $qrygene \
  --qrydir ~/references/maizeCurGenomes/DBs/B73-5.0 \
  --qrybase B73-5.0 \
  --tgtdir ~/references/maizeCurGenomes/DBs/A188v1 \
  --tgtbase A188v1 \
  --cleanup
```

## major output - a HTML output

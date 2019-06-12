This page documents the scripts we developed to dump sequences or data from ensembl databases.
The dump scripts are save under scripts/dump-scripts/ of this repo (gramene-ensembl)


# Preparation

You need to install ensembl API under /usr/local/ensembl-live/ before running them. Otherwise you need to modify the script to set the environment variable to the right location, if you are running on brie, then the API is already installed there.

$ENV{'GrameneEnsemblDir'} = '/usr/local/ensembl-live/'; 

# 1. Dump Genomic DNA

DNA, cDNA and Protein (FASTA)
Genomic DNA sequence (EMBL and GenBank flatfile dumps)
Ensembl core databases and specific features (MySQL and simple text format)
Species-centered data including comparative genomics annotations (TSV)
Gene annotations (GTF and GFF3)
Variation data (GVF and VCF)
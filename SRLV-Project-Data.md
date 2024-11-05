## Genome Length Reference Sequences 

The SRLV extension layer incorporates a set of genome-length SRLV reference sequences, described [here](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV/blob/main/tabular/extension/srlv/srlv-refseqs.tsv).

To generate a revference phylogeny, phylogenetic relationships of these reference isolates were reconstructed using a maximum likelihood as implemented in RAXML. 

A **[pdf file](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV/blob/main/trees/internal/srlvReferencePhylogenyMidpointRerooted.tree.pdf)** of the annotated phylogeny is included in this repo.

The SRLV extension layer incorporates all published SRLV sequence data linked to associated metadata, including information that is sequence-associated (length, publication date); taxonomic (viral genotype, subtype); and isolate-associated (isolation host species, date and location of sampling, isolation source).

## Nuccore Sequences 

A comprehensive set of SRLV sequences downloaded from NCBI Nucleotide (GenBank). 

These sequences are linked to cleaned, standardised [metadata](#).

Metadata are extracted from GenBank XML and standardised using GLUE's `GenbankXmlPopulator` module.

* * * * *
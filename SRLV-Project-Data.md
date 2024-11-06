## Genome Length Reference Sequences 

The SRLV extension layer incorporates a set of genome-length SRLV reference sequences obtained from NCBI Nucleotide, in a source called 'ncbi-refseqs-srlv'.

The isolate and sequence data associated with these sequences can be found [here](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV/blob/main/tabular/extension/srlv/srlv-refseqs.tsv).

To generate a reference phylogeny, phylogenetic relationships of these reference isolates were reconstructed using a maximum likelihood as implemented in RAXML. A **[pdf file](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV/blob/main/trees/internal/srlvReferencePhylogenyMidpointRerooted.tree.pdf)** of the annotated phylogeny is included in this repo.

The reference phylogeny defines the following genotypes and subtypes:

-   **Genotype A**: A0, A1, A3, A4, A8, A18
-   **Genotype B**: B1, B2, B3
-   **Genotype C**
-   **Genotype E**: E1, E2

The SRLV extension layer incorporates all published SRLV sequence data linked to associated metadata, including information that is sequence-associated (length, publication date); taxonomic (viral genotype, subtype); and isolate-associated (isolation host species, date and location of sampling, isolation source).

## Nuccore Sequences 

This extension contains a regularly updated, comprehensive set of SRLV sequences downloaded from NCBI Nucleotide (GenBank), in a source called 'ncbi-nuccore-srlv'. This set excludes the genome length references described above.

These sequences are linked to cleaned, standardised [metadata](#).

Metadata are extracted from GenBank XML and standardised using GLUE's `GenbankXmlPopulator` module. However, in some cases isolate data are missing from GenBank entries. For many of these cases, we have obtained the values of missing data fields (as part of our SRLV origins investigation) and these missing values are 'patched in' to the Lentivirus-GLUE database when SRLV extension layer  is constructed, using GLUE's `textFilePopulator` module. The configuration of this bespoke data importer module is contained within this extension, and can be viewed [here](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV/blob/main/modules/build/extension/srlv/sideDataImporterSrlv.xml).

* * * * *
Genome-Length Reference Sequences
---------------------------------

The SRLV extension layer includes a set of genome-length SRLV reference sequences from NCBI Nucleotide, in a source called "ncbi-refseqs-srlv."

Details for each isolate and sequence can be found in the accompanying [data file](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV/blob/main/tabular/extension/srlv/srlv-refseqs.tsv).

A reference phylogeny was generated using maximum likelihood phylogenetic reconstruction, implemented in RAXML. An annotated phylogeny **[PDF](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV/blob/main/trees/internal/srlvReferencePhylogenyMidpointRerooted.tree.pdf)** is provided in this repository.

The reference phylogeny defines the following genotypes and subtypes:

-   **Genotype A**: A0, A1, A3, A4, A8, A18
-   **Genotype B**: B1, B2, B3
-   **Genotype C**
-   **Genotype E**: E1, E2


* * * * *

Sequence-Linked 'Side Data'
---------------------------

Additionally, this SRLV extension layer includes comprehensive metadata linked to each SRLV sequence. Metadata categories include:

-   Sequence information (length, publication date)
-   Taxonomic data (genotype, subtype)
-   Isolate data (host species, sampling date, location, isolation source)

* * * * *

Nuccore Sequences
-----------------

The SRLV extension layer contains a regularly updated set of SRLV sequences downloaded from NCBI Nucleotide (GenBank), under the source "ncbi-nuccore-srlv." This set excludes the genome-length references listed above.

These sequences are linked to standardized [metadata](#) extracted from GenBank XML using GLUE's `GenbankXmlPopulator` module. In cases where isolate data are missing from GenBank entries, we have supplemented these fields with values obtained through our SRLV origins investigation. Missing data are added to the Lentivirus-GLUE database using GLUE's `textFilePopulator` module, configured in this [XML file](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV/blob/main/modules/build/extension/srlv/sideDataImporterSrlv.xml).

Genotype and subtype assignments for all nuccore sequences, previously calculated using a maximum likelihood-based [genotyping tool](https://github.com/giffordlabcvr/Lentivirus-GLUE/wiki/SRLV-Genotyping-Tools) provided with this extension, are also imported from a [tabular file](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV/blob/main/tabular/extension/srlv/srlv-mlca-results.tsv).

* * * * *

Alignment Tree
--------------

This extension layer establishes a dedicated alignment tree, rooted on bovine viruses, complementing the genus-level alignment tree created during the Lentivirus-GLUE build.

The alignment tree defines three clade categories:

1.  **Subgenus**: Ovine-Caprine
2.  **Genotype**: Follows established nomenclature, with Genotype C grouped as a subtype within the broader B-like clade. This grouping aligns with the rooted SRLV phylogeny.
3.  **Subtype**: Defined only for subtypes established by the complete genome phylogeny. Sequences without subtype assignments may represent unique lineages for which genome-length sequences are unavailable.

* * * * *
Consensus Reference Sequences
-----------------------------

### Overview

For each lentiviral paleovirus species, we have defined a "master" reference sequence. These represent reconstructed genomes of ancestral lentiviruses, which gave rise to ERV lineages.

### Reference Sequences

Click to download each sequence in FASTA format:

-   **Rabbit endogenous lentivirus K (RELIK):** [Download RELIK-con](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/sources/erv/fasta-refseqs-erv/RELIK-con.fna)
-   **Prosimian immunodeficiency virus 1 (PSIV1):** [Download PSIV1-con](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/sources/erv/fasta-refseqs-erv/PSIV1-con.fna)
-   **Prosimian immunodeficiency virus 2 (PSIV2):** [Download PSIV2-con](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/sources/erv/fasta-refseqs-erv/PSIV2-con.fna)
-   **Mustelid endogenous lentivirus (MELV):** [Download MELV-con](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/sources/erv/fasta-refseqs-erv/MELV-con.fna)
-   **Dermopteran endogenous lentivirus (DELV):** [Download DELV-con](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/sources/erv/fasta-refseqs-erv/DELV-con.fna)
-   **Springhare endogenous lentivirus (SpELV):** [Download SpELV-con](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/sources/erv/fasta-refseqs-erv/SpELV-con.fna)

### Genome Feature Definitions

Putative ancestral open reading frames (ORFs) encoding accessory genes have been identified in many endogenous lentiviruses. In some cases these represent clear homologs of the accessory genes found in exogenous lentiviruses, but in others it remains unclear whether they are homologs of previously described accessory genes or distinct genes. We therefore extended the set of lentivirus [genome features](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/glue/build/erv/lentiErvFeatures.glue) defined in our core project to include these putatively distinct genes.


### Supplemental Resources

-   **Genome feature annotations:** [View feature annotations](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/glue/build/erv/lentiErvReferences.glue)
-   **Auxiliary metadata in tabular format:** [View table](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/tabular/erv/erv-refseqs-side-data.tsv)

* * * * *

Annotated Consensus Reference Sequences (PDFs)
----------------------------------------------

Figures illustrating snnotated paleovirus reference sequences, as collated from published manuscripts, are available in PDF format for each species:

* Rabbit endogenous lentivirus K: [RELIK](https://github.com/giffordlabcvr/Lentivirus-GLUE/wiki/pdf/RELIK.pdf)
* Prosimian immunodeficiency virus 1: [pSIV-1](https://github.com/giffordlabcvr/Lentivirus-GLUE/wiki/pdf/pSIV1.pdf)
* Prosimian immunodeficiency virus 2: [pSIV-2](https://github.com/giffordlabcvr/Lentivirus-GLUE/wiki/pdf/pSIV2.pdf)
* Mustelid endogenous lentivirus: [MELV](https://github.com/giffordlabcvr/Lentivirus-GLUE/wiki/pdf/MELV.pdf)
* Dermopteran endogenous lentivirus: [DELV](https://github.com/giffordlabcvr/Lentivirus-GLUE/wiki/pdf/DELV.pdf)
* Springhare endogenous lentivirus: [SpELV](https://github.com/giffordlabcvr/Lentivirus-GLUE/wiki/pdf/SpELV.pdf)


* * * * * 

Raw Sequence Data (Individual ERV Loci)
---------------------------------------

### Overview

1.  **[FASTA sequences](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/tree/main/sources/erv/fasta-digs-erv)**: these sequences represent lentiviral ERVs identified in the **[whole genome sequences](https://www.ncbi.nlm.nih.gov/genome/browse)** of vertebrate species. ERVs were identified by screening genomes using the **[Database-Integrated Genome Screening Tool](https://giffordlabcvr.github.io/DIGS-tool/)**. A complete list of genome assemblies screened is available [here](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/digs/vertebrate-genomes-screened.csv).

2.  **[GenBank XML sequences](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/tree/main/sources/erv/ncbi-curated-erv)**: ERV sequences that were generated via PCR and submitted to GenBank.

### Supporting Files

-   **Genomic location data:** [View table](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/tabular/erv/erv-side-data.tsv)
-   **Input parameters for DIGS:** [View parameters](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/digs/lentivirus-screen.ctl)

### ERV Locus Nomenclature

We have applied a [systematic approach](https://retrovirology.biomedcentral.com/articles/10.1186/s12977-018-0442-1) to naming lentivirus ERV lineages and loci.

Each element was assigned a unique identifier (ID) constructed from a defined set of components.

![ERV Nomenclature](./images/nomenclature-lenti.jpg)

The **first component** is the classifier ‘ERV’ (endogenous retrovirus).

The **second component** is a composite of two distinct subcomponents separated by a period:

(i) the name of lentivirus the ERV derives from;  
(ii) a numeric ID that identifies a unique insertion locus. Orthologous copies in different species are given the same number.

The **third component** of the ID defines the set of host species in which the ortholog occurs.


* * * * *

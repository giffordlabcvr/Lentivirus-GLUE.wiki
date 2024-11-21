Table of Contents
-----------------

1.  [Consensus Reference Sequences](#consensus-reference-sequences)\
    1.1 [Overview](#overview)\
    1.2 [Reference Sequences](#reference-sequences)\
    1.3 [Genome Feature Definitions](#genome-feature-definitions)\
    1.4 [Supplemental Resources](#supplemental-resources)
2.  [Annotated Consensus Reference Sequences (PDFs)](#annotated-consensus-reference-sequences-pdfs)
3.  [Raw Sequence Data (Individual ERV Loci)](#raw-sequence-data-individual-erv-loci)\
    3.1 [Overview](#overview-1)\
    3.2 [Supporting Files](#supporting-files)\
    3.3 [ERV Locus Nomenclature](#erv-locus-nomenclature)\
    3.4 [Additional Context](#additional-context)
4.  [Alignment Tree Extensions](#alignment-tree-extensions)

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

1.  **FASTA sequences:** [Access all FASTA files](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/tree/main/sources/erv/fasta-digs-erv)

The FASTA sequences represent lentiviral ERVs identified by screening vertebrate genome assemblies downloaded from [NCBI Genomes](https://www.ncbi.nlm.nih.gov/genome/browse) using the **[Database-Integrated Genome Screening Tool](https://giffordlabcvr.github.io/DIGS-tool/). A complete list of genomes screened is available [here](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/blob/master/digs/vertebrate-genomes-screened.csv).

2.  **GenBank XML sequences:** [Access curated XML files](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/tree/main/sources/erv/ncbi-curated-erv)

These are ERV sequences generated via PCR and submitted to GenBank.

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

Alignment Tree Extensions
-------------------------

MSAs constructed in this study are linked together using GLUE's **constrained MSA tree** data structure.

A 'constrained MSA' is an alignment in which the coordinate space is defined by a selected reference sequence. Where alignment members contain insertions relative to the reference sequence, the inserted sequences are recorded and stored (i.e. sequence data is never deleted).

GLUE projects have the option of using a data structure called an **alignment tree** to link constrained MSAs representing different taxonomic levels, and we've used this approach in Lentivirus-GLUE.

![Alignment tree concept](./images/lentivirus-msa-tree.png)

> The schematic figure above shows the '**alignment tree**' data structure currently implemented in **Lentivirus-GLUE**. We used an alignment tree data structure to link alignments, via a set of common reference sequences. The root alignment contains reference sequences for major clades, whereas all children of the root inherit at least one reference from their immediate parent. Thus, all alignments are linked to one another via our chosen set of master reference sequences.

Alignments in the project include:

1. A single ‘[**root**](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/tree/main/alignments/root)’ alignment constructed to represent proposed homologies between representative members of major lentivirus lineages (including extinct lineages represented only by ERVs).
2. ‘[**Genus-level**](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/tree/master/alignments/internal/)’ alignments constructed to represent proposed homologies between the genomes of representative members of specific lentivirus genera and ERV reference sequences.
3. ‘[**Tip**](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV/tree/master/alignments/tip)’ alignments in which all taxa are derived from a single ERV lineage.

* * * * *

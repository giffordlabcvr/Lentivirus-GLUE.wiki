 Multiple sequence alignments (MSAs) are the basic currency of comparative genomic analysis. MSAs constructed in this study are linked together using GLUE's constrained MSA tree data structure.

A 'constrained MSA' is an alignment in which the coordinate space is defined by a selected reference sequence. Where alignment members contain insertions relative to the reference sequence, the inserted sequences are recorded and stored (i.e. sequence data is never deleted).

GLUE projects have the option of using a data structure called an alignment tree to link constrained MSAs representing different taxonomic levels, and we've used this approach in Lentivirus-GLUE. 

![Alignment tree](../assets/images/lentivirus-msa-tree.png)

Example alignments include:

1. **Root alignment**: [lentivirus-root-gagpol](https://github.com/giffordlabcvr/Lentivirus-GLUE/blob/master/alignments/root/lentivirus-root-gagpol.aln.fna)
2. **Genus-level alignments**: Available [here](https://github.com/giffordlabcvr/Lentivirus-GLUE/tree/master/alignments/internal/)

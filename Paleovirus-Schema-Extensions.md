The paleovirus component of Lentivirus-GLUE extends GLUE's [core schema](http://glue-tools.cvr.gla.ac.uk/#/coreSchema) to allow the capture of ERV-specific data. These schema extensions are defined in [this file](https://github.com/giffordlabcvr/Lentivirus-GLUE/blob/master/glue/build/erv/lentiErvSchemaExtensions.glue) and comprise two additional tables: 'locus_data' and 'refcon_data'. Both tables are linked to the main 'sequence' table via the 'sequenceID' field.

The 'locus_data' table contains information pertaining to individual ERV sequences: e.g. species in which they occur, genome assembly version, genomic location(i.e. scaffold, location coordinates, and orientation).

The 'refcon_data' table contains information pertaining to lentivirus ERV consensus/reference sequences. These sequences represent efforts to reconstruct the genome sequences of the progenitor viruses that gave rise to ERVs.

*****
## Small Ruminant Lentiviruses 

Small ruminant lentiviruses (SRLVs) are a group of viruses that infect sheep and goats, leading to chronic, lifelong diseases affecting multiple organ systems. These infections primarily spread through vertical transmission from mother to offspring via colostrum or milk, though horizontal transmission can also occur through close contact, respiratory secretions, or shared equipment—particularly in crowded conditions.

SRLVs comprise viruses initially thought to be separate species. Ovine maedi-visna virus (OMVV) was first isolated from sheep in Iceland in the 1950s. In 1974, a virus closely related to OMVV was isolated from a dairy goat in North America and named caprine arthritis-encephalitis virus (CAEV). It has since become clear that both viruses occur in both sheep and goats, and they are now considered two distinct genotypes (A and B, respectively) of a single virus species (SRLV).

SRLVs target cells of the immune system, particularly macrophages and dendritic cells, resulting in persistent viral replication and progressive tissue damage. Clinical signs often include pneumonia, wasting, polyarthritis, mastitis, and in severe cases, paralysis or organ failure, though many infected animals remain asymptomatic for years, with signs typically emerging after long incubation periods. Genetic factors contribute to variations in disease susceptibility and symptom severity among species and breeds.

Given the complexity and chronic nature of SRLV infections, molecular sequence analysis has become essential in understanding viral diversity, tracking transmission patterns, and informing control measures. Genomic studies enable the identification of viral strains and mutations, providing insight into how the virus adapts to host immune responses and persists within populations. Without a vaccine or effective treatment, control relies heavily on preventive strategies, including test-and-cull programs, managing colostrum sources, and enhancing biosecurity practices to limit transmission. The integration of molecular diagnostics, such as PCR, with traditional serological tests has improved the accuracy of detection, enabling more targeted efforts to contain outbreaks. These genomic approaches not only support research into SRLV origins and evolution but also aid in developing tailored genotyping tools that can refine herd management strategies, thereby mitigating economic losses associated with SRLV infections and improving animal health outcomes.

## Initial Development of the SRLV Extension Layer

The SRLV extension layer of **Lentivirus-GLUE** was initially constructed as part of [an investigation](https://doi.org/10.1093/ve/vead005) into SRLV emergence and origins, conducted in the Gifford lab. A preliminary investigation of published SRLV sequence data had led to the hypothesis that the two major SRLV genotypes (A and B) emerged in paralell with distinct small ruminant breeds and subpopulations in the Eastern versus Western hemispheres. In other words, A-like SRLV lineages were proposed to have evolved in Asia, whereas the B-like lineages were proposed to have evolved in Europe.

Notably, SRLV-C, which is only known to occur in primitive sheep breeds in North Western Europe, is B-like, grouping basally with respect to all other B-like lineages in molecular phylogenies. This suggests SRLV-C might reflect the descendants of progenitor strains that were introduced to Europe during the early spread of agropastoralism.

<img src="./images/primitive-sheep.png">

> The earliest domesticated sheep breeds were primarily raised for meat rather than wool or milk. Remnant populations of these ancient breeds persist along Europe’s northwestern periphery, particularly in more isolated places such as Scotland's Outer Hebrides (top left). These include the Spælsau, or Old Norwegian Short Tail Landrace (bottom left), the Soay sheep from the St Kilda archipelago (bottom right), and Orkney's Rothesay sheep, known for their unique seaweed diet (top right). Notably, sheep in Norway carry a distinctive lineage of SRLV, called SRLV-C, which may have originated from strains introduced with these primitive small ruminants during the initial wave of Neolithic agropastoralism.

The overall relationship between SRLV diversity and geographic regions is complex, having likely been shaped by recent as well as historical factors. For example, one clade B subtype, SRLV-B3, exhibits an association with the Middle East, and may reflect secondary radiation of B-like lineages into Asia.  Notably, subtype B1 is quite prevalent in Eastern Asia, but this seems likely to reflect recent livestock trade. Nonetheless, when taking these nuances into account, the global distribution and diversity of SRLVs can be seen as consistent with an ancient A-B split, possibly corresponding to the divergence of 'fat-tailed' and 'thin-tailed' sheep breeds in Eurasia. Distributions established via international livestock trade from ~1950 onwards, overlay this ancient split.

This hypothesis has implications for the origins of SRLV-A in Europe, Africa, and North America because it is well documented that the emergence of SRLV-A associated disease in these areas occured after (and sometimes in direct association with) the introduction of 'fat-tailed' sheep breeds. 

<img src="./images/karakul.png">

>**Karakul sheep** are a fat-tailed breed indigenous to Central Asia, with archaeological evidence indicating they have been continuously raised in Uzbekistan (left) for over 3,000 years. In the early 20th century, there were limited exports of karakul sheep to Europe, Southern Africa, and North America, driven by demand for their pelts, prized for their unique, tightly curled and glossy texture (middle right). President Theodore Roosevelt personally intervened to enable imports to the United States, establishing a North American herd (bottom right). In Europe, a German karakul herd was founded in the late 19th century from animals imported from Uzbekistan, and individuals from this population were later exported to South West Africa by European colonists, where they became the foundation of a thriving pelt industry (middle left - the karakul statue in Keetmanshoop, Namibia). In the 1950s, the emergence of 'maedi-visna' in Icelandic sheep (top right) was linked to the import of OMVV-infected karakul rams from Germany. Similar diseases, now understood to be caused by SRLVs, emerged concurrently in mainland Europe, as well as in South Africa and North America.

<br>

In 2012, the Gifford Lab had the unique opportunity to sample SRLVs in the Levant, revealing a high diversity of SRLV strains in the region. While this study provided valuable insights, it was inconclusive regarding the ancient origins of SRLV genotypes. However, the presence of basal SRLV-A lineages across the Levant suggests a potential Western Eurasian origin for SRLV-A, although alternative explanations remain plausible.

<img src="./images/srlvs-lebanon-small.png">

>Photos from the Gifford Lab SRLV sampling expedition in Lebanon in 2012. The aim was investigate SRLV diversity in the regions where small ruminant domestication is thought to have originally occurred.

A more comprehensive sampling of SRLV diversity - particularly in Central Asia will be required to elucidate the relationship between small ruminant breed dispersal and SRLV diversity. Such research could clarify whether the ancestral distribution of SRLV genotypes in Eurasia reflects an ancient East-West division, thereby enabling assessment of the hypothesis that the mid-20th-century export of Central Asian karakul sheep—introducing them to East Eurasian breeds—contributed to the emergence of SRLV-associated diseases within these populations.

By integrating diverse datasets into an open, reproducible framework, the SRLV extension within Lentivirus-GLUE represents a novel approach to investigating viral origins and emergence. This resource combines sequences with detailed annotations, metadata, alignments, and phylogenies, creating a comprehensive platform for exploring SRLV diversity and testing hypotheses about viral evolution. Designed to incorporate both unpublished and publicly available data, it functions not only as a data repository but also via GLUE serves as a platform for structured, reproducible analyses. By adhering to data-oriented principles that preserve the integrity of original data, this framework enables users to perform independent analyses or harness GLUE's integrated tools for collaborative research. Online version control systems such as GitHub provides a transparent mechanism for managing these collaborations. This adaptable model can be applied to other viruses with unresolved origins and emergence questions, offering a standardized approach to evaluate competing hypotheses and fostering shared scientific insight.

<br>


## Implementation of MLCA Genotyping for SRLVs

In SRLV research, robust genotyping tools are essential for tracking viral evolution, understanding geographic and host-specific distribution, and supporting disease control efforts. Accurate genotyping enables researchers and veterinarians to classify SRLVs into distinct lineages, facilitating monitoring of specific strains within and between populations. Such tools are critical for assessing how SRLV genotypes relate to disease severity, transmission dynamics, and host adaptations.

To address this need, the GLUE framework facilitated the development of a [genotyping tool](https://github.com/giffordlabcvr/Lentivirus-GLUE/wiki/SRLV-Genotyping-Tools) based on Maximum Likelihood Clade Assignment (MLCA). This method efficiently assigns SRLV sequences to predefined genotypes using evolutionary placement. MLCA employs the Evolutionary Placement Algorithm (EPA) within RAxML to place new sequences onto a reference phylogenetic tree, enabling accurate clade assignments without recalculating the entire tree. This approach allows for rapid classification of SRLV sequences into established genotypes, enhancing the study of viral diversity and lineage tracking across regions and host populations.

Please note that genotype assignments  are currently limited to SRLV genotypes and subtypes represented by at least one genome-length sequence and that form robust, monophyletic clades in [phylogenies](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV/blob/main/trees/internal/srlvReferencePhylogenyMidpointRerooted.tree.pdf) reconstructed from genome-length alignments. These lineages include:

-   **Genotype A**: A0, A1, A3, A4, A8, A18
-   **Genotype B**: B1, B2, B3
-   **Genotype C**
-   **Genotype E**: E1, E2

The SRLV genotyping tool was developed by repurposing an SRLV sequence dataset initially collected to investigate viral origins and emergence (see above). This reflects GLUE's foundational premise: genomics datasets can be shared and reused across distinct analytical contexts, maximizing the utility of genomics data and supporting comprehensive investigations into SRLV diversity and evolution.

* * * * *

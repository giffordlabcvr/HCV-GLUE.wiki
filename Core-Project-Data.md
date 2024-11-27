## Core Project

The HCV-GLUE **core project** provides a minimal set of essential data components for performing comparative genomic analysis of parvoviruses.

The data items included in the core project are:

1. A set of HCV **[genome feature definitions](https://github.com/giffordlabcvr/HCV-GLUE/wiki/Genome-features)** covering all genera.

2. An annotated **[reference genome sequence for each HCV genotype and subtype](https://github.com/giffordlabcvr/HCV-GLUE/wiki/Sequence-Data)** (i.e. one species per genus).

3. A **hierarchically arranged set of multiple sequence alignments** representing sequence homology among HCV reference sequences. 

4. A **reference phylogeny**

* * * * *

## Genome Features

HCV has a monopartite genome ~10 kilobases (Kb) in length that encodes a large polyprotein that are co- and post-translationally cleaved to generate mature virus proteins. The structural proteins of the virion - capsid (C), premembrane (prM) and envelope (E) - are encoded toward the 5’ end of the genome, while genes encoding non-structural (NS) proteins are located further downstream.

![HCV genome](./images/hcv-genome.png)

> A schematic representation of the hepatitis C virus (HCV) genome. Kb=kilobases

In **HCV-GLUE** a standard set of HCV genome features is defined in [this project build file](https://github.com/giffordlabcvr/HCV-GLUE/blob/master/glue/hcvFeatures.glue).

* * * * *

## Sequence Data

**HCV-GLUE** contains reference sequences for HCV subtypes and genotypes.

Sequences are in GenBank XML format and are contained in **[this directory](https://github.com/giffordlabcvr/HCV-GLUE/tree/master/sources)**.

Reference sequences are defined in **[this csv file](https://github.com/giffordlabcvr/HCV-GLUE/blob/master/tabular/hcvReferenceGenotypes.csv)**.

Clade definitions **[follow rules defined here](https://ictv.global/sg_wiki/flaviviridae/hepacivirus)**.

* * * * *


## Reference Phylogeny

A **reference phylogeny** was reconstructed to represent the evolutionary relationships between HCV reference sequences. The phylogeny was reconstructed using RAXML, via GLUE's **[raxmlPhylogenyGenerator](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/raxmlPhylogenyGenerator)** module. 

Phylogenies are [here](https://github.com/giffordlabcvr/HCV-GLUE/tree/master/trees), a pdf version of the tree can be obtained/viewed [here](https://github.com/giffordlabcvr/HCV-GLUE/tree/master/trees/referencePhylogenyRerooted.tree.pdf).


* * * * *
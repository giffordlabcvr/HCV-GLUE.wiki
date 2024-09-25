Background
==========

### Contents

-   [Overview](#Overview)
-   [Development of HCV-GLUE](#development-of-hcv-glue)
-   [HCV-GLUE Functionality](#hcv-glue-functionality)
-   [Legacy and Future](#legacy-and-future)

### Overview

**HCV-GLUE** is a specialized project built using the **GLUE** software framework to facilitate genomic research on the Hepatitis C Virus (HCV). It was developed to meet the demands of **comparative genomics** in HCV research and provides standardized tools for **genotyping, analyzing genomic variation**, and **investigating drug resistance**. With the global burden of HCV infection and the pressing need for effective treatments, HCV-GLUE enables researchers to leverage high-quality genomic data to address critical questions in HCV biology and epidemiology.

### Development of HCV-GLUE

HCV-GLUE was initiated at the **University of Glasgow Centre for Virus Research (CVR)** between 2015 and 2020 in response to the growing need for a robust, centralized resource to support HCV research. At that time, multiple research groups within the CVR were externally funded to investigate various aspects of HCV, including its genomics, pathogenesis, and response to antiviral therapies.

Given GLUE's flexible, data-centric framework, it was seen as a possible platform for supporting these research activities. HCV was therfore chosen as one of the first test cases for applying GLUE in a real-world scientific context. During this period, GLUE was still in an **experimental phase**, and its application to HCV research helped refine its functionality and demonstrate its capabilities.

The project led to the implementation of a web-based **[HCV-GLUE resource](http://hcv-glue.cvr.gla.ac.uk/)** that remains hosted by the CVR, although active development has since slowed. HCV-GLUE continues to offer an essential toolset for HCV researchers globally, though it has perhaps been underutilized, possibly due to limited promotion and dissemination.

### HCV-GLUE Functionality

HCV-GLUE showcases several key functionalities of the GLUE framework, including:

-   **Collating and Managing HCV Genomic Data**: HCV-GLUE provides a standardized mechanism for gathering, storing, and managing HCV genomic sequences. 

-   **Standardized Genotyping Tools**: One of the central features of HCV-GLUE is its implementation of standardized genotyping protocols, which allow researchers to consistently classify HCV sequences into genotypes and subtypes. This ensures comparability across studies and facilitates the identification of epidemiological patterns.

-   **Web-Based Resource**: The **[web-based instance of HCV-GLUE](http://hcv-glue.cvr.gla.ac.uk/)** allows users to access data, perform analyses, and share results without needing extensive computational resources, making it accessible to a wide range of researchers.

-   **Investigating Genomic Variation**: Researchers can use HCV-GLUE to explore the genetic diversity of HCV populations, track viral evolution, and identify mutations that may affect viral fitness or resistance to antiviral drugs. See the **[PHE-HCV-DRUG-RESISTANCE](https://github.com/giffordlabcvr/PHE-HCV-DRUG-RESISTANCE)** extension project.

-   **Drug Resistance Assessment**: HCV-GLUE supports the identification and interpretation of **drug resistance mutations** in HCV, helping researchers assess how specific mutations may impact the efficacy of antiviral treatments.

-   **Antigenic Properties of HCV**: The platform allows the study of antigenic variation in HCV, aiding efforts to develop vaccines or immune-based therapies by identifying key regions of the virus that are targeted by the immune system. See the **[HCV-NABS](https://github.com/giffordlabcvr/HCV-NABS)** extension project.

### Legacy and Future

While **HCV-GLUE** is no longer a focus of the CVR, it remains an active web resource for HCV genomics research. The GLUE framework's **Dockerisation** has ensured the long-term stability and usability of the platform, making it possible for standalone users to continue utilizing HCV-GLUE in their research. Despite its low visibility, HCV-GLUE remains one of the world's most comprehensive resources for HCV genomics, offering tools that are unmatched in their standardization and flexibility.

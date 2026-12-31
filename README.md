# Hatchery2019
Hatchery2019

Study Overview

This repository contains data and R code associated with an experimental study examining the influence of hydroperiod and temporal dynamics on aquatic macroinvertebrate assemblages at the Bo Ginn Fish Hatchery in Georgia, USA, in 2019.

The study examined differences in environmental conditions, taxonomic composition, diversity, density, biomass, and life-history characteristics of macroinvertebrate assemblages between permanent and temporary ponds across three temporal stages (early, mid, and late).

#Experimental Design

The study consisted of eight experimental wetland ponds assigned to two hydroperiod treatments:

* Permanent ponds (n = 4): Ponds that remained continuously inundated throughout the study.
* Temporary ponds (n = 4): Ponds subjected to repeated inundation and drying cycles.

Macroinvertebrate assemblages and environmental conditions were sampled approximately biweekly. Three macroinvertebrate samples were collected per pond per sampling event and pooled for statistical analyses.

Repository Contents

File	Description
HatcheryWilbanks.Rmd	R Markdown file containing data processing, statistical analyses, and figure generation.
hatchery.biomass.csv	Macroinvertebrate biomass data.
hatchery.data_Full2.csv	Macroinvertebrate taxonomic and abundance data.
hatchery.env_Full2.csv	Environmental measurements and associated sampling information.
length_mass_equations.csv	Length–mass regression equations used to estimate macroinvertebrate biomass.
README.md	Repository overview and file descriptions.

#Statistical Analyses

##Statistical analyses were conducted in R and included:

* Linear and generalized linear mixed-effects models
* Nonmetric multidimensional scaling (NMDS)
* Permutational multivariate analysis of variance (PERMANOVA)
* Multivariate dispersion analysis (PERMDISP)
* Similarity percentage analysis (SIMPER)
* Beta diversity partitioning into turnover and nestedness components
* Taxonomic richness and Shannon diversity
* Macroinvertebrate density and biomass
* Macroinvertebrate life-history group analyses

#Reproducibility

##To reproduce the statistical analyses:

1. Download all files from this repository.
2. Open HatcheryWilbanks.Rmd in RStudio.
3. Install the required R packages specified in the R Markdown file.
4. Ensure that the data file paths correspond to the location of the downloaded datasets.
5. Execute the R Markdown code.

##Associated Publication

The full manuscript citation and DOI will be provided upon publication.

Please cite the associated publication when using data or analytical code from this repository.

Contact

Kelsey A. Wilbanks, Ph.D.
Savannah River Ecology Laboratory
University of Georgia

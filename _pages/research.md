---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

## Research Overview

My group combines high-resolution astrochronology, geological records, and Earth-system models to reconstruct deep-time environmental change. We ask when changes occurred, how their magnitude varied across regions, and what drove them. Our work focuses on building geological time scales, reconstructing climate and ocean chemistry during abrupt carbon-cycle events, and tracing water exchange between continents and oceans in past greenhouse climates.

## Acycle and Triassic Time Scales

Uneven sedimentation can obscure orbital signals and complicate comparisons among geological records. We use evolutionary correlation to test candidate orbital cycles and estimate changes in sedimentation rate ([Li et al., 2018c](#ref-li-2018c)). I developed [Acycle](https://acycle.org/) to make these analyses reproducible. It combines spectral analysis, statistical tests, astronomical tuning, and sedimentary-noise modeling. Acycle 2.8 adds tools for working with unevenly spaced records and testing spectral peaks while controlling for multiple comparisons ([Li et al., 2019](#ref-li-2019); [Li, 2026](#ref-li-2026)).

![Acycle interface showing its plotting and time-series analysis menus.](/images/research-figure-1-1.jpg)

*Figure 1. The Acycle interface for geological time-series analysis.*

We combine cyclostratigraphy with magnetostratigraphy, radiometric ages, fossils, and geochemistry to calibrate Triassic stages. These studies correlate Early Triassic sections in South China and Germany, refine the chronology of the Middle Triassic Anisian Stage in South China, and constrain the timing of environmental change and biological recovery after the end-Permian mass extinction ([Li et al., 2016](#ref-li-2016); [Li et al., 2018a](#ref-li-2018a); [Zhang et al., 2025](#ref-zhang-2025)).

## Abrupt Carbon-Cycle Change

We use astrochronology to estimate the rates of carbon release and environmental change recorded in sediments. Across the Permian-Triassic boundary, tuned carbon-isotope records and Earth-system simulations point to rapid, predominantly volcanic CO<sub>2</sub> emissions ([Cui et al., 2021](#ref-cui-2021)).

For the Paleocene-Eocene Thermal Maximum (PETM), a tuned sediment record from the Atlantic Coastal Plain suggests the onset lasted about 6,000 years. The inferred duration constrains the rate of carbon release, and the timing suggests that orbital configuration may have helped trigger the event. The shelf calcium record also supports a rise in carbonate saturation above pre-event levels during recovery ([Li et al., 2022](#ref-li-2022)).

![Proxy records and model results used to investigate the PETM and the Permian-Triassic carbon-isotope shift.](/images/research-figure-2.png)

*Figure 2. Proxy records and model results for major carbon-cycle events.*

My group developed [DeepDA](https://github.com/mingsongli/deepDA) to combine scattered proxy observations with Earth-system simulations. Applied to the PETM, this approach reconstructs atmospheric CO<sub>2</sub> and ocean chemistry. The results show that ocean pH and carbonate saturation fell together, with the magnitude of acidification varying across regions ([Li et al., 2024](#ref-li-2024)).

![Maps of reconstructed surface-ocean pH, seafloor carbonate content, and carbonate saturation before and during the PETM.](/images/research-figure-3.png)

*Figure 3. Reconstructed ocean chemistry and seafloor carbonate before and during the PETM.*

## Sea Level, Lake Level, and Groundwater

Sea and lake levels fluctuated even when continental ice sheets were limited. We use sedimentary noise to infer relative water depth and assess how orbital forcing influenced water levels in marine and lake basins ([Li et al., 2018b](#ref-li-2018b); [Wang et al., 2020](#ref-wang-2020); [Wang et al., 2022](#ref-wang-2022)). Late Triassic sedimentary records and climate simulations help explain why hydrological responses differed by region ([Wang et al., 2023](#ref-wang-2023)).

![Climate simulations showing how orbital forcing changes precipitation minus evaporation in selected basins and regions at 210 Ma.](/images/research-figure-4.png)

*Figure 4. Modeled hydrological response to orbital forcing at 210 Ma.*

The **Sponge Continent hypothesis** proposes that orbital forcing can shift water between continental aquifers and oceans, contributing to sea-level change. We test this mechanism by comparing dated lake- and sea-level records with simulated water balances ([Li et al., 2023](#ref-li-2023)). We also examine how sea level relates to marine biodiversity. During the Cambrian SPICE event, sea-level fluctuations preceded changes in benthic species richness by about 70,000 years ([Wang et al., 2026](#ref-wang-2026)).

## References

Cui, Y., Li, M., van Soelen, E.E., et al., 2021. Massive and rapid predominantly volcanic CO<sub>2</sub> emission during the end-Permian mass extinction. *Proc. Natl. Acad. Sci. U.S.A.* 118, e2014701118. [doi:10.1073/pnas.2014701118](https://doi.org/10.1073/pnas.2014701118).
{: #ref-cui-2021}

Li, M., Ogg, J., Zhang, Y., et al., 2016. Astronomical tuning of the end-Permian extinction and the Early Triassic Epoch of South China and Germany. *Earth Planet. Sci. Lett.* 441, 10-25. [doi:10.1016/j.epsl.2016.02.017](https://doi.org/10.1016/j.epsl.2016.02.017).
{: #ref-li-2016}

Li, M., Huang, C., Hinnov, L., et al., 2018a. Astrochronology of the Anisian stage (Middle Triassic) at the Guandao reference section, South China. *Earth Planet. Sci. Lett.* 482, 591-606. [doi:10.1016/j.epsl.2017.11.042](https://doi.org/10.1016/j.epsl.2017.11.042).
{: #ref-li-2018a}

Li, M., Hinnov, L.A., Huang, C., et al., 2018b. Sedimentary noise and sea levels linked to land-ocean water exchange and obliquity forcing. *Nat. Commun.* 9, 1004. [doi:10.1038/s41467-018-03454-y](https://doi.org/10.1038/s41467-018-03454-y).
{: #ref-li-2018b}

Li, M., Kump, L.R., Hinnov, L.A., et al., 2018c. Tracking variable sedimentation rates and astronomical forcing in Phanerozoic paleoclimate proxy series with evolutionary correlation coefficients and hypothesis testing. *Earth Planet. Sci. Lett.* 501, 165-179. [doi:10.1016/j.epsl.2018.08.041](https://doi.org/10.1016/j.epsl.2018.08.041).
{: #ref-li-2018c}

Li, M., Hinnov, L., Kump, L., 2019. Acycle: Time-series analysis software for paleoclimate research and education. *Comput. Geosci.* 127, 12-22. [doi:10.1016/j.cageo.2019.02.011](https://doi.org/10.1016/j.cageo.2019.02.011).
{: #ref-li-2019}

Li, M., Bralower, T.J., Kump, L.R., et al., 2022. Astrochronology of the Paleocene-Eocene Thermal Maximum on the Atlantic Coastal Plain. *Nat. Commun.* 13, 5618. [doi:10.1038/s41467-022-33390-x](https://doi.org/10.1038/s41467-022-33390-x).
{: #ref-li-2022}

Li, M., Zhang, H., Wang, M., et al., 2023. Astronomically forced changes in groundwater reservoirs and sea level during the greenhouse world. *Chin. Sci. Bull.* 68, 1517-1527. [doi:10.1360/TB-2022-0790](https://doi.org/10.1360/TB-2022-0790).
{: #ref-li-2023}

Li, M., Kump, L.R., Ridgwell, A., et al., 2024. Coupled decline in ocean pH and carbonate saturation during the Palaeocene-Eocene Thermal Maximum. *Nat. Geosci.* 17, 1299-1305. [doi:10.1038/s41561-024-01579-y](https://doi.org/10.1038/s41561-024-01579-y).
{: #ref-li-2024}

Li, M., 2026. Acycle: Enhanced time-series analysis software for geoscience research and education. *Sci. China Earth Sci.* 69, 1066-1071. [doi:10.1007/s11430-025-1848-7](https://doi.org/10.1007/s11430-025-1848-7).
{: #ref-li-2026}

Wang, M., Chen, H., Huang, C., et al., 2020. Astronomical forcing and sedimentary noise modeling of lake-level changes in the Paleogene Dongpu Depression of North China. *Earth Planet. Sci. Lett.* 535, 116116. [doi:10.1016/j.epsl.2020.116116](https://doi.org/10.1016/j.epsl.2020.116116).
{: #ref-wang-2020}

Wang, M., Li, M., Kemp, D.B., et al., 2022. Sedimentary noise modeling of lake-level change in the Late Triassic Newark Basin of North America. *Glob. Planet. Change* 208, 103706. [doi:10.1016/j.gloplacha.2021.103706](https://doi.org/10.1016/j.gloplacha.2021.103706).
{: #ref-wang-2022}

Wang, M., Li, M., Kemp, D.B., et al., 2023. Late Triassic sedimentary records reveal the hydrological response to climate forcing and the history of the chaotic Solar System. *Earth Planet. Sci. Lett.* 607, 118052. [doi:10.1016/j.epsl.2023.118052](https://doi.org/10.1016/j.epsl.2023.118052).
{: #ref-wang-2023}

Wang, M., Shi, Y., Yang, A., et al., 2026. Coupled sea-level and biodiversity dynamics during the Cambrian SPICE event. *Nat. Commun.* [doi:10.1038/s41467-026-78601-x](https://doi.org/10.1038/s41467-026-78601-x).
{: #ref-wang-2026}

Zhang, H., Chen, Y., Ogg, J.G., et al., 2025. Astronomically calibrated integrated stratigraphy of the Induan Stage (Early Triassic) and significance for the Permian-Triassic mass extinction and aftermath. *Earth Planet. Sci. Lett.* 669, 119563. [doi:10.1016/j.epsl.2025.119563](https://doi.org/10.1016/j.epsl.2025.119563).
{: #ref-zhang-2025}

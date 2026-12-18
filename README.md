# Sadia Jamin Haque Suchi

**Water and environmental engineer working on how soil and vegetation store water, with lab measurements, R and lidar.**

MSc (Tech.) in Water and Environmental Engineering, Aalto University, Finland

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2)](https://www.linkedin.com/in/sadia-suchi/)
![Profile views](https://komarev.com/ghpvc/?username=sadia-suchi&label=Profile%20views&color=2b6c8f&style=flat)

## Highlights

- **Research assistant, Vesima project** (Salaojayhdistys / Aalto University, 2024): measured soil water retention and particle-size distribution for Finnish agricultural soils, and built pF curves from the lab data.
- **Turned that lab workflow into open, tested code**: an R analysis that goes from raw measurements to plant-available water, with uncertainty estimates and automated tests on every push.
- **MSc (Tech.), Aalto University**: Water and Environmental Engineering.

<!--
ADD YOUR OWN: this block is invisible on GitHub. Move a line above this comment once it is filled in.
- **Master's thesis**: "Title" (year). One sentence on the main finding. [Read it](link)
- **Publication**: Authors (year). Title. Journal. [DOI](link)
- **Award or scholarship**: name, organisation, year
-->

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/sadia-suchi/soil-water-retention-fi">Soil water retention</a></h3>
      <a href="https://github.com/sadia-suchi/soil-water-retention-fi"><img src="https://raw.githubusercontent.com/sadia-suchi/soil-water-retention-fi/HEAD/results/retention_curves.png" alt="Fitted soil water retention curves for clay, loam, sandy loam and silty clay loam, with field capacity and wilting point marked"></a>
      <p><b>How much of the water in a soil can crops actually use?</b></p>
      <p>Fits van Genuchten curves, estimates plant-available water with 95% bootstrap intervals, and compares soil textures with ANOVA. In the synthetic example data, clay and silty clay loam hold about the same water at field capacity, yet clay has about 80 mm less per metre available to plants.</p>
      <p><i>R, ggplot2, testthat, GitHub Actions</i></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/sadia-suchi/lidR-canopy-learning-project">Forest canopy from lidar</a></h3>
      <a href="https://github.com/sadia-suchi/lidR-canopy-learning-project"><img src="https://raw.githubusercontent.com/sadia-suchi/lidR-canopy-learning-project/HEAD/treetops.png" alt="Canopy height map with detected tree tops marked by crosses"></a>
      <p><b>What can a laser point cloud tell us about a forest?</b></p>
      <p>A learning project that builds a canopy height model, calculates structure metrics such as canopy cover, and detects individual tree tops, using the sample data included with lidR.</p>
      <p><i>R, lidR, terra</i></p>
    </td>
  </tr>
</table>

## Methods and tools

| Area | What I use |
|---|---|
| Soil physics | Water retention (pF) measurement, particle-size distribution, van Genuchten modelling |
| Statistics | Non-linear least squares, bootstrap intervals, ANOVA, Tukey HSD |
| Remote sensing | Lidar point clouds, canopy height models, tree detection |
| Software | R (ggplot2, lidR, terra, testthat), Git, GitHub Actions |

## Where this is heading

The two projects are halves of one question: **how do vegetation and soil together control water storage across a catchment?** Next I plan to repeat the lidar workflow with open laser scanning data from the National Land Survey of Finland, then link canopy structure to plant-available water.

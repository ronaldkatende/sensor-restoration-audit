# Input data and attribution

The MIT licence is for the original research software, not third-party data.

- PeMS08: Guo et al. (2019), https://doi.org/10.1609/aaai.v33i01.3301922, https://github.com/Davidham3/ASTGCN/tree/master/data . Downloaded by the runner; not redistributed.
- Appliances energy prediction: UCI, https://doi.org/10.24432/C5VC8G . Downloaded by the runner; not redistributed.
- Gas sensor array under dynamic gas mixtures: Jordi Fonollosa, UCI (2015), https://doi.org/10.24432/C5WP4C ; CC BY 4.0 https://creativecommons.org/licenses/by/4.0/ . Included CO.npy and methane.npy are non-overlapping 100-row averages of the original 16 sensor response columns. To regenerate from raw: python gas.py --raw from study directory; raw archive approximately 369 MB, not required by the main runner.
- Gas Turbine CO and NOx Emission Data Set: UCI (2019), https://doi.org/10.24432/C5WC95 ; CC BY 4.0 https://creativecommons.org/licenses/by/4.0/ . Included turbine.zip is the unchanged source archive. Year-specific CSVs are read chronologically, retaining all 11 variables.

The source URLs and SHA-256 checksums are in study/RUN.py. Consult source terms for any further redistribution.

Air Quality. S. De Vito, UCI, https://doi.org/10.24432/C59K5F (CC BY 4.0). Downloaded on demand. Only complete PT08 response rows enter the analysis.

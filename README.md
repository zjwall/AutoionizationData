# AutoionizationData

Data and analysis files for the Physical Review A article:

**Barium autoionization for efficient ion trap loading**  
Z. J. Wall, J. D. Piel, S. R. Vizvary, M. Bareian, S. Diaz, E. Mossman, A. Ransford, C. H. Greene, E. R. Hudson, and W. C. Campbell

This repository contains the data supporting the measurements and theory comparisons reported in the article. The work characterizes autoionizing resonances in neutral barium for efficient loading of barium ions into ion traps, with particular focus on the 413 nm + 530.8 nm photoionization pathway.

## Contents

The repository is intended to provide the data needed to reproduce the main plots and numerical comparisons in the paper.

Suggested organization:

```text
AutoionizationData/
├── README.md
├── LICENSE
├── CITATION.cff
├── data/
│   ├── fig2_autoionization_spectrum_450_455nm.csv
│   ├── fig3_doppler_broadening_comparison.csv
│   ├── fig4_530p8nm_resonance.csv
│   ├── fig5_loading_rate_vs_power.csv
│   └── fig6_cross_section_comparison.csv
├── theory/
│   ├── calculated_cross_sections_450_455nm.csv
│   └── calculated_cross_sections_530p8nm.csv
└── scripts/
    └── plot_figures.py
```

If the final repository uses a different file structure, update this section before release.

## Data description

The data include measured and calculated photoionization cross sections for autoionizing resonances originating from the neutral-barium `5d6p 3D1^o` intermediate state.

The main datasets correspond to:

- **Fig. 2**  
  Measured autoionization spectrum from approximately 450.5 nm to 454.8 nm, together with theoretical calculations.

- **Fig. 3**  
  Comparison of measured resonances with theoretical predictions before and after convolution with a Gaussian profile representing Doppler broadening.

- **Fig. 4**  
  Measured and calculated spectrum of the 530.8 nm autoionizing resonance.

- **Fig. 5**  
  Average number of ions loaded per ablation shot as a function of 530.8 nm laser intensity or power.

- **Fig. 6**  
  Comparison of relevant measured and calculated photoionization cross sections.

## File format

Data files are provided as comma-separated value files (`.csv`). Each file should contain a header row with column names and units where applicable.

Recommended column naming examples:

```text
wavelength_nm,cross_section_Mb,cross_section_uncertainty_Mb
```

```text
peak_intensity_W_per_cm2,ions_loaded,ions_loaded_uncertainty
```

```text
scheme,wavelength_nm,measured_cross_section_Mb,measured_uncertainty_Mb,calculated_cross_section_Mb
```

## Citation

If you use these data, please cite both the article and the archived data release.

### Article

```text
Z. J. Wall, J. D. Piel, S. R. Vizvary, M. Bareian, S. Diaz,
E. Mossman, A. Ransford, C. H. Greene, E. R. Hudson, and
W. C. Campbell, Barium autoionization for efficient ion trap loading,
Physical Review A (2026).
```

### Data release

After archiving this repository on Zenodo, replace the placeholder below with the Zenodo DOI.

```text
Z. J. Wall, J. D. Piel, S. R. Vizvary, M. Bareian, S. Diaz,
E. Mossman, A. Ransford, C. H. Greene, E. R. Hudson, and
W. C. Campbell, Data for "Barium autoionization for efficient ion trap loading,"
Zenodo (2026), doi:INSERT-ZENODO-DOI-HERE.
```

## DOI

A DOI will be added after the repository is archived through Zenodo.

```text
https://doi.org/INSERT-ZENODO-DOI-HERE
```

## License

Please add a license before release.

A common choice for research data is **CC BY 4.0**, which allows reuse with attribution. For analysis code, a permissive software license such as **MIT** or **BSD-3-Clause** is commonly used. If both data and code are included, consider stating the license for each clearly.

## Contact

For questions about the data, please contact:

**Zachary J. Wall**  
zwall@physics.ucla.edu

## Notes

This repository is intended to serve as the public data archive referenced by the Data Availability Statement in the article. Once a Zenodo DOI has been generated, update this README, the `CITATION.cff` file, and the manuscript proof corrections with the final DOI.

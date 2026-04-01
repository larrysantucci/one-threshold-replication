# Replication Materials: One Threshold Doesn't Fit All

**Meursault, Vitaly, Daniel Moulton, Larry Santucci, and Nathan Schor (2024).** "One Threshold Doesn't Fit All: Tailoring Machine Learning Predictions of Consumer Default for Lower-Income Areas." *Journal of Policy Analysis and Management* 44(1): 249–276.

---

## Abstract

Machine learning models trained to predict consumer default typically optimize a single classification threshold. This paper examines how customizing thresholds for lower-income areas — where the costs of false positives and false negatives differ — can improve the fairness-accuracy tradeoff in credit decisions. Using administrative credit data, we develop and evaluate area-specific threshold policies that account for the heterogeneous consequences of prediction errors across income levels.

## Links

- **Published paper:** [Wiley (DOI: 10.1002/pam.22662)](https://onlinelibrary.wiley.com/doi/10.1002/pam.22662)
- **Replication package:** [Harvard Dataverse (DOI: 10.7910/DVN/GHVYG7)](https://doi.org/10.7910/DVN/GHVYG7)

## Replication Package Contents

The full replication package (48 files) is hosted on Harvard Dataverse and includes:

- **R scripts** — Data preparation, ML model training pipeline, threshold analysis
- **Python scripts** — Supporting analysis
- **Supplementary data** — CRA designation tables (2000–2021), FIPS code reference, rolling window specifications

## Data Availability

**Code:** Publicly available under CC0 1.0 (public domain) on Harvard Dataverse.

**Microdata:** The underlying datasets are restricted:
- NY Fed Consumer Credit Panel / Equifax
- Federal Reserve Board Capital Assessments and Stress Testing (Y-14M)
- HMDA-McDash-CRISM

Access to these microdata is limited to Federal Reserve researchers and authorized coauthors due to contractual restrictions. The replication code can be reviewed and adapted, but full replication requires equivalent data access.

## Software Requirements

- R (scripts for data preparation, estimation, and threshold analysis)
- Python (supporting scripts)

See the Dataverse package for specific version requirements.

## Citation

```bibtex
@article{meursault2024threshold,
  title={One Threshold Doesn't Fit All: Tailoring Machine Learning Predictions of Consumer Default for Lower-Income Areas},
  author={Meursault, Vitaly and Moulton, Daniel and Santucci, Larry and Schor, Nathan},
  journal={Journal of Policy Analysis and Management},
  volume={44},
  number={1},
  pages={249--276},
  year={2024},
  doi={10.1002/pam.22662}
}
```

## License

CC0 1.0 Universal (Public Domain Dedication), consistent with the Harvard Dataverse deposit.

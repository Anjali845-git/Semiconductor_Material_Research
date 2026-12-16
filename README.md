# Superconductor critical temperature: exploratory analysis

Which properties of a material go with a higher superconducting critical temperature (Tc)? This notebook explores 21,263 superconductors described by 81 features.

## Findings

- **Tc is strongly skewed.** The median is 20 K and the mean 34.4 K, with a maximum of 185 K.
- **Variation in thermal conductivity has the strongest positive correlation with Tc** (weighted standard deviation, r = 0.72).
- **Average valence has the strongest negative correlation** (weighted mean, r = −0.63).
- **Materials with more elements tend to have a higher Tc** (r = 0.60).
- There are no missing values.

These are correlations, not causes, and no predictive model is trained here.

![Distribution of critical temperature](figures/tc_distribution.png)

![Feature correlations with critical temperature](figures/tc_correlations.png)

## Run it

```bash
git clone https://github.com/Anjali845-git/Semiconductor_Material_Research.git
cd Semiconductor_Material_Research
pip install -r requirements.txt
jupyter notebook notebooks/superconductor_eda.ipynb
```

## Structure

```
data/train.csv       81 features and critical_temp for each material
data/unique_m.csv    Chemical formulas and element counts (not used yet)
notebooks/           Analysis notebook
figures/             Saved plots
```

## Data

[UCI Superconductivity Data](https://archive.ics.uci.edu/dataset/464/superconductivty+data), from K. Hamidieh, "A data-driven statistical model for predicting the critical temperature of a superconductor", *Computational Materials Science*, 2018.

The repository name says "semiconductor", but the dataset covers superconductors.

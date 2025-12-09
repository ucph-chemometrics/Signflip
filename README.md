# SignFlip

## Fixing the sign indetermination in SVD

Many applications of the singular value decomposition (SVD) suffer from an intrinsic sign indeterminacy problem. This can lead to inconsistencies in results when comparing models across bootstraps, cross-validation runs, or exploratory analyses.

To address this, we developed the SignFlip function, a simple and robust method that ensures consistent and interpretable signs for singular vectors. This makes it easier to compare results across runs and improves the clarity of interpretation in applications such as PCA, spectral analysis, and image recognition.


> **Associated papers**
>
> Bro, R.; Acar, E.; Kolda, T.G. Resolving the sign ambiguity in the singular value decomposition. *Journal of Chemometrics* 2008, *22*, 135–140. DOI: <https://doi.org/10.1002/cem.1122>
>
> Bro R.; Leardi, R.;Johnsen, L.G. Solving the sign indeterminacy for multiway models. *Journal of Chemometrics* 2013, *27*, 70-75. DOI: <https://doi.org/10.1002/cem.2493>
>
> The function is free for academic and non-commercial use. Please cite our work if you use this tool.

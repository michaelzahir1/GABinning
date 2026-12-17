# GABinning 0.4.0.9006 | Validation and release review

17 December 2026 · Development build · Hold CRAN submission

## Scope and provenance

The starting point was the saved Stage 5 development tree, 0.4.0.9005. The accompanying Stage 5 report, original 24-case driver and its results are retained in v. The unified source diff is changes.diff. The development ZIP includes the exact source tarball, tests, README, NEWS, numerical guide, evidence and native CI configuration. SHA256SUMS identifies the tested tarball. Use a clean R library and install the tarball with install.packages(path, repos=NULL, type="source"). Load with library(GABinning).

## Six historical failures

The original experiment uses seed 105, 1,200 training and 300 holdout observations, a categorical adjustment, a continuous adjustment, offsets and a pooled partition. Generating size was ten million. The fitted maximum can lie at infinite size. The right derivative of log likelihood at zero inverse size was negative in every sample.

| Link | Weights | Prior observed failure | Right derivative |
|---|---|---|---:|
| log | unit prior | size/convergence guard | -106.039 |
| log | frequency | joint Hessian not positive definite | -161.259 |
| log | importance | joint Hessian not positive definite | -161.259 |
| identity | unit prior | independent likelihood disagreement | -33.370 |
| identity | frequency | no valid search candidate | -92.782 |
| identity | importance | no valid search candidate | -92.782 |

The final two historical messages summarize rejected candidates. They do not identify every underlying solver exception. All six have the same statistical issue. Increasing size flattens the likelihood in log size, making an interior curvature requirement unreliable. Subtracting large log-gamma values can also lose precision. The new branch refines Poisson IRLS, tests the derivative and probes nine finite sizes with conditional regression fits. Failure of a profile fit rejects the candidate. A negative derivative is local evidence. The finite grid does not prove global optimality. Counts up to 100,000 use a cumulative log1p product in the independent density check. Larger counts still use log-gamma differences.

All six original structures passed the automated tests in tests/limit.R. Reference fits used stats::glm.fit with the Poisson family and a separate covariance calculation for importance weights. Maximum absolute discrepancies were below 6e-9 for coefficients, 5e-10 for standard errors, 7e-9 for holdout predictions and 3e-8 for held-out log likelihood. Fitted training means met 1e-6. Training log likelihood and nominal base criterion agreed to 1e-6. The finite-size reference uses four BFGS starts, numeric curvature and a separate score derivative. Its 18 cases retained the Stage 5 thresholds. See v/nb.csv, where info is the right derivative on boundary rows and relative Hessian discrepancy otherwise. The boundary shape error column is a placeholder zero after a direct infinite-size assertion. Joint condition numbers and size standard errors are unavailable at infinity.

The likelihood uses the exact Poisson limit at infinite size. Boundary coefficient uncertainty is conditional on this limit. The search retains one nominal size parameter in every NB candidate. Thus its ordinary base AIC is Poisson AIC plus two, preserving the existing penalty within the family. This convention does not resolve nonregular boundary inference. Importance weights produce a penalized objective with ordinary AIC unavailable.

### Independent tail checks

An additional BFGS profile scanned 45 positive inverse sizes per case from 1e-9 to 100. The direct R 4.5.0 dnbinom experiment failed its 1e-6 check, showing a spurious gain of up to 8.15e-6. Its script and failed log are preserved under dnbinom-profile. Repeating the profile with a log-product likelihood gave negative gains at every positive grid point. At inverse size 1e-9, 55-digit mpmath log-gamma arithmetic at the Poisson means independently confirmed losses of 3.34e-8 to 1.61e-7. See profile.csv and precision.csv. This is a residual risk for extreme finite sizes. In production the independent arithmetic check can still reject a disagreement.

### Additional dispersion stress tests

The separate range.R experiment covers 100, 500, 2,000 and 10,000 rows, five generating sizes from 0.4 to 1e8, both links, offsets, unit priors, frequency and fractional importance weights. All 120 direct fits completed, with 96 interior and 24 limiting fits. No observed likelihood fell below the Poisson reference. These checks are not independent full covariance audits of every case.

One log-link sample at 10,000 rows and generating size 1e8 had a positive derivative of 222.69. The default optimizer hit 300 iterations. A bounded moment start converged near 202.14 with log likelihood 0.544 above Poisson. Using the moment start as default broke four other fits. The final code retries only a nonconvergent first attempt with estimated starting size above 100. Each attempt has its own iteration cap. The diagnostics record retries.

## Other failure handling

The numerical screen checks complete and quasi-complete separation using signed rows and a constrained margin search for logit, probit and complementary log-log. Grouped mixed responses impose both signs. This is a numerical witness search, not an exact linear programming certificate. Pure group checks continue for log and identity links. Rank, rescaled reciprocal conditioning, finite coefficients, admissible means, scores, independent likelihood, positive curvature and convergence guards remain active. Extreme Wald ratios and sparse nonzero columns are flags, not exhaustive raw-parameter or reference-cell diagnostics. Search and audit rejections are counted by reason. A wholly failed search can still raise a summary error. The five separated binomial examples withheld certificates. See v/boundary.csv, tests/directions.R and inst/doc/numerics.md.

## Prediction study

Each independent dataset had 1,000 fresh holdout observations, two nonlinear signals, an interaction, random offsets, integer frequency weights and a sparse last predictor level. The last predictor has only three levels and is relevant when p=2. Correlations of 0 to 0.85 refer to latent Gaussian variables before discretization. Numeric main-effect GLMs were fitted to the same training data, using a Poisson mean benchmark for NB. RMSE is unweighted on holdout rows. Fits used at most 3 bins, a minimum of 5 rows, one search cycle, no restarts and no certification. The two settings combine populations 8 and 20, generations 4 and 12, and fit ceilings 180 and 600. They cannot isolate the effect of each control. Counts are independent datasets per setting, paired across settings.

| Family | Training n | Predictors | Datasets | RMSE smaller | RMSE larger | GLM |
|---|---:|---:|---:|---:|---:|---:|
| Gaussian | 500 | 10 | 30 | 1.0258 | 1.0257 | 1.0667 |
| Poisson | 500 | 5 | 30 | 1.2104 | 1.2108 | 1.2853 |
| Binomial | 2,000 | 20 | 3 | 0.4820 | 0.4827 | 0.4890 |
| Gaussian | 500 | 50 | 3 | 1.0866 | 1.1192 | 1.1369 |
| NB | 500 | 2 | 3 | 1.5266 | 1.5266 | 1.5519 |
| Gamma | 10,000 | 5 | 3 | 0.9201 | 0.9201 | 0.9896 |
| Gaussian | 50,000 | 2 | 3 | 1.0002 | 1.0002 | 1.0290 |

The main concern is overfitting at 50 predictors. The larger setting averaged 17.33 irrelevant predictors versus 9.33 and worsened holdout RMSE on average. All three smaller 50-predictor runs exhausted their fit budget. All other searches completed their configured schedules. No candidate failures were recorded in this study. All 150 final refit flags passed. Both true predictors were selected in all runs, but exact recovery of the first main-effect cut was imperfect. That diagnostic ignores the additional interaction split. Raw results include AIC, penalized fitness, elapsed seconds and R heap high-water estimates in MB, not process RSS. No global optimum is claimed for these searches. Three independent datasets are exploratory. The largest n and largest p were tested separately. The 30-replicate target remains open for the large scenarios.

The small exhaustive benchmark independently enumerated 150 joint possibilities per dataset for three datasets. With 12 fits neither search mode matched the optimum in 12 attempts. With 120 fits the basic GA matched 8 of 12 and the verified variant matched 12 of 12. This does not imply that a local certificate guarantees global optimality.

## Reproduction and limits

All 62 files of the working Stage 5 source matched the Library development ZIP byte for byte. The tested build uses only base and recommended R components. The test host ran R 4.5.0 on Debian 13 x86-64. qpdf 12.2.0 checked the installed vignette, and HTML Tidy 5.8.0 was available. The remote-enabled attempt on an earlier candidate could not retrieve repository indexes or establish network time. Its log is marked preliminary. The final local check used an offline package index, disabled remote incoming queries and disabled the external time check. It cannot establish CRAN name availability, online compatibility or acceptance. No package was submitted or sent to a third-party builder.

Windows, macOS, Apple Silicon, current R release and R-devel have no authenticated native runner results here. No Windows or macOS logs exist. The unexecuted manual GitHub Actions workflow in .github/workflows/check.yaml assumes the archive root as repository root. Confirm the reported architecture and external tool availability on each runner. The Windows job does not provision Tidy. Resolve any skipped checks before release. Run online incoming checks, inspect all notes and choose a release version after native validation. See https://cran.r-project.org/web/packages/policies.html.

The maintainer supplied the public email in DESCRIPTION. Mailbox delivery has not been tested. Michael Zahir is identified as author, maintainer and MIT copyright holder for 2026. ChatGPT is acknowledged in the README as a development tool. This differs from the requested joint legal credit. No independent basis for assigning rights to the tool was established. See https://openai.com/policies/terms-of-use/.

### How to repeat

1. In a fresh copy, install the tarball in an isolated library. Set R_LIBS to its absolute path. Run R CMD check --as-cran on the tarball with the network and system clock checks enabled. The local check.sh records the offline variant and expects empty qa, std, release and v directories. Create those directories before using that variant in a clean build tree.
2. From v run Rscript compare.R, Rscript range.R, Rscript boundaries.R and Rscript diagnose.R. To repeat the high precision calculation, run Rscript export.R then python precision.py with mpmath installed. The separate dnbinom-profile.R deliberately retains the original failed precision assertion. Run it in its own directory to avoid overwriting the stable profile outputs. The original.R driver predates infinite-size reference handling.
3. From regression run bash all.sh. The 23 additional regression scripts use preserved earlier reference fixtures. Run Rscript budget.R with each integer 1 through 4, then Rscript accept6.R. The budget CSVs supplied were generated during development with identical Gaussian search code. The acceptance script reads the new comparison and boundary outputs. Older historical driver files may target prior versions.
4. From v run bash simulate.sh in a clean copy with an empty runs directory. Six workers split the 150 jobs. A serial alternative runs Rscript study.R for each argument 1 through 6, then Rscript repeat.R and Rscript summarize.R. Each worker skips existing CSVs. Per-run seeds, budgets and generating formulas are in the scripts. Timings vary with host load. The initial development simulation was run before the last NB retry change. Gaussian, Poisson, binomial and gamma search settings were unchanged. The analyses use synthetic data only.

The default package tests retain the short boundary and separation checks. The heavier studies and the deliberately failing diagnostic are outside the installable package.

## Final verification record

The final Linux source tarball installed and loaded in a clean package directory. Standard R CMD check finished OK. Local R CMD check --as-cran finished with zero errors, zero warnings and one incoming feasibility NOTE identifying the maintainer and large development version component. Both runs passed all 13 package test files, vignette reconstruction and the PDF manual. The CRAN-mode HTML manual and PDF size checks passed. The extra qpdf --check result is in v/qpdf.log. All 23 auxiliary regression drivers completed under regression/all.sh and the updated acceptance assertions passed. See qa and std for final Linux logs. No unrun platform is counted as passing.

The primary study used 10,716 model fits across 150 searches. Repeating 19 selected larger-budget searches with new GA seeds on unchanged data produced identical recorded RMSEs, including three 20-predictor and three 50-predictor runs. This does not establish structural stability or rule out sensitivity to other seeds. The six negative binomial simulation records were also replayed with the final installed tarball. All compared fields matched at 1e-10, excluding runtime and heap. See v/nb-recheck.R and its log.

Release decision remains on hold pending online and native checks, review of remaining numerical and inference limitations, and stronger high-dimensional evidence. Larger search budgets did not consistently improve prediction. Use an external validation set for selecting budgets and penalties.

Two development passes over the 150 primary jobs matched in all recorded fields other than timing and heap, which were excluded. The CSV files initial-study and study preserve the two passes. The peak reported heap in the second pass was 128.8 MB.

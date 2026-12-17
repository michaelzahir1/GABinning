# GABinning

**Joint genetic algorithm optimization of predictor subsets and binning structures in generalized linear models (GLMs)**

Version: **0.4.0.9006** (development release, December 17, 2026)

**Release status:** Validated on Linux; publication as a GitHub development release is appropriate. Stable release and CRAN submission remain on hold pending additional validation.

GABinning is an R package designed to jointly optimize predictor selection, the number of bins, and cut-point locations in generalized linear models. It provides both single-variable and multivariable genetic algorithm frameworks, allowing data-driven, piecewise-constant representations of predictor effects rather than requiring arbitrary or manually selected bins.

The package combines statistical estimation, evolutionary search, local refinement, model-selection penalties, independent neighborhood audits, and out-of-sample evaluation. Applications include insurance frequency and severity modeling, risk analytics, sports analytics, and other statistical modeling problems involving nonlinear predictor relationships.

GABinning builds on an independently developed SAS exhaustive-search approach based on contiguous partition enumeration and Gray-code encoding. The subsequent R genetic algorithm framework was specified and developed with AI-assisted programming. This project acknowledges that distinction.

## Joint predictor subset selection and binning

A distinguishing feature of the multivariable genetic algorithm is that it searches a joint model space encompassing **all admissible subsets of candidate predictors**, rather than requiring the user to specify a fixed set of predictors and optimize their cut points independently.

For each candidate model, the algorithm jointly optimizes:

- Which candidate predictors are included or excluded.
- The number of bins assigned to each included predictor.
- The locations of the selected cut points.
- The joint GLM fit under the chosen statistical fitness criterion and complexity penalty.

For $p$ eligible candidate predictors, there are up to $2^p$ predictor subsets before considering the alternative binning structures associated with each subset. User-specified fixed covariates remain in the model; admissibility constraints restrict the effective search space.

This is a combined variable-selection and supervised discretization problem. Because each candidate is evaluated in the context of the full joint GLM, the contribution of a predictor and its partition can depend on the other selected predictors.

The genetic algorithm explores this combinatorial search space heuristically. It does not necessarily evaluate every possible subset or partition, and neither the genetic search nor local neighborhood certification guarantees the global optimum.

## Development release files

| File | Description |
| --- | --- |
| [GABinning_0.4.0.9006-development.zip](GABinning_0.4.0.9006-development.zip) | Complete development bundle, including source code, tested source archive, documentation, automated tests, validation drivers, raw results, archived comparisons, and a GitHub Actions workflow. |
| [GABinning_0.4.0.9006.tar.gz](GABinning_0.4.0.9006.tar.gz) | Installable R source package. |
| [GABinning-validation-9006.md](GABinning-validation-9006.md) | Detailed validation and release review, including reproducibility instructions, diagnostics, and outstanding limitations. |

The ZIP is a development/source bundle, not a Windows binary package. Use the TAR.GZ for installation. The development archive includes SHA256SUMS identifying the tested source archive. The file links above assume the three release files are uploaded alongside this README; when packaging them as GitHub release assets, update links to the corresponding assets if necessary.

For a source-code repository, extract the package source and preserve its DESCRIPTION, NAMESPACE, R, man, tests, inst, and other existing package directories. Preserve the archive's verification evidence and CI configuration separately from the installable package where indicated by the development bundle. GitHub's source archive is not a substitute for the tested R source tarball.

## Key features

- Contiguous, nonempty bins derived from distinct training-data values.
- Joint predictor subset selection and optimization of cut locations and bin counts; the multivariable search space includes all admissible subsets of candidate predictors.
- Single-variable and multivariable optimization of cut locations and number of bins.
- Variable-length chromosomes with crossover, mutation, elitism, and local search.
- Five model families and 14 family-link combinations.
- Fixed covariates and categorical predictors in addition to optimized numeric predictors.
- Modal, first, and last reference-level selection.
- Fixed offsets and three observation-weight conventions.
- Configurable cut-point penalty, minimum bin sizes, and maximum bin counts.
- Joint fitting of the GLM across optimized predictors.
- Independent one-predictor and optional pairwise neighborhood verification, with adaptive allocation of fit budgets.
- Two-dimensional chromosome encoding, pooled modal reference groups, and interval-union labeling for pooled levels.
- Numerical diagnostics for separation, nonidentifiability, near-singular designs, nonfinite likelihood, and boundary dispersion estimates.
- Reproducible random seeds, fit caching, and optional PSOCK parallel execution.
- Hyperparameter tuning with independent validation, repeated seeds, optional checkpoints, and final test-set isolation.
- Prediction, independent predictive log-likelihood evaluation, and export of fitted models and tables.

## Installation

The package is implemented in R without native-code compilation and the development release uses base and recommended R components. Check DESCRIPTION for the declared minimum R version and dependency requirements. The verified platform for this release is R 4.5.0 on Debian Linux x86-64.

### Install from the local source archive

Download the TAR.GZ file from this repository, start a fresh R session, and run:

```r
install.packages(file.choose(), repos = NULL, type = "source")
library(GABinning)

packageVersion("GABinning")
# Expected: '0.4.0.9006'
```

When the file selection window opens, select the downloaded source archive.

Alternatively, if the archive is in the current working directory:

```r
install.packages(
  "GABinning_0.4.0.9006.tar.gz",
  repos = NULL,
  type = "source"
)
library(GABinning)
```

If a previous version is already loaded, restart R before installing. In RStudio, use **Session > Restart R**.

### Install from the development branch

If the GitHub development branch contains the extracted R package source at the repository root, install it using:

```r
# Replace OWNER/REPOSITORY with the actual GitHub repository.
install.packages("remotes")
remotes::install_github("OWNER/REPOSITORY", ref = "development")
library(GABinning)
packageVersion("GABinning")
```

If the branch contains only the ZIP and TAR.GZ distribution archives, use the local source-archive installation above. A development bundle ZIP is not itself an installable GitHub source tree.

### Access the package help

```r
help(ga_glm_single)
help(ga_glm_multi)
help(ga_tune)
help(holdout_loglik)
```

## Statistical methodology

For ordinary likelihood-based models, GABinning minimizes the following configurable criterion:

$$
F(B) = -2\log L(B) + 2p + \lambda k(B)
     = \operatorname{AIC}(B) + \lambda k(B)
$$

where:

- $B$ denotes the selected binning structure across optimized predictors.
- $L(B)$ is the fitted likelihood conditional on that binning structure.
- $p$ is the total number of identifiable regression and estimated nuisance parameters.
- $k(B)$ is the total number of selected cut points across optimized predictors.
- $\lambda$ is the cut-point penalty, controlled by `cut_penalty`.

The default penalty is 2 per selected cut. Setting `cut_penalty = 0` uses conventional AIC for likelihood-based fitting. Larger values generally favor simpler partitions.

The extra cut-point penalty is a model-selection heuristic intended to discourage the flexibility introduced by searching over cut locations. It is not an exact correction for selection optimism, an established equivalent to search degrees of freedom, or a substitute for independent validation.

For importance-weighted models, the fitness criterion uses the weighted log-density objective rather than a conventional sampling likelihood. Conventional AIC is therefore unavailable in that setting.

For negative binomial candidates whose maximum is at infinite size (the Poisson limit), the package evaluates the exact limiting Poisson likelihood while retaining one nominal size parameter in the criterion. As a result, the ordinary base AIC for a boundary fit equals the corresponding Poisson AIC plus two. This preserves the search convention within the negative binomial family and should not be interpreted as a resolution of nonregular boundary inference.

### Search strategy

Candidate cut locations correspond to gaps between distinct observed training values. Each chromosome encodes the selected cut points. The search varies their number and location through genetic operators and evaluates each admissible model using the specified statistical criterion.

In multivariable optimization, candidate predictor inclusion and binning changes are assessed against the full joint GLM. Minimum bin-size constraints and maximum bin counts restrict the search space. Cached fits reduce redundant estimation, and the final model is independently reconstructed from the training specification. Adaptive verification allocation reduces unnecessary budget reservations; optional paired changes explore joint improvements that may not be detectable by one-predictor moves. Pooled reference groups may be represented as unions of intervals rather than a single contiguous interval.

## Supported model families

| Distribution | Argument | Supported links |
| --- | --- | --- |
| Gaussian | `"gaussian"` or `"normal"` | `identity`, `log` |
| Poisson | `"poisson"` | `log`, `identity` |
| Binomial | `"binomial"` | `logit`, `probit`, `cloglog`, `log`, `identity` |
| Gamma | `"gamma"` | `log`, `inverse`, `identity` |
| Negative binomial | `"negative_binomial"` | `log`, `identity` |

Candidate models must meet the selected distribution and link-domain requirements, converge, and have an identifiable design. The package estimates applicable nuisance parameters such as Gaussian variance, gamma shape, and negative binomial size.

## Quick start: single-variable binning

This reproducible example uses synthetic Gaussian data with a nonlinear predictor effect. Training and test observations are separated before optimization.

```r
library(GABinning)

set.seed(1701)
n <- 300L

data <- data.frame(x = runif(n, 0, 10))
data$y <- 1 + 0.8 * (data$x > 4) +
  1.2 * (data$x > 7) + rnorm(n, sd = 0.7)

train <- data[1:240, ]
test <- data[241:300, ]

fit <- ga_glm_single(
  data = train,
  y = "y",
  x = "x",
  dist = "gaussian",
  link = "identity",
  maxbins = 5L,
  minobs = 20L,
  cut_penalty = 2,
  reference = "modal",
  popsize = 20L,
  ngen = 30L,
  seed = 314159L,
  certify = TRUE,
  cert_budget = 150L,
  max_fits = 1500L
)

fit$best
fit$cuts
fit$bins
fit$params
fit$verify
fit$certificate

predict(fit, test, type = "response")
holdout_loglik(fit, test)
```

The finite cut values are training-derived. New-data prediction reuses the fitted partitions and coefficients rather than estimating new cut points from the test data.

## Multivariable example: insurance frequency modeling

Offsets and observation weights are supplied independently. In a Poisson model with a log link, log exposure enters the linear predictor with coefficient fixed at one. This models expected claim counts in proportion to exposure, conditional on the fitted risk features.

```r
set.seed(1805)
n <- 350L

insurance <- data.frame(
  exposure = runif(n, 0.05, 1.5),
  age = sample(1:8, n, replace = TRUE),
  territory = sample(1:4, n, replace = TRUE),
  date = as.Date("2023-01-01") + seq_len(n)
)

insurance$log_exposure <- log(insurance$exposure)
insurance$claims <- rpois(
  n,
  insurance$exposure *
    exp(-0.35 + 0.55 * (insurance$age > 4))
)

train <- insurance[1:270, ]
test <- insurance[271:350, ]

# A one-year recency half-life, relative to the training forecast origin.
train$recency_weight <- 2^(
  -as.numeric(max(train$date) - train$date) / 365
)

fit <- ga_glm_multi(
  data = train,
  y = "claims",
  x = c("age", "territory"),
  dist = "poisson",
  link = "log",
  offset = "log_exposure",
  weights = "recency_weight",
  weight_type = "importance",
  reference = "modal",
  cut_penalty = 2,
  maxbins = 3L,
  minobs = 12L,
  popsize = 12L,
  ngen = 15L,
  n_restarts = 0L,
  seed = 314159L
)

fit$best
fit$cuts
fit$params
fit$certificate

# Test predictions require log_exposure, but not training recency weights.
predict(fit, test)
holdout_loglik(fit, test)
```

The example uses numeric territory codes as an illustrative ordered predictor. For nominal territories with no meaningful order, specify the variable as a fixed categorical covariate through `covars` and `classvars` instead of including it in `x`.

### Offsets

An offset may be specified as a numeric data-column name or a numeric vector aligned to the original input data. Its regression coefficient is fixed at one, and it is neither binned nor counted as an estimated parameter.

Common examples include:

- **Poisson claim frequency:** `offset = "log_exposure"`.
- **Binomial market calibration:** the log odds of a baseline probability, for example a pre-event market probability strictly between zero and one.
- **Other GLMs:** a known additive component of the appropriate link-scale predictor.

Supply the same named offset column in new data. If the model was trained with an offset vector, pass the appropriate prediction offset explicitly using `new_offset`.

### Observation weights

| Weight type | Meaning and supported use |
| --- | --- |
| `prior` | Gaussian and gamma precision weights; integer binomial trial counts with response proportions. Poisson and negative binomial prior weights must be unit weights. |
| `frequency` | Nonnegative integer replication counts. For a fixed design, the likelihood corresponds to replicated observations. |
| `importance` | Fractional or integer likelihood contribution multipliers, including recency weights. Conventional AIC and unweighted full-likelihood fields are unavailable. |

When omitted, weights default to one and offsets default to zero. Missing or zero weights exclude observations before binning; negative weights and infinite model inputs are rejected.

Minimum bin sizes and modal references are determined by counts of eligible stored training rows, not by weighted mass or total replication count. Importance weights are not normalized automatically; scaling them changes the relationship between the weighted fit criterion and the complexity penalty.

## Principal arguments

| Argument | Purpose |
| --- | --- |
| `data`, `y`, `x` | Input data frame, response column, and numeric predictor(s) to optimize |
| `covars`, `classvars` | Fixed predictors and their categorical subset |
| `dist`, `link` | Statistical distribution and link function |
| `offset`, `weights`, `weight_type` | Known predictor contribution and observation-weight configuration |
| `maxbins`, `minobs` | Maximum number of bins and minimum eligible rows per bin |
| `reference` | Modal, first, or last treatment-coding reference |
| `cut_penalty` | Additional nonnegative penalty per selected cut |
| `popsize`, `ngen` | Population size and number of GA generations |
| `pcross`, `pmut`, `elite` | Crossover probability, mutation probability, and elite proportion |
| `seed` | Random seed for reproducible search |
| `max_fits` | Overall fit-attempt budget for an optimizer invocation |
| `certify`, `cert_budget` | Request the independent local audit and control its fit budget |
| `verification_budget_mode` | Adaptive (default) or fixed verification allocation |
| `verification_order` | Neighborhood verification order; `2L` enables optional pairwise verification |
| `n_workers`, `parallel_backend` | Optional PSOCK worker configuration |

Additional controls include convergence tolerances, search patience, multivariable restarts and local cycles, caching, resource limits, and output formats. See the installed argument dictionary for the full signatures and defaults.

## Hyperparameter tuning

The package includes a tuning framework to compare alternative GA configurations using predictive validation likelihood, rather than choosing optimization settings solely on the basis of training fitness.

The tuner can compare cut penalties, crossover and mutation probabilities, bin caps, minimum bin sizes, population sizes, generations, and other configured controls. It supports fixed validation partitions, k-fold validation, grouped validation, and rolling validation with repeated random seeds.

For example, using the synthetic insurance dataset defined above:

```r
tuned <- ga_glm_multi_tune(
  data = insurance,
  y = "claims",
  x = c("age", "territory"),
  dist = "poisson",
  link = "log",
  offset = "log_exposure",
  generate_partition = TRUE,
  partition_method = "chronological",
  time = "date",
  proportions = c(train = 0.6, valid = 0.2, test = 0.2),
  cut_penalty = c(0, 2, 4, 8),
  pmut = 0.25,
  pcross = 0.85,
  maxbins = 3L,
  minobs = 12L,
  popsize = 6L,
  ngen = 3L,
  n_restarts = 0L,
  max_fits = 300L,
  cert_budget = 50L,
  seeds = c(314159L, 271828L),
  refit_final = TRUE,
  evaluate_test = FALSE
)

tuned$leaderboard
tuned$champion
tuned$failures
tuned$verify
tuned$final_model$best
```

Only after the modeling procedure has been selected and locked should the independent test set be evaluated:

```r
test_results <- ga_tune_test(tuned, insurance)
```

The tuner also provides staged searches, restartable checkpoints, paired performance comparisons, and diagnostic plots. A final model may be refitted on the combined development data using reoptimization or fixed selected cut locations. The final test remains closed by default.

Use chronological splitting for future-event prediction or grouped splitting when generalization to new groups is the goal. Compute derived predictors, weights, and other preprocessing without using future outcomes or data that would be unavailable at the intended prediction time.

## Model outputs

The underlying optimizers return structured R objects containing model results, statistical diagnostics, and search information.

| Component | Description |
| --- | --- |
| `best` | Selected fitness, applicable likelihood and information criteria, estimated parameter count, cut count, and weighting metadata |
| `cuts` | Selected finite cut boundaries |
| `bins`, `map` | Contiguous intervals, labels, counts, and mapping information |
| `params` | Parameter estimates, standard errors, reference indicators, and conditional Wald inference |
| `fit` | Numerical coefficients, fitted means, linear predictors, information and applicable residuals or nuisance estimates |
| `row_status` | Original-row inclusion and exclusion status |
| `verify` | Independent reconstruction and numerical verification results |
| `certificate` | Local audit status and evidence |
| `stats`, `planning` | Search utilization, counts, and resource estimates |

For tuning objects, additional results include `leaderboard`, `champion`, `runs`, `failures`, `final_model`, and `test`. An unsuccessful or incomplete fit should be investigated rather than treated as a certified result.

## Local optimality certification and verification budgets

The independent audit can examine admissible one-move neighbors of the selected partition:

1. Add one admissible cut to a predictor.
2. Delete one existing cut.
3. Relocate one existing cut to another admissible gap.

For multivariable fits, the ordinary neighborhood changes one predictor at a time while evaluating the full joint model. Optional pairwise verification permits joint changes across two predictors and can help recover improvements missed by coordinate-wise searches, including some suppressor relationships. It is more computationally expensive and cannot rule out improvements requiring three or more simultaneous predictor changes.

The verification budget and neighborhood can be configured through the optimizer arguments:

```r
# Include these arguments in an otherwise complete ga_glm_multi() call:
# certify = TRUE,
# verification_budget_mode = "adaptive",
# verification_order = 2L,
# cert_budget = 150L,
# max_fits = 1500L
```

Adaptive budget allocation is the default; fixed allocation remains available. Certification requires the applicable numerical and identification checks and a completed independent audit of the specified neighborhood. Exhausted budgets, rejected fits, and unmet proof conditions can prevent certification.

A successful certificate establishes local optimality for the specified audited neighborhood and tolerance. It does not establish global optimality. Always inspect `fit$certificate`, `fit$verify`, and search statistics before describing results as certified.

## Prediction and validation

```r
predictions <- predict(fit, test)
diagnostics <- score(fit, test)
evaluation <- holdout_loglik(fit, test)
```

Scoring uses the selected training cut points and parameter estimates. Unseen categorical levels, missing predictors, or invalid values may produce missing predictions and row-specific diagnostic reasons. Holdout likelihood requires valid scored values and the observed response. Prior precision or binomial trial weights must be supplied where required for the predictive distribution.

Conventional Wald inference conditions on the data-selected partition. It does not adjust for the statistical uncertainty associated with searching over many partitions. Importance-weighted standard errors use an independent-row sandwich approximation and do not account automatically for clustering or temporal dependence.

Models should be evaluated independently using predictive log likelihood, calibration, and other metrics appropriate to the application.

## Documentation and example scripts

After installation, the package includes extended references and reproducible example scripts:

```r
system.file("doc", "arguments.md", package = "GABinning")
system.file("doc", "tuning-guide.md", package = "GABinning")
system.file("doc", "tuning-methodology.md", package = "GABinning")

system.file("examples", "insurance.R", package = "GABinning")
system.file("examples", "sports.R", package = "GABinning")
system.file("examples", "full_calls.R", package = "GABinning")
system.file("examples", "tipdb_tuning.R", package = "GABinning")
```

The insurance demonstration includes a log exposure offset. The sports demonstration includes a market log-odds offset and importance-based recency weighting. The TIPDB example requires a separately supplied dataset; the package does not include the user's original TIPDB data.

## Numerical robustness in version 0.4.0.9006

### Negative binomial regression and the Poisson limit

As negative binomial size grows, its likelihood approaches the Poisson likelihood and the likelihood curvature in log size can become nearly flat. Treating this as an ordinary interior maximum can cause mistaken convergence or curvature failures. The revised implementation uses a refined Poisson reference, a right-derivative check at zero inverse size, finite-size profile probes, and more stable independent likelihood evaluation. Nonconvergent fits with large estimated starting sizes can receive a bounded moment-start retry.

All six previously failing test structures now pass with the maintained validation thresholds. The extra finite-size profile diagnostics also document a small arithmetic discrepancy in the direct R density implementation near extreme sizes. A profile grid and a negative boundary derivative are numerical evidence, not a global likelihood proof. The code may reject candidates if independent likelihood calculations disagree.

At infinite size, coefficient uncertainty is conditional on the Poisson boundary model. A size standard error and joint interior Hessian are not available. The nominal parameter-count convention does not establish standard boundary inference.

### Boundary and identification diagnostics

The search screens candidates for rank deficiency, poor numerical conditioning, inadmissible means, nonfinite coefficients or likelihoods, excessive numerical error, and failed convergence. Binomial models include a numerical witness search for complete and quasi-complete separation (logit, probit, and complementary log-log) and pure-group checks for log and identity links. Sparse columns and extreme Wald ratios are diagnostic flags rather than exhaustive tests for every sparse reference level.

The witness search is not an exact linear-programming proof of separation. Search and audit rejections are tracked by reason; a search with no valid candidates may return a summary error. A valid statistical boundary must not be confused with a successful interior estimate.

## Verification and reproducibility

The following results come from the supplied 0.4.0.9006 validation report and archived logs, not a new independent test run for this README.

| Check | Recorded result |
| --- | --- |
| Clean installation and package loading | Passed on R 4.5.0, Debian 13 x86-64 |
| Standard R CMD check | OK |
| Local R CMD check --as-cran | 0 errors, 0 warnings, 1 NOTE; remote incoming and clock checks disabled |
| Package tests | All 13 test files passed |
| Auxiliary regression drivers | All 23 completed; acceptance assertions passed |
| Historical near-Poisson negative binomial failures | All 6 resolved in automated tests |
| Negative binomial dispersion stress tests | 120 direct fits; 96 interior, 24 limiting fits |
| Documentation validation | Vignette reconstruction, PDF manual, local CRAN-mode HTML and PDF checks passed |
| qpdf and HTML Tidy | Local checks completed; qpdf 12.2.0 and Tidy 5.8.0 available |
| Windows, macOS, Apple Silicon, current R and R-devel | Native results not yet available |
| Online CRAN checks | Incomplete; repository and network time access unavailable in earlier attempt |

The local CRAN-style NOTE concerned incoming feasibility (maintainer and large development-version component). This check does not establish CRAN acceptance, package-name availability, mailbox deliverability, or current online repository compatibility. No package was submitted to CRAN.

### Simulation evidence

The prediction study used 150 searches and 10,716 model fits over synthetic datasets. It included up to 50 predictors and 50,000 training rows (tested separately), two nonlinear signals, an interaction, offsets, frequency weights, and 1,000 fresh holdout observations per dataset.

| Family | Training rows | Predictors | Independent datasets | Smaller-budget RMSE | Larger-budget RMSE | Numeric GLM RMSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Gaussian | 500 | 10 | 30 | 1.0258 | 1.0257 | 1.0667 |
| Poisson | 500 | 5 | 30 | 1.2104 | 1.2108 | 1.2853 |
| Binomial | 2,000 | 20 | 3 | 0.4820 | 0.4827 | 0.4890 |
| Gaussian | 500 | 50 | 3 | 1.0866 | 1.1192 | 1.1369 |
| Negative binomial | 500 | 2 | 3 | 1.5266 | 1.5266 | 1.5519 |
| Gamma | 10,000 | 5 | 3 | 0.9201 | 0.9201 | 0.9896 |
| Gaussian | 50,000 | 2 | 3 | 1.0002 | 1.0002 | 1.0290 |

The two search configurations combined different population sizes, generation counts, and fit ceilings. The results do not isolate any one control; the negative binomial benchmark used a Poisson mean model. The largest dimensional and sample-size settings had only three independent datasets per setting and remain exploratory. All 150 final refit flags passed, but the larger configuration was not uniformly superior. At 50 predictors, it selected more irrelevant predictors on average and produced worse holdout RMSE than the smaller configuration.

In a small exhaustive benchmark, the verified search matched the enumerated optimum in 12 of 12 attempts with a 120-fit ceiling, compared with 8 of 12 for the basic GA. Neither attained the optimum in 12 attempts under a 12-fit ceiling. These results are specific to the benchmark, not a general optimality guarantee.

Use independent validation data to select search budgets and complexity penalties. Do not assume that increasing the budget improves predictive accuracy.

### Release and reproduction

Reproduction scripts, raw CSV results, historical failure diagnostics, comparison fixtures, logs, and the unexecuted native CI workflow are preserved in the development bundle. The validation report explains how to rerun package tests, auxiliary regressions, dispersion experiments, precision comparisons, exhaustive benchmarks and simulations. Some deliberately failing numerical diagnostics and historical drivers are outside the installable package.

The development release is appropriate for research, experimentation and evaluation. A stable release requires completed online CRAN checks, actual Windows and macOS validation (including Apple Silicon where available), compatibility testing with current R and R-devel, and broader high-dimensional replication. Cross-platform compatibility is a goal, not a completed result.

The package optimizes main-effect predictor representations and is not a general-purpose replacement for all GLM software. Runtime and search quality depend on data, dimensionality, candidate boundaries, numerical behavior, and optimizer settings. Selected partitions and conditional Wald inference require care; validate performance independently before consequential use.

## License and distribution

GABinning is released under the **MIT License**. It is free to use, modify, and redistribute, including for commercial purposes, subject to the terms of the license. See the repository's [LICENSE](LICENSE) file for the full license text.

The 0.4.0.9006 source package identifies Michael Zahir as author, maintainer and 2026 MIT copyright holder, and acknowledges ChatGPT as an AI-assisted development tool. The maintained package metadata and license are synchronized for this development build; older archives are historical releases and may contain earlier distribution notices.

## Contributions

Suggestions, reproducible bug reports, benchmark comparisons, and statistical methodology discussions are welcome.

When reporting an issue, include the installed package version, R version, a minimal reproducible example, the exact model or tuning invocation, and the relevant error, verification, or certificate output. Avoid sharing proprietary or sensitive datasets.

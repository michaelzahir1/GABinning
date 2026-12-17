# GABinning
An R package for optimizing contiguous predictor bins in generalized linear models using genetic algorithms, with support for multiple distributions, offsets, observation weights, hyperparameter tuning, and local optimality certification.

Version: 0.4.0

GABinning is an R package designed to optimize the number and location of cut points for numeric predictor variables in generalized linear models. It provides both single-variable and multivariable genetic algorithm frameworks, allowing data-driven, piecewise-constant representations of predictor effects rather than requiring arbitrary or manually selected bins.

The package combines statistical estimation, evolutionary search, local refinement, model-selection penalties, independent neighborhood audits, and out-of-sample evaluation. Applications include insurance frequency and severity modeling, risk analytics, sports analytics, and other statistical modeling problems involving nonlinear predictor relationships.

GABinning is an extension of an independently developed SAS exhaustive-search approach based on contiguous partition enumeration and Gray-code encoding. The subsequent genetic algorithm framework was specified and developed using AI-assisted R programming.
Contents of this repository
File	Description
[GABinning_0.4.0.zip](GABinning_0.4.0.zip)	Complete development and distribution bundle. Contains the R package source, installation archive, function documentation, example scripts, statistical validation tests, and verification logs.
[GABinning_0.4.0.tar.gz](GABinning_0.4.0.tar.gz)	Installable R source package. Use this file to install GABinning directly in R or RStudio.
Documentation PDF	Extended explanation of the statistical objective, genetic algorithm design, supported models, model interpretation, and validation framework.
The ZIP is a source bundle, not a Windows R binary package. It contains the same installable source archive as the separately uploaded TAR.GZ file.
Key features
- Contiguous, nonempty bins derived from distinct training-data values.
- Single-variable and multivariable optimization of cut locations and number of bins.
- Variable-length chromosomes with crossover, mutation, elitism, and local search.
- Five model families and 14 family-link combinations.
- Fixed covariates and categorical predictors in addition to optimized numeric predictors.
- Modal, first, and last reference-level selection.
- Fixed offsets and three observation-weight conventions.
- Configurable cut-point penalty, minimum bin sizes, and maximum bin counts.
- Joint fitting of the GLM across optimized predictors.
- Independent one-move local optimality audits.
- Reproducible random seeds, fit caching, and optional PSOCK parallel execution.
- Hyperparameter tuning with independent validation, repeated seeds, optional checkpoints, and final test-set isolation.
- Prediction, independent predictive log-likelihood evaluation, and export of fitted models and tables.
Installation
GABinning 0.4.0 requires R version 4.1.0 or later. The package does not require compilation of native code and uses standard R packages.
Install from the local source archive
Download the TAR.GZ file from this repository, start a fresh R session, and run:
install.packages(file.choose(), repos = NULL, type = "source")
library(GABinning)

packageVersion("GABinning")
# Expected: '0.4.0'
When the file selection window opens, select the downloaded source archive.

Alternatively, if the archive is in the current working directory:
install.packages(
  "GABinning_0.4.0.tar.gz",
  repos = NULL,
  type = "source"
)
library(GABinning)
If a previous version is already loaded, restart R before installing. In RStudio, use Session > Restart R.
Access the package help
help(ga_glm_single)
help(ga_glm_multi)
help(ga_tune)
help(holdout_loglik)
Statistical methodology
For ordinary likelihood-based models, GABinning minimizes the following configurable criterion:
\[
F(B) = -2\log L(B) + 2p + \lambda k(B)
     = \operatorname{AIC}(B) + \lambda k(B)
\]
where:
- $B$ denotes the selected binning structure across optimized predictors.
- $L(B)$ is the fitted likelihood conditional on that binning structure.
- $p$ is the total number of identifiable regression and estimated nuisance parameters.
- $k(B)$ is the total number of selected cut points across optimized predictors.
- $\lambda$ is the cut-point penalty, controlled by cut_penalty.
The default penalty is 2 per selected cut. Setting cut_penalty = 0 uses conventional AIC for likelihood-based fitting. Larger values generally favor simpler partitions.

The extra cut-point penalty is a model-selection heuristic intended to discourage the flexibility introduced by searching over cut locations. It is not an exact correction for selection optimism, an established equivalent to search degrees of freedom, or a substitute for independent validation.

For importance-weighted models, the fitness criterion uses the weighted log-density objective rather than a conventional sampling likelihood. Conventional AIC is therefore unavailable in that setting.
Search strategy
Candidate cut locations correspond to gaps between distinct observed training values. Each chromosome encodes the selected cut points. The search varies their number and location through genetic operators and evaluates each admissible model using the specified statistical criterion.

In multivariable optimization, candidate changes are assessed against the full joint GLM. Minimum bin-size constraints and maximum bin counts restrict the search space. Cached fits reduce redundant estimation, and the final model is independently reconstructed from the training specification.
Supported model families
Distribution	Argument	Supported links
Gaussian	"""gaussian"" or ""normal"""	identity, log
Poisson	"""poisson"""	log, identity
Binomial	"""binomial"""	logit, probit, cloglog, log, identity
Gamma	"""gamma"""	log, inverse, identity
Negative binomial	"""negative_binomial"""	log, identity
Candidate models must meet the selected distribution and link-domain requirements, converge, and have an identifiable design. The package estimates applicable nuisance parameters such as Gaussian variance, gamma shape, and negative binomial size.
Quick start: single-variable binning
This reproducible example uses synthetic Gaussian data with a nonlinear predictor effect. Training and test observations are separated before optimization.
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
The finite cut values are training-derived. New-data prediction reuses the fitted partitions and coefficients rather than estimating new cut points from the test data.
Multivariable example: insurance frequency modeling
Offsets and observation weights are supplied independently. In a Poisson model with a log link, log exposure enters the linear predictor with coefficient fixed at one. This models expected claim counts in proportion to exposure, conditional on the fitted risk features.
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
The example uses numeric territory codes as an illustrative ordered predictor. For nominal territories with no meaningful order, specify the variable as a fixed categorical covariate through covars and classvars instead of including it in x.
Offsets
An offset may be specified as a numeric data-column name or a numeric vector aligned to the original input data. Its regression coefficient is fixed at one, and it is neither binned nor counted as an estimated parameter.

Common examples include:
- Poisson claim frequency: offset = "log_exposure".
- Binomial market calibration: the log odds of a baseline probability, for example a pre-event market probability strictly between zero and one.
- Other GLMs: a known additive component of the appropriate link-scale predictor.
Supply the same named offset column in new data. If the model was trained with an offset vector, pass the appropriate prediction offset explicitly using new_offset.
Observation weights
Weight type	Meaning and supported use
prior	Gaussian and gamma precision weights; integer binomial trial counts with response proportions. Poisson and negative binomial prior weights must be unit weights.
frequency	Nonnegative integer replication counts. For a fixed design, the likelihood corresponds to replicated observations.
importance	Fractional or integer likelihood contribution multipliers, including recency weights. Conventional AIC and unweighted full-likelihood fields are unavailable.
When omitted, weights default to one and offsets default to zero. Missing or zero weights exclude observations before binning; negative weights and infinite model inputs are rejected.

Minimum bin sizes and modal references are determined by counts of eligible stored training rows, not by weighted mass or total replication count. Importance weights are not normalized automatically; scaling them changes the relationship between the weighted fit criterion and the complexity penalty.
Principal arguments
Argument	Purpose
data, y, x	Input data frame, response column, and numeric predictor(s) to optimize
covars, classvars	Fixed predictors and their categorical subset
dist, link	Statistical distribution and link function
offset, weights, weight_type	Known predictor contribution and observation-weight configuration
maxbins, minobs	Maximum number of bins and minimum eligible rows per bin
reference	Modal, first, or last treatment-coding reference
cut_penalty	Additional nonnegative penalty per selected cut
popsize, ngen	Population size and number of GA generations
pcross, pmut, elite	Crossover probability, mutation probability, and elite proportion
seed	Random seed for reproducible search
max_fits	Overall fit-attempt budget for an optimizer invocation
certify, cert_budget	Request the independent local audit and control its fit budget
n_workers, parallel_backend	Optional PSOCK worker configuration
Additional controls include convergence tolerances, search patience, multivariable restarts and local cycles, caching, resource limits, and output formats. See the installed argument dictionary for the full signatures and defaults.
Hyperparameter tuning
Version 0.4.0 adds a tuning framework to compare alternative GA configurations using predictive validation likelihood, rather than choosing optimization settings solely on the basis of training fitness.

The tuner can compare cut penalties, crossover and mutation probabilities, bin caps, minimum bin sizes, population sizes, generations, and other configured controls. It supports fixed validation partitions, k-fold validation, grouped validation, and rolling validation with repeated random seeds.

For example, using the synthetic insurance dataset defined above:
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
Only after the modeling procedure has been selected and locked should the independent test set be evaluated:
test_results <- ga_tune_test(tuned, insurance)
The tuner also provides staged searches, restartable checkpoints, paired performance comparisons, and diagnostic plots. A final model may be refitted on the combined development data using reoptimization or fixed selected cut locations. The final test remains closed by default.

Use chronological splitting for future-event prediction or grouped splitting when generalization to new groups is the goal. Compute derived predictors, weights, and other preprocessing without using future outcomes or data that would be unavailable at the intended prediction time.
Model outputs
The underlying optimizers return structured R objects containing model results, statistical diagnostics, and search information.
Component	Description
best	Selected fitness, applicable likelihood and information criteria, estimated parameter count, cut count, and weighting metadata
cuts	Selected finite cut boundaries
bins, map	Contiguous intervals, labels, counts, and mapping information
params	Parameter estimates, standard errors, reference indicators, and conditional Wald inference
fit	Numerical coefficients, fitted means, linear predictors, information and applicable residuals or nuisance estimates
row_status	Original-row inclusion and exclusion status
verify	Independent reconstruction and numerical verification results
certificate	Local audit status and evidence
stats, planning	Search utilization, counts, and resource estimates
For tuning objects, additional results include leaderboard, champion, runs, failures, final_model, and test. An unsuccessful or incomplete fit should be investigated rather than treated as a certified result.
Local optimality certification
The independent audit examines admissible one-move neighbors of the selected partition:
1. Add one admissible cut to a predictor.
2. Delete one existing cut.
3. Relocate one existing cut to another admissible gap.
For a multivariable fit, these changes affect one coordinate at a time while evaluating the full joint model.

Certification requires the applicable numerical and identification checks and a completed independent audit. If the budget is exhausted, fits fail, or the necessary proof conditions do not hold, the model may remain uncertified.

A successful certificate establishes local optimality for the specified audited neighborhood and tolerance. It does not establish that the genetic algorithm found the global optimum. Inspect fit$certificate before describing the result as certified.
Prediction and validation
predictions <- predict(fit, test)
diagnostics <- score(fit, test)
evaluation <- holdout_loglik(fit, test)
Scoring uses the selected training cut points and parameter estimates. Unseen categorical levels, missing predictors, or invalid values may produce missing predictions and row-specific diagnostic reasons. Holdout likelihood requires valid scored values and the observed response. Prior precision or binomial trial weights must be supplied where required for the predictive distribution.

Conventional Wald inference conditions on the data-selected partition. It does not adjust for the statistical uncertainty associated with searching over many partitions. Importance-weighted standard errors use an independent-row sandwich approximation and do not account automatically for clustering or temporal dependence.

Models should be evaluated independently using predictive log likelihood, calibration, and other metrics appropriate to the application.
Documentation and example scripts
After installation, the package includes extended references and reproducible example scripts:
system.file("doc", "arguments.md", package = "GABinning")
system.file("doc", "tuning-guide.md", package = "GABinning")
system.file("doc", "tuning-methodology.md", package = "GABinning")

system.file("examples", "insurance.R", package = "GABinning")
system.file("examples", "sports.R", package = "GABinning")
system.file("examples", "full_calls.R", package = "GABinning")
system.file("examples", "tipdb_tuning.R", package = "GABinning")
The insurance demonstration includes a log exposure offset. The sports demonstration includes a market log-odds offset and importance-based recency weighting. The TIPDB example requires a separately supplied dataset; the package does not include the user's original TIPDB data.
Verification and limitations
The distributed verification logs record a successful R CMD check using R 4.5.0 on Linux:
R CMD check --no-manual --no-build-vignettes
Status: OK
All five bundled test scripts passed in that archived run:
- fitness.R
- offset_weights.R
- reference_tests.R
- tests.R
- tuning.R
A separate synthetic scoring audit exercised all 14 supported family-link combinations. The original check did not run a user-provided TIPDB dataset. The ZIP includes these original logs and test files; this README does not claim a new validation run or universal model correctness.

The package optimizes contiguous main-effect representations and is not a general-purpose replacement for all GLM software. Search quality and runtime depend on available data, the number of candidate boundaries, model dimensions, convergence, and GA configuration. Results should be independently checked before consequential use.
License and distribution
GABinning is released under the MIT License. It is free to use, modify, and redistribute, including for commercial purposes, subject to the terms of the license. See the repository's LICENSE file for the full license text.

The original version 0.4.0 archives predate the repository's MIT licensing and may retain the earlier private-distribution notice. The repository now uses the MIT License; the package's internal license files and metadata should be synchronized when the distribution archives are next rebuilt.
Contributions
Suggestions, reproducible bug reports, benchmark comparisons, and statistical methodology discussions are welcome.

When reporting an issue, include the installed package version, R version, a minimal reproducible example, the exact model or tuning invocation, and the relevant error, verification, or certificate output. Avoid sharing proprietary or sensitive datasets.

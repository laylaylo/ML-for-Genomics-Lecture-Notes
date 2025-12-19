Underlying intuition:
• Some observations about individuals are linked to probabilities of certain events
• Events may happen or not during the time individuals are observed


1. Right-censoring in survival data
2. Estimating the survival probability and hazard function
3. Compare survival of two (or more) groups of patients
4. Cox proportional hazard model connecting different covariates to survival (hazard)


Datasets have really few patients, so mostly simple models work best as it's difficult to train complex/sophisticated models. (~15000 patients, ~1000 patients, ~60 patients, ...)
#### Censoring in survival analysis
Three common reasons why censoring may occur:
1. A person does not experience the event before the study ends;
2. A person is lost to follow-up during the study period;
3. A person withdraws from the study because of some reason.

**Survival analysis** is defined as a set of algorithms for analyzing data where the outcome variable is *the time until the occurrence of an event of interest*.
Typically, this **event** can be:
• Medical field: death, the occurrence of a disease, disease progression, time between childbirths etc.
• Engineering: failure-time of the system
• Sociology: event-history analysis

Estimate the **survival function** 𝑆(𝑡) = probability to survive longer than _t:_ 𝑆(𝑡) = 𝑃(𝑇 > 𝑡)

#### Kaplan-Meier survival curve
Visualization <3
Kaplan-Meier estimate : non-parametric estimate of survival function 𝑆(𝑡), recursive form

**Log-rank test** to compare the survival of two different groups whether the difference is statistically significant.
*Null hypothesis H0:* there is no difference regarding survival among two groups.

How can we find variables which are predictive?
#### Cox proportional hazard model
a model modeling the relationship between the survival time and one or more predictor variables (works for both non-categorical and categorical predictor variables!)
Death hazard ~ Molecular data + Clinical

The **hazard function**, ℎ(𝑡) = 𝑓(𝑡)/𝑆(𝑡), is the instantaneous rate at which events occur, given no previous events.
𝑆(𝑡) = 𝑃(𝑇 > 𝑡) = 1 - 𝐹(𝑡)  ; 𝐹(𝑡)- cumulative distribution function ; 𝑓(𝑡)= 𝐹 ′(𝑡)- density function

The ultimate purpose of the Cox proportional hazard method is to understand how different factors in our dataset 𝑿 impact the event of interest (survival time and hazard rate)

 - The relationship between the predictors and the log hazard is **linear**
 - In the absence of interactions, the predictors act **additively** on the log hazard
 - The effect of the predictors is the same for all values of 𝑡
This model is very much interpretable!  
The model makes no assumptions about the form of baseline hazard!

Hazard ratio (exp(covariate_i))
- HR = 1: no effect
- HR < 1 : reduction in the hazard
- HR > 1: increase in the hazard

We can **rank the patients by their risk**
We can also get estimates of **full survival probabilities** from the model
Cox Proportional Hazard loss function + Lasso  / Ridge  / Elastic Net (Lasso+Ridge) regularization

**Concordance** index or c-index → the quality of fit (random model has 0.5 c-index)

**Non-linear regression models** have been also implemented for the survival analysis with censored data
- Random Survival Forests
- Gradient Boosting machines (GBM)
- Survival Support Vector Machines (SVM )

Relaxing assumptions of the Cox proportional hazard model
→ linear effects of covariates
→ additive structure
→ time-independent effects of covariates

#### DeepSurv
uses neural network g(X) instead of additive linear combinations of covariates 
- non-linear & non-additive: interactions among covariates

#### CoxTime
g( X, 𝑡 ) 
- enables time-dependent effects of covariates
In practice, the model is fit using time as an additional covariate 𝑡
time-dependent C-index

Improved performance comes at the cost of reduced interpretability
→ It is no longer possible to disentangle contributions of covariates

#### Multi-omics

##### Early integrations
Group Lasso
Sparse-Group Lasso
##### Intermediate integrations
MultiSurv
##### Late fusion: rare strategy for multi-omics integration
PriorityLasso: user needs to tell the order of modalities (can use cross-validation)
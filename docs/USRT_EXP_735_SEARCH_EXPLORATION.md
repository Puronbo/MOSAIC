# USRT-EXP-735 — Search, Exploration, and the Mathematics of Discovering Unknown Configurations

**Status:** Research note and proposed experiment. No simulation, physical experiment, benchmark, or Lean verification is claimed to have been performed.

## Abstract

EXP-734 distinguished an objective landscape from the directed graph of admissible configuration transitions. This installment asks how a system can learn an incompletely known landscape without confusing information gathering with guaranteed improvement. It separates exploration from exploitation, defines information gain relative to an explicit uncertainty model, and proposes a safety-gated comparison of search policies. The central limitation is that information gain is not itself physical progress, and an exploratory action is not justified merely because it is informative.

## 1. Known configurations and unknown properties

Let \(G\in\mathcal X_G\) denote a candidate configuration and let \(\theta\in\Theta\) represent unknown but relevant model parameters. An observation is generated according to a specified likelihood model

\[
y\sim p(y\mid G,\theta).
\]

The model may describe measured tracking error, energy loss, temperature, degradation, or another observable. The likelihood must be supported by calibration, justified physical assumptions, or an explicitly labeled provisional model. A probability distribution is not evidence by itself that the model is accurate.

A system may know the available configurations but not know their performance under every operating condition. This is a different uncertainty from not knowing which configurations or transitions exist.

## 2. Exploration and exploitation

**Exploitation** selects an action using the current estimate of which option performs best.

**Exploration** selects an action partly because its outcome may reduce uncertainty and improve later decisions.

These aims can conflict. An action with the best predicted immediate reward may reveal little; an informative action may have a lower predicted immediate reward or a higher cost.

For a decision action \(a\), define a task-dependent utility \(U(a,\theta)\) and an information measure \(I(a)\). A simple illustrative objective is

\[
a^*\in\arg\max_{a\in\mathcal A_{\mathrm{safe}}}
\left[
\mathbb E[U(a,\theta)\mid D]
+\beta I(a\mid D)
-C(a)
\right],
\]

where \(D\) is the existing data, \(C(a)\) is the action cost, and \(\beta\) is a chosen trade-off parameter. This is a modeling template, not a universal optimal policy. The terms must use compatible units or a justified normalization.

## 3. Information gain

If the uncertainty about \(\theta\) is represented by a probability distribution, one possible measure is expected information gain:

\[
I(a\mid D)
=
\mathbb E_{y\sim p(y\mid a,D)}
\left[
D_{\mathrm{KL}}
\big(
p(\theta\mid D,y,a)
\parallel
p(\theta\mid D)
\big)
\right].
\]

Here \(D_{\mathrm{KL}}\) is the Kullback–Leibler divergence. Under a coherent Bayesian model, this is the expected reduction in uncertainty measured by information divergence. It is not automatically a reduction in decision risk, physical energy, or engineering error.

Information gain depends on the prior, likelihood, candidate action, and data. If those are poorly specified, the numerical result can be misleading.

## 4. Safety and admissibility come first

Let \(K\) be the safe operating set and let \(\mathcal A_{\mathrm{safe}}(x)\) contain only actions whose full predicted trajectories satisfy the required constraints under the stated uncertainty assumptions.

An exploration policy must choose from the admissible set:

\[
a_t\in\mathcal A_{\mathrm{safe}}(x_t).
\]

For a stochastic model, a chance constraint might be written

\[
P(x_s\in K\text{ for every }s\in[t,t+H])
\geq 1-\alpha.
\]

This statement is only as reliable as the probability model and its calibration. For safety-critical equipment, validated operating limits, worst-case analysis, independent interlocks, and approved test procedures take precedence over a model's estimated information gain. No live flywheel experiment should be inferred or authorized by this research note.

## 5. Reachability and experiment design

An informative configuration is useful only if it is safely reachable and its result can inform a relevant decision.

Let \(G_0\) be the current configuration and let \(\mathcal R_{\mathrm{safe}}(G_0)\) be the set reachable through admissible paths. Candidate experiments should be selected from this reachable set, and path constraints must apply to intermediate states as well as endpoints.

A practical experiment record should specify:

- The question and hypothesis before collecting data.
- The candidate configurations and admissible transitions.
- The controlled variables and measured observables.
- Calibration, uncertainty, and exclusion criteria.
- Safety limits and abort conditions approved for the actual equipment.
- The analysis plan, including repeated trials and comparison baselines.
- The distinction between observed results, model predictions, and interpretation.

This prevents an attractive post-hoc explanation from being mistaken for a successful prediction.

## 6. Worked conceptual example: flywheel modes

Suppose three operating modes are available: high-response regulation, energy-efficient operation, and thermal protection. Their relative performance depends on load, temperature, and degradation state.

A low-risk, validated simulation can first test which measurements distinguish the modes. For example, a simulation may predict that temperature rise under a defined load is informative about a thermal model parameter. That prediction is not a measured property of a physical flywheel.

If a later physical test is considered, it requires an independently reviewed test plan, calibrated sensors, verified protection limits, and suitable supervision. This document does not provide operating setpoints or assert that such a test has occurred.

## 7. Comparing exploration policies

A reproducible simulation study could compare:

1. **Greedy exploitation:** choose the admissible action with the best current predicted utility.
2. **Information-seeking exploration:** choose admissible actions that balance predicted utility and expected information gain.
3. **Safety-gated, horizon-aware selection:** account for transition costs, path constraints, and the value of preserving future safe options.

Use identical initial conditions and disturbance sequences where appropriate. Vary model mismatch, observation noise, operating demand, and the available transition graph.

Record at least:

- Cumulative task utility or cost.
- Information gain under the declared model.
- Prediction error against simulated ground truth.
- Transition count and transition cost.
- Constraint violations, including intermediate-path violations.
- Computation time and sensitivity to prior assumptions.
- Performance on held-out conditions not used to tune the policy.

Report uncertainty intervals and ablations. An information-seeking policy should not be called better merely because it obtains more information; it should improve a prespecified decision metric without violating constraints.

## 8. Falsifiable hypotheses

The proposed comparison can test the following hypotheses:

- Under some model and noise conditions, information-seeking actions improve later decisions relative to greedy exploitation.
- If the uncertainty model is misspecified, information gain can direct exploration toward misleading observations.
- Pathwise safety constraints reject some actions that endpoint-only checks would accept.
- Preserving future safe options can improve later decision quality, even when it incurs a short-term cost.
- The benefit of exploration depends on the value of the information for the actual task, not merely on the amount of information collected.

These are hypotheses, not results. They may fail under particular conditions.

## 9. Limits and failure modes

Information gain can be high but irrelevant to the objective. A sensor may precisely measure a parameter that does not affect the decision. An experiment can be informative but too expensive, unsafe, or impossible to reach. A model can be confidently wrong. Repeatedly selecting actions based on the same unvalidated model can reinforce its errors.

Therefore, exploration requires model checking, calibration, independent validation, and explicit stopping criteria. The policy must also allow a safe fallback when observations are missing or inconsistent.

## 10. USRT formulation

A learning-and-control system can be represented as

\[
\mathcal S_E=
(X,\mathcal X_G,E_T,F,K,\Theta,D,\Pi,J),
\]

where:

- \(X\): operating-state space.
- \(\mathcal X_G\): candidate configurations.
- \(E_T\): admissible transition relation.
- \(F\): state dynamics.
- \(K\): safe operating set.
- \(\Theta\): uncertain model parameters.
- \(D\): accumulated observations and their provenance.
- \(\Pi\): exploration/exploitation policy.
- \(J\): task-dependent objective.

### Proposed principle: Safety-Gated Information Value

Information has operational value only relative to a decision it can improve, a justified uncertainty model, and an admissible way to obtain it. Information gain alone does not establish physical improvement, safety, or truth.

This is a proposed USRT organizing principle, not a new theorem. It is closely related to established Bayesian experimental design, active learning, partially observable decision processes, safe exploration, and robust control.

## 11. Eigenprime research connection

A proposed spectral descriptor could be tested as a feature for predicting which configuration measurements are most informative. It must be compared against standard baselines, including sensitivity analysis, Fisher information, Bayesian experimental design, and established system-identification methods.

A valid evaluation requires held-out cases, preregistered metrics, ablations, and evidence that the descriptor adds predictive or decision value. A spectral analogy alone is not validation.

## 12. Formalization targets and evidence status

Potential formalization targets include:

- A finite configuration type and a directed admissible-transition relation.
- Reachability defined by finite admissible paths.
- A predicate stating that every state along a path lies in the safe set.
- A separation between observations, model assumptions, and derived posterior records.
- A theorem that a selected action belongs to the declared admissible action set, assuming the policy's safety gate is correctly specified.

These are targets only. No Lean source has been added or compiled for this note. No physical experiment, simulation, benchmark, or empirical performance claim is reported.

## 13. Next installment

**USRT-EXP-736 — Observability, Measurement, and the Mathematics of Knowing a System**

The next installment will distinguish a system's actual internal state from what sensors can observe, and examine observability, identifiability, measurement error, and the limits of inference.

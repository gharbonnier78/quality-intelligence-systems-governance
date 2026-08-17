# From Detection to Actionability: Evidence Signals at Industrial Scale

**Status:** exploratory research note; non-normative; not peer reviewed  
**Scope:** public, sanitized Quality Intelligence pattern  
**Industrial case:** Siemens Calibre Vision AI for chip-level DRC debug  
**Non-claim:** this note does not endorse a product or assert that the vendor's undisclosed AI method is scientifically superior

## 1. Why this belongs in Quality Intelligence

Quality Intelligence cannot stop at producing more tests or collecting more observations. A decision capability must distinguish at least four questions:

1. **Scope:** what was exercised or observed?
2. **Detection:** would meaningful failures be recognized?
3. **Actionability:** can detected evidence be understood and acted on at scale?
4. **Decision:** is the resulting judgment justified, and who owns residual uncertainty?

Coverage primarily informs scope. Mutation and fault injection probe detection power. Evidence Signals address actionability. Governance connects the evidence to a decision without pretending that any single metric is sufficient.

## 2. Industrial pattern

The Siemens case describes a useful separation of responsibilities:

```text
deterministic design-rule checks
        ↓
complete hierarchical result store
        ↓
candidate failure-signature grouping
        ↓
human root-cause investigation
        ↓
repair and closure
```

The conformity rules remain authoritative. The analytical layer groups and prioritizes results but does not redefine whether a rule was violated. Engineers can return from a Signal to its underlying evidence and then cross-probe the authoritative design environment.

The transferable insight is not “use AI.” It is:

> Preserve evidence losslessly and contextually before compressing it into decision-facing views, and ensure that every compression remains reversible.

## 3. What the source reports — and what it does not prove

The vendor paper reports:

- approximately 3.55 billion OASIS results in a 1.4 GB store loaded in 45 seconds;
- an ASCII comparison with a larger file, fewer represented results and longer loading time;
- four 3 nm cases with 201 million to 3.24 billion results;
- 387 to 1,455 checks organized into 45 to 415 Signals in 2 to 11 minutes;
- interactive navigation and highlighting below one second.

These figures support the plausibility of industrial-scale evidence storage and navigation. They do not, by themselves, demonstrate:

- the precision or recall of a learned root-cause model;
- whether the grouping is learned, rule-based or hybrid;
- faster correct diagnosis in a controlled human study;
- fewer closure iterations;
- protection against rare critical outliers;
- causal benefit from AI separately from the OASIS data architecture.

The public source omits model architecture, features, training data, validation protocol, baselines, hardware detail, repetitions and uncertainty intervals. It should therefore be treated as a vendor case study and research stimulus rather than peer-reviewed algorithmic evidence.

## 4. A formal Quality Intelligence view

Let the authoritative detectors produce a contextual evidence population

[
mathcal{E} = {e_i=(o_i,x_i,p_i)}_{i=1}^{n},
]

where (o_i) is an observation, (x_i) its system/execution context, and (p_i) its provenance.

A signalizer proposes a partition or overlapping family

[
G_{	heta}(mathcal{E}) = {S_1,ldots,S_K},
]

and a ranking function orders Signals for a decision context (d):

[
R(S_kmid d) = f(	ext{criticality},	ext{uncertainty},	ext{novelty},
                 	ext{scope},	ext{action cost}).
]

The following invariants are more important than the choice of model:

- **completeness:** all authoritative observations remain represented;
- **reversibility:** every (S_k) resolves to its constituent evidence;
- **provenance:** transformations, versions and source authority are recorded;
- **critical-outlier retention:** rare high-consequence evidence cannot disappear inside a dominant cluster;
- **abstention:** uncertain grouping is exposed rather than silently hardened into a cause;
- **authority separation:** (G_{	heta}) cannot rewrite authoritative detector outcomes;
- **human accountability:** the validated cause, remediation and residual risk remain human-owned decisions.

Signals may overlap when one observation contributes to several investigation hypotheses. A forced partition should not be mistaken for the causal structure of the system.

## 5. Candidate reusable taxonomy

| Evidence pattern | Candidate interpretation | Caution |
|---|---|---|
| Systemic | shared environment, contract, configuration or architecture cause | broad correlation is not proof of one cause |
| Localized | component, site, device, tenant or data-profile concentration | may reflect sampling or observability bias |
| Co-failure signature | repeated joint failure of several controls | shared timing does not imply causal identity |
| Novel outlier | previously unseen or rare observation | anomaly score is not operational severity |
| Taxonomic group | common requirement, error code or declared family | names may preserve an obsolete ontology |
| Temporal shift | distribution changes after a version or configuration event | association with a change is not attribution |
| Cross-project recurrence | similar pattern in several products | embedding similarity can erase material differences |

The taxonomy is a set of analytical lenses, not a new organizational truth.

## 6. Experimental validation

A credible evaluation should compare:

- **M0:** current capped or flat result report;
- **M1:** complete flat evidence;
- **M2:** complete evidence with hierarchy and contextual navigation;
- **M3:** M2 plus candidate Signal grouping;
- **M4:** M3 plus explicit risk-aware ranking.

Primary endpoints should include:

- time to the first correct root-cause hypothesis;
- time to validated cause and remediation ownership;
- critical-root-cause Recall@k or Recall@b% investigation effort;
- critical-outlier miss rate;
- duplicate investigation effort;
- inter-rater agreement;
- traceability completeness;
- storage, ingestion and navigation performance;
- Signal stability across reruns and versions.

Known-truth mutants, injected faults and independently reviewed historical incidents can provide reference cases. The protocol should be preregistered, reviewed in shadow mode and designed to preserve negative results. It is entirely possible that complete contextual evidence delivers most of the benefit and that a complex model adds no material value.

## 7. Connection to “Coverage Isn’t Enough”

The evidence chain can be represented as:

```text
coverage / scope
  → mutation, fault injection and probability of detection
    → evidence completeness and actionability
      → residual-risk judgment and decision accountability
```

Each arrow is a hypothesis, not an entitlement:

- high coverage does not prove strong oracles;
- a strong mutation score does not prove representativity of operational failures;
- many detected observations do not prove that causes can be found efficiently;
- a ranked dashboard does not authorize release.

This extends Quality Intelligence from evidence accumulation to disciplined evidence transformation.

## 8. Possible mathematical extension

Failure populations can be represented as empirical distributions over architecture, environment, time or physical location. Optimal transport may then compare two runs by measuring how much evidence “mass” moved and how far, rather than only comparing counts. Explainable Wasserstein analysis could help attribute which subgroups or variables drive the shift.

Related research: *Wasserstein Distances Made Explainable: Insights Into Dataset Shifts and Transport Phenomena*, IEEE document 11361237: https://ieeexplore.ieee.org/document/11361237

This is a proposed research connection. The Siemens source does not state that Calibre Vision AI uses Wasserstein distance.

## 9. Sources

- James Paris, *Calibre Vision AI: A revolution in chip-level DRC debug using AI guided results analysis*, Siemens Digital Industries Software, 2025: https://resources.sw.siemens.com/en-US/technical-paper-calibre-vision-ai-a-revolution-in-chip-level-drc-debug-using-ai-guided/
- Siemens, *Calibre Vision AI: a new era of fast, scalable chip-level DRC debug*, 2025-06-25: https://blogs.sw.siemens.com/calibre/2025/06/25/calibre-vision-ai-a-new-era-of-fast-scalable-chip-level-drc-debug/
- Siemens, *DRC at scale: How Calibre Vision AI turns billions of errors into actionable insights*, 2026-08-05: https://blogs.sw.siemens.com/calibre/2026/08/05/calibre-vision-ai-turns-billions-of-drc-errors-into-actionable-insights/

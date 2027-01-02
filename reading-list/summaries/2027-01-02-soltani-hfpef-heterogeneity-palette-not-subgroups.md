# The clusters weren't there, and they said so

**Entry 125 — decoded 2027-01-02**

Soltani F, Black N, Bradley J, Priestner L, Ko Ko N, Glasse H, Milner I, Kreppel S, Schmitt M, Nucifora G, Petrie MC, Al-Mohammad A, McCann GP, Lumbers RT, Beezer J, Paton MF, Robinson S, Hyland R, Hartshorne-Evans N, Humphreys-Davies L, Raisi-Estabragh Z, Petersen SE, Newman WG, McDonagh T, Mayet J, Williams SG, Jenkins DA, Morris AP, Peek N, Miller CA.
"Characterizing the heterogeneity of heart failure with preserved ejection fraction: moving beyond subgroups and distinguishing disease from risk."
*European Journal of Heart Failure*, 2026;28(8):1652–1664. Published 22 December 2026.

University of Manchester and Manchester University NHS Foundation Trust, with Glasgow, Sheffield, Leicester, UCL, Leeds, Imperial, Queen Mary University of London, King's College Hospital, Sunderland and HCRG.

**Verified source links**

- DOI: https://doi.org/10.1093/ejhf/xuag056
- PubMed: https://pubmed.ncbi.nlm.nih.gov/41782360/
- **Full text used: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC13894893/**
- Registrations, both retrieved and verified: https://clinicaltrials.gov/study/NCT02326324 and https://clinicaltrials.gov/study/NCT05383287
- Authors' proof-of-concept risk calculator, cited in the paper as "for demonstration purposes only": https://hfpef-outcome-prediction.shinyapps.io/hfpef_calculator/ — **transcribed verbatim from the retrieved full text; NOT independently fetched, so it is reproduced as the paper's own citation rather than as a link verified here.**

**Basis of this analysis: THE COMPLETE FULL TEXT — Introduction, Methods, Results, Discussion, all three tables and all figure legends, retrieved from PubMed Central. THE GRADE IS NOT CAPPED BY ACCESS.** **According to PubMed**, this is the record for [DOI 10.1093/ejhf/xuag056](https://doi.org/10.1093/ejhf/xuag056). Supplementary material (Tables S1–S12, Figures S1–S20, Supplemental Methods) is referenced throughout but was not served with the body; where something sits only in the supplement, this analysis says so.

**This is the first full text this collection has read in five weeks**, and the contrast with the previous four entries is worth stating plainly: having the Methods changes what can be said. Yesterday's entry was capped at 3/5 because the two decisive items sat in an unreadable Methods section. Today, every claim below is checkable against the paper.

**Both registrations were retrieved and read, per this collection's standing rule.** NCT02326324 is the UHSM Cardiovascular Magnetic Resonance study (observational, started 5 January 2015, target 10,000, "any adult patient undergoing clinically indicated CMR scanning"). NCT05383287 is TRAITS-HFpEF (observational, started 12 August 2022, target 1,250, recruiting from a specialist HFpEF clinic). **The two registrations account exactly for the paper's two recruitment routes — 807 patients via CMR and 85 via the clinic — and the dates reconcile with the stated window of 13 June 2016 to 21 May 2024.** This matters for section 4, where one registration turns out to answer a question the paper itself does not.

**Why this paper, today.** It was shelved on 31 December as a correction of this collection's own earlier mistake — it had been declined by genre five days before, which was wrong — and it sits in **the same issue of the same journal as entry 123**, approaching the same disease from the opposite direction. Entry 123 asked whether a model can detect HFpEF. This one asks whether HFpEF is one thing at all.

## 1. The Gist

Most papers that run a clustering algorithm report the clusters they found. **This one reports that it looked for clusters in 902 patients and there weren't any.**

Heart failure with preserved ejection fraction — HFpEF — is heart failure in someone whose heart still squeezes normally. It causes breathlessness, fatigue and swollen ankles, it is the most common kind of heart failure, and it is a mess to study, because the name was coined as an exclusion: it means "heart failure that isn't the other kind." So it sweeps together people with quite different problems.

**For about a decade the dominant hope has been that HFpEF is secretly several distinct diseases wearing one label.** Find the subtypes, the thinking goes, and you can treat each properly. Many papers have claimed to find them.

These researchers recruited **902 patients** over eight years, and measured far more than most studies do: medical history, blood tests, ECG, echocardiogram, detailed cardiac MRI — including scarring in the heart muscle and the fat around the heart — and DNA. Then they ran **three different clustering algorithms** to find the subtypes.

**All three failed.** One algorithm returned a single cluster — no subtypes at all. The other two produced clusters that fell apart when the analysis was rerun on resampled data. Section 5 explains exactly how they measured "fell apart", because that measurement is the whole paper.

So they tried something different. Instead of sorting patients into boxes, they used a method called **DDRTree** that lays patients out on a two-dimensional map shaped like a tree, where people with similar profiles sit near each other and the extremes sit at the branch tips. **No boxes — a landscape.** And that held up: rerun 1,000 times, the tree structure stayed put.

**What the map shows is the interesting part.** Two directions across it carry most of the variation:

**Going right**, patients have more heart muscle scarring, thicker heart walls, higher filling pressures, worse kidney function, more inflammation, more atrial fibrillation, higher levels of the blood marker NT-proBNP.

**Going down**, patients are heavier, have more fat around the heart, higher blood sugar and more diabetes.

**And the outcomes follow those directions — to different destinations.** Over a median of **6.8 years**, people further right were more likely to die of cardiovascular causes or be admitted for heart failure. People further down were more likely to be admitted for **infection**.

**Two different kinds of HFpEF, ending two different ways — and, crucially, you could not tell them apart from how ill they felt.** Symptom severity was spread evenly across the whole map. So was high blood pressure. So was previous heart attack. **How breathless someone is tells you almost nothing about which way their illness is heading.**

One more finding deserves its own sentence, because it is the piece entry 123 was missing. The researchers also compared their 902 patients against **902 people matched for age, sex, weight, kidney function, blood pressure, atrial fibrillation and diabetes** — people with the same baggage but without heart failure. **No single measurement separated the two groups.** What emerged was a profile spread across many features. Section 4 explains why that unglamorous result is more trustworthy than a clean one would have been.

**And the honest caveat the authors put in their own abstract and then qualify properly in the paper:** a genetic search turned up one signal, near a gene called CRACD. Section 5C explains why that finding is much weaker than it sounds — **including the fact, stated in the paper but not the abstract, that it failed to reach significance in the authors' own larger second analysis.**

## 2. Study Snapshot

**Design.** Prospective cohort with clustering, dimensionality reduction, competing-risks outcome modelling, a genome-wide association study, external validation, a sensitivity analysis and a matched case-control comparison. **Two registrations, both verified** (NCT02326324, NCT05383287).

**Derivation cohort.** **902 patients** with heart failure and ejection fraction ≥50%, recruited 13 June 2016 to 21 May 2024 at Manchester University NHS Foundation Trust — **807 through a clinical cardiac MRI service and 85 through a specialist HFpEF clinic.** Entry required European Society of Cardiology criteria: symptoms and/or signs of heart failure, NT-proBNP ≥125 pg/ml, and ejection fraction ≥50%. **Specific diagnoses were excluded** — congenital heart disease, Fabry disease, hypertrophic cardiomyopathy, amyloidosis, iron overload, acute myocarditis and stress-induced cardiomyopathy.

**Who they were.** Mean age **67 ± 12**; **481 (53.3%) male**; 830 (92%) white; hypertension 69.3%; diabetes 20.4%; atrial fibrillation 26.1%; previous heart attack 30.4%; median ejection fraction **62%** (IQR 56–68); median NT-proBNP **387 pg/mL** (IQR 196–894); mean BMI 29.5.

**Missing data.** **11% overall**, imputed by random forest. Highly correlated variables removed first.

**Clustering.** Three algorithms — DBSCAN, Gaussian mixture modelling, k-means — after factor analysis of mixed data. **Stability measured by mean Jaccard index over bootstrapped replicates.**

**Clustering results.** **DBSCAN returned ONE cluster.** Gaussian mixture: Jaccard **0.33, 0.54, 0.39, 0.65, 0.27** across 50 iterations. k-means: **0.60, 0.71, 0.40** across 1,000 iterations.

**DDRTree.** Internal validation over 1,000 iterations gave median Jaccard **0.84 (IQR 0.81–0.87)**.

**Outcomes.** From **NHS England** — not self-reported. Cardiovascular death, heart failure hospitalisation, renal hospitalisation or renal death, infection hospitalisation, cancer death. **Baseline data collection was blinded to outcomes.** Median follow-up **6.8 years (IQR 5.7–7.4)**.

**Events.** All-cause death **181 (20%)**; cardiovascular death **60 (6.7%)**; cancer death **43 (4.8%)**; heart failure hospitalisation **74 (8.2%)**; renal hospitalisation or death **28 (3.1%)**; infection hospitalisation **177 (19.6%)**. **Non-cardiovascular deaths were 121 of 181 — 66.9%, verifying the paper's statement that two-thirds of deaths were non-cardiovascular.**

**Outcome modelling.** Fine-Gray competing-risks models. **The reported dimension hazard ratios come from separate models using only Dimension 1 and Dimension 2 as covariates** — which, as section 4 notes, is the defensible choice. Per unit of Dimension 1: cardiovascular death **HR 1.80 (95% CI 1.32–2.46, P<.001)**; heart failure hospitalisation **HR 2.10 (1.55–2.84, P<.001)**; renal death or hospitalisation **HR 1.54 (1.09–2.19, P=.015)**. Per unit of Dimension 2: infection hospitalisation **HR 0.58 (0.46–0.75, P<.001)** — so risk rises as Dimension 2 falls. **The paper states explicitly that P-values were not adjusted for multiple comparisons across outcomes, given the exploratory nature of the analyses.**

**External validation.** **148 individuals** from UK Biobank with prior heart failure and ejection fraction ≥50% on MRI, identified by ICD-10 codes. Mean age 67.4 ± 6.6; **103 (69.6%) male**; median ejection fraction **56% (IQR 52–58)**. Tree stability Jaccard **0.82 (IQR 0.79–0.84)**. **The tree was a different shape but phenotype gradients were consistent.** **There were insufficient events for any outcome analysis — the paper says so.**

**Matched comparison.** **902 UK Biobank individuals without heart failure**, propensity-matched on age, sex, BMI, eGFR, hypertension, atrial fibrillation and diabetes. Median combined follow-up 5.9 years. **Annualised rates, HFpEF versus matched: cardiovascular death 1% vs 0.2% (5-fold); heart failure hospitalisation 1.2% vs 0.1% (12-fold); all-cause death 3% vs 0.7% (4.3-fold).** **DDRTree was applied blinded to heart-failure status.**

**Sensitivity analysis.** **1,154 patients** including ejection fraction 40–49%. Different tree shape, consistent pattern, Jaccard **0.75 (IQR 0.73–0.76)**.

**Genetics.** Genotyping in 486 derivation and 149 sensitivity individuals; after quality control **566 samples and 774,519 SNPs**, genotyping rate 99.85%. **The primary GWAS ran in 396 individuals.** One locus near **CRACD (rs114184876)** on chromosome 4 reached **P = 2.8 × 10⁻⁸** for Dimension 1, against a threshold of 5 × 10⁻⁸. **In the sensitivity cohort (532 genotyped), the same locus gave P = 6.8 × 10⁻⁶ and DID NOT reach genome-wide significance.** Analyses **restricted to European ancestry**.

**Risk calculator.** Proof-of-concept, 3-year risk of cardiovascular death or heart failure hospitalisation. **118 events. Optimism-corrected C-index 0.779. Integrated Calibration Index 0.022, E₉₀ 0.038, median calibration slope 0.94. Internally validated only**, and labelled in the paper "for demonstration purposes only."

**Patient involvement.** Two co-authors are patient representatives — **Pumping Marvellous** (a heart-failure charity) and the **British Society for Heart Failure Patient Advisory Panel**.

**Not in the body:** funding and competing interests were not in the retrieved text. The prespecified stability threshold for "meaningful" subgroups is not stated (see section 4).

## 3. How Strong Is This Evidence? (Grade 4 out of 5)

**This is the strongest paper this collection has graded in some weeks, and the reason is a quality that has nothing to do with statistics: the authors repeatedly report things that are against their own interest.**

**They published a negative result about a popular method.** Clustering HFpEF has been a research industry for a decade. A team with 902 deeply phenotyped patients could have produced clusters and a headline. They report that three algorithms failed, **with the stability numbers for each**, and then — this is the line that matters — they write that previous studies, **"including our own,"** had identified potential subgroups and that those subgroups were superficial. **They are publishing against their own back catalogue.**

**They reported calibration, not just discrimination.** The risk calculator comes with an **Integrated Calibration Index of 0.022, an E₉₀ of 0.038 and a calibration slope of 0.94** alongside its C-index of 0.779. Section 5B explains why that combination is rare and what it buys. Entry 123, in this very issue of this very journal, reported an AUC of 0.98 and no calibration at all.

**They stated their own multiplicity problem.** "Given the exploratory nature of these analyses, P-values were not adjusted for multiple comparisons across outcomes." Most papers let the reader discover that.

**They labelled their own risk calculator a demonstration**, said it was internally validated only, and said so both in the body and on the tool.

**They used the same yardstick on both methods.** The Jaccard index that condemned the clusters is the index that vindicated the tree. **One metric, one dataset, different answers** — that is what makes the negative result a finding rather than an assertion.

**And the design has genuine strengths beyond candour:** prospective recruitment under two verified registrations; **6.8 years** median follow-up; outcomes from **NHS England** rather than self-report; baseline collection **blinded to outcomes**; DDRTree applied **blinded to heart-failure status** in the case-control analysis; a sensitivity analysis in 1,154; and **comorbidity-matched controls** — the design entry 123 needed and did not have.

**So why 4 and not 5.** Three things, and the first two are the authors' own admissions.

**The external validation could not test what most needs testing.** With 148 people and too few events, it validated that DDRTree produces a stable tree in a second dataset and that some phenotype gradients recur. **It did not validate the outcome associations, the risk calculator or the genetics** — the paper states this. And the validation cohort differs materially from the derivation cohort: **69.6% male versus 53.3%, median ejection fraction 56% (IQR 52–58) versus 62% (IQR 56–68)** — a narrower, lower range, which the authors flag as limiting validation across the ejection-fraction spectrum. The tree was also **a different shape**.

**The genetic finding does not hold up, and the abstract does not convey that.** Section 5C works through it: a single locus, **n = 396**, clearing the threshold by a factor of **1.79**, which **failed to reach genome-wide significance in the authors' own larger sensitivity analysis (P = 6.8 × 10⁻⁶)**. The paper calls it exploratory and says larger samples are needed. **Both true, and both invisible to anyone reading only "GWAS revealed a locus near CRACD."**

**The selection bias is real and the authors name it.** 807 of 902 patients were recruited while having a **clinically indicated** cardiac MRI — the registration for that cohort confirms it enrols "any adult patient undergoing clinically indicated CMR scanning." People referred for cardiac MRI are not a random sample of HFpEF. The controls came from the **UK Biobank imaging sub-cohort**, a volunteer population. **Section 4 raises a measurement concern about that pairing that the paper does not address.**

**What keeps it at 4 rather than 3:** none of these undermine the central claim. **The finding that conventional clustering fails is established within this dataset on a stated metric, and the continuous structure replicated across two independent cohorts and a sensitivity analysis of 1,154.** The weak parts — genetics, risk calculator, outcome validation — are the parts the authors themselves label exploratory.

## 4. The Editor's Concerns

**First, the question this collection shelved the paper to ask, and the registry answers it better than the paper does.**

The pre-registered question was whether "did not identify meaningful subgroups" had an operational definition **set in advance**, because a negative result is only informative if the bar was fixed before the data were seen.

**The answer is split, and the split is worth stating precisely.** **The objective was prespecified: TRAITS-HFpEF (NCT05383287) registers "Identification of HFpEF phenotypes" as a secondary outcome, with the description that machine learning "will be implemented… to identify novel HFpEF phenotypes."** So the team registered the intent to look for phenotypes before looking. **But neither registration states a stability threshold, and the paper does not say what Jaccard value would have counted as "meaningful."** The numbers are reported and left to speak.

**That is weaker than prespecification, and stronger than it sounds, for a reason specific to this case.** **The missing threshold would matter most if the authors had an incentive to call a result negative. They had the opposite incentive.** A threshold set after the fact is a worry when it converts a null into a finding; here it would have had to convert a finding into a null, against the authors' own prior publications. **And the structural protection is the shared yardstick: whatever threshold you personally favour, the same index gave 0.27–0.71 for the clusters and 0.84 for the tree.** A reader can apply their own bar and get the same ordering.

**Second — and this is the paper's most valuable contribution to how you should read its neighbour — the control group is the one entry 123 needed.**

Entry 123, decoded three days ago from this same journal issue, reported an AUC of **0.98** for machine-learning detection of HFpEF. Its fatal flaw was that cases came from heart-failure research cohorts and controls from community screening, so the model separated **recruitment streams**, not HFpEF from other causes of breathlessness.

**This paper ran the comparison properly: 902 HFpEF patients against 902 individuals matched on age, sex, BMI, kidney function, hypertension, atrial fibrillation and diabetes — the same baggage, no heart failure.**

**And look what a fair comparison produces.** No single feature separates the groups. The authors state it directly: "rather than any one characteristic distinguishing HFpEF from its associated comorbidities, a spectrum of cardiac and systemic… characteristics was identified." **That is what a real signal looks like when the comparison is honest: a diffuse profile, not a clean line.** Read the two papers together and the lesson is hard to miss — **0.98 was not a better result than this one, it was a worse-controlled one.**

**Third, the concern this paper does NOT address, and it bears on exactly that comparison.**

**The cases were scanned in a hospital cardiac MRI service. The controls were scanned in UK Biobank's research imaging programme.** The authors flag selection bias in both populations, which is right, but **selection is not the only thing that differs between a clinical scanner and a research scanner: the acquisition protocols, the analysis pipelines and the laboratory assays differ too.**

**Two odds ratios look to me like they may be carrying some of that difference.** Albumin has an odds ratio of **0.03 per standard deviation** (95% CI 0.02–0.05) — an enormous effect for a routine blood protein, and albumin is precisely the sort of measure that shifts between a symptomatic hospital population and a healthy volunteer cohort, and between laboratories. Left ventricular ejection fraction has an odds ratio of **12.51** (7.65–21.51), **which is odd on its face, because both groups were selected to have ejection fraction ≥50%.** The authors note that supranormal ejection fraction is an increasingly recognised HFpEF phenotype, and that is a real phenomenon — but an effect that large, on the variable both groups were screened on, in data measured by two different imaging services, invites a harmonisation question the paper does not ask.

**This does not overturn the conclusion** — the conclusion is that no single feature separates the groups, which is robust to some measurement noise. **It does mean the individual odds ratios in Table 3 should not be read as clean biology.**

**Fourth, the outcome models — a concern I raised, checked, and found already handled.**

The Methods say the Fine-Gray models "included age, sex, hypertension, diabetes status, **and all the variables used to derive the tree**." With only **60 cardiovascular deaths**, a model with that many covariates would be badly overfitted, and that was my first worry on reading it.

**But the hazard ratios actually reported come from different models.** The Methods also say that "separate models for each outcome were constructed using **only the tree dimensions** as covariates," and those are the HRs in the Results. **Two covariates against 60 cardiovascular deaths is 30 events per variable; against 74 heart failure hospitalisations, 37; against 177 infection hospitalisations, 88.** Comfortable. **The thinnest is renal death or hospitalisation at 28 events — 14 per variable — and its confidence interval shows it (HR 1.54, 1.09–2.19, barely excluding 1, P = .015).**

**So the headline associations rest on the parsimonious models, which is the right choice, and I am recording that I checked rather than assumed.** The renal result is the one to hold loosely.

**Fifth, what "a unit of Dimension 1" actually means, which limits how the hazard ratios can be used.**

**Dimension 1 is not a measurement. It is a coordinate on a map that this algorithm drew from this dataset.** "HR 1.80 per unit increase in Dimension 1" is a real statistical statement about these 902 people, but **the unit has no external meaning** — you cannot measure a patient's Dimension 1 in clinic, and a DDRTree fitted to a different cohort produces a differently shaped tree with differently scaled axes, as happened in both the validation and the sensitivity analysis.

**The paper is not misusing this** — it presents the dimensions as a way of visualising and investigating heterogeneity, and builds its clinical tool from measured variables instead. **But a reader should not carry "HR 1.80" around as though it were a fact about a test.** What transfers is the qualitative pattern: cardiac-remodelling features travel with cardiovascular outcomes, metabolic features travel with infection.

**Sixth, briefly.** **11% missing data** imputed by random forest — reasonable and disclosed, though imputation on this scale can smooth genuine variation, and a clustering analysis is where such smoothing would matter most. **Genetics restricted to European ancestry**, and **92% of the derivation cohort was white**, so none of this is established for other populations. **Supplementary material was not served with the body**, so Tables S1–S12 and Figures S1–S20 — including the Manhattan plots, calibration plots and the full validation figures — were not inspected. **Funding and competing interests were not in the retrieved text.**

**Finally, credit where it is unusual.** **Two of the 30 authors are patient representatives**, from a heart-failure charity and a patient advisory panel. On a paper whose practical conclusion is that symptom severity is a poor guide to what is actually happening to a patient, having patients on the author list is not decoration.

## 5. Statistics Spotlight

Three ideas. The first is the one the entire paper turns on.

### A. The Jaccard index: how you prove a cluster isn't really there

**What it is.** When an algorithm sorts people into groups, it will always produce groups — that is what it was built to do. **The question is whether the groups are in the data or in the algorithm.** The test is resampling: take a random subset of your patients, rerun the algorithm, and see whether the same people end up together. The **Jaccard index** scores the overlap between the original group and the rerun group, from **0 (completely different people) to 1 (identical)**. Do it hundreds of times and average.

**How this paper applied it, and these numbers are the paper.**

**DBSCAN returned a single cluster** — it could not find any division to make.

**Gaussian mixture modelling** produced five clusters with mean Jaccard coefficients of **0.33, 0.54, 0.39, 0.65 and 0.27** across 50 iterations.

**k-means** produced three clusters at **0.60, 0.71 and 0.40** across 1,000 iterations.

**DDRTree's tree structure scored a median of 0.84 (IQR 0.81–0.87)** across 1,000 iterations.

**The conventional reading of this scale:** below about 0.5 a cluster is considered **dissolved** — it does not survive resampling. Roughly 0.6 to 0.75 indicates a **weak pattern**. Above about 0.85 is **stable**. **Seven of the eight conventional clusters fall at or below the weak band. Three of them are below 0.5.**

**Why the comparison is what makes this convincing.** The authors did not just report low numbers and assert failure. **They applied the identical metric to the method they ended up preferring, on the identical data, and it scored 0.84.** So a reader does not have to accept the authors' threshold — **whatever bar you set, the ordering is the same.** That structure is what separates a real negative result from a rhetorical one.

**The everyday version.** You think a crowd at a festival falls into natural friendship groups. To test it, you photograph the crowd, leave, come back an hour later, and photograph it again. **If the same people are standing together both times, the groups are real. If everyone has rearranged, you were seeing clumps in a continuous crowd.** The Jaccard index is how much the two photographs overlap.

**Watch out for:** **clustering papers that report clusters and no stability measure at all.** That is the common case. An algorithm given continuous data will hand you boxes, name them, and describe their characteristics, and the description will sound convincing because it was derived from real patients. **Ask what happened when the analysis was rerun on a resample.** If the paper does not say, you are looking at one draw from a process that might give different answers every time. And note the asymmetry: **a paper reporting low stability is telling you something it had every incentive to hide.**

### B. Discrimination tells you the ranking; calibration tells you the number

**What it is.** Two different questions about a risk model, and most papers answer only the first.

**Discrimination** asks: if you pick one person who had the event and one who didn't, how often does the model give the first a higher score? That is the **C-index** (or AUC). **0.5 is coin-flipping, 1.0 is perfect.**

**Calibration** asks something discrimination cannot: **when the model says 20%, do about 20 out of 100 such people actually have the event?** A model can rank people perfectly and still have all its numbers wrong — multiply every predicted risk by three and the C-index does not move at all.

**How this paper applied it.** The proof-of-concept calculator, built on **118 events**, reports an **optimism-corrected C-index of 0.779** — decent ranking, not spectacular. **And then it reports the calibration, in three forms: an Integrated Calibration Index of 0.022, an E₉₀ of 0.038, and a median calibration slope of 0.94.**

**Reading those.** The **Integrated Calibration Index** is the average gap between predicted and observed risk: **0.022 means the predictions are off by about 2.2 percentage points on average.** **E₉₀ is the gap for the worst-calibrated 90% of predictions: 0.038, about 3.8 points.** The **calibration slope** should ideally be 1; **0.94 is close, and slightly below 1 is the expected signature of mild overfitting** — the model's predictions are a touch too spread out, high risks slightly too high and low slightly too low.

**"Optimism-corrected" is doing real work in that C-index.** A model tested on the same data it was fitted to always flatters itself; optimism correction estimates that flattery (usually by bootstrapping) and subtracts it. **0.779 is the honest number, not the raw one.**

**Why this matters here specifically, and why it is worth the space.** **Entry 123, in this same issue of this same journal, reported an AUC of 0.98 and no calibration at all.** This paper reports a far more modest 0.779 **and** tells you how wrong the actual numbers are. **For any decision made on a predicted risk — whether to start a drug, whether to enrol someone in a trial — the calibrated 0.779 model is the more useful object.** Discrimination tells you who to worry about more; only calibration tells you how much to worry.

**The everyday version.** A weather forecaster who says "tomorrow is rainier than today" every single time it is in fact rainier has perfect discrimination and may still be hopeless — if he says 90% whenever he means 30%, you will carry an umbrella all summer. **Discrimination is getting the order right. Calibration is getting the number right. You need both, and papers usually report only the first.**

**Watch out for:** an impressive AUC quoted on its own. **Ask for the calibration**, and ask whether the discrimination figure is internally validated or optimism-corrected. **Also note what this paper says about its own tool: internally validated only, "for demonstration purposes only."** A well-calibrated model in its derivation cohort can still be badly calibrated everywhere else.

### C. What a genome-wide P-value buys you, and what it doesn't

**What it is.** A genome-wide association study tests hundreds of thousands of genetic variants, one at a time, against a trait. **Testing that many things guarantees some will look significant by luck**, so genetics uses a brutally strict threshold — conventionally **P < 5 × 10⁻⁸** — instead of the usual 0.05.

**Check that the threshold is right, first.** This study tested **774,519 SNPs**. A plain Bonferroni correction would be 0.05 ÷ 774,519 = **6.5 × 10⁻⁸**. **The threshold used, 5 × 10⁻⁸, is slightly stricter than that. So the multiple-comparison correction here is appropriate** — which is worth saying, because the pre-registered concern about this paper was precisely whether multiplicity had been handled. **It has.**

**Now the finding.** A locus near **CRACD** reached **P = 2.8 × 10⁻⁸** for Dimension 1.

**Put that in proportion three ways.**

**One: it clears the bar by a factor of 1.79.** Not comfortably — narrowly. Across 774,519 tests, the expected number of hits at least this strong by pure chance is 774,519 × 2.8 × 10⁻⁸ = **0.022**, so there is roughly a **2.2% chance** of seeing one this strong somewhere in the genome by luck alone. Low, but not negligible, and that is before anything else.

**Two: the sample was 396 people.** The paper is explicit: 566 samples passed quality control, and **the GWAS ran in the 396 who had tree dimension values.** Modern GWAS that produce reliable hits run in thousands to hundreds of thousands. **In 396 people, the only associations that can clear a genome-wide threshold are ones with implausibly large effects — or ones that got lucky.**

**Three, and decisively: it did not replicate in the authors' own data.** In the sensitivity cohort, with **532 genotyped individuals — more, not fewer — the same locus gave P = 6.8 × 10⁻⁶.** That is **136 times above** the genome-wide threshold. The paper reports this plainly, saying the locus "remained among the strongest associations… although it did not surpass the genome-wide significance threshold."

**And there is a subtler problem with the trait itself.** Dimension 1 is **not a measured quantity** — it is a coordinate produced by fitting DDRTree to a particular dataset. The sensitivity cohort produced a tree of **"different morphology."** So Dimension 1 there is **not strictly the same trait**, which makes the non-replication harder to interpret in either direction. **To the authors' credit, the dimension was defined before the genetic search** — they did not go hunting for a trait to fit a SNP — so the worst version of this problem does not apply.

**The authors handle all of this correctly.** They call the analyses exploratory, note that CRACD "has not previously been linked to cardiovascular biology," describe the mechanism as speculative, and say larger samples are needed. **The problem is the gap between the paper and the abstract.** "GWAS revealed a locus near CRACD associated with tree dimension one" is a true sentence that carries none of this, and the abstract is what most readers will see.

**The everyday version.** You check 774,519 lottery tickets for a pattern and find one that looks remarkable. The right response is not to celebrate — it is to **buy a second batch of tickets and see whether the pattern is still there.** These researchers did exactly that, and it wasn't. **They told you so. Most of the value in this section comes from their honesty, not their result.**

**Watch out for:** a single genome-wide hit in a small study, especially on a **derived** trait — a score, a cluster label, a coordinate — rather than a directly measured one. **Ask the sample size, ask whether it replicated, and ask whether the trait existed before the analysis.** Here the answers are 396, no, and yes.

## 6. Jargon Translator

**Heart failure with preserved ejection fraction (HFpEF)** — heart failure in someone whose heart still squeezes normally. Causes breathlessness, fatigue and swelling. **Named as an exclusion**, which is why it covers such different patients.

**Ejection fraction** — the proportion of blood the left ventricle pushes out per beat. Above 50% is normal. **Patients here had a median of 62%.**

**NT-proBNP** — a blood marker released by a stretched heart. Entry required ≥125 pg/ml; the median was 387.

**Cardiovascular magnetic resonance (CMR)** — cardiac MRI. Shows scarring, wall thickness and fat around the heart that echocardiography cannot.

**Extracellular volume (ECV)** — an MRI measure of **scarring (fibrosis)** in heart muscle.

**Pericardial fat** — fat around the heart, measured automatically from MRI here, with poorly segmented images excluded.

**Clustering** — algorithms that sort people into groups. **DBSCAN, Gaussian mixture modelling and k-means** are three different approaches; all three failed here.

**Jaccard index** — overlap between a group and the same group after rerunning on resampled data. **0 to 1. The paper's central measurement.**

**DDRTree** — a dimensionality-reduction method that maps patients onto a two-dimensional tree by similarity, with extremes at branch tips. **A landscape instead of boxes.**

**Dimension 1 / Dimension 2** — coordinates on that map. **Not measurements; they have no meaning outside the dataset that produced them.**

**Palette model** — the idea, borrowed from type 2 diabetes research, that a complex disease is a **mixture of processes present to different degrees in each person**, rather than a set of distinct subtypes.

**Fine-Gray competing-risks model** — survival analysis that accounts for the fact that a patient who dies of cancer can no longer die of heart failure. **Essential here, where two-thirds of deaths were non-cardiovascular.**

**Hazard ratio** — how much a risk multiplies per unit change. **HR 1.80 means 80% higher.**

**C-index** — ranking accuracy. **0.5 is chance, 1.0 is perfect; this model scored 0.779 after optimism correction.**

**Calibration / Integrated Calibration Index / E₉₀ / calibration slope** — whether predicted percentages match observed reality. **0.022, 0.038 and 0.94 here.**

**Optimism correction** — removing the self-flattery a model shows when tested on its own training data.

**GWAS** — scanning hundreds of thousands of genetic variants for association with a trait. **Uses P < 5 × 10⁻⁸ because of the number of tests.**

**Propensity-score matching** — building a comparison group matched on measured characteristics. **Matched here on age, sex, BMI, kidney function, hypertension, atrial fibrillation and diabetes.**

**Selection bias** — when who got into the study shapes the answer. **Acknowledged here: most patients were recruited while having a clinically ordered MRI.**

**Sensitivity analysis** — repeating everything under different assumptions. **Here, including patients with ejection fraction 40–49%.**

## 7. What You Can (and Can't) Say

**You can say** that in **902 prospectively recruited, deeply phenotyped HFpEF patients**, three conventional clustering algorithms **failed to produce stable subgroups** — one returned a single cluster, and the others gave Jaccard stability of **0.27 to 0.71** — while DDRTree produced a structure with stability of **0.84**, **measured by the same index on the same data.**

**You can say** that over a median **6.8 years**, position on that map tracked **different outcomes in different directions**: per unit of Dimension 1, cardiovascular death **HR 1.80 (1.32–2.46)** and heart failure hospitalisation **HR 2.10 (1.55–2.84)**; and infection hospitalisation rose as Dimension 2 fell, **HR 0.58 (0.46–0.75)**.

**You can say** that **symptom severity, hypertension and previous heart attack were spread evenly across the map** — so how ill a patient feels is a poor guide to their disease profile or their risk.

**You can say** that **two-thirds of deaths (121 of 181) were non-cardiovascular**, consistent with other observational HFpEF cohorts.

**You can say** that against **902 comorbidity-matched individuals**, no single characteristic separated HFpEF — a **profile** of cardiac and systemic features did — and that annualised cardiovascular death was **1% versus 0.2%**.

**You cannot say the genetic finding is established.** One locus, **n = 396**, clearing the threshold by a factor of 1.79, and **failing to reach genome-wide significance in the authors' own larger sensitivity analysis (P = 6.8 × 10⁻⁶)**. The authors call it exploratory. **Treat it as a lead.**

**You cannot say the outcome findings have been externally validated.** The 148-person validation cohort had **too few events for any outcome analysis** — the paper says so. What replicated was the tree's stability and some phenotype gradients.

**You cannot use the risk calculator for care.** **Internally validated only**, and labelled by its authors "for demonstration purposes only."

**You cannot treat "HR 1.80 per unit of Dimension 1" as a fact about a test.** Dimension 1 is a coordinate from this dataset's fit; a different cohort yields a differently shaped tree.

**You cannot generalise beyond the population studied.** **92% white**, genetics **restricted to European ancestry**, most recruited while having a clinically ordered cardiac MRI.

**You cannot read the individual odds ratios in the case-control table as clean biology.** Cases and controls were imaged by different services, and some effects — **albumin at 0.03, ejection fraction at 12.51 on a variable both groups were screened on** — are large enough to raise a measurement-harmonisation question the paper does not address.

## 8. Bottom Line for Your Life

**If you or someone close to you has been told they have heart failure with a normal pumping function, the most useful thing in this paper is also the most counterintuitive: how breathless you feel does not tell you much about what is actually happening.**

Symptom severity was spread evenly across the whole map. People at the high-risk end did not feel worse than people at the low-risk end. **That cuts both ways, and both are worth hearing.** If you feel relatively well, it does not establish that your heart is in good shape. **And if you feel dreadful, that is not evidence you are heading for a cardiac catastrophe** — it may reflect a metabolic and inflammatory pattern whose main risk turned out to be hospitalisation for infection.

**That second point has something practical attached to it.** In this cohort, patients who were heavier, with more fat around the heart and higher blood sugar, were at **increased risk of being admitted for infection or sepsis** — and **infection hospitalisation, at 177 patients, was more than twice as common as heart failure hospitalisation at 74.** Whatever else HFpEF care involves, **keeping up with vaccinations and taking infections seriously early is not a side issue for this group.** That is a reasonable thing to raise with your own doctor, who knows your situation.

**The broader reframing is genuinely useful, and it is a relief rather than a worry.** For a decade the research story has been "we need to find which *type* of HFpEF you have." **This paper's answer is that there probably aren't types — there are processes, present in different amounts in different people.** One person has more heart-muscle scarring and stiffening; another has more metabolic and inflammatory trouble; most have some of each. **So if you have read about HFpEF "subtypes" and wondered which box you fall in, the honest answer from the largest deeply phenotyped study of this question is: probably not a box.**

**What to do with the genetics: nothing.** A single signal near a gene called CRACD, in fewer than 400 people, that **did not hold up in the same team's larger follow-up analysis.** It is a research lead. There is no test, nothing to ask for, and nothing it would change.

**And the same for the risk calculator**, even though it is publicly accessible. Its own authors labelled it a demonstration, validated only within the group it was built from. **It is a proof of concept for researchers, not a tool for patients.**

**The one thing genuinely worth taking from this paper into a clinic appointment** is the question it makes askable: **not "how bad is my heart failure", but "what is driving mine — the stiffening-and-scarring side, the metabolic-and-inflammatory side, or both?"** On this evidence that distinction has more to do with what lies ahead than symptom severity does, and it is a question a cardiologist with your scans and blood results can actually engage with.

*This is education, not medical advice. Nothing here should change any treatment; these are questions to raise with the clinician who knows your case, not decisions to make from a paper.*

## Appendix: what the full text changed, the shelf's five questions, and status

**THE FULL TEXT WAS RETRIEVED, AND IT CHANGED THE APPRAISAL IN BOTH DIRECTIONS (556).** PMC13894893 served the complete body — Introduction, Methods, Results, Discussion, Tables 1–3 and all figure legends. **The first full text in five weeks, and a direct test of what the previous four entries' access caps were costing.** **The answer: the full text RAISED the grade on transparency and LOWERED it on the genetics, and neither movement was available from the abstract.** Reading only the abstract, "GWAS revealed a locus near CRACD associated with tree dimension one" reads as a positive finding; the body reveals **n = 396, a threshold cleared by 1.79x, and non-replication at P = 6.8e-06 in the authors' own LARGER sensitivity cohort.** Conversely the abstract gives no hint that the authors **reported the stability numbers for every failed cluster, disclosed their own unadjusted multiplicity, reported full calibration, labelled their risk tool a demonstration, and contradicted their own prior publications.** **SO THE LESSON IS NOT SIMPLY THAT FULL TEXT IS BETTER: IT IS THAT AN ABSTRACT COMPRESSES IN A PARTICULAR DIRECTION — it keeps the findings and drops BOTH the caveats and the candour. The previous four entries were capped correctly.**

**The shelf's five questions, written 2026-12-31, and how they fared — ALL FIVE ANSWERED, one of them better by the registry than by the paper.** **(1) WHAT DOES "DID NOT IDENTIFY MEANINGFUL SUBGROUPS" MEAN OPERATIONALLY, AND WAS IT PRESPECIFIED? ANSWERED, AND SPLIT — and the registry settles the half the paper does not (557). The criterion was JACCARD STABILITY OVER BOOTSTRAPPED REPLICATES: DBSCAN one cluster; Gaussian 0.33/0.54/0.39/0.65/0.27 over 50 iterations; k-means 0.60/0.71/0.40 over 1000. THE OBJECTIVE WAS PRESPECIFIED — NCT05383287 registers "Identification of HFpEF phenotypes" by machine learning as a secondary outcome — BUT NO STABILITY THRESHOLD WAS REGISTERED OR STATED. That is weaker than prespecification and stronger than it sounds, for a reason specific to this case: A POST HOC THRESHOLD IS A WORRY WHEN IT CONVERTS A NULL INTO A FINDING, AND HERE IT WOULD HAVE HAD TO CONVERT A FINDING INTO A NULL, AGAINST THE AUTHORS' OWN PRIOR PUBLICATIONS. And the structural protection is THE SHARED YARDSTICK: the same index gave 0.27-0.71 for the clusters and 0.84 for the tree, so a reader can apply their own bar and get the same ordering.** **(2) HOW WAS STABILITY ASSESSED? ANSWERED THOROUGHLY — Jaccard over bootstrapped replicates with ITERATION COUNTS REPORTED (50, 1000, 1000), which is exactly what most clustering papers omit.** **(3) THE n=148 EXTERNAL VALIDATION — HOW PRECISELY COULD IT DETECT A FAILURE TO REPLICATE? THE SHARPEST QUESTION, AND THE PAPER CONCEDES IT: "There were insufficient events in the external validation cohort to allow meaningful outcome analysis." So it validated TREE STABILITY (Jaccard 0.82) AND SOME PHENOTYPE GRADIENTS ONLY — not the outcome associations, not the risk calculator, not the genetics. The cohort also differs materially (69.6% vs 53.3% male; LVEF 56%, IQR 52-58, vs 62%, IQR 56-68) and THE TREE WAS A DIFFERENT SHAPE. Credit for stating it; the limitation stands.** **(4) THE GWAS — MULTIPLICITY AND TRAIT DEFINITION? MULTIPLICITY IS HANDLED CORRECTLY (5e-08 against 774,519 SNPs, slightly stricter than Bonferroni's 6.5e-08) AND THE DIMENSION WAS DEFINED BEFORE THE SEARCH, so the worst version does not apply. THE PROBLEM IS ELSEWHERE AND IT IS DECISIVE: n=396, and non-replication in the authors' own 532-genotyped sensitivity cohort.** **(5) THE COMORBIDITY-MATCHED COMPARISON IS THE DESIGN ENTRY 123 SHOULD HAVE USED — CONFIRMED, AND IT IS THE SHARPEST TEACHING PAIR THIS LIST HAS (558).**

**Arithmetic performed and verified.** **Deaths: 181 all-cause, 60 cardiovascular, so 121 non-cardiovascular = 66.9%, VERIFYING the paper's "two-thirds" claim.** **Events per variable, CHECKED RATHER THAN ASSUMED: the Fine-Gray models of record include age, sex, hypertension, diabetes AND every tree-derivation variable, which against 60 cardiovascular deaths would be badly overfitted — BUT THE REPORTED HRs COME FROM SEPARATE TWO-COVARIATE MODELS, giving 30, 37, 88.5 and 14 events per variable respectively. The headline associations therefore rest on the PARSIMONIOUS models, which is the defensible choice; THE RENAL RESULT AT 14 PER VARIABLE IS THE THINNEST AND ITS INTERVAL SHOWS IT (1.09-2.19).** **Annualised rate ratios: cardiovascular death 5.0-fold, HF hospitalisation 12.0-fold, all-cause death 4.3-fold.** **GWAS multiplicity worked explicitly: 774,519 SNPs; Bonferroni 6.46e-08; threshold used 5e-08 is STRICTER; expected chance hits at least as strong as 2.8e-08 = 0.022, about a 2.2% genome-wide probability.** **Jaccard bands applied: 7 of the 8 conventional clusters fall at or below the weak band and 3 are below the dissolution threshold of 0.5.**

**A CONCERN THE PAPER DOES NOT ADDRESS, RECORDED AS ORIGINAL TO THIS DECODE (559).** The authors flag SELECTION bias in both populations, correctly. **But cases were imaged by a hospital CMR service and controls by UK Biobank's research imaging programme, and SELECTION IS NOT THE ONLY THING THAT DIFFERS BETWEEN A CLINICAL AND A RESEARCH SCANNER — acquisition protocols, analysis pipelines and laboratory assays differ too.** **Two odds ratios look like they may carry some of that: ALBUMIN AT 0.03 per SD (0.02-0.05), enormous for a routine protein that shifts between symptomatic hospital and healthy volunteer populations and between laboratories; and LVEF AT 12.51 (7.65-21.51), which is odd on its face BECAUSE BOTH GROUPS WERE SELECTED ON LVEF >=50%.** Supranormal EF is a real recognised phenotype and the authors cite it, **but an effect that large, on the screening variable, across two imaging services, invites a harmonisation question the paper does not ask. THIS DOES NOT OVERTURN THE CONCLUSION — which is that NO SINGLE FEATURE separates the groups, and that is robust to measurement noise — BUT THE INDIVIDUAL TABLE 3 ODDS RATIOS SHOULD NOT BE READ AS CLEAN BIOLOGY.**

**A PROCEDURAL GAP IN THIS LIST'S OWN SCREEN, FOUND AND FIXED TODAY (560).** Today's landmark screen returned seven records this collection had already DECLINED, and the filter did not suppress them, reporting "0 already known". **Cause: the filter greps only `index.md` and `queue.md`, but DECLINE DECISIONS ARE RECORDED IN SUMMARY APPENDICES under `summaries/`. A `grep -r` over the whole `reading-list/` directory found all seven.** **So the declines ARE durably recorded — the record survives a container replacement, which was the worry — but the screen filter was reading too narrow a slice of it. STANDING FIX: THE SCREEN FILTER MUST GREP THE WHOLE `reading-list/` DIRECTORY, NOT TWO FILES.** Recorded because a silent filter failure wastes a re-assessment every day and looks like a clean screen while doing it.

**Landmark screen, 2026-12-30 to 2027-01-02.** 25 records at JuFo 3+, no conference abstracts, no null PMIDs. **Nothing displaced today's paper**, which is a full-text prospective study with retrievable registrations. Mostly reviews, editorials, forward-dated 2027 records, engineering papers and out-of-scope items; seven were previously declined (see above). **ONE GENUINELY NEW CANDIDATE FOR THE NEXT RESTOCK: PMID 43259038, "Beyond benchmark performance: safety, complexity stratification and methodological comparison...", *British Journal of Anaesthesia*, 2026-12-30 — thematically the natural companion to entry 124, whose whole finding is that a benchmark only finds the failures it asks about. Assess genre and licence at restock; BJA pieces of this shape are often correspondence.**

**Shelf status: THREE — restock is DUE at the next run (threshold two, and ticking (AT) leaves three, so the NEXT tick triggers it).** Order: **(AP)** sepsis triple-organ support (PMID 43240192, CLOSED); **(AU)** author-prestige bias (PMID 43231477, **PMC13900124 present but licence all-rights-reserved — the entry 119 situation, TEST THE BODY**); **(AR)** registration-to-publication linkage (PMID 43234281, CLOSED). **Next shelf labels continue (AV), (AW), ...** **RESTOCK NOTE CARRIED FROM YESTERDAY, AND TODAY CONFIRMS THE OTHER HALF OF IT: `is_open_access: true` predicts PERMISSION, NOT RETRIEVABILITY (550) — but A PMC IDENTIFIER, CONFIRMED IN THE METADATA `identifiers` FIELD, DELIVERED FULL TEXT TODAY EXACTLY AS PREDICTED. So the two signals are NOT equivalent: RECORD BOTH SEPARATELY WHEN SHELVING, AND WEIGHT THE PMC IDENTIFIER FAR MORE HEAVILY THAN THE LICENCE FLAG.**

**Watch items.** PM Heart (protocol PMID 42893738), quarterly. NCT04832594 (94). NCT06281769 (103). NCT06805162 (105 — prespecification UNRESOLVED). NCT04405557 (107). PMID 43147260 (108). 43156274 (109). 43177711 (110). ChiCTR2400086869 (111). 43212040 (112). 43199534 (113). 43199291 and NCT04053816 (114). 43185231 (115). 43228893, ChiCTR2300073307 and ChiCTR2600125858 (116). 43222198 (117). **43162642 (118) — and note that entries 118, 123 and 125 now form a THREE-PAPER SET on the same question.** 43129713 (119 — PROSPERO CRD420261306360 still unverified). 43161440 and ChiCTR2500115619 (120). 43234968 (121). **43239884 (122) — the temporal/dimensional benchmark pair with 124.** **41859834 (123) — NOW PAIRED WITH 125 AS THIS LIST'S SHARPEST CONTROL-GROUP LESSON: same journal, same issue, same disease, and the one with the honest control group reports a diffuse profile while the one without reports an AUC of 0.98. Also still watching 41861059, the abstract-less editorial.** 43098720 (124 — any reachable copy; release of the 10,000 cases and the grading rubric; a non-specialist comparator; whether later model versions close the spinal-cord-localisation gap). **PMID 41782360 (entry 125), NEW TODAY — watch for (a) WHETHER THE CRACD LOCUS IS EVER REPLICATED in an adequately powered cohort, which is the cleanest pending test on this list because the authors have already told us it failed once; (b) OUTCOME VALIDATION IN AN EXTERNAL COHORT WITH ENOUGH EVENTS, the gap the authors name themselves; (c) whether the risk calculator is ever externally validated, since it is publicly accessible and currently a demonstration only; (d) THE NAMED SUCCESSOR INITIATIVES — UK HFpEF, HeartShare and CAPTURE-HFpEF — which the authors cite as the studies designed to do this properly; and (e) TRAITS-HFpEF (NCT05383287) itself, RECRUITING to a target of 1250 with completion October 2029, so this analysis at n=902 is an interim look at a cohort still growing.** PMID 43180403 and 43224043 — two *Nature*-family corrections. PMID 43126993 (ORacle, 96) — next check **2027-03-17**.

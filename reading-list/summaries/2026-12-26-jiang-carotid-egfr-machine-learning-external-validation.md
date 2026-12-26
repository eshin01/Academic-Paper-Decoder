# The paper that disproved its own headline — and the logistic regression that beat the deep learning

**Entry 118 — decoded 2026-12-26**

Jiang W, Deng X, Liang N, Liu Y, Huang J, Yang H, Chen L, Zhang G, Jin D, Huang G.
"Interpretable machine learning models integrating estimated glomerular filtration rate for predicting carotid atherosclerosis: a multicenter study with independent external validation."
*Frontiers in Endocrinology* 2026;17:2031869.

Suining Central Hospital (coordinating centre), with the General Hospital of Southern Theater Command, the First Affiliated Hospital of Guangdong Pharmaceutical University, the Affiliated Hospital of Chengdu Medical College, and Northern Jiangsu People's Hospital.

**Verified source links**

- DOI: https://doi.org/10.3389/fendo.2026.2031869
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43162642/
- **Full text (used): https://pmc.ncbi.nlm.nih.gov/articles/PMC13847839/**

**Basis of this analysis: THE COMPLETE FULL TEXT** — Methods in full, both tables, all nine figures with their legends and reported statistics, the complete Results including the refitted-without-eGFR analysis, and the full Discussion and limitations. **According to PubMed**, this is the record for [DOI 10.3389/fendo.2026.2031869](https://doi.org/10.3389/fendo.2026.2031869).

**Link verification basis:** the PMC full text was retrieved directly and its identifier block returns PMID 43162642, PMC13847839 and DOI 10.3389/fendo.2026.2031869, with the title and author list matching. Publisher and resolver hosts are DNS-blocked here, so the PMC retrieval and the live PubMed record are the verification basis.

**Why this paper, today.** It was shelved on 2026-12-17 for a result this list has been circling for months: **on independent external validation in 9,093 people, plain logistic regression beat both the deep learning and the random forest.** It was also shelved because **the paper's own headline variable fails the paper's own test** — and the authors say so, in print, repeatedly.

## 1. The Gist

Carotid plaque — fatty build-up in the neck arteries — roughly doubles or triples the risk of ischaemic stroke and independently raises the risk of heart attack. Finding it early matters, but finding it means an ultrasound, and you cannot scan everybody. So the question is: **from a routine blood test and a blood-pressure cuff, can you tell who should be sent for the scan?**

This study took **31,727 people** who had a carotid ultrasound during a health check-up at **five Chinese tertiary hospitals**. It built three models from **15 routine measurements** — age, sex, blood pressure, BMI, glucose, four lipid measures, creatinine, kidney function and two diagnoses — and compared them. Four hospitals supplied the 22,634 people used for building. **The fifth hospital's 9,093 people were held out entirely**, never touching training or tuning.

**The first finding, and the one the shelf note flagged.** On that independent fifth centre: **deep learning 0.790, random forest 0.787, logistic regression 0.793.** The simplest model came out on top — and on nearly 32,000 people the difference, tiny as it is, was statistically significant in logistic regression's favour against both. The authors draw the right conclusion: performance "depends mainly on the amount of information carried by the features rather than on algorithmic complexity."

**The second finding is stranger and more admirable.** The paper's stated novelty is adding **eGFR** — estimated kidney filtration rate — to carotid plaque models, on the grounds that previous models neglected it. eGFR duly ranked **second of fifteen** by one importance measure and third by another.

**Then the authors rebuilt every model with eGFR deleted, and nothing happened.** Discrimination changed by **at most 0.002**, with all statistical tests comfortably non-significant.

**Why it added nothing is the most useful thing in the paper, and they explain it.** eGFR is not an independent measurement at all. Under the 2021 CKD-EPI equation it is **calculated from age, sex and creatinine** — and all three were already in the model. The model was handed a number and, separately, the three ingredients that number is made from. **It can use either and lose nothing.** As the paper puts it, "the 15-variable models contain eGFR together with its own arithmetic determinants."

**So a paper whose selling point is a new predictor reports, in its own abstract, that the predictor adds "limited incremental discrimination."** That is rare, and it is the reason this entry grades as well as it does.

## 2. Study Snapshot

**Design.** Multicentre **cross-sectional** study of health check-up attendees undergoing carotid ultrasound at five Chinese tertiary hospitals, January 2016 to April 2026.

**Participants.** 32,936 enrolled; 637 excluded by criteria (autoimmune disease, thyroid disease, prior carotid surgery or stenting) and **572 removed in data cleaning for missing or extreme values, leaving 31,727** — arithmetic this analysis confirmed. Age 18–80, mean 53.34 ± 11.07; **19,593 male (61.8%)**; 8,383 with hypertension (26.4%), 2,588 with diabetes (8.2%). **9,044 had plaque (28.5%)**.

**Split — and the shape of it is the point.** 22,634 from four centres formed the modelling set, randomly split 8:2 into **18,107 training and 4,527 internal validation**. **The 9,093 from the fifth centre were held out as independent external validation — held out BY SITE, not by random split.**

**Outcome.** Carotid plaque on ultrasound, defined as intima-media thickness ≥ 1.5 mm or a focal protrusion into the lumen ≥ 0.5 mm, read by experienced sonographers. **No CT or MR angiography gold standard.**

**Models.** Deep learning (multilayer perceptron, 15 inputs, two hidden layers of 64 and 32, ReLU, dropout 0.3, Adam, 100 epochs); random forest (200 trees, max depth 10, Gini splitting); logistic regression (L2 regularisation, C = 1.0, lbfgs). Python 3.11, scikit-learn 1.3.0, TensorFlow 2.13.0.

**Evaluation.** Three tiers: internal validation on the held-out 20%, 5-fold stratified cross-validation, and the independent fifth centre. **Discrimination (AUC), calibration (Brier score, intercept and slope by logistic recalibration) and clinical usefulness (decision curve analysis) were all assessed** — the full triad. Incremental value of eGFR by refitting each model on 14 variables and comparing **paired** AUCs with the DeLong test, plus continuous NRI and IDI. Importance by **both** Gini and SHAP.

**Internal validation (n = 4,527).** AUC 0.776 (0.762–0.790) deep learning, 0.772 (0.758–0.786) random forest, 0.771 (0.757–0.785) logistic regression. Five-fold cross-validation 0.782 ± 0.003, 0.781 ± 0.003, 0.783 ± 0.002.

**External validation (n = 9,093; plaque 2,351, 25.9%).** **AUC 0.790 (0.780–0.800) deep learning, 0.787 (0.777–0.798) random forest, 0.793 (0.783–0.803) logistic regression.** DeLong: logistic regression versus random forest P = 0.001, logistic regression versus deep learning P = 0.031, deep learning versus random forest P = 0.122.

**Classification at the default 0.5 threshold, externally.** Deep learning accuracy 0.777, precision 0.621, **recall 0.351**; random forest 0.756, 0.525, 0.572; logistic regression 0.747, 0.509, **0.635**.

**Calibration, externally.** Brier 0.153, 0.153, 0.152. Intercept and slope: **−0.067 / 0.837** (deep learning), **0.136 / 1.133** (random forest), **0.023 / 0.966** (logistic regression), against the ideal 0 and 1.

**Decision curve analysis.** Positive net benefit over treat-all and treat-none across threshold probabilities of roughly **5% to 60%**.

**Importance.** Gini: age 0.2616, **eGFR 0.1010**, fasting glucose 0.0794, pulse pressure 0.0712, systolic pressure 0.0633; creatinine sixth at 0.0630; **sex tenth at 0.0467**. Mean |SHAP|: age 0.097, **sex 0.038**, eGFR 0.031, fasting glucose 0.023, pulse pressure 0.019; creatinine no higher than eleventh.

**Incremental value of eGFR, externally.** ΔAUC **−0.0002** (deep learning, DeLong P = 0.971), **−0.0017** (random forest, P = 0.746), **+0.0003** (logistic regression, P = 0.907). Internal ΔAUCs +0.002, +0.001, −0.000, all P ≥ 0.829. Continuous NRI 0.027, −0.004, **−0.087**; IDI 0.002, −0.000, −0.000.

**Not reported:** smoking, alcohol, medication use (antihypertensive, lipid-lowering, glucose-lowering) and family history — all named by the authors as omitted. Funding and competing interests do not appear in the retrieved text.

## 3. How Strong Is This Evidence? (Grade 4 out of 5)

**What earns it, beginning with the thing that is genuinely unusual.**

**The paper tests and refutes its own headline claim, and publishes the refutation in its abstract.** The stated gap in the literature is that "existing models have not given sufficient weight to eGFR." The paper then refits every model without eGFR, finds ΔAUC ≤ 0.002, and writes in the abstract that this indicates "limited incremental discrimination beyond conventional predictors, which include the determinants of eGFR itself (age, sex, and creatinine)." **Most papers would have reported the importance ranking and stopped.**

**The external validation is held out by site, which is the version that tests anything.** A random 80:20 split tests whether a model works on more of the same people. **Holding out an entire hospital tests whether it works somewhere else** — different machines, different sonographers, a different catchment. The external cohort was demonstrably different: younger (50.89 against 54.32 years), more male (66.1% against 60.0%), lower plaque prevalence (25.9% against 29.6%).

**It reports the full triad: discrimination, calibration AND decision-curve analysis.** This list has repeatedly marked papers down for reporting discrimination alone. Here all three are present and the calibration is genuinely good — slopes 0.84 to 1.13 against an ideal of 1.

**The screening threshold was chosen on the internal set and applied unchanged to the external set.** A threshold is a parameter, and tuning it on the test data is a quiet form of cheating. They did not.

**It uses the paired DeLong test for nested models, which is the correct tool** — see section 5B — and reports NRI and IDI alongside.

**It reports standardized mean differences next to P values, and says why:** "because of the very large sample size (n = 31,727), even trivially small between-group differences reach conventional statistical significance." **It also chose summary statistics from histograms and quantile plots "rather than on the Shapiro–Wilk P value alone,"** for the same reason. Both are exactly right and both are commonly got wrong.

**And two statements of unusual care.** The SHAP dependence plot shows a correlation of **r = −0.938** between eGFR and its own SHAP values, which a careless reader would take as an enormous effect. The paper states that this "quantifies the shape of the fitted model response and should not be read as an association between eGFR and plaque risk." Likewise the age × eGFR interaction is called **hypothesis-generating** because "age enters the CKD-EPI equation directly, [so] the co-occurrence of low eGFR and advanced age is partly expected by construction."

**What holds it to a 4.**

**The title and most of the text say "predicting" for a design that predicts nothing.** Section 4 sets this out.

**Smoking is missing**, which for an atherosclerosis model is not a minor omission — and the authors concede the gap "likely contributes to the modest discrimination achieved."

**The external validation outperformed the internal validation, and the paper notes this without explaining it.** Section 4 offers the likely reason, which is not flattering.

**And the abstract's conclusion still leads with "showed good predictive performance and cross-center generalizability"** before reaching the null — so a reader who stops after one sentence takes away the opposite of the paper's most important finding.

**A 4 means: believe the external validation, believe the calibration, believe that eGFR adds nothing and that the simple model is as good as the complicated ones — and read "predicting" as "detecting," because that is what was measured.**

## 4. The Editor's Concerns

**First: this is not prediction. It is detection, and the title says otherwise.**

The design is **cross-sectional**: the blood tests and the carotid ultrasound happened at the same visit. **Nothing is being predicted about the future.** The model estimates whether plaque is present *now* from cheap measurements taken *now*.

**That is a perfectly good and useful thing to do** — it is triage, deciding who gets the scan — and the paper's decision-curve analysis is framed in exactly those terms, "to select participants for confirmatory assessment." **That framing is correct and is more honest than the title.**

**To the authors' credit, the limitation is stated three times**: in the abstract's conclusion ("because of the cross-sectional design, these findings indicate associations rather than causal relationships"), in the first limitation ("reverse causation cannot be excluded, and prospective cohort studies are needed to test whether a reduced eGFR predicts incident carotid plaque"), and in the Conclusions.

**But the title, the stated aim and the phrase "prediction model" throughout all say "predicting."** A reader skimming the title would reasonably believe this tells you who will develop plaque. **It tells you who already has it.** The distinction matters for the kidney finding in particular: "low eGFR predicts future plaque" and "low eGFR travels with existing plaque" are different claims, and only the second is supported — reverse causation, where established vascular disease impairs the kidneys, is exactly as compatible with these data.

**Second: converting the headline AUC into people changes how it reads.**

An AUC of 0.79 sounds respectable. **At the paper's own proposed screening operating point — threshold 0.33, chosen on the internal set and applied unchanged — here is what happens to 9,093 people**, derived from the reported recall, precision and prevalence:

- **2,868 are sent for a confirmatory ultrasound, 31.5% of everyone.**
- **1,460 of the 2,351 plaque carriers are found.**
- **891 plaque carriers are missed — 37.9% of them.**
- **1,408 people with no plaque get an unnecessary scan.**

**So a screening programme on this model still misses more than a third of the people it is looking for, and about half of everyone it scans turns out not to need it.** The paper is honest about the trade-off and argues reasonably that for stroke prevention a missed case costs more than an unnecessary ultrasound. **But the plain figures are worth having**, and they also raise the obvious competitor: with plaque prevalence at 25.9% and carotid ultrasound being cheap, quick and harmless, **scanning everybody is a real alternative.** The decision-curve analysis shows the model beating treat-all only above a threshold probability of about 5% — meaning the model earns its place only where you are unwilling to accept roughly 19 unnecessary scans per plaque found. **Where scanning is cheap enough, just scan.**

**Third: at the default threshold the deep learning model is unusable, and the paper says so.**

At 0.5, deep learning achieved recall 0.351 — **it misses 1,526 of 2,351 plaque carriers, 64.9%.** The authors call this "unacceptable for screening," which is correct. **It is worth noticing what produced it:** a model with the highest accuracy (0.777) and the highest precision (0.621) of the three, which on those two numbers alone looks like the best model. **Accuracy is a near-useless summary when 74% of the sample is negative** — a model that said "no plaque" to everyone would score 0.741.

**Fourth: the external validation beat the internal validation, which is the wrong direction, and the explanation is not given.**

Internal AUCs were 0.771–0.776; external were 0.787–0.793. **Models normally degrade when moved.** The paper notes the result and treats it as reassuring — "comparable to, or even slightly better than."

**The likely reason is less reassuring, and it is a case-mix effect.** Age is by far the dominant predictor, with a Gini importance of 0.2616, more than two and a half times the next variable. **The external cohort has a wider spread of age: standard deviation 11.24 against the modelling set's 10.84.** AUC is not a property of a model alone — it is a property of the model *and* the population's case mix. **A population more spread out on the dominant predictor is intrinsically easier to rank**, because more of its pairs are easy calls. So part of the external "improvement" may reflect a more favourable case mix rather than better performance.

**Stated as a derived hypothesis rather than a finding**, since the per-cohort age distributions needed to test it properly are not fully reported. But the paper offers no explanation at all for an anomaly in its own results, and a reader should not take external-beats-internal as evidence of robustness without one.

**Fifth: smoking is absent from a cardiovascular risk model.**

The 15 variables contain no smoking status, no alcohol, no medication use and no family history. **Smoking is among the strongest modifiable risk factors for atherosclerosis**, and its absence is a substantial gap for a model whose purpose is cardiovascular primary prevention.

**The authors name all four omissions** and make the right inferences: that their absence "leaves residual confounding, may have biased the feature-importance rankings (for example, treated hypertension and diabetes are partly captured by the blood pressure and glucose values), and likely contributes to the modest discrimination achieved." **That last clause is an unusually direct admission.** The limitation stands at full strength, and so does the credit for naming it.

**Sixth, recorded more briefly.** The reference standard is **ultrasound alone, with no CT or MR angiography**, operator-dependent and able both to miss plaque and over-stage intima-media thickening — acknowledged, with the misclassification argued to be non-differential. **Complete-case analysis** removed 572 participants (1.8%) whose missingness cannot be shown to be random — acknowledged. The population is **health check-up attendees at five tertiary hospitals**, which is a self-selected, comparatively healthy and comparatively wealthy group; generalisation to primary care is left to future work. And **funding and competing-interest statements do not appear in the retrieved text**, so sponsorship is recorded as unresolved rather than inferred.

## 5. Statistics Spotlight

Three ideas. The first is the most transferable thing this paper teaches.

### A. A variable can be "important" and add nothing — importance and incremental value are different questions

This paper runs the cleanest demonstration of this that a reader could ask for.

**eGFR ranked second of fifteen variables** by Gini importance (0.1010, behind only age at 0.2616) and third by mean |SHAP| (0.031). On an importance chart it looks like a major predictor.

**Then the authors deleted it and rebuilt every model. Discrimination changed by at most 0.002**, with DeLong P values of 0.971, 0.746 and 0.907.

**Why both things are true at once.** The two measures answer different questions.

- **Importance asks: inside this fitted model, how much does the machinery lean on this column?** It is measured with the variable present.
- **Incremental value asks: if I take this column away, what do I lose?** It is measured by removing it.

**Those come apart whenever a variable is redundant with others in the model** — and here the redundancy is not statistical but arithmetic. **Under the 2021 CKD-EPI equation, eGFR is calculated from age, sex and creatinine. All three are also in the model.** So the model was given a number together with the recipe for that number. It leans heavily on eGFR because eGFR is a convenient summary of three useful things — and loses nothing when eGFR goes, because the three useful things are still there.

**The everyday version.** You are given a shopping list with "total cost" on it, alongside the price of each item. Ask which entry the arithmetic uses most and "total cost" wins easily. Delete it and you lose nothing: you can add the prices back up. **It was important and it was redundant, and those are compatible.**

**Watch out for:** feature-importance charts and SHAP plots offered as evidence that a variable *matters clinically*. They are evidence about the model, not about the world. **The question "does this variable earn its place?" is answered only by removing it and seeing what happens** — a refit, a ΔAUC, an NRI, an IDI. The two are routinely conflated, and the conflation is how a redundant variable becomes a paper's selling point. **This paper does the refit and reports against itself, which is why the point is teachable from it at all.**

**And a bonus from the same analysis: the two importance measures disagreed, informatively.** **Sex ranked second by SHAP and tenth by Gini. Creatinine ranked sixth by Gini and no higher than eleventh by SHAP.** The paper explains why, correctly: Gini importance counts impurity reduction at tree splits and therefore **favours variables offering many places to split**, which penalises a binary variable like sex; mean |SHAP| is an average contribution per individual prediction. **Two "importance" rankings of the same model can disagree sharply because they are measuring different things, and neither is the clinical answer.**

### B. The paired test, and why comparing two confidence intervals is the wrong move

To test whether eGFR added anything, the authors compared each model against itself-minus-eGFR using the **DeLong test on paired AUCs**. That choice is worth unpacking because the tempting alternative is wrong.

**The tempting alternative.** Deep learning with eGFR scored 0.789; without eGFR, 0.789. Their confidence intervals overlap almost entirely. Does the overlap prove no difference? **No — and overlap would not prove it even if the difference were real.**

**Why.** Those intervals describe each AUC's uncertainty **separately**, as if the two numbers came from different studies. They did not. **The same 9,093 people were scored by both models, and the two models share fourteen of fifteen variables.** When a person is easy to classify, both models get them right; when hard, both struggle. **The two AUCs rise and fall together**, so most of the uncertainty in each is uncertainty they share — and shared uncertainty cancels when you look at the difference.

**The paired test uses that.** DeLong compares the two models *on the same patients*, accounting for the correlation, and tests the **difference** directly. **It is far more sensitive than eyeballing two intervals** — which is precisely why its null here means something.

**The everyday version.** Two judges score the same 100 gymnasts. Each judge's average score has a wide confidence interval, because gymnasts vary. **But if you want to know whether the judges disagree, you compare them routine by routine, not average against average.** The gymnast-to-gymnast variation is common to both and washes out.

**Watch out for:** "the confidence intervals overlap, so there's no difference" — a mistake this list has flagged before, and the inverse of the error here. **In paired data, overlapping intervals are not evidence of no difference, and non-overlapping intervals are not required for a real one.** Ask for the test on the difference.

### C. A large sample makes trivial differences significant AND makes true nulls precise — this paper shows both

The same 9,093 people produced two results that look contradictory and are not.

**A trivial difference reached significance.** Logistic regression 0.793 against deep learning 0.790: **DeLong P = 0.031.** Against random forest 0.787: **P = 0.001.** So plain logistic regression *significantly* beat both machine-learning models — **by 0.003 and 0.006**, differences no patient would ever notice. The paper says so: "the AUC values were very close and the actual effect size was very small."

**A genuine null was pinned down.** eGFR in versus out: **ΔAUC ≤ 0.002, all P ≥ 0.746.**

**Both come from the same large n, and the reason is the same.** A big sample narrows the uncertainty around any estimate. **Narrow uncertainty means a tiny real difference clears the significance bar — and it also means a genuine absence of difference can be confidently established rather than merely unproven.**

**The distinction that matters: an informative null versus an uninformative one.** A small study finding "no significant difference" usually means *we could not tell* — the uncertainty was too wide to exclude anything. **Here, with 9,093 external participants and 2,351 events, the study can resolve AUC differences of roughly 0.01, so a ΔAUC of 0.002 is not "we couldn't tell" but "we looked carefully and there is nothing there."** That is a positive finding stated as a null.

**The everyday version.** Weighing two apparently identical bags of flour. **A bathroom scale saying "both 2 kg" tells you almost nothing** — it could not detect a 50-gram difference. **A laboratory balance saying "both 2.000 kg" tells you they really are the same.** Same null, completely different information content, and the difference is the precision of the instrument.

**Watch out for, in both directions.** With a very large sample, **stop reading P values as importance and read effect sizes** — which is exactly why this paper reports standardized mean differences next to its P values and says so explicitly. And when a paper reports "no significant difference," **ask how precisely it could have detected one**: a null from a big, well-powered comparison is strong evidence of absence, while a null from a small one is usually no evidence at all.

## 6. Jargon Translator

**Carotid atherosclerosis / plaque** — fatty deposits in the neck arteries supplying the brain. Defined here as intima-media thickness ≥ 1.5 mm or a focal protrusion ≥ 0.5 mm into the vessel.

**Subclinical** — present and detectable but causing no symptoms yet.

**eGFR (estimated glomerular filtration rate)** — a measure of kidney filtering capacity. **Not measured directly: calculated from age, sex and creatinine.** That calculation is the hinge of this paper.

**CKD-EPI 2021 equation** — the current race-neutral formula for computing eGFR from those three inputs.

**Creatinine** — a muscle waste product cleared by the kidneys; the blood measurement eGFR is built from.

**Pulse pressure** — systolic minus diastolic blood pressure; a marker of arterial stiffness.

**Cross-sectional** — everything measured at one visit. **Shows what travels together, not what comes first.**

**External validation** — testing on data not used in building. **Held out by site here, which is stronger than a random split.**

**AUC** — ranking accuracy; 0.5 is chance. **Recall (sensitivity)** — the share of true cases found. **Precision** — the share of flagged cases that are real. **Accuracy** — the share of all calls that are right, **which is misleading when one group dominates.**

**Brier score / calibration slope and intercept** — whether predicted probabilities are *true*; ideal slope 1, intercept 0.

**Decision curve analysis** — whether using a model beats testing everyone or no one, across the range of how much you care about misses versus false alarms.

**DeLong test** — compares two AUCs on the same patients, accounting for their correlation. **NRI / IDI** — whether adding a variable moves people to better risk categories.

**Gini importance / SHAP** — two different measures of how a model uses a variable. **Neither answers whether the variable earns its place.**

## 7. What You Can (and Can't) Say

**You can say:** in 31,727 health check-up attendees across five Chinese hospitals, models built from 15 routine measurements identified existing carotid plaque with an AUC of about 0.79 at an entirely independent fifth centre, with good calibration and positive net benefit across plausible screening thresholds.

**You can say — and it is the headline —** that **plain logistic regression matched and marginally beat both the deep learning and the random forest on external validation (0.793 against 0.790 and 0.787)**, and that performance therefore "depends mainly on the amount of information carried by the features rather than on algorithmic complexity."

**You can say** that **adding eGFR changed discrimination by at most 0.002** and that the authors explain why: eGFR is computed from age, sex and creatinine, all already in the model.

**You cannot say** this predicts who will develop plaque. **It is cross-sectional** — it detects plaque already present, and reverse causation is equally compatible with the kidney finding.

**You cannot say** eGFR is a validated new predictor of carotid atherosclerosis. **The paper's own analysis says it is not**, and the authors write that its importance ranking "should be interpreted within the jointly fitted model rather than as evidence of an independent effect."

**You cannot say** a 0.79 AUC makes this ready to screen with. **At the proposed operating point it misses 37.9% of plaque carriers and sends 1,408 people without plaque for an unnecessary scan** — and the authors state that prospective validation is required first.

**You cannot say** the deep learning model was the best because it had the highest accuracy and precision. **At the default threshold it missed 64.9% of plaque carriers**, which the authors call unacceptable for screening.

**You cannot say** the external result proves robustness. **It exceeded internal validation, the wrong direction**, and the most likely explanation — a wider age spread in a cohort where age dominates — is a case-mix effect rather than better performance.

**You cannot say** smoking was accounted for. **It, alcohol, medication use and family history were all omitted**, and the authors say the omission probably contributes to the modest discrimination.

## 8. Bottom Line for Your Life

**If you are told your kidney function is "mildly reduced" and worry what that means for your arteries:** this study found that people with lower eGFR were more likely to have carotid plaque — **and then found that knowing the eGFR told you nothing you did not already know from age, sex and creatinine.** That is not a reason to ignore kidney function; it is a reason not to treat the eGFR number as separate news. It is a summary of things already on your chart.

**The habit worth stealing, and it applies well beyond medicine:** when something is presented as an *important* factor — in a model, a report, a dashboard — **ask what happens if you take it away.** Importance rankings describe how a calculation leans; they do not show that a factor adds anything. The test is removal. **In this paper the headline variable ranked second of fifteen and, on deletion, cost nothing at all** — because it was arithmetic built from three numbers the model already had.

**And the one for reading AI headlines:** here the plain, decades-old statistical method **beat** the neural network and the random forest, on nearly 32,000 people, at an independent hospital. **When a problem's information lives in fifteen routine numbers, there may be nothing for a more complicated method to find.** The authors put it well — performance depended on the information in the data, not the sophistication of the algorithm. **That is worth remembering the next time "AI-powered" is offered as a reason to trust a prediction.**

*This is education, not medical advice. Questions about your arteries, your kidneys or whether you need a scan belong with you and your own doctor.*

## Appendix: verification, the pre-registered questions, a resolved editorial plan, landmark screen, restock, and status

**Verification performed and fully passed.** Cohort arithmetic reproduces exactly: 32,936 − 637 − 572 = 31,727; 9,044 + 22,683 = 31,727; 22,634 + 9,093 = 31,727; 18,107 + 4,527 = 22,634; 2,351 + 6,742 = 9,093. **And a complete internal-consistency check on the external results: rebuilding each model's confusion matrix from its reported recall, precision and the 25.9% prevalence reproduces ALL THREE reported accuracies exactly — 0.7768 against 0.777, 0.7555 against 0.756, 0.7473 against 0.747 — and the stated "confirmatory ultrasound rate" of 31.6% at threshold 0.33 (derived 31.5%), and the description of deep learning missing "approximately two thirds" at the default threshold (derived 64.9%).** The reported figures are mutually consistent throughout. **The conversions to people, the case-mix explanation for external exceeding internal, and the importance-versus-incremental-value framing were derived here and are not stated in the paper, though every input is.**

**The five pre-registered questions, answered.** **(1) Does the cross-sectional admission survive the abstract's framing? PARTLY — stated three times by the authors, but the title, the aim and the phrase "prediction model" throughout all still say "predicting," and the abstract's conclusion leads with "good predictive performance" before reaching the null.** **(2) Prevalence and confusion matrix: ANSWERED — 25.9% externally, and at the proposed operating point the model scans 31.5% of everyone, finds 1,460 of 2,351 carriers, misses 891 and sends 1,408 unnecessarily.** **(3) Informative or underpowered null? INFORMATIVE — with 9,093 participants and 2,351 events the study resolves AUC differences of roughly 0.01, so ΔAUC ≤ 0.002 is evidence of absence, not absence of evidence; the paired DeLong test was the correct instrument and the contrast with entry 109's underpowered null is now teachable from the pair.** **(4) What does an importance ranking mean when the variable adds no discrimination? ANSWERED, and it became this entry's central lesson — importance is measured with the variable present, incremental value by removing it, and eGFR is arithmetically derived from three variables already in the model.** **(5) Is net benefit positive where a clinician would operate? YES, from about a 5% threshold probability upward — but that also means the model beats scanning everybody only where you would refuse roughly 19 unnecessary scans per plaque found, which for a cheap, harmless test is a real competitor the paper does not weigh.**

**A pre-registered editorial plan resolved itself, recorded for consistency.** The shelf entry noted that **(AH) and (AC) taught the same lesson** — machine learning failing to beat logistic regression — and instructed that if shelf pressure ever required dropping one, **drop (AC)**, and that if both were decoded, **(AH) should go first** so (AC) read as the small-sample echo. **(AC) was withdrawn from the shelf on 2026-12-18 and never decoded**, so the contingency executed independently and the ordering instruction is moot. **The reasoning held up: (AH) delivered the lesson on 31,727 participants with site-held-out validation, against (AC)'s 835 with a 167-patient test set.**

**Landmark check, 2026-12-19 → 12-26 — THIRTY records reviewed, nothing displaced today's paper.** The screen was run through the fallback database again, since the primary search tool's date filtering and sorting were found broken yesterday and no fix is known; **the fallback's date filter worked correctly, returning records in the expected range.** Seventeen records were already in the index or queue from previous screens. Newly reviewed and declined by genre, being reviews, editorials or methods papers: 43240627 (ophthalmology generalisability review — thematically close to this list's transportability thread but a review), 43233552, 43240384. Declined by subject as chemistry or device engineering: 43215242. Declined as too narrow or preliminary: 42982569 (corneal endothelium assessment), 43235991 (explicitly a proof of concept), 41921567 and 41740597 (clustering and phenotyping rather than evaluation). **Declined by subject despite being a genuine randomised controlled trial: 42619534, "Clinical Impact of Rapid Molecular Diagnosis of Bloodstream Infections," which is molecular diagnostics rather than medical AI and therefore outside scope — recorded explicitly so the decision is not revisited.**

**Restock performed, and a notable feature of this week's pool recorded. THE SHELF REACHED TWO after today's tick, which is the restock threshold, so licences were checked on the four strongest candidates — AND ALL FOUR CAME BACK CLOSED ACCESS WITH NO PMC COPY**: 41859834 (Oxford/ESC, "All rights reserved"), 43240192 (Elsevier, "All rights reserved"), 42957281 (BMJ, "No commercial re-use"), 42452786 (Wolters Kluwer, "All rights reserved"). **That is the first time a whole restock pool has been uniformly closed**, and it is worth recording as a fact about this week's literature rather than a tool problem — the licence check worked and returned four definite answers. **Two were shelved anyway, marked CLOSED and EXPECT ABSTRACT-ONLY, with the preprint lookup mandatory at decode, since entry 113 showed a preprint can rescue a closed paper and entries 115, 116 and 117 showed the lookup returning a verified "no preprint exists."**

**Shelf status: FOUR.** Order: **(AD)** the LLM exercise-prescription review (PMID 43129713), which **goes next**; then **(AA)** RaDaR (PMID 43161440), **(AO)** the HFpEF machine-learning-versus-traditional-scores comparison (PMID 41859834), and **(AP)** the sepsis triple-organ-support model with external validation (PMID 43240192).

**Watch items.** PM Heart (protocol PMID 42893738), quarterly. NCT04832594 (94). NCT06281769 (103). NCT06805162 (105 — prespecification UNRESOLVED). NCT04405557 (107). PMID 43147260 (108). 43156274 (109). 43177711 (110). ChiCTR2400086869 (111). 43212040 (112). 43199534 (113). 43199291 and NCT04053816 (114). 43185231 (115). 43228893, ChiCTR2300073307 and ChiCTR2600125858 (116). 43222198 (117). **PMID 43162642 (entry 118), NEW TODAY — watch for the prospective cohort the authors say is needed to test whether reduced eGFR predicts INCIDENT plaque, which is the study that would convert this from detection to prediction; low priority, since the paper's own analysis predicts it will find little.** **PMID 43180403** and **PMID 43224043** — two *Nature*-family corrections to prominent medical-AI papers. **PMID 43126993** (ORacle, 96) — next check 2027-03-17.

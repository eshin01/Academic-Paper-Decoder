# The model that "failed to transport" to Bangladesh — except a model trained there did no better

**Entry 117 — decoded 2026-12-25**

Diatlov D, Shaw GM, Wong RJ, Wilson K, Hawken S, Chan K, Saha SK, Islam MS, Kaforau LM, Jelliffe-Pawlowski LL, Druzin ML, Aghaeepour N, Stevenson DK, Maric I, et al.
"Neonatal Metabolic Signatures of Small-for-Gestational-Age Birth and Preeclampsia."
*JAMA Network Open* 2026;9(12):e2650031.

Stanford University School of Medicine, with the Children's Hospital of Eastern Ontario Research Institute, the Ottawa Hospital Research Institute, and the Child Health Research Foundation, Dhaka.

**Verified source links**

- DOI: https://doi.org/10.1001/jamanetworkopen.2026.50031
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43222198/
- **Full text (used): https://pmc.ncbi.nlm.nih.gov/articles/PMC13894240/**

**Basis of this analysis: THE COMPLETE FULL TEXT** — Methods, all five figures with their calibration statistics and coefficient panels, the complete Results including the Bangladesh- and Canada-trained models, the full Discussion and the limitations list. The eight supplementary tables and nine supplementary figures were not retrievable and are flagged where they matter.

**Link verification basis:** the PMC full text was retrieved directly and its identifier block returns PMID 43222198, PMC13894240 and DOI 10.1001/jamanetworkopen.2026.50031, with the title and author list matching. Publisher and resolver hosts are DNS-blocked here, so the PMC retrieval and the live PubMed record are the verification basis. **According to PubMed**, this is the record for [DOI 10.1001/jamanetworkopen.2026.50031](https://doi.org/10.1001/jamanetworkopen.2026.50031).

**A licence note worth recording, because it resolved a flagged uncertainty.** This paper was shelved on 2026-12-23 with its licence status marked **UNKNOWN** — the copyright tool had returned `source: "not_available"` with no statement, no year and no holder, the first time it had produced neither an open nor a closed answer but no metadata at all. **Re-checked today at decode, as the shelf entry required, it resolves to PMC13894240 under CC BY-NC-ND 4.0, open access.** The earlier blank was a deposit lag, not a closed paper. **The practice of recording the third state and re-checking it rather than assuming either outcome is validated, and the rule stands.**

**Why this paper, today.** It was shelved as the clearest case this list could obtain of **a model that transports to one country and fails in another** — AUC 0.78 in Canada against 0.60 in Bangladesh, with the authors naming the shortfall in their own abstract. **That framing turns out to be wrong, and the paper itself contains the evidence that overturns it.** Section 4 sets out why.

## 1. The Gist

Every newborn in most rich countries gets a heel-prick blood test in the first days of life — the newborn screen — to look for rare inherited metabolic diseases. It measures a few dozen chemicals: acylcarnitines, amino acids and ratios between them. The samples are collected the same way everywhere, which makes them an unusually standardised source of biological data on essentially every baby born.

This study asked whether those same chemicals carry a signature of **small-for-gestational-age (SGA) birth** — a birth weight below the 10th percentile for gestational age and sex — and of **preeclampsia**, the dangerous blood-pressure condition of pregnancy that restricts fetal growth.

They trained machine-learning models on **38,675 California newborns** and tested them in **564,284 Canadian** and **1,339 Bangladeshi** newborns. **604,298 babies in all.**

**What they found.** The metabolic signature gets stronger the more growth-restricted the baby. For SGA below the 10th percentile the model's ranking accuracy was **0.70**; below the 3rd percentile it rose to **0.80**. For severe preeclampsia it reached **0.87**. One ratio — **propionylcarnitine to acetylcarnitine** — was the strongest negative signal in nearly every analysis, with a coherent biological story behind it about a growth-restricted fetus shifting from burning amino acids to burning fat, resembling a fasting state.

**The headline problem, and the reframing.** In Canada the model held up: 0.78 against California's 0.80. In Bangladesh it managed only **0.60**. The abstract calls this "modest performance" and the Discussion calls it "limited transportability."

**But the paper also trained a model on the Bangladeshi data itself — and that model did no better: 0.61.** If the California model had merely learned California-specific quirks, a locally trained model should have beaten it. It did not. **So this is not a transportability failure.** The signal is genuinely weaker in that cohort whoever builds the model, which points somewhere quite different — most likely at how gestational age is determined there, and therefore at the reliability of the label "small for gestational age" itself.

**And the finding the authors state most plainly, to their credit.** Even where discrimination transported, the absolute numbers did not. In Canada, among babies below the 3rd percentile, the model's precision measure was **0.06**. The authors write that this shows "the absolute predictive value of the model remains limited" and that the findings should be read as evidence for further investigation "**rather than as support for clinical screening utility in their current form**."

## 2. Study Snapshot

**Design.** Retrospective diagnostic study following the **TRIPOD+AI** reporting guideline. Three cohorts. Analyses run July 2024 to December 2025.

**California (development).** California Perinatal Quality Care Collaborative and state health-planning birth and hospital records merged with California Biobank newborn screening data, **collected January 2005 to December 2010**. Of 41,412 newborns, **2,737 lacking birth weight or gestational age were excluded, leaving 38,675** — arithmetic this analysis confirmed. Of those: **6,429 SGA (16.6%)**, 26,075 appropriate for gestational age, 6,171 large; **15,506 preterm (40.1%)**; 20,180 male (52.2%). Maternal race and ethnicity: 53.9% Hispanic, 24.8% non-Hispanic White, 11.7% Asian, 8.2% non-Hispanic Black, with smaller groups. **The cohort was deliberately enriched for prematurity (gestational age 20–29 weeks) beyond California's natural prevalence**, to secure an adequate SGA sample.

**Bangladesh (validation).** Pregnant women and newborns in Mirzapur, enrolled **April 2019 to December 2021**; **1,339 newborns, 451 SGA (33.7%)**, 351 preterm (26.2%).

**Canada (validation).** Better Outcomes Registry and Network Ontario with Newborn Screening Ontario, **March 2012 to June 2019**; **564,284 newborns, 20,575 SGA (3.6%)**, 30,036 preterm (5.3%).

**The prevalence spread is the thing to hold on to: SGA was 3.6% in Canada, 16.6% in California and 33.7% in Bangladesh — a 9.2-fold range.**

**Methods.** Elastic net logistic regression — a penalised regression that shrinks coefficients and drops uninformative variables — as the primary algorithm, with **Stabl**, a sparser method that injects artificial noise to set a data-driven signal threshold, as a cross-check. **Data split 75/25 into training and testing, stratified by outcome; hyperparameter tuning by 10-fold cross-validation inside the training set; predictions on the held-out test set.** Discrimination by AUC with 95% confidence intervals; **precision by area under the precision-recall curve (AUPRC), reported alongside each setting's own baseline prevalence.**

**Results — discrimination.** SGA below the 10th percentile: metabolites alone **0.70 (0.68–0.71)**, demographics alone **0.70 (0.69–0.72)**, combined **0.75 (0.73–0.76)**. Below the 3rd percentile: metabolites **0.80 (0.76–0.84)**, demographics 0.76, combined 0.80. Stratified by gestational age: **preterm SGA 0.86 (0.85–0.87)** against **full-term 0.74 (0.72–0.76)**. Preeclampsia: mild **0.65 (0.61–0.69)**, severe **0.87 (0.85–0.89)**, superimposed on chronic hypertension **0.88 (0.85–0.90)**, all subtypes combined **0.82 (0.80–0.84)**.

**Results — external validation.** Canada: SGA below the 10th percentile **0.73 (0.72–0.73)**, full-term 0.70, preterm 0.77, **below the 3rd percentile 0.78 (0.77–0.78)**; **combined preeclampsia 0.65 (0.64–0.65)**. Bangladesh: below the 10th percentile **0.60 (0.57–0.64)**, below the 3rd **0.63 (0.58–0.69)**.

**Results — the locally trained Bangladeshi models.** Below the 10th percentile **0.61 (0.55–0.67)**; below the 3rd **0.65 (0.54–0.75)**. **The propionylcarnitine-to-acetylcarnitine ratio was recovered as a top negative feature in the locally trained model too.**

**Results — precision, with baselines.** California: 0.37 against baseline 0.17 (10th), 0.10 against 0.02 (3rd). Canada: 0.13 against 0.04 (10th), **0.06 against 0.01 (3rd)**. Bangladesh: **0.41 against 0.32 (10th)**, 0.14 against 0.08 (3rd).

**Results — calibration, reported as intercepts and slopes against the ideal of 0 and 1.** Canada SGA below the 10th percentile: intercept **0.84**, slope **2.13**; full-term −0.84 and 1.15; preterm −0.65 and 0.68; **below the 3rd percentile: intercept 6.21, slope 2.54**. Preeclampsia: −1.62 and 0.77 overall, −1.90 and 0.71 in males, −1.49 and 0.80 in females.

**Three metabolites were unavailable in the Bangladeshi data** — the leucine-to-isoleucine ratio, 5-oxoproline and proline — so the model applied there was missing inputs.

**Not reported in the retrievable text:** the exact number of analytes screened (the list is in a supplementary table; Ontario is described as screening "over 40"), the sensitivity analysis on the prematurity enrichment, and the univariate comparisons — all in supplements I could not retrieve.

## 3. How Strong Is This Evidence? (Grade 4 out of 5)

**This is the best-reported paper this list has assessed, and it is still a 4 — which is worth explaining, because the two facts are not in tension.**

**What makes the reporting exemplary, item by item.**

**It reports AUPRC against each setting's own baseline prevalence, for every model.** This is the right metric when the outcome is rare and most papers omit it entirely. It is what lets a reader see that a precision of 0.06 is six times better than guessing and still almost useless in absolute terms.

**It reports calibration, as intercepts and slopes, with the numbers printed in the figure legends.** Rarer still. Most prediction-model papers report discrimination and stop, which is precisely how a model with good ranking and catastrophic risk estimates reaches a clinic.

**It argues against its own application.** The Discussion states that the findings "could therefore be interpreted as evidence that newborn metabolic profiles may carry information about SGA beyond chance, supporting further investigation of the identified candidate metabolites, **rather than as support for clinical screening utility in their current form**." A paper that tells you not to use it yet is doing something most do not.

**It names the gap between what it measured and what it wants to measure, and designs the study that would close it.** The clinical aspiration is finding growth-restricted babies who are *normal weight* — but the model was trained on a birth-weight percentile. The authors say so, and specify the fix: a prospective cohort with serial third-trimester growth ultrasounds and Doppler, classifying babies by growth trajectory independent of birth weight, with cord-blood metabolomics at delivery.

**It closes the leakage route.** Train/test split first, cross-validation for the penalty inside the training set only, predictions on held-out data. The failure mode that technique 500 warns about does not apply here.

**And the smaller things:** TRIPOD+AI followed; two algorithms with a concordance check; an explicit statement that "EN coefficients are not causal-effect estimates" and that the pathways are "candidate pathways rather than proof of biological mechanism"; a substantial limitations list covering outcome misclassification, the effect of feeding and transitional physiology on postnatal sampling, the limited metabolite panel, and the cross-sectional design.

**Why it is still a 4.** The standard this list has used since entry 112 is that a 5 requires the paper's stated limitations to be **the ones a critic would otherwise have to supply.** Here, four substantive criticisms remain for the reader to assemble — all of them derivable from numbers the paper prints, none of them drawn by the paper itself. Section 4 sets them out: the Bangladesh reframing, the understatement of a severe calibration failure, the metabolome adding nothing over demographics at the 10th percentile, and the preeclampsia model's failure to transport to Canada while the SGA model succeeded.

**That is a meaningful list, and consistency matters more than rewarding good behaviour with an extra point.** But the distinction is worth being precise about: **these are interpretive softenings, not concealments.** Every number needed to make each criticism is in the paper. That is a far better failure than the usual one.

**A 4 means: trust the signature as biology, trust the discrimination figures, do not use the risk estimates for anything, and read the Bangladesh result as the paper's data rather than as its abstract describes it.**

## 4. The Editor's Concerns

**First, and it overturns the reason this paper was shelved: Bangladesh is not a transportability failure, and the paper contains the proof.**

The framing in the abstract is "modest performance in the Bangladesh cohort," and the Discussion says the result "suggest[s] limited transportability." The shelf entry written for this paper accepted that framing and called it "the clearest case this list could obtain of a model that transports to one country and fails in another."

**The Results contain a comparison that dissolves it.** The authors did not only apply the California model to Bangladeshi data; they also **trained a fresh model on the Bangladeshi data itself.** The two perform the same:

- California model applied to Bangladesh, below the 10th percentile: **0.60 (0.57–0.64)**
- Model trained on Bangladesh, below the 10th percentile: **0.61 (0.55–0.67)**
- California model applied to Bangladesh, below the 3rd percentile: **0.63 (0.58–0.69)**
- Model trained on Bangladesh, below the 3rd percentile: **0.65 (0.54–0.75)**

**The intervals overlap heavily in both comparisons. Local retraining bought essentially nothing.**

**Why that changes the conclusion.** "Limited transportability" means a model learned something specific to where it was built. **The test for that is whether rebuilding it locally helps — and if the problem were California-specific shortcut learning, it would.** It did not. So whatever is going on, it is not that the California model is parochial. **The metabolic signal for SGA is genuinely weaker in this cohort for anyone who tries to model it.**

**That leaves a shorter list of explanations, and the authors name the most likely one themselves: "heterogeneous gestational dating."** In a low-resource setting gestational age is often estimated rather than dated by early ultrasound — and **SGA is defined as a birth weight percentile *for gestational age*. If the gestational age is noisy, the label is noisy, and no model can predict a noisy label well.** This is the reference-standard problem that has run through entries 108, 109 and 110, arriving here in its purest form: **the outcome itself may be measured worse, not the predictor.**

The other surviving explanation is biological, and the authors give it too: SGA in low- and middle-income settings arises more from maternal undernutrition, infection and environmental exposure, and — citing Christian et al — most low-birth-weight babies there are **full-term and growth-restricted in utero**, where in rich countries preterm birth predominates. Since the California model performed far better on preterm SGA (0.86) than full-term (0.74), a cohort whose SGA is mostly full-term growth restriction is a harder problem.

**And one mechanical explanation that is easy to miss: three metabolites were simply unavailable in Bangladesh** — the leucine-to-isoleucine ratio, 5-oxoproline and proline. **The model applied there was therefore not the same model.** The authors state this in a subordinate clause.

**The distinction matters because the two readings point to opposite actions.** "The model doesn't transport" says: build a local model. **The data say a local model does no better**, so the action is instead to fix gestational dating, obtain the missing assays, and establish whether the target condition is even the same condition. **To be fair to the authors: every number needed for this is in their Results, and they note that the locally trained model still recovered the propionylcarnitine-to-acetylcarnitine ratio — so the core biology replicated even where prediction did not.** The criticism is that the inference was left on the table.

**Second: the calibration failure is severe, and "imperfect" understates it.**

The paper reports calibration honestly, which most do not — and then describes it as: "calibration was imperfect, indicating that the models ranked newborns reasonably well but did not provide accurate absolute risk estimates."

The second half of that sentence is exactly right. The word "imperfect" is not. **For SGA below the 3rd percentile in Canada, the calibration intercept is 6.21 and the slope 2.54, against ideal values of 0 and 1.** Across the reported models, intercepts run from **−1.90 to +6.21** and slopes from **0.68 to 2.54**.

**And this sits beside the cleanest demonstration this list has of a pattern first identified at entry 114.** Same model, same Canadian cohort, same outcome:

- **Discrimination moved by 0.02** — from 0.80 in California to 0.78 in Canada.
- **Calibration did not survive at all.**

**Discrimination is robust; calibration is fragile.** Ranking depends only on the order of predictions, which a population shift leaves largely intact. Absolute risk depends on the *level*, which a prevalence shift from 16.6% to 3.6% destroys. **A reader who saw only the AUCs would conclude the model transported to Canada. It transported as a ranker and failed as a risk estimator**, and only because the authors reported both can anyone tell.

**Third: at the 10th percentile, the metabolome adds nothing over knowing the mother's circumstances.**

Metabolites alone gave **0.70**. Demographics alone gave **0.70**. Combined gave 0.75.

**For the main SGA definition — the one in the title, the one used clinically — the expensive, biologically interesting metabolic signature performs identically to a handful of demographic variables.** And in the demographic model, **the strongest positive feature for SGA was preeclampsia** — which is textbook clinical epidemiology, not new information.

Only at the 3rd percentile do the metabolites earn their place (0.80 against 0.76), and there adding demographics contributes nothing further. **That is a real and interesting finding — the signature is specific to severe growth restriction — but it is also a limitation of the headline claim, and it appears in a supplementary figure without discussion.**

**Fourth: the preeclampsia model did not transport to Canada, in the same cohort where the SGA model did.**

- California, all preeclampsia subtypes combined: **0.82 (0.80–0.84)**
- Canada, same model: **0.65 (0.64–0.65)**

**A drop of 0.17, with no interval overlap** — in the high-income, assay-comparable setting the paper presents as its successful validation. The Discussion's statement that external validation "supported their generalizability" is about the SGA models and is accurate for them. **"Validated in Canada" is true of one model and false of the other, and the paper does not make the distinction.**

**Fifth, recorded more briefly.** The California data were **collected 2005–2010 and analysed in 2024–2025** — fifteen to twenty years, over which screening assays and obstetric practice moved; the Canadian data are 2012–2019 and the Bangladeshi 2019–2021, so the three cohorts are not contemporaneous with one another either. **The California cohort was deliberately enriched for prematurity** to 40.1%, against Canada's 5.3%; a sensitivity analysis is said to confirm this did not bias performance, but it is in a supplement I could not retrieve. And the design is retrospective and built on administrative records from three different organisations, with **exposure and outcome misclassification acknowledged as a risk by the authors themselves.**

**Sixth: the clinical aim is not the thing that was measured, and there is currently no evidence for it.**

The stated purpose is identifying growth-restricted newborns "who escape detection by birth weight alone" — babies of normal weight who were nonetheless starved in utero. **The model was trained on a birth-weight percentile. It can therefore only be shown to predict a birth-weight percentile.** Whether the signature marks genuine growth restriction or merely smallness is, at present, untested.

**The authors are completely straight about this**, devoting a Discussion paragraph to it and specifying the study that would settle it. **The limitation stands at full strength and the credit for naming it stands too** — this is what a correctly sized claim looks like, and it is why no overclaim appears anywhere in the paper, including in a Conclusions section that says only "foundation," "could" and "potentially."

## 5. Statistics Spotlight

Three ideas. The first is a reasoning move more than a statistic, and it is the most useful thing here.

### A. To tell "the model doesn't transport" from "the problem is harder here," retrain locally

This paper runs the decisive experiment and then does not call it by name, so it is worth setting out as a general method.

**The situation.** A model built in place A works in place B and fails in place C. The automatic reading is that the model learned something peculiar to A — the failure mode called **shortcut learning**, where a model latches onto a local quirk (one hospital's scanner, one population's case mix) instead of the thing you meant it to learn.

**The test.** **Train a fresh model using only place C's own data, and see whether it does better.**

- **If the local model does better**, the original model was parochial. The signal exists in C; the first model just could not see it. **The fix is a local model.**
- **If the local model does no better**, the problem is not the model. Either the signal is genuinely weaker in C, or the thing you are trying to predict is measured worse there. **No amount of local modelling will help.**

**Here: 0.60 transported against 0.61 locally trained, with overlapping intervals.** Second case. **And the most likely reason is the one the authors name — "heterogeneous gestational dating."**

**Why that is devastating in this particular application, and worth following through.** SGA means "birth weight below the 10th percentile **for gestational age**." Computing it requires knowing how many weeks pregnant the mother was. Where gestational age comes from an early ultrasound it is accurate to a few days; where it is estimated from a remembered last menstrual period it can be off by weeks. **A baby misdated by three weeks can be labelled SGA when it is not, or missed when it is.** So in Bangladesh the *answer key* is blurred — and a model cannot be more accurate than the labels it is scored against.

**The everyday version.** Two schools use the same exam. Students at school A score well; at school B they score badly. Before concluding that school B teaches badly, check whether **B's answer key is correct**. If B's key has errors, every student there looks wrong regardless of what they know, and hiring better teachers at B will not raise the scores.

**Watch out for:** any report of a model "failing to generalise" that did not try retraining locally. **Without that comparison, "the model doesn't transport," "the biology differs," and "the outcome is measured worse there" are indistinguishable** — and they call for completely different responses. Note also the direction of the mistake: calling a label problem a model problem leads people to build more models, which cannot work, instead of fixing the measurement, which can.

### B. Precision against a baseline — and why the best-looking number is where the model helps least

The paper reports **AUPRC** — area under the precision-recall curve — for every model, always beside that setting's **baseline**, which is simply the outcome's prevalence. This is the right way to do it and most papers do not.

**What it measures.** AUC asks: given one affected and one unaffected baby, how often does the model rank them correctly? **AUPRC asks the question clinicians actually care about: of the babies the model flags, what fraction really are affected?** When an outcome is rare, those two can diverge wildly.

**The baseline is what makes the number interpretable.** If 32% of babies are SGA, then flagging babies at random gives precision 0.32 for free. A model scoring 0.41 has added very little.

**Line up this paper's figures against their baselines and the ordering inverts:**

- **Bangladesh, below the 10th percentile: AUPRC 0.41, baseline 0.32 — a lift of 1.3×.** The highest raw number in the paper.
- Canada, below the 10th: 0.13 against 0.04 — **3.3×**.
- California, below the 3rd: 0.10 against 0.02 — **5×**.
- **Canada, below the 3rd: 0.06, baseline 0.01 — a lift of 6×.** The lowest raw number in the paper.

**So the setting with the best-looking precision is the one where the model contributes least, and vice versa — entirely because SGA is nine times more common in Bangladesh than in Canada.** Reading the raw AUPRCs without the baselines would invert the conclusion.

**And the honest reading of the best one.** A 6× lift is real. But 0.06 means **roughly 6 of every 100 babies the model flags are genuinely below the 3rd percentile, and about 94 are not.** The authors say exactly this — "the absolute predictive value of the model remains limited" — and draw the correct conclusion, that this supports investigating the metabolites rather than screening with them.

**The everyday version.** A metal detector on a beach where 1 in 100 buried objects is gold. Your detector flags things that are gold 6% of the time — six times better than digging at random, and you still dig 94 holes for nothing.

**Watch out for:** AUPRC quoted without the baseline prevalence, which makes it uninterpretable; and **a high AUPRC in a high-prevalence setting being read as good performance** when most of it came free. Conversely, do not dismiss a low AUPRC without checking the baseline — 0.06 against 0.01 is genuine signal.

### C. Discrimination and calibration are different properties, and only one of them travels

**Discrimination** is whether a model puts higher-risk babies above lower-risk ones. **Calibration** is whether the numbers it emits are true: of the babies it calls "4% risk," do about 4% turn out affected?

**A model can be excellent at the first and useless at the second**, and this paper demonstrates it in a single comparison.

Same model, same Canadian cohort, SGA below the 3rd percentile:

- **Discrimination: 0.80 in California, 0.78 in Canada.** Moved 0.02.
- **Calibration: intercept 6.21, slope 2.54**, against the ideal 0 and 1.

**Why discrimination survives a move and calibration does not.** Ranking depends only on *order*. Move a model to a population where the condition is rarer and the ordering is largely preserved, so the AUC barely shifts. **But the absolute risk depends on the base rate**, and SGA fell from 16.6% in California to 3.6% in Canada. A model that learned to emit probabilities appropriate to a 1-in-6 population, applied where it is 1-in-28, will systematically over-predict. **Nothing about good ranking protects against that.**

**The everyday version.** A thermometer reading 5 degrees too high is still perfectly good for telling you which of two rooms is warmer. It is useless for deciding whether the water will freeze. **Ranking is preserved; the absolute number is wrong.** Most medical decisions are freezing-point decisions — treat or don't, admit or don't, test or don't — and those need the number.

**Watch out for:** a prediction model reporting AUC and nothing else. **An uncalibrated model used for a yes/no decision will systematically over- or under-treat**, and the AUC will never reveal it. Ask whether calibration was reported at all; if it was reported only as a plot with no intercept and slope, ask for those. And when a model is moved to a population with a different prevalence, **assume calibration is broken until someone shows it is not** — which is precisely what this paper, to its credit, does show.

## 6. Jargon Translator

**Small for gestational age (SGA)** — birth weight below the 10th percentile for gestational age and sex. **A size category, not a diagnosis.**

**Intrauterine growth restriction (IUGR)** — a baby that did not grow as it should have in the womb. **Overlaps with SGA but is not the same**: some small babies are constitutionally small and healthy; some normal-weight babies were growth-restricted. Separating the two is this paper's stated ambition and its chief unfinished business.

**Placental insufficiency** — a placenta delivering too little nutrition and oxygen. The common mechanism linking preeclampsia and growth restriction.

**Preeclampsia** — pregnancy complication with high blood pressure and organ involvement; graded here as mild, severe, or superimposed on pre-existing chronic hypertension.

**Newborn screen / dried blood spot** — the routine heel-prick test, dried on card, measuring acylcarnitines and amino acids.

**Acylcarnitine** — a fat or amino-acid fragment attached to carnitine for transport into mitochondria to be burned. **Their relative amounts indicate which fuel the body is using.**

**Propionylcarnitine-to-acetylcarnitine ratio** — the paper's most consistent signal. Propionylcarnitine comes mainly from breaking down branched-chain amino acids; acetylcarnitine mainly from burning fat. **A fall in the ratio suggests a fetus short of amino acids and leaning on fat — a fasting-like state.**

**Elastic net** — penalised regression that shrinks coefficients toward zero and drops uninformative variables, for datasets with many correlated predictors.

**Stabl** — a sparser selection method that injects artificial noise to set a data-driven threshold for what counts as signal.

**AUC** — ranking accuracy; 0.5 is chance. **AUPRC** — precision among flagged cases; **must be read against the baseline prevalence.** **Calibration intercept and slope** — whether predicted risks are true in level and spread; ideal 0 and 1.

**TRIPOD+AI** — the reporting standard for prediction-model studies, followed here.

## 7. What You Can (and Can't) Say

**You can say:** across 604,298 newborns in three countries, routine newborn-screening metabolites carried a detectable signature of small-for-gestational-age birth that strengthened with severity — ranking accuracy 0.70 below the 10th percentile and 0.80 below the 3rd — and of severe preeclampsia at 0.87, with the propionylcarnitine-to-acetylcarnitine ratio the most consistent signal and a coherent mechanism behind it.

**You can say** the SGA models' *ranking* held up in a Canadian cohort of 564,284 — 0.78 against 0.80.

**You can say — and this is the reframing —** that **Bangladesh was not a transportability failure**: a model trained on Bangladeshi data scored 0.61 against the imported model's 0.60, so local retraining bought nothing, which points at the outcome label or the underlying biology rather than at a parochial model.

**You cannot say** these models are ready to screen babies. **The authors explicitly say they are not** — "rather than as support for clinical screening utility in their current form."

**You cannot say** the model gives usable risk estimates. **Calibration intercepts ran from −1.90 to +6.21 and slopes from 0.68 to 2.54**; the authors state the models "did not provide accurate absolute risk estimates."

**You cannot say** the metabolome beats knowing a mother's circumstances at the standard SGA definition. **Metabolites alone 0.70, demographics alone 0.70.** Only below the 3rd percentile do the metabolites pull ahead.

**You cannot say** "validated in Canada" without naming which model. **The SGA model held at 0.78; the preeclampsia model fell from 0.82 to 0.65.**

**You cannot say** this identifies growth-restricted babies of normal birth weight. **The model was trained on a birth-weight percentile and no evidence yet exists that it detects anything else** — a gap the authors name and propose the right study to close.

**You cannot say** anything causal. **The authors state plainly that the coefficients "are not causal-effect estimates" and the pathways are candidates, not mechanisms.**

## 8. Bottom Line for Your Life

**If you or someone you know had a small baby:** nothing here changes any care today. What the work suggests is that the routine heel-prick test already taken from almost every newborn may carry information about whether a baby was genuinely short of nutrition in the womb, as against simply being born small — a distinction that matters because the second group is often fine and the first group is not. **That is a research finding at an early stage, and the researchers themselves say it is not ready to be used for screening.**

**The reasoning habit worth stealing, and it generalises far beyond medicine:** when something works in one place and fails in another, **before blaming the thing, check whether the second place is measuring the outcome accurately.** Here a model looked like it "didn't transport" to Bangladesh — until you notice that a model built there from scratch did no better, which means the problem was never the imported model. The likeliest culprit is that gestational age, and therefore the very definition of "small for gestational age," is harder to establish there. **Fixing that would help; building more models would not.**

**And the one to carry into any news story about a predictive model:** ask whether the numbers it produces are **true**, not just well-ordered. A model can sort people correctly from highest to lowest risk and still be badly wrong about everyone's actual risk — like a thermometer reading five degrees high, which tells you which room is warmer but not whether the pipes will freeze. **Most real decisions need the number, not the ranking.** This paper is unusual and commendable in reporting both; when a report gives you only a single accuracy figure, the calibration is the thing you have not been told.

*This is education, not medical advice. Questions about a pregnancy or a newborn belong with you and your own doctor.*

## Appendix: the licence re-check, verification, pre-registered questions, landmark screen, and status on 2026-12-25

**The flagged licence uncertainty resolved, and the rule is validated.** Shelved with status **UNKNOWN** — the copyright tool had returned `source: "not_available"` with no statement, year or holder, the first instance of a third state neither open nor closed. **Re-checked at decode as required: PMC13894240, CC BY-NC-ND 4.0, open access.** A deposit lag, not a closed paper. **Recording the third state and re-checking rather than assuming either outcome was the right call and remains the rule.**

**Verification performed and passed.** Cohort arithmetic confirmed exactly: 41,412 − 2,737 = 38,675; growth categories 6,429 + 26,075 + 6,171 = 38,675; Bangladesh 451 + 738 + 150 = 1,339; Canada 20,575 + 420,905 + 122,804 = 564,284. Prevalences recomputed at 16.62%, 33.68% and 3.65%, a **9.2-fold spread**; cohort-size ratio **421-fold**. **Interval-overlap checks (496): the Bangladesh–Canada gap is real — 0.57–0.64 against 0.72–0.73, and 0.58–0.69 against 0.77–0.78, both with a gap of 0.08 and no overlap. The transported-versus-locally-trained comparison overlaps heavily in both definitions, which is the basis of this entry's central reframing.** AUPRC lifts computed against each baseline: **1.28× in Bangladesh at the 10th percentile against 6.0× in Canada at the 3rd, inverting the raw ordering.** The preeclampsia drop in Canada, 0.82 to 0.65, has no interval overlap. **The lift calculations, the overlap tests, the local-retraining inference and the discrimination-versus-calibration comparison were all derived here; none is stated in the paper, though every input is.**

**The seven pre-registered questions, answered.** **(1) WHY Bangladesh failed — the central one: ANSWERED, and it overturns the premise. Not transportability; local retraining gained nothing. The surviving explanations are a noisier outcome label from heterogeneous gestational dating (which the authors name), genuinely different SGA aetiology, and three metabolites unavailable there — meaning the model applied was not even the same model. Shortcut learning (499) is RULED OUT by the local-retraining comparison.** **(2) Prevalence and predictive values: ANSWERED — AUPRC with baselines is reported throughout, and the lift calculation inverts the raw ordering.** **(3) Interval overlap: ANSWERED — the Bangladesh–Canada gap is real; the transported-versus-local gap is not.** **(4) Staleness: CONFIRMED — California 2005–2010, analysed 2024–2025, with three non-contemporaneous cohorts.** **(5) Leakage: ANSWERED FAVOURABLY — split first, cross-validation inside training only; the route 500 warns of is closed. The exact analyte count is in an unretrievable supplement.** **(6) Does it find undetected cases? ANSWERED: NO EVIDENCE YET, acknowledged by the authors, with the correct next study specified.** **(7) Overclaim? NONE FOUND — hedged consistently, and the Discussion explicitly disclaims screening utility.**

**Landmark check, 2026-12-18 → 12-25 — and a tool failure recorded rather than papered over.** **The primary literature search tool's date filtering and date sorting both malfunctioned today: three separate queries with explicit date bounds returned records from 2017–2024, including one query restricted to 2026-12-19 onward that returned nothing newer than 2024.** Rather than claim a screen that had not happened, the screen was repeated through a second database with working date filters, restricted to the highest journal-quality tier. **Twenty-five records reviewed.** Declined by genre: reviews, editorials and commentaries (43217855, 43237331, 43233843, 42535540, 43231540, 41861059, 42663032, 42647379, 43223619, 43224158, 41782360, 43086010) and an erratum already on the watch list (43224043). Declined by subject as chemistry or materials science rather than clinical medical AI: 43216113, 43136529, 43226213, 43211997, 43205521. Already decoded: 43228893 (entry 116). Previously declined: 43173054. **Nothing was landmark enough to displace today's paper, and nothing was shelved, because the shelf rule forbids restocking above two.** **One candidate flagged for the next restock: PMID 41859834, "Comparative diagnostic performance of machine learning models and traditional scores for HFpEF in older adults," *European Journal of Heart Failure*, typed as a Comparative Study — a direct machine-learning-versus-traditional-score comparison that pairs naturally with shelf item (AH), where logistic regression won. Verify its metadata afresh at restock per the standing rule.** **Recorded as a tool-availability change: the primary search tool's date parameters cannot be trusted today, and the second database's filters work — try them when a date-bounded screen matters.**

**Shelf status: THREE after today's tick.** Order: **(AH)** the carotid model where logistic regression won (PMID 43162642), which **goes next**; then **(AD)** the LLM exercise-prescription review (PMID 43129713), and **(AA)** RaDaR (PMID 43161440). **Restock at two — so after the next run.** First candidate already identified above.

**Watch items.** PM Heart (protocol PMID 42893738), quarterly. NCT04832594 (94). NCT06281769 (103). NCT06805162 (105 — prespecification UNRESOLVED). NCT04405557 (107). PMID 43147260 (108). 43156274 (109). 43177711 (110). ChiCTR2400086869 (111). 43212040 (112). 43199534 (113). 43199291 and NCT04053816 (114). 43185231 (115). 43228893, ChiCTR2300073307 and **ChiCTR2600125858** (116 — the 786-patient successor). **PMID 43222198 (entry 117), NEW TODAY — watch for the prospective cohort with serial growth ultrasounds and cord-blood metabolomics that the authors specify, since that is the study which would establish whether the signature marks growth restriction or merely smallness; and for any re-analysis that reports calibration after recalibration to local prevalence.** **PMID 43180403** and **PMID 43224043** — two *Nature*-family corrections to prominent medical-AI papers. **PMID 43126993** (ORacle, 96) — next check 2027-03-17.

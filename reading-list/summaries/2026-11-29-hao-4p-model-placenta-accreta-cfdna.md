# 4P-model: predicting placenta accreta spectrum from routine NIPT cfDNA promoter profiles

**Entry 92 — decoded 2026-11-29**

Hao R, Wang B, Zhang B, Li Y, Zhu Q, Zhu S, Liu W, Wu Y, Zhang L, Bai X, Wang S, Hu S, Zhang Y, Shi H, Liang D, Yang H, Shi Z.
"4P-model: A machine learning-driven approach to expand non-invasive prenatal testing for early risk stratification of placenta accreta spectrum via genome-wide cfDNA promoter profiling."
*Genes & Diseases* 2027 Mar;14(3):102305. Electronically published 2026-06-13.

**Verified source links**

- DOI: https://doi.org/10.1016/j.gendis.2026.102305
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43061468/
- Full text used (open access, read in full): https://pmc.ncbi.nlm.nih.gov/articles/PMC13783229/

Based on the article record retrieved from PubMed. This analysis used the **complete full text** — Introduction, Methods, Results, Discussion, Table 1, Table 2, author contributions, ethics, funding and competing-interest statements. The figures (Figures 1–6) and the supplementary tables (S1–S7) are referenced in the text but are images or separate files I could not read; where a number lives only in a figure or a supplement I say so explicitly rather than guessing.

---

## 1. The Gist

When a woman has had a caesarean section or other uterine surgery, the placenta in a later pregnancy can grow into the scar instead of sitting neatly on top of the uterine wall. This is called **placenta accreta spectrum**, or PAS. At delivery the placenta will not come away, and the bleeding can be catastrophic — in this study, 72% of the most severely affected women needed a blood transfusion and 90% went to intensive care. More than half of all PAS cases are currently not spotted before delivery, because the ultrasound signs are operator-dependent and often absent early in pregnancy.

This Chinese team asked a clever question. Millions of pregnant women already have a blood test at around 16 weeks called **NIPT** — non-invasive prenatal testing — which sequences fragments of DNA floating free in the mother's blood to screen for Down syndrome. That sequencing data contains far more information than anyone uses. In particular, the pattern of how those DNA fragments pile up around the "on switches" of genes (the promoters) is an indirect readout of which genes were switched on in the tissue the DNA came from — including the placenta. So: could the NIPT data you *already have*, from a blood sample taken at 16 weeks, predict a condition that will not be diagnosed until the operating theatre five months later?

The answer appears to be yes. From 11,041 women with prior uterine surgery across three hospitals, they assembled 1,060 — 126 with the severe form (increta/percreta), 139 with the milder form (accreta), and 795 matched controls. They trained a model on 280 of them, narrowed 211 candidate genes down to a 15-gene panel, and reported a headline accuracy figure of **0.973** for sorting women into the three groups.

Here is the thing to hold onto, and it is the reason this paper is interesting rather than simply impressive. **The 0.973 is the wrong number to quote, and the paper's own data let you work out why.** That figure comes from the same 280 people whose data chose the 211 genes in the first place, so it is measuring the model partly against itself. The honest numbers are the ones from the two genuinely separate hospitals on different sequencing machines: **0.882 and 0.908**. Those are real, they are good, and they are what a reader should carry away.

And one further number that the paper never prints. Because the controls were chosen three-per-case, one in four women in this study has PAS. In the real population the paper itself describes, it is about one in forty. Run the model's own sensitivity and specificity at that real rate and **a positive result means roughly a 1-in-9 to 1-in-13 chance of actually having PAS** — the other eight to twelve flagged women do not have it. The paper concludes the test offers "a clinically feasible tool for timely referral." It may well do. But nobody reading the paper is told how many women would be referred, or how many of them would be referred for nothing.

## 2. Study Snapshot

**What kind of study:** a multicentre **nested case-control** study. "Nested" means the cases and controls were pulled out of a larger, already-assembled group — here, three NIPT biobanks. This is a stronger design than a standalone case-control study, because the blood samples were banked long before anyone knew who would develop PAS, so the measurement cannot have been influenced by knowing the outcome.

**Who:** pregnant women with a history of uterine surgery (caesarean delivery, myomectomy, surgical termination, dilatation and curettage, endometrial resection, Asherman's syndrome) who had NIPT at three hospitals in Jiangsu province, China, between January 2019 and December 2023.

- Nanjing Maternal and Child Health Care Hospital: 6,114 women screened
- Changzhou Maternal and Child Health Care Hospital: 2,524
- Nantong Maternal and Child Health Care Hospital: 2,403
- Total screened: **11,041** (I re-added these: 6,114 + 2,524 + 2,403 = 11,041 ✓)

**Who was analysed:** 1,060 women after propensity score matching —

- 126 with placenta increta or percreta (the severe end, combined into one group)
- 139 with placenta accreta (the milder end)
- 795 matched controls
- 126 + 139 + 795 = 1,060 ✓, and 795 = 3 × 265, confirming the stated 1:3 matching ratio

**When the blood was taken:** median 16 weeks of pregnancy (interquartile range 15–17 weeks; full range 12–24 weeks), and statistically identical across the three groups (p = 0.950). This is the key design strength — the sample precedes the diagnosis by roughly five months.

**How PAS was diagnosed:** by **intraoperative assessment** at delivery, by experienced obstetricians, using the FIGO clinical criteria. Histopathology was used only as supporting evidence when a specimen happened to be available, and was *not* used for classification. Hysterectomy was performed in only 26 of the 126 severe cases.

**The five cohorts:**

- **BGI training set**, n = 280: 35 severe cases + 35 accreta + 210 controls, all from Nanjing. This is where everything was learned.
- **BGI validation set**: the remaining standard-depth Nanjing samples.
- **BGI PLUS set**: a subgroup sequenced at greater depth.
- **Illumina validation set**: all Changzhou participants — a different hospital and a different sequencing platform.
- **Life validation set**: all Nantong participants — a third hospital and a third platform.

**A reporting gap worth noting now:** the main text gives the size of only one of these five cohorts (the training set, 280). The sizes of the four validation cohorts appear only in Figure 2A, which is an image. So a reader of the text cannot tell whether the Life validation AUC of 0.882 rests on 100 people or 250.

**What was measured:** read coverage in the 2,000 base-pair window centred on each gene's transcription start site, normalised within each sample by the TPM method. Normalising within each sample is the right choice here — it means no information crosses between cohorts during normalisation.

**The model:** recursive feature elimination across five algorithms (logistic regression, random forest, XGBoost, and support vector machines with linear and radial-basis-function kernels), inside a nested stratified 10-fold cross-validation. The winner was a support vector machine with an RBF kernel. Final panel: 15 genes — MAPK10, MIR3169, MIR12133, ZDHHC6, LOC644634, LOC728739, KRT33A, C1GALT1C1, MIR1263, RBFOX2, CEP192, LINC02330, LPCAT3, OR7E2P, OR4N2.

**Headline results (macro-averaged across the three classes):**

- BGI training: AUC 0.973 (95% CI 0.958–0.986)
- BGI validation: 0.937 (0.884–0.974)
- BGI PLUS: 0.946 (0.811–0.976)
- Illumina validation: 0.908 (0.857–0.951)
- Life validation: 0.882 (0.826–0.934)

**Funding:** Chinese national and provincial grants, fully itemised with grant numbers. **Competing interests:** "The authors declared no conflict of interests." **Ethics:** approved by the participating hospitals (2023KY-142 and 2024-17), with written informed consent for use of data in follow-up research obtained during pre-test counselling. **Registration:** none stated; this is a retrospective analysis of banked samples, for which trial registration does not apply, though a prospective analysis plan posted anywhere would have strengthened it considerably.

**Data and code:** data "upon reasonable request" to the corresponding author. No code is shared, and no repository is named. For a paper whose entire claim is a machine-learning pipeline, that is a real limitation — the 15-gene panel is published, so the features are reproducible, but the trained model is not.

## 3. How Strong Is This Evidence? (Grade 3 out of 5)

**What this grade means:** a well-designed study with a real and interesting finding, reported in a way that systematically flatters it. The design earns a 4. The reporting pulls it back to a 3.

**What the study genuinely gets right, and it is a lot:**

**The specimens truly precede the diagnosis.** This is the hardest thing to arrange in this kind of research and they had it by design: banked NIPT samples from 16 weeks, outcomes ascertained at delivery. Nothing about the measurement could have been shaped by knowing the answer. Many "early prediction" papers in this list turned out, on reading, to be predicting something that had already partly happened. This one is not.

**The cross-validation of the model-fitting step is done properly.** Recursive feature elimination *and* hyperparameter tuning were both put inside the resampling loop — feature ranking in the outer folds, grid search in an inner loop on the training folds only, and every reported training metric computed from out-of-fold predictions. This is exactly the structure that technique 355 in the reading list says to demand, and most papers do not do it. Credit where it is due.

**Two genuinely external cohorts on different sequencing platforms.** Changzhou on Illumina and Nantong on Life gave 0.908 and 0.882. A model that transports across sequencing chemistries is a model that has found something about biology rather than something about one machine's artefacts. This is the strongest single piece of evidence in the paper.

**The decision rule has no threshold to collapse.** This matters more than it sounds. Entry 90 in this list fell apart in external validation because the authors froze a probability cut-off that turned out to be in the wrong place for the new population — the discrimination transported, the operating point did not. A three-class model that simply picks whichever class scores highest (an "argmax" rule) has no cut-off to misplace. The 4P-model is structurally immune to the failure that destroyed entry 90, and that is a design virtue, not luck.

**The subgroup analyses were applied without refitting**, and they answer the two questions a sceptical reader would ask first. Stratified by whether histopathology confirmed the diagnosis: AUC 0.939 with confirmation, 0.905 without. Stratified by placenta previa: 0.947 with previa, 0.914 without. Both splits hold up. The second one in particular is a substantial defence against the paper's biggest confounding worry, and I will come back to it.

**The limitations section is honest.** It names the restriction to the NIPT population, selection bias from the retrospective design, under-reporting of uterine surgery among controls, the exclusion of placenta previa from matching, gestational-age variability, and — unusually — states plainly that "this work remains exploratory." Authors who write that sentence have earned some trust.

**What pulls the grade down:**

**The headline number is contaminated, and it is the number in the abstract.** The 211 candidate genes were identified by comparing the training cohort's cases against its controls. Then the cross-validation was run *within the same training cohort*, searching only inside those 211 genes. So in every outer fold, the samples being held out had already helped choose the universe of genes the model was allowed to pick from. The nesting of the feature *ranking* was immaculate; the feature *universe* escaped the loop entirely. This is a textbook source of optimism, and it is the reason the training AUC (0.973) sits so far above the external ones (0.882–0.908). The abstract leads with 0.973.

**The macro-average inflates the accuracy figure by about six percentage points**, and hides the number that matters clinically. I work this through in the Statistics Spotlight, because it is the most useful piece of arithmetic in this paper. In short: a reported "accuracy of 0.900" corresponds to a plain accuracy of 0.850, and the reconstruction shows **18% of controls — about 38 of 210 — were classified as having PAS.**

**The prevalence is set by the matching ratio, and the consequence is never computed.** One in four women in this study has PAS because the authors chose three controls per case. In the source population the paper itself reports, PAS prevalence is 2.14–2.55% (and 265/11,041 = 2.40%). At that rate, the model's own sensitivity and specificity give a positive predictive value of **7.8% to 11.4%**. The paper offers "a clinically feasible tool for timely referral" without ever telling the reader that roughly 28% of the screened population would be referred, nine to twelve of them unnecessarily for each case found.

**No clinical baseline.** Placenta previa — a low-lying placenta, visible on the same ultrasound scans these women were already having — occurs in 8.6% of controls, 37.4% of accreta cases and 78.6% of severe cases. I computed what previa *alone* achieves as a three-way classifier: **macro-AUC 0.722**. The 4P-model's external 0.882–0.908 is clearly better than that, and the within-previa-stratum analysis (0.914 in women without previa) shows the genes are not merely reading previa. But no model combining previa with the four matched clinical variables is ever fitted, so a reader cannot tell how much of the 0.88 is new information and how much a good clinician already has.

**Multiplicity at discovery is not controlled and not quantified.** 211 genes were called using raw p < 0.05, in three statistical methods, on three pairwise comparisons, with 35 cases per side. No false discovery rate is reported anywhere. The number of promoters tested is also never stated. Without either number a reader cannot bound how much of the 211-gene list is noise — my arithmetic in section 5 shows the plausible range spans a factor of several hundred.

**One verifiable arithmetic error in Table 1.** Twenty-four-hour postpartum blood loss of 1,000 mL or less in the increta/percreta group is given as 6 (5.76%). 6/126 = **4.76%**, not 5.76%. The counts are right (6 + 82 + 38 = 126) and the other two percentages are right, so the printed percentages sum to 101.06% instead of 100%. It is a one-digit slip with no bearing on the conclusions, but it tells you the table was not checked by re-derivation.

**Not enough to pull it below a 3:** the design is sound, the external validation is real, and the authors themselves call it exploratory. This is a genuinely promising finding, reported in a way that makes it look more finished than it is.

## 4. The Editor's Concerns

These are the things I would write on the manuscript if it crossed my desk, in the order I would raise them.

**Concern 1: the pre-filter escaped your cross-validation, so your headline number is not interpretable.**

Your Methods describe the nesting of recursive feature elimination and hyperparameter search with unusual care, and you are right to be proud of it. But trace the data flow. The discovery set was built from the BGI training cohort. It used all 35 increta/percreta cases, all 35 accreta cases, and 70 of the 210 controls. Three pairwise comparisons on those people produced the 211 genes. Then the nested 10-fold cross-validation ran inside that same 280-person training cohort, selecting features from those 211.

In outer fold one, the 28 held-out samples have never been seen by the model — but they were part of the 70 cases and 70 controls that decided which 211 of tens of thousands of promoters the model is permitted to consider. The held-out samples are not held out from the thing that matters most.

This is why your training AUC is 0.973 and your external AUCs are 0.882 and 0.908. The gap is not sequencing platform; it is the pre-filter. The fix for the next paper is to move the differential-coverage analysis inside the outer loop — select the candidate genes afresh in each outer fold, from that fold's training samples only. The number you would then report would be lower and would mean something. In this paper, the honest headline is **0.882**, the worst of your genuinely external cohorts, and you should put it in the abstract.

A related consequence: your binary increta/percreta-versus-accreta classifier reports AUC 0.981 with a 95% confidence interval of 0.946 to **1.000**. An interval touching 1.000 means many bootstrap resamples achieved perfect separation of 70 people. Given that the 211-gene universe was chosen by comparing exactly those 70 people, near-perfect separation is close to what the design guarantees. The validation figures for that classifier, 0.913 to 0.950, are the real ones and they are impressive on their own.

**Concern 2: your accuracy, sensitivity and specificity are macro-averaged, and the averaging conceals the clinically decisive number.**

Macro-averaging a one-versus-rest accuracy across three classes is not the same as accuracy. For three classes it works out to 1 minus two-thirds of the error rate, so your reported macro accuracy of 0.900 corresponds to a plain accuracy of 0.850 — **42 of 280 people misclassified, not 28.** Every cohort takes a similar haircut: the Life validation's 0.864 is really 0.796.

Worse, the averaging gives your 210 controls the same weight as your 35 severe cases. Combine your macro sensitivity (0.900), your macro accuracy (0.900) and your class sizes and the per-class recalls are forced: **control recall 82.0%, mean case recall 94.0%.** That means roughly **38 of your 210 training controls were classified as having PAS.** You have published confusion matrices in Figure 6E, so this number is in your paper — but only as an image, and never in a sentence. The one number a clinician needs in order to decide whether to deploy this test is the one your reporting format averages away.

Please report a plain three-by-three confusion matrix as numbers in the text, plus per-class sensitivity and specificity, for every cohort. You have them in Table S6; promote them.

**Concern 3: your prevalence is a design parameter, and your clinical claim depends on the real one.**

You matched three controls to each case, which makes PAS 25% prevalent in your study and 10.4 times rarer in the population you describe in your own Discussion: 2.14% to 2.55% across centres, and 265 of 11,041 overall, which is 2.40%.

Take your own binary PAS model — sensitivity 0.900, specificity 0.738 — and apply it to 1,000 women with prior uterine surgery at 2.40% prevalence. Twenty-four have PAS. You flag **277**. Of those, 21.6 have PAS and 255.7 do not. **One in 12.8 positives is a true positive.** Using the reconstructed multiclass numbers instead (94.0% case recall, 18.0% false-positive rate) the figure improves to one in 8.8, but not to anything a referral pathway could absorb unexamined.

Your negative predictive value is genuinely excellent — 99.7% — and that is a legitimate and under-sold strength. A negative 4P-model result in this population is reassuring. But your abstract's "clinically feasible tool for timely referral" needs a sentence saying what fraction of the screened population gets referred, and what fraction of referrals find nothing. At 28% of the whole population flagged, that is a conversation about tertiary-centre capacity, not a footnote.

**Concern 4: placenta previa is your largest confounder and you deliberately excluded it from the matching.**

You matched on maternal age, gestational age at NIPT, in vitro fertilisation and uterine surgical history, and you achieved balance on all four. You did not match on placenta previa, and you explain why: it is diagnosed later. Reasonable.

But look at the imbalance you are left with: previa in 68 of 795 controls (8.55%), 52 of 139 accreta (37.4%), and 99 of 126 increta/percreta (78.6%). I built a three-way classifier using previa status as the only input: **macro-AUC 0.722.** A single ultrasound finding, already in the chart, gets most of the way from chance to your external performance.

Your previa-stratified subgroup analysis is the right answer to this and it largely works — AUC 0.914 in women *without* previa, which cannot be explained by previa. I want to give that full credit: it is the analysis that saves this concern from being fatal. What is still missing is a clinical-baseline model. Fit logistic regression on previa plus your four matched covariates, report its macro-AUC, and report the 4P-model's incremental value over it. Without that comparison the reader cannot answer the only question that decides adoption: does sequencing tell me something my ultrasound does not?

**Concern 5: your five cohorts may not be five independent validations.**

You write that remaining standard-depth samples became the BGI validation set "while a subgroup sequenced at higher depth constituted the PLUS validation set." A subgroup of what? If the PLUS samples are the *same individuals* re-sequenced at greater depth, then BGI validation and BGI PLUS are one cohort reported twice, and the abstract's "three NIPT platforms and the PLUS cohort" counts the same Nanjing people twice.

The confidence intervals hint at something unusual in that cohort. Every other interval is near-symmetric around its point estimate. The PLUS interval is 0.946 (0.811–0.976) — **4.5 times further below the estimate than above it**, and its lower bound of 0.811 is below every other cohort's point estimate. Rank your cohorts by point estimate and PLUS is second-best. Rank them by lower confidence bound and it is **last**. Please state the PLUS cohort's sample size and its relationship to the BGI validation set.

I would add that "external" is doing some work in this paper. Changzhou is the first and last authors' own department, and all three sites are within the Nanjing Medical University and Nantong University orbit. These are external *centres* and external *platforms*, which is what matters most for a sequencing assay — but they are not external *investigators*. Worth a word in the limitations.

**Concern 6: ten of your fifteen panel genes are never explained, and the five you do explain are the interpretable ones.**

Your Discussion offers mechanisms for MAPK10 (vascular remodelling), CEP192 and C1GALT1C1 (cell cycle), and ZDHHC6 and KRT33A (aberrant cellular signalling). That is five of fifteen.

The ten you do not mention are MIR3169, MIR12133 and MIR1263 (microRNAs), LOC644634 and LOC728739 (uncharacterised loci), LINC02330 (a long non-coding RNA), OR7E2P and OR4N2 (olfactory receptor genes, one of them a pseudogene), and RBFOX2 and LPCAT3. Two thirds of your panel. KRT33A, which you do discuss, is a hair keratin; calling it "aberrant cellular signalling" is a stretch.

This does not make the model wrong. A promoter-coverage signal at an olfactory receptor pseudogene may be a perfectly good marker of something real happening elsewhere in the genome — these are fragmentation patterns, not transcripts, and the relationship to biology is indirect by your own account. But the Discussion's paragraph on biological plausibility reads as though the panel were mechanistically coherent, when in fact the mechanism covers a third of it. Say so. "Five of the fifteen have known roles in the implicated pathways; the remainder are not readily interpretable and may reflect co-localised fragmentation signal" would be both honest and more interesting.

**Concern 7: smaller matters.**

**No false discovery rate.** 211 genes at raw p < 0.05, three methods, three comparisons, no correction, and the number of promoters tested never stated. If the three methods were statistically independent you would expect only two to five false positives among 20,000–40,000 promoters; if they are effectively one test — and DESeq2 and limma-voom both model the same count matrix, while the Wilcoxon test uses the TPM version of it, so they are heavily correlated — you would expect 1,000 to 2,000. Your 211 sits far below the pessimistic bound, which is reassuring. One Benjamini–Hochberg q-value would have settled it in a line.

**Parity is imbalanced and the text passes over it.** You write that "no significant differences were observed between cases and controls within each cohort for maternal age, gestational age at the time of NIPT, use of in vitro fertilization, or history of uterine surgeries." Those are precisely your four matching variables, so balance is expected. Table 1 also shows parity differing at **p = 0.047**, non-monotonically (20.9% primipara among accreta, 10.3% among increta/percreta, 14.5% among controls). One marginal p among roughly ten baseline comparisons is unremarkable in itself, but the sentence as written reads like a clean bill of health across the table, which it is not.

**The diagnostic label is an unblinded clinical judgement.** PAS was graded intraoperatively under FIGO criteria by obstetricians who knew the ultrasound findings, including previa; histology was supportive only, and hysterectomy occurred in just 26 of 126 severe cases. Your histology-stratified subgroup analysis addresses this well, and I note you avoided the trap of *requiring* histological confirmation, which would have restricted the study to the surgical subgroup. Still, label noise correlated with previa status is a plausible residual mechanism and deserves a sentence.

**Table 1 arithmetic.** 6/126 is 4.76%, not 5.76%.

**No code.** The panel is published, so the features are reproducible. The trained SVM is not. For a paper whose contribution is explicitly the machine-learning pipeline, a repository would cost little and add a great deal.

## 5. Statistics Spotlight

Four lessons from this paper, each of which you can carry to the next one you read.

**Lesson 1: a filter applied before cross-validation escapes it. Nest the feature universe, not just the feature ranking.**

This is the single most important idea in this summary, and it is subtle precisely because the authors did almost everything right.

Picture the honest procedure. You have 280 people. You hold out 28 and train on 252. The held-out 28 must have no influence on anything the model learns. In this paper, the 252 were used to rank and eliminate features, and to tune the SVM's hyperparameters, with a separate inner loop — all correct.

But before any of that, the 211-gene shortlist had already been drawn, using *all 280*. So when the model trains on 252 and is tested on the held-out 28, the thing deciding which genes exist at all was told about those 28.

Why is this so damaging? Imagine 30,000 promoters that are pure noise, measured in 70 cases and 70 controls. By chance, some will separate the groups well. If you keep the best 211 and then cross-validate *within those 211*, each cross-validation fold's training data contains genes that were pre-selected to separate the fold's own test data. The classic demonstrations of this effect (the gene-expression literature of the early 2000s) showed it can turn pure noise into apparent AUCs of 0.9 or higher. The cross-validation is not broken; it is faithfully measuring performance in a feature space that was built with the answers in view.

The diagnostic that tells you it happened is exactly what this paper displays: a large, otherwise unexplained gap between internal and external performance. Internal 0.973. External 0.882 and 0.908. A gap of 0.07 to 0.09 in AUC is a lot, and the paper attributes it to platform differences. Platform differences are real, but an escaping pre-filter produces exactly this signature.

**How to spot it in any paper, in one question:** *where in the pipeline was the candidate list created, relative to the outermost resampling split?* If the answer is "before", the internal numbers are decorative and only the external ones count. Ask this even — especially — when the Methods section describes beautiful nesting, because careful nesting of the later steps is what makes the escaped earlier step invisible.

**Lesson 2: macro-averaged accuracy is not accuracy. You can invert it in one line.**

With three classes scored one-versus-rest, the macro-averaged accuracy is the mean of three binary accuracies. Here is why that is not the accuracy you think it is.

Let there be *n* people and *E* misclassified. For each class *k*, the one-versus-rest accuracy is (TP_k + TN_k)/n. Summing across the three classes: the TPs sum to the number correct, which is *n − E*. Each error contributes one false positive to one class and one false negative to another, so the false positives sum to *E* and so do the false negatives. The true negatives therefore sum to 3n − (n − E) − E − E = 2n − E. Adding: the TPs and TNs together sum to (n − E) + (2n − E) = 3n − 2E.

So **macro accuracy = 1 − 2E/(3n)**, which rearranges to:

**plain accuracy = 1 − 1.5 × (1 − macro accuracy)**

Apply it to this paper. Reported macro accuracy 0.900 → plain accuracy 0.850, i.e. **42 misclassified of 280, not 28**. And across the cohorts: BGI validation 0.869 → 0.803; BGI PLUS 0.883 → 0.825; Illumina 0.875 → 0.812; Life 0.864 → **0.796**. Every number loses five to seven points.

Sanity-check the formula at the extremes. A perfect classifier: E = 0, macro accuracy = 1, plain accuracy = 1. ✓ A random classifier on three balanced classes: plain accuracy 0.333, E = 2n/3, macro accuracy = 1 − 4/9 = 0.556. So **a coin-flipping three-class model has a macro accuracy of 0.556, not 0.333.** That is the floor you should be reading "0.900" against. The general rule: for *k* classes, macro accuracy = 1 − 2E/(kn), so the inflation gets worse as the number of classes grows.

**Lesson 3: you can reconstruct the per-class recalls from macro metrics plus class sizes.**

This is the trick that extracts the clinically decisive number from a paper that does not print it.

Two facts are given for the training set. Macro sensitivity = 0.900, which is the *unweighted* mean of three recalls. Plain accuracy = 0.850 (from Lesson 2), which is the *size-weighted* mean of the same three recalls. The class sizes are 35, 35 and 210.

Write R_IP, R_A and R_C for the three recalls.

Unweighted: (R_IP + R_A + R_C)/3 = 0.900, so R_IP + R_A + R_C = 2.700.

Weighted: (35·R_IP + 35·R_A + 210·R_C)/280 = 0.850, so 35·R_IP + 35·R_A + 210·R_C = 238.

Substitute R_IP + R_A = 2.700 − R_C into the second equation:

35 × (2.700 − R_C) + 210·R_C = 238
94.5 + 175·R_C = 238
R_C = 143.5 / 175 = **0.820**

And therefore R_IP + R_A = 1.880, so the two case classes average **0.940**.

Now read what that means. **Control recall 82.0%: about 38 of the 210 controls were labelled as having PAS.** Case recall 94.0%: about 4.2 of the 70 cases were missed. Total errors 38 + 4.2 = 42.2, which matches the 42 predicted by Lesson 2. The reconstruction is internally consistent.

Note the direction of the surprise. The macro average of 0.900 is *higher* than the plain accuracy of 0.850 precisely because the biggest class — the controls, 75% of the training set — performs *worst*. Unweighted averaging rewards doing well on the two small case classes. Whenever macro accuracy exceeds plain accuracy, the majority class is the weak one, and in a screening test the majority class is the one whose false-positive rate decides whether the test is usable.

**Lesson 4: a matching ratio sets the prevalence, and the prevalence you need is usually printed somewhere else in the same paper.**

This list has made the prevalence point before (techniques 357, 364 and 381). What is new here is where the correct denominator comes from: **the authors supply it themselves, in the Discussion, several pages from the results it invalidates.**

The Discussion states that "in our cohort of individuals undergoing NIPT with prior cesarean delivery or other uterine surgery, PAS prevalence ranged from 2.14% to 2.55% across centers." Independently, 265 cases out of 11,041 screened = 2.40%. So the reader has the real number without leaving the paper.

Now redo the positive predictive value. Take the paper's own binary PAS-versus-control model: sensitivity 0.900, specificity 0.738.

In the study cohort, prevalence 25%:
PPV = (0.900 × 0.25) / [(0.900 × 0.25) + (0.262 × 0.75)] = 0.225 / 0.4215 = **53.4%**

In the real population, prevalence 2.40%:
PPV = (0.900 × 0.0240) / [(0.900 × 0.0240) + (0.262 × 0.9760)] = 0.0216 / 0.2773 = **7.8%**

The same model. The same sensitivity and specificity. A sevenfold difference in what a positive result means, driven entirely by a design choice the authors made for statistical convenience.

Using the reconstructed multiclass numbers instead (case recall 0.940, control false-positive rate 0.180) gives 63.5% in the study cohort and **11.4%** in the real population — a 5.6-fold drop.

Make it concrete, per 1,000 women with prior uterine surgery, at 2.40% prevalence:

- 24 have PAS, 976 do not
- the model flags **277** of them
- of those, 21.6 have PAS and 255.7 do not
- 2.4 cases are missed
- 27.7% of the entire screened population is flagged
- 1 positive in 12.8 is a true positive

And the other side of the ledger, which deserves more emphasis than the paper gives it: negative predictive value 99.67%. **A negative result reduces PAS risk from 1-in-42 to about 1-in-300.** For a condition where missing the diagnosis means unanticipated catastrophic haemorrhage, that is a clinically meaningful piece of reassurance, and it is the use case this test is actually suited to. Rule-out, not rule-in.

**Two shorter habits, worth building:**

**Rank cohorts by their lower confidence bounds, not their point estimates.** By point estimate the cohorts rank: training 0.973, PLUS 0.946, BGI validation 0.937, Illumina 0.908, Life 0.882. By lower bound: training 0.958, BGI validation 0.884, Illumina 0.857, Life 0.826, **PLUS 0.811**. The PLUS cohort moves from second to last. A point estimate tells you where the best guess sits; the lower bound tells you what the data can rule out. When those two orderings disagree, something about the cohort's size or stability deserves a question — here, the PLUS interval is 4.5 times wider below its estimate than above it, while every other cohort's is near-symmetric.

**Re-derive every percentage in the baseline table.** It takes two minutes and it tells you whether the table was checked. Of the 27 percentages I re-computed from Table 1, 26 were right to a rounding digit and one was not: 6 of 126 printed as 5.76% instead of 4.76%, leaving the column summing to 101.06%. The error changes nothing substantive. Its value is as a signal: a table nobody re-added is a table whose other numbers you should re-add too — which is why finding only one error here is itself reassuring.

## 6. Jargon Translator

**Placenta accreta spectrum (PAS)** — the placenta growing abnormally into the wall of the uterus instead of detaching cleanly after birth. Three grades, by depth: **accreta** (stuck to the muscle), **increta** (invading the muscle), **percreta** (right through the uterine wall, sometimes into the bladder). This paper combined increta and percreta into one "severe" group, which is standard, because those two carry a similar surgical risk.

**NIPT (non-invasive prenatal testing)** — a blood test, usually around 12–16 weeks, that sequences the DNA fragments floating in the mother's blood. Some of those fragments come from the placenta. It is used routinely to screen for Down syndrome and other chromosome problems. The point of this paper is that the same sequencing data contains other information nobody was using.

**Cell-free DNA (cfDNA)** — short DNA fragments circulating loose in the blood, released when cells die. In pregnancy, some come from the mother's blood cells and some from the placenta.

**Promoter** — the stretch of DNA just in front of a gene that acts as its on-switch. **Transcription start site** is the exact point where reading of the gene begins.

**Promoter profiling / fragmentomics** — the clever bit. DNA in cells is wound around protein spools called nucleosomes. When a gene is switched on, its promoter is stripped bare of spools so the cellular machinery can get in. Bare DNA is chewed up more easily, so *fewer* fragments from that region survive into the blood. So low coverage at a gene's promoter in cfDNA is indirect evidence that the gene was switched on in whatever tissue released the DNA. You are reading gene activity from a blood test, sideways.

**Nested case-control study** — cases and controls drawn from inside a larger pre-existing group whose samples were banked before anyone knew the outcomes. Stronger than ordinary case-control, because the measurement cannot have been affected by knowing who got sick.

**Propensity score matching (PSM)** — pairing each case with controls who look similar on chosen characteristics, to stop those characteristics explaining the difference. The **caliper** (here 0.2 standard deviations) is how close a match has to be before it counts. **Standardised mean difference** below 0.1 is the usual check that the matching worked.

**1:3 matching ratio** — three controls for every case. It buys statistical power cheaply, and it is why this study's PAS prevalence is 25% rather than the real 2.4%.

**AUC / AUROC** — the chance that the model scores a randomly chosen case higher than a randomly chosen control. 0.5 is a coin flip; 1.0 is perfect. It says nothing about where you set the cut-off or what a positive result means.

**Macro-average** — average the metric across classes giving each class equal weight, regardless of how many people are in it. Makes small classes count as much as large ones. See Statistics Spotlight, Lessons 2 and 3, for what it hides.

**One-versus-rest** — turn a three-class problem into three yes/no problems: this class against the other two, three times over.

**Sensitivity** — of the people who have the condition, the fraction the test catches. **Specificity** — of the people who do not, the fraction the test correctly clears. **Recall** is another word for sensitivity. **PPV (positive predictive value)** — of the people who test positive, the fraction who actually have it; this one depends on how common the condition is. **NPV** — of those who test negative, the fraction who genuinely do not have it.

**Recursive feature elimination (RFE)** — repeatedly train a model, throw out the least useful inputs, retrain, repeat, until a small set remains.

**Nested cross-validation** — an outer loop that splits off test data, and an inner loop *within* the training part that makes all the choices (which features, which settings). The outer test data must touch none of those choices. See Lesson 1 for the step that escaped here.

**Out-of-fold prediction** — each person's score comes from a model trained on the other folds, never on them. The right way to report cross-validated performance.

**SVM-RBF (support vector machine with a radial basis function kernel)** — a classifier that draws a curved boundary between groups rather than a straight line.

**Argmax decision rule** — with three classes, simply pick whichever class the model scores highest. Unlike a yes/no test it needs no probability cut-off, which is why there is no operating point here that could be set in the wrong place.

**DESeq2, limma-voom, Wilcoxon rank-sum test** — three ways of asking whether a measurement differs between groups. The first two model raw counts; the third is a rank-based test on normalised values. Because all three operate on the same underlying data, agreement among them is much weaker evidence than three independent tests agreeing.

**TPM (transcripts per kilobase million)** — a within-sample normalisation, so that two samples sequenced to different depths become comparable. Done per sample, as here, it cannot leak information between cohorts.

**False discovery rate (FDR)** — the expected fraction of your "significant" findings that are flukes. The standard correction when you run thousands of tests. Not reported in this paper.

**Mfuzz, CIBERSORT, GO/KEGG enrichment** — exploratory tools: Mfuzz groups genes with similar patterns across groups; CIBERSORT estimates which immune cell types a signal might come from; GO and KEGG ask whether a gene list is enriched for known biological pathways. All three are hypothesis-generating. Treat their output as suggestion, not evidence.

**Placenta previa / low-lying placenta** — the placenta sitting over or near the cervix. Visible on routine ultrasound, and the single strongest clinical marker of PAS risk. In this study it was present in 8.6% of controls and 78.6% of severe cases, and was deliberately not matched on.

**FIGO classification** — the International Federation of Gynecology and Obstetrics grading system, here applied by the surgeon's assessment at the time of delivery rather than by examining tissue under a microscope.

## 7. What You Can (and Can't) Say

**You can say:**

- A multicentre Chinese study of 1,060 women with prior uterine surgery found that patterns in the cell-free DNA sequencing data from a routine 16-week NIPT blood test can distinguish, months in advance, women who will turn out to have placenta accreta spectrum — and can separate the severe form from the mild form.
- The blood samples genuinely preceded the diagnosis by around five months, which makes this prediction rather than detection.
- The finding held up on two separate hospitals' samples run on two different sequencing platforms, with macro-AUCs of 0.882 and 0.908. That cross-platform reproducibility is the strongest evidence in the paper.
- The test's real strength is reassurance: a negative result takes PAS risk in this population from about 1-in-42 down to roughly 1-in-300.
- It requires no extra blood draw and no new assay, because it reuses sequencing data that already exists. That is a genuine and unusual translational advantage.
- The authors call the work exploratory and say prospective studies in larger unselected populations are needed. They are right.

**You can't say:**

- **"The test is 97% accurate."** The 0.973 comes from the same people whose data chose the candidate genes, and it is a macro-average, not an accuracy. The defensible figure is 0.882 to 0.908, from the external cohorts.
- **"A positive result means you probably have PAS."** At the real population rate the paper itself reports, a positive result carries roughly an 8% to 11% chance of PAS. Nine to twelve of every thirteen positives would be false alarms.
- **"This can replace or triage ultrasound."** No comparison with ultrasound was performed. Placenta previa alone — one finding on a scan these women already have — achieves a macro-AUC of about 0.72, and no model combining previa with the standard clinical risk factors was ever fitted. The incremental value over existing clinical assessment is unknown.
- **"It works for pregnant women generally."** Every participant had a history of uterine surgery and had chosen NIPT. Nothing here speaks to women without that history.
- **"The 15 genes reveal the biology of PAS."** Five of the fifteen are given a mechanism. The other ten include three microRNAs, two uncharacterised loci, a long non-coding RNA and two olfactory receptor genes. These are DNA fragmentation patterns, not gene expression measurements, and the link to biology is indirect by the authors' own account.
- **"It's validated and ready to use."** It is a retrospective analysis of banked samples with no prospective evaluation, no published code, no decision-curve or cost analysis, and no evidence that acting on the result improves outcomes. The authors say so themselves.
- **"It was proven on independent data."** The two external cohorts are external centres and external platforms, which is what matters most for a sequencing assay — but the lead site is the first and last authors' own department, and all three hospitals sit within the same two university networks. Different machines and different patients; not different investigators.

**This is education, not medical advice.** If you are pregnant and have had a caesarean or other uterine surgery, the things that actually matter today are a careful surgical history, an ultrasound that specifically looks at where the placenta sits relative to the scar, and delivery at a centre equipped for major obstetric haemorrhage if there is any suspicion. Those are decisions for your obstetrician. This test does not exist as a clinical service anywhere.

## 8. Bottom Line for Your Life

Two things to take from this one.

**For reading papers:** this is the paper that teaches you to ask *where the candidate list came from*. The Methods section here describes its cross-validation with real care — nested folds, inner-loop hyperparameter tuning, out-of-fold predictions — and all of that is correct. The flaw sits one step earlier, in a sentence most readers skim: the 211 genes were chosen from the same 280 people. Careful nesting of the later steps is exactly what makes an escaped earlier step hard to see. The tell is the gap between internal and external performance. When internal is 0.973 and external is 0.882, believe 0.882.

Then ask *what the headline number is an average of*. "Macro-average" in front of accuracy is not a technicality; here it adds six points to accuracy and hides the fact that 18% of healthy controls were flagged as having PAS. One line of algebra — plain accuracy = 1 − 1.5 × (1 − macro accuracy) for three classes — gets you back to the real figure, and a second line recovers the per-class numbers the paper left in a supplement.

Then ask *what the prevalence was, and whether it was chosen*. Here it was chosen: three controls per case, 25% prevalence, ten times the real rate. And the real rate is printed in the paper's own Discussion. Two minutes of arithmetic turns "macro-AUC 0.973" into "one in nine to one in thirteen positives is real," which is the number that decides whether a test gets used.

**For the subject itself:** do not lose the genuinely good news in the critique. Fragments of DNA in a blood sample taken at four months of pregnancy carry a detectable signal about something that will not become visible for another five months, and that signal survives being measured on three different sequencing machines in three different hospitals. That is a real result. The right way to read this paper is as a strong proof of concept whose headline number is six points too generous and whose most useful clinical property — a negative result that is genuinely reassuring — is the one the authors under-sold while chasing the one they oversold.

---

## Appendix: the pre-registered questions, verification, landmark screen, and status on 2026-11-29

### The three questions written down yesterday, before reading

Recorded on 2026-11-28, verbatim from the plan, with how the paper answered them.

**Question 1.** *"Was the recursive feature elimination across five algorithms performed INSIDE the resampling loop or once on the full training set, and was the 15-gene panel fixed before any validation cohort was scored (311, 355)?"*

**Answered, and it is the most important finding.** The RFE *was* inside the loop, properly: "RFE was performed within a nested stratified 10-fold cross-validation framework… hyperparameters for each algorithm were optimized through grid search in an inner cross-validation loop on the training folds. All performance metrics reported for the training cohort were computed from out-of-fold predictions." That is better practice than most papers in this list.

But the **211-gene candidate universe was created once, on the whole training cohort**, before the loop. The discovery set was built from the BGI training cohort by 1:1 matching (35 vs 35 for each case type, per Figure 3A), using all 70 training cases. So every outer fold's held-out samples had already helped choose the feature space. The 15-gene panel *was* fixed before external scoring, which makes the external AUCs clean — but the internal 0.973 is not interpretable. This is technique 355 extended from the hyperparameter that escapes to the pre-filter that escapes, and it became technique 391.

**Question 2.** *"The design is a nested case-control with propensity matching at 795 controls against 265 cases, so prevalence is set by the MATCHING RATIO, not the population — what is placenta accreta's actual prevalence among women with prior uterine surgery, and what would a macro-AUC-0.973 model's PPV be at that prevalence (357, 381)?"*

**Answered, from the paper's own Discussion.** PAS prevalence in the source population: "ranged from 2.14% to 2.55% across centers," and 265/11,041 = 2.40%. Study prevalence 265/1,060 = 25.0%, a 10.4-fold inflation. PPV using the paper's binary model (sensitivity 0.900, specificity 0.738): **53.4% at study prevalence, 7.8% at real prevalence.** Using the reconstructed multiclass figures (case recall 0.940, control FPR 0.180): 63.5% and **11.4%**. Per 1,000 women: 277 flagged, 21.6 true positives, 255.7 false, 2.4 missed. NPV 99.67%. The paper computes none of this.

**Question 3.** *"A macro-average gives equal weight to increta/percreta (126), accreta (139) and controls (795) — what are the PER-CLASS sensitivities and specificities, and is there a three-by-three confusion matrix, because the clinically decisive distinction is increta/percreta FROM accreta rather than either from controls (345, 366)?"*

**Partly answered, and the gap was fillable by reconstruction.** Confusion matrices exist in Figure 6E and per-class metrics in Table S6 — but as an image and a supplementary file, never as numbers in the text. Table 2 gives macro values only. So I reconstructed them: macro accuracy 0.900 implies plain accuracy 0.850 and 42 errors of 280; combining that with macro sensitivity 0.900 and the class sizes 35/35/210 forces **control recall 0.820 and mean case recall 0.940** — i.e. about 38 of 210 controls misclassified as PAS. The reconstruction is self-consistent (37.8 + 4.2 = 42.0 errors) and I verified it against a concrete plausible confusion matrix which reproduces macro accuracy 0.900 and macro sensitivity 0.9016. These became techniques 392 and 393.

The sub-question about increta/percreta versus accreta specifically *is* addressed by the paper: a dedicated binary classifier achieved AUC 0.981 in training (CI 0.946–1.000) and 0.913–0.950 in validation. The validation range is the credible one; the training CI touching 1.000 reflects a 70-person sample whose own comparison defined the gene universe.

### Verification performed

All arithmetic checked with an independent script (`verify_pas.py`).

**Confirmed correct in the paper:**

- Source cohort: 6,114 + 2,524 + 2,403 = 11,041 ✓
- Analysed cohort: 126 + 139 + 795 = 1,060 ✓, and 795 = 3 × 265, confirming 1:3 matching ✓
- Training set: 35 + 35 + 210 = 280 ✓
- Gene pool: 23-gene and 15-gene panels combining to 29 candidates implies 9 shared genes — arithmetically consistent ✓
- Source-population prevalence 265/11,041 = 2.40%, consistent with the stated 2.14–2.55% per centre ✓
- 26 of the 27 percentages I re-derived from Table 1 ✓

**Error found in the paper:**

- Table 1, 24-hour postpartum blood loss ≤1000 mL in increta/percreta: printed as 6 (**5.76%**). 6/126 = **4.76%**. Counts are correct (6 + 82 + 38 = 126) and the other two percentages are correct, so the printed column sums to 101.06% rather than 100.06%. One-digit slip, no bearing on conclusions.

**Derived by me, not in the paper:**

- Plain accuracy from macro accuracy: training 0.850, BGI validation 0.803, PLUS 0.825, Illumina 0.812, Life 0.796 — a 5.0 to 6.8 point haircut on every cohort
- Per-class recalls (training): control 0.820, mean case 0.940; ~38 of 210 controls flagged as PAS
- PPV at real prevalence: 7.8% (binary model) to 11.4% (multiclass reconstruction); NPV 99.67%
- Placenta previa alone as a three-class predictor: **macro-AUC 0.722** (I/P vs rest 0.829, accreta vs rest 0.596, control vs rest 0.742)
- Cohort ranking by lower confidence bound inverts the PLUS cohort from 2nd to 5th; PLUS interval asymmetry 4.5:1 versus 1.1–1.4:1 for every other cohort
- Multiplicity bounds: 211 genes called from an unstated number of promoters; expected false positives range from ~2–5 (if the three tests were independent) to ~750–2,000 (if effectively one test), a span of several hundred-fold that one FDR value would have closed
- Panel mechanism coverage: 5 of 15 genes given a mechanism, 10 not (3 microRNAs, 2 uncharacterised loci, 1 lincRNA, 2 olfactory receptor genes, 2 protein-coding)

**Provenance notes:** the full text was read from PMC in its entirety. Table 1 and Table 2 were read as text. Figures 1–6 and supplementary Tables S1–S7 are images or separate files I could not read; wherever a number lives only there I have said so rather than inferring it. The validation cohort sample sizes and the per-class confusion matrices fall into that category. Funding and competing-interest statements were read directly from the article and are quoted, not paraphrased from a database. Author list, journal, volume, issue, pages, PMID, PMCID and DOI were confirmed against the live PubMed record.

### Landmark screen, 2026-11-29

Screened PubMed for high-impact medical-AI papers published 2026-11-22 to 2026-11-29. **One record returned: PMID 43104024**, the *Nature* Author Correction already assessed on 2026-11-28 and found not to change any reported result. **Nothing displaced the queue for the sixth consecutive day.**

### Status

**Queue:** shelf item (P) decoded and ticked. **One spare remains — (Q)**, the LLM-in-neurology scoping review (PMID 43056665, *Neurol Clin Pract*, PROSPERO CRD420251082465), re-checked today with still no PMC copy, so abstract-only when taken. **A restock is due within the next one to two runs.**

**Tomorrow's run (2026-11-30) takes the gait foundation model, PMID 42995231, abstract-only.** Today is day 21 with no PMC copy, re-checked, and 2026-11-30 is its recorded abstract-only date. DOI 10.1038/s41591-026-04724-9. It carries the largest multiplicity problem this list has faced: **1,887 of 3,210 tested phenotypes called significant — 58.8% of all tests.** First question: what false discovery rate procedure, if any, ran across those 3,210 tests. Having just worked through a paper that reported no FDR at all on an unstated number of promoters, the contrast should be instructive either way.

**Watch item:** PM Heart trial results (protocol PMID 42893738), quarterly.

**Standing offers, not yet taken up:** upgrade the abstract-only entries (Gulshan #2, Ardila #8, McKinney #10) if PDFs are supplied; retrofit summary #1 (Vishwanath) with a Statistics Spotlight; upgrade entries 68, 76 and 82 if PMC bodies appear.

**Techniques added today: 391–400.** The queue now holds 400 numbered techniques.

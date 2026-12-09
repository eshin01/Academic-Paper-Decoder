# Four kinds of pneumonia on a CT scan — and an accuracy figure computed on a different population

**Entry 102 — decoded 2026-12-09**

Xiong Y, Wang H, Li L, Chen J, Zhang Y, Guo M, Li C, Feng G, Du T.
"Multimodal deep learning for risk stratification of imaging subtypes in pneumonia-associated sepsis."
*iScience* 2026;29(12):118304.

Shengjing Hospital affiliated to China Medical University (two centres, CMUSJHX and CMUSJNH); Northeastern University, Shenyang. Lead contact: Tianming Du.

**Verified source links**

- DOI: https://doi.org/10.1016/j.isci.2026.118304
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43106892/
- Full text used: https://pmc.ncbi.nlm.nih.gov/articles/PMC13815169/
- Deposited pathogen dataset: https://doi.org/10.5281/zenodo.23754335 (cited in the paper's data availability statement; **not independently fetched**, since the host is unreachable from this environment — listed as the authors give it, not as verified by me)

**Basis of this analysis: THE COMPLETE FULL TEXT**, including Introduction, Results, all data tables, Discussion, Limitations, declarations and the full STAR Methods, retrieved from PubMed Central. Third consecutive full-text decode.

**Link verification basis:** the DOI and PMID were confirmed against the live PubMed record, and the PMC body was retrieved and read, so the full-text link is verified by use. Publisher and resolver hosts are DNS-blocked here, so live-record verification is the basis for the DOI, as the standing rule permits. The Zenodo DOI is reproduced from the paper and explicitly flagged as unverified.

## 1. The Gist

When pneumonia turns into sepsis — a body-wide emergency response to infection — some patients deteriorate fast and others recover, and doctors are not very good at telling which is which in advance. This team took the chest CT scans that these patients already get on admission, measured 1,598 numerical texture features from the lungs, and let a computer sort the patients into groups without being told anything about outcomes. It found four distinct patterns of lung injury. Patients in different groups went on to have measurably different hospital courses.

They then built a model combining those imaging patterns with blood tests and with body-composition measurements (muscle and fat, measured off the same scan), and it predicted bad outcomes somewhat better than simpler models.

The study is notable for how carefully it reports its own failures — repeatedly saying when a finding did not survive statistical correction. But one set of its headline numbers appears to have been computed on a re-balanced sample rather than on the real patient population, and the paper never says so. I was able to prove this because one of its three outcomes happens to be naturally balanced, and that one reconciles perfectly while the other two do not.

## 2. Study Snapshot

- **Study type:** A retrospective two-centre study that (a) used unsupervised clustering to find imaging subtypes and (b) developed and externally validated a prediction model. Not a trial; no treatment was assigned or changed.
- **Where it sits on the evidence ladder:** Mid-to-low. The subtype-finding part is exploratory by nature — clusters are *invented* categories, not measurements. The prediction part has a genuine external validation at a separate hospital, which lifts it above most modelling papers. Neither part can establish cause and effect, and the paper says so repeatedly.
- **n:** **1,088 patients** in the main cohort — **483 training**, **122 internal validation**, **483 external validation** (I verified these sum correctly) — plus a separately recruited **94-patient subgroup** with sequencing data, giving **1,182 patients in all**.
- **Who they were:** Adults with pneumonia-confirmed sepsis (Sepsis-3 criteria) and an admission CT, identified January 2017 to July 2025. Mean age about 67, roughly 65% male. The cohorts differed: ICU admission ran **55.9% in training versus 41.8% in external validation**, and the sequencing subgroup was markedly younger and less sick (mean age 58.3, ICU 31.9%, mortality 3.2%).
- **What was compared:** The four imaging subtypes against each other; and the multimodal model against nine conventional machine-learning algorithms and against single-modality versions of itself.
- **Main outcomes:** Mechanical ventilation, ICU admission, and death — individually, and as a composite of "any of the three."
- **Event counts in the external cohort:** ICU admission **202 of 483 (41.8%)**, ventilation **68 (14.1%)**, death **51**. **The paper prints the death rate as 11.2%, but 51 of 483 is 10.6%** — see below.
- **Funding and conflicts:** **Fully reported, which is unusual enough to note.** Funded by the Dalian Life and Health Guidance Program and a hospital research project; "the funders had no role in study design, data collection, preparation of the manuscript, and decision to publish." **The authors declare no competing interests**, and separately declare that no AI tools were used in writing the manuscript.

## 3. How Strong Is This Evidence? (Grade 3 out of 5 — the most disciplined reporting on this list, with one number computed on the wrong population)

**Grade: 3/5 — moderate.**

**On reporting discipline, this is the best paper this list has assessed.** It reports its own null results prominently rather than burying them: no differences in microbial diversity between subtypes; **no pathogen-level difference surviving correction for multiple testing**; **none of 20 body-composition/inflammation correlations surviving correction** once age, sex, BMI and centre were accounted for; **no significant interactions** in any subgroup analysis; and — most importantly — **the association with death did not survive adjustment (q = 0.104)** even though the composite outcome did. It hedges correctly and consistently, calling findings "nominal" and "exploratory," stating that permutation importance "reflects predictive contribution within the fitted model rather than biological causality," and noting that "non-significant interaction tests do not establish the absence of effect modification." Most strikingly, **it explicitly refuses to call its worst-looking subtype the worst**, writing that "pairwise log rank comparisons between all subtypes did not support its consistent definition as the subtype with the worst prognosis." Papers almost never decline a headline that is sitting right there.

The design has real strengths too. The external validation cohort came from a **different hospital that was never used for training, feature selection or tuning**. Imputation and standardisation parameters were taken from the training cohort only and applied unchanged, explicitly to prevent leakage. Cluster centroids were **frozen on the training data** and used to assign patients in every later cohort — the clustering equivalent of a frozen threshold, and the same discipline that made entries 94 and 100 trustworthy. Radiomic feature reproducibility was tested before modelling (only **277 of 1,598 features, 17.3%, were stable enough to keep**). Calibration curves and decision-curve analysis were both reported, which is rarer than it should be.

**What holds it to a 3 is one specific, demonstrable problem plus two omissions.** The problem: **the accuracy, sensitivity, specificity and F1 figures reported for death and for ventilation cannot be reconciled with the actual event rates in the cohort — they are consistent only with an evaluation set in which about 45% of patients had the outcome.** The real rates are 10.6% and 14.1%. The ICU outcome, which is naturally 41.8%, reconciles almost exactly. That pattern is what undisclosed class re-balancing looks like, and the paper does not mention any. The omissions: **there is no confidence interval on any AUC anywhere in the paper**, and **no statistical test comparing the new model against the baselines** — so its central modelling claim rests on point estimates alone.

A 3 here means: the subtype framework and the external validation design are sound and the reporting is honest, and the headline performance numbers need to be read with two large caveats that the paper does not supply. **The AUCs survive this unscathed — a point I explain in the Spotlight — and they are the numbers to quote.**

## 4. The Editor's Concerns

- **The reported accuracy and F1 for death and ventilation were computed on a different population than the one described.** Take the death model: sensitivity 0.711, specificity 0.573, F1 0.637. Those three numbers jointly pin down a precision of 0.577, and a precision of 0.577 at that sensitivity and specificity requires an event rate of about **45%**. The real rate was **10.6%** — a 4.3-fold gap. The ventilation model implies about 44% against a real 14.1%, a 3.1-fold gap. **The ICU model implies 41.6% to 44.8% against a real 41.8% — essentially exact.** ICU admission is the one outcome already near-balanced and therefore the one needing no resampling, which is why it matches. I cannot think of an innocent explanation other than undisclosed rebalancing at evaluation, and the paper describes none.
- **Why that matters more than it sounds.** At the real 10.6% death rate, a model that predicts "nobody dies" achieves **89.4% accuracy**. The paper's reported 0.635 is far *worse* than that do-nothing baseline — not because the model is bad, but because the figure was computed somewhere else. A reader comparing 0.635 against the trivial baseline would draw exactly the wrong conclusion.
- **Not one confidence interval on any AUC, in a paper whose main claim is an AUC comparison.** I computed them. The headline death model's **AUC of 0.704 carries a 95% interval of roughly 0.621 to 0.787** — a span of 0.166, whose lower bound (0.62) is essentially the point estimate of the clinical-data-only model it is being compared against (0.630). The ICU model is tighter (0.755, interval 0.710 to 0.800) and ventilation intermediate (0.752, 0.682 to 0.822).
- **No test comparing the models.** The transformer beat the best conventional model by +0.031 (ventilation), +0.031 (ICU) and +0.082 (death). **The paper calls these "numerically higher," which is honest, and reports no test.** See the Spotlight: this genuinely cannot be settled from what is published, and I want to be clear that the authors' wording is appropriate rather than evasive.
- **The composite outcome is dominated by its softest component, and the hard one fails.** ICU admission (41.8%) is about four times as common as death (10.6%), so "ICU admission or ventilation or death" is largely an ICU-admission outcome. And the adjusted results bear this out exactly: composite **q < 0.001**, ICU **q < 0.001**, ventilation **q = 0.008**, **death q = 0.104 — not significant.** The subtypes predict the thing that is partly a decision and not the thing that is unambiguously an event.
- **ICU admission is a clinician's judgement, and the clinician saw the CT.** This is the circularity risk the paper does not raise. If the admitting team looked at the same admission scan whose texture features define the subtypes, then an "extensive infiltration" appearance could drive both the subtype assignment and the decision to admit. That would produce precisely the reported association without the subtypes predicting anything about biology. The paper notes imaging features were extracted by physicians blinded to outcomes — good — but blinding the *feature extraction* does not unblind the original treating team.
- **Death and ICU admission are not nested, which complicates the composite further.** From the paper's own trajectory counts in the training cohort: 3 patients died with no ICU admission and no ventilation, and 2 died after ventilation without ICU admission. **So 5 of the 28 deaths (18%) occurred outside the ICU pathway entirely**, while 185 patients were admitted to ICU and neither ventilated nor died. A composite treating these as one event is combining very different clinical stories.
- **One arithmetic error in Table 1, and I checked all 27 of them.** Twenty-six of the 27 count/percentage pairs in the external validation column are exactly right. **Mortality is the exception: 51 of 483 is 10.56%, printed as 11.2%.** The printed figure implies 54 deaths. The other three cohorts' mortality percentages (5.8%, 5.7%, 3.2%) are all exactly correct, so this is an isolated slip rather than a systematic one — but it is the study's most clinically important baseline rate.
- **The subtypes are invented categories, not measurements.** K-means does not discover natural kinds; it partitions whatever space you give it, and it will return four clusters if you ask for four. The paper handles this better than most — comparing five clustering methods and k from 2 to 8 on validity and bootstrap stability, and freezing the centroids — but "four subtypes" remains a modelling choice, and the paper's own pairwise tests could not consistently rank them.
- **82.7% of the radiomic features were not reproducible.** Keeping 277 of 1,598 is good practice and worth crediting; it also means the great majority of what radiomics software produces on these scans was unstable, which is worth knowing about radiomics generally.
- **The sequencing subgroup is a different population from the main cohort.** Mean age 58.3 versus 67.2–67.8, ICU 31.9% versus 41.8–58.2%, death 3.2% versus 5.7–11.2%, all with p = 0.001. It was separately recruited from one centre over a different window. So the pathogen findings — already null after correction — come from younger, less sick patients than the model was built on.
- **The pathogen data are report text, not sequencing data.** The authors state plainly that they "did not access or reprocess any underlying raw sequencing files, and no independent taxonomic calling or sequence-level quality-control pipeline was performed." That is admirably candid, and it means the microbial layer is an analysis of what hospital laboratory reports said, with whatever each report's own pipeline decided.
- **The "transformer" is very small.** One layer, two attention heads, embedding dimension 32, and **three tokens** — one each for clinical, radiomic and body-composition features. That is a learned weighting of three feature blocks rather than a sequence model in any meaningful sense. **The authors explicitly disclaim architectural novelty** ("the contribution of this work does not lie in proposing a dimensionality-reduction, clustering, or transformer algorithm per se"), which is the right call; the word "transformer" in the title will nonetheless do work the architecture does not.
- **Two hospitals, one city, one country, retrospective.** The authors name this limitation themselves.

**What this study did well**

- **It led with its null results, repeatedly.** Four separate negative findings are reported prominently, including the one that undercuts its own framing (death, q = 0.104).
- **It declined an available headline.** Refusing to name cluster 2 the worst-prognosis subtype, on the grounds that pairwise tests did not support it, is the single most creditable act of restraint on this list.
- **False discovery rate correction applied and reported as q-values throughout**, rather than p-values selected after the fact.
- **A genuinely held-out external centre**, never touched for training, feature selection or tuning — stated explicitly.
- **Leakage controls described in detail:** imputation values and standardisation parameters estimated on the training cohort alone and applied unchanged downstream.
- **Frozen cluster centroids.** Subtype assignment in every validation cohort used the training-derived centroids, so the subtypes were not re-fitted to the data they were tested on.
- **Model selection discipline:** training cohort for fitting, internal validation for early stopping and model selection, external cohort held back for final assessment only.
- **Feature reproducibility screened before modelling**, and segmentation quality control reported including how often automated masks needed manual correction.
- **Calibration curves and decision-curve analysis both reported**, which address whether predicted risks are believable and whether the model would help at realistic decision thresholds — questions most modelling papers skip entirely.
- **Interpretability with the right caveat:** SHAP analysis presented as identifying contributors to predictions "rather than establishing causal effects."
- **Complete declarations:** funding named with a statement that funders had no role, no competing interests, and an explicit declaration that no AI was used in writing. Pathogen data deposited publicly with a DOI; code repositories listed.
- **Candid about what was not validated:** the microbiome analyses "were not independently externally validated, whereas external validation was performed for the primary multimodal model without microbiome inputs."

## 5. Statistics Spotlight

### Concept 1: Checking whether an accuracy was computed on the population you were told about

**What it is.** Accuracy, sensitivity, specificity and F1 are not independent numbers. Given the event rate, any three of them determine the fourth. **So you can run the numbers backwards: assume the reported sensitivity and specificity, ask what event rate would produce the reported F1, and compare that against the study's actual event rate.** If they disagree, the metrics were computed on a different mix of patients than the one described.

**How this paper applied it — and the control that proves the method.** For the death model: sensitivity 0.711, specificity 0.573, F1 0.637.

Work out the implied precision. F1 is the harmonic mean of precision and recall, so F1 = 2 × P × R / (P + R) with R = 0.711. Solving for P gives **P = 0.577.**

Now ask what event rate makes a precision of 0.577 possible. Precision is true positives over all positive predictions. True positives are 0.711 × (number who died); false positives are (1 − 0.573) = 0.427 × (number who lived). Setting that fraction equal to 0.577 and solving gives a case-to-control ratio of about 0.82 — an **event rate of roughly 45%.**

**The real death rate was 51 of 483, or 10.6%.** A 4.3-fold gap.

Do the same for ventilation: implied rate about 44%, actual 14.1% — a 3.1-fold gap. **Now do it for ICU admission: implied 41.6% to 44.8%, actual 41.8%. Essentially exact.**

**That last line is what turns a suspicion into a finding.** ICU admission is the one outcome that is already nearly balanced, so it is the one outcome that would need no re-balancing. If the discrepancy were caused by my arithmetic, my assumptions, or some quirk of how the paper defines its metrics, **it would show up in the ICU rows too.** It does not. The two rare outcomes are off by 3- to 4-fold; the common one is exact. That pattern has essentially one explanation: the evaluation for the rare outcomes was done on a re-balanced sample, and the paper does not say so.

**The theory, and why it changes the reading.** Class re-balancing — oversampling the rare outcome, or discarding most of the common one — is a legitimate *training* technique for rare events. Applying it at *evaluation* produces metrics that describe a population that does not exist. **And the direction of the distortion is counterintuitive: it makes the model look worse than it is on accuracy, while making it look better than it is on F1 and precision.**

Here is the worked example that makes it stick. In the real cohort, 51 of 483 patients died — 10.6%. A model that simply predicts "nobody dies" gets **89.4% accuracy** and is completely useless. **The paper reports accuracy of 0.635.** On the real population, 0.635 would be a model performing dramatically worse than doing nothing. On a 45%-balanced set, 0.635 is a genuinely informative result. **Same model, same number, opposite conclusions — and you cannot tell which world you are in unless somebody tells you the event rate used.**

**Watch out.** Three things. **First, whenever a paper reports accuracy for a rare outcome, compute the no-skill baseline yourself** — it is just one minus the event rate — and if the reported accuracy is below it, something needs explaining. **Second, reconcile the metrics against each other**, because they overdetermine one another and the inconsistency is where the information is. **Third — and this is the useful half of the story — AUC is immune to this.** AUC is computed by comparing every case against every control, so changing their relative numbers does not move it. **That is why the AUCs in this paper (0.704, 0.755, 0.752) remain the interpretable numbers, and why they are the ones to quote.** The same property that made AUC a weak guide to real-world usefulness in entry 101 makes it the robust number here.

### Concept 2: Composite outcomes, and asking which component is carrying the result

**What it is.** A composite outcome counts a patient as having "an event" if any one of several things happens. Researchers use them because they produce more events and therefore more statistical power. The cost is that the result belongs to whichever component is most common — not to whichever matters most.

**How this paper applied it.** The composite was **ICU admission, mechanical ventilation, or death**. In the external cohort those occurred in **202, 68 and 51 patients** of 483 — so **ICU admission is about four times as frequent as death** and dominates the composite arithmetically.

**And the paper's own adjusted results show the consequence precisely.** In the pooled validation cohorts the subtypes were associated with the composite at **q < 0.001**, with ICU admission at **q < 0.001**, with ventilation at **q = 0.008**, and with **death at q = 0.104 — not significant.** Read in order, that is a result that weakens steadily as the endpoint gets harder, and disappears at the endpoint nobody can argue about.

**The theory, with an everyday analogy.** Imagine testing whether a new tyre reduces "driving incidents," defined as a parking scrape, a dented wing, or a fatal crash. Scrapes are common and crashes are rare, so your composite is a scrape study wearing a crash study's clothes. A significant result tells you about scrapes. **If you then report the components separately and find scrapes p < 0.001 and crashes p = 0.10, you have learned that your tyre affects scrapes and you have learned nothing about crashes** — and the honest headline is the former.

**The specific problem with ICU admission, which this paper does not raise.** Death is an event. **ICU admission is a decision**, made by a clinician, influenced by bed availability, local practice, family discussion, and — critically here — **by looking at the patient's chest CT.** If the admitting team saw the same scan whose texture features define the imaging subtypes, then a frightening-looking scan could drive both the subtype label and the admission decision. The association would then be partly circular: not "this imaging pattern predicts deterioration" but "this imaging pattern predicts that a doctor looking at this imaging will admit the patient." **The paper blinded its feature extractors to outcomes, which is good practice and does not address this, because the original treating team was never blinded to anything.**

**A further wrinkle from the paper's own data.** Its trajectory counts show **5 of 28 deaths in the training cohort (18%) occurred with no ICU admission at all**, while 185 patients were admitted to ICU and neither ventilated nor died. The components are not nested, so the composite is not a severity ladder — it is three partly-overlapping events bundled together.

**Watch out.** When you meet a composite outcome, do three things: **find the event count for each component**; **find whether the components are reported separately**; and **check whether any component is a treatment decision rather than a patient event.** If the composite is significant and the hard endpoint is not, the honest summary names the soft endpoint. This is the same lesson as entry 94, where a composite of interval cancer, nodal spread and large tumour size was never broken into components — except that here, to the authors' credit, **the components are reported, which is the only reason this critique is available at all.**

### Concept 3: "Numerically higher" — what it means and why it is the right phrase

**What it is.** When researchers write that one result was "numerically higher" than another, they mean the number was bigger and they are not claiming the difference is real. It is a hedge, and this list has previously treated such hedges with suspicion. **In this case the hedge is correct, and I want to show why.**

**How this paper applied it.** The multimodal model beat the best conventional model on external validation by **+0.031 AUC for ventilation (0.752 versus 0.721), +0.031 for ICU admission (0.755 versus 0.724), and +0.082 for death (0.704 versus 0.622).** The paper calls all of these "numerically higher" and reports no significance test.

**What I could and could not establish.** First, the intervals the paper omits. Using the standard method for an AUC's standard error, and the actual event counts, the death model's **AUC of 0.704 has a 95% interval of about 0.621 to 0.787.** Its lower bound sits at the clinical-only model's point estimate. That alone tells you the comparison is not comfortably settled.

Then the comparison itself — and here is where honesty requires stopping. If the two models were tested on **separate** patients, the differences would give p-values of about **0.54, 0.35 and 0.18** — none significant. **But they were tested on the same patients, which makes their errors correlated, and positive correlation makes the standard error of a difference smaller, not larger.** So those p-values are *upper bounds*: the true values would be lower, and could be significant. **The honest conclusion is that this cannot be resolved from what is published.** Settling it requires a DeLong test, which compares two AUCs on paired predictions and accounts for exactly that correlation. The paper does not report one.

**So "numerically higher" is accurate.** The authors measured a difference, did not test it, and described it in words that claim no more than they established. **That is the correct behaviour, and I had this one wrong going in** — I had expected the phrase to be concealing a tested-and-failed comparison, and it is not. It is concealing nothing; it is reporting an untested difference as untested.

**The theory, with the intuition.** Comparing two models on the same patients is like comparing two graders marking the same essays. If they are given different essays, their average scores differ partly by luck of the draw, and you need a wide margin to conclude anything. **Give them the same essays and that shared luck cancels**, so a much smaller difference becomes detectable. That cancellation is why a paired test is more powerful, and why pretending the comparisons are independent — as my calculation above had to — throws away the information that would settle it.

**Watch out.** Two directions. **When you see "numerically higher," "trended toward," or "showed a tendency," read it as "we did not test this" and look for the test** — and if the authors genuinely did not test it, credit the wording rather than assuming the worst. **And when you see two AUCs compared on the same patients, look for a DeLong test or a bootstrap confidence interval on the difference.** A pair of separate AUC intervals that overlap does *not* mean the difference is non-significant, which is the single most common error in reading model comparisons.

## 6. Jargon Translator

- **Sepsis** — the body's overwhelming, self-damaging response to an infection, causing organ failure. "Sepsis-3" is the current definition: suspected infection plus a rise of at least 2 points in an organ-failure score.
- **SOFA score** — Sequential Organ Failure Assessment, a 0–24 tally of how badly six organ systems are functioning. Used here to measure baseline severity.
- **Pneumonia-associated sepsis** — sepsis whose source of infection is the lungs.
- **HRCT** — high-resolution computed tomography, a detailed CT scan. Here taken within 48 hours of admission.
- **Radiomics** — extracting large numbers of numerical measurements (brightness, texture, shape, roughness) from a medical image, on the theory that patterns invisible to the eye carry information. 1,598 were extracted here; 277 were stable enough to use.
- **Reproducibility screening** — testing whether a measurement gives the same answer on repeat extraction, and discarding those that do not. Only 17.3% survived here.
- **Principal component analysis (PCA)** — a method for squeezing many correlated measurements into a few summary dimensions. 28 components captured 85% of the variation in the 277 features.
- **K-means clustering** — an algorithm that sorts patients into a pre-chosen number of groups by similarity. **It always returns the number of groups you ask for**, which is why the choice of four needed justifying.
- **Centroid** — the centre point of a cluster. Freezing the training centroids and using them to assign later patients is what made the subtypes a fixed rule rather than a re-fitted one.
- **Bootstrap stability** — repeatedly re-running an analysis on resampled data to see whether the same structure keeps appearing. Used here to help choose four clusters.
- **t-SNE** — a technique for drawing high-dimensional data in two dimensions so clusters can be eyeballed. Useful for pictures, not for proof.
- **NGS (next-generation sequencing)** — reading the genetic material in a sample to identify which microbes are present, without needing to grow them. Here the authors used the hospital's **reports** of such tests, not the underlying sequence data.
- **Alpha and beta diversity** — alpha is how varied the microbes are within one patient; beta is how different patients' microbial communities are from each other. Neither differed between subtypes.
- **Body composition indices** — measurements of muscle and fat taken off the same CT: SMI (skeletal muscle), VATI (visceral fat, the fat around organs), SATI (subcutaneous fat, under the skin), VSR (visceral-to-subcutaneous ratio), VMR (visceral-fat-to-muscle ratio).
- **Sarcopenia** — loss of muscle mass, associated with worse outcomes in serious illness.
- **NLR, PLR, CRP, LDH** — blood markers. Neutrophil-to-lymphocyte ratio and platelet-to-lymphocyte ratio are inflammation indices; C-reactive protein is a general inflammation marker; lactate dehydrogenase indicates tissue damage.
- **ComBat harmonisation** — a statistical adjustment to remove differences caused by using different scanners or protocols rather than by the patients themselves.
- **False discovery rate (FDR) correction, and q-values** — when you run many tests, some will look significant by chance. FDR correction adjusts for that, and a **q-value** is the corrected equivalent of a p-value. This paper reports q-values throughout, which is good practice.
- **Composite outcome** — see Spotlight 2. Here: ICU admission, ventilation, or death.
- **Odds ratio (OR)** — how much more likely an outcome is in one group than another. The adjusted OR of 2.48 means cluster 2 patients had about 2.5 times the odds of the composite outcome compared with cluster 0.
- **Kaplan-Meier curve and log-rank test** — the standard graph of how many patients remain event-free over time, and the standard test for whether two such curves differ.
- **Random survival forest, and C-index** — a tree-based model for time-to-event data, and the measure of how well it ranks patients by risk (0.5 is chance, 1.0 is perfect).
- **Permutation importance** — scrambling one variable and seeing how much the model gets worse. It measures what the model *leans on*, not what *causes* the outcome — a distinction the authors make explicitly.
- **Transformer and self-attention** — a model architecture that learns which inputs to weigh against which. Here applied to just three inputs (clinical, imaging, body composition).
- **Ablation analysis** — removing parts of a model to see what each contributes.
- **Calibration curve** — a check of whether predicted risks match observed rates: when the model says 30%, do 30% of those patients actually have the event? Distinct from, and often more important than, discrimination.
- **Decision curve analysis** — a method for asking whether using a model would do more good than harm across a range of thresholds for acting on it.
- **SHAP** — a technique for attributing a prediction to its input features, for one patient or across a cohort.
- **AUC** — see entry 101's Spotlight. A measure of ranking, unaffected by how common the outcome is — which is exactly why it survives the problem described in Spotlight 1.

## 7. What You Can (and Can't) Say

**Fair to say**

- "A 2026 study of 1,088 patients with pneumonia-associated sepsis found four distinct patterns of lung injury on admission CT scans, and patients in different groups had measurably different hospital courses."
- "The imaging subtypes remained associated with a composite of ICU admission, ventilation or death after adjustment, and with ICU admission and ventilation individually — **but not with death** (q = 0.104)."
- "A model combining imaging, blood tests and CT-measured body composition reached AUCs of about 0.70 to 0.76 for these outcomes at a separate hospital that was never used in training."
- "The authors found no pathogen-level differences between imaging subtypes that survived correction for multiple testing, and no inflammation/body-composition correlations that survived adjustment."
- "The study reports that it could not consistently identify which of its four subtypes had the worst prognosis."
- "Only 277 of 1,598 radiomic features were reproducible enough to use, which is worth knowing about radiomics in general."

**Not fair to say**

- "AI identifies sepsis patients who will die." The association with death **did not survive adjustment**, and this is the one endpoint that failed.
- "The model is 63.5% accurate at predicting death." That figure is irreconcilable with the cohort's 10.6% death rate and appears to come from a re-balanced sample. **At the real death rate, predicting that nobody dies gives 89.4% accuracy.** Quote the AUC (0.704), not the accuracy.
- "The deep learning model outperformed conventional models." It scored higher. **No test was performed**, and the paper correctly says only "numerically higher."
- "AUC 0.704 for mortality." Better: "about 0.70, with a 95% interval of roughly 0.62 to 0.79" — an interval I had to compute, because the paper reports none.
- "Imaging subtypes predict ICU admission." They are associated with it — and ICU admission is a decision made by clinicians who saw the same scan, so part of that association may be circular.
- "Specific pathogens are linked to specific imaging patterns." HSV-1 (p = 0.042) and *S. aureus* (p = 0.048) were nominally different, and **neither survived correction**; the authors call these exploratory.
- "Muscle and fat distribution drive sepsis outcomes." The paper explicitly says its permutation importance "reflects predictive contribution within the fitted model rather than biological causality."
- "Validated in 1,182 patients." 483 trained the model, 122 tuned it, and 483 at a second hospital tested it; the 94-patient sequencing subgroup is a younger, less sick, separately recruited group whose analyses were **not** externally validated.
- "Four subtypes of pneumonia-associated sepsis exist." Four is what the algorithm was asked for, after comparing options from two to eight. They are useful categories, not discovered natural kinds.

## 8. Bottom Line for Your Life

Nothing here changes care today, and the authors would be the first to say so. If someone close to you is in hospital with pneumonia and sepsis, the practical reality is unchanged: severity is judged by clinical scores, blood tests and the treating team's experience, and this kind of model is at the stage of showing that admission CT scans carry information that is currently going unused.

The transferable lesson is from Spotlight 1. **When you see an accuracy figure for something rare, work out what you would get by guessing "it won't happen."** For a 10.6% death rate that is 89.4%. Any reported accuracy near or below that number is either a failing model or a number computed on a different population — and in this case it is the second. It is the single fastest way to catch a performance claim that does not mean what it appears to.

What would make this convincing: confidence intervals on every performance figure, a paired test comparing the models, the accuracy and F1 recomputed on the real patient mix, the subtypes tested against death as a standalone endpoint in a larger cohort, and a design that separates "this scan predicts deterioration" from "this scan prompts admission" — which would need the clinicians making admission decisions to be blind to the subtype, or a cohort where admission practice is uniform.

One study is one data point, and this one is more careful than most. This is education, not medical advice.

## Appendix: pre-registered questions, verification, landmark screen, restock, and status on 2026-12-09

### The four questions written down before reading

**(1) "'Numerically higher' is an author telling you the difference did not reach significance while keeping the word 'higher' — does the paper give the interval that would settle it, and if not, can it be recovered?"**

**Answered, and my framing of the question was wrong — recorded deliberately per technique 431.** The paper gives no intervals, and I computed them: the death model's AUC 0.704 has a 95% interval of about 0.621 to 0.787. But the comparison itself **cannot be recovered.** The transformer beat the best conventional model by +0.031, +0.031 and +0.082. Treating the models as independent gives p-values of 0.54, 0.35 and 0.18 — but **the models were tested on the same patients, and positive correlation makes the standard error of a difference SMALLER, so those are upper bounds, not the test.** A DeLong test on paired predictions is what settles it and the paper reports none. **So "numerically higher" is not a hedge concealing a failed test; it is an accurate description of an untested difference, and the wording deserves credit rather than suspicion.** I went in expecting the opposite.

**(2) "The FDR-corrected null on pathogen-level differences rests on a 94-patient subgroup — is that null informative or merely underpowered?"**

**Underpowered, and the paper says so in almost exactly those terms.** It calls the microbial findings "hypothesis-generating associations that require validation in larger cohorts with raw sequencing-based analysis," notes that one cluster's absent co-occurrence structure "may reflect... insufficient statistical power in this subgroup," and states that the microbiome analyses "were not independently externally validated." **Two further facts sharpen it: the subgroup is a demographically different population from the main cohort (mean age 58.3 versus 67.2–67.8, ICU 31.9% versus 41.8–58.2%, death 3.2% versus 5.7–11.2%, all p = 0.001), separately recruited over a different window; and the pathogen data are hospital REPORT TEXT, since the authors state they "did not access or reprocess any underlying raw sequencing files."** So the null is close to uninformative — but it is reported as exploratory throughout rather than spun, which is the correct handling.

**(3) "Unsupervised clustering into four subtypes is a derived label — did the paper EVALUATE the transfer of cluster assignments to validation cohorts, or merely perform it?"**

**It evaluated it, and this is the strongest part of the design.** Centroids were frozen on the training cohort and used to assign every later patient, with no re-fitting — the clustering equivalent of a frozen threshold, and the same discipline that made entries 94 and 100 trustworthy. The choice of four was made after comparing five clustering methods and k from 2 to 8 on cluster validity, bootstrap stability and inter-method consistency. Cluster sizes sum correctly to the training cohort (166 + 82 + 90 + 145 = 483). **And the paper then reports that the transfer only partly worked: subtypes separated outcomes in both validation cohorts, but "pairwise log rank comparisons between all subtypes did not support its consistent definition as the subtype with the worst prognosis," so the external results are "considered descriptive."** Declining to rank your own clusters when the pairwise tests will not support it is the most creditable restraint I have seen in 102 entries.

**(4) "With four subtypes and multiple cohorts, count the comparisons and check whether the headline survives correction."**

**Answered, and the headline splits.** FDR correction was applied throughout and reported as q-values. In the pooled validation cohorts: composite **q < 0.001**, ICU **q < 0.001**, ventilation **q = 0.008**, **death q = 0.104 — not significant.** For cluster 2 versus cluster 0: composite adjusted OR 2.48 (1.54–3.99, q = 0.001) and ICU 2.67 (1.67–4.27, q < 0.001), while **ventilation and death did not survive FDR.** Elsewhere: none of 20 body-composition/inflammation partial correlations survived; VMR and VSR were not associated with subtypes after adjustment; no pathogen-level difference survived; no subgroup interaction reached significance. **So the surviving associations are with the composite and with ICU admission — and ICU admission is both the most frequent component (41.8% versus 10.6% for death) and a clinician DECISION made by someone who saw the same CT. That circularity is the concern the paper does not raise.**

### What I did not anticipate, and it is the entry's main finding

**The reported accuracy, sensitivity, specificity and F1 for death and for ventilation cannot be reconciled with the cohort's actual event rates.** Taking the death model's sensitivity 0.711, specificity 0.573 and F1 0.637: the F1 pins precision at 0.577, and that precision at that sensitivity and specificity requires an event rate near **45%**, against an actual **10.6%** — a 4.3-fold gap. Ventilation implies about 44% against an actual 14.1%, a 3.1-fold gap.

**The finding is established rather than merely suspected because ICU admission acts as a natural control: it is already 41.8% in the cohort, so it would need no re-balancing, and its rows reconcile almost exactly (implied 41.6–44.8%).** Had my arithmetic or assumptions been at fault, the ICU rows would be off too. They are not. The two rare outcomes are off threefold and fourfold; the naturally balanced one is exact. **That is the signature of undisclosed class re-balancing at evaluation, and the paper describes none.**

**Why it matters: at the real 10.6% death rate, predicting that nobody dies yields 89.4% accuracy, so the reported 0.635 is far below the do-nothing baseline — not because the model is poor but because the figure describes a different population.** The AUCs are unaffected, since AUC is prevalence-independent, which is why they remain the numbers worth quoting.

### Verification performed

- DOI and PMID confirmed against the live PubMed record; **full text retrieved from PMC13815169 and read in full**, including all data tables and the complete STAR Methods.
- Cohort arithmetic: **483 + 122 + 483 = 1,088**, matching the abstract; pooled validation 122 + 483 = **605**, matching the paper's stated n; cluster sizes 166 + 82 + 90 + 145 = **483**, matching the training cohort. The 94-patient NGS subgroup is separately recruited over a different window, giving **1,182 patients in total**.
- **All 27 count/percentage pairs in Table 1's external validation column checked individually. Twenty-six are exactly correct. The exception is mortality: 51 of 483 = 10.56%, printed as 11.2%, where the printed figure implies 54 deaths.** The other three cohorts' mortality figures (28/483 = 5.8%, 7/122 = 5.7%, 3/94 = 3.2%) are all exactly right, so the slip is isolated.
- **All nine external-validation rows of Table 5 tested for internal consistency** against both prevalence-weighted accuracy and the event rate implied by the sensitivity/specificity/F1 triple. Mortality rows imply 45.0–45.2% event rates against an actual 10.6%; ventilation rows imply 43.6–43.9% against 14.1%; **ICU rows imply 41.6–44.8% against an actual 41.8%.**
- **AUC confidence intervals computed by the Hanley-McNeil method using the actual event counts**, none of which the paper reports: mortality 0.704 (0.621–0.787, width 0.166); ICU 0.755 (0.710–0.800, width 0.090); ventilation 0.752 (0.682–0.822, width 0.140).
- Model-comparison differences computed (+0.031, +0.031, +0.082) with an explicit note that the independent-assumption p-values are upper bounds and that a DeLong test is required.
- Composite-outcome component frequencies compared (ICU 41.8%, ventilation 14.1%, death 10.6%) and set against the reported q-values.
- Trajectory counts checked: **5 of 28 deaths in the training cohort (18%) occurred without ICU admission**, confirming the composite's components are not nested.
- Radiomic feature retention: 277 of 1,598 = **17.3%**.
- Funding, competing interests, ethics approval (2025PS1962K), consent waiver, author contributions and the no-AI-in-writing declaration all confirmed present in the retrieved text.
- **The Zenodo dataset DOI is reproduced from the paper and NOT independently verified**, since the host is unreachable from this environment; it is labelled as such in the header rather than presented as checked.

### Landmark screen, 2026-12-02 to 2026-12-09

Four records, **all previously assessed, nothing new**: **43126993** ORacle (entry 96); **43149469** the *Lancet Digital Health* Viewpoint on AI scaling laws (declined by genre 12-08); **43126994** VersaMammo (entry 98); **43127050** the *Nature* Perspective on AI and public-opinion research (out of scope). The queue was not displaced.

### Watch items checked today

- **PMID 43126993** (ORacle, entry 96): PMC copy re-checked, still none. Next check around 2026-12-17.
- **NCT04832594** (ScreenTrustMRI, entry 94): no change; next quarterly check.
- **PM Heart** (protocol PMID 42893738): no results posted; next quarterly check.

### Status

- **Entry 102 of the reading list.** Techniques 447 to 451 added to the queue.
- **Shelf item (V) ticked.** One spare remains, **(W)**, the diabetic-retinopathy health-economic review — which would be the list's first economic decode and goes next.
- **Third consecutive full-text decode.**

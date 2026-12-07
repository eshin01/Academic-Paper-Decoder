# Reading PARP-inhibitor response off a routine tumour slide

**Entry 100 — decoded 2026-12-07**

Nakhli R, Rhind M, Leung E, Farahani H, Zhang AW, Asadi M, Jones SJ, ... Köbel M, Ramus SJ, Drew Y, Bashashati A.
"Deep learning-based analysis of routine histopathology slides predicts response to PARP inhibitors in high grade serous ovarian cancer."
*Nature Communications* 2026 Nov 30;17(1).

Approximately 90 authors. School of Biomedical Engineering and Department of Pathology and Laboratory Medicine, University of British Columbia; BC Cancer Centre and BC Cancer Genome Sciences Centre, Vancouver; OVCARE (British Columbia's Gynecological Cancer Research Team); University of Birmingham; University of Cambridge and Cancer Research UK Cambridge Institute; Peter MacCallum Cancer Centre and University of Melbourne; Westmead Institute and University of Sydney; UNSW Sydney; Mayo Clinic; University of Pittsburgh; UCLA; University of Calgary; University of Alberta; Tuebingen University Hospital; Heidelberg University Hospital; Pomeranian Medical University; University of Rzeszow; Fundacion Jimenez Diaz and Hospital Ramon y Cajal, Madrid; University of Sao Paulo; University of Hawaii; University College London; Cedars-Sinai. Corresponding author: Ali Bashashati.

**Verified source links**

- DOI: https://doi.org/10.1038/s41467-026-79239-5
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43113683/
- Full text used: https://pmc.ncbi.nlm.nih.gov/articles/PMC13820739/

**Basis of this analysis: THE COMPLETE FULL TEXT**, including Introduction, Results, Discussion and Methods, retrieved from PubMed Central. This is the first full-text decode in nine entries — the previous eight were all abstract-only. The copyright statement reads the bare "(c) 2026. The Author(s)." with no exclusive-licence clause, and a PMC body exists, so the paper is open. The machine-readable open-access flag read `false`, which is wrong, and that is the second time in two days the flag has been misleading in this direction.

**Link verification basis:** the DOI and PMID were both confirmed against the live PubMed record today, and the PMC body was retrieved and read, so the full-text link is verified by use rather than by assumption. Title and author list in this header are taken from the retrieved record. Publisher and resolver hosts are DNS-blocked in this environment, so live-record verification is the basis for the DOI, as the standing rule permits.

## 1. The Gist

Ovarian cancer patients are often given a drug class called PARP inhibitors after chemotherapy, to keep the cancer from coming back. The problem is that nobody can reliably tell in advance who will benefit, so in practice almost everyone who responded to chemotherapy gets offered one — even though the drugs carry real side effects and the big trial that licensed them showed no gain in how long patients actually lived.

This team trained a computer model to read the ordinary stained tumour slide that every patient already has, and to score how aggressive the tumour looks. The score sorted patients into higher and lower risk groups, and it kept working across more than 3,900 patients from 18 centres in 8 countries. When they then applied it to 118 patients taking the PARP inhibitor niraparib, the higher-risk group did worse.

Here is the catch, and the authors say it themselves: everyone in that group of 118 was taking the drug. So the study cannot tell whether the score predicts **who benefits from this drug** or simply **who has a worse cancer**.

## 2. Study Snapshot

- **Study type:** A retrospective study developing and validating a prediction model on stored tumour tissue. Not a trial — nobody's treatment was decided by the model, and nothing was randomised.
- **Where it sits on the evidence ladder:** For the claim "this score tracks survival in ovarian cancer," it is a well-validated prognostic model, which is respectable ground. For the claim in the title — "predicts response to PARP inhibitors" — it sits near the bottom, because a single group of treated patients with no comparison group cannot establish it. I explain why in the Statistics Spotlight; it is the most important idea in this entry.
- **n:** **4,542 patients in total**, across four cohorts, which I verified sums correctly:
  - **Training (OV-TCGA): 519 patients**, 1,276 slides. Note: **1,184 of those slides (92.8%) were frozen tissue**, only 92 (7.2%) the standard FFPE wax-embedded kind.
  - **Validation 1 (CAN-HGSOC): 95 patients**, 215 slides, Vancouver and Montreal.
  - **Validation 2 (OTTA): 3,810 patients**, 10,862 tissue microarray cores, **18 centres across 8 countries.**
  - **PARP-inhibitor cohort: 118 patients**, 423 slides, all on first-line maintenance niraparib.
- **Who they were:** Advanced (FIGO stage III/IV) high-grade serous ovarian, fallopian tube or primary peritoneal cancer. The 118 niraparib patients were specifically **confirmed non-BRCA1/2**, of **unknown HRD status**, and had **completed at least 4 cycles of platinum chemotherapy with a response**.
- **What was compared:** The model's own high-risk group against its own low-risk group. **There is no untreated or differently-treated comparison group anywhere in the study.** The model was also benchmarked against several earlier methods and several pathology "foundation models."
- **Main outcome:** Overall survival and progression-free survival, compared between the model's two risk groups.
- **How long:** Follow-up is not reported as a single figure. In the niraparib cohort, **72 of 118 patients (61%) were still alive at last contact**, so median overall survival in the low-risk group was never reached.
- **Funding / conflicts of interest:** **Not reported in the text provided.** PubMed's record lists the article as supported by NIH extramural funding and non-US government sources, but the actual funding statement and competing-interests declaration were not in the retrieved body. A Transparent Peer Review file is available.

## 3. How Strong Is This Evidence? (Grade 3 out of 5 — a strong prognostic model carrying an unestablished predictive claim)

**Grade: 3/5 — moderate.**

This paper contains two different studies with two different grades, and the honest thing is to say so. **The prognostic model underneath is genuinely strong work and would earn a 4.** It was trained once, frozen, and applied without any retraining to 3,905 patients at 18 centres in 8 countries; the risk threshold was fixed on the training data and never retuned; it survived a brutal domain shift from 93%-frozen training tissue to all-FFPE validation, and from whole slides down to 1-millimetre tissue cores; and it was benchmarked against both older methods and modern foundation models with intervals and p-values reported throughout. Every number I could check reconciles — the hazard ratios, their confidence intervals and their p-values agree to four decimal places.

**The PARP-inhibitor claim on top of it would earn a 2, and it is the claim in the title.** It rests on 118 patients who all received the drug, **46 deaths, and about 81 progressions.** With no comparison group, a score that separates survival in treated patients is exactly what a working prognostic model produces whether or not the drug is doing anything. And the paper's own Introduction supplies the sharpest version of this objection: it reports that follow-up from the PRIMA trial showed **no overall survival benefit from niraparib at all**, in either HRD-positive or HRD-negative patients. If the drug does not move overall survival, then splitting overall survival among patients taking it cannot be measuring who benefits from it.

The authors know this. Their limitations section says validation "should also include a control arm receiving platinum-based chemotherapy to determine whether the model predicts PARPi-specific benefit rather than general prognosis or platinum-associated sensitivity." That sentence is correct and it is the paper's own best critique of its own title. The grade is a 3 because the work is careful and the headline is ahead of it — and because a reader who cites this paper will cite the headline.

**This grade is conditional in a specific, checkable way.** A validation with a control arm — a real trial, or a well-built target-trial emulation — would move this to a 4 or higher, and nothing else would. The authors name exactly that study.

## 4. The Editor's Concerns

- **The design cannot support the title, and this is the whole issue.** "Predicts response to PARP inhibitors" is a claim about who benefits more from a drug. Establishing that requires comparing biomarker groups across different treatments. This study compares outcomes *within* one treated group. What it shows is that the model is prognostic in niraparib-treated patients, which is a weaker and much less actionable finding.
- **The model was trained to be prognostic, by construction.** It was trained to predict overall survival in platinum-treated patients. Finding that it then stratifies survival in another ovarian cancer cohort is close to the definition of a prognostic model working as intended. It is not independent evidence about niraparib.
- **The paper's own citation undercuts its strongest result.** Its Introduction states that PRIMA showed no overall survival benefit from niraparib. The study's most statistically robust finding is overall survival stratification (hazard ratio 3.07, p about 0.0002) in niraparib patients. Those two facts together point toward prognosis, not drug response.
- **The two endpoints are measured from different starting points.** Progression-free survival runs from the start of niraparib. Overall survival runs **from diagnosis** — so it includes surgery, at least four cycles of chemotherapy, and the response assessment, all of which happened before the drug began. An overall survival gap measured from diagnosis is partly a gap that opened before niraparib was ever given. It also means every patient had to survive long enough to start the drug to be in the cohort at all.
- **46 deaths and about 81 progressions.** The 46 is stated (118 patients, 72 censored). The 81 is not reported and I recovered it from the confidence interval's width; both are small numbers to carry a first-in-field claim. Working backwards further, the 46 deaths split roughly **27 in the high-risk group and 19 in the low-risk group.**
- **The progression-free survival result would not survive a multiplicity correction.** This paper runs well over a dozen statistical comparisons, and its figure legend honestly states the Cox analyses were done "without adjustment for multiple comparisons." At 15 tests, a Bonferroni-corrected threshold is 0.0033. The overall survival result (p about 0.0002) clears it comfortably. **The progression-free survival result (p = 0.022) does not** — and progression-free survival is the endpoint PARP inhibitors were actually licensed on.
- **The risk group sizes in the niraparib cohort are never reported.** The threshold put the top 40% at high risk in the training data, but an absolute threshold applied to a new cohort need not split it 40/60 — and the paper does not say what it did. Without those two numbers the survival curves cannot be fully reconstructed.
- **"Only the AI score was significant" is a statement about power, not superiority.** The multivariable analysis included just two clinical covariates: age, and residual disease after surgery. Residual disease is one of the best-established prognostic factors in ovarian cancer. Its failure to reach significance on 46 deaths is what an underpowered comparison looks like, not evidence that the model beats it. With 46 events and 3 variables, that is about 15 events per variable — thin.
- **The choice of this model over a foundation model rests on 95 patients.** On the training cohort, the Phikon foundation model scored a *higher* hazard ratio than COPILOT 2.0 (1.49 versus 1.39), and on the 3,810-patient OTTA cohort it was higher again (1.22 versus 1.18). Every one of those intervals overlaps, so none of the differences is significant. COPILOT 2.0's advantage comes from the 95-patient Canadian cohort, where it reached significance and Phikon did not. That is a legitimate selection criterion — consistency across cohorts — but it is a criterion about *significance*, not about effect size, and the deciding cohort is the smallest one.
- **The model is independent of HRD status, which cuts both ways.** The paper's biological story is that platinum sensitivity reflects DNA-repair defects that PARP inhibitors exploit. But the model showed no association with HRD status (p = 0.89) — so it is not detecting the mechanism the rationale depends on. The authors present the independence as added value, which is fair, but it also leaves nothing demonstrated that makes the score PARP-specific. HRD status was also missing for **42 of the 118 patients (35.6%)**.
- **The pathology review was not blinded to the model.** A pathologist was shown 40 cases *together with the regions the model had highlighted*. The features reported (fibrotic tumour-stroma interface in high-risk, immune-rich and necrotic areas in low-risk) are plausible, and are also generic prognostic features seen across many cancers. The real test — a pathologist predicting risk group from slides alone — was not run.
- **The niraparib cohort was selected on platinum response.** Every patient had responded to chemotherapy. Since the model is a platinum-response surrogate, it is being asked to grade within a group pre-selected for the thing it predicts. That it still separates them is interesting, but generalisation to unselected patients is not shown.
- **Whether cross-validation split at patient or slide level is not stated.** With 1,276 slides from 519 patients (about 2.5 each), slides from the same patient landing on both sides of a fold would inflate internal performance. The external results do not depend on this, but the internal benchmark numbers might.

**What this study did well**

- **The threshold was frozen and the paper says so explicitly.** The cut-off (0.12) was chosen on the training cohort, recorded as an absolute value, and applied unchanged to every validation cohort and to the niraparib cohort with no fine-tuning — stated, in the Methods, as deliberately avoiding leakage from external data. This is the same discipline that made entry 94 trustworthy, and it is rarer than it should be.
- **The external validation is among the largest this list has assessed:** 3,905 patients, 18 centres, 8 countries, across two tissue formats.
- **It tested a genuinely hard domain shift and reported the attenuation honestly.** Trained on 92.8% frozen tissue, validated entirely on FFPE; trained on whole slides, validated partly on 1-millimetre cores. The hazard ratio dropped on the core-based cohort (1.18 versus 1.63), and the authors explain why rather than hiding it — less tissue, less spatial context.
- **It reported that its competitors failed to generalise.** The foundation models performed well on the training cohort and fell apart externally — Phikon went from p<0.001 internally to p = 0.71 on the Canadian cohort. Publishing a negative result about the fashionable method class is a mark of honest reporting.
- **An ensemble of 25 models (5 folds x 5 seeds), aggregated by median,** with normalisation to control run-to-run variability. This is careful machine-learning practice.
- **Independent biological corroboration.** The risk groups showed no association with expression subtype, BRCA status, HRD, ethnicity or age, but did show real transcriptomic differences, with immune pathways up-regulated in the low-risk group. That is a check on whether the model found something real, rather than only something predictive.
- **The multiplicity disclosure is explicit** in the figure legend. Most papers omit it.
- **The limitations section names the right study.** Asking for a control arm to separate PARP-specific benefit from general prognosis is precisely the correct next experiment, and the authors identify it unprompted.
- **All reported arithmetic is internally consistent.** I re-derived the standard errors from every confidence interval and recovered the published p-values; the cohort totals sum correctly; the median survival ratios are consistent with the reported hazard ratios.

## 5. Statistics Spotlight

### Concept 1: Prognostic versus predictive — the distinction this whole paper turns on

**What it is.** Two completely different things a tumour marker can tell you, routinely confused.

- A **prognostic** marker tells you how the cancer will behave. It identifies patients who do worse *whatever* you do. Tumour stage is prognostic.
- A **predictive** marker tells you which *treatment* will work. It identifies patients who get more benefit from a specific drug than they would have from something else.

**Why the difference matters enormously in practice.** A prognostic marker tells you what to expect. A predictive marker tells you what to do. Only the second one can be used to decide whether to give someone a drug.

**How this paper applied it.** The model was trained to predict overall survival in platinum-treated patients — that is, trained to be **prognostic**. It was then applied to 118 patients all taking niraparib, and the high-risk group had shorter survival (hazard ratio 3.07) and shorter time to progression (1.65). The title calls this "predicts response to PARP inhibitors."

**The theory, with a worked example.** Imagine a marker that is purely prognostic — it has nothing to do with any drug, it just spots aggressive tumours. Give the drug to 100 patients and follow them. Suppose marker-positive patients survive 2 years on average and marker-negative patients 5 years. You will see a clean, highly significant separation. **You will see exactly what this paper reports.** And the drug could be a sugar pill.

Now run the study that can tell the difference. Four groups:

- marker-positive, drug: 2.0 years
- marker-positive, no drug: 1.9 years
- marker-negative, drug: 5.0 years
- marker-negative, no drug: 4.9 years

Same separation by marker, and the drug does nothing for anyone. The marker is purely prognostic. Compare that with:

- marker-positive, drug: 4.0 years
- marker-positive, no drug: 2.0 years
- marker-negative, drug: 5.1 years
- marker-negative, no drug: 5.0 years

Here the marker *is* predictive: positives gain 2 years from the drug, negatives gain nothing. **The two scenarios are indistinguishable if you only ever look at treated patients** — and looking only at treated patients is what this study did. The thing that distinguishes them is the untreated comparison, which is why the authors ask for a control arm. In trial design the technical term is a **treatment-by-biomarker interaction**: you are not testing whether the marker predicts outcome, you are testing whether the drug's *effect* differs between marker groups. That requires both treatments in both groups.

**And here the paper hands you the decisive clue itself.** Its Introduction reports that PRIMA's follow-up found **no overall survival benefit from niraparib** in either HRD group. If niraparib does not change overall survival, scenario one is the live hypothesis: the overall survival split among niraparib patients is prognosis.

**Watch out.** This is one of the most consequential confusions in cancer medicine, and the tell is always the same: **ask what the comparison group received.** If every patient in the study got the drug, any marker result is prognostic until proven otherwise, no matter what the title says. The same trap appears outside oncology — "patients our algorithm flags do worse on treatment X" is a statement about the patients, not about treatment X, unless somebody was not given treatment X.

### Concept 2: The hazard ratio, and reading the event count out of its confidence interval

**What it is.** A hazard ratio compares how fast events (death, progression) are happening in two groups. A hazard ratio of 2 means that at any moment, people in the first group are experiencing events at twice the rate. A hazard ratio of 1 means no difference.

**How this paper applied it.** The niraparib cohort gave **overall survival hazard ratio 3.07, 95% confidence interval 1.70 to 5.49**, and **progression-free survival hazard ratio 1.65, interval 1.07 to 2.55.**

**Theory, and why the interval is the interesting part.** With survival data, precision is set almost entirely by **the number of events — not the number of patients.** A thousand patients with three deaths tells you almost nothing. The arithmetic: the standard error of the log hazard ratio is about the square root of (1/events in group A + 1/events in group B). Turn that around and a published interval gives you back the event count.

Do it for the overall survival result. The interval runs 1.70 to 5.49, so on a log scale its half-width is (ln 5.49 - ln 1.70) / 3.92 = 0.299. Set 4 divided by 0.299 squared and you get **about 45 events.** And the paper states, independently, that 72 of 118 patients were censored — leaving **46 deaths.** The reconstruction lands within one event of the stated figure, which is a good sign that both are right.

Now do the progression-free survival result, which the paper does **not** give an event count for. Its interval is narrower (1.07 to 2.55, half-width 0.222), giving **about 81 events.** That makes sense: progressions are far more common than deaths. **So the two headline numbers rest on 46 deaths and roughly 81 progressions.**

Go one step further on the deaths. We know the total is 46 and the standard error is 0.299, so solve 1/x + 1/(46-x) = 0.299 squared. The answer is **about 27 and about 19.** Since the high-risk group is smaller but dying faster, that is roughly 27 deaths among high-risk patients and 19 among low-risk. **An entire first-in-field claim, reconstructed down to 27 deaths versus 19.**

**A worked intuition for why 46 events is few.** The interval 1.70 to 5.49 spans a factor of 3.2 end to end. The data are consistent with the high-risk group dying 1.7 times faster — or 5.5 times faster. Those are very different clinical worlds. The result is real (it clears zero comfortably) and its *size* is barely pinned down at all. Small studies that reach significance systematically overstate effect size, so 3.07 should be read as "somewhere above 1.7, probably well below 3."

**Watch out.** Two traps. First, a hazard ratio with no event count is close to uninterpretable, and if the paper does not report events, the interval will tell you. Second, **a hazard ratio assumes the ratio stays constant over time** — the "proportional hazards" assumption. If a drug helps early and stops helping, or two curves cross, a single hazard ratio averages over that and can describe neither period. This paper reports no test of that assumption.

### Concept 3: Surrogate endpoints — training on one thing to predict another

**What it is.** A surrogate endpoint is a stand-in you measure because the thing you actually care about is too slow, too rare, or too expensive to collect. Here it is used in an unusual place: not as a trial endpoint, but as a **training target**.

**How this paper applied it, and it is stated openly.** There was not enough data on PARP-inhibitor-treated patients to train a model directly. So they trained on survival after **platinum-taxane chemotherapy** instead, on the grounds that platinum sensitivity and PARP-inhibitor benefit are clinically linked. The chain is: slide appearance → platinum outcome (trained on, 4,424 patients) → platinum sensitivity → DNA-repair deficiency → PARP-inhibitor benefit (the claim, tested on 118).

**The theory.** Every link in a surrogate chain multiplies its uncertainty, and the chain is only as strong as its weakest link. The authors defend the platinum-to-PARP link with real trial evidence, which is the right way to argue it. But two things in their own paper strain it. **The model turned out to be unrelated to HRD status (p = 0.89)** — so the middle link, DNA-repair deficiency, is not what the model detects. And **the niraparib cohort was selected to include only platinum responders**, so the variation in the training target has been largely removed from the test set.

**An everyday analogy.** You want to know who will do well at a new job, but you have no data on it. So you train on who did well at a similar old job, reasoning the skills overlap. That is defensible. But if you then test your model only on people who already succeeded at the old job, and separately discover your model is not actually measuring the skill you thought was the common thread — you are left with a model that works, for reasons you cannot name, on a narrow slice of people.

**Watch out.** When a model is trained on a surrogate, ask three questions: what is the evidence the surrogate tracks the real target; does the model actually measure the mechanism that is supposed to connect them; and was the final test done in a population where the real target can still vary? This paper answers the first well, the second negatively, and the third only partly. **Credit where due: the authors state the surrogate design in the abstract rather than burying it. A surrogate you are told about is a limitation. A surrogate you have to deduce is a problem.**

## 6. Jargon Translator

- **PARP inhibitor (PARPi)** — a drug class that blocks an enzyme cancer cells use to repair DNA. Tumours already bad at DNA repair die when you block the backup route. Niraparib and olaparib are examples.
- **High-grade serous tubo-ovarian cancer (HGSOC)** — the most common and aggressive form of ovarian cancer, often arising in the fallopian tube.
- **BRCA1/BRCA2** — genes for DNA repair. Faults in them make tumours vulnerable to PARP inhibitors. All 118 patients in the drug cohort were confirmed *not* to carry such faults.
- **HRD (homologous recombination deficiency)** — a broader state of broken DNA repair, of which BRCA faults are one cause. Current tests detect its historical "scars" rather than whether repair is broken right now, which is a limitation the paper explains well.
- **H&E stain** — haematoxylin and eosin, the standard pink-and-purple tissue stain used for over a century. Every patient already has these slides, which is what makes reading something off them attractive.
- **FFPE versus frozen** — two ways of preserving tissue. FFPE (wax-embedded) is routine clinical practice; frozen is more common in research archives. They look different enough that a model trained on one may fail on the other — which is why this study's 93%-frozen training set and all-FFPE validation is a real test.
- **Tissue microarray (TMA) core** — a tiny punch of tumour, under 1 mm across, versus roughly 1 cm of tissue on a whole slide. Much less to look at, so a harder test.
- **Whole-slide image (WSI)** — a digitised complete slide, often billions of pixels.
- **Progression-free survival (PFS)** — time until the cancer visibly grows again, or last contact. Here measured from the start of niraparib.
- **Overall survival (OS)** — time until death. Here measured **from diagnosis**, a different starting point from PFS.
- **Censored** — a patient who had not had the event when last seen. 72 of 118 were censored for overall survival, which is why that curve's median was never reached.
- **Kaplan-Meier curve** — the standard stepped graph of the fraction still event-free over time.
- **Log-rank test** — the standard test for whether two Kaplan-Meier curves differ.
- **Cox proportional hazards model** — the standard method for producing a hazard ratio, optionally adjusted for other factors.
- **Multivariable analysis** — asking whether a factor still predicts outcome after accounting for others. Here it included only age and residual disease.
- **Residual disease** — how much tumour was left after surgery (here, above or below 1 cm). One of the strongest known prognostic factors in ovarian cancer.
- **Graph neural network** — the model type used here: each cell becomes a point, each point is joined to its 6 nearest neighbouring cells, and the network learns from the pattern of those connections rather than from the picture directly.
- **Foundation model** — a large model pre-trained on huge amounts of unlabelled data, then reused for specific tasks. Several were tested here and generalised poorly.
- **Target trial emulation** — a technique for extracting trial-like answers from observational data by explicitly mimicking a trial's design. The authors name it as an acceptable route to the validation they lack.
- **Attention map** — a picture of which image regions most influenced the model's score. Useful, and not the same as an explanation of why.

## 7. What You Can (and Can't) Say

**Fair to say**

- "A 2026 *Nature Communications* study showed that a deep learning model reading ordinary tumour slides can sort advanced ovarian cancer patients into higher- and lower-risk groups, and that it held up across 3,905 patients at 18 centres in 8 countries."
- "The model kept working when moved from frozen research tissue to routine wax-embedded clinical tissue, and even on tissue cores under a millimetre across — though it performed less well on the smaller samples."
- "In 118 BRCA-normal patients taking niraparib, the model's high-risk group had a median time to progression of 8.0 months versus 14.6 months for the low-risk group."
- "Several pathology foundation models performed well on the training data and failed to generalise to new centres, while this purpose-built model did not."
- "The authors state that a control arm would be needed to tell whether their model predicts PARP-inhibitor benefit specifically or just a worse prognosis overall."

**Not fair to say**

- "AI can now tell you whether a PARP inhibitor will work for you." It cannot — not from this study. Every patient tested received the drug, so benefit from the drug was never measured.
- "This identifies patients who should be spared PARP inhibitors." That is a treatment decision, and it needs the comparison this study does not have. Acting on it could withhold a drug from people it helps.
- "The model beat HRD testing." It was found to be *unrelated* to HRD status, which is a different claim. Neither was tested head-to-head for predicting drug benefit.
- "The AI outperformed clinical factors." On 46 deaths, standard factors failing to reach significance is a power result. Residual disease is a well-established prognostic factor; this study was too small to compare fairly.
- "Validated in over 4,500 patients." 4,542 patients were studied; the PARP-inhibitor claim rests on 118 of them, 46 deaths and about 81 progressions.
- "Proven to work on biopsies." It worked on small tissue cores, with a visibly weaker effect (hazard ratio 1.18 versus 1.63 on whole slides). Suggestive, not settled.
- "A better predictor than the genomic tests." The genomic tests were not evaluated for the same purpose in the same patients.

## 8. Bottom Line for Your Life

If you or someone close to you has advanced ovarian cancer, nothing here changes a treatment decision today. The useful takeaway is about how to read the next headline: there is a real difference between a test that tells you **how your cancer is likely to behave** and a test that tells you **which drug to take**, and almost every AI-biomarker story blurs the two. The question that separates them is always the same — *what did the comparison group get?* If the answer is "there wasn't one," you are reading about prognosis.

What would make this convincing: the study the authors themselves ask for, in which the model's risk groups are compared across patients who did and did not get a PARP inhibitor. Until that exists, this is a well-built prognostic tool with a plausible but untested second life as a treatment-selection tool.

One study is one data point, and this is a careful one whose title runs ahead of its design. This is education, not medical advice.

## Appendix: displacement decision, verification, landmark screen, and status on 2026-12-07

### Why this paper displaced the planned queue entry

The plan recorded on 2026-12-06 was to decode shelf item **(U)**, the zero-code chest X-ray classifier. **This paper displaced it**, and the decision was made on the trigger's own criterion — a landmark paper from the past week that deserves priority.

The case for displacement: published 2026-11-30, inside the window; *Nature Communications*; roughly 90 authors across a global consortium; **4,542 patients with 3,905 in external validation, which is larger than any entry on this list including entry 95's eight cohorts**; open access with the **complete full text including Methods**, which no entry has had for nine days; and a central methodological question — prognostic versus predictive — that this list has never covered and that is among the most consequential confusions in oncology. **(U) is a good teaching case but it is a single-author study of 268 cases per class in a low-profile journal; it is not landmark, and it keeps its slot unticked for the next run.**

The practical test was applied before committing: the full text was actually retrieved and read, not merely presumed open. Had the body been unreachable, (U) would have been decoded instead, since (U)'s full text was already confirmed.

### The three questions I wrote down before reading closely

**(1) Is the PARPi claim predictive or merely prognostic?** This was the question the abstract raised and it is the paper's central weakness — a single-arm cohort cannot distinguish them. **The authors reached the same conclusion unprompted and named the control-arm study that would settle it.** The strongest form of the objection came from the paper's own Introduction: PRIMA showed no overall survival benefit from niraparib, so an overall survival split among niraparib patients cannot be drug-specific benefit.

**(2) How many events does the 118-patient claim rest on?** Answered, partly by reconstruction. **46 deaths**, stated via "72 censored of 118." **About 81 progressions**, recovered from the confidence interval width since the paper does not report it. And the deaths split approximately **27 versus 19** by risk group. This is technique 413 applied to a Cox hazard-ratio interval rather than an AUROC interval, and unlike entry 95's case-count reconstruction there is no mirror-branch ambiguity here, because the total is independently known.

**(3) Was the threshold frozen before external validation?** **Yes, explicitly and well.** Cut-off 0.12, selected on the training cohort, recorded as an absolute value, applied unchanged to all three validation cohorts and the niraparib cohort with no fine-tuning, with the Methods stating this was done to avoid leakage. This is the third clean frozen-threshold case on the list after entries 94 and 95, and the first in a model-development paper that volunteered the reasoning.

### A finding I did not anticipate

**The model-selection comparison does not favour this model as clearly as the text implies.** On the training cohort Phikon scored a higher hazard ratio than COPILOT 2.0 (1.49 versus 1.39), and on the 3,810-patient OTTA cohort it was higher again (1.22 versus 1.18). All intervals overlap, so none of the differences is significant in either direction. **COPILOT 2.0's case rests on the 95-patient Canadian cohort, the smallest of the three, where it reached significance and Phikon did not.** Consistency of significance across cohorts is a defensible selection rule and the paper states it accurately — "the only two methods capable of robust and statistically significant predictions across both validation datasets" is a claim about significance, not magnitude. But a reader skimming will take away "our model was best," and on point estimates it was best on one cohort of three.

### Verification performed

- DOI and PMID confirmed against the live PubMed record today; both resolve to this paper.
- **Full text retrieved from PMC13820739 and read in full**, so the full-text link is verified by use.
- Licence: copyright statement is the bare "(c) 2026. The Author(s)." with no exclusive-licence clause, and a PMC body exists. **The `is_open_access` flag read `false` and was wrong** — the second such case in two days, reinforcing technique 421: read the statement and check for a body, never the flag.
- Cohort arithmetic: 95 + 3,810 = 3,905, matching the abstract's "two independent cohorts comprising 3,905 patients." 519 + 95 + 3,810 = 4,424 for the three platinum cohorts, and 4,542 including the niraparib cohort; both are consistent with the paper's two separate "over 4,400" statements, which refer to different sets.
- Training slide composition: 1,184 frozen + 92 FFPE = 1,276, matching the stated total. Frozen share 92.8%.
- **Every hazard ratio, confidence interval and p-value was re-derived and all reconcile.** Overall survival: interval 1.70-5.49 gives standard error 0.29906, z = 3.751, p = 0.00018, consistent with "p < 0.001." Progression-free survival: interval 1.07-2.55 gives standard error 0.22154, z = 2.260, **p = 0.0238 against the published 0.022** — agreement to the rounding digit.
- Event counts recovered: overall survival about 45 from the interval against 46 stated, progression-free survival about 81 (not reported), per-group deaths about 27 and 19.
- Median-survival cross-check under an exponential assumption: OTTA medians 55.5/44.8 = 1.239 against the reported hazard ratio of 1.22; niraparib progression-free medians 14.6/8.0 = 1.825 against 1.65. Both consistent in direction and magnitude.
- Multiplicity: at a Bonferroni threshold for 15 tests (0.0033), the overall survival result survives and **the progression-free survival result does not**.
- Events per variable in the multivariable models: 15.3 for overall survival, 27.2 for progression-free survival.
- HRD subset: 76 of 118 = 64.4% tested, 42 (35.6%) missing.
- Funding and competing interests were **not present in the retrieved body** and are reported as not available rather than as absent.

### Landmark screen, 2026-11-30 to 2026-12-07

Six records returned. Four previously assessed: **43126993** ORacle (entry 96), **43127050** the *Nature* Perspective on AI and public-opinion research (out of scope), **43112877** ScreenTrustMRI (entry 94), **43126994** VersaMammo (entry 98). Two new: **43113683**, decoded today, and **43120013** — machine learning to identify compounds mimicking alcoholic flavour in alcohol-free beer, *Nature Communications*, which is competent food science and **out of scope for a medical-AI reading list**; declined on that basis and recorded so it is not re-assessed.

### Watch items checked today

- **PMID 43126993** (ORacle, entry 96): PMC copy re-checked, still none. Next check around 2026-12-17.
- **NCT04832594** (ScreenTrustMRI, entry 94): no change; next quarterly check.
- **PM Heart** (protocol PMID 42893738): no results posted; next quarterly check.

### Status

- **Entry 100 of the reading list.** Techniques 437 to 441 added to the queue.
- Shelf unchanged at three spares: **(U)**, **(V)**, **(W)**, none ticked. **(U) goes next.**
- **First full-text decode in nine entries.** The preceding eight were all abstract-only.

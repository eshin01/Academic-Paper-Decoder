# AI-ECG to prioritise testing for transthyretin amyloid cardiomyopathy

**Entry 95 — decoded 2026-12-02**

Croon PM, Batinica B, Dhingra LS, Choi RB, Oikonomou EK, Shankar SV, Sangha V, van der Boon RMA, Michels M, van Ettinger M, Zwetsloot PP, Teruya S, Gallegos Kattan C, Miller EJ, Noory N, Westin OM, Fensman SK, Poulsen SH, Singh A, Balla S, Achten A, Vlachopoulos C, Antonopoulos AS, Bruining N, Gillmore JD, Maurer MS, Ruberg FL, Fontana M, Khera R.
"Electrocardiogram-Based Deep Learning to Prioritize Testing for Transthyretin Amyloid Cardiomyopathy."
*JAMA* 2026 Nov 24;336(20):1825–1836. 29 authors.

Yale School of Medicine Cardiovascular Data Science (CarDS) Lab and Section of Cardiovascular Medicine; Amsterdam UMC; Erasmus MC Rotterdam; Columbia University Irving Medical Center; Copenhagen University Hospital Rigshospitalet; Aarhus University Hospital; Northwell Health; West Virginia University; Maastricht UMC; National and Kapodistrian University of Athens; UCL National Amyloidosis Centre, Royal Free Hospital; Boston University Chobanian & Avedisian School of Medicine.

**Verified source links**

- DOI: https://doi.org/10.1001/jama.2026.16785
- PubMed: https://pubmed.ncbi.nlm.nih.gov/42663420/
- Journal full text: **not available.** PubMed Central holds a record (PMC13525484) but **no article body** — JAMA does not release full text to PMC as XML.

**Link verification basis:** the DOI was searched against the live PubMed index today and resolves uniquely to PMID 42663420. The article record was retrieved from the live PubMed record on 2026-11-30, and the PMC record and licence on 2026-12-01; the abstract text retrieved on both dates was identical. Publisher and resolver hosts are DNS-blocked in this environment, so verification against the live PubMed/NLM record is the basis, as the standing rule permits.

## Basis of this analysis: the structured abstract and the Key Points box. No methods section.

Applying the licence check this list adopted on 2026-11-30: the PMC record carries *"Copyright 2026 American Medical Association. All rights reserved, including those for text and data mining, AI training, and similar technologies"* with `is_open_access: false`. **So no full-text body is coming, and this entry is final rather than provisional.** The paper should not sit on a deferred list.

What I do have is more than a bare abstract: *JAMA*'s structured abstract gives the design, the development and validation sample sizes, the primary measures, and the headline results with confidence intervals, and the **Key Points** box adds that AUROCs ranged from 0.76 to 0.91 across eight external cohorts. What I do not have is the Methods — no case counts, no threshold derivation, no split procedure, no calibration, no competing-interest text.

Given the publisher's explicit text-and-data-mining reservation, I have kept direct quotation to a minimum and written analysis and commentary rather than reproducing content. **Every concern below is a question for the methods, not a demonstrated failing.** Where I write "not reported," I mean not in the abstract or Key Points — a statement about my access, not about the paper. Nothing below is reproduced that I did not read; the event counts are reconstructed by me and labelled as such.

Based on the article record retrieved from PubMed.

---

## 1. The Gist

There is a form of heart failure that is routinely missed for years, and it has become treatable.

**Transthyretin amyloid cardiomyopathy** — ATTR-CM — happens when a blood protein called transthyretin misfolds and deposits in the heart muscle, stiffening it until the heart cannot fill properly. It was long thought rare and was in any case untreatable, so nobody looked hard for it. Both of those things have changed: it is now understood to be considerably more common than believed, especially in older adults, and there are drugs that slow it. Which means a missed diagnosis is now a missed opportunity, not just a sad fact.

The problem is that diagnosing it requires imaging — a specialised nuclear scan, or a biopsy. You cannot scan everyone with heart failure. So you need a way to decide whom to scan.

This team's answer: read the ordinary 12-lead ECG. Every patient with cardiac symptoms gets one; it costs almost nothing. And crucially, they built their model to work from **a picture of an ECG** — a photo or scan of the paper printout — rather than requiring access to the raw digital signal. That sounds like a technical footnote and is actually the point: it means the tool can run in a clinic that has a filing cabinet of ECG printouts and no connection to the machine's data export.

They developed it inside Yale New Haven Health on 28,174 ECGs from 11,291 patients, of whom **293 had confirmed ATTR-CM**. Then they tested it, and the testing is the most impressive part of this paper. Internal validation in 44,123 patients gave an AUROC of 0.84. Then five more cohorts in other countries. Then three screening cohorts — older Black and Hispanic adults with heart failure, and adults who had previously had carpal tunnel surgery (an early warning sign of amyloid, because the same protein deposits in the wrist). Across all eight external cohorts, AUROC ran from **0.76 to 0.91**.

And they did two things most papers do not. They ran a **stress test on disease mimics**: patients with thickened heart muscle or severe aortic valve narrowing but *no* amyloid — the conditions most likely to fool a model that has merely learned "this heart looks abnormal." Performance held, at 0.81. Then they tested in patients already referred for confirmatory scanning, the hardest group of all because everyone there already looks suspicious. It held again, at 0.78.

**Here is what I want to put front and centre, because it is the thing this reading list has been asking for.** Three days ago I read a paper (entry 92) that reported a model with an apparent accuracy of 0.973 and never once computed what a positive result would mean for an actual patient. **This paper does the opposite.** It reports positive predictive value as a named outcome, and then runs a two-stage analysis showing that following AI-ECG with AI-enabled echocardiography lifts PPV from **0.24 to 0.66** — while sensitivity falls from **0.84 to 0.68**. It shows you the gain and makes you pay for it in the same sentence. That is what honest diagnostic reporting looks like.

**Two things to hold onto, both of which required arithmetic the paper does not supply.**

First: **the case counts are missing everywhere, and they are small.** The internal validation reports 44,123 patients and an AUROC of 0.84 — but not how many of those patients had ATTR-CM. From the width of the confidence interval I reconstruct roughly **94 cases**, a prevalence of about **0.21%**. The impressive-sounding 44,123 is the denominator; the ~94 is what the result actually rests on.

Second: **that PPV of 0.24 is not a population number.** Work backwards from it and it implies a cohort where roughly 5–7% of people have the disease — an enriched screening group, not a general clinic. At the 0.21% prevalence of the paper's own internal validation set, the same operating point gives a PPV of about **1.1%**: roughly ninety-one false alarms for every true case. Both numbers are real and they describe completely different clinical situations. The abstract does not say which cohort the 0.24 came from.

## 2. Study Snapshot

**What kind of study:** a **diagnostic test study** — retrospective throughout. PubMed indexes it as a Validation Study. Not a trial; nobody's care was randomised, and no outcome other than the diagnosis was measured.

**What the model reads:** routine 12-lead ECGs, **as images** or as raw signals. The image pathway is the deployment claim: it needs a picture, not a data feed.

**The reference standard:** ATTR-CM confirmed by **cardiac amyloid radionuclide imaging (CARI)** or **biopsy**. This is an objective, physical standard rather than a chart code or a clinician's impression — the strongest kind, and the thing this list has repeatedly had to ask for.

**Development:** ECGs from Yale New Haven Health, August 2015 – June 2023. **28,174 ECGs from 11,291 patients, 293 with ATTR-CM.**

- 28,174 / 11,291 = **2.495 ECGs per patient** — so the unit of analysis is not the unit of sampling, which raises the clustering question
- 293 / 11,291 = **2.595%** of development patients were cases

**Temporal validation:** July 2023 – July 2025, a period after development ended. **Internal validation: 44,123 patients**, mean age 68.5 years, 49.7% female, **AUROC 0.84 (95% CI 0.79–0.89)**, with **sensitivity 0.72 and specificity 0.86 at the prespecified threshold**.

**Case count in internal validation: not reported.** My reconstruction from the interval width: **approximately 94 cases, a prevalence of about 0.21%.** Method in Statistics Spotlight Lesson 1.

**Two stress tests, and these are the best-designed part of the paper:**

- **Disease mimics** — patients with left ventricular hypertrophy or severe aortic stenosis but *without* amyloid: **AUROC 0.81 (0.75–0.86)**. This is a negative-control cohort chosen to be maximally confusable.
- **Patients referred for confirmatory imaging** — the hardest population, where everyone is already under suspicion: **AUROC 0.78 (0.73–0.84)**.

**External validation: five multinational cohorts**, AUROC **0.78 to 0.89**. Individual values, cohort sizes and case counts are **not reported** — only the range. Cohort sizes across all external and screening cohorts are given as spanning **99 to 3,902** individuals.

**Three screening cohorts**, these ones named and sized:

- **SCAN-MP** (older Black and Hispanic adults with heart failure), n = 645: **AUROC 0.76 (0.68–0.83)**; implied cases ~56, about 8.7%
- **CACTUS cohort 1** (adults with prior carpal tunnel surgery), n = 251: **AUROC 0.79 (0.65–0.93)**; implied cases ~15, about 6.0%
- **CACTUS cohort 2**, n = 121: **AUROC 0.91 (0.82–0.97)**; implied cases ~28, about 23%

All implied case counts are **mine, reconstructed**, not the paper's.

**Key Points box:** across **8 external cohorts**, AUROC **0.76 to 0.91**. This is consistent with the named figures — 5 external plus 3 screening is 8, and the screening minimum and maximum are 0.76 and 0.91.

**The sequential screening analysis** (labelled exploratory): AI-ECG followed by AI-enabled echocardiography raised **PPV from 0.24 to 0.66** and lowered **sensitivity from 0.84 to 0.68**.

**Note the operating-point discrepancy, which matters:** the internal validation's prespecified threshold gives sensitivity **0.72**; the sequential analysis's first stage runs at sensitivity **0.84**. So at least two operating points are in play and the abstract reconciles neither.

**Stated outcome measures:** AUROC, sensitivity, specificity, **and positive and negative predictive values.** Naming PPV and NPV as primary measures rather than afterthoughts is a deliberate and commendable choice.

**Conclusion as worded by the authors:** the approach may offer an accessible first step to prioritise patients for echocardiography and confirmatory imaging, **and intended use and calibration require prospective evaluation.** That is appropriately self-limiting.

**Funding:** not retrievable. **Competing interests:** not retrievable — though the author list discloses that the corresponding author is an **Associate Editor of *JAMA***, the journal that published it. The disclosure itself is the correct practice, and major journals operate recusal procedures for editor submissions; I simply cannot see the statement. **Ethics approval, code and data availability, calibration analysis, decision-curve analysis:** all not retrievable. **Reporting guideline:** none named in the abstract (STARD or TRIPOD+AI would be the relevant ones).

## 3. How Strong Is This Evidence? (Grade 4 out of 5 — lower end, and assessed on abstract plus Key Points)

**What this grade means, and how it compares to yesterday.** Entry 94 — the ScreenTrustMRI randomised trial — also scored 4. It sits at the **upper** end of a 4: randomised, registered, prespecification verified against a public primary source, threshold frozen in a registry before enrolment. This paper sits at the **lower** end of the same band: retrospective throughout, with no registry, no calibration, and case counts withheld — but with the broadest external validation in this reading list's 95 entries and two genuinely well-chosen stress tests. The two papers earn the same grade for very different reasons, and it is worth being explicit that a retrospective diagnostic study does not become a trial by having eight cohorts.

**What is genuinely excellent:**

**Eight external cohorts across five countries.** The United States, the Netherlands, Denmark, Greece and the United Kingdom are represented in the affiliations. Nothing in this list comes close — entry 92's two external platforms were the previous best, and entry 90's three-cohort ladder. A model that holds from 0.76 to 0.91 across eight independent cohorts has found something about ECG physiology, not about one hospital's machines.

**The disease-mimic stress test is the right experiment, and most papers never run it.** The obvious failure mode for a model like this is learning "this heart looks thickened and abnormal" rather than "this is amyloid." Left ventricular hypertrophy and severe aortic stenosis produce exactly that appearance without amyloid. Testing specifically in that group, and holding at 0.81, is strong evidence against the shortcut explanation. This is the patient-level analogue of the degenerate-input control I asked for in entry 93 — remove the easy cue and see what survives.

**The second stress test is harder still.** Among patients already referred for confirmatory imaging, everyone looks suspicious, so the easy discriminations are gone. Holding at 0.78 there is the most clinically relevant number in the paper, because that is close to the population in which the tool would actually be used as a tiebreaker.

**PPV and NPV are named outcome measures, and the sequential analysis makes the trade-off explicit.** PPV 0.24 → 0.66 while sensitivity 0.84 → 0.68. **This is precisely the reporting that entry 92 omitted and that technique 395 was written about.** The authors show the gain and charge for it in the same breath. It is the single best thing in the paper.

**An objective reference standard** — radionuclide imaging or biopsy, not a billing code or a chart impression.

**A real deployment argument.** Working from ECG *images* means the tool can run where raw signal export is unavailable, which is most of the world.

**A temporal validation window separate from development** (July 2023 – July 2025 against August 2015 – June 2023), which guards against the model being tuned to a period's idiosyncrasies and partly against patient overlap.

**A self-limiting conclusion** naming prospective evaluation and calibration as outstanding. Authors who write that have earned some trust.

**What holds it at the lower end of the grade:**

**The case counts are withheld throughout.** Not one of the eight cohorts, nor the internal validation, reports how many patients actually had ATTR-CM. The internal validation's 44,123 is a denominator; my reconstruction puts the numerator near **94**. The headline AUROC of 0.84 rests on those ~94, not on the 44,123.

**The PPV of 0.24 has no stated prevalence attached, and the prevalence is the whole story.** Backing it out implies roughly 5–7% disease prevalence — an enriched cohort. At the internal validation's own ~0.21%, the prespecified operating point yields **PPV ≈ 1.1%**. Both are true; they describe different worlds; and a reader is given no way to tell which applies to them.

**Two unreconciled operating points.** Sensitivity 0.72 at the "prespecified threshold," sensitivity 0.84 in the sequential analysis. Having more than one operating point is entirely legitimate — but after entry 90's external collapse and entry 91's hold, the word "prespecified" carries weight, and a reader needs to know which threshold was frozen, when, and which one the headline sensitivity belongs to.

**Five of the eight external cohorts exist only as a range.** No individual AUROCs, no sizes, no case counts. They cannot be ranked, weighted, or examined for the inversion that ranking by lower bound reveals in the three that are named.

**No calibration is reported** — and the authors themselves name calibration as a gap. For a tool meant to prioritise who gets an expensive scan, calibration is not optional: it is what converts a score into a defensible referral decision.

**The clustering question is only partly answered.** 2.495 ECGs per patient in development, and the abstract does not state whether splits were at patient level, nor whether the 11,291 development patients were excluded from the 44,123 internal validation patients. The temporal split helps and is not the same guarantee.

**Only 293 cases in development.**

**It is retrospective, and there is no prospective evaluation** — as the authors say.

**Not enough to pull it below a 4:** the external validation breadth is unmatched here, the two stress tests are the right experiments and they held, and the PPV reporting is the best this list has seen.

## 4. The Editor's Concerns

Every item is a **question for the methods**, which I could not read.

**Concern 1: report the case counts. They are the numbers your results rest on.**

Not one cohort in your abstract reports how many patients had ATTR-CM. You report 44,123 patients in internal validation; from the width of your AUROC interval (0.79–0.89) I reconstruct roughly **94 cases**, about **0.21%** prevalence. I should not have had to.

The reconstruction is reproducible — an AUROC confidence interval's width is driven almost entirely by the minority class count, so the count is recoverable. Applied to your three named screening cohorts it gives approximately 56 cases in SCAN-MP (8.7% of 645), 15 in CACTUS cohort 1 (6.0% of 251) and 28 in CACTUS cohort 2 (23% of 121). I offer these as order-of-magnitude estimates, not as your data — and the fact that SCAN-MP's implied ~8.7% matches the prevalence independently reported for that population is some reassurance that the method is working.

Please give the counts, per cohort, next to the AUROCs. "AUROC 0.91 (0.82–0.97)" and "AUROC 0.91 on roughly 28 cases" are the same result and land very differently.

**Concern 2: attach a prevalence to every predictive value, and give the population figure as well as the enriched one.**

Your PPV of 0.24 has no prevalence beside it. Solving backwards from sensitivity 0.84, it implies roughly 5–7% disease prevalence depending on the specificity in force — an enriched screening cohort.

Now apply your own prespecified operating point (sensitivity 0.72, specificity 0.86) across the range of settings where someone might deploy this:

- at your internal validation's ~0.21% prevalence: **PPV ≈ 1.1%**, NPV ≈ 99.93%
- in a general ECG population at 0.5%: **PPV ≈ 2.5%**
- in a heart-failure clinic at 2%: **PPV ≈ 9.5%**
- in an enriched screening group at 6%: **PPV ≈ 24.7%**
- among patients referred for confirmatory imaging at 15%: **PPV ≈ 47.6%**

That span — 1% to 48% — is the same model at the same threshold. A reader deciding whether to deploy needs the row that matches their clinic, and currently gets one number with no label. Please publish this as a prevalence table, state which cohort produced the 0.24, and lead with the NPV where it is the stronger claim: at low prevalence this test is far better at ruling out than ruling in, and that is a legitimate and under-sold use.

**Concern 3: reconcile your operating points, and say which one was prespecified and when.**

Your internal validation reports sensitivity 0.72 and specificity 0.86 "at the prespecified threshold." Your sequential analysis reports stage-one sensitivity of 0.84. These are different points on the same curve, which is fine — but the abstract does not say so, and a reader will carry the word "prespecified" onto both.

This matters more than it used to. Yesterday's entry in this list was a trial that fixed its threshold in a public registry before enrolment, so that a reader outside the paper could verify *when* the commitment was made and measure the drift afterwards. Your study is retrospective, so that particular form of proof is unavailable to you — which is exactly why the paper's own account has to carry it. Please state: where the threshold was derived (which cohort, which year), whether it was fixed before any external or screening cohort was scored, and what sensitivity and specificity it produced **in each of the eight cohorts separately**. A threshold that holds its sensitivity across eight cohorts is a far stronger claim than eight AUROCs, and you may well have it.

**Concern 4: publish the five unnamed external cohorts individually.**

Five of your eight external cohorts appear only as "AUROCs ranged from 0.78 to 0.89." No names, no sizes, no case counts, no intervals.

A range hides exactly the thing worth seeing. Among your three named cohorts, ranking by point estimate gives CACTUS 2 (0.91), then CACTUS 1 (0.79), then SCAN-MP (0.76). Ranking by **lower confidence bound** gives CACTUS 2 (0.82), SCAN-MP (0.68), then CACTUS 1 (0.65) — **CACTUS 1 moves from second to last**, because its interval is 0.28 wide and rests on perhaps 15 events. Meanwhile your highest point estimate comes from your smallest cohort (n = 121). Neither fact is visible from a range, and five of your eight cohorts are currently only a range.

**Concern 5: report calibration. You name it yourself.**

Your conclusion says intended use and calibration require prospective evaluation, which is honest — but calibration in your existing retrospective cohorts is available now and is not reported. For a tool whose purpose is to decide who gets an expensive scan, discrimination tells you the ranking is sensible and calibration tells you whether the number attached to a given patient can be acted on. Entry 90 in this list transported its discrimination almost perfectly to an external cohort and saw its operating point collapse; discrimination alone would not have revealed that. Please report calibration plots or intercept-and-slope per cohort, and a decision-curve or net-benefit analysis so a reader can see the referral threshold at which the tool helps.

**Concern 6: state the split procedure and the patient-level guarantees.**

You developed on 28,174 ECGs from 11,291 patients — **about 2.5 ECGs per patient.** If splits were made at the ECG level, the same patient's recordings could appear on both sides, and a model can learn to recognise the patient rather than the disease. Your temporal validation window (July 2023 – July 2025, after development ended) is a real guard and I credit it, but it is not the same as a patient-level exclusion: a patient seen in both periods appears in both sets.

Please state whether splits were at patient level, and whether the 11,291 development patients were excluded from the 44,123 internal validation patients.

**Concern 7: smaller matters.**

**Name the reporting guideline.** STARD for diagnostic accuracy, TRIPOD+AI for the model. Entry 90 in this list named TRIPOD+AI and followed it in substance; entry 84 claimed two checklists and missed the core items of one. The name proves nothing either way, but for a paper with this much validation to report, a checklist would help a reader find what is where.

**Code and data availability** are not retrievable from the abstract. For a model explicitly offered as "locally deployable," what a local site would need in order to deploy it is the central practical question.

**Editorial independence.** The author list discloses that the corresponding author is an Associate Editor of *JAMA*. Disclosing it is the right thing to do and major journals recuse editors from handling their own submissions; I note it only because the full competing-interest statement is not retrievable to me, and a reader relying on an abstract cannot see what procedure was followed. One sentence in the abstract naming the recusal arrangement would close that gap.

## 5. Statistics Spotlight

Three lessons. The first includes a mistake I made and had to correct, which is part of the lesson.

**Lesson 1: you can recover the case count from an AUROC confidence interval — and the estimator has a trap in it.**

This paper never reports how many patients had the disease. Here is how to get it back.

An AUROC's uncertainty depends mostly on **the smaller of the two groups**. If you have 44,000 healthy people and 94 patients, adding more healthy people barely helps; the precision is set by the 94. The standard formula (Hanley and McNeil) makes this explicit. When the control group is much larger than the case group it simplifies to:

**standard error ≈ √( (Q₂ − A²) / number of cases )**, where A is the AUROC and Q₂ = 2A²/(1+A)

So from a reported interval you can solve for the case count. Worked for the internal validation: A = 0.84, interval 0.79–0.89, so the half-width is 0.05 and the standard error is 0.05/1.96 = 0.0255. With A = 0.84, Q₂ − A² = 0.0614. Then:

**number of cases ≈ 0.0614 / 0.0255² ≈ 94**

So the AUROC of 0.84 on "44,123 patients" rests on roughly **94 cases**, a prevalence of **0.21%**. Applied to the named screening cohorts: ~56 cases in SCAN-MP, ~15 in CACTUS 1, ~28 in CACTUS 2.

**Now the trap, which caught me.** My first attempt searched all possible case counts and returned "245 cases out of 251" for CACTUS cohort 1 — which is absurd for a screening cohort. The reason is that the full Hanley–McNeil standard error is **U-shaped** in the case count: it blows up when cases are very few *and* when controls are very few. With 245 cases and 6 controls, the error is just as large as with 15 cases and 236 controls, so an unconstrained search can land on the mirror image. Constraining the search to the minority class — cases are rarer than controls in any screening cohort — gives the sensible answer, **~15 cases**, confirmed by the large-sample shortcut above.

**The general point: an estimator that fits the data is not the same as an estimator that fits reality.** Two solutions matched the interval equally well and only one was clinically possible. Always check a reconstructed quantity against what the world allows.

**One genuine corroboration.** SCAN-MP studies older Black and Hispanic adults with heart failure, a group in which ATTR-CM prevalence is independently reported in the high single digits. My reconstruction gives 8.7%. That agreement is a point in favour of the method — though it is plausibility, not verification, since the paper publishes no counts to check against.

**The watch-out:** a large denominator is not evidence. "44,123 patients" invites confidence that "94 cases" does not. Whenever a diagnostic study reports a cohort size and an AUROC but no case count, recover the count before forming an opinion — and if the paper gives no interval either, that absence is itself the finding.

**Lesson 2: a predictive value without a prevalence is not a result. Work backwards and find out what prevalence was assumed.**

This list has made the prevalence point before. What is new here is **running it in reverse.**

Sensitivity and specificity are properties of the test. **Positive predictive value is not** — it depends on how common the disease is in the people being tested. The relationship:

**PPV = (sensitivity × prevalence) / [ (sensitivity × prevalence) + ((1 − specificity) × (1 − prevalence)) ]**

The paper reports a PPV of 0.24 with no prevalence attached. Rearrange and solve for prevalence. With sensitivity 0.84 and specificity 0.86, a PPV of 0.24 requires prevalence ≈ **5.0%**. With specificity 0.80, ≈ **7.0%**. Either way it is a **single-digit-percent, enriched cohort** — not a general clinic.

Now run it forwards with the paper's own prespecified point (sensitivity 0.72, specificity 0.86):

- 0.21% prevalence (the internal validation set): **PPV 1.1%** — about 91 false alarms per true case
- 0.5%: **PPV 2.5%**
- 2% (a heart-failure clinic): **PPV 9.5%**
- 6% (enriched screening): **PPV 24.7%**
- 15% (already referred for imaging): **PPV 47.6%**

**Same model. Same threshold. PPV from 1% to 48%.** Nothing about the algorithm changed; only who walked through the door.

**The intuition, and it is worth getting properly.** Specificity 0.86 means 14% of healthy people test positive. If 10,000 people are tested and 21 have the disease, you get about 15 true positives and about 1,397 false ones. The false positives come from the enormous healthy majority, and no amount of model quality fixes that — only a higher prior does. This is why screening a low-prevalence population is hard in a way that has nothing to do with how good your test is.

**The everyday analogy:** a metal detector that beeps on 14% of ordinary ground is useless on a random beach and excellent at a site where archaeologists already found coins. It is the same detector. The difference is the ground.

**And the other side, which this paper under-sells:** at 0.21% prevalence the **NPV is 99.93%**. A negative result is genuinely strongly reassuring. At low prevalence this is a rule-*out* test, and framing it as a rule-in prioritisation tool undersells its best property.

**The watch-out:** any reported PPV, NPV, or "accuracy" with no prevalence stated beside it is uninterpretable. If the paper will not tell you the prevalence, solve for it — and then ask whether that prevalence is the one in your clinic.

**Lesson 3: a two-stage test buys precision with sensitivity, and the exchange rate can be computed.**

This is the paper's best piece of reporting and it deserves to be taught.

Adding a second test after the first — here AI-enabled echocardiography after AI-ECG — means only people who pass both are flagged. That raises PPV, because the second test strips out false positives from the first. It also lowers sensitivity, because anyone the second test misses is lost, even if the first caught them. **Two tests in series multiply their sensitivities and compound their specificities.**

The paper's numbers: **PPV 0.24 → 0.66** (a 2.75-fold improvement) while **sensitivity 0.84 → 0.68** (losing 0.16, which is 19.0% of the detectable cases).

Make it concrete, per 1,000 patients at 6% prevalence — so 60 cases:

- **AI-ECG alone:** sensitivity 0.84 catches 50.4 cases. PPV 0.24 means total flagged = 50.4/0.24 = **210**, of whom **159.6 are false positives**. Cases missed: 9.6.
- **AI-ECG then AI-echo:** sensitivity 0.68 catches 40.8. PPV 0.66 means total flagged = 40.8/0.66 = **61.8**, of whom **21.0 are false positives**. Cases missed: 19.2.

So the second stage **avoids 138.6 false positives and misses 9.6 additional cases.** The exchange rate:

**≈ 14.4 false positives avoided per extra case missed.**

**Is that a good trade? The arithmetic cannot tell you — and that is the point.** It depends on what each side costs. A false positive here means an unnecessary echocardiogram, perhaps a nuclear scan: expensive, mildly unpleasant, not dangerous. A missed case means a treatable cause of heart failure goes untreated, which is serious and progressive. If you judge a missed ATTR-CM diagnosis more than ~14 times worse than an unnecessary echo, run the single stage. If less, run both. **The paper's contribution is handing you the exchange rate instead of picking for you.**

**The everyday analogy:** airport security with a second screening line. Fewer innocent travellers get pulled aside, and a few more genuine threats slip through, because every extra filter loses something. The question is never "is the second line more accurate?" but "what is the exchange rate, and which error do I mind more?"

**The watch-out:** when a paper reports that adding a step "improved PPV," immediately ask what it cost in sensitivity. A PPV improvement reported alone is not a finding — you can raise PPV arbitrarily high by flagging almost nobody. These authors reported both, which is why their analysis is worth reading; most do not.

## 6. Jargon Translator

**Transthyretin amyloid cardiomyopathy (ATTR-CM)** — a disease in which a blood protein called transthyretin misfolds and builds up in the heart muscle, stiffening it so it cannot fill properly. Once thought rare and untreatable; now known to be commoner, especially in older adults, and treatable with drugs that slow it. Which is why missing it matters.

**Amyloid** — the general name for misfolded protein deposits that accumulate in tissue.

**Cardiomyopathy** — disease of the heart muscle itself, as distinct from its valves or arteries.

**12-lead ECG (electrocardiogram)** — the standard heart tracing, from ten stickers giving twelve views of the heart's electrical activity. Cheap, universal, done in minutes.

**Image-based AI-ECG** — a model that reads a *picture* of the ECG printout rather than the raw digital signal. The practical advantage: most clinics have printouts and no data export.

**Cardiac amyloid radionuclide imaging (CARI)** — a nuclear scan using a tracer that sticks to amyloid in the heart. One of the two confirmatory tests here, and part of the reference standard.

**Biopsy** — taking a tissue sample to examine under a microscope. The other confirmatory test.

**Reference standard** — the test treated as the truth when judging a new test. Here radionuclide imaging or biopsy: objective and physical, rather than a chart code or clinical impression.

**Diagnostic test study** — a study measuring how well a test distinguishes people who have a condition from those who do not. Not a trial: nobody's treatment is randomised.

**Left ventricular hypertrophy (LVH)** — thickening of the heart's main pumping chamber wall, from many causes. **Aortic stenosis** — narrowing of the valve out of that chamber. Both can make a heart look abnormal in ways resembling amyloid, which is why they make good **mimics**.

**Specificity stress test / mimic cohort** — deliberately testing in patients who look like the disease but do not have it, to check the model has not merely learned "this looks abnormal." A negative control at the patient level.

**AUROC (area under the receiver operating characteristic curve)** — the chance the model scores a random patient with the disease higher than a random patient without it. 0.5 is a coin flip, 1.0 perfect. It measures **ranking** and says nothing about where you set the cut-off or what a positive result means.

**Sensitivity** — of those who have the disease, the fraction the test catches. Here 0.72 at the prespecified threshold. **Specificity** — of those who do not, the fraction correctly cleared. Here 0.86, meaning 14% of healthy people test positive.

**Positive predictive value (PPV)** — of those who test positive, the fraction who actually have the disease. **Depends on prevalence**, unlike sensitivity and specificity. See Lesson 2. **NPV** — of those who test negative, the fraction genuinely free of disease; also prevalence-dependent, and here very high.

**Prevalence** — how common the disease is in the group being tested. The hidden variable that makes PPV move from 1% to 48% for an unchanged model.

**Operating point / threshold** — the score above which a result is called positive. Moving it trades sensitivity against specificity. **Prespecified** means fixed in advance rather than chosen to flatter the results.

**Calibration** — whether a predicted probability matches observed frequency: of patients given a 20% score, do about 20% have the disease? Separate from discrimination, and not reported here.

**Discrimination** — the ability to rank patients correctly, which AUROC measures. A model can discriminate well and be badly calibrated at the same time.

**Sequential (two-stage) screening** — applying a second test only to those who pass the first. Raises PPV, lowers sensitivity. See Lesson 3.

**Temporal validation** — testing on a later time period than the one the model was built on, which guards against fitting a period's quirks.

**Internal versus external validation** — internal means new patients from the same health system; external means a different institution, country, or equipment. External is much the harder test, and this paper has eight.

**Confidence interval** — the range of true values consistent with the data. Its **width** is the useful part: for an AUROC it is driven mainly by the number of cases, which is what makes Lesson 1 possible.

**Hanley–McNeil formula** — the standard way to compute an AUROC's standard error. Its structure is what lets you invert an interval to recover a case count.

**Clustering** — when measurements are not independent because several come from the same person. Here 2.5 ECGs per patient, which is why patient-level splitting matters.

**STARD / TRIPOD+AI** — reporting checklists for diagnostic accuracy studies and for prediction models. Neither is named in the abstract.

## 7. What You Can (and Can't) Say

**You can say:**

- A deep-learning model reading **images** of routine 12-lead ECGs identified patients warranting further testing for transthyretin amyloid cardiomyopathy, a treatable and frequently missed cause of heart failure.
- It was developed on 28,174 ECGs from 11,291 patients (293 with confirmed ATTR-CM) and achieved an AUROC of 0.84 (95% CI 0.79–0.89) in internal validation of 44,123 patients.
- It was tested in **eight external cohorts across five countries**, with AUROCs from **0.76 to 0.91** — the broadest external validation in this reading list.
- Performance held in two deliberately hard groups: patients with thickened heart muscle or severe aortic valve narrowing *without* amyloid (0.81), and patients already referred for confirmatory imaging (0.78).
- The authors reported positive predictive value as a named outcome and showed that adding AI-enabled echocardiography raised PPV from **0.24 to 0.66** while lowering sensitivity from **0.84 to 0.68** — roughly **14 false positives avoided per extra case missed**, at the prevalence implied by their analysis.
- Because it reads printouts rather than raw signal, it could in principle run in clinics without digital ECG export.
- The authors state that intended use and calibration require prospective evaluation.

**You can't say:**

- **"The test is 84% accurate."** 0.84 is an AUROC — a ranking measure — not an accuracy, and it rests on roughly 94 cases (my reconstruction), not on 44,123 patients.
- **"A positive result means a 24% chance of having the disease."** That PPV corresponds to an enriched cohort of roughly 5–7% prevalence. At the 0.21% prevalence of the paper's own internal validation set, the same operating point gives a PPV near **1.1%** — about 91 false alarms per true case. Which number applies depends entirely on who is being tested.
- **"This can be used to screen the general population."** At general-population prevalence the positive predictive value is a few percent at best. The authors propose it as a **prioritisation** step for people already under clinical suspicion, which is a much narrower claim.
- **"It was validated prospectively."** It is retrospective throughout. The authors say prospective evaluation is still required.
- **"It is calibrated and ready to deploy."** No calibration analysis is reported, and the authors name calibration as outstanding. Entry 90 in this list showed that discrimination can transport while the usable operating point collapses — calibration is what would reveal that.
- **"Performance was consistent across all eight cohorts."** Five of the eight are reported only as a range, with no individual values, sizes or case counts. Among the three that are named, ranking by lower confidence bound moves CACTUS cohort 1 from second to last, and the highest point estimate (0.91) comes from the smallest cohort (n = 121).
- **"It replaces echocardiography or nuclear imaging."** It is explicitly a step *before* those tests, to decide who gets them.
- **Anything about the methods** — threshold derivation, split procedure, case counts, calibration, funding, competing interests. I could not read them; my concerns are questions, not findings.

**This is education, not medical advice.** If you or a relative has heart failure that nobody has fully explained — particularly with a history of carpal tunnel syndrome, unexplained thickening of the heart muscle, or intolerance of usual heart-failure drugs — ATTR-CM is worth raising with a cardiologist, because it is now treatable and the diagnostic tests exist today. That conversation does not depend on this paper, and the AI tool described here is not available as a clinical service.

## 8. Bottom Line for Your Life

**For reading papers:** three habits, and the first two are arithmetic you can do from an abstract.

**Recover the case count.** A diagnostic study that reports a big cohort and an AUROC but no case count is hiding the number that matters. The confidence interval gives it to you, because an AUROC's precision is set by the minority class: cases ≈ (Q₂ − A²) / SE², with Q₂ = 2A²/(1+A). Here that turned "44,123 patients" into "roughly 94 cases." And check your answer against what the world allows — my first attempt returned 245 cases out of 251 patients in a screening cohort, which was the estimator's mirror-image solution rather than a fact, and only common sense caught it.

**Solve for the prevalence behind any predictive value.** Sensitivity and specificity belong to the test; PPV belongs to the population. A PPV of 0.24 reported without a prevalence implies one of roughly 5–7% — and the same model at the same threshold gives 1.1% in a 0.21%-prevalence population and 47.6% among patients already referred for imaging. If a paper will not state the prevalence, rearrange the formula and find it.

**And when a paper says adding a step "improved PPV," ask what it cost.** You can push PPV arbitrarily high by flagging almost nobody. The honest version reports both sides, as this paper does: PPV 0.24 → 0.66, sensitivity 0.84 → 0.68, which works out to about 14 false positives avoided per extra case missed. That exchange rate is the actual decision, and whether 14-to-1 is acceptable is a clinical judgement the arithmetic cannot make for you.

**For the subject itself:** two things are worth separating.

The disease matters. ATTR-CM was dismissed as rare and hopeless, is now known to be neither, and is still routinely missed for years. A cheap, universal test that helps decide who gets the expensive confirmatory scan is a genuinely useful thing to build, and reading printouts rather than raw signals is a thoughtful choice about where such a tool would actually have to run.

And the validation here is the most thorough this reading list has examined — eight cohorts across five countries, plus two stress tests that were chosen specifically to break the model and did not. Testing in patients who have thickened hearts *without* amyloid is exactly the experiment that distinguishes "learned the disease" from "learned that something is wrong," and it is the patient-level version of the control I spent yesterday's entry and the day before's asking for. It held.

What is missing is the bridge from a good ranking to a defensible referral: the case counts, the calibration, a prevalence attached to every predictive value, and a prospective test. The authors say most of this themselves, which is the mark of a paper worth taking seriously.

And a note that is becoming a theme. Three of the last four papers in this list have been readable only as abstracts, because they are paywalled with all rights reserved. Yesterday's entry escaped that because it was a registered trial and the public registry carried its methods. **This one has no registry, so the abstract is all there is** — and the things I most needed are precisely the things an abstract omits. The licence field now tells me in one call whether a paper will ever be fully readable; from here that check decides what goes on the reading list in the first place, rather than being discovered after days of waiting.

---

## Appendix: pre-registered questions, verification, landmark screen, restock, and status on 2026-12-02

### The three questions written down before reading, and what happened to them

Recorded on 2026-11-30 and sharpened on 2026-12-01 by technique 411.

**Question 1.** *"Where did the prespecified threshold come from, was it frozen before any of the eight cohorts were scored, and did sensitivity/specificity hold or collapse in each (390, 398, 379)?"* — sharpened to: *"prespecified WHERE, and can a reader outside the paper verify WHEN?"*

**Not answerable from the abstract, and the sharpened form has a definite negative answer.** The abstract reports sensitivity 0.72 and specificity 0.86 at a prespecified threshold in internal validation, and gives **no per-cohort sensitivity or specificity for any of the eight external cohorts** — only AUROCs. So whether the operating point held cannot be assessed at all.

**And a discrepancy the abstract does not reconcile: the sequential analysis runs at sensitivity 0.84, not 0.72.** So at least two operating points are in play. **On the sharpened question: this is a retrospective study with no registry, so there is no external record of when the threshold was fixed — a reader cannot verify the timing even in principle.** That contrast with yesterday's entry 94, whose threshold was fixed in a public registry before enrolment with drift measurable afterwards at 0.384 percentage points, became technique 415.

**Question 2.** *"At what prevalence is the PPV of 0.24 computed, and what is ATTR-CM prevalence and case COUNT in each of the three screening cohorts (395, 357, 381)?"* — plus 408: *event counts should be recoverable.*

**Answered by reconstruction, and it is the entry's most useful arithmetic.** Solving the PPV identity backwards: a PPV of 0.24 at sensitivity 0.84 implies prevalence **5.0%** (if specificity 0.86) to **7.0%** (if 0.80) — an **enriched cohort, not a population**. The abstract never says which cohort produced it.

Case counts recovered from AUROC interval widths via Hanley–McNeil: **~94 cases in internal validation (0.21% of 44,123)**; ~56 in SCAN-MP (8.7% of 645); ~15 in CACTUS 1 (6.0% of 251); ~28 in CACTUS 2 (23% of 121). At the internal validation's own 0.21%, the prespecified point gives **PPV ≈ 1.1%**, against **47.6%** among patients referred for imaging — a 43-fold span for one unchanged model. Became techniques 413 and 414.

**Question 3.** *"Were the splits at PATIENT level given 28,174 ECGs from 11,291 patients with only 293 cases (331, 388, 385, 386)?"*

**Partly answered, and the answer is "not stated, but partly mitigated."** 28,174/11,291 = **2.495 ECGs per patient**, so clustering is real. The abstract does not state whether splits were at patient level, nor whether the 11,291 development patients were excluded from the 44,123 internal validation patients. **The temporal validation window (July 2023 – July 2025, after development ended June 2023) is a genuine partial guard** — it is not a patient-level guarantee, since a patient seen in both periods appears in both sets, but it is better than a random split and deserves credit.

**A fourth finding I had not pre-registered, and the paper's best feature:** the sequential analysis makes the PPV/sensitivity trade **explicit and quantifiable** — 0.24 → 0.66 against 0.84 → 0.68, which works out to **14.4 false positives avoided per extra case missed** at the implied prevalence. This is the positive counterpart to entry 92's complete omission of PPV, and became technique 416.

### Verification performed

All arithmetic checked with independent scripts (`verify_attr.py`, `verify_attr2.py`).

**Confirmed from the paper's own numbers:** 28,174/11,291 = **2.495** ECGs per patient; 293/11,291 = **2.595%** of development patients; the Key Points claim of 8 external cohorts spanning 0.76–0.91 is **consistent** with 5 external (0.78–0.89) plus 3 screening (0.76, 0.79, 0.91).

**Derived by me, not in the paper:**

- Implied case counts: **~94** internal validation (0.213%), **~56** SCAN-MP (8.68%), **~15** CACTUS 1 (5.98%), **~28** CACTUS 2 (23.14%) — each cross-checked against the large-sample shortcut (94, 54, 14, 27 respectively)
- PPV at the prespecified point (sens 0.72, spec 0.86): **1.1%** at 0.21%, **2.5%** at 0.5%, **9.5%** at 2%, **24.7%** at 6%, **47.6%** at 15%; NPV **99.93%** at 0.21%
- Prevalence implied by the reported PPV of 0.24: **5.0%–7.0%**
- Sequential trade per 1,000 at 6% prevalence: false positives **159.6 → 21.0**, cases missed **9.6 → 19.2**; **14.4 false positives avoided per extra case missed**; **19.0%** of detectable cases lost; PPV gain **2.75-fold**
- Cohort ranking inversion: by point estimate CACTUS 2 (0.91) > CACTUS 1 (0.79) > SCAN-MP (0.76); **by lower bound** CACTUS 2 (0.82) > SCAN-MP (0.68) > **CACTUS 1 (0.65)** — CACTUS 1 moves from 2nd to last on a 0.28-wide interval; the highest point estimate comes from the smallest cohort

**An error of my own, caught and corrected before publication.** My first case-count estimator searched all possible counts and returned **245 of 251** for CACTUS cohort 1 — absurd for a screening cohort. Cause: the Hanley–McNeil standard error is **U-shaped** in the case count, blowing up when either class is tiny, so an unconstrained search can land on the mirror-image branch (245 cases and 6 controls fits the interval as well as 15 cases and 236 controls). Constraining to the minority class gives **~15**, confirmed by the large-sample shortcut at 14. **The number 245 appears nowhere in this summary except as the worked example of the trap.** Recorded in technique 413, because an estimator that fits the data is not the same as one that fits reality.

**One external corroboration of the method:** SCAN-MP studies older Black and Hispanic adults with heart failure, a group whose ATTR-CM prevalence is independently reported in the high single digits; the reconstruction gives **8.68%**. Plausibility, not verification — the paper publishes no counts to check against.

**Not retrievable (statements about my access, not the paper):** the entire Methods section; case counts for every cohort; the threshold's derivation cohort and timing; per-cohort sensitivity and specificity; the identities, sizes and individual AUROCs of 5 of the 8 external cohorts; calibration; decision-curve or net-benefit analysis; split procedure and patient-level exclusions; which cohort produced the PPV of 0.24; funding; competing interests (the author list discloses the corresponding author as an Associate Editor of *JAMA*, but the statement text is unavailable); ethics approval; code and data availability; and any reporting guideline. **PMC holds a record (PMC13525484) but no body**, because JAMA does not release full text to PMC as XML; the licence is **"Copyright 2026 American Medical Association. All rights reserved, including those for text and data mining, AI training, and similar technologies"**, `is_open_access: false`, **so this entry is final rather than provisional**. Direct quotation was kept minimal accordingly. **Nothing was reproduced that was not read.**

**Link verification:** the DOI was searched against the live PubMed index today and resolves uniquely to PMID 42663420. The article record was verified against the live PubMed record on 2026-11-30 and the PMC record and licence on 2026-12-01; abstract text was identical on both retrievals. Publisher and resolver hosts are DNS-blocked here, so live-record verification is the basis, as the standing rule permits.

### Landmark screen, 2026-11-25 → 12-02

**Two records, both already assessed.** PMID **43112877** — ScreenTrustMRI, decoded yesterday as entry 94. PMID **43104024** — the *Nature* Author Correction assessed on four previous days; changes no reported result. **Nothing displaced the queue**, so shelf item (R) proceeded as planned.

### Restock attempt, and a tool failure worth recording

**The restock did not complete, and I am recording why rather than claiming it did.**

Per yesterday's plan the restock was to **filter for PMC open access up front**. Two problems arose:

1. **The `pmc[sb]` subset filter returns zero results in this environment**, under both publication-date and entry-date windows, for queries that return hundreds of records without it. The filter appears unsupported by this server's query handling, so the "filter for open access up front" strategy is **not available as written** and the plan needs amending: topic-search first, then check PMC availability per candidate.
2. **`convert_article_ids` failed with `API_ERROR` at batch sizes of 20, 10 and 5** — a service fault, not a parameter problem, since the same tool worked yesterday. So the per-candidate PMC check could not be run today.

A candidate pool exists: a topic search for medical-AI papers mentioning external validation, prospective design, randomisation or calibration, published 2026-11-15 to 12-02, returned **563 records**, of which 40 were retrieved. **None has been licence-checked or PMC-checked, so none is shelved** — shelving an unchecked candidate is exactly the mistake technique 406 was written to prevent.

**Carried to the next run, with the method amended:** topic-search, then `get_article_metadata` in small batches (which returns the PMC identifier directly and so sidesteps the broken converter), then a licence check on survivors before anything is shelved. Candidate already in hand from 2026-12-01: PMID **43078740**, the *Lancet Digital Health* systematic review of AI-literacy competency needs, which is OSF-preregistered and therefore checkable against a primary source.

### Status

**Queue:** shelf item (R) is decoded as entry 95 and is now ticked.

**Shelf: ONE spare, and it is abstract-only.**

- **(Q)** LLM-in-clinical-neurology scoping review — PMID 43056665, DOI 10.1212/CPJ.0000000000200687, *Neurol Clin Pract* 2027;17(1):e200687, PROSPERO CRD420251082465. Confirmed on 2026-12-01: no PMC copy, not open access. **Final as abstract-only.** Its redeeming feature is the PROSPERO registration, which makes its prespecification checkable against a primary source — and entries 94 and 95 have just made that the most valuable property a paper can have: **94 had a registry and its methods were verifiable despite a paywall; 95 had none and its methods are simply unavailable.**

**The access problem is now the list's main constraint, and it is structural.** Four of the last five decodes have been abstract-only (91 was full text; 92 full text; 93, 94, 95 abstract-only). The cause is not bad luck: it is that the highest-impact journals in this field are predominantly closed, and the licence check from 406 confirms it in one call. **Two adaptations follow.** First, **the restock must prioritise PMC-available candidates**, by the amended method above since `pmc[sb]` does not work here. Second, **a registered study is worth more to this list than an unregistered one of equal design**, because a registry is a primary source no paywall controls — which is now a shelving criterion alongside the licence check.

**Standing watch items:** PM Heart trial results (protocol PMID 42893738), quarterly. **NCT04832594** (ScreenTrustMRI), quarterly — for the harms data, the composite's component breakdown and the baseline-MRI detection count, the three things entry 94 could not assess.

**Standing offers, not yet taken up:** upgrade the abstract-only entries (Gulshan #2, Ardila #8, McKinney #10, Gabet #93, Salim #94, Croon #95) if PDFs are supplied — **entry 95 would gain most, since its case counts, calibration and threshold derivation are all in a Methods section I could not read, and nine of my concerns are questions that section would settle**; retrofit summary #1 (Vishwanath) with a Statistics Spotlight; upgrade entries 68, 76 and 82 if PMC bodies appear.

**Techniques added today: 413–416.** The queue now holds 416 numbered techniques.

# ScreenTrustMRI: a randomised trial of AI-selected supplemental breast MRI

**Entry 94 — decoded 2026-12-01**

Salim M, Crippa A, Azizpour H, Eklund M, Smith K, Strand F.
"Supplemental MRI screening for breast cancer in women identified as high risk using artificial intelligence in Sweden (ScreenTrustMRI): a randomised controlled trial."
*The Lancet* 2026 Nov 30. Online ahead of print.

Karolinska Institutet (Oncology and Pathology; Medical Epidemiology and Biostatistics); Karolinska University Hospital Radiology; Södersjukhuset Radiology; KTH Royal Institute of Technology, Division of Computational Science and Technology. Stockholm, Sweden.

**Trial registration: ClinicalTrials.gov NCT04832594** — registered, retrieved today, and used as a primary source.

**Verified source links**

- DOI: https://doi.org/10.1016/S0140-6736(26)01728-9
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43112877/
- Trial registry (primary source, retrieved and read in full): https://clinicaltrials.gov/study/NCT04832594
- Journal full text: **not available.** No PubMed Central copy exists.

## Basis of this analysis: the paper's abstract, plus the complete trial registry record

**This is an unusual and much stronger position than a plain abstract-only reading, so it is worth being precise about.**

The *journal article* is abstract-only to me. There is no PMC copy, and the record carries *"Copyright © 2026 Elsevier Ltd. All rights reserved, including those for text and data mining, AI training, and similar technologies"* with `is_open_access: false`. Applying the licence check this list adopted yesterday: a free full-text copy is **not coming**, so this entry is final rather than provisional, and the paper should not go on a deferred list.

But the *trial registry record* I read in full. ClinicalTrials.gov records are public-domain US government data, and NCT04832594 turned out to contain a great deal that the abstract does not: the registered primary outcome with its exact composite definition and time window, the registered enrollment target, the AI tool's internal structure and its three component models, how and when its two thresholds were set, the MRI protocol and reading procedure, the full eligibility and exclusion criteria, and the secondary outcome list.

So: **the paper's results come from its abstract; the paper's methods and prespecification come from the registry.** The Lancet's structured RCT abstract is itself far richer than a typical abstract — it carries the participant flow, the primary endpoint, the result with confidence intervals, the p-value, the registration number and the funders. Between the two, I can do real verification, and I did: the event counts below are reconstructed and corroborated three independent ways.

Given the publisher's text-and-data-mining reservation, I have kept direct quotation from the article to a minimum and written analysis rather than reproduced content. Quotations from the registry are given freely, as public-domain material. **Nothing below is reproduced that I did not read.** Where I write "not reported," I mean not in the abstract and not in the registry.

Based on the article record retrieved from PubMed and the trial record retrieved from ClinicalTrials.gov.

---

## 1. The Gist

Mammograms miss cancers. Not occasionally — substantially. Dense breast tissue can hide a tumour the way fog hides a car, and a cancer that is invisible this year can surface eighteen months later as a lump, by which time it is bigger and more likely to have spread. Those are called **interval cancers**, and they are the central unsolved problem of breast screening.

MRI finds far more of these. The trouble is cost and capacity: you cannot MRI every woman in a national screening programme. So the question becomes a targeting problem — can you work out *in advance* which women with a clean mammogram are nevertheless the ones hiding something?

This Swedish trial did something that, as far as this reading list has seen, nobody had done before. They took 59,810 women who had just had a **negative** screening mammogram at Karolinska, ran every mammogram through an AI tool, and used it to flag the 7.6% at highest risk of a missed cancer. Then — and this is the part that matters — they **randomised** those women: half were offered a supplemental MRI, half continued with standard care. Then they waited 27 months and counted how many cancers in each group ended up being caught late.

The result: late-caught cancers occurred in 4.8 per 1,000 women in the MRI group and 26.1 per 1,000 in the no-MRI group. An absolute reduction of 21.3 per 1,000, with a p-value of 0.0021.

**Why this entry is different from the 93 before it.** Every previous paper in this list has been, at bottom, *"we built a model that predicts something."* Even the best of them — and some were very good — could only show that a number came out of a computer and correlated with reality. This paper shows something else: **a model was used to decide what happened to real patients, and the decision was tested by randomisation.** That is the top of the evidence hierarchy, and it is the first time this list has had one in front of it.

**Two things to hold onto.**

First, and this is the single most important fact about the paper: **the entire result rests on 20 events.** Three late-caught cancers in the MRI group, seventeen in the no-MRI group. I reconstructed those counts from the reported rates and confidence intervals and confirmed them three separate ways. "21.3 fewer per 1,000" is a real and prespecified finding, and it is also **14 fewer cancers, among 1,276 women**. The confidence interval runs from 7.7 to 34.9 fewer per 1,000 — the true benefit could be a fifth of the headline or half again larger.

Second, **the trial measures earlier detection, not lives saved.** The endpoint counts cancers caught late. Catching them earlier is the intended benefit and the trial genuinely achieved it. But whether finding a cancer at 12mm rather than 20mm makes a woman live longer is a separate question this trial did not ask and could not answer — and it is the question on which the whole history of screening has turned.

What impresses me most, though, is something procedural. I checked the registry against the paper, and **the primary endpoint in the published report matches the one registered before the trial started — the same three components, the same 27-month window, the same per-1,000 metric.** This list has looked for that kind of match 94 times and found it cleanly twice. The AI tool and its cut-off were frozen in advance too, and the cut-off drifted by only 0.4 percentage points over two years. Whatever one concludes about the 20 events, this trial was run honestly and said in advance what it would do.

## 2. Study Snapshot

**What kind of study:** a **pragmatic randomised controlled trial** — the first RCT in this reading list. "Pragmatic" means it was run inside a working national screening programme rather than an artificial research setting, so the results reflect what would actually happen in practice.

**Where:** Karolinska University Hospital, Stockholm, Sweden. A single centre, with a single MRI scanner.

**When:** women screened between 1 April 2021 and 7 April 2023. The registry gives a start date of 2021-04-01 and a primary completion date of 2023-04-01, both consistent with the paper.

**Who was eligible:** women aged 40–74 with a complete four-view screening mammogram read as **negative** in Sweden's national programme. The registry lists the exclusions, which matter for interpretation: women already in hereditary-cancer surveillance, breast implants, prior breast cancer, breastfeeding, MRI contraindications, and cases where the AI tool could not process the images. **So this is not a genetically high-risk population** — it is ordinary screening attendees whom an algorithm flagged.

**The AI tool (AISmartDensity), from the registry — none of this internal detail is in the abstract):** three equally weighted component models analysing the mammogram — a **masking** predictor (how much the tissue could be hiding), a **risk** predictor, and a **cancer-signs** predictor (itself combining a commercial CAD model and an in-house academic one). The combined score is then multiplied by (110 − age)/70, a deliberate age adjustment whose stated purpose is to keep the proportion of MRIs similar across younger and older women.

**How the threshold was set, and this is the methodologically best thing in the trial:** the registry states that the AI Joint Score cut-off was fixed at the **92nd percentile** of an initial population of examinations collected 1–24 March 2021, the masking cut-off at that sample's median, and that *"the specific AI tool and its settings will remain the same during the study."* Declared in advance, in a public registry, before enrolment.

**The screening funnel, re-added from the paper's own numbers:**

- 59,810 women screened
- 4,555 flagged high risk (**7.616%**) and 55,255 low risk (92.384%) — these sum exactly to 59,810
- 452 of the high-risk group (9.9%) excluded because they had been recalled for further assessment
- 4,103 remained eligible and were invited — 6.9% of those screened
- **1,315 agreed to participate: 32.05% of those invited**
- 663 assigned to supplemental MRI; 652 to no MRI (summing to 1,315)
- **559 of the 663 (84.3%) actually underwent MRI;** 104 did not
- Randomised women as a share of everyone screened: **2.20%**

**Against the registered target:** the registry records a planned enrollment of **2,500**. The trial randomised 1,315 — **52.6% of target**. The abstract does not flag this.

**The MRI, from the registry:** a GE Signa Premier 3T scanner, with a protocol fixed for the trial's duration. Every MRI read by **two radiologists**, the second with access to the first's assessment, with consensus discussion on disagreement. Findings classified by BI-RADS, with follow-up specified in advance for each category.

**Randomisation and masking:** 1:1, sequence generated in Microsoft Excel by a study administrator, **without stratification or blocking**. Investigators and radiologists were masked to the allocation sequence. Outcomes were ascertained by linkage to the **Swedish National Breast Cancer Registry** — independent of the trial team and of allocation.

**A clean design choice worth naming:** AI was used **only to decide who was eligible for randomisation**, never to localise findings on an image. The algorithm's job was selection; the radiologists' job was reading. Those two roles stay separate, which makes the trial a test of AI-guided *targeting* rather than a muddle of targeting and interpretation.

**The primary endpoint**, as registered and as published: a composite called **early detection failure** — a cancer that was either (1) an interval cancer, (2) node-positive, or (3) invasive and larger than 15mm — within 27 months. The registry adds a clause the abstract does not: *"Cancer detected at the initial screening mammography or MRI shall not be included."*

**Primary analysis:** modified intention to treat, including every randomised woman not diagnosed at the baseline examination, **regardless of whether those assigned to MRI actually had one.** That is the conservative choice, and the registry shows the baseline exclusion was prespecified rather than invented afterwards.

**Results as reported:** 4.8 per 1,000 (95% CI 1.0–13.9) in the MRI group versus 26.1 per 1,000 (15.3–41.4) in the no-MRI group; absolute risk difference −21.3 per 1,000 (−34.9 to −7.7), p=0.0021.

**Reconstructed event counts (mine, not the paper's):** **3 events in the MRI arm and 17 in the no-MRI arm, 20 in total.** Method and corroboration in section 5.

**Funding:** Swedish Cancer Society, Swedish Breast Cancer Society, Region Stockholm, and MedTechLabs. The registry names the sponsor as Karolinska University Hospital, with KTH, Region Stockholm and Bröstcancerförbundet as collaborators. **No commercial sponsor** — though one component of the AI tool is an unnamed commercial CAD model.

**Competing interests:** not retrievable. **Ethics approval:** not retrievable from either source. **Results posted to the registry:** no (`has_results: false`).

## 3. How Strong Is This Evidence? (Grade 4 out of 5)

**What this grade means.** The best-designed and most honestly conducted study this reading list has assessed. It earns the 4 on design, registration and conduct. It does not reach 5 because the whole result rests on 20 events, two-thirds of invited women declined, the composite endpoint is never broken into its parts, and what was measured is earlier detection rather than benefit to health.

**What is genuinely excellent:**

**It is randomised, and that changes everything.** Ninety-three previous entries could at best establish that a model's output tracked reality. Randomisation is what lets you say the *intervention* caused the *difference*, because the two groups differ by nothing else. Every confounding worry that has dominated this list — selection into the cases group, unmatched covariates, prevalence set by design, labels influenced by the thing being predicted — is answered here by the allocation itself.

**Prespecification verified against a primary source, and it holds exactly.** The registered primary outcome is a composite of interval cancer, node-positive cancer, or invasive cancer over 15mm, within 27 months, expressed per 1,000 women. The published primary endpoint is the same three components, the same window, the same metric. No substitution, no added component, no shifted time horizon. **This list has achieved a clean prespecification check twice in 94 entries, and this is the cleaner of the two.**

**The AI tool and its threshold were frozen before enrolment and said so publicly.** The registry states the settings will not change, fixes the cut-off at the 92nd percentile of a March 2021 sample, and names the masking cut-off as that sample's median. Two years later the realised high-risk rate was **7.616%** against the 8% the cut-off implies — **a drift of 0.384 percentage points.** This list has watched frozen thresholds hold (entry 91) and collapse (entry 90); here one was frozen in a public registry before any outcome existed and held almost exactly.

**The analysis population is the conservative one.** Modified ITT keeps the 104 women who were offered MRI and did not have one in the MRI group, which drags the intervention's apparent benefit *down*. A per-protocol analysis would have flattered the result. They did not do that.

**Outcome ascertainment is independent of allocation.** Linkage to the national cancer registry means the outcome was not recorded by anyone who knew or cared which arm a woman was in. For a trial where the intervention cannot be blinded — a woman knows whether she had an MRI — this is the right way to protect the endpoint.

**AI's role is cleanly bounded.** Selection only, never localisation. This is what makes the trial interpretable: it tests one thing.

**Non-commercial funding, in a field where that is not the norm.**

**What holds it back:**

**Twenty events.** Three versus seventeen. The confidence interval on the risk difference runs from −7.7 to −34.9 per 1,000, a **4.5-fold span** between its ends, and the MRI arm's own interval spans **13.9-fold** (1.0 to 13.9 per 1,000). The direction of effect is secure; the size of it is barely pinned down at all.

**Two-thirds of invited women declined.** 1,315 of 4,103, so 32.05% participated. Who accepts an extra MRI is not random — plausibly the more health-conscious, more anxious, or more advantaged. Randomisation protects the *comparison* perfectly and says nothing about whether these 1,315 resemble the 4,103, let alone the 59,810.

**The trial reached 52.6% of its registered enrollment target.** The abstract does not mention this. A trial that enrols half its planned sample and still clears significance on 20 events is a trial whose effect estimate should be treated as an upper bound, not a best guess.

**The composite is never taken apart.** Three components of very unequal clinical weight, bundled, with no breakdown. Node-positive versus node-negative is a major prognostic divide. Sixteen millimetres versus fourteen is an arbitrary line through similar prognoses. With 20 events spread across three overlapping categories, no component-level inference is possible even in principle — but a reader still needs to know which one moved.

**The endpoint measures timing, not health.** Catching cancers earlier is the mechanism by which screening is *supposed* to save lives, and this trial demonstrates the mechanism. It does not demonstrate the saving. No mortality or morbidity endpoint is registered.

**Harms are absent from the abstract.** Supplemental MRI in 559 women will have produced false positives, second-look ultrasounds, biopsies of benign lesions, and anxiety. The registry shows these were collected — BI-RADS codes, biopsy results, a participant questionnaire are all registered secondary outcomes — so the data exist. A screening trial's benefit is uninterpretable without its harms beside it, and the abstract gives the benefit alone.

**One centre, one scanner, one country.** Sweden has a mature, high-participation national screening programme and a population that is not demographically typical of most countries. The AI tool's 92nd-percentile cut-off was calibrated on this population.

**Not enough to pull it below a 4:** the design answers the questions that have defeated every previous entry, the prespecification is verified, the thresholds were frozen publicly in advance, and the analysis choices are consistently the conservative ones.

## 4. The Editor's Concerns

**Concern 1: report the event counts in the abstract. The reader cannot calibrate the finding without them.**

Your primary result is given as rates per 1,000 with confidence intervals, and the absolute risk difference as 21.3 per 1,000. I reconstructed the underlying counts as **3 events in the MRI arm and 17 in the no-MRI arm** — 20 in total — and corroborated the reconstruction three ways: both point estimates reproduce to the reported decimal, both exact Clopper-Pearson intervals reproduce to within rounding (1.0–13.9 and 15.3–41.4 per 1,000), and Fisher's exact test on 3/625 versus 17/651 gives p=0.0025 against your reported 0.0021, with the uncorrected chi-square giving 0.0022.

I should not have had to do this. "21.3 fewer per 1,000" and "14 fewer cancers among 1,276 women" are the same result, and they land very differently on a reader deciding whether to change a national programme. Please give the counts in the abstract, next to the rates.

The same applies to your confidence interval, which deserves to be read aloud rather than parenthesised: the benefit is somewhere between 7.7 and 34.9 fewer events per 1,000. Your point estimate is 21.3. A reader should know that the data are consistent with roughly a third of that.

**Concern 2: break the composite into its components, with the caveat attached.**

Your composite bundles interval cancer, node-positive disease, and invasive cancer over 15mm. These are not interchangeable. Nodal status is one of the strongest prognostic factors in breast cancer. A 15mm size threshold is a reasonable convention, but a 16mm tumour and a 14mm tumour have broadly similar outlooks, and one counts as a failure while the other does not.

With 20 events across three overlapping categories you cannot power a component analysis, and I would not ask you to claim one. But please **report the counts anyway**, explicitly labelled as descriptive and underpowered. If most of the 14-event difference is node-positive disease, that is a far more clinically meaningful trial than if most of it is tumours crossing a 15mm line. A reader cannot currently tell, and the data are in your database.

**Concern 3: the endpoint excludes cancers your intervention finds at baseline, and that needs stating prominently.**

Your registry entry is explicit that cancers detected at the initial mammography or MRI are not counted. This is a defensible and prespecified choice — a cancer found at baseline has not had its detection delayed, which is what you set out to measure.

But note what it means structurally. The intervention arm receives an extra test at baseline, and every cancer that test finds is **removed from the endpoint entirely** rather than counted as a success. So the intervention has a built-in route to convert would-be events into exclusions. That is the intended mechanism, not a flaw — but it makes your endpoint a measure of **detection timing**, and a reader could easily mistake "early detection failure reduced by 82% relative" for a statement about outcomes.

Your Interpretation is carefully worded and I want to credit that: you write that supplemental MRI *reduced early detection failure*, not that it saved lives. Please go one step further and say in the abstract that the trial was not designed to assess mortality or morbidity, and that stage shift is a surrogate whose translation into benefit is the open question in screening. Your registered secondary outcome "MRI-detected breast cancer" gives the count of baseline detections; publish it beside the primary result so readers can see the full accounting.

**Concern 4: publish the harms in the same breath as the benefit.**

559 women had a contrast-enhanced breast MRI. Your registry pre-registers BI-RADS codes for every examination, biopsy results within two months, and a participant questionnaire. So you have the false-positive count, the second-look ultrasound count, the benign biopsy count.

A screening intervention's benefit cannot be appraised without them. 47 women must be invited to MRI to prevent one early detection failure — about 40 scans performed, given your 84% uptake. A reader needs to know what those 40 scans cost in recalls, biopsies and anxiety before judging whether 47-to-1 is a good trade. Reporting benefit alone is the oldest problem in screening literature, and you are well placed to avoid it.

**Concern 5: address the 32% participation rate, and the 53% of target enrolment.**

1,315 of 4,103 invited women agreed. Randomisation makes your comparison internally valid regardless — I want to be clear that the 68% who declined do not bias your effect estimate. What they affect is **to whom it applies.**

Women who accept an unscheduled MRI after being told an algorithm flagged them are plausibly more health-conscious, more anxious, better resourced, or more able to take time off. If their underlying cancer biology or their propensity to return for later screening differs, the 21.3 per 1,000 is a statement about volunteers, not about the 7.6% the algorithm flags.

Separately, your registry records a planned enrolment of 2,500 and you randomised 1,315. The abstract does not mention the shortfall. Please report it, say whether recruitment was closed early or simply fell short, and give any baseline comparison you have between participants and decliners.

**Concern 6: one centre, one scanner, one threshold calibrated on one population.**

Your AI cut-off was set at the 92nd percentile of examinations from a three-week window in March 2021 at Karolinska. I want to praise how well that held — the realised high-risk rate over two years was 7.616% against the 8% implied, a drift of 0.384 percentage points, which is a frozen threshold behaving almost perfectly.

But a percentile cut-off is defined *relative to the population it was computed on*. Transplant it to a programme with different age structure, different breast-density distribution, different mammography equipment or different reading practice, and the 92nd percentile of Stockholm is not the 92nd percentile of anywhere else. Before any other programme adopts this, the cut-off needs re-deriving locally, and your paper should say so.

The single 3T scanner and fixed protocol are good internal science and a further external limit.

**Concern 7: smaller matters.**

**Randomisation without stratification or blocking**, with the sequence generated in Excel. At n=1,315 simple randomisation is generally adequate and I raise this only because you disclosed it, which is to your credit. Please report the baseline comparability of the two arms, especially on age and AI score, since you have both.

**Name the commercial CAD model.** Your registry describes the cancer-signs predictor as combining one commercial and one in-house academic CAD model. The commercial one is unnamed in both registry and abstract. Reproducibility and competing-interest assessment both need it.

**Post your results to the registry.** NCT04832594 currently shows `has_results: false`. You registered eleven secondary outcomes; posting them closes the loop you opened.

**Competing interests and ethics approval** are not retrievable from either the abstract or the registry. *The Lancet* requires both, so they exist in the full text; I record them as not retrievable rather than absent.

## 5. Statistics Spotlight

Three lessons. The first is a reconstruction method; the second is about what randomisation does and does not buy; the third is about composites.

**Lesson 1: you can recover the event counts from a rate and its exact confidence interval — and you should, because the counts are the real finding.**

This paper reports rates, not counts. Here is how to get the counts back, and why it is the most valuable two minutes you can spend on a trial like this.

When an event is rare, the usual confidence interval formulas break down, so trials use an **exact (Clopper-Pearson) interval**, computed from the binomial distribution itself. The key property for us: that interval is a deterministic function of exactly two numbers — the event count *k* and the group size *n*. So if a paper gives you a rate and an exact interval, you have two equations and two unknowns, and the integer constraint on *k* usually pins it down uniquely.

Work it for the MRI arm. The reported rate is 4.8 per 1,000 with interval 1.0 to 13.9. Try candidate counts:

- k = 3, n = 625 → 3/625 = 4.80 per 1,000 ✓, and the exact interval is **1.0 to 13.9 per 1,000** ✓

Both match. And for the no-MRI arm, reported 26.1 per 1,000 with interval 15.3 to 41.4:

- k = 17, n = 651 → 17/651 = 26.11 per 1,000 ✓, exact interval **15.3 to 41.4 per 1,000** ✓

**So: 3 events versus 17. Twenty events in total.**

Three independent corroborations, which is what turns a guess into a reconstruction. The point estimates match to the reported decimal. Both exact intervals match to within rounding. And Fisher's exact test on 3/625 versus 17/651 gives **p = 0.0025**, with the uncorrected chi-square giving **p = 0.0022**, against the paper's reported **p = 0.0021**. Three separate quantities all land where 3-and-17 predicts.

**Why the counts matter so much more than the rates.** "An absolute risk difference of 21.3 per 1,000" sounds like a population-level fact. "Fourteen fewer cancers, out of 1,276 women" is the same fact and tells you immediately that the trial is small, that a handful of events in either direction would move it substantially, and that the enormous-sounding **81.6% relative reduction** (4.8 versus 26.1) is what you get when you divide 3 by 17. Small trials that reach significance systematically **overestimate** effect size, because only the larger random excursions clear the threshold. The direction here is well supported; the magnitude is probably flattered.

**The everyday version:** "our defect rate fell 82%" from a factory that made 1,276 items and found 17 defects last month and 3 this month. The percentage is arithmetically correct and tells you almost nothing about next month.

**The watch-out:** whenever a result is reported as a rate per 1,000 or a percentage, multiply back by the denominator before forming any opinion. When the paper gives an exact confidence interval, you can usually recover the count even if the paper never prints it — and if a reported interval turns out to be reproducible by *no* plausible integer count, that is a finding in itself.

**Lesson 2: randomisation buys you internal validity and nothing else. It does not buy you generalisability.**

This is the most important conceptual point in the entry, because randomisation is so powerful that people assume it fixes everything.

**What randomisation does.** Assigning by chance means the two groups differ, on average, in *nothing* except the intervention — not in age, not in breast density, not in health-consciousness, not in factors nobody has thought to measure. So when the two groups' outcomes differ by more than chance explains, the intervention caused it. This is why every confounding worry that has dominated this reading list evaporates here. Entry 92's cases came from a specialty clinic and its controls from a matched pool; entry 89's clusters could have been artefacts of the algorithm; entry 93's best predictions might have been body shape. **None of those questions arises in this trial**, because the only systematic difference between the 663 and the 652 is the MRI.

**What randomisation does not do.** It says nothing about who got into the trial in the first place. Here the funnel is severe: 59,810 screened → 4,555 flagged → 4,103 invited → **1,315 agreed (32.05%)**. So the randomised population is **2.20% of the women who walked through the door**, and it is the 32% of flagged women who said yes to an unscheduled MRI.

The two concepts have names worth knowing. **Internal validity** is "is the comparison within this trial sound?" — and here it is essentially perfect. **External validity** is "does this result apply to anyone else?" — and here it is genuinely uncertain. Randomisation is a tool for the first and does nothing at all for the second.

**The everyday analogy:** you want to know whether a new teaching method works. You advertise, 100 of 300 invited families volunteer, you randomly assign those 100 to new method or old, and the new method wins. You have learned, rigorously, that the method works **for families who volunteer for educational experiments**. You have learned nothing about the 200 who did not reply, who may be exactly the families the method was meant to help.

**The watch-out, which cuts both ways.** Do not let a low participation rate make you discount a randomised result — the effect estimate is unbiased *for the randomised population*, and that is a real thing to know. But do not let the word "randomised" carry the result to populations the trial never touched. The question to ask is always: randomised *among whom?* Here: among the third of AI-flagged Swedish screening attendees willing to have an extra MRI.

**Lesson 3: a composite endpoint is a bundle, and the bundle can hide which item did the work.**

Trials use composites because single rare events need impossibly large samples. Combine three related bad outcomes and you get enough events to run a trial. This paper's composite — **early detection failure** — fires if a cancer is an interval cancer, *or* node-positive, *or* invasive and over 15mm.

**The legitimate case for it:** all three mean "this cancer was caught later than we would like," the trial was powered on the bundle, and the composite was registered in advance with exactly these three components. Nothing was swapped in after the fact — I checked.

**The problem:** the components are not clinically equal.

- **Node-positive versus node-negative** is one of the sharpest prognostic divides in breast cancer, bearing directly on treatment and survival.
- **Invasive and over 15mm** is a sensible convention around an arbitrary line. A 16mm tumour counts as failure; a 14mm tumour does not; their prognoses are similar.
- **Interval cancer** is partly a statement about the screening programme rather than the tumour.

So "14 fewer early detection failures" could mean 14 fewer women with cancer in their lymph nodes — a major clinical result — or 14 tumours that happened to be found at 13mm instead of 17mm — much less so. **The abstract gives no breakdown, so a reader cannot tell.** With 20 events across three overlapping categories, no breakdown could be statistically conclusive — but the descriptive counts would still change how the result reads, and they exist in the authors' database.

**A tiny worked example of how composites mislead.** Suppose a drug trial reports a composite of "death, heart attack, or hospital admission" and finds a 30% reduction. Encouraging — until the breakdown shows deaths and heart attacks identical in both arms, and the entire effect is fewer hospital admissions, in an unblinded trial where doctors knew who got the drug. The composite was real; the conclusion a reader drew from it was not.

**The watch-out, as a checklist.** For any composite: (1) Were the components registered in advance, or assembled after the data arrived? Here: registered, verified, exact match. (2) Are the components of comparable clinical weight? Here: no. (3) Is the per-component breakdown reported? Here: no. A composite that passes the first test and fails the third is a trustworthy trial with an under-reported result — which is precisely this one.

## 6. Jargon Translator

**Randomised controlled trial (RCT)** — a study where participants are assigned to treatment or no treatment **by chance**. Because the groups then differ only by the treatment, differences in outcome can be attributed to it. The strongest design for establishing cause, and this list's first.

**Pragmatic trial** — a trial run inside normal clinical services rather than a controlled research environment, so the result reflects what would really happen.

**Screening mammogram** — a breast X-ray in a woman with no symptoms, looking for cancer before it can be felt. **Negative** means nothing suspicious was seen.

**Interval cancer** — a cancer that appears between one screening round and the next, after a negative screen. Either it was missed, or it grew fast. The central problem screening tries to reduce.

**Masking** — dense breast tissue appearing white on a mammogram, the same colour as a tumour, so it can conceal one. One of the three AI components here is a masking predictor.

**Breast MRI** — magnetic resonance imaging of the breast, usually with injected contrast. More sensitive than mammography, more expensive, more likely to flag things that turn out to be harmless.

**Supplemental screening** — an extra test added on top of the standard one.

**Node-positive disease** — cancer found in the lymph nodes, meaning it has begun to spread beyond the breast. A major prognostic marker.

**Composite endpoint** — a single outcome that counts as having occurred if any one of several events happens. Used to accumulate enough events for a feasible trial. See Lesson 3.

**Early detection failure** — this trial's composite: interval cancer, or node-positive, or invasive over 15mm, within 27 months.

**Primary endpoint** — the one outcome a trial is designed and powered to measure, declared in advance. Everything else is secondary and more fragile.

**Prespecification** — deciding and publicly recording what you will measure *before* you see the data, so you cannot choose the flattering analysis afterwards. The registry is what makes it checkable.

**ClinicalTrials.gov / NCT number** — a public registry of trials, with the design and outcomes recorded at registration. Its records are public-domain, which is why this entry could read the methods even though the paper is paywalled.

**Intention to treat (ITT)** — analyse everyone in the group they were assigned to, whether or not they received the treatment. **Modified ITT** here means the same, after removing women whose cancer was already found at the baseline exam. ITT is conservative: non-compliance makes the treatment look worse, not better. The contrast is **per protocol**, which analyses only those who complied and tends to flatter.

**Absolute risk difference** — one group's rate minus the other's. Here 21.3 fewer events per 1,000. The honest headline number.

**Relative risk / relative reduction** — the ratio of the two rates. Here 4.8/26.1 = 0.18, an 81.6% relative reduction. Always sounds larger than the absolute difference and should never be quoted alone.

**Number needed to treat (or screen)** — how many people must receive the intervention to prevent one event. Here about **47 women invited to MRI** per early detection failure prevented; roughly 40 scans actually performed, at 84% uptake.

**Confidence interval** — the range of true values consistent with the data. Here the risk difference is −7.7 to −34.9 per 1,000, a 4.5-fold span, which is the honest statement of how well the size of the benefit is known.

**Exact (Clopper-Pearson) confidence interval** — an interval computed from the binomial distribution directly, used when events are rare and the usual approximations fail. Its key property for a reader: it is a function of the count and the group size alone, which is what makes Lesson 1's reconstruction possible.

**Fisher's exact test** — a test of whether two proportions differ, valid with very small counts. Used here to check that 3 versus 17 reproduces the reported p-value.

**p-value** — the probability of seeing a difference this large if the intervention did nothing. 0.0021 means about 1 in 480. It speaks to whether an effect exists, never to how big or how useful it is.

**Stratification / blocking** — randomisation refinements that force balance across subgroups or over time. This trial used neither, and said so.

**Masked (blinded)** — kept unaware of who is in which group. Here the allocation *sequence* was masked, but a woman obviously knows whether she had an MRI, which is why registry-based outcome ascertainment matters.

**BI-RADS** — the standard scale for reporting breast imaging, from 1 (normal) to 5 (highly suspicious), which determined follow-up in this trial.

**CAD (computer-aided detection)** — software that marks suspicious regions on an image. Two CAD models, one commercial and one academic, form one of the three AI components.

**Percentile cut-off** — a threshold defined by rank within a population, here the 92nd percentile. Note that it is relative: the 92nd percentile of Stockholm is not the 92nd percentile of anywhere else.

**Surrogate endpoint** — something measured as a stand-in for what you really care about. Earlier detection is a surrogate for living longer; the link is plausible and not automatic.

**Overdiagnosis** — finding a cancer that would never have caused harm, so that treating it does only damage. The permanent counterweight to any screening benefit, and not addressed in this abstract.

## 7. What You Can (and Can't) Say

**You can say:**

- A randomised controlled trial in Sweden used an AI tool to pick out the 7.6% of women with a **negative** mammogram at highest risk of a missed cancer, then randomly offered half of them a supplemental MRI.
- Among the 1,315 women who took part, cancers caught late occurred in 4.8 per 1,000 offered MRI versus 26.1 per 1,000 not offered it — an absolute reduction of 21.3 per 1,000 (95% CI 7.7 to 34.9), p=0.0021.
- In counts: **3 late-caught cancers versus 17** — 14 fewer, among 1,276 women analysed. About 47 women need to be invited to MRI to prevent one.
- This is the first study in this reading list where an AI tool **changed what happened to patients** and the change was tested by randomisation, rather than a model merely being shown to correlate with an outcome.
- The trial's primary endpoint matches what was registered on ClinicalTrials.gov before it began — the same three components, the same 27-month window — and the AI tool and its threshold were frozen in advance, with the flagged proportion drifting only 0.4 percentage points over two years.
- The analysis was conservative: women offered an MRI who did not have one stayed in the MRI group, and outcomes came from an independent national cancer registry.
- The authors state that intended use and calibration require prospective evaluation, and word their conclusion as a reduction in early detection failure rather than a mortality benefit.

**You can't say:**

- **"AI-guided MRI saves lives."** The endpoint counts cancers caught late. No mortality or morbidity outcome was registered or reported. Whether earlier detection translates into longer or better life is the open question of screening, and this trial did not address it.
- **"MRI cut late-stage breast cancer by 82%."** That relative figure is 3 divided by 17. Quote the absolute difference — 21.3 per 1,000 — and the interval, which allows anything from 7.7 to 34.9.
- **"This proves supplemental MRI should be added to screening programmes."** One centre, one scanner, one country, 20 events, 53% of the planned enrolment, no harms reported, and a threshold calibrated on a Stockholm population. The authors propose it for *consideration*, which is the right verb.
- **"The benefit applies to all women with dense breasts"** or to all women generally. Everyone enrolled had a negative mammogram and was flagged by this specific algorithm; women in hereditary-cancer surveillance, with implants, or with prior breast cancer were excluded. **This is not a high-genetic-risk population.**
- **"32% participation means the result is biased."** It does not. Randomisation makes the comparison sound regardless. What the 32% limits is *who the result applies to*, not whether it is real.
- **"The AI read the scans"** or found the cancers. The AI chose **who was eligible for randomisation** and nothing else; radiologists did all the interpreting, two per MRI with consensus on disagreement.
- **"MRI prevented 14 cancers."** It did not prevent any cancer. It changed *when* some were found, and removed others from the count by finding them at baseline.
- **Anything about harms, or about which part of the composite moved.** False positives, biopsies, recalls and the component breakdown are not in the abstract, though the registry shows all were collected.
- **Anything about the paper's methods beyond what the registry states.** I did not read the full text and could not; it is paywalled with all rights reserved.

**This is education, not medical advice.** If you have been told your mammogram is normal but you are worried — because of dense breasts, a family history, or a lump you can feel — that is a conversation to have with your doctor now. Supplemental MRI is already available outside trials in some settings for defined high-risk groups, and the criteria differ by country. The AI tool here is not a product you can ask for, and nothing in this trial changes current screening recommendations.

## 8. Bottom Line for Your Life

**For reading papers:** this entry teaches the most useful arithmetic habit in the whole list, and the single most important conceptual distinction.

The habit: **multiply the rate back by the denominator, always.** "21.3 fewer per 1,000" became "14 fewer cancers among 1,276 women," and the second version tells you the trial rests on 20 events while the first conceals it. And when a paper reports an exact confidence interval, you can usually recover the count it never printed — because an exact interval is a function of the count and group size alone. Two equations, two unknowns, integer constraint. Here it gave 3 and 17, confirmed by both intervals and the p-value.

The distinction: **randomisation buys internal validity, not generalisability.** It is the most powerful tool in clinical research and it answers exactly one question — *within this trial, did the intervention cause the difference?* Here the answer is a clean yes, and every confounding worry that has dominated this reading list simply does not arise. But 1,315 of 59,810 women screened is 2.2%, and 1,315 of 4,103 invited is 32%. The question is never just "was it randomised?" but **"randomised among whom?"**

Then the third habit: when a trial reports a composite, ask whether the components were registered in advance (here yes, verified exactly), whether they carry comparable clinical weight (here no — nodal spread and a 15mm line are not equivalent), and whether the breakdown is reported (here no). A composite can be entirely legitimate and still leave its most important question unanswered.

**For the subject itself:** something genuinely new happened here, and it is worth separating from the caveats.

For 93 entries this list has read papers that end with a number and a hope — a model discriminates well, therefore it *might* help someone. This paper went the next step. It used the model to decide who got an extra test, randomised the decision, and counted what happened to the women. That is the step almost no medical-AI work ever takes, and the field's credibility depends on more of it.

And the trial was run with real discipline. The endpoint was registered before enrolment and the published version matches it exactly. The algorithm and its cut-off were frozen in a public registry and held to within 0.4 percentage points over two years. The analysis kept non-compliers in the intervention arm, the harder choice. Outcomes came from a registry that did not know the allocation. After three weeks of reading papers where the headline number was the one most contaminated by the method, it is worth saying plainly: **this one did it the right way round.**

What it establishes is that AI-guided targeting of supplemental MRI reduces late-caught cancers among women who accept it, in one Swedish programme, on 20 events. What it does not establish is that anyone lives longer, what it costs in false alarms and unnecessary biopsies, which part of the composite moved, or whether a threshold calibrated in Stockholm means anything in another country. Those are the next trial's job — and the fact that there is a sensible next trial to describe is itself a mark of how much better this is than the usual.

A note on access, continuing yesterday's theme. The paper is paywalled, Elsevier, all rights reserved. The **trial registry is public domain** — and it is where I found the AI tool's architecture, how its thresholds were set, the prespecified endpoint definition, the enrolment target, the MRI protocol, the reading procedure, and the full exclusion criteria. Nearly everything in the Methods section I most needed, a public registry gave me for free. For any registered trial, **read the registry alongside the paper** — sometimes instead of it.

---

## Appendix: pre-registered questions, verification, landmark screen, and status on 2026-12-01

### The three questions written down before opening the registry

**Question 1.** *"Was the composite endpoint — interval cancer or invasive >15 mm or node-positive within 27 months — registered as the primary outcome before the trial began, or substituted later (368, 311)? Was 27 months the registered window?"*

**Answered, from the primary source, and it is the cleanest prespecification verification this list has performed.** NCT04832594's registered primary outcome is *"Significantly Delayed Breast Cancer Detection per 1000 women"*, time frame *"Until 27 months from study inclusion"*, described as a *"Composite end-point defined by either: 1. Interval Cancer, 2. Cancer with lymph node metastasis, 3. Cancer with invasive component larger than 15 mm."* The published endpoint has the **same three components, the same 27-month window, and the same per-1,000 metric.** No substitution, no addition, no shifted horizon. Registered start 2021-04-01 matches the paper's 1 April 2021; registered primary completion 2023-04-01 matches screening ending 7 April 2023.

The registry also supplied the clause explaining the modified-ITT population — cancers found at the initial mammography or MRI are excluded — **so that exclusion was prespecified, not post-hoc.** Entry 88 was the first registry check in this list; this is the second, and the match here is exact rather than merely consistent.

**Question 2.** *"How many actual events does this rest on? Turn the per-1000 rates back into counts (385, 386)."*

**Answered by reconstruction, and it is the entry's central finding: 3 events versus 17, 20 in total.** Method in Statistics Spotlight Lesson 1. Corroborated three ways: point estimates reproduce to the reported decimal (3/625 = 4.80; 17/651 = 26.11 per 1,000); both exact Clopper-Pearson intervals reproduce (1.0–13.9 and 15.3–41.4 per 1,000); and Fisher's exact gives p=0.00249 with uncorrected chi-square p=0.00218 against the reported p=0.0021. The 81.6% relative reduction is 3 divided by 17.

**Question 3.** *"1,315 of 4,103 invited agreed — 32%. What does that selection do to generalisability, and what exactly is the modified intention-to-treat population?"*

**Both answered.** Participation **32.05%**, so 68.0% of eligible flagged women declined; the randomised group is **2.20% of all 59,810 screened**. The mITT population is every randomised woman not diagnosed at baseline, keeping the 104 who were offered MRI and did not attend — the conservative choice, and prespecified per the registry. Reconstructed denominators 625 and 651 against 663 and 652 randomised, implying roughly 38 baseline diagnoses removed across both arms.

**A fourth finding I had not pre-registered**, and the best methodological fact in the trial: the registry fixes the AI Joint Score cut-off at the **92nd percentile** of examinations from 1–24 March 2021 and states the tool and settings will not change. Two years later the realised high-risk rate was **7.616%** against the 8% implied — **a drift of 0.384 percentage points.** A frozen threshold, declared publicly before any outcome existed, holding almost exactly. Techniques 390 and 398 satisfied in advance rather than in retrospect.

**A fifth, unflattering:** registered enrolment target **2,500**; achieved **1,315 = 52.6%**. Not mentioned in the abstract.

### Verification performed

All arithmetic checked with an independent script (`verify_screentrust.py`).

**Confirmed from the paper's own numbers:**

- 4,555 + 55,255 = **59,810** ✓ exactly
- High-risk share 4,555/59,810 = **7.616%** (paper: 7.6%) ✓; low-risk 92.384% (92.4%) ✓
- Eligible 4,103/59,810 = **6.86%** (paper: 6.9%) ✓
- 663 + 652 = **1,315** ✓ exactly
- MRI uptake 559/663 = **84.3%** (paper: 84%) ✓
- Risk difference 4.8 − 26.1 = **−21.3 per 1,000** ✓ exactly as reported

**Derived by me, not in the paper:**

- **Event counts: 3 (MRI) and 17 (no-MRI); 20 total** — reconstructed and triple-corroborated
- mITT denominators ≈ 625 and 651, implying ~38 baseline diagnoses excluded
- Participation **32.05%** of invited; **28.9%** of all flagged; randomised = **2.20%** of screened
- High-risk women excluded as recalled: 4,555 − 4,103 = **452 (9.9%)**
- Enrolment against registered target: 1,315/2,500 = **52.6%**
- Relative risk 0.184 → **81.6% relative reduction**
- **Number needed to invite ≈ 47**; MRIs actually performed per event prevented ≈ **40**
- CI spans: risk difference **4.5-fold** end to end; MRI-arm rate **13.9-fold**
- Frozen-threshold drift: 8.00% implied vs 7.616% realised = **0.384 percentage points**
- Events per composite component: at most **6.7** on average, so no component inference is possible

**Retrieved from the registry (public domain) and otherwise unavailable:** the three AI component models and their equal weighting; the (110 − age)/70 age factor and its stated purpose; the 92nd-percentile and median cut-offs and the March 2021 window they were set on; the declaration that tool and settings would not change; the GE Signa Premier 3T scanner and fixed protocol; double reading with consensus; BI-RADS-driven follow-up; the full inclusion and exclusion criteria; the registered enrolment target; and eleven registered secondary outcomes.

**Not retrievable:** the journal full text (no PMC copy; **"Copyright © 2026 Elsevier Ltd. All rights reserved, including those for text and data mining, AI training, and similar technologies"**, `is_open_access: false` — so none is coming, and per technique 406 this entry is **final, not provisional**); competing interests; ethics approval; the per-component breakdown of the composite; all harms data (false positives, recalls, biopsies, questionnaire results — the registry shows these were collected); baseline comparability of the arms; the count of MRI-detected baseline cancers; and the identity of the commercial CAD model. Registry `has_results: false`, so no posted results either.

Given Elsevier's text-and-data-mining reservation, direct quotation from the article was kept minimal and this entry is analysis and commentary rather than reproduction. Registry text is quoted freely as public-domain material.

### Landmark screen, 2026-11-24 → 12-01, and a displacement MADE

Four records. **43104024** — the *Nature* Author Correction assessed on 11-28, 11-29 and 11-30; changes no result. **42663420** — shelf item (R), today's scheduled pick. **43078740** — *Lancet Digital Health* systematic review of AI-literacy competency needs among health-care professionals (Herpertz J et al., Beth Israel Deaconess / Charité; 70 studies, 21 countries, 4,095 records screened, PRISMA 2020, OSF-preregistered); no PMC copy; a meta-level paper, noted as a possible future shelf candidate but not landmark.

**43112877 — ScreenTrustMRI, and it displaced the plan.** Published 2026-11-30 in *The Lancet*. **A randomised controlled trial of an AI-guided intervention with a clinical endpoint — the first in this list's history**, and the top of the evidence hierarchy. It is registered, so prespecification was checkable against a primary source; and the registry record proved to carry most of the methodological detail the paywalled paper withholds. **This is the seventh displacement considered in eight days and the first one actually made.**

**Shelf item (R) was NOT decoded and stays on the shelf, unticked.** Its three pre-registered questions from yesterday remain valid and it goes next.

### Status

**Queue:** entry 94 is the list's **first randomised controlled trial**, and its second verified prespecification check.

**Shelf: two spares, both abstract-only, and both now CONFIRMED closed by licence check (406).**

- **(R) goes next** — ATTR-CM AI-ECG, PMID 42663420, *JAMA* 2026;336(20):1825–1836. Checked today: *"Copyright 2026 American Medical Association. All rights reserved, including those for text and data mining, AI training, and similar technologies,"* `is_open_access: false`. **So its abstract-plus-Key-Points is final, and no PMC body is coming.** Its three questions stand from yesterday: where the prespecified threshold came from and whether it held across all eight cohorts; at what prevalence the PPV of 0.24 was computed and the prevalence and case counts in each screening cohort; and whether splits were at patient level given 28,174 ECGs from 11,291 patients with 293 cases. **Today sharpens the first of these considerably** — ScreenTrustMRI froze its threshold in a public registry before enrolment and drifted 0.384 points in two years, which is the standard against which (R)'s "prespecified threshold" should now be read.
- **(Q)** LLM-in-clinical-neurology scoping review, PMID 43056665. Checked today: no PMC copy, not open access, copyright metadata unavailable. **Also final as abstract-only.**

**A structural problem to fix, and it is now explicit.** Three of the last four decodes have been abstract-only, and **both remaining shelf items are confirmed closed**. The licence check from 406 has turned out to be a shelving criterion, not just a deferral criterion. **The next restock must filter for PubMed Central open access up front** (a `pubmed pmc[sb]` date-window search, which has worked six-for-six before), and candidates should be licence-checked at the moment they are shelved rather than after days of waiting. A restock is due **next run**, alongside decoding (R).

**Standing watch item:** PM Heart trial results (protocol PMID 42893738), quarterly. **Now joined by:** ScreenTrustMRI's own follow-on — the registry lists completion 2025-07-01 with eleven secondary outcomes and `has_results: false`, so harms data, the component breakdown and the baseline-detection count may appear in a later report. Worth a quarterly re-check of NCT04832594.

**Standing offers, not yet taken up:** upgrade the abstract-only entries (Gulshan #2, Ardila #8, McKinney #10, Gabet #93, and now Salim #94) if PDFs are supplied — **entry 94 would gain most from the harms data and the component breakdown**; retrofit summary #1 (Vishwanath) with a Statistics Spotlight; upgrade entries 68, 76 and 82 if PMC bodies appear.

**Techniques added today: 407–412.** The queue now holds 412 numbered techniques.

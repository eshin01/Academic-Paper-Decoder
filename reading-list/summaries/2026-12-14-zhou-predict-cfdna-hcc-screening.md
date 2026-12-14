# A blood test for liver cancer that caught all four cases — and raised 97 false alarms doing it

**Entry 107 — decoded 2026-12-14**

Zhou L, Yuan J, Wu W, Ma M, Liu F, Wei Z, Liu S, Zhang Q, Li Y, Li J, Lu W, Liang L, Zhu L, Zhang X, Gu Y, Xu J, Chen S, Su C, Yuan S, Wang D, Quan X, Fang H, Ji L, Zhang C, Wang F, Gao X, Sun J, Si S, Su B, Li P, Xia X, Wang J, Wang C, Guan Y, Dai P, Wang Y, Zou L, Fang H, Yi X, Li Y, Zeng Q, Zhou W.
"Machine-learning-enabled early detection of hepatocellular carcinoma utilizing cell-free DNA mutation and fragmentation features: A prospective study."
*Journal of Advanced Research* 2026 Nov 28.

42 authors. Xiangya Hospital Central South University; Shenzhen University Medical School; Shenzhen People's Hospital; Eastern Hepatobiliary Surgery Hospital, Naval Medical University; Chinese PLA General Hospital; Nanjing Medical University; Henan Provincial Hospital; Fujian Provincial Hospital; Qingdao University; Zhuhai People's Hospital; and others — **together with Geneplus-Beijing and Geneplus-Shenzhen, the company whose assay is being evaluated.**

**Verified source links**

- DOI: https://doi.org/10.1016/j.jare.2026.11.039
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43110128/
- Trial registry (read as a primary source, **before** the results): https://clinicaltrials.gov/study/NCT04405557
- Journal full text: **not available.** No PubMed Central copy exists. The copyright statement reads "Copyright © 2026. Published by Elsevier B.V."

**Basis of this analysis: the structured abstract only, PLUS the complete trial registry record.** This decode is **final** — there is no future date on which a free full text is expected. The registry, however, is public domain and supplied a great deal, including the single most important finding in this entry.

**Link verification basis:** the DOI and PMID were confirmed against the live PubMed record today, and the registry record was retrieved directly from ClinicalTrials.gov and compared with the paper. Publisher and resolver hosts are DNS-blocked here, so live-record verification is the basis for the DOI, as the standing rule permits.

**Method note.** Per the practice established on 2026-12-10, the registry was retrieved **before** reading the results closely and before drafting any criticism. On the two previous occasions this defused a prepared criticism. **This time it produced one that could not have been found in the paper at all.**

## 1. The Gist

Liver cancer kills most people who get it, largely because it is found late. A blood test that spotted it early would be worth a great deal, and this team built one: a machine-learning model reading two kinds of signal from cell-free DNA — the fragments of DNA that float in everyone's blood — and trained it on 364 people, where it correctly identified 88% of cancers and correctly cleared 96% of non-cancers.

Then they did the thing most such studies never do: they put it into real health-checkup packages at 24 institutions and tried it on 720 people who were not known to have cancer.

**It found all four cancers that turned up. It also flagged 97 people who did not have cancer.** The authors report this plainly, including the resulting figure that only about 1 in 25 alarms was a real cancer, and they say in their own abstract that this is "an initial screening or risk-stratification tool... rather than a standalone diagnostic test." That honesty is the best thing about the paper and is rarer than it should be.

And then there is what the registry says, which the paper does not. **The registered study was a screening study for six different cancers. This paper reports one of them.**

## 2. Study Snapshot

- **Study type:** Two studies reported together. First, a **retrospective case-control** model-building study — cancers and non-cancers assembled separately, which is the weakest design for estimating how a test will behave in practice. Second, a **prospective feasibility deployment** in a real screening setting, which is much the stronger design and is where the four cases come from.
- **Where it sits on the evidence ladder:** The retrospective half sits low — case-control sampling sets the prevalence by design and tells you nothing about predictive value. The prospective half sits considerably higher in design and very low in size: it rests on **four cancers.**
- **n (retrospective):** **364 participants, 371 plasma samples.** From the published percentages and intervals I recovered the underlying counts: **164 cancers and 207 non-cancers** — so **145 cancers detected, 19 missed, 198 non-cancers correctly cleared, 9 falsely flagged.**
- **n (prospective):** **720 participants, 732 plasma samples, 24 institutions.** Recovered counts: **4 true cancers, 97 false alarms, 631 correctly cleared, 0 missed.**
- **The prevalence gap, which is the heart of this entry:** cancer made up **44.2%** of the retrospective samples and **0.55%** of the prospective ones — **an 81-fold difference.**
- **Main outcomes:** sensitivity, specificity and positive predictive value — all three of which the registry lists as the registered primary outcome, so reporting them fulfils the registration.
- **Results:** retrospective sensitivity **88.41% (95% CI 82.5–92.9)** and specificity **95.65% (91.9–98.0)**; prospective sensitivity **100%**, specificity **86.7%**, and positive predictive value **3.96%** (**7.41%** within the declared liver-cancer high-risk subgroup).
- **Registration:** **NCT04405557**, sponsored by **Geneplus-Beijing Co. Ltd.** — the assay company — with the Chinese PLA General Hospital as collaborator. **No results are posted to the registry.**
- **Funding and conflicts of interest:** **Not reported in the material available.** No statement appears in the retrieved record. What is visible: **18 of the 42 authors (42.9%) are affiliated with Geneplus**, a Geneplus employee is among the corresponding authors, and the company is the registered sponsor.

## 3. How Strong Is This Evidence? (Grade 3 out of 5, at the lower end — unusually honest reporting of a very small prospective result)

**Grade: 3/5 — moderate.**

Two halves with two different grades, and they should be stated separately.

**The retrospective model-building half is competent work, around a 4.** 371 samples with a reasonable case mix, sensitivity and specificity both reported with confidence intervals, and — as I was able to confirm — those intervals are exact Clopper-Pearson rather than the sloppier normal approximation, which I established by reproducing all four published bounds to within 0.04 percentage points in total. The underlying counts are fully recoverable. That is a solidly reported diagnostic-accuracy study.

**The prospective half rests on four cancers, and is around a 2.** Everything that makes it valuable — that it was done at all, in a real screening setting, at 24 sites — is undercut by the number of events. **"100% sensitivity" here means "4 out of 4," and the exact 95% confidence interval on 4 out of 4 runs from 39.8% to 100%.** The data are compatible with a test that misses six cancers in ten. If the true sensitivity were 50%, catching all four would happen 6.2% of the time — unlikely but hardly extraordinary.

**What lifts the overall grade to a 3 rather than lower is genuine and worth naming.** The authors computed and published the positive predictive value at the real screening prevalence — **3.96%, about 1 real cancer per 25 alarms** — when they could instead have led with the 7.41% subgroup figure, or omitted predictive value entirely as the great majority of such papers do. They state in the abstract that the tool is not a standalone diagnostic test and that definitive validation is still needed. **Entry 101 was marked down precisely for never computing this number; this paper computes it and prints the unflattering version.**

**What holds it down, beyond the four cases:** the registry shows the study was designed to screen for **six cancers** and this paper reports **one**, which a reader of the paper alone cannot know; the registered secondary outcome — the lead time between a positive test and diagnosis, arguably the most important question for a screening test — **is not reported**; the two cohorts differ 81-fold in prevalence; the specificity fell nearly nine points between them, tripling the false-alarm rate; **nothing is said about what stage the four cancers were**, which is the entire point of early detection; and the company that makes the assay is the study's sponsor.

**A 3 here means: believe the retrospective accuracy figures, treat the prospective result as a feasibility demonstration rather than a performance estimate, and read "100% sensitivity" as "4 of 4, interval 40% to 100%."**

## 4. The Editor's Concerns

- **The registered study covers six cancers; this paper reports one.** NCT04405557's registered primary outcome is to evaluate sensitivity, specificity and predictive value "including the following six types of cancer: hepatocellular carcinoma, pancreatic cancer, ovarian cancer, breast cancer, colorectal cancer and gastric cancer," and its summary describes screening for "pan-carcinoma." **The paper is transparent that it is about liver cancer — the title says so — but gives no indication that it is one arm of a six-cancer study.** A reader therefore cannot tell whether five other cancers' results are forthcoming, or whether liver cancer was written up because it performed best. **That question cannot be answered from here, and it cannot even be asked without the registry.**
- **The registered secondary outcome is not reported.** The registry specifies "window period from ctDNA positive to cancer diagnosis" — the lead time. **For a screening test, lead time is close to the whole point**: catching a cancer earlier than it would otherwise have been found is the benefit being claimed. It does not appear in the abstract.
- **"100% sensitivity" rests on four cases and carries no interval.** The exact 95% interval on 4 of 4 is **39.8% to 100%**; the closed form for that lower bound is simply 0.05 to the power of one quarter. The abstract reports the point estimate alone. **This is the same pattern flagged in entry 97, where a model's "100% sensitivity" named an operating point rather than an achievement — except that this one is built on four observations.**
- **1 in 25 alarms was a real cancer, and 13.8% of everyone screened got one.** From the recovered counts: 101 positives among 732 samples, 4 of them real. **Per 1,000 people screened, that is about 138 alarms and 5.5 cancers.** Each of the other 132.5 is a person sent for liver imaging they did not need. The authors report the 3.96% figure, to their credit; they do not convert it into people.
- **The two cohorts are not the same kind of population, and the gap is 81-fold.** Cancer was 44.2% of the retrospective samples and 0.55% of the prospective ones. **Case-control sampling fixes prevalence by design, so the retrospective sensitivity and specificity cannot be read as predictions of screening behaviour** — and indeed specificity fell from 95.65% to 86.7%, which **tripled the false-positive rate** from 4.35% to 13.3%.
- **The prospective population may not be the registered population.** The registry restricts eligibility to people aged 45 or over meeting at least one of 14 specific high-risk criteria — raised AFP, hepatitis B or C with liver damage, liver nodules, compensated cirrhosis, and so on. The paper describes "integrating PREDICT into health checkup packages" at 24 institutions, with a "liver cancer high-risk group" as a *subgroup*. **A 0.55% cancer rate is consistent with general health-checkup attendees and not with the registry's enriched criteria**, so the prospective cohort looks like a different population from the registered one. This cannot be resolved from the abstract.
- **No staging information on the four cancers.** A screening test exists to find early disease. **If the four detected cancers were advanced, the test found nothing worth finding**, and nothing in the abstract says which they were.
- **No comparator.** Current practice for liver-cancer surveillance in high-risk patients is ultrasound plus alpha-fetoprotein, which is cheap and widely available. **The value of a cfDNA assay is its improvement over that, and no comparison is reported** — the abstract gives the assay's standalone numbers only. This is the comparator question from entries 104 and 106 in its third consecutive form: there the comparator was assumed too good, then measured and mediocre; **here there is no comparator at all.**
- **The company that makes the assay sponsors the study.** The registry lists **Geneplus-Beijing Co. Ltd.** as sponsor, 18 of 42 authors (42.9%) are Geneplus-affiliated, and a Geneplus employee is among the corresponding authors. **This is disclosed in the affiliations and visible in the registry, which is the right way round** — and it is a reason to weigh the favourable framings more carefully than the unfavourable ones. The notable thing here is that the most unfavourable number in the paper, the 3.96%, was published anyway.
- **Registry and paper disagree on scale.** The registry's enrolment field says **757**; the paper reports 720 prospective participants plus 364 retrospective. The registry's own description says **"2000 patients... were recruited,"** contradicting its own enrolment field. The registry lists **8 sites**; the paper says **24 institutions.** None of these is necessarily an error — registries go stale, and the prospective checkup deployment may have used sites added later — but together they mean the registry cannot corroborate the paper's scale.
- **No results posted to the registry**, five years after the study started and four years after its recorded primary completion date, with the record still showing "active, not recruiting."
- **The 7.41% subgroup figure has no denominator.** It is arithmetically consistent with 4 cases among 54 positives or 2 among 27 — both give 7.407% — and the abstract does not say which. **A subgroup predictive value quoted without its counts cannot be checked**, and the subgroup is the more favourable of the two numbers given.
- **Samples exceed participants in both cohorts** (371 from 364, and 732 from 720), so some people contributed more than one sample. **The abstract reports accuracy on samples, not people**, and repeat samples from the same person are not independent observations — which would make the intervals slightly too narrow.
- **No funding or competing-interests statement** in the available record.

**What this study did well**

- **It computed and published the positive predictive value at real screening prevalence.** This is the single most important number for judging a screening test and the one most often omitted. **Entry 101 was marked down for never computing it; this paper prints it, and prints the unflattering 3.96% alongside the kinder 7.41%.**
- **It actually ran a prospective deployment.** Embedding the assay into real health-checkup packages at 24 institutions is a serious operational undertaking, and most diagnostic-AI papers never leave the retrospective dataset.
- **The conclusion is correctly sized.** "An initial screening or risk-stratification tool for individuals at high risk of HCC **rather than a standalone diagnostic test**, which warrants further definitive validation in larger prospective cohorts" is an accurate description of what four cases can support.
- **It registered the study**, and the registration is retrievable, informative, and specifies predictive value as a primary outcome — so the paper is delivering what it promised on that point.
- **Confidence intervals are given on the retrospective estimates, and they are the exact kind.** I reproduced all four published bounds to within 0.04 percentage points in total using Clopper-Pearson, which is the conservative choice; the normal-approximation and Wilson intervals do not match as well.
- **The underlying counts are fully recoverable** from the published percentages and intervals — a property of honest, precisely-reported figures, and the reason most of this entry's arithmetic was possible.
- **It names its own limitations in the abstract**: interpretability and generalisability are flagged in the introduction as the problems to be solved, and the conclusion concedes that definitive validation has not happened.
- **Company involvement is disclosed in the affiliations** and corroborated independently by the registry.

## 5. Statistics Spotlight

### Concept 1: What "100% sensitivity" means when it rests on four cases

**What sensitivity is.** Of the people who truly have the disease, the fraction the test finds. A sensitivity of 100% means the test missed nobody — **among the people it was tested on.**

**How this paper applied it.** In the prospective cohort, **four people turned out to have liver cancer, and the test had flagged all four.** Four out of four is 100%.

**Why the number of cases is everything here.** A proportion estimated from four observations is barely an estimate. The standard way to express this is a confidence interval, and for 4 out of 4 the exact (Clopper-Pearson) 95% interval runs from **39.8% to 100%.** The lower bound has a neat closed form: it is 0.05 raised to the power of one quarter, which is 0.473 — and the more conservative two-sided version gives 39.8%. **Either way, the data are compatible with a test that misses more than half the cancers it is shown.**

**The intuition, with the arithmetic that makes it vivid.** Ask: if the test's true sensitivity were only 50%, how often would it catch all four by luck? That is 0.5 × 0.5 × 0.5 × 0.5 = **6.2%** — about one time in sixteen. Unlikely, but nowhere near impossible. At a true sensitivity of 70% the chance of a clean sweep is **24%**; at 80% it is **41%.** **So "caught 4 of 4" is entirely consistent with a mediocre test having a good day.**

**An everyday analogy.** A new smoke alarm is installed in four houses, and in all four it goes off when there is a fire. You would not conclude it detects every fire. You would say: four houses is not many houses. **The claim "100%" carries no information about reliability until you know how many chances the test had to fail.**

**And the flip side, which matters here: a perfect score on a small sample is the easiest result to achieve.** The fewer the cases, the likelier a clean sweep. **So a reported 100% should prompt the question "out of how many?" before any other question** — and when the answer is a single-digit number, treat it as a feasibility signal and not a performance estimate.

**Watch out.** Three habits. **First, for any proportion, find the denominator before reading the percentage** — 100% of 4 and 100% of 400 are not comparable claims. **Second, if no confidence interval is given, compute one**; for small denominators the exact interval is wide enough to change the interpretation entirely. **Third, be especially suspicious of 100% and 0%**, because they sit at the boundary where simple interval formulas break down and where the gap between the point estimate and the plausible range is largest.

### Concept 2: Predictive value depends on prevalence — and these two cohorts differ 81-fold

**What the distinction is.** Sensitivity and specificity are properties of the test: they describe how it behaves among people who do, and do not, have the disease. **Positive predictive value — the chance that a positive result is real — depends on how common the disease is in the people being tested.** Change the population and the same unchanged test yields a completely different predictive value.

**How this paper applied it, and the gap is unusually large.** From the recovered counts:

- **Retrospective cohort: 164 cancers among 371 samples — a 44.2% cancer rate.**
- **Prospective cohort: 4 cancers among 732 samples — a 0.55% cancer rate.**
- **That is an 81-fold difference in prevalence.**

Case-control sampling is why. In the retrospective study, cancers and non-cancers were assembled separately and in roughly similar numbers — **the 44.2% is a design decision, not a fact about any population.** The prospective 0.55% is what a screening clinic actually looks like.

**Now watch what happens to the arithmetic.** Per 1,000 people screened at the prospective operating point:

- about **5.5** have liver cancer, and the test flags all of them
- about **994.5** do not, and the test falsely flags **13.3%** of them — roughly **132** people
- total alarms: about **138**, of which about **5.5** are real
- **positive predictive value: about 4% — one real cancer per 25 alarms**

And crucially, **138 of every 1,000 people screened — 13.8% — receive an alarm**, each of whom needs liver imaging to sort out.

**A second, compounding problem: specificity did not hold either.** It fell from **95.65%** retrospectively to **86.7%** prospectively — a drop of about nine points, which **tripled the false-positive rate** from 4.35% to 13.3%. **So the predictive value collapsed for two reasons at once: the prevalence fell 81-fold, and the test's own specificity worsened threefold in false alarms.**

**The intuition.** False alarms come from the healthy group, and in screening the healthy group is enormous. **A 13.3% false-alarm rate applied to 994 healthy people produces 132 alarms; a 100% catch rate applied to 5.5 sick people produces 5.5.** The false alarms outnumber the real ones roughly 24 to 1, purely because of group sizes. **This is why specificity matters far more than sensitivity when screening a mostly-healthy population** — and why "100% sensitivity" is the wrong number to be reassured by.

**Watch out.** **A test validated on a case-control sample has never been tested at the prevalence it will meet.** Whenever accuracy figures come from a study where cases are a large fraction of the sample, the predictive value in practice will be far worse. Ask for the prevalence in the test population, and recompute. **This is the third entry in a fortnight where that recomputation was the decisive step** — and the difference here is that the authors did it themselves and published the answer.

### Concept 3: Recovering counts from percentages — and when the recovery is ambiguous, the interval decides

**What it is.** Published percentages are counts in disguise, and with the denominator you can usually recover them exactly. **Sometimes you cannot: several different count-pairs produce the same percentages, and then you need a second constraint.**

**How this paper applied it, and where it got interesting.** The retrospective results are sensitivity 88.41% and specificity 95.65% on 371 samples. Searching every possible split of 371 into cases and controls gives **three** exact solutions:

- **164 cases / 207 controls** (145 detected, 198 cleared)
- **233 cases / 138 controls** (206 detected, 132 cleared)
- **302 cases / 69 controls** (267 detected, 66 cleared)

All three reproduce 88.41% and 95.65% precisely. **The percentages alone cannot distinguish them** — which is a correction to the assumption that a count recovery is always unique.

**The second constraint is the confidence interval, because its width depends on the sample size.** A proportion estimated from 69 observations has a much wider interval than one from 207. The published intervals are 82.5–92.9 for sensitivity and 91.9–98.0 for specificity. Computing exact intervals for each candidate and comparing all four bounds:

- **164/207: total disagreement with the published bounds of 0.04 percentage points**
- 233/138: off by 3.3 points
- 302/69: off by 8.0 points

**The first candidate reproduces every published bound essentially exactly, and the others do not.** So the cohort was **164 cancers and 207 non-cancers — meaning 19 cancers were missed and 9 healthy people falsely flagged.**

**A bonus the method hands you: it identifies the interval method too.** The Clopper-Pearson (exact) intervals match to 0.04 points; the Wilson intervals are off by 0.91. **So the authors used exact intervals, which are the conservative choice — a small but real credit that is nowhere stated in the abstract and is recoverable only by this comparison.**

**The theory.** A reported proportion constrains the ratio of two numbers; a reported interval constrains their absolute size. **Together they usually pin down both.** This works because interval width scales roughly with one over the square root of the sample size, so halving the denominator widens the interval by about 40% — a difference far larger than rounding noise.

**Watch out.** **Do not assume a count recovery is unique just because one solution fits.** Enumerate all candidates on the stated denominator; if several survive, use the interval bounds to discriminate, and if they still do not separate, say the recovery is ambiguous rather than picking the convenient one. And note the limitation here: **the recovery is in samples, not people** — 371 samples came from 364 participants, so a few individuals contributed twice, which the sample-level arithmetic cannot see.

## 6. Jargon Translator

- **Hepatocellular carcinoma (HCC)** — the commonest form of primary liver cancer. Usually arises in livers already damaged by hepatitis or cirrhosis, which is why there is a defined high-risk group to screen.
- **Cell-free DNA (cfDNA)** — short fragments of DNA circulating in everyone's blood, released as cells die. Tumours shed their own, so cfDNA can carry traces of a cancer.
- **ctDNA (circulating tumour DNA)** — the tumour-derived portion of cfDNA. The registry's term for what is being measured.
- **Liquid biopsy** — the general idea of detecting cancer from a blood sample instead of a tissue sample.
- **Single-nucleotide variant (SNV)** — a change at one letter of the DNA sequence. One of the two signals this model reads.
- **Fragmentation features** — the pattern of lengths and cut-points of cfDNA fragments, which differs between tumour and normal DNA. The model's second signal; combining the two is the paper's methodological claim.
- **Sensitivity** — of people who truly have the disease, the share the test finds. See Spotlight 1.
- **Specificity** — of people who truly do not, the share the test correctly clears. Its complement is the false-alarm rate.
- **Positive predictive value (PPV)** — of the people the test flags, the share who really have the disease. **Depends on prevalence.** See Spotlight 2.
- **Prevalence** — how common the disease is in the group being tested. 44.2% retrospectively here and 0.55% prospectively.
- **Case-control design** — assembling a group with the disease and a group without, separately. Efficient for measuring sensitivity and specificity; **incapable of telling you predictive value**, because prevalence is fixed by the researcher.
- **Prospective study** — enrolling people before knowing their outcome, then following them. Much stronger for a screening question, and what the second half of this paper did.
- **Confidence interval** — the range of true values the data cannot rule out.
- **Clopper-Pearson (exact) interval** — a conservative way to compute an interval for a proportion, which works correctly even at 0% and 100% where simpler formulas fail. Identified here by matching the published bounds.
- **Alpha-fetoprotein (AFP)** — a blood marker used in current liver-cancer surveillance, alongside ultrasound. The registry uses a raised AFP as one of its high-risk entry criteria. **It is also the comparator this paper does not report against.**
- **Lead time** — how much earlier a screening test finds a cancer than it would otherwise have been found. **Registered as a secondary outcome here and not reported.**
- **Health checkup package** — a bundled set of screening tests offered to apparently well people, common in parts of Asia. The route by which the assay was deployed prospectively.
- **Sponsor (of a registered study)** — the organisation formally responsible for it. Here, the company that makes the assay.

## 7. What You Can (and Can't) Say

**Fair to say**

- "A blood test combining DNA mutation and fragment-pattern signals detected 88% of liver cancers and correctly cleared 96% of non-cancers in a retrospective study of 371 samples."
- "When deployed prospectively in health checkups at 24 institutions, it flagged all four liver cancers that were found — **and also flagged 97 people who did not have cancer.**"
- "**About 1 in 25 alarms was a real cancer**, and about 14% of everyone screened received an alarm."
- "The authors report that predictive value themselves and describe the tool as an initial screening or risk-stratification aid **rather than a standalone diagnostic test.**"
- "The registered study was designed to screen for six cancers; this publication reports the liver-cancer results."
- "The study was sponsored by the company that makes the assay, and 18 of its 42 authors are company-affiliated."

**Not fair to say**

- "The test is 100% sensitive for liver cancer." It caught **4 of 4**. The exact 95% interval runs from **39.8% to 100%** — compatible with missing most cancers.
- "The test is 88% sensitive in screening." That figure comes from a **case-control** sample that was 44% cancer. The screening population was 0.55% cancer, and specificity fell nine points between the two.
- "A positive result means you probably have liver cancer." **About 96% of positives were false alarms.**
- "It detects liver cancer early." **No staging information is reported** for the four cases, and early detection is the claim that would need it.
- "It outperforms current surveillance." **No comparison with ultrasound plus AFP is reported** — the standard it would have to beat.
- "This validates cfDNA screening for six cancers." The registered study covers six; **this paper reports one**, and the others are unreported.
- "The study shows how much earlier cancers were caught." **Lead time is a registered secondary outcome and is not reported.**
- "720 people prove it works." Four cancers among 720 people is a feasibility demonstration, not a performance estimate.

## 8. Bottom Line for Your Life

If you are in a group at high risk of liver cancer — chronic hepatitis B or C, or cirrhosis — keep up the surveillance your doctor has arranged, which will be ultrasound and a blood marker. **This test is not a replacement, and the authors say so.** If a blood test like this is ever offered to you in a checkup package, the number to ask about is not its sensitivity but its predictive value in people like you: here, about **1 real cancer per 25 alarms**, with each false alarm meaning scans and some weeks of worry.

The lesson worth keeping is Spotlight 1, and it generalises far beyond cancer screening. **When you see a perfect score, ask "out of how many?" before anything else.** Four out of four looks like certainty and is compatible with a test that misses six cancers in ten. **A perfect score on a small sample is the easiest result in statistics to obtain, and the least informative one to receive.**

What would make this convincing: a prospective study with enough cancers to estimate sensitivity rather than merely observe it, stage information on every cancer detected, the lead time the registry already promised, a head-to-head against ultrasound plus AFP, and the results for the other five cancers the study was registered to examine. **This is education, not medical advice.**

## Appendix: restock, registry-first audit, pre-registered questions, landmark screen, and status on 2026-12-14

### The restock, performed first as planned

The plan set on 2026-12-13 made the restock **blocking and the first action of this run**, because the shelf would fall to one spare after today's decode. **It was performed first, and three items were shelved**, taking the shelf back to five. All three were licence-checked at the moment of shelving by reading the copyright statement and checking for a PMC body rather than trusting the open-access flag.

- **(AB) PMID 43147260** — "Diagnostic performance of artificial intelligence on mammography for breast disease interpretation: a clinical trial study," *European Radiology*. **Closed** ("under exclusive licence to European Society of Radiology," no PMC copy), but the abstract carries confidence intervals on everything. **A fully crossed, multi-reader multi-case reader study: 378 cases from three institutions, 10 radiologists, reading order counterbalanced.** Localisation-ROC AUC improved from 0.8423 (0.7988–0.8858) to 0.8943 (0.8601–0.9285), sensitivity from 77.75% to 88.13%, reading time from 71.4 to 61.8 seconds. **This is the paper entry 98 needed and entry 106 half-answered — and it carries a tension worth decoding: standalone AI scored LOWER than unaided radiologists (0.8249 versus 0.8423) while AI assistance raised them to 0.8943, which is the assistance-versus-replacement distinction quantified.** Also a 0.50% specificity "improvement" at p = 0.0007, which is a significance-versus-magnitude teaching case; a vendor employee among the authors; and a **title/method mismatch** — "a clinical trial study" in the title against "a retrospective, fully crossed, multi-reader, multi-case study" in the methods. **Goes next.**
- **(AC) PMID 43164905** — "Machine learning for drug-related problem risk stratification: an implementation-oriented evaluation," *International Journal of Clinical Pharmacy*. **PMC13855593, full text.** Compares a multilayer perceptron against the validated mediPORT logistic-regression models on 835 patients (668 train / 167 test). Conclusion: **ML "showed discrimination comparable to logistic regression"** — i.e. no added value from the complex model. **The two-variable model (accuracy 0.81, AUC 0.88) slightly beat the five-variable one (0.80, 0.86), which is worth interrogating.** This list has never decoded the ML-versus-simple-model question directly, and a paper whose honest finding is "the simpler model was just as good" is a useful corrective.
- **(AD) PMID 43129713** — "Large Language Model-Generated Exercise Prescriptions and Training Plans: A Systematic Review of Content Evaluation and Implementation Evidence," *Journal of Sports Science and Medicine*. **PMC13826523, full text.** PRISMA 2020, **PROSPERO-registered (CRD420261306360)**, 9,828 records screened to 52 reports, appraised with a METRICS-informed framework plus the Mixed Methods Appraisal Tool. Concludes that current evidence "does not support replacing qualified coaches, exercise professionals, or healthcare professionals." Pairs with entries 99 and 104. **Note for that decode: PROSPERO is unreachable from this environment (established 2026-12-04), so per technique 422 do not plan a registry comparison.**

**Declined and recorded so they are not re-assessed:** **PMID 43150399** (AI teleophthalmology for glaucoma screening) and **PMID 43136142** (a methodological framework for applying AI to health problems) — **both declined by GENRE as narrative reviews or framework pieces with no search strategy, no inclusion criteria and no appraisal, hence nothing to verify**, consistent with the Viewpoint declined on 2026-12-08. **PMID 43120221** (LLM-guided evaluation of clinical pharmacology, a proof of concept on a single trial protocol) — declined as too small a design to decode when better candidates were available.

### Registry-first audit (NCT04405557) — and this time it produced the criticism

Per the practice set on 2026-12-10, the registry was retrieved **before** reading the results closely. On 12-10 and 12-12 it defused a prepared criticism; **today it produced one that could not have been found in the paper at all.**

- **The registered study is a SIX-CANCER screening study** — "hepatocellular carcinoma, pancreatic cancer, ovarian cancer, breast cancer, colorectal cancer and gastric cancer," with the summary describing "pan-carcinoma" screening. **The paper reports hepatocellular carcinoma only, and gives no indication that it is one arm of a larger registered study.** Whether the other five are forthcoming or unreported cannot be determined from here.
- **The registered secondary outcome — "window period from ctDNA positive to cancer diagnosis," i.e. lead time — is not reported.** For a screening test this is close to the central question.
- **Credit where due: predictive value is a registered primary outcome** ("to evaluate the sensitivity, specificity and positive predictive value"), so the paper reporting PPV is delivering what it registered. That is the opposite of the usual registry finding.
- **The sponsor is Geneplus-Beijing Co. Ltd.**, the assay company, with the Chinese PLA General Hospital as collaborator — a stronger statement of commercial involvement than the author affiliations alone convey.
- **Scale does not corroborate:** registry enrolment field 757 against the paper's 720 prospective plus 364 retrospective; registry lists 8 sites against the paper's 24 institutions; **and the registry's own description says "2000 patients... were recruited," contradicting its enrolment field of 757.**
- **Eligibility does not corroborate either:** the registry restricts entry to people aged 45+ meeting at least one of 14 high-risk criteria, while the paper describes integration into general health-checkup packages with a high-risk subgroup. **A 0.55% cancer rate fits checkup attendees, not the registry's enriched criteria.**
- **No results posted**, five years after the start date and four after the recorded primary completion, with status still "active, not recruiting."

### The five questions written down before reading

**(1) "100% sensitivity on FOUR cases is 423 in its starkest form — compute the interval and ask what the lower bound permits."** **Answered: the exact 95% interval on 4/4 runs from 39.8% to 100%**, with the one-sided closed form 0.05^(1/4) = 47.3%. **The data are compatible with a true sensitivity below 50%**, and if the truth were 50% a clean sweep of four would occur 6.2% of the time.

**(2) "Convert the 3.96% PPV into absolute numbers per 1,000 screened and reconcile it against 86.7% specificity to recover the implied prevalence."** **Answered and fully reconciled.** 4 true positives at a PPV of 3.96% implies **101 positives**, hence **97 false alarms**; with 728 controls that gives **631 true negatives and a specificity of 86.68%**, matching the published 86.7%. Prevalence is **4/732 = 0.546%**, and feeding sensitivity, specificity and that prevalence back through the predictive-value formula returns **3.9604%** — the published figure exactly. **Per 1,000 screened: about 138 alarms, 5.5 real cancers, 1 real per 25 alarms, and 13.8% of everyone screened flagged.**

**(3) "Were the four prospective cases EARLY-stage — the whole point of a screening test?"** **Unanswerable: no staging information appears in the abstract.** Recorded as not reported rather than as absent, and named in the summary as the gap that matters most for an early-detection claim.

**(4) "Per 468, find the COMPARATOR's absolute level — what does ultrasound plus AFP achieve in these cohorts?"** **Answered negatively, and it completes a three-entry sequence. There is no comparator at all.** Entry 104's study assumed its comparator was perfect; entry 106's was real and mediocre; **this one reports none, so the assay's standalone numbers are all a reader gets, and the improvement over current surveillance — which is the actual decision — is unaddressed.**

**(5) "Per 469, the study reports samples against participants (371 from 364, 732 from 720) — does the analysis treat samples or PEOPLE as the unit?"** **Answered: samples.** All recovered counts are sample-level, so a few people contributed twice. **Repeat samples from one person are not independent, which makes the intervals slightly too narrow** — though with 7 and 12 extra samples respectively the effect is small, unlike entry 106's design effect of 33.

### What I did not anticipate

**That the count recovery would be ambiguous, and that the confidence interval would resolve it.** Searching all splits of 371 gave **three** exact solutions for 88.41% and 95.65% — 164/207, 233/138 and 302/69 — so the percentages alone could not identify the cohort, correcting the assumption that such a recovery is always unique. **Computing exact intervals for each candidate and comparing against the four published bounds settled it decisively: 164/207 reproduces every bound to within 0.04 percentage points in total, against 3.3 and 8.0 for the alternatives.** So the cohort is **164 cancers and 207 non-cancers — 145 detected, 19 missed, 198 cleared, 9 falsely flagged.** **The method also identifies the interval type as Clopper-Pearson (exact), since Wilson intervals are off by 0.91 points** — a small methodological credit recoverable only by this comparison. This became technique 474.

### Verification performed

- DOI and PMID confirmed against the live PubMed record; **licence re-confirmed** (Elsevier, no PMC copy, abstract-only and final); **registry record retrieved from ClinicalTrials.gov and compared item by item.**
- **Retrospective counts recovered and disambiguated**: three candidate splits enumerated, resolved to **164 cases / 207 controls (145 TP, 19 FN, 198 TN, 9 FP)** by matching all four published interval bounds; interval method identified as exact Clopper-Pearson.
- **Prospective counts recovered and cross-checked three ways**: PPV 3.96% with 4 true positives gives 101 positives and 97 false alarms; 728 controls minus 97 gives 631 true negatives and a specificity of 86.68% against the published 86.7%; and the predictive-value formula run forwards from sensitivity 100%, specificity 86.68% and prevalence 0.546% returns 3.9604%, matching exactly.
- **Exact interval on 4/4 computed** as 39.8%–100%, with the one-sided closed form 0.05^(1/4) = 47.3%, plus the probability of a clean sweep at true sensitivities of 50%, 60%, 70% and 80%.
- **Prevalence gap computed:** 44.2% against 0.546%, an **81-fold** difference; **specificity drop of 8.95 points tripling the false-positive rate** (4.35% to 13.3%, a 3.06-fold increase).
- **Operating point converted to people:** 138 alarms and 5.5 cancers per 1,000 screened, 1 real per 25 alarms, 13.8% of all screened flagged.
- **The 7.41% subgroup figure** shown to be consistent with 4/54 or 2/27 (both 7.407%) and recorded as **unresolved**, since no subgroup denominator is given.
- **Authorship audited:** 18 of 42 authors (42.9%) Geneplus-affiliated, a Geneplus employee among the corresponding authors, and Geneplus-Beijing Co. Ltd. the registered sponsor.
- **Funding and competing interests not present** in the available record; recorded as not reported rather than as absent.

### Landmark screen, 2026-12-07 to 2026-12-14

Two records, **both previously assessed, nothing new**: **43149469**, the *Lancet Digital Health* Viewpoint on AI scaling laws (declined by genre 12-08), and **43161175**, PCAVISION (entry 103). The queue was not displaced.

### Watch items checked today

- **PMID 43126993** (ORacle, entry 96): PMC copy re-checked, still none. **Scheduled check 2026-12-17**, in three days.
- **NCT04405557** (PREDICT, this entry): added as a new watch item — `has_results` is false and the registry is stale; posted results would supply the other five cancers, the lead-time outcome and the staging of the four cases.
- **NCT06281769** (PCAVISION, entry 103): no results posted; next quarterly check.
- **NCT06805162** (I-ReductAI, entry 105): no results posted; next quarterly check.
- **NCT04832594** (ScreenTrustMRI, entry 94): no change; next quarterly check.
- **PM Heart** (protocol PMID 42893738): no results posted; next quarterly check.

### Status

- **Entry 107 of the reading list.** Techniques 472 to 476 added to the queue.
- **Shelf item (Y) ticked.** **Restock performed first as planned**, so the shelf stands at **four**: **(AB)** the multi-reader mammography study, which **goes next**; then **(AC)**, **(AD)** and **(AA)** RaDaR.
- **The fourth registry-audited study** after entries 94, 103 and 105 — and the first where registry-first retrieval produced the central criticism rather than defusing one.

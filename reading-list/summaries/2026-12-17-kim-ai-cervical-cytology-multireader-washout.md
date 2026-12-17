# The AI caught almost every abnormal slide — and the readers who trusted it got slightly worse at spotting normal ones

**Entry 109 — decoded 2026-12-17**

Kim HK, Kim JY, Choi YJ, Byambadorj T, Pathuthara S, Choi SH, Chong Y.
"Validation of an artificial intelligence-assisted cervical cytology screening system using a nationwide multi-institutional quality assurance data set."
*Cancer Cytopathology* 2027;135(1):e70173 (published online December 2026).

7 authors. Samsung Medical Center, Seoul; CHA University School of Medicine; Yongin Severance Hospital, Yonsei University; The Catholic University of Korea; Uijeongbu Eulji Medical Center — **and the Department of Cytopathology, Tata Memorial Hospital, Mumbai, India**, which bears directly on the paper's closing claim about low- and middle-income countries.

**The system under test is named: PSx2 (identify.bio)**, a cloud-based AI viewer for liquid-based cytology. Naming it is worth noting on its own, because entry 108 — decoded yesterday and the direct comparison for this entry — never named the device it evaluated.

**Verified source links**

- DOI: https://doi.org/10.1002/cncy.70173
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43156274/
- Journal full text: **not available.** No PubMed Central copy exists. The copyright statement reads "© 2026 American Cancer Society. All rights reserved, including rights for text and data mining and training of artificial intelligence technologies or similar technologies."

**Basis of this analysis: the structured abstract only.** This decode is **final** — the licence is explicitly all-rights-reserved and no free full text is expected at any future date.

**Link verification basis:** the PubMed record for PMID 43156274 was retrieved today and its title, all seven author names, the journal, the volume and issue, and the DOI were checked against what is written above. Publisher and resolver hosts are DNS-blocked in this environment, so live-record verification is the basis for the DOI link, as the standing rule permits. **No full-text link is given because none was found, and no publisher URL is offered, because none could be confirmed to resolve to this paper.**

**Why this paper, today.** It was shelved yesterday and scheduled deliberately for the very next run, because it is the **methodological twin of entry 108**: the same design (multiple readers reading the same slides twice, with and without AI), asking the same question, in a different organ. The point of reading them back to back is that **this one does in its own abstract the three things entry 108 does not** — it states its washout, it discloses that its case mix is enriched, and it labels its workload projection a projection. It is the cleanest test this list has had of a question that keeps recurring: *how much of a grade is the study, and how much is the write-up?*

**Registration.** The paper makes no registration claim, and none is expected for a retrospective validation of an existing device, so — unlike entry 108, whose title called it "a clinical trial study" — there is nothing here to verify and no absence to hold against it.

## 1. The Gist

A cervical screening slide — a Pap test — is a glass slide with tens of thousands of cells on it, and someone has to look at all of them to find the handful that look wrong. It is slow, and it is exactly the kind of looking that software is good at.

This study took **200 slides from the Korean Society of Cytopathology's national quality-assurance collection**, all of them with the answer already confirmed by examining actual tissue, and had **seven readers — five cytopathologists and two cytotechnologists — read every slide twice**: once on their own, and then, **after a two-week gap**, again with the AI's help.

What happened splits cleanly in two.

**The good half.** Readers caught more abnormal slides: sensitivity rose from 84.7% to 92.1%, a gain of 7.5 percentage points. Serious disagreements with the correct answer fell by 40%. And they were dramatically faster — the 200 slides took **13.5 hours unaided and 7.3 hours with AI**, a 45.9% cut.

**The half that needs attention.** **Specificity — correctly recognising a normal slide — went down, from 79.2% to 76.4%.** The authors report this as "nonsignificant" with p = .48, and that is literally correct. But as section 5 shows, this study **could not have detected a fall of less than about 8 percentage points**, so "nonsignificant" here does not mean "we checked and it was fine." It means the study was not built to find out.

And underneath both halves sits a number the abstract never prints. The AI's own sensitivity is given as 99.4%, and its accuracy as 89.7%, but **its specificity is not reported**. It can be recovered, and it is **about 53%** — this AI flags roughly half of all normal slides as suspicious. That single omitted number explains the readers' specificity drop, and recovering it is the most useful thing in this entry.

## 2. Study Snapshot

**Design.** Retrospective validation study. Seven readers each read all 200 slides twice, unaided and then AI-assisted, **with a two-week washout between the sessions.** Comparisons used **exact paired tests and case-cluster bootstrap estimation.**

**The slides.** 200 liquid-based cytology slides from the Korean Society of Cytopathology nationwide multi-institutional quality-assurance data set — **100 ThinPrep and 100 SurePath**, two different preparation methods. All 200 were **histologically confirmed**, meaning the truth came from examining tissue, not from asking experts what they thought.

**The case mix.** Stated plainly by the authors: "deliberately enriched for abnormal categories and does not reflect the prevalence of a consecutive screening population." **The actual ratio is not given**, but it can be recovered and is about **158 abnormal to 42 normal** — roughly 79% abnormal (section 5).

**The readers.** Five cytopathologists and two cytotechnologists — two different professions with different training. **Whether the benefit was the same for both is not reported.**

**What was found.**

- Standalone AI: sensitivity **99.4%** versus the average unaided reader's 84.7%; accuracy **89.7%** versus 83.5%. **Specificity: not reported.**
- Reader sensitivity: **84.7% → 92.1%**, +7.5 percentage points, 95% CI 4.9 to 10.1, p < .001.
- Reader accuracy: **83.5% → 89.0%**.
- Reader specificity: **79.2% → 76.4%**, p = .48.
- Severe diagnostic discordances: **down 40%.** No denominator or absolute count given.
- Reading time for 200 slides: **13.5 → 7.3 hours per reader**, −45.9%, all paired p < .001.
- A prevalence-weighted model of 20,000 cases projects total diagnostic time falling from **1813 to 857 hours** (−52.7%) — described by the authors as **"a mathematical projection only."**

**Funding and conflicts.** Not reported in the abstract.

## 3. How Strong Is This Evidence? (Grade 4 out of 5 — the same as entry 108, for almost opposite reasons)

This lands on a 4, as yesterday's mammography study did, and the fact that two very different papers tie is the most interesting thing about reading them together.

**Where this paper beats entry 108:**

- **The reference standard is histology.** All 200 slides were confirmed by looking at tissue. Entry 108 scored its readers against three expert radiologists agreeing — which measures agreement with experts, not detection of disease. This is a real and substantial advantage, and it is the single biggest reason to trust this paper's sensitivity figure more than that one's.
- **The washout is stated.** Two weeks, in the abstract, as a design feature. This was exactly the omission that cost entry 108 its fifth point.
- **The enrichment is disclosed** in one clear sentence. Entry 108 never mentions that its case mix was about 42% cancer.
- **The device is named.** PSx2 (identify.bio). Entry 108 never named the system it tested.
- **The projection is labelled a projection** — "a mathematical projection only" — rather than presented as a measured saving.
- **The statistical methods are appropriate and stated**: exact paired tests and case-cluster bootstrap, the latter being the right way to handle the fact that seven readers reading the same 200 slides do not give 1,400 independent observations.

**Where entry 108 beats this paper:**

- **Size and design.** 378 cases, ten readers, fully crossed with counterbalanced order, against 200 slides and seven readers here with a fixed order (unaided first, then aided for everyone).
- **The order was not counterbalanced.** Every reader here read unaided first and aided second. The two-week washout handles *memory*, but it does not handle *learning* — a reader is simply more practised on the second pass. Entry 108's counterbalancing addressed this and this design cannot.
- **Entry 108's result survives the threshold-shift check and this one does not.** There, sensitivity and specificity both moved the right way, which a mere change in willingness-to-call cannot produce. Here they moved in opposite directions, which is the signature of exactly that (section 5).

**What keeps this off a 5:** the specificity fell and **the study had no power to tell whether that fall was trivial or serious**; the AI's own specificity — the number that explains the fall — is not reported; the accuracy gain is almost entirely attributable to the enriched case mix rather than to better discrimination; 200 slides and seven readers is small; the 40% discordance reduction has no denominator; and the closing claim about low- and middle-income countries is not supported by anything in the study.

**A 4 means: believe that this AI makes readers find more abnormal slides and work much faster. Do not yet believe it is free of cost, because the one number that would tell you is the one not reported.** If forced to choose which of the two entries' results to act on, entry 108's is the more trustworthy, because its gain cannot be explained away as readers simply lowering their bar.

## 4. The Editor's Concerns

**First, and it is the centre of the paper: "specificity decreased nonsignificantly (p = .48)" is not a finding of no harm.**

Work out what this study could have detected. The sensitivity gain is reported as +7.5 points with a 95% confidence interval of 4.9 to 10.1 — from which the standard error is about **1.33 points**. The specificity change is −2.8 points with p = .48, which corresponds to a z-statistic of about 0.71 and therefore a standard error of about **3.96 points** — three times noisier, exactly as expected, because the normal slides are the small group in an enriched set.

Reconstructing the interval the authors did not print: the specificity change is **−2.8 points, 95% CI roughly −10.6 to +5.0**. So the data are compatible with specificity having truly fallen by as much as **ten percentage points** — which, on about 42 normal slides, is four more women per forty sent for unnecessary colposcopy. **The smallest fall this study could have called statistically significant is about 7.8 points.**

This is the mirror image of yesterday's lesson, and worth stating as a pair. **Entry 108 showed that a significant result can be clinically trivial** — +0.50 points on specificity, one case in 218. **This entry shows the converse: a non-significant result can hide a clinically serious one.** Both errors come from reading the p-value instead of the interval, and the fix for both is the same: convert to cases, and look at what the interval permits rather than at whether it crosses zero.

To be fair to the authors: they report the direction and the p-value honestly rather than burying a specificity fall, and the fall may well be small. **The criticism is not that they got it wrong — it is that "nonsignificant" will be read by almost everyone as "ruled out," and here it does not come close to ruling anything out.**

**Second: the AI's own specificity is not reported, and it is the number that explains everything.**

The abstract gives the AI's sensitivity (99.4%) and its accuracy (89.7%), but not its specificity. Those three quantities are arithmetically linked, so the missing one can be recovered, and it comes out at roughly **51% to 56%** across the plausible range of case mixes — call it **about half**.

An AI with 99.4% sensitivity and ~53% specificity is a deliberately trigger-happy tool. That is a legitimate design for a screening triage aid — you would rather over-refer than miss a cancer — and the authors' framing as "AI-assisted triage" is consistent with it. **But it makes the readers' specificity drop entirely predictable rather than mysterious.** Readers were shown a system that flags roughly half of all normal slides, and they became slightly more willing to call normal slides abnormal. That is not a surprise; it is the expected consequence, and it is the thing a deployment would need to manage.

**Reporting sensitivity and accuracy while omitting specificity is a meaningful omission**, because accuracy in a 79%-abnormal case mix is dominated by sensitivity and conceals specificity almost completely. The two numbers given are the two that flatter; the one withheld is the one that would have set up the discussion the paper needs.

**Third: the accuracy improvement is largely mechanical, not a discrimination gain.**

Apply the check established in yesterday's entry: in any assisted-reading study, confirm that sensitivity and specificity did not trade off against each other, because if they did, the "improvement" may be nothing but a shift in how readily a reader calls something abnormal — which a reader can do for free, without any AI.

**Here they did trade off.** Sensitivity +7.5, specificity −2.8. And in a case mix that is about 79% abnormal, becoming more liberal gains far more than it loses: about 12 extra abnormal slides caught against about 1 extra normal slide misflagged. **So the headline accuracy gain of 5.5 points is close to what a pure threshold shift would produce by itself.**

One honesty note about that calculation, because it would be easy to overstate it. The case mix was recovered *from* the accuracy figures, so showing that a threshold shift reproduces the accuracy gain is partly arithmetic bookkeeping rather than independent confirmation. **What is genuinely independent is that two separate rows — the unaided row and the aided row — each imply a case mix, and they agree to within four slides out of 200** (156.4 and 160.5). That agreement is real evidence that the recovered split is right. The threshold-shift conclusion then follows from the directions of the two changes, which are published facts and need no recovery at all.

**Fourth: the order was not counterbalanced, so learning is uncontrolled.**

Every reader read unaided first and AI-assisted second. The two-week washout is the right tool against *memory* and the authors deserve credit for it. **But it does nothing about practice.** A cytologist who has just worked through 200 difficult slides is better at the 201st, and here all 200 aided reads came after all 200 unaided reads.

This is the one place where entry 108's design is clearly superior: splitting readers into AI-first and unaided-first groups separates the effect of the aid from the effect of going second. **This study cannot do that separation at all**, and some unknown part of the 7.5-point sensitivity gain is simply the second pass.

**Fifth: the 20,000-case projection is more favourable than the measurement, and does not reduce to it.**

Measured: 13.5 hours for 200 slides unaided, or 243 seconds per slide; 7.3 hours aided, or 131 seconds — a 45.9% saving. Projected: 1813 hours for 20,000 cases unaided, or 326 seconds per case; 857 hours aided, or 154 seconds — a 52.7% saving.

**The projected per-case times are higher than the measured ones in both arms — 34% higher unaided and 17% higher aided — and the projected saving is larger than the measured one.** Because the two arms are inflated by different amounts, the projection is not a rescaling of the experiment; some additional modelling assumption is doing work, and the abstract does not say what it is. The honest reading is that the projection is a model whose inputs are not visible, and **the authors say exactly that** — "a mathematical projection only" — which is the right disclosure and is more than most papers offer. The concern is simply that the number quoted in the conclusion ("nearly halved") is the measured one, while the more impressive 52.7% belongs to the model.

**Sixth: the low- and middle-income country claim is not supported by anything in this study.**

The conclusion says AI-assisted triage "may support scalable screening, including in low- and middle-income countries." Nothing in a Korean national quality-assurance data set, read by five cytopathologists and two cytotechnologists at Korean academic hospitals, bears on an LMIC setting. The relevant constraints there — slide preparation quality, specimen transport, cloud connectivity for a cloud-based viewer, and the availability of anyone at all to supervise the AI — are untouched by this design.

**In fairness, this is the mildest version of the complaint:** the sentence says "may," it is paired in the same breath with the statement that "prospective validation in consecutive screening populations is required," and one of the seven authors is at Tata Memorial Hospital in Mumbai, so the aspiration is not idle. **But an author's affiliation is not a result**, and a reader should file this as a motivation for future work rather than as something shown.

**Seventh, smaller: the 40% reduction in severe discordances has no denominator.**

"Severe diagnostic discordances decreased by 40%" is potentially the most clinically meaningful finding in the paper — these are the errors that actually hurt people. But without the absolute counts it cannot be weighed. A fall from 10 to 6 and a fall from 100 to 60 are both "40%," and they are not the same result. Also not reported: what counted as "severe," and whether the fall was driven by abnormal slides being correctly upgraded or normal slides being incorrectly upgraded — which, given the specificity drop, is precisely the ambiguity that matters.

**Eighth: two reader professions, one pooled result.** Five cytopathologists and two cytotechnologists were pooled into a single reader average. An aid that rescues the less experienced reader is a different product from one that lifts everyone, and with two of seven readers from a different professional group, the pooled figure could be carried disproportionately by either. Not reported.

## 5. Statistics Spotlight

Three ideas, and the first is the most important thing in this entry.

### A. What a non-significant result actually tells you — power, and the interval you were not shown

The paper reports: specificity fell from 79.2% to 76.4%, **p = .48**. The natural reading is "so it didn't really fall." That reading is wrong, and seeing why is worth more than any other single statistical habit.

**A p-value answers one question only: "if there were truly no difference, how surprising would data like this be?"** p = .48 means "not surprising at all." It does **not** mean "there is no difference," and it does not mean "any difference is small." A study can fail to find an elephant if it is looking through a keyhole.

**So ask what this study could have seen.** The authors give us enough to work it out. The sensitivity gain is +7.5 points with a 95% interval of 4.9 to 10.1 — an interval about 5.2 points wide, which implies a standard error of roughly **1.33 points**. Now take the specificity result: a change of −2.8 points with p = .48. A two-sided p of .48 corresponds to the estimate sitting about **0.71** standard errors from zero, so the standard error there is about 2.8 ÷ 0.71 ≈ **3.96 points** — three times larger.

Rebuilding the interval they did not print: **−2.8 points, 95% CI about −10.6 to +5.0.**

That interval is the actual finding. It says the true change could be a fall of ten points, or no change, or a rise of five. **The smallest fall this study could have declared significant is about 7.8 points** — so anything smaller than that was always going to come back "nonsignificant," no matter how real.

**Why is the specificity test so much noisier than the sensitivity test, in the same study, on the same slides?** Because of the enrichment. There are about 158 abnormal slides and only about 42 normal ones. Sensitivity is measured on the big group and specificity on the small one, and precision tracks the size of the group you are measuring on. **The enrichment that makes the sensitivity estimate precise is the very thing that makes the specificity estimate imprecise.**

**The everyday version.** You weigh yourself on a bathroom scale that reads to the nearest 5 kg and it says your weight is unchanged this month. That is not evidence you did not gain 3 kg — the scale cannot see 3 kg. Before believing "no change," you have to ask what the scale can resolve. **A p-value is a scale; "nonsignificant" tells you the needle did not move, not that nothing happened.**

**Watch out for:** the phrase "no significant difference" used as though it meant "no difference" — in safety outcomes especially, where it appears constantly and where the study is almost always powered for the benefit, not the harm. **The question to ask is always: what is the confidence interval, and what is the largest harm it still allows?** If a paper gives only a p-value for a safety outcome, that is the number to go looking for, and here it had to be reconstructed.

### B. Recovering the case mix — and the number the authors did not print

The authors say the case mix was enriched but never say by how much. It can be recovered, because accuracy, sensitivity and specificity are tied together by arithmetic:

**accuracy × 200 = sensitivity × (number abnormal) + specificity × (number normal)**

That is just a statement that the slides you got right are the abnormal ones you caught plus the normal ones you cleared. The paper gives all three percentages for the unaided readers *and* all three for the aided readers, which is **two equations for the same unknown** — so the answer can be checked against itself.

- Unaided (84.7%, 79.2%, 83.5%) implies **156.4** abnormal slides.
- Aided (92.1%, 76.4%, 89.0%) implies **160.5** abnormal slides.

Two independent rows, agreeing to **four slides out of 200**. Allowing for the fact that every figure is rounded to one decimal place, the split is about **158 abnormal and 42 normal — roughly 79% abnormal**, with a plausible range of 153 to 162.

**Then the same identity yields the missing number.** The AI's sensitivity (99.4%) and accuracy (89.7%) are given; its specificity is not. Rearranging for specificity, at 158 abnormal and 42 normal, gives about **53%** — and across the whole plausible range of splits it stays between about 51% and 56%. **The AI flags roughly half of all normal slides as suspicious, and the abstract does not say so.**

**The everyday version.** A shop tells you it sold 200 items, that 99.4% of its cakes sold, and that 89.7% of everything sold. You were never told how many cakes there were — but those three facts constrain each other, and only some combinations are possible. **Percentages that share a denominator are a system of equations, and a withheld number is often already determined by the ones you were given.**

**Watch out for:** papers that report sensitivity and *accuracy* but not specificity. **Accuracy is a weighted blend of sensitivity and specificity, and the weights are the case mix** — so in a set that is 79% abnormal, accuracy is nearly a restatement of sensitivity and hides specificity almost entirely. Whenever you see accuracy quoted in an enriched set, treat it as sensitivity wearing a hat, and go looking for specificity. If it is missing, try to recover it.

### C. Why seven readers reading 200 slides is not 1,400 observations — clustering and the bootstrap

The paper says comparisons used "exact paired tests and **case-cluster bootstrap** estimation." That phrase is doing real work and deserves unpacking, because it is the difference between an honest confidence interval and a falsely narrow one.

Seven readers each read 200 slides, producing 1,400 readings. It is tempting to treat those as 1,400 independent pieces of evidence. **They are not, for two separate reasons.** Readings of the *same slide* by different readers are correlated, because some slides are genuinely harder than others — if a slide is ambiguous, everyone tends to struggle with it. And readings by the *same reader* are correlated, because some readers are more cautious than others.

Treating clustered data as independent is one of the most common ways to produce a confidence interval that is too narrow and a p-value that is too small. The cluster is the slide and the reader, **not the individual reading.**

**The bootstrap** handles this by simulation rather than formula: you repeatedly build fake data sets by drawing *whole slides* at random, with replacement, from your 200 — keeping all seven readings of each drawn slide together as a unit — and recompute the statistic each time. The spread of those recomputed values is your uncertainty. By resampling slides rather than readings, the method automatically respects the fact that readings of one slide travel together. That is what "**case-cluster**" specifies: the resampling unit is the case.

**The everyday version.** You want to know the average height of students in a town and you sample ten classrooms of thirty children. You have 300 measurements, but not 300 independent ones — children in a classroom are mostly the same age. Your real sample size is closer to ten. **If you compute your margin of error as though you had 300, you will be far too confident.** The bootstrap equivalent is to resample whole classrooms, not individual children.

**Why it matters here:** this is a genuine methodological credit and it is also the reason the specificity interval in section 5A is as wide as it is. A naive analysis treating all 1,400 readings as independent would have produced a much narrower interval, and might well have reported the 2.8-point specificity fall as statistically significant. **The authors' more careful method is what makes the result non-significant — which is honest, and is exactly why the non-significance must not be read as reassurance.**

**Watch out for:** reader studies, cluster-randomised trials and repeated-measures designs that report plain confidence intervals with no mention of clustering. If a paper has multiple measurements per subject or per item and never says how it accounted for that, its intervals are probably too narrow and its p-values too small.

## 6. Jargon Translator

**Liquid-based cytology (LBC)** — the modern Pap test: cells are suspended in liquid and spread thinly on a slide, rather than smeared directly. **ThinPrep** and **SurePath** are the two main commercial systems, and this study used 100 slides of each.

**Cytopathologist / cytotechnologist** — a cytopathologist is a medical doctor specialising in diagnosing disease from cells; a cytotechnologist is a trained scientist who screens slides and flags abnormal ones for the pathologist. Different training, different roles. This study pooled five of the former and two of the latter.

**Washout period** — the gap between a reader's two readings of the same slide, so they do not simply remember the first. Two weeks here, stated in the abstract. **It prevents memory, not practice.**

**Histologically confirmed** — the truth was established by examining actual tissue, the strongest available reference standard. Stronger than asking experts to agree, which is what entry 108 did.

**Enriched case mix** — deliberately containing far more disease than real life, so that a study of reasonable size has enough abnormal cases to measure. Necessary; must be disclosed; makes some statistics untransportable. Disclosed here.

**Sensitivity** — of the truly abnormal slides, the share called abnormal.

**Specificity** — of the truly normal slides, the share correctly called normal.

**Accuracy** — the share of all slides called correctly. **A blend of sensitivity and specificity weighted by the case mix**, which makes it misleading in enriched sets.

**Exact paired test** — a statistical test comparing each reader with themselves, which avoids approximations that can go wrong in small samples.

**Case-cluster bootstrap** — estimating uncertainty by repeatedly resampling whole *slides* (with all their readings attached) rather than individual readings, so that correlation within a slide is respected. See section 5C.

**Power** — a study's ability to detect a difference of a given size if it is really there. Low power is why a real effect can come back "nonsignificant." See section 5A.

**Triage** — using a cheap, very sensitive test to decide who gets a more definitive one. A tool built for triage is *meant* to over-refer, which is consistent with this AI's recovered ~53% specificity.

## 7. What You Can (and Can't) Say

**You can say:** in a multi-reader study on 200 histologically confirmed cervical cytology slides, seven readers caught more abnormal slides with AI assistance than without — sensitivity 84.7% to 92.1% — and read the slides roughly twice as fast, 13.5 hours down to 7.3 hours for the set.

**You can say:** the truth standard here was tissue, not expert opinion, which makes the sensitivity gain more credible than an equivalent gain scored against a consensus panel.

**You can say:** the authors disclosed their enrichment, stated their washout, named the system and labelled their projection a projection. On reporting candour this paper is better than most, and better than entry 108.

**You cannot say** that AI assistance did not reduce specificity. It fell by 2.8 points, and the reconstructed interval permits a true fall of up to about ten points. **The study could not have detected anything smaller than about an 8-point fall.** "p = .48" is not reassurance here.

**You cannot say** the accuracy improvement shows better discrimination. Sensitivity and specificity moved in opposite directions, which is the signature of readers lowering their threshold — and in a 79%-abnormal case mix, lowering the threshold raises accuracy by itself.

**You cannot say** how much of the 7.5-point sensitivity gain is the AI and how much is practice. Every reader read unaided first and aided second; the washout controls memory, not learning.

**You cannot say** anything about predictive value, workload or screening yield from these numbers. The case mix is about 79% abnormal against roughly 1–2% in real cervical screening.

**You cannot say** this supports deployment in low- and middle-income countries. Nothing in a Korean quality-assurance data set tests slide quality, transport, connectivity or supervision in such a setting — and the authors themselves ask for prospective validation.

**You cannot say** how large the 40% fall in severe discordances is. No denominator or absolute count is given.

## 8. Bottom Line for Your Life

**If you have cervical screening:** nothing here changes what you should do. Have the test at the interval your doctor recommends — that is far and away the biggest factor in whether cervical cancer is caught early, and no software changes it. If your lab uses AI to help read slides, this study suggests the pathologist will catch slightly more abnormalities and work faster, which is good, with a small and genuinely uncertain cost in false alarms.

**If you are told a screening AI is "99.4% sensitive":** ask what its specificity is. A test can be made as sensitive as you like by flagging everything — the extreme version flags all 200 slides, achieves 100% sensitivity, and is useless. **Sensitivity and specificity only mean something together**, and here the specificity was not printed and turns out to be about 53%. A tool like that is a reasonable *triage* aid, meant to be followed by a human; it is not a diagnosis.

**The habit worth stealing from this analysis — and it is the single most valuable one in the whole series so far:** when you read that a side effect, a harm or a downside was **"not statistically significant,"** do not read that as "it didn't happen." Ask: *how big a problem could this study have detected?* Papers are almost always designed to detect the benefit they hope for, not the harm they would rather not find, so the harm outcome routinely has far less power. **"Nonsignificant" means the needle didn't move. It does not mean the scale could see.**

**And the companion to yesterday's lesson, which makes the pair worth remembering together:** entry 108 showed that a *significant* result can be clinically trivial — one case in 218. This entry shows that a *non-significant* result can hide something clinically serious — up to four extra women in forty sent for an unnecessary procedure. **Both mistakes come from reading the p-value and not the interval. The p-value tells you whether something is there. Only the interval and the absolute numbers tell you whether it matters.**

*This is education, not medical advice. Decisions about cervical screening belong with you and your own doctor.*

## Appendix: full-text attempts, the entry-108 pairing, landmark screen, watch items, and status on 2026-12-17

**Full-text attempts.** The copyright record returns `pmc_id: null`, `is_open_access: false`, and a licence type recorded explicitly as **"All rights reserved"**, with the statement "© 2026 American Cancer Society. All rights reserved, including rights for text and data mining and training of artificial intelligence technologies or similar technologies." No PubMed Central copy exists, and the publisher and DOI-resolver hosts are DNS-blocked in this environment (the allow-list is empty and permits only MCP servers and package registries). **Per the lesson recorded with entry 108, no call was spent on Scite, which now requires a paid plan.** No preprint exists for a retrospective device validation of this kind. The decode is **final**.

**The entry-108 pairing — what it taught.** These two entries were deliberately decoded on consecutive days as the same design in different organs, and the comparison delivered more than expected. **Both graded 4 out of 5, for almost opposite reasons**: entry 108 has the better design (378 cases, ten readers, fully crossed, counterbalanced) and thin reporting; entry 109 has the better reference standard (histology, not expert consensus) and candid reporting, on a smaller and uncounterbalanced design. **The practical conclusion is not that reporting and design are interchangeable but that they fail differently — thin reporting leaves a reader unable to check a good study, while candid reporting lets a reader find the weaknesses of a lesser one, which is what happened here.** Every substantive criticism in this entry was possible *because* the authors disclosed enough to make it; the central criticism of entry 108 — the missing washout — could only be raised, never resolved. **And the two entries now bracket the p-value lesson from both sides: 108's significant-but-trivial specificity gain of one case in 218, and 109's non-significant-but-possibly-serious specificity fall of up to ten points.**

**Landmark check, 2026-12-10 → 12-17 — fourteen records screened, nothing displaces the queue, THREE earned the shelf.** Eight had already been assessed in the 12-15 screen. Of the six new records, three were declined and recorded so they are not re-assessed: **PMID 43172263** (upper tract urothelial carcinoma calibration, 84 patients after exclusions — a genuinely interesting calibration-versus-discrimination teaching case, **declined as too small**, and noted as a candidate should a larger version appear); **PMID 43171581** (AI-assisted physiotherapy RCT for low back pain, 60 randomised and 48 analysed, null on its primary outcome, NCT06420596 — **declined as underpowered**, though a registered null AI trial is the kind of paper this list is short of, so it is recorded as a close call rather than a clear no); and **PMID 43161929** (motivational psychotherapy pilot in 30 Iranian adolescents, **declined by subject** — no AI component).

Three were shelved:

- **(AF) PMID 43177711**, "Multi-center pathologist consistency and single-center validation of AI-assisted PD-L1 scoring in NSCLC," *Annals of Medicine*, **PMC13872703 — OPEN ACCESS, so EXPECT FULL TEXT**, the first shelf item in some time where the body text should be readable. **Why it is the strongest candidate on the shelf: the AI is NMPA-APPROVED — a regulator has cleared it — and it fails at the thresholds that decide treatment.** In the intended-use SP263 assay, **specificity at the 1% threshold was 4.8%**; in the exploratory 22C3 cross-assay analysis, **sensitivity at the 50% threshold was 48.7%**. The abstract also contains a rare piece of self-correction — that high agreement on continuous scores "reflects the wide TPS range of the nine-slide panel rather than near-perfect clinical performance" — which is a paper arguing against its own flattering number. **It pairs with entries 108 and 109 as the third reader-consistency study in a row, and extends the sequence from "does AI help readers?" to "does an APPROVED AI work at the threshold that matters?"**
- **(AG) PMID 43173365**, "AI-assisted preoperative anesthesia evaluation workflow versus conventional bedside evaluation: a randomized controlled non-inferiority trial," *BMC Anesthesiology*, **PMC13857257 — OPEN ACCESS**. 600 patients randomised 1:1, non-inferiority margin −5 percentage points, ASA concordance 93.3% versus 91.7%, risk difference +1.67 points (95% CI −2.55 to +5.88). **Why it earns the slot: its abstract states that the registration, ChiCTR2400086869, was "registered 12 July 2024, AFTER participant enrollment had ended" — a retrospective registration declared by the authors themselves**, which is the exact object technique 470 was written about and which can now be audited directly, since ChiCTR became reachable yesterday (481). **It also carries a dissociation worth teaching: satisfaction was higher in the AI arm (87.3% vs 78.0%) while understanding of anaesthesia-related risks was WORSE (p = .001) — patients liked it more and understood less**, which is as clean a separation of satisfaction from comprehension as this list has seen.
- **(AH) PMID 43162642**, "Interpretable machine learning models integrating estimated glomerular filtration rate for predicting carotid atherosclerosis," *Frontiers in Endocrinology*, **PMC13847839 — OPEN ACCESS**. 31,727 participants across five Chinese hospitals, with a genuine **independent external validation centre** (9,093 participants held out by site, not by random split). **Deep learning 0.790, random forest 0.787, logistic regression 0.793 — the simple model WON**, and refitting without eGFR changed external AUC by at most 0.002 (DeLong p ≥ 0.746), so the paper's own headline variable adds essentially nothing and the authors say so. **Editorial note for a future run: (AH) and (AC) teach the same lesson — machine learning failing to beat logistic regression — but (AH) does it on 31,727 participants with external validation against (AC)'s 835 with an 80/20 split. If shelf pressure ever requires dropping one, drop (AC).**

**Watch items.** **PMID 43126993 (ORacle, entry 96) was checked TODAY as scheduled** — still `pmc_id: null` and not open access, six weeks after publication, so the provisional abstract-only decode stands. **Moved to quarterly; next check 2027-03-17.** Unchanged and all quarterly: PM Heart (protocol PMID 42893738); NCT04832594 (ScreenTrustMRI, entry 94); NCT06281769 (PCAVISION, entry 103); NCT06805162 (I-ReductAI, entry 105 — the prespecification question remains UNRESOLVED); NCT04405557 (PREDICT, entry 107 — whether the other five registered cancers ever report); PMID 43147260 (entry 108 — whether a PMC copy, a registration or the BI-RADS primary endpoint ever appears).

**Shelf status: SIX items after today**, the largest it has been, so **no restock for several runs** — restock again when it reaches two. Order: **(AF)** the NMPA-approved PD-L1 scorer that fails at threshold, which **goes next** and should be the first full-text decode in some time; then **(AG)** the anaesthesia non-inferiority trial with the self-declared retrospective registration, **(AH)** the carotid model where logistic regression won, **(AC)** drug-related problems, **(AD)** the LLM exercise-prescription review, and **(AA)** RaDaR. Shelf item **(AE)** ticked.

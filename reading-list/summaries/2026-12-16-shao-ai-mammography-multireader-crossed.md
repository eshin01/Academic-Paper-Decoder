# Ten radiologists read the same 378 mammograms twice — and the AI found them 17 more cancers each

**Entry 108 — decoded 2026-12-16**

Shao Z, Lu H, Zhao Y, Liu J, Liu X, Liang R, Sun S, Hu C, Yu Z, Ji Y, Lei C, Wang Y, Zhou R.
"Diagnostic performance of artificial intelligence on mammography for breast disease interpretation: a clinical trial study."
*European Radiology* 2026 Dec 7.

13 authors. Department of Breast Imaging, Tianjin Medical University Cancer Institute & Hospital (National Clinical Research Center for Cancer); with Peking University Third Hospital and Taizhou Hospital of Zhejiang Province. Corresponding author Hong Lu. **One author is employed by Shanghai United Imaging Intelligence Co., Ltd.**

**Verified source links**

- DOI: https://doi.org/10.1007/s00330-026-13087-1
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43147260/
- Journal full text: **not available.** No PubMed Central copy exists. The copyright statement reads "© 2026. The Author(s), under exclusive licence to European Society of Radiology."

**Basis of this analysis: the structured abstract and Key Points only.** This decode is **final** — there is no future date on which a free full text is expected. Four separate routes to the body text were tried and all failed, and they are listed in the appendix so the attempt is on the record rather than merely asserted.

**Link verification basis:** the DOI was searched against the live PubMed index and returned exactly one record — PMID 43147260, this paper — and the PMID's own record was retrieved and the title, all 13 author names, the journal and the date checked against what is written above. Publisher and resolver hosts are DNS-blocked in this environment, so live-record verification is the basis for the DOI link, as the standing rule permits.

**Why this paper, today.** It is the next item on the shelf, and it was put there deliberately. The last three entries on this list have each been marked down over *comparators* — one assumed its comparator was perfect, one had a real but mediocre one, and one had none at all. **This paper uses the study design that exists precisely to solve that problem: every radiologist is their own control.** It is also the direct successor to entry 98, which measured the same kind of AI on the same task but only on its own, never alongside a human.

**Method note.** Per the practice established on 2026-12-10, registries were searched **before** the results were read closely. The title calls this "a clinical trial study," so the registration was treated as a claim to verify rather than a description to accept. What that search found is in section 4.

## 1. The Gist

Reading a mammogram is hard. The cancer you are looking for can be a few specks of calcium or a faint distortion in a field of normal tissue, and radiologists miss some. The obvious question about AI in this job is not "can the computer do it?" — plenty of papers have answered that — but "does a radiologist who has the computer's help do better than the same radiologist without it?"

This study asks exactly that question, in the cleanest way available. Ten radiologists each read **the same 378 mammogram cases twice**: once with the AI's marks showing, once without. Half started with the AI, half started without it, so that the order itself could not explain the result.

Three things happened.

**The radiologists caught substantially more cancers.** Their sensitivity — the share of real cancers they called — rose from 77.75% to 88.13%. The case mix is not reported in the abstract, but it can be recovered from the numbers that are (section 5), and it comes to **160 cancers among the 378 cases**. So the gain of 10.38 percentage points is about **17 more cancers found, per radiologist, out of 160.**

**They did not pay for it in false alarms.** Specificity — the share of healthy cases correctly cleared — went *up*, from 81.38% to 81.88%. This is the unusual part. Normally a reader told to be more alert finds more cancer and also cries wolf more often. Here both moved the right way.

**They were faster.** Average reading time fell from 71.4 seconds to 61.8 seconds per case, a saving of 9.6 seconds — about 16 minutes per hundred mammograms.

That is a genuinely good result, and the design is strong enough that it deserves to be taken seriously. The concerns in this entry are about **what the study could not tell you**, not about whether its headline is real.

## 2. Study Snapshot

**What kind of study.** A retrospective, **fully crossed, multi-reader multi-case** study — "fully crossed" meaning every reader read every case under every condition. 378 mammography cases from three institutions. Ten radiologists, split into two groups of five: one group read with AI first then unaided, the other in the reverse order.

**Who was studied.** Not reported in the abstract — no ages, no breast-density distribution, no description of how the 378 cases were selected from the three institutions, and no statement of the malignant-to-benign ratio. The framing is "breast disease interpretation" rather than screening, which matters a great deal and is taken up in section 4.

**What was measured.** The abstract names **six** primary endpoints: sensitivity, specificity, area under the localization ROC curve (LROC-AUC), reading time, accuracy of BI-RADS categorisation, and standalone AI performance.

**What the reference standard was.** **Consensus among a panel of three expert radiologists.** Not pathology. This is the single most consequential design choice in the paper and section 4 returns to it.

**What was found.**

- LROC-AUC: **0.8423 (95% CI 0.7988–0.8858) → 0.8943 (0.8601–0.9285)**, a gain of 0.0520, p < 0.0001.
- Sensitivity: **77.75% (71.73–83.77) → 88.13% (83.71–92.54)**, +10.38 points, p < 0.0001.
- Specificity: **81.38% (75.76–86.99) → 81.88% (75.54–88.22)**, +0.50 points, p = 0.0007.
- The AI **on its own**: LROC-AUC 0.8249 (0.7888–0.8610), sensitivity 92.50% (87.27–96.06), specificity 72.48% (66.04–78.29).
- Reading time: **71.4 s → 61.8 s** per case. No confidence interval or p-value given for this in the abstract.
- **BI-RADS categorisation accuracy: a stated primary endpoint, with no result anywhere in the abstract or Key Points.**

**Funding and conflicts.** Not reported in the abstract. One author's affiliation is Shanghai United Imaging Intelligence Co., Ltd., a commercial medical-AI company. **The AI system under test is not named**, so whether it is that company's product cannot be established from the abstract — see section 4.

**Registration.** None found. See section 4.

## 3. How Strong Is This Evidence? (Grade 4 out of 5, at the lower end — the right design, honestly executed, reported too thinly to check)

This is the highest grade given on this list since entry 103, and the design is the reason. A fully crossed multi-reader multi-case study is not a compromise or a convenience sample — **it is the design regulators ask for when a diagnostic aid seeks approval**, because it isolates the one thing that matters: the change in a reader's performance attributable to the aid, with that reader's own skill held constant.

Why it earns the 4:

- **Every radiologist is their own control.** The comparison is not "AI versus some other radiologists somewhere" but "this radiologist with help versus this same radiologist without." That removes, at a stroke, the largest source of noise in reader studies.
- **The order was counterbalanced.** Half read aided first, half unaided first. Without this, any improvement could simply be practice.
- **Ten readers, not two or three.** Reader studies with three readers tell you about three people. Ten is enough to start generalising, and crucially it allows the variation *between* readers to be estimated rather than assumed away.
- **Confidence intervals are given for every proportion**, and they are exact (Clopper-Pearson) intervals rather than the sloppier normal approximation — which is recoverable from the published bounds and is stated nowhere (section 5).
- **Both directions were reported.** The AI's standalone specificity, 72.48%, is considerably *worse* than the radiologists' 81.88%, and the authors print it. A paper selling a product would have found a way not to.
- **The result is coherent.** Sensitivity up a lot, specificity up a hair, time down — which is what genuine decision support looks like, as opposed to a threshold being quietly shifted.

Why the lower end of the 4, and why not a 5:

- **No washout interval is reported** between the two reading sessions, and every reader read every case twice (section 4).
- **The reference standard is expert consensus, not pathology** — so what was measured is agreement with three senior radiologists, not accuracy against truth.
- **The case mix is enriched roughly 85-fold** relative to real screening, and is not disclosed in the abstract at all.
- **Six primary endpoints, no multiplicity correction mentioned**, and one of the six is unreported.
- **No registration could be found**, despite "a clinical trial study" in the title.
- **The AI system is not named**, while a commercial AI company has an author on the paper.

A 4 here means: **believe that AI assistance improved these radiologists' cancer detection on these cases.** Do not yet believe you know by how much it would help in a screening clinic, because the case mix, the reference standard and the memory question all push in directions the abstract does not let you measure.

## 4. The Editor's Concerns

**First, and most important: every reader read every case twice, and no washout period is reported.**

This is the structural weakness of the fully crossed design, and it is the question I wrote down before reading the paper. If I read 378 mammograms on Monday with AI arrows pointing at the suspicious spots, and read the same 378 mammograms unaided on Tuesday, I am not reading them unaided — **I am reading them while remembering where the arrows were.** The technical term is a *memory* or *carry-over* effect, and the standard fix is a washout: a gap of two to four weeks between sessions, long enough that recall has faded.

The abstract reports the counterbalancing but says nothing about an interval. It may well be in the full text, which I could not reach, and I want to be explicit that **absence from an abstract is not absence from a study.** But two pieces of context make the silence worth flagging rather than excusing. A paper found in this week's literature screen — an AI-assisted cervical cytology reader study, also multi-reader, also multi-case — states its **2-week washout in its own abstract**, as a thing worth saying. And a Chinese breast-imaging reader study registered on ChiCTR specifies "20 days of elution time" in the registry record itself. So comparable studies treat the washout as a headline design feature. This one does not mention it.

**There is an important nuance here that cuts in the paper's favour, and it should not be skipped.** Think about which way the contamination pushes. For the five readers who went AI-first, their later "unaided" read is inflated by memory of the AI's marks. That makes the *unaided* arm look better than truly naive reading would. And if the unaided arm is inflated, **the measured benefit of AI is understated, not overstated.** So on the arm that matters most, the memory effect is a conservative bias. That genuinely strengthens the headline rather than weakening it. What it damages is the *unaided* figure of 77.75% — which should not be quoted as "what radiologists achieve without AI," because half of those reads were not innocent.

**Second: the reference standard is expert opinion, not pathology.**

The truth against which both the AI and the ten readers were scored was "consensus among a panel of three expert radiologists." That is a legitimate and common choice, and for a study about BI-RADS categorisation it may be the only available one. But it changes what the numbers mean. **Sensitivity measured against expert consensus is agreement with experts, not detection of cancer.** If the three experts missed a cancer, a reader who found it is scored as a false positive; if the three experts over-called a benign lesion, a reader who correctly cleared it is scored as a miss.

The abstract gives no indication of how many of the 378 cases had tissue confirmation. For a paper whose title promises "breast disease interpretation," this is the gap that most limits what can be concluded. **An AI that makes radiologists agree more with senior radiologists is a useful thing; it is not the same thing as an AI that makes radiologists find more cancer**, and only pathology can tell those two apart.

**Third: the case mix is enriched by roughly 85-fold, and the abstract never says so.**

The malignant/benign split is not reported. It can be recovered (section 5), and it is **160 malignant and 218 benign among the 378 cases — 42.33% cancer.** In population mammography screening, roughly 0.5% of women screened have cancer. So this case set is about **85 times richer in cancer than the setting the Key Points gesture at** when they ask "Can AI-assisted system be used as a screening and clinical diagnostic tool?"

Enrichment is not cheating — you cannot run a reader study at 0.5% prevalence without tens of thousands of cases, and every reader study on record is enriched. **The problem is not the enrichment; it is the silence about it.** A reader who does not know the prevalence cannot know that the sensitivity and specificity figures are the only ones transportable, and that any statement about predictive value, workload or "screening" is not. This is where the paper's framing outruns its design: the Key Points say the AI "may considerably reduce radiologists' workload," which is a claim about a screening clinic, drawn from a 42%-cancer case set read in a reading room.

It is worth noting that the paper found this week on cervical cytology handles this exactly right — its abstract states that the case mix "was deliberately enriched for abnormal categories and does not reflect the prevalence of a consecutive screening population." One sentence. This paper does not have it.

**Fourth: the title says "clinical trial," and no registration could be found.**

The title is "a clinical trial study," while the Methods describe a retrospective reading experiment on previously collected images. Those are different things, and the phrase was treated as a claim to check.

Searches were run against **ClinicalTrials.gov** (via its own registry tool) and against **ChiCTR and the other WHO ICTRP registries** (via a registry database that indexes them). **No registration matching this study was found** — not by institution, not by design, not by case count. Two things make that a finding rather than a shrug. Comparable reader studies *are* routinely registered: the search returned three separate registered multi-reader multi-case mammography reader studies from one device company, a registered pivotal MRMC study supporting an FDA approval, a registered retrospective multi-reader AI mammography study from 2025, and a registered Chinese "multireader, multicase" breast MRI AI trial. And **this is the first time a non-US registry has been reachable in this project at all** — ChiCTR searches have been an open question on this list for weeks, and they now work, which makes the absence meaningful rather than merely unverified.

So: a retrospective reader study is **not wrong to be unregistered** — registration norms for reader studies are genuinely uneven. But calling it "a clinical trial study" in the title, with no registration, is a word doing work the study has not paid for. This is the same family as the concern recorded about entry 106's "clinician-supervised": a qualifier in the title or conclusion that describes an aspiration rather than the thing performed.

**Fifth: six primary endpoints, no mention of a multiplicity correction — and one endpoint missing.**

The abstract names six primary endpoints. Calling six things "primary" largely defeats the purpose of the word, and with six comparisons the chance of at least one spurious "significant" result rises unless the threshold is tightened. The abstract mentions no correction.

**In fairness, here it changes nothing.** A Bonferroni correction across six endpoints sets the threshold at p < 0.00833, and all three reported p-values — p = 0.0007 for specificity and p < 0.0001 for both sensitivity and LROC-AUC — clear it comfortably. So the conclusions survive. The concern is about reporting discipline, not about this paper's results being fragile.

**What does not survive is the sixth endpoint.** *Accuracy of BI-RADS categorisation* is named as a primary endpoint and **no result for it appears anywhere in the abstract or Key Points.** It may be fully reported in the body text. But a primary endpoint that is announced and then absent from the summary is the same structural pattern flagged in entry 107, where a registered lead-time outcome went unreported — and in a study whose reference standard is radiologist consensus, BI-RADS agreement is arguably the endpoint most aligned with what was actually measured.

**Sixth: the AI system is never named, and a commercial AI company has an author.**

One of the thirteen authors is affiliated with Shanghai United Imaging Intelligence Co., Ltd. The abstract does not name the AI system under test, does not state who built it, and reports no funding or conflict-of-interest information.

**I want to be careful here, because the obvious inference is not an established fact.** It is entirely possible that the company contributed technical support to an evaluation of a third party's software. But the question a reader cannot answer from the abstract — *is the device under test made by the company that employs one of the authors?* — is exactly the question that determines how to weigh the result, and it is answerable only from the full text or the device documentation. Recorded as **unresolved**, not as a finding.

**Seventh, and smaller: what the AI alone would cost.**

The paper's own figures show why the AI should not be used on its own, and this is worth converting into cases. Against the recovered denominators, the AI alone at 92.50% sensitivity finds about **7 more cancers** than the aided radiologists did — but at 72.48% specificity it produces about **60 false alarms out of 218 benign cases, against the aided readers' 40.** That is **20 extra women called back, a 1.5-fold increase**, to find 7 more cancers. The authors do not frame it this way, but their numbers say plainly that the right use of this tool is *alongside* a radiologist, and their own design is the evidence for it. That is a credit.

## 5. Statistics Spotlight

Three ideas carry this paper, and the second is the one that will change how you read reader studies.

### A. Why "+0.50 percentage points, p = 0.0007" is not a contradiction — paired versus unpaired comparison

Look at the two specificity figures and their intervals:

- Unaided: **81.38%, 95% CI 75.76% to 86.99%**
- Aided: **81.88%, 95% CI 75.54% to 88.22%**

Those intervals overlap almost completely. The aided interval is actually **wider** than the unaided one. A reader who has absorbed the usual rule of thumb — "if the error bars overlap, the difference isn't significant" — would conclude there is nothing here. Yet the reported p-value is **0.0007**, which is very strong evidence of a real difference.

Both things are true, and the reason is the single most useful statistical idea in this paper.

**What the intervals describe.** Each confidence interval describes *the average specificity across radiologists*, and its width is driven mostly by how much radiologists differ from one another. Radiologists differ a lot — some are cautious, some are aggressive — so the interval is wide.

**What the p-value describes.** The p-value comes from a **paired** comparison: for each individual radiologist, the specificity *with* AI is compared to that *same radiologist's* specificity without it. Reader-to-reader variation cancels out entirely, because each reader is compared only to themselves.

**The everyday version.** Suppose you weigh ten people before and after a week on a new diet. Their weights range from 50 kg to 110 kg, so "average weight" has a huge error bar in both weeks, and the two error bars overlap enormously. But if **every single one of the ten lost between 0.4 and 0.6 kg**, you would be extremely confident the diet did something. You are not comparing a 50 kg person to a 110 kg person; you are comparing each person to themselves. The consistency, not the size, is what produces the small p-value.

That is exactly what happened to specificity here. The improvement is tiny — but it appears to have been tiny *in the same direction for nearly every reader*, and ten readers all moving the same way by a small amount is hard to get by luck.

**Now the second half, which matters more: a small p-value does not make a small effect important.** Convert it. Against the recovered 218 benign cases, +0.50 percentage points is **about 1.1 cases per reader** — roughly **one** benign mammogram out of 218 that a radiologist cleared with AI and would have called back without it. Across all ten readers it is about 11 reader-cases.

So the honest sentence is: *specificity did not get worse, and very slightly and very consistently improved, by about one case in 218.* The honest sentence is **not** "AI significantly improved specificity," even though that is literally true, because "significantly" will be read as "substantially" by almost everyone.

Compare it with the sensitivity gain, which has a similar p-value: +10.38 points on 160 cancers is **about 17 more cancers found per reader.** Same statistical verdict, utterly different clinical meaning — 17 cancers versus 1 false alarm avoided.

**Watch out for:** treating overlapping error bars as proof of no difference (wrong whenever the data are paired), and treating a small p-value as proof of a large difference (wrong whenever the sample is consistent). **The p-value answers "is it real?" The absolute numbers answer "is it worth anything?" You need both, and papers usually print only the first.**

### B. Recovering the numbers the paper did not print — and letting the confidence interval break the tie

The abstract never says how many of the 378 cases were cancer. That number is essential: without it, "sensitivity 88.13%" cannot be turned into cases, and the enrichment cannot be assessed. But it can be recovered, because **a percentage is a fraction of whole numbers, and only some whole numbers produce exactly that percentage.**

The AI's own standalone figures are the way in: sensitivity 92.50% and specificity 72.48%. Searching every possible split of 378 cases for a pair that reproduces both percentages exactly, *and* sums to 378, gives **three** candidates:

- 80 cancers / 298 benign — AI got 74/80 and 216/298
- 120 cancers / 258 benign — AI got 111/120 and 187/258
- 160 cancers / 218 benign — AI got 148/160 and 158/218

All three are exact. The percentages alone cannot distinguish them. **This is the trap, and it is worth naming: a recovery like this is not automatically unique.**

The tie-breaker is the **confidence intervals**, and the reason they work is worth understanding. A confidence interval's width depends on the *denominator* in a way the point estimate does not: 74 out of 80 and 148 out of 160 are the same percentage, but the second is built on twice the data, so its interval is much narrower. The published intervals therefore contain information about the sample size that the percentages do not.

Computing the exact interval each candidate would produce, and comparing all four published bounds:

- 80/298: off by **5.83** percentage points in total
- 120/258: off by **2.50**
- **160/218: off by 0.013**

Not a close call. **The case mix was 160 malignant and 218 benign.** And the same comparison identifies the *method*: exact Clopper-Pearson intervals fit to 0.013 points while the Wilson method is off by 0.95, so the authors used exact intervals — a methodological credit that appears nowhere in the abstract.

**The everyday version.** Someone tells you their team won 92.5% of its games. That could be 37 of 40, or 74 of 80, or 148 of 160 — the percentage alone cannot say. But if they also tell you "and I'm confident the true rate is between 87.3% and 96.1%," that narrow a range can only come from a long season. **The margin of error tells you the sample size even when the headline hides it.**

**Watch out for:** stopping at the first exact fit and assuming it is the only one. Check whether other denominators also fit, and if several do, use the intervals. And if *no* candidate fits well, suspect that the two statistics have different denominators — counted per image rather than per patient, for instance — before suspecting your arithmetic.

### C. LROC-AUC: the version of accuracy that makes you point at the lesion

The headline discrimination measure here is not the ordinary AUC but the **LROC-AUC** — *localization* receiver operating characteristic.

**Ordinary AUC** asks: given one cancer case and one healthy case, how often does the reader rate the cancer as more suspicious? It is a measure of ranking, from 0.5 (coin flip) to 1.0 (perfect).

**LROC-AUC adds a condition: you only get credit if you point at the right place.** Calling "cancer somewhere in this breast" while circling a benign cyst on the opposite side scores as a miss, not a hit.

This is a meaningfully harder test and the right one for mammography, where the output a radiologist produces is not a yes/no but a marked location that determines where a needle goes. It is also why LROC-AUC values look lower than the AUC figures quoted in most AI papers: **0.8943 under LROC scoring is a stronger result than 0.95 under plain ROC scoring**, and the two should never be compared directly.

**The everyday version.** Plain AUC is a metal detector that beeps when there is something buried in the field. LROC-AUC requires it to beep *and* tell you where to dig. The second is the only one that saves you any digging.

Applied here: the readers' LROC-AUC rose from **0.8423 to 0.8943**, a gain of 0.0520 — and the AI on its own scored **0.8249, below the unaided radiologists.** That last fact deserves emphasis, because it is the opposite of the usual AI headline: **the AI is a worse mammogram reader than the humans it helps.** It is nonetheless useful, because the errors it makes are different from theirs. A second opinion does not have to be better than you to be worth hearing; it has to be wrong in different places.

**Watch out for:** comparing an LROC-AUC against a plain AUC as though they were the same scale — they are not, and LROC is always the lower number for the same reader. Also watch for AUC gains quoted without absolute numbers: 0.0520 sounds either large or trivial depending on nothing but the reader's intuition, whereas "17 more cancers out of 160" does not.

## 6. Jargon Translator

**Fully crossed multi-reader multi-case (MRMC) study** — every reader reads every case under every condition. Here: ten radiologists × 378 cases × two conditions (with and without AI). "Fully crossed" is the strong version; a study where different readers see different cases is weaker because reader skill and case difficulty get tangled together.

**Washout period** — a deliberate gap between a reader's two readings of the same case, so they do not remember the first. Usually two to four weeks. Not reported here.

**Counterbalanced order** — half the readers do A then B, half do B then A, so that any effect of simply going second cannot be mistaken for an effect of the treatment.

**Sensitivity** — of the cases that truly had cancer, the share the reader called cancer. The "how many did we catch" number.

**Specificity** — of the cases that truly did not have cancer, the share the reader correctly cleared. The "how many false alarms did we avoid" number.

**LROC-AUC** — accuracy that requires pointing at the right spot, not just saying something is there. See section 5C.

**BI-RADS** — Breast Imaging Reporting and Data System, the standard 0–6 scale radiologists use to grade a mammogram from "normal" to "known cancer." Its accuracy was listed as a primary endpoint here but not reported in the abstract.

**Reference standard** — what counts as truth for scoring. Here it is the agreement of three expert radiologists. Pathology (looking at the actual tissue) is the stronger choice.

**Clopper-Pearson interval** — a way of computing a confidence interval for a percentage that is guaranteed never to be over-confident, at the price of being slightly wide. Also called an "exact" interval. The better choice, and the one this paper used.

**Paired comparison** — comparing each subject to themselves rather than to a different subject. The source of this paper's statistical power. See section 5A.

**Enriched case set** — a deliberately assembled collection with far more disease in it than real life. Necessary for reader studies; must be disclosed, because it makes some statistics untransportable.

**Standalone performance** — how the AI scores with no human involved. Reported here, and worse than the humans.

## 7. What You Can (and Can't) Say

**You can say:** in a well-designed crossed reader study, ten radiologists reading 378 mammograms detected more cancers with AI assistance than the same ten radiologists reading the same cases unaided — about 17 more cancers each out of 160 — without an increase in false alarms, and about 9.6 seconds faster per case.

**You can say:** this is the study design regulators ask for, and this particular result is coherent and plausible.

**You can say:** the AI, used on its own, was a *worse* mammogram reader than the unaided radiologists — lower localization accuracy (0.8249 vs 0.8423) and markedly worse specificity (72.48% vs 81.38%). The paper's own numbers argue for AI as an assistant, not a replacement.

**You cannot say** that AI improves breast cancer *detection* in screening. The case mix was about 42% cancer against roughly 0.5% in real screening, and the study scored readers against three experts' opinions rather than against tissue.

**You cannot say** this shows AI would cut radiologist workload in a clinic, despite the Key Points saying so. 9.6 seconds per case was measured on an enriched set in a reading room, with no account in the abstract of whether the AI's own processing time is included, and with no callback or recall consequences modelled.

**You cannot say** the unaided figure of 77.75% is what radiologists achieve without AI. Half of those reads happened after the same readers had already seen the AI's marks on the same cases.

**You cannot say** whether AI changed BI-RADS categorisation accuracy. It was named a primary endpoint and not reported in the abstract.

**You cannot say** the AI system is or is not the product of the company employing one of the authors. The system is unnamed; this is unresolved, not concluded.

**And a caution about the word in the title:** "a clinical trial study" describes a retrospective reading experiment, and no registration for it could be found in ClinicalTrials.gov or in the Chinese and other WHO registries.

## 8. Bottom Line for Your Life

**If you are going for a mammogram:** this is good news of a modest and real kind. Evidence is accumulating that radiologists who have AI assistance catch more cancers than radiologists who do not, and this is one of the better-built studies saying so. It is not a reason to seek out a clinic advertising AI, and it is not a reason to avoid one. If your clinic uses AI as a second read alongside a radiologist, that is the use this study supports.

**If a clinic offers you an AI mammogram reading instead of a radiologist's:** this paper is evidence against that, from the people who built the study. The AI alone was worse than the humans — it would have called back about 20 more healthy women per 218 to find about 7 more cancers. Ask whether a radiologist reads every image.

**The one habit worth stealing from this analysis:** when you read that something "significantly improved," find out *by how much, in things you can count.* This paper's specificity improvement is statistically about as solid as its sensitivity improvement — both have tiny p-values. One of them is 17 cancers per reader. The other is one case in 218. The statistics cannot tell those apart; only the absolute numbers can, and the absolute numbers are usually the ones left out.

**And the question to ask of any "AI beats doctors" or "AI helps doctors" headline:** *what counted as the right answer?* Here it was three senior radiologists agreeing — which makes this a study about agreeing with experts, a worthwhile thing, but not the same as a study about finding cancer. Whenever a diagnostic study reports accuracy, the reference standard is the first thing to look for and the thing most often glossed.

*This is education, not medical advice. Decisions about mammography screening belong with you and your own doctor.*

## Appendix: full-text attempts, registry search, landmark screen, and status on 2026-12-16

**Full-text attempts, all four failed, listed so the attempt is on the record.**

1. **PubMed Central** — the copyright record returns `pmc_id: null` and `is_open_access: false`, with the statement "© 2026. The Author(s), under exclusive licence to European Society of Radiology." Re-checked today; unchanged from the licence check performed at shelving on 2026-12-14.
2. **Amass BiomedCore**, which indexes optional full text for PubMed/PMC-derived records — the record exists (`AMBC_URU0Au9A6txUflnnhFEDQm0slW1`) and returns `hasFulltext: false`, `fulltext: null`.
3. **Scite `read_fulltext`** — now refuses with "MCP tools require a paid scite plan or an active free trial." **This is a change in tool availability since earlier entries on this list and should be recorded as such**; Scite was previously a working fallback route.
4. **Publisher and DOI resolver** — both fail at DNS (`getaddrinfo ENOTFOUND`), because this environment's network allow-list is empty and permits only MCP servers and package registries. The two addresses tried were the DOI resolver and the conventional Springer article address built from the DOI; **the Springer address is recorded here only as an attempt made, and is NOT offered as a source link, because it never resolved and so could never be confirmed to point at this paper.** **No preprint exists for a clinical reader study of this kind**, so preprint servers were not a plausible route.

The honest conclusion is that the full text is genuinely inaccessible from here and this decode is **final**.

**Registry search — the first time a non-US registry has been reachable in this project.**

The title's "clinical trial study" was treated as a claim to verify. **ClinicalTrials.gov** was searched by condition, intervention and location, returning four Chinese AI-mammography studies, none matching (different institutions, different modalities, different scale). **ChiCTR and the other WHO ICTRP registries** were then searched through a registry database that indexes them — **and ChiCTR searches work, which resolves an open question carried on this list for several weeks** and was recorded as the first thing to test on shelf item (AA). Fifteen ChiCTR breast-AI records were returned and none matches this study.

Two things found along the way strengthen rather than weaken the inference. Comparable reader studies **are** registered — the searches surfaced three registered multi-reader multi-case mammography reader studies from one device manufacturer, a registered pivotal MRMC study supporting an FDA pre-market approval, a registered retrospective multi-reader AI mammography study from 2025, and a registered Chinese "multireader, multicase" breast MRI AI trial. And one registered Chinese reader study specifies **"20 days of elution time"** in its registry record, which is the washout this paper does not mention.

**Verdict: no registration found, in a context where similar studies routinely have one.** A retrospective reader study is not obliged to be registered; the title's wording is what makes the absence worth stating.

**Landmark screen, 2026-12-08 → 12-15 — sixteen records, nothing displaces the queue.**

A search for AI papers indexed as randomised or multicentre studies in the week returned 16 records. Fifteen were off-topic for this list (brain-age in lupus, myocardial flow reference values, white-matter hyperintensities, a self-esteem scale, prosthetic adhesives, carbapenemase inference, parotid tumour segmentation, a rural health kiosk, and several single-centre prediction models), too small, or already assessed.

**One deserves the shelf and has been added as (AE): PMID 43156274**, "Validation of an artificial intelligence-assisted cervical cytology screening system using a nationwide multi-institutional quality assurance data set," *Cancer Cytopathology*. It is the **methodological twin of this entry** — a multi-reader with-and-without-AI study — but it does the three things this paper does not: it **states a 2-week washout**, it **says in its own abstract that the case mix "was deliberately enriched for abnormal categories and does not reflect the prevalence of a consecutive screening population,"** and it labels its own workload projection "a mathematical projection only." Decoding it next to entry 108 is the most instructive pairing currently available on this list.

**Process note.** The 2026-12-15 run of this routine began — the pull, the landmark screen, the registry searches and the full-text attempts were all completed on that date — but the session's worker process restarted mid-run and **no files were written, nothing was committed, and entry 108 was not published on 12-15.** The working tree was verified clean at `bc13cac` before today's run began, so no partial state survived. The analytical work from 12-15 was redone and re-verified today rather than carried over on trust.

**Shelf status: four items after today.** **(AE)** the cervical cytology twin, which **goes next**; then **(AC)** machine learning versus logistic regression for drug-related problems, **(AD)** the LLM exercise-prescription systematic review, and **(AA)** RaDaR. Shelf item **(AB)** ticked. No restock needed for the next two runs.

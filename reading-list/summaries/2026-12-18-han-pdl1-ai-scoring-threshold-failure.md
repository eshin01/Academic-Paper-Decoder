# A regulator-approved AI scored lung cancer slides beautifully on average — and at the cut-off that decides treatment, it was no better than guessing "positive" without looking

**Entry 110 — decoded 2026-12-18**

Han F, Xu S, Lv X, Wang J, Wang L.
"Multi-center pathologist consistency and single-center validation of AI-assisted PD-L1 scoring in NSCLC."
*Annals of Medicine* 2026;58(1):2775171.

5 authors, all at the Department of Pathology, the First Affiliated Hospital and College of Basic Medical Sciences, China Medical University, Shenyang.

**The system under test is named: dInsight P**, a Class II medical device approved by China's National Medical Products Administration (Registration No. 20202210793), **certified specifically for PD-L1 (SP263) tumour proportion score analysis.**

**Verified source links**

- DOI: https://doi.org/10.1080/07853890.2026.2775171
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43177711/
- **Full text (used): https://pmc.ncbi.nlm.nih.gov/articles/PMC13872703/**

**Basis of this analysis: THE COMPLETE FULL TEXT — all 62,674 characters of it, including the full Methods, every table, the discordance analysis, the decision-curve analysis and the limitations section.** This is the first full-text decode in some time, and the difference it makes is the subject of the closing note.

**Link verification basis:** the PMC full text was retrieved directly through the PubMed Central tool and its identifiers block returns PMID 43177711, PMC13872703 and DOI 10.1080/07853890.2026.2775171, with the title and author list matching what is written above. Publisher and resolver hosts remain DNS-blocked here, so the PMC retrieval and the live PubMed record are the verification basis for all three links.

**Why this paper, today.** It was shelved yesterday as the strongest item available and scheduled next deliberately. It is the third consecutive reader-agreement study — after the mammography and cervical cytology entries — and it advances the sequence to its sharpest possible form. Those two asked *does AI help readers?* **This one asks: does an AI that a regulator has already approved actually work at the number that decides whether a patient gets immunotherapy?**

The answer is no, and the authors say so themselves, in their own conclusion, about a device certified for the exact assay in which it failed worst.

## 1. The Gist

Whether someone with advanced lung cancer is offered immunotherapy depends substantially on one number: the **tumour proportion score**, or TPS — the percentage of their tumour cells showing a protein called PD-L1 on the surface. A pathologist looks down a microscope and estimates that percentage. Two cut-offs matter: **1%** and **50%**. Which side of those lines a patient falls on helps determine which drugs they are eligible for.

So this is a counting job with a sharp edge, and software ought to be good at it.

This paper has two halves. **The first** asked how consistent human pathologists are: 38 hospitals across one Chinese province each scored the same nine slides, blinded. **The second** took an NMPA-approved AI system and ran it against two experienced pathologists' consensus on **280 real lung cancer cases.**

The headline result is the one worth carrying away, and it has a shape that recurs constantly in AI papers without usually being caught.

**On the continuous score, the AI looked excellent.** Agreement with the pathologists on the raw percentage was high — an intraclass correlation of 0.83, which by convention is "almost perfect."

**At the cut-offs that decide treatment, it fell apart.** In **SP263 — the assay it is actually certified for — specificity at the 1% threshold was 4.8%.** Of 21 cases the pathologists called PD-L1-negative, the AI called **20 of them positive.**

And here is the sentence that makes it concrete. At that threshold, in its intended-use assay, **the AI's results differ from simply declaring every single case positive without looking at it by exactly one case in each cell of the table.** Calling everything positive would have produced 102 true positives and 21 false positives. The AI produced 101 and 20. It bought one correct negative and paid for it with one missed positive.

The authors ran a formal decision analysis and reached the same conclusion: at the 1% cut-off, AI triage and "treat everyone as positive" were, in their words, "close to indistinguishable."

## 2. Study Snapshot

**Component 1 — multi-centre pathologist consistency.** 38 tertiary hospitals in Liaoning province. Each independently scored the **same nine digital whole-slide images** — three stained with each of three antibody clones (22C3, SP263, E1L3N) — blinded to the reference standard and to each other, all using identical viewing software. Reference standard: consensus of a ring assessment by five pathologists accredited by the provincial quality-control centre. **The authors state explicitly that this component "was not intended as external validation of the AI system."**

**Component 2 — single-centre AI validation.** **280 NSCLC cases** from one hospital, 2021–2025: **215 small needle biopsies and 65 surgical resections**; 157 stained with 22C3 (Dako platform) and 123 with SP263 (Ventana platform). Reference standard: two experienced pathologists scoring independently and blinded to each other, to the AI, and to the antibody clone, with a third senior pathologist resolving disagreements.

**Crucially, 157 of the 280 cases — 56% — were 22C3, which for this device is off-label.** The authors label it "exploratory off-label cross-assay use" throughout and never blur the distinction.

**What was measured.** Agreement on the continuous TPS (intraclass correlation) and on the three-category classification (<1%, 1–49%, ≥50%) using **quadratically weighted Cohen's kappa as the pre-specified primary measure**, with linear and unweighted kappa as pre-specified sensitivity analyses. Then sensitivity, specificity, predictive values, accuracy and balanced accuracy **at the 1% and 50% thresholds**, with 95% confidence intervals. Then a decision-curve analysis. Then a structured analysis of what went wrong in each discordant case.

**Headline findings.**

- **Human consistency:** overall qualification rate 92.1% (105 of 114 hospital-assay assessments). Continuous agreement with the reference ICC = 0.996. **But categorical agreement by hospital was far weaker: 11 of 38 hospitals in the "almost perfect" kappa band, 15 substantial, 8 moderate, and 4 in the weak band with no statistical significance at all.**
- **One slide, case 7, had categorical accuracy of 18.42%** — about 7 of 38 hospitals correct.
- **AI continuous agreement:** ICC 0.83 (95% CI 0.79–0.86).
- **AI categorical agreement:** quadratically weighted kappa 0.667 (0.595–0.738); **unweighted kappa 0.52.**
- **Overall concordance 71.07% (199/280).**
- **At 1%, overall:** sensitivity 91.4%, **specificity 53.5%**.
- **At 1%, SP263 (intended use):** sensitivity 99.0%, **specificity 4.8% (95% CI 0.8–22.7%)**, balanced accuracy 51.9%.
- **At 50%, 22C3 (off-label):** **sensitivity 48.7%** — 20 of 39 genuinely high-expressing cases pushed below the threshold.
- **Discordance was U-shaped across expression level:** 46.5% at <1%, 15.6% at 1–49%, 36.5% at ≥50%. **The AI is most accurate exactly where the decision does not hinge, and least accurate at both decision points.**
- **Discordance higher in surgical resections (40.0%) than biopsies (25.6%)**, adjusted odds ratio 3.10 (1.56–6.16).
- **Error causes:** tumour identification errors in 85.2% of the 81 discordant cases.

**Funding and conflicts.** Not stated in the retrieved text. **The authors do state that the system's "internal architecture, training-data composition, preprocessing and decision-making logic are proprietary and were not disclosed to the researchers."**

## 3. How Strong Is This Evidence? (Grade 5 out of 5 — the first in 110 entries, and the reasons are specific)

This list has handed out 4s and been stingy about it. This paper gets the first 5, and it is worth being precise about what that does and does not mean, because the study has real limitations and the authors name all of them.

**It does not mean "big study with definitive results."** It is a single-centre validation of 280 cases, plus a nine-slide external quality assessment. By size alone it would not stand out.

**It means: every conclusion this paper draws is fully supported by data it shows you, the limitations are stated more completely and more precisely than I could state them from outside, and the central finding is robust precisely because it is a large failure rather than a small benefit.**

Specifically:

**Every number reconciles.** I reconstructed all six confusion matrices from the published sensitivity and specificity figures and recomputed the predictive values, accuracy and balanced accuracy independently. **All 24 derived quantities matched the published table to within 0.05 percentage points.** The error-attribution counts also reconcile: the class percentages sum to 175.3% of 81 cases, which is exactly the 142 attributions reported for a framework where one case can receive several. In 110 entries this is the first paper where I have been able to verify every cell and found no discrepancy anywhere.

**The primary measure was pre-specified and it is the right one.** Quadratically weighted kappa as primary, linear as sensitivity analysis, unweighted "for comparability with earlier studies" — and all of them reported, including the least flattering.

**The paper argues against its own best number.** It reports ICC 0.996 in the human component and then writes that this "should not be interpreted as evidence of near-perfect clinical performance," and that "an ICC close to 1 can arise even when clinically consequential errors occur at the 1% and 50% boundaries." A paper warning you not to be impressed by its own headline statistic is rare.

**It tests the obvious fix and reports that it fails.** The natural response to threshold errors is "have a pathologist review the borderline cases." They defined such a band and measured it: reviewing scores within 0–2% and 48–52% would have caught **64.6% of threshold-crossing discordances at the cost of reviewing 42.1% of all cases** — and when the band is defined on the AI score, which is the only version available at triage, it caught just **32.9%**. Their conclusion: "selective review of borderline scores alone is therefore not a sufficient safeguard."

**It discloses a conflict most papers would never mention.** The system is proprietary, so the authors state plainly that **"whether any cases from this institution had been used in the development, training, or regulatory validation of the system could neither be confirmed nor ruled out."** That is an admission of possible training-set contamination that nobody forced them to make.

**It refuses to overclaim its own mechanism.** The error patterns are called "hypotheses generated by post-hoc inspection of algorithm output rather than demonstrated mechanisms." The attribution analysis is labelled **"structured expert judgment rather than objective measurement"** because inter-rater reliability could not be computed. The reviewers are described as having a **"limited blind rather than a fully blinded assessment"** because they knew each case was discordant.

**It distinguishes decision-analytic utility from clinical benefit.** Net benefit "reflects decision-analytic utility relative to the reference classification rather than clinical benefit," because treatment and outcome data were unavailable. The review strategy is called "an idealized decision-analytic construct" and "an upper bound on what a real review workflow could achieve."

**It even notes that its reference standard is not truth.** "AI–reference discordance should not necessarily be interpreted as unequivocal AI error, since the reference labels themselves carry uncertainty, particularly for cases near the clinically relevant 1% and 50% thresholds."

**What a 5 still does not buy you.** Single centre, one scanner, one set of laboratory batches — which the authors call "the principal limitation." The SP263 specificity rests on 21 reference-negative cases, so its interval runs 0.8% to 22.7%; the authors say the magnitude "requires confirmation in a larger series, although the direction of the effect is unambiguous," which is exactly right. The nine-slide panel cannot grade institutions. The review bands were defined after the data were analysed, and they say so.

**A 5 means: believe this device fails at the 1% threshold, believe the mechanism is systematic over-calling rather than noise, and do not extrapolate the precise numbers to other hospitals, scanners or AI systems.** The finding that generalises is not "4.8%" — it is **"continuous agreement does not imply threshold agreement, and the threshold is where the decision lives."**

## 4. The Editor's Concerns

Because the authors pre-empted most of what I would normally raise, the useful criticisms here are narrower and sharper than usual.

**First, and it is the only real internal inconsistency: the conclusion's opening clause uses the metric the paper spends pages warning against.**

The paper's conclusion begins: "pathologist agreement was high in a nine-slide provincial reader-consistency assessment." The abstract says "Human agreement was high."

But "high" there is the ICC framing. The paper itself demonstrates that the ICC is the wrong lens — and its own categorical data say something less comfortable. **Twelve of 38 hospitals (32%) achieved only moderate or weak categorical agreement with the reference standard, and four of those were weak with p-values above 0.05, meaning their agreement was not distinguishable from chance.** Thirty-two percent of participating tertiary hospitals being moderate-or-worse at assigning the category that decides treatment is not obviously "high agreement."

And **case 7 is the sharpest illustration: 18.42% categorical accuracy, meaning roughly 31 of 38 hospitals got it wrong.** With three categories, random guessing would score around 33%. **Doing substantially worse than chance is not noise — it means the slide pulled nearly everyone the same wrong way**, which is a systematic interpretive trap rather than imprecision. The paper notes case 7 was difficult but does not draw out that it performed worse than guessing, and the conclusion's "agreement was high" sits awkwardly beside it.

To be fair, the body of the paper does report the kappa distribution honestly and does call the per-assay rates "descriptive results for this panel rather than robust estimates." The criticism is confined to the summary sentences, which are the ones that get quoted.

**Second: 56% of the validation cohort was off-label, and the framing of the 50% threshold depends on that.**

The conclusion pairs two failures: specificity 4.8% at 1% in SP263, and sensitivity 48.7% at 50% in 22C3. **These are not equivalent findings.** The first is in the assay the device is certified for — a failure in intended use. The second is in an assay the device was never approved for, which the authors correctly call "exploratory off-label cross-assay application."

A reader skimming the conclusion could come away thinking the device fails at both thresholds. **In its intended-use assay it performed well at 50%** — sensitivity 80.0%, specificity 98.9%, balanced accuracy 89.4%. The device's demonstrated intended-use problem is specifically and only the 1% cut-off.

The paper is scrupulous about this distinction everywhere in the body, and the conclusion does label the 22C3 group "exploratory." But presenting the two numbers in one breath invites a conflation the data do not support, and the honest headline is narrower and still damning: **a device certified for SP263 cannot identify SP263-negative cases.**

**Third: the 4.8% specificity is both a threshold artefact and a real over-estimation — and separating those two readings matters.**

My pre-registered question for this paper was whether 4.8% specificity simply means the AI calls nearly everything positive, which would make it a calibration artefact rather than a model failure. The full text answers it, and the answer is **both, which is worse than either alone.**

It is a threshold artefact in the sense that sensitivity is 99.0% — the AI is indeed calling almost everything positive at this cut-off. But the paper reports where it put those cases, and they are not hovering at the line. Of the 21 pathologist-negative SP263 cases, the AI assigned 1 case below 1%, 1 at 1–2%, 9 at 2–5%, 6 at 5–10%, and **4 at 10% or above**, with a median signed error of **+4.73 percentage points** and a maximum of **+16.8**. **Nineteen of the 20 false positives scored 2% or higher.**

So the AI does not merely lack calibration at the boundary; it assigns genuinely elevated scores to tissue containing essentially no PD-L1 expression. **A pure calibration problem could be fixed by moving the threshold. This cannot**, because the negative cases are distributed across the same range as genuinely low-positive cases. The authors make precisely this point: the errors "are not marginal rounding effects but substantial upward reclassifications."

**Fourth: adjustment made the specimen-type association stronger, and the mechanism is worth naming.**

The univariable odds ratio for discordance in surgical resections versus biopsies is 1.94 (1.08–3.47). After adjustment it is **3.10 (1.56–6.16)** — about 60% larger.

Associations usually shrink on adjustment, so growing is worth explaining. The explanation is available in the paper's own numbers: resections were 16.6% of the 22C3 group but 31.7% of the SP263 group (p = 0.003), and SP263 trends toward *less* discordance (adjusted OR 0.59). **So assay membership was partly masking the specimen effect: resections were concentrated in the assay that did better, and controlling for assay unmasks a larger specimen effect.** This is classical suppression, and it means 3.10 is the more trustworthy estimate.

The paper reports both odds ratios and the correlation between specimen type and assay, so everything needed is present. **It simply does not name the mechanism**, and a reader seeing an association grow after adjustment is entitled to wonder whether the model is unstable rather than revealing. It is revealing, here.

**Fifth: the nine-slide panel cannot carry the weight its qualification rate implies.**

The "qualification rate" of 92.1% rests on a rule that a hospital passes an assay if **at least 2 of 3 cases** match the reference. With three cases, one slide decides a pass. The authors say this outright. But 92.1% is a reassuring-sounding number attached to a very lax bar, and the per-assay figures — 100% for SP263, 86.84% for 22C3 — invite comparisons that three slides cannot support. The ICC confidence interval in Table 1 shows the problem at its starkest: **the 22C3 pilot ICC is 0.59 with a 95% interval of −0.98 to 0.99**, an interval spanning essentially the entire range the statistic can take.

**Sixth, minor but worth recording: there are copy-editing errors in the published text.** The retrieved full text contains garbled duplicate percentages ("30.1%30.9%", "93.37%97.4%"), "1QR" for IQR, "dose not" for "does not", and "byadjustment". None affects the findings — 25/81 is 30.9%, and the figures reconcile — but in a paper this careful they are conspicuous, and they suggest the copy-editing did not match the analysis.

## 5. Statistics Spotlight

Three ideas. The first is the most important thing in this entry and has not appeared in this series before.

### A. Agreeing on the number is not agreeing on the decision — ICC versus kappa

This paper is the cleanest demonstration imaginable of a trap that sits underneath an enormous number of "excellent agreement" claims.

**Two statistics, same data.** The **intraclass correlation (ICC)** measures agreement on a continuous value — here, the raw TPS percentage. **Cohen's kappa** measures agreement on a category — here, <1%, 1–49%, or ≥50% — after discounting the agreement you would expect from chance alone.

In this study, on identical cases:

- **ICC = 0.83** — conventionally "almost perfect."
- **Unweighted kappa = 0.52** — conventionally "moderate."

And in the human component the gap is even wider: **ICC with the reference standard of 0.996**, while a third of hospitals sat in the moderate or weak kappa bands.

**Why can these disagree so violently?** Because the ICC is rewarded by spread and the kappa is punished by boundaries.

Imagine scoring essays 0–100 where a pass is 50. Two markers who agree within a point or two on every essay across the whole range will have a superb correlation. But for the handful of essays sitting at 49 and 51, a one-point disagreement flips pass to fail. **The correlation is computed over all the essays, most of which are nowhere near the line. The pass/fail agreement is decided entirely by the ones that are.**

Now make it concrete with this paper's actual numbers. A case the pathologist scores at 0% and the AI scores at 5% barely dents an ICC computed across cases spanning 0% to 100% — a five-point error is nothing against that range. **But it moves the patient from "PD-L1 negative" to "PD-L1 low-expression," which is the entire clinical question.** Nineteen of the AI's twenty false negatives-turned-positive were exactly this: small absolute errors with categorical consequences.

**The general rule, and it is the one to carry away: the ICC is inflated by the range of the cases you chose to include.** A validation set deliberately spanning 0% to 100% will produce an impressive ICC almost automatically, because the statistic is essentially asking "can you tell a 5% case from a 90% case?" — which is easy. The hard question is "can you tell a 0.8% case from a 1.2% case?", and only the categorical statistic asks it.

The authors state this themselves, twice, which is why they get the grade they do: "a high ICC can arise when cases span a wide TPS range even when clinically consequential errors occur at the 1% and 50% boundaries."

**Watch out for:** any paper reporting correlation, R², or ICC as its headline agreement measure when the clinical use of the measurement involves a cut-off. **Ask for agreement at the cut-off, not agreement on the scale.** If a paper gives you only the correlation, it has answered an easier question than the one you need. A related tell: "excellent correlation with the reference method" in a validation study is frequently a sentence about the breadth of the sample rather than the quality of the method.

### B. Comparing a test against doing nothing at all — the treat-all benchmark

The most quietly devastating analysis in this paper is a comparison most studies never make: **the AI against the strategy of skipping the test entirely and calling every case positive.**

At the 1% threshold in the intended-use SP263 group, with 102 reference-positive and 21 reference-negative cases:

- **Call everything positive without looking:** 102 true positives, 21 false positives, 0 false negatives, 0 true negatives.
- **The AI:** 101 true positives, 20 false positives, 1 false negative, 1 true negative.

**The AI differs by exactly one case in each cell.** It correctly identified one negative case, and in exchange it missed one positive case.

**Why this benchmark matters so much.** When a disease or a marker is common in your sample — here, 83% of cases were reference-positive at the 1% cut-off — **a test can achieve impressive-looking accuracy by doing almost nothing.** The AI's accuracy at this threshold was 82.9%, which sounds respectable. Calling everything positive would have given 102/123 = **82.9%**. Identical.

This is why **balanced accuracy** — the average of sensitivity and specificity — is the honest summary here, and why the paper reports it: **51.9%**, against the 50% you would get from a coin flip.

**The everyday version.** A smoke alarm that beeps constantly has perfect sensitivity: it never misses a fire. Its accuracy in a building that burns down often might even look good. But it carries no information, because its output does not depend on its input. **The question for any test is not "how often is it right?" but "how much better is it than the best thing I could do without it?"** — and the best thing you can do without any test is always to guess the commonest answer.

The paper's decision-curve analysis formalises this and finds the curves for AI triage and treat-all cross at a threshold probability of 50.0% for SP263 — meaning that across the whole plausible range of how much you care about false positives versus false negatives, the two strategies are essentially interchangeable.

**Watch out for:** accuracy figures quoted without the prevalence of the outcome. **Always compute what you would score by guessing the majority class** — the "no-information rate." If the reported accuracy is close to it, the number is about the sample, not the test. And be alert that enriched validation sets, which are necessary for other reasons, make this trap worse rather than better.

### C. Testing whether your own safeguard would work

A short lesson, but it is the single most unusual thing this paper does and it is worth naming as a standard.

Having found that the AI misclassifies cases at the thresholds, the obvious mitigation is: let the AI triage, but have a pathologist review anything close to a cut-off. Nearly every paper in this position would propose exactly that in its discussion and stop.

**These authors measured it.** They defined a band around each threshold and counted how many threshold-crossing errors it would actually catch:

- Band on the **pathologist's** score (0–2% and 48–52%): caught **53 of 82** threshold-crossing discordances, **64.6%**, requiring review of **118 of 280 cases (42.1%)**. That works out to **2.2 cases reviewed per consequential error found.**
- Band on the **AI's** score — which is the only version available in practice, since at triage you do not yet have a pathologist's number: caught just **27 of 82, 32.9%**, at a workload of 25.4%.
- And in the off-label 22C3 group, the review window would cover **49.0% of all slides** — so, as the authors put it, "reviewing them removes the workload advantage that motivates triage."

**The conclusion they draw is that their own proposed safeguard does not work.** That is what distinguishes a proposal from a finding.

**The everyday version.** Suppose your spell-checker misses errors, and you propose to fix it by re-reading any sentence the checker flags as uncertain. Before adopting that, you should check two things: what fraction of the actual mistakes sit in flagged sentences, and how many sentences you would have to re-read. If the answer is "two-thirds of mistakes, and you re-read half the document," you have not built a safeguard — you have rebuilt proofreading.

**Watch out for:** discussion sections that propose a human-in-the-loop fix without quantifying its capture rate or its workload. **"A clinician will review borderline cases" is an assertion until someone counts.** The two numbers to demand are what proportion of consequential errors the review window catches, and what proportion of cases it sends for review — and note that the window must be defined on the *AI's* output, because that is all you have at the moment of triage.

## 6. Jargon Translator

**PD-L1** — a protein on the surface of some tumour cells that switches off attacking immune cells. Drugs that block it can release the immune system against the cancer.

**Tumour proportion score (TPS)** — the percentage of viable tumour cells showing PD-L1 staining on the membrane. The number that guides immunotherapy eligibility, with cut-offs at 1% and 50%.

**Immunohistochemistry (IHC)** — staining a tissue slice with antibodies so a specific protein shows up as colour under a microscope.

**22C3, SP263, E1L3N** — three different antibody clones used to stain for PD-L1, on three different machine platforms. **Broadly harmonised but not interchangeable**, differing in staining intensity. This AI is certified for SP263 only.

**Whole-slide image (WSI)** — a glass slide scanned at high resolution into a digital file. Here, scanned at 40× with 0.25 micrometres per pixel.

**Intraclass correlation (ICC)** — agreement on a continuous number. **Inflated when the cases span a wide range.** See section 5A.

**Cohen's kappa** — agreement on categories, corrected for the agreement chance alone would produce. **Weighted kappa** gives partial credit for being one category off rather than two; **unweighted kappa** gives none.

**Balanced accuracy** — the average of sensitivity and specificity. The honest summary when one group vastly outnumbers the other; 50% is the coin-flip value.

**Specificity** — of the cases that are genuinely negative, the share correctly called negative. **4.8% here means 1 of 21.**

**Decision-curve analysis** — a method that asks which strategy gives the most "net benefit" across a range of assumptions about how much worse a false positive is than a false negative.

**Propensity score matching** — pairing cases across two groups so measured characteristics are balanced. Used here only as a sensitivity analysis, and it changed nothing.

**Suppression** — when one variable masks another's association, so adjusting for it makes the second association *larger*. See the fourth concern.

**NMPA** — China's National Medical Products Administration, the regulator that approved this device.

## 7. What You Can (and Can't) Say

**You can say:** an AI system approved by China's drug regulator for PD-L1 scoring, tested on 280 lung cancer cases at the institution using it, agreed well with pathologists on the raw percentage (ICC 0.83) but only moderately on the categories that decide treatment (unweighted kappa 0.52).

**You can say:** in the assay it is certified for, its specificity at the 1% cut-off was 4.8% — it called 20 of 21 PD-L1-negative cases positive — and at that threshold it performed essentially identically to declaring every case positive without examining it.

**You can say:** the errors were not rounding at the boundary. The median overestimate on negative cases was 4.73 percentage points, with four cases pushed to 10% or above.

**You can say:** the authors' own conclusion is that AI-derived TPS values used for treatment stratification require pathologist confirmation, and that reviewing borderline scores is not a sufficient safeguard.

**You cannot say** these exact numbers apply to other hospitals, scanners, laboratories or AI systems. Single-centre, one scanner, no external validation — which the authors call the principal limitation.

**You cannot say** the device fails at the 50% threshold in intended use. In SP263 at 50% it performed well (sensitivity 80.0%, specificity 98.9%). **The 48.7% sensitivity figure comes from off-label use of a different assay.**

**You cannot say** the 4.8% specificity is precisely estimated. It rests on 21 negative cases and its confidence interval runs from 0.8% to 22.7%. **The direction is unambiguous; the magnitude is not.**

**You cannot say** why the AI errs as it does. The architecture and training data are proprietary and were withheld from the investigators, who state that they cannot rule out that cases from this very institution were used to develop or validate the system.

**You cannot say** that human pathologist agreement was straightforwardly "high," despite the conclusion's phrasing. A third of participating hospitals showed only moderate or weak categorical agreement, and one slide was scored correctly by about 7 of 38 hospitals.

**You cannot say** anything about patient outcomes. No treatment or follow-up data exist in this study, and the authors say the decision analysis "describes decision-analytic behavior under explicit assumptions rather than clinical benefit."

## 8. Bottom Line for Your Life

**If you or someone close to you has non-small-cell lung cancer and PD-L1 testing is being discussed:** the result that guides immunotherapy eligibility is a human judgement about a percentage, and it is less certain than a single number suggests — especially near 1% and 50%. That is true of pathologist reading too, as the first half of this study shows. **A reasonable question to ask is whether the score was close to a cut-off, and if so whether a second pathologist looked.** Software is increasingly involved in producing these numbers, and on this evidence it should not be producing them alone.

**If you are told a medical AI is "regulator-approved":** this paper is the clearest available demonstration that approval is not the same as working. The device here is properly certified for the exact assay in which it failed worst. **Approval means a system met a regulator's requirements at a point in time; it does not mean it performs well at the specific decision point your care depends on**, and it does not mean anyone has checked it at your hospital, on your scanner.

**The habit worth stealing — and it generalises far beyond medicine:** when something is praised for "agreeing closely" or "correlating strongly" with a trusted standard, ask whether the decision it feeds is a **number** or a **threshold**. If a cut-off turns the number into an action — pass or fail, treat or don't, approve or decline — then **agreement on the scale is not the relevant question, and it is usually the flattering one.** A model can track a quantity beautifully across its whole range and still get the boundary wrong on most of the cases that sit near it. Those are the only cases where the decision was ever in doubt.

**And the second habit, which this paper teaches by example:** before accepting that a test helps, work out what you would get by doing nothing clever at all — by always guessing the commonest answer. Here, that benchmark scored 82.9% accuracy and the AI scored 82.9%. **The question is never "how often is it right?" It is "how much better is it than the obvious thing I could have done instead?"**

*This is education, not medical advice. Decisions about cancer treatment and biomarker testing belong with you and your own oncologist.*

## Appendix: what the full text changed, landmark screen, shelf decisions, and status on 2026-12-18

**What the full text changed, and it is the most important process note this list has recorded.** This is the first full-text decode in some time, and the contrast with the two preceding abstract-only entries is stark enough to state as a finding in its own right.

**From the abstract alone, I had written five pre-registered questions for this paper. The full text answered all five, and in three cases the answer reversed the criticism I had prepared.** The abstract gave "specificity at the 1% threshold was only 4.8%" and nothing about what the AI actually scored those cases, so my first question — is this merely a threshold artefact? — could not be answered and would have had to be published as an open doubt. The full text contains the exact distribution (1 case at 1–2%, 9 at 2–5%, 6 at 5–10%, 4 at ≥10%, median +4.73 points) and settles it decisively. My second question — Bland-Altman or only correlation? — turned out to be the wrong question: **the authors had already diagnosed the continuous-versus-threshold problem themselves, in their own Methods, more precisely than my question posed it.** My fourth question, about whether the expert-consensus reference standard was treated as truth, was pre-empted by an explicit caveat in their Methods. **Entries 108 and 109 were each marked down for things the full text might well have resolved; this entry shows how often that is the case.** The practical lesson: **an abstract-only decode should state not only that the full text was unavailable but which specific criticisms are therefore unresolvable, because a criticism that a Methods section would have answered is a criticism about access, not about the study.**

**Verification performed.** All six threshold-performance rows of Table 4 were reconstructed from the published sensitivity and specificity, and PPV, NPV, accuracy and balanced accuracy recomputed independently; **all 24 derived values matched to within 0.05 percentage points.** The error-attribution percentages were checked against the reported 142 attributions over 81 cases (175.3%, exact). The treat-all comparison, the suppression mechanism behind the specimen-type odds ratio, and the case-7 worse-than-chance observation were derived here and are not stated in the paper.

**Landmark check, 2026-12-11 → 12-18 — thirty-six records, a large week; nothing displaced today's paper, TWO earned the shelf and one is recorded as a watch item.** Eight had been assessed in previous screens. A targeted high-impact-venue search returned nine records, of which **PMID 43199585** (IDPFold2 protein conformational ensembles, *Nature*) was **declined by subject** — basic structural biology, not clinical medical AI — and **PMID 43173054** (visual AI in medical performance assessment, *Lancet Digital Health*) **declined by genre** as a Viewpoint. Two were shelved as **(AI)** and **(AJ)**, set out in their shelf entries. **PMID 43180403 is recorded but not shelved: it is an Author Correction to "GPT-4 assistance for improvement of physician performance on patient care tasks: a randomized controlled trial" in *Nature Medicine* — a correction to a prominent AI RCT. A correction is not decodable on its own, but what it corrects matters, so it is added to the watch list: if the corrected article proves to have changed a reported result, the original is a strong future candidate.**

**Shelf decision — the pre-registered drop was executed.** Yesterday's entry recorded, in advance, that **(AC)** (machine learning versus logistic regression for drug-related problems, 835 patients, 167-case test set) and **(AH)** (the same lesson on 31,727 participants with site-held-out external validation) teach the same thing, and that **if shelf pressure ever required dropping one, (AC) should go.** Adding two items today creates exactly that pressure. **(AC) has therefore been removed from the shelf as planned rather than left to age**, and the removal is recorded here so that a future run does not mistake it for an oversight. This is the first time a pre-registered editorial decision on this list has come due and been honoured, which is the point of making them in advance.

**Shelf status: SEVEN items, which is too many and should be worked down before any further additions.** Order: **(AG)** the anaesthesia non-inferiority trial with the self-declared retrospective ChiCTR registration, which **goes next** and whose registry record should be retrieved first; then **(AI)**, **(AJ)**, **(AH)**, **(AD)** and **(AA)**. **No restock for several runs.**

**Watch items.** PM Heart (protocol PMID 42893738), quarterly. NCT04832594 (ScreenTrustMRI, entry 94). NCT06281769 (PCAVISION, entry 103). NCT06805162 (I-ReductAI, entry 105 — prespecification question UNRESOLVED). NCT04405557 (PREDICT, entry 107). PMID 43147260 (entry 108 — whether a PMC copy, a registration or the BI-RADS primary endpoint appears). PMID 43156274 (entry 109 — whether the AI's specificity and absolute discordance counts are reported anywhere). **PMID 43180403, NEW TODAY — the GPT-4 RCT correction, to check what was corrected.** **PMID 43126993** (ORacle, entry 96) — next check 2027-03-17. **PMID 43177711 (entry 110), NEW TODAY, quarterly — whether an independent multi-centre validation of dInsight P appears, which is what the authors themselves call for.**

# AI-drafted replies matched the nurses — and both scored under 4 out of 5 on safety

**Entry 106 — decoded 2026-12-13**

Moura Junior V, Hadar PN, Gallani S, Donahue MA, Habib M, Alsaadi Y, Kobaissi H, Samal L, Banister G, Mishuris R, Park ER, Sylvia LG, Moura LMVR.
"A blinded randomized non-inferiority evaluation of artificial intelligence-generated replies to patient-portal messages in adult neurology."
*Journal of the American Medical Informatics Association (JAMIA)* 2026 Nov 30.

Clinical Trials Network and Institute, Department of Psychiatry, Department of Neurology, Dauten Center for Bipolar Treatment Innovation and Department of Nursing, Massachusetts General Hospital, Harvard Medical School; Department of Medicine, Brigham and Women's Hospital; Harvard Business School; Harvard T.H. Chan School of Public Health.

**Verified source links**

- DOI: https://doi.org/10.1093/jamia/ocag196
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43109142/
- Journal full text: **not available.** No PubMed Central copy exists. The copyright statement reads "© The Author(s) 2026. Published by Oxford University Press on behalf of the American Medical Informatics Association. **All rights reserved**," and the licence type is recorded explicitly as "All rights reserved."
- Pre-registration: **no identifier could be found, and none is given.** See below.

**Basis of this analysis: the structured abstract only, and this decode is FINAL** — there is no future date on which a free full text is expected. Licence re-confirmed today.

**Link verification basis:** the DOI and PMID were confirmed against the live PubMed record today. Publisher and resolver hosts are DNS-blocked in this environment, so live-record verification is the basis for the DOI, as the standing rule permits.

**On the pre-registration, which matters because it is the paper's main methodological selling point.** The abstract describes a "pre-registered evaluation" and a "pre-registered primary endpoint," but **gives no registration identifier of any kind** — no ClinicalTrials.gov number, no OSF link, no AsPredicted reference. I searched ClinicalTrials.gov and found nothing, which is unsurprising for a rating study rather than an interventional trial; the likely homes for such a registration are OSF or AsPredicted, both of which are unreachable from this environment (established on 2026-12-04 and 2026-12-06). **So the prespecification is asserted and cannot be verified** — the opposite of entries 94, 103 and 105, where a registry supplied a primary source no paywall controlled.

## Why this paper was chosen

This was shelf item (Z), shelved on 2026-12-09 specifically as **the positive counterpart to entry 98.** That paper claimed its model performed "on par with senior radiologists" with no prespecified margin, no reader count, no cases per reader, no interval on the difference and no power statement — a parity claim stripped of every piece of parity's apparatus. **This paper has the apparatus, in the abstract: a prespecified margin, a named endpoint, blinded raters, randomised assignment, three margins of increasing strictness, and the correct statistical test for equivalence.** It is a demonstration of what the machinery looks like when someone uses it.

Using it well, it turns out, is not the same as clearing a high bar.

## 1. The Gist

Patients now message their doctors through online portals, in volumes that clinicians cannot keep up with, and the backlog is a well-documented cause of burnout. Could a large language model draft the replies?

This team took 25 real (anonymised) neurology portal messages, each already answered by a nurse, and had an AI system write a second reply to each. Then 70 clinicians rated both replies — without being told which was which — on clarity, safety, usefulness and overall quality.

**The AI drafts scored essentially the same as the nurses' replies.** Across four dimensions the gaps were never larger than 0.04 points on a 5-point scale, and three of the four slightly favoured the AI. By the study's prespecified standard, the AI was declared non-inferior.

There is a second reading of the same numbers that the paper does not offer. **On safety, usefulness and overall quality, both the AI replies and the nurses' replies scored below 4 out of 5** — the nurses managed 3.82 on safety and 3.73 on quality. The AI matched the humans. The humans were being marked at about three and three-quarters out of five.

## 2. Study Snapshot

- **Study type:** A **blinded, randomised non-inferiority rating study.** Not a clinical trial — no patient received an AI-written reply, and no patient outcome was measured. Clinicians rated text.
- **Where it sits on the evidence ladder:** Middle, and lower than the word "randomised" suggests. The randomisation allocated *scenarios to raters*, not treatments to patients. This is a well-controlled measurement of expert opinion about drafts, which is a legitimate early step and is not evidence about care.
- **n (raters):** **120 clinicians invited, 70 contributed ratings — 58.3% participation.**
- **n (material):** **25 paired scenarios.** Each rater was randomly assigned 10 of the 25.
- **n (ratings):** **2,350 paired ratings.** Note that 70 raters × 10 scenarios × 4 dimensions would be 2,800, so **about 16% of the expected ratings are missing** — and 2,350 is not divisible by 4, so the gaps are not whole raters or whole scenarios dropping out cleanly.
- **Where the messages came from:** De-identified adult-neurology portal messages dated **2016–2020**, at a single centre.
- **What was compared:** An AI reply from a "modular multi-agent workflow" running on an institutional Azure OpenAI tenant, against **the nurse's actual reply** to the same message.
- **Main outcome:** The prespecified primary endpoint was **non-inferiority in the proportion of ratings of 4 or more out of 5**, with a **10-percentage-point margin.** Supplementary analyses used two one-sided tests at **±0.5** and **±0.2** points.
- **Results:** clarity 4.18 (AI) versus 4.22 (nurse); safety 3.85 versus 3.82; utility 3.83 versus 3.82; quality 3.76 versus 3.73. Non-inferiority confirmed on all four dimensions (all p < 0.001), with equivalence at ±0.2 (all p ≤ 0.004, 95% intervals within ±0.18).
- **A separate finding worth noting:** among **53 raters who answered perception items**, mean comfort with integrating the system was **3.34 out of 5 (SD 1.06)** — just above the midpoint.
- **Funding and conflicts of interest:** **Not reported in the material available.** Neither statement appears in the retrieved record.

## 3. How Strong Is This Evidence? (Grade 3 out of 5 — the right machinery, pointed at a low bar, reported thinly)

**Grade: 3/5 — moderate.**

**What makes this worth reading is the method.** The endpoint was named in advance. The margin was set in advance. The raters were blinded to which reply was which. Scenario assignment was randomised. Three margins of increasing strictness were tested rather than one convenient one. The correct test for equivalence was used — two one-sided tests, which is the right tool and not the "no significant difference" shortcut. The analysis accounted for the fact that the same rater produced many ratings. **Entry 98's parity claim could not be assessed at all for want of exactly these things; this one can be assessed, and that is a real contribution.**

**Three things hold it to a 3.**

**First, the bar is low, and the paper does not say so.** The conclusion is that AI replies "matched nurse-authored reply quality." They did. But the nurse replies scored **3.82 out of 5 on safety and 3.73 on quality** — below 4 on three of the four dimensions. **Non-inferiority is always non-inferiority *to something*, and the something here was rated under four out of five on safety by the clinicians' own panel.** The primary endpoint was the proportion of ratings at 4 or above, and with means in the 3.7–4.2 range a substantial share of replies in *both* arms must have fallen below it — which means a substantial share of real nurse replies were judged inadequate too. That is an interesting finding about portal messaging, and it is not drawn out.

**Second, the primary endpoint's own numbers are missing.** The registered primary analysis was a comparison of proportions with a 10-point margin. The abstract reports **no proportions, no difference, and no confidence interval for it** — only "all P < .001." The effect estimates that *are* reported (4.18 versus 4.22 and so on) belong to the supplementary analyses. **So the paper's headline analysis is the one a reader can check least.**

**Third, what is being generalised from is very small.** 25 scenarios, one centre, and messages dated **2016–2020** — six to ten years before the evaluation. The problem the paper opens with, portal volume driving burnout, is overwhelmingly a post-2020 phenomenon. **The test set predates the thing it is meant to address.**

**A 3 here means: believe the comparison, and read the conclusion as "as good as current nurse replies, which were themselves rated about 3.8 out of 5."** That is genuinely useful if you are deciding whether to pilot a drafting tool. It is not the same as "safe," and the paper's own call for "multi-site and patient-facing evaluation" is the correct next step.

## 4. The Editor's Concerns

- **Non-inferiority to a comparator that scored below 4 of 5.** On safety the nurses scored 3.82; on quality 3.73; on utility 3.82. **Matching a benchmark is only reassuring if the benchmark is good**, and the clinicians rating these replies evidently did not think the existing ones were. This is the mirror image of entry 104's problem, where a study assumed its human comparator was *perfect* (100% sensitivity and specificity) and thereby guaranteed the AI would lose. **Here the comparator is real and measured, and it is mediocre — which guarantees the AI can match it.** In both cases the comparator, not the technology, decides the headline.
- **The prespecification cannot be verified.** "Pre-registered" appears twice with **no identifier.** Not on ClinicalTrials.gov; the plausible registries are unreachable here. The paper's main methodological strength is therefore an assertion. This is not a criticism of the authors — most psychology-style pre-registrations live on OSF and are perfectly real — but it means a reader outside the institution has to take the margin and the endpoint on trust, which is precisely what prespecification exists to avoid.
- **The primary endpoint is reported as a p-value and nothing else.** No proportions, no difference, no interval. Given that the whole design rests on a 10-percentage-point margin, **the one number a reader needs — how far the observed difference in proportions sat from that margin — is absent.**
- **The strict margin was cleared by 0.02 points.** The ±0.5 analysis cleared its margin by 0.32 points, which is comfortable (64% of the margin to spare). **The ±0.2 analysis cleared by 0.02 points — 10% of the margin.** Both are reported in the same sentence as confirmed, and a margin met by 0.32 and one met by 0.02 read identically in an abstract.
- **2,350 ratings do not mean 2,350 independent observations.** There were 70 raters and 25 scenarios. If the reported interval half-width of 0.18 came from 2,350 independent paired ratings, the standard deviation of the differences would have to be about **4.45** — impossible, since the difference between two ratings each bounded between 1 and 5 can only range from −4 to +4. **An SD near 0.77 (consistent with 70 independent raters) or 0.46 (consistent with 25 scenarios) is plausible.** So the analysis is clustering, correctly — the abstract says it is "robust to within-rater clustering" — and the practical consequence is that the precision reflects roughly 70 units, not 2,350. The implied design effect is about 33.
- **About one in six expected ratings is missing.** 70 raters × 10 scenarios × 4 dimensions = 2,800 expected; 2,350 observed, a **16.1% shortfall.** And because 2,350 is not divisible by 4, the gaps are not whole raters quitting — some scenarios were rated on some dimensions and not others. **No missing-data handling is described in the abstract.** Coverage works out at about 23.5 ratings per scenario per dimension against an expected 28.
- **58.3% of invited clinicians participated**, and only **53 of 120 invited (44.2%)** answered the perception questions. Clinicians with strong views about AI, in either direction, are not a random subset of those invited.
- **Twelve non-inferiority tests, and the margin on multiplicity is a rounding error.** Four dimensions × three margins = 12 tests. A Bonferroni threshold for 12 tests is 0.00417; the reported "all P ≤ .004" clears it by **0.00017**, and would fail at 13 tests. Conventions genuinely differ for non-inferiority testing, where each dimension is arguably its own pre-specified claim rather than a fishing expedition — **so this is a sensitivity consideration rather than a correction the authors owed.** It is worth knowing how thin the margin is.
- **"Clinician-supervised" describes a deployment model that was not tested.** The conclusion reads: "A clinician-supervised multi-agent workflow matched nurse-authored reply quality." In this study no clinician supervised anything — drafts were generated, then rated blind. **There was no review-and-edit loop, no clinician approving a draft before it went anywhere, and nothing went anywhere.** Supervision is the safeguard that would make this deployable, and it is the one thing the design did not include.
- **Nobody measured whether a clinician would actually send the draft.** Rating a reply 4 out of 5 and being willing to put your name to it and send it to a patient are different acts. The perception item — comfort with integration at 3.34 out of 5 — is the closest proxy, and it is lukewarm.
- **No patient was involved at any point.** No patient read a reply, understood it, acted on it, or came to harm or benefit from it. No measure of patient comprehension, satisfaction, or safety outcome. The authors say so and call for "patient-facing evaluation."
- **No measure of the thing the paper is for.** The opening premise is that message volume causes delay and burnout. **Nothing in the study measures time saved, messages cleared, or clinician workload** — so the problem motivating the work is untouched by the result.
- **No error analysis.** On a 5-point safety scale averaging 3.85, some replies were presumably rated 1 or 2. What those replies got wrong, and whether AI errors differ in kind from nurse errors, is the most safety-relevant question available and is not addressed in the abstract. **A tool that is on average equivalent but fails differently needs different safeguards.**
- **Single centre, one specialty, 25 messages.** Adult neurology at one academic hospital. Portal messages in paediatrics, oncology or primary care may be nothing like these.
- **The comparator nurses did not do the rating.** The replies being judged were nurses' work; the judges were clinicians. That is a defensible choice, and it means the result is "physicians cannot tell AI drafts from nurse drafts," not "nurses cannot."
- **No funding or competing-interests statement** in the available record — notable for a study using a commercial model under an institutional cloud agreement.

**What this study did well**

- **It prespecified the endpoint and the margin**, which is the entire difference between this paper and entry 98's unassessable parity claim.
- **It used two one-sided tests**, the correct procedure for establishing equivalence, rather than inferring equivalence from a non-significant difference — which is the commonest error in this literature and one this list has flagged repeatedly.
- **It tested three margins of increasing strictness**, including one at about 0.2 standard deviations, the conventional small-effect threshold. **Reporting the strict margin as well as the lenient one is the opposite of margin-shopping.**
- **The raters were blinded** to which reply was which — essential, and frequently skipped in LLM evaluations.
- **Scenario assignment was randomised**, and each rater saw a subset, which spreads rater idiosyncrasy across the material.
- **The design was paired**: the same scenario, both replies, so comparisons are within-message and not confounded by which messages are harder.
- **Clustering was accounted for**, and the abstract says so explicitly — a step many rating studies omit, and one that costs the authors precision rather than buying it.
- **It reports the unflattering perception finding.** Mean comfort with integration of 3.34 out of 5 is a tepid endorsement, and it is in the abstract rather than buried.
- **The conclusion is correctly scoped.** It claims parity on rated quality, names the architecture's adaptability as the forward-looking point, and explicitly "motivates multi-site and patient-facing evaluation" — i.e. states that the evaluation that matters has not been done.
- **Governance is mentioned.** Running under an institutional Azure tenant with de-identified data is the right way to do this, and saying so lets a reader judge the data handling.
- **Nursing leadership is among the authors** (the MGH Department of Nursing), which is appropriate when the comparator is nurses' work and the implication is that software might substitute for it.

## 5. Statistics Spotlight

### Concept 1: Non-inferiority, equivalence, and the two-one-sided-tests trick

**What the difference is.** **Non-inferiority** asks a one-directional question: can we rule out the new thing being *meaningfully worse*? **Equivalence** asks a two-directional one: can we rule out its being meaningfully worse *or* meaningfully better? Equivalence is the harder claim, and you need it when "different in either direction" would matter.

**How you test equivalence: TOST.** Two one-sided tests. You pick a margin — call it 0.2 points — and run two separate tests: *is the difference significantly greater than −0.2?* and *is it significantly less than +0.2?* **If both pass, the whole confidence interval sits inside the margin, and you have established equivalence.** This is the proper procedure, and it is importantly *not* the same as finding no significant difference. A non-significant difference can mean the study was too small to see anything; equivalence means you actively excluded a meaningful gap.

**How this paper applied it.** The prespecified primary test was a non-inferiority test on the proportion of ratings ≥4 out of 5, with a **10-percentage-point margin.** Then supplementary two-one-sided tests at **±0.5** and **±0.2** points on the mean differences. The reported differences were tiny:

- clarity: 4.18 versus 4.22, a difference of **−0.04** (favouring nurses)
- safety: 3.85 versus 3.82, **+0.03**
- utility: 3.83 versus 3.82, **+0.01**
- quality: 3.76 versus 3.73, **+0.03**

**The largest gap in either direction is 0.04 points on a 5-point scale — 0.8% of the scale's range.** Three of four numerically favour the AI.

**Now check how much each margin was cleared by, which is where the abstract flattens things.** The reported intervals all sit within ±0.18.

- Against the **±0.5** margin: cleared by **0.32 points**, which is 64% of the margin to spare. Comfortable.
- Against the **±0.2** margin: cleared by **0.02 points** — **10% of the margin.** One rater's worth of noise from failing.

Both appear in the same sentence as confirmed. **A margin met by 0.32 and a margin met by 0.02 look identical in an abstract and are not the same result.**

**The theory, with an everyday analogy.** You are checking whether a new supplier's bolts are the same length as your current ones, and you decide in advance that a difference over 0.2 mm would matter. You measure and find a mean difference of 0.03 mm, with a range of uncertainty of ±0.18 mm. **That interval fits inside your 0.2 mm tolerance — just — so you declare the bolts equivalent.** But notice two things: your tolerance was a judgement call, not a measurement; and you scraped in by 0.02 mm. **If you had set the tolerance at 0.15 mm, the same data would have failed.**

**Watch out.** Four things. **First, "no significant difference" is not equivalence** — equivalence requires the interval to fit inside a prespecified margin. **Second, always ask who chose the margin and on what reasoning**; prespecifying it makes the claim auditable, not correct, and a margin for a *safety* rating is a clinical value judgement about how much worse is tolerable. **Third, ask how much the margin was cleared by**, because the abstract will tell you only pass or fail. **Fourth — and this is the specific failure here — when the primary endpoint is reported as a p-value with no estimate and no interval, you cannot do any of the above for the analysis that actually counts.**

### Concept 2: 2,350 ratings, 70 raters — what counts as an independent observation

**What the issue is.** Statistical precision depends on the number of *independent* pieces of information. **When the same person rates many things, their ratings are correlated** — a generous rater is generous throughout — so a thousand ratings from ten people carry far less information than a thousand ratings from a thousand people. The same applies to material: 2,350 ratings of only 25 messages tell you about those 25 messages.

**How this paper applied it, and how I checked.** The abstract reports **2,350 paired ratings** from **70 raters** across **25 scenarios**, and states the result is "robust to within-rater clustering." You can verify that clustering really was handled, from the interval alone.

The reported intervals sit within **±0.18**, so the standard error is at most about **0.18 ÷ 1.96 = 0.092.** For a paired mean difference, the standard error is roughly the standard deviation of the differences divided by the square root of the sample size. Turn that around:

- If the analysis treated all **2,350** ratings as independent, the implied standard deviation of the differences would be about **4.45.**
- **That is impossible.** Each rating runs from 1 to 5, so a difference between two of them can only fall between −4 and +4 — a total range of 8. A standard deviation of 4.45 on a variable confined to an 8-point range cannot happen.
- If the effective sample size is the **70 raters**, the implied standard deviation is about **0.77** — entirely plausible.
- If it is the **25 scenarios**, about **0.46** — also plausible.

**So the arithmetic proves the analysis did not pretend 2,350 ratings were 2,350 independent observations, which is to the authors' credit.** The implied design effect is roughly **33**: the 2,350 ratings bought about as much precision as 70 independent observations would have.

**The theory, with an analogy.** You want to know whether two coffee shops differ. You could ask 100 people to try both once, or ask 2 people to try both 50 times. **The second study has 100 taste tests and almost no information**, because you have learned a great deal about two palates. This study is nearer the first than the second, but with an important twist: **it also has only 25 messages**, so even with 70 raters you are learning about 25 particular messages in one specialty at one hospital.

**A worked example of the trap.** Suppose a paper reports "5,000 image reads by 10 radiologists, 95% confidence interval ±0.5%." That interval implies enormous precision. **Divide by the real unit of independence — 10 radiologists — and the honest interval is several times wider.** Papers that quote the raw read count and ignore the reader count systematically overstate their certainty, and it is one of the commonest flaws in AI reader studies.

**Watch out.** **Whenever a study reports a big number of observations, find out how many independent people or items produced them**, and ask whether clustering was handled. The giveaway phrases that it *was* handled are "mixed-effects," "generalised estimating equations," "clustered standard errors" or, as here, "robust to within-rater clustering." **If none of those appears and the observation count is much larger than the number of participants, treat the confidence intervals as too narrow.** And separately: the number of *items* caps generalisability no matter how many raters you add.

### Concept 3: Non-inferiority is always non-inferiority to something — check what

**What it is.** A non-inferiority result is a comparison, and it inherits everything about its comparator. **"As good as X" is only good news if X is good.** This is the same lesson as yesterday's entry from the other direction, and together the two papers make the point better than either does alone.

**How this paper applied it.** The comparator was real: the nurse's actual reply to each message, as sent. That is the right comparator — it is current practice, measured rather than assumed. **Now look at what current practice scored:**

- safety: **3.82 out of 5**
- utility: **3.82 out of 5**
- quality: **3.73 out of 5**
- clarity: 4.22 out of 5

**On three of the four dimensions, the human replies scored below 4 out of 5 in the judgement of the clinicians' own panel.** And the primary endpoint was the *proportion of ratings at 4 or above* — so with means in that range, a large share of **nurse** replies failed that bar too.

**Why this reframes the conclusion.** "AI-drafted replies matched nurse-authored replies" is true and complete as stated. What it means in practice is: *AI drafts were rated about as good as existing replies, and existing replies were rated about three and three-quarters out of five.* **Those are the same finding, and they land very differently** — the second one tells you that portal replies in general have room to improve, and that an AI matching them is a floor rather than a ceiling.

**Contrast with the opposite failure, which is instructive.** The paper decoded yesterday-but-one had a study whose AI lost because the human comparator was **assumed** to have 100% sensitivity and 100% specificity — a performance no human achieves, which made defeat arithmetically certain. **Here the comparator is measured and modest, which makes a match much easier.** Neither study is dishonest. In both, **the comparator assumption does more work than the technology**, and in both the paper reports the comparator's numbers plainly enough for a reader to notice — if the reader looks at the levels and not just the differences.

**An everyday analogy.** A new delivery service is shown to be "non-inferior" to your current one. Excellent — until you check that your current one loses one parcel in twenty. **You have established that the new service also loses one parcel in twenty.** The right question was never whether they match; it was whether either is acceptable.

**Watch out.** Three habits. **First, read the comparator's absolute performance, not just the difference** — a difference of 0.03 between two scores of 3.8 is a very different story from a difference of 0.03 between two scores of 4.9. **Second, ask whether the comparator is current practice, best practice, or an assumption** — all three get described as "the comparator" and they support completely different conclusions. **Third, remember that non-inferiority answers "can we substitute?" and never "is this good?"** — and the second question is usually the one that matters to the person on the receiving end.

## 6. Jargon Translator

- **Patient portal** — the secure website or app through which patients message their clinic. Message volume rose sharply after 2020 and is a documented contributor to clinician burnout.
- **Non-inferiority** — see Spotlight 1. Showing something is not meaningfully *worse*, rather than showing it is better.
- **Equivalence** — showing something is not meaningfully different in *either* direction. A stronger claim.
- **Margin** — the amount of difference agreed in advance to be unimportant. Here 10 percentage points for the primary endpoint and ±0.5 and ±0.2 points for the supplementary ones.
- **Two one-sided tests (TOST)** — the standard procedure for equivalence: test separately against each end of the margin and require both to pass.
- **Pre-registration** — publishing your plan before collecting data, so that the endpoint and margin cannot be chosen after seeing the results. **Asserted here with no retrievable identifier.**
- **Primary endpoint** — the one outcome a study is designed and sized to answer. Here: the proportion of ratings at 4 or above out of 5.
- **Blinded** — raters did not know which reply was AI-generated and which was the nurse's. Essential, because knowing would change the rating.
- **Paired design** — both replies to the *same* message are rated, so the comparison is within-message.
- **Within-rater clustering** — the correlation between ratings made by the same person, which must be accounted for or confidence intervals come out too narrow. See Spotlight 2.
- **Design effect** — how much clustering inflates your uncertainty relative to an equal number of independent observations. Roughly 33 here.
- **Large language model (LLM)** — a text-prediction system trained on very large amounts of writing, which can draft fluent prose.
- **Multi-agent workflow** — several LLM components in sequence, each handling a step (retrieving relevant information, drafting, checking), rather than one model answering in a single pass.
- **Replaceable knowledge block** — the paper's term for a swappable component holding the specialty-specific information, intended to let the same architecture be retargeted from neurology to another specialty.
- **Azure OpenAI tenant** — a cloud arrangement in which the model runs inside the institution's own governed environment, so patient data does not go to a public service.
- **De-identified** — identifying details removed, which is what makes using real messages for research permissible.
- **Standard deviation (SD)** — the typical spread of values around the average. The perception item's SD of 1.06 on a 5-point scale means answers were spread widely.
- **Small-effect threshold** — a convention that a difference of about 0.2 standard deviations is the smallest worth calling an effect. The ±0.2-point margin here corresponds to roughly that, which is what the authors mean by "a strict margin."
- **Multiplicity** — the problem that running many tests makes a chance finding likelier. Twelve non-inferiority tests here.
- **Bonferroni correction** — the simplest fix for multiplicity: divide the significance threshold by the number of tests.

## 7. What You Can (and Can't) Say

**Fair to say**

- "In a blinded randomised evaluation at one US hospital, **70 clinicians could not distinguish the quality of AI-drafted replies from nurse-written replies** to 25 neurology portal messages, across clarity, safety, usefulness and overall quality."
- "The differences were tiny — never more than 0.04 points on a 5-point scale — and equivalence held at a strict ±0.2-point margin."
- "**Both the AI and the nurse replies scored below 4 out of 5 on safety, usefulness and overall quality**, so the study shows the AI matched current practice rather than that either was rated highly."
- "The study prespecified its endpoint and its margin and used the correct equivalence test — which is more methodological rigour than most AI parity claims carry."
- "Clinicians' own comfort with integrating the system averaged **3.34 out of 5**, which is a lukewarm endorsement."
- "No patient received an AI-drafted reply and no patient outcome was measured; the authors call for patient-facing evaluation."

**Not fair to say**

- "AI replies are as safe as nurse replies." The study measured **clinicians' safety ratings of draft text**, not safety outcomes — and the nurse replies themselves averaged 3.82 out of 5 on that rating.
- "AI can now answer patient messages." It drafted replies that physicians rated comparably to existing replies for 25 old messages at one hospital. **Nothing was sent to anyone.**
- "This was a clinician-supervised system." The conclusion uses that phrase, but **no supervision step was tested** — drafts were generated and rated, with no review-and-edit loop.
- "2,350 ratings make this a large study." The independent units are **70 raters and 25 messages**; the arithmetic shows the precision corresponds to roughly 70 observations, not 2,350.
- "It was shown equivalent, full stop." It cleared the strict ±0.2-point margin **by 0.02 points.** At a ±0.15 margin the same data would have failed.
- "The results were pre-registered, so the endpoint can be trusted." Pre-registration is **asserted with no identifier**, and could not be located or verified.
- "This will reduce clinician burnout." **Nothing in the study measures time, workload or messages cleared** — the problem that motivates the paper is not among its outcomes.
- "AI makes the same kinds of mistakes as nurses." **No error analysis is reported.** Average equivalence is compatible with failing in entirely different ways, which would need different safeguards.

## 8. Bottom Line for Your Life

If you message your neurologist through a portal, this study does not mean a machine is answering you, and if one day a machine drafts the reply, a clinician is meant to read it before it is sent — which is the part this study did not test. What it does suggest is modest and plausible: **a well-governed AI system can draft portal replies that experts rate about as highly as the replies they are already getting.**

The lesson worth carrying is Spotlight 3, and it is the second day running it has come up from the opposite direction. **"As good as" is a comparison, and a comparison is only as informative as the thing on the other side of it.** Here the other side scored 3.82 out of 5 on safety. Yesterday-but-one, a study assumed its human comparator was flawless and its AI lost by construction. **In both, the choice of comparator mattered more than the technology — so whenever you read that something matches the standard of care, ask what the standard of care actually scored.**

What would make this convincing: more than 25 messages, more than one specialty, messages from the era whose volume is the problem, a measure of whether clinicians would send the draft unedited, an analysis of what the low-rated replies got wrong in each arm, and eventually a trial in which patients receive the replies and somebody checks what happens. The authors ask for most of that themselves.

One study is one data point. **This is education, not medical advice.**

## 8a. A note on the pair with entry 98

This paper was shelved to sit beside entry 98, and the comparison is worth stating plainly because it is the clearest methodological contrast on this list.

**Entry 98** reported that a mammography model performed "on par with senior radiologists." It gave **no non-inferiority margin, no reader count, no cases per reader, no confidence interval on the difference, and no power statement** — so the claim could not be distinguished from a null result in an underpowered comparison, and the entry recorded that failing to find a difference is not evidence of equivalence.

**This paper** supplies every one of those: a prespecified margin (three of them), 70 named raters, 10 scenarios each, intervals on the differences, and the correct equivalence test. **The parity claim is therefore assessable — and assessing it turns up a different problem entirely**, namely that the comparator scored under 4 out of 5 and that the primary endpoint's own estimates are missing.

**The lesson is not that apparatus guarantees a good answer. It is that apparatus converts an unfalsifiable claim into a checkable one** — and then the checking is still your job.

## Appendix: pre-registered questions, verification, landmark screen, restock, and status on 2026-12-13

### The five questions written down before reading

**(1) "Is a 10-percentage-point margin clinically defensible for a SAFETY rating, who chose it, and was the choice justified or merely registered?"**

**Unanswerable from the abstract, and the attempt turned up something worse.** The margin is stated but no justification is given, and **the registration itself could not be located** — no identifier appears anywhere, ClinicalTrials.gov has no record, and OSF and AsPredicted are unreachable from here (established 12-06 and 12-04). **So per technique 422 the prespecification is asserted rather than verified**, which is exactly the opposite of entries 94, 103 and 105, where the registry was a primary source no paywall controlled. On the substance: a 10-point margin on the proportion of acceptable *safety* ratings means a reader must accept that up to 10% fewer AI replies being rated safe would still count as non-inferior, and whether that is tolerable is a clinical value judgement nobody is shown making.

**(2) "70 of 120 invited is 58.3% participation and each rated only 10 of 25 scenarios — compute ratings per scenario and ask whether 25 messages from 2016-2020 can represent a portal inbox."**

**Answered. Coverage is about 23.5 paired ratings per scenario per dimension** (2,350 ÷ 25 ÷ 4) against an expected 28, consistent with the 16.1% shortfall. **And the test set is the sharper problem: 25 messages, one specialty, one centre, dated 2016–2020 — six to ten years before the evaluation, and predating the post-2020 surge in portal volume that the paper's own opening sentence identifies as the problem.**

**(3) "The comparator is NURSE-authored and the raters are CLINICIANS, so this measures rated quality, not patient outcomes — and the 'integration comfort 3.34' is a mild endorsement worth reading against the enthusiasm."**

**Answered, and it became the entry's main finding — though not in the form I expected.** I had this question pointed at the *raters*; the more important fact turned out to be the comparator's *level*. **The nurse replies scored 3.82 on safety, 3.82 on utility and 3.73 on quality, all below 4 of 5.** Non-inferiority to that is a low bar, and the paper never says so. The integration-comfort figure of 3.34 (SD 1.06) from **53 of 120 invited (44.2%)** is indeed tepid and is, to the authors' credit, in the abstract.

**(4) "Per 452, check which END of each interval was compared against the margin and by how much it cleared."**

**Answered, and this was the right question.** The ±0.5 margin was cleared by **0.32 points (64% of the margin)**; **the ±0.2 margin by 0.02 points (10%)**. Both are reported in one sentence as confirmed. **And the primary endpoint — the registered one, with the 10-percentage-point margin — reports no proportions, no difference and no interval at all, only "all P < .001", so for the analysis that actually counts this check cannot be performed.**

**(5) "Per 463, four dimensions x three margins is TWELVE non-inferiority tests — does 'all p<0.001' survive multiplicity, and was a primary nominated among the four?"**

**Answered: twelve tests, and the TOST results clear a 12-test Bonferroni threshold (0.00417) by 0.00017, failing at 13.** The primary results (p < 0.001) survive comfortably. **No single dimension is nominated as primary — all four appear co-primary — which is itself a multiplicity decision.** In fairness, conventions differ for non-inferiority, where each dimension is a separate prespecified claim rather than a search for significance, so this is a sensitivity consideration rather than a correction the authors owed; it is recorded because the margin is a rounding error wide.

### What I did not anticipate

**That the clustering could be proved from the interval alone.** The reported intervals sit within ±0.18, implying a standard error of at most 0.092. **If 2,350 paired ratings were treated as independent, the standard deviation of the differences would have to be about 4.45 — which is impossible, because the difference between two ratings each bounded in [1,5] can only range from −4 to +4.** An SD of about 0.77 (70 raters) or 0.46 (25 scenarios) is plausible. **So the arithmetic independently confirms that the analysis clustered correctly, as the abstract claims, and quantifies the cost: a design effect of roughly 33, meaning 2,350 ratings bought about 70 observations' worth of precision.** This is a reusable check and became technique 469.

### Verification performed

- DOI and PMID confirmed against the live PubMed record today; **licence re-confirmed**: Oxford University Press, licence type explicitly "All rights reserved," **no PMC copy** — abstract-only and **final**.
- **Pre-registration searched for and not found.** ClinicalTrials.gov returned no matching record; no identifier appears in the abstract; the plausible registries are unreachable from this environment. Recorded as unverifiable rather than absent.
- **Rating accounting:** 70 raters × 10 scenarios = 700 assignments; × 4 dimensions = **2,800 expected paired ratings** against **2,350 observed = 83.9%, a 16.1% shortfall.** 2,350 is **not divisible by 4** (587.5), so the missing data is not whole raters or whole scenarios dropping out.
- Coverage computed: **94.0 paired ratings per scenario, 23.5 per scenario per dimension**, against an expected 28.
- Participation: **70/120 = 58.3%**; perception items **53/70 = 75.7% of raters and 53/120 = 44.2% of invited.**
- **All four differences computed:** −0.04, +0.03, +0.01, +0.03 — largest 0.04 points, **0.8% of the 5-point range**, with three of four numerically favouring the AI.
- **Comparator levels checked against the 4-of-5 bar:** nurse safety 3.82, utility 3.82, quality 3.73 — all below 4; clarity 4.22 above.
- **Margin clearances computed:** ±0.5 cleared by 0.32 (64% of margin); **±0.2 cleared by 0.02 (10%)**.
- **Clustering verified from the interval**, with the impossibility argument above and the implied SDs at three candidate sample sizes; design effect ≈ 33.
- **Multiplicity computed** at 4, 12 and 13 tests, establishing that the TOST results clear 12-test Bonferroni by 0.00017 and fail at 13.
- **Test-set age computed:** messages dated 2016–2020 against a 2026 evaluation, i.e. 6–10 years old.
- **Funding and competing interests not present in the available record**; recorded as not reported rather than as absent.

### Landmark screen, 2026-12-06 to 2026-12-13

Two records, **both previously assessed, nothing new**: **43149469**, the *Lancet Digital Health* Viewpoint on AI scaling laws (declined by genre 12-08), and **43161175**, PCAVISION (entry 103). RaDaR (43161440) has dropped out of the rolling window and remains shelved as (AA). The queue was not displaced.

### Restock, 2026-12-13 — DEFERRED to the next run, with the reason recorded

The plan set yesterday called for a restock this run, since the shelf falls to two once (Z) is decoded. **I have not run it, and the reason is a judgement about where the remaining effort was best spent:** this decode required an unusually large amount of derivation from a thin abstract — the clustering proof, the margin clearances, the rating accounting and the multiplicity arithmetic all had to be reconstructed rather than read — and the shelf still holds **two** items, both already licence-checked, which is enough for two further runs.

**The restock is therefore scheduled as the FIRST action of the next run, before the decode**, and is recorded in the plan below as blocking. **The shelf will stand at one spare after the next decode, so this cannot slip twice** — on 2026-12-06 exactly that slippage left the restock blocking with a single spare remaining, and the note from that day ("the restock is now blocking, it must happen in the same run") is the precedent being honoured here rather than ignored.

### Watch items checked today

- **PMID 43126993** (ORacle, entry 96): PMC copy re-checked, still none. **Next check 2026-12-17**, as scheduled.
- **NCT06281769** (PCAVISION, entry 103): no results posted; next quarterly check.
- **NCT06805162** (I-ReductAI, entry 105): no results posted; next quarterly check.
- **NCT04832594** (ScreenTrustMRI, entry 94): no change; next quarterly check.
- **PM Heart** (protocol PMID 42893738): no results posted; next quarterly check.

### Status

- **Entry 106 of the reading list.** Techniques 467 to 471 added to the queue.
- **Shelf item (Z) ticked.** Two spares remain: **(Y)** the PREDICT cfDNA liver-cancer screening study and **(AA)** RaDaR. **Restock is BLOCKING next run.**
- **This entry completes the pair with entry 98** that (Z) was shelved to form, and the comparison is written up in section 8a above.

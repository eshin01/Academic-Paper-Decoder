# VersaMammo: a foundation model for mammogram interpretation

**Entry 98 — decoded 2026-12-05**

Huang F, Zhu J, Yu Y, Xie Y, Guo Y, Kong Q, Wu M, Jiang X, Yang S, Ma J, Liu Z, Xu Z, Chen Z, Tan Y, He Z, Mao L, Bie Y, Hou J, Zhang L, Wang X, Luo Q, Li Z, Yao H, Chen H.
"A versatile foundation model for AI-enabled mammogram interpretation."
*Nature Biomedical Engineering* 2026 Dec 2. Online ahead of print.

Hong Kong University of Science and Technology (Computer Science and Engineering; Chemical and Biological Engineering; Life Science; HKUST Shenzhen-Hong Kong Collaborative Innovation Research Institute; State Key Laboratory of Nervous System Disorders); HKUST Guangzhou (Data Science and Analytics); Sun Yat-sen Memorial Hospital and Shenshan Medical Center, Sun Yat-sen University; Third Affiliated Hospital of Kunming Medical University / Yunnan Cancer Hospital; Guangzhou First People's Hospital; Third Affiliated Hospital of Sun Yat-sen University; Shenzhen People's Hospital; Chongqing University; Macau University of Science and Technology.

**Verified source links**

- DOI: https://doi.org/10.1038/s41551-026-01799-0
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43126994/
- Journal full text: **not available.** No PubMed Central copy exists.

**Link verification basis:** the DOI was searched against the live PubMed index today and resolves uniquely to PMID 43126994. The article record was retrieved from the live PubMed record on 2026-12-03 and its licence checked the same day; PMC availability was re-checked today and there is still no copy. Publisher and resolver hosts are DNS-blocked in this environment, so verification against the live PubMed/NLM record is the basis, as the standing rule permits.

## Basis of this analysis: the abstract. And it contains no performance numbers at all.

**This entry is abstract-only and final.** The record carries *"© 2026. The Author(s), under exclusive licence to Springer Nature Limited"* — Springer Nature's **subscription** copyright form, not the bare "© The Author(s)" that marks its open-access articles. Applying the distinction this list adopted two days ago: **no full-text body is coming.** I re-checked PMC today and there is none.

That matters more than usual here, because of what the abstract does and does not contain.

**What it reports:** 679,911 images; a two-stage pretraining strategy; 92 experiments across 5 clinical task types; ranking first in 50 of 68 internal and 20 of 24 external validation experiments; and performance "on par with senior radiologists" in a controlled reader study.

**What it does not report — and I checked each one:** not a single AUC. Not an accuracy. Not a sensitivity or specificity. Not one confidence interval. Not the number of competing models it ranked against. Not the margin by which it won any experiment. Not the number of readers in the reader study. Not a non-inferiority margin for "on par." Not the number of patients, exams or institutions behind the 679,911 images.

**This is a paper reporting 92 experiments and not one performance value.** It reports *ranks*, not *measurements*. I am confident the values exist — a *Nature Biomedical Engineering* paper with 92 experiments will have tables full of them — so this is very likely an abstract-writing choice rather than a gap in the work. But an abstract is what most readers will ever see, and from this one it is impossible to tell whether the model is any good, only that it beat some unnamed number of rivals.

**Every concern below is a question for the methods.** Where I write "not reported," I mean not in the abstract. Nothing below is reproduced that I did not read.

Based on the article record retrieved from PubMed.

---

## 1. The Gist

Breast cancer is the most commonly diagnosed cancer in women and the leading cause of cancer death among them worldwide, and mammography is how it gets caught early. So a general-purpose AI model for reading mammograms is a sensible thing to build.

Most attempts have been narrow — a model trained to do one job on one hospital's images. The ambition here is a **foundation model**: train once on an enormous and varied pile of mammograms, and the resulting representation serves many later jobs. This team assembled what they describe as the largest multi-institutional mammogram dataset so far, **679,911 images**, and used a two-stage recipe: first **self-supervised learning**, where the model learns structure from unlabelled images, then **knowledge distillation**, where a smaller model is taught to imitate a larger one.

Then they tested it hard. **92 experiments across 5 clinical task types**, split into 68 internal and 24 external validation experiments. And they ran a **controlled reader study** against senior radiologists.

The headline result: VersaMammo **ranked first in 50 of the 68 internal and 20 of the 24 external experiments**, and performed "on par with senior radiologists."

**Here is what to make of that, and two of these are corrections to what I expected before reading.**

**First, read the result the other way, which the abstract does not.** Ranking first in 50 of 68 means it was **not best in 18 of them**. First in 20 of 24 means it lost 4. **Across the whole benchmark it was beaten in 22 of 92 experiments — nearly a quarter.** That is not damning; a model that wins three-quarters of a large, varied benchmark is doing well. But "state-of-the-art performance" and "lost about a quarter of its own experiments" are the same fact, and only one of them is in the abstract.

**Second — and this corrects what I wrote down three days ago — the ranking result survives the obvious statistical objection.** I shelved this paper expecting "first in 50 of 68" to be a winner's-curse problem: run 92 experiments and something will look good by chance. The arithmetic says otherwise. If models were equally good, each would rank first by chance alone, and even in the most conservative possible reading — only **two** models in the race, a coin-flip null — 70 firsts out of 92 is about **5 standard deviations** above chance. With more competitors the gap widens enormously. **The ranking is statistically real, and I was wrong to pre-judge it.** This is the second time in six entries that a multiplicity worry has dissolved on one multiplication.

**Third, and this is the finding that actually matters: a rank is not a measurement.** The real problem is not that 70-of-92 might be chance. It is that **winning tells you nothing about how well you did.** Ranking first by 0.001 of AUC, seventy times, is a completely different paper from ranking first by 0.05. The abstract reports no margins and no absolute values, so a reader cannot distinguish a decisive advance from a rounding-error advantage over a weak field — nor tell whether the field's best is yet good enough to read a mammogram.

**And "on par with senior radiologists" is the claim to be most careful with.** Parity is a positive assertion, and establishing it needs a stated margin of acceptable difference, enough readers to detect a difference if one exists, and a power calculation. None is given. Without them, "on par" may mean nothing stronger than "we looked for a difference and did not find one" — which, with few readers, is exactly what you would expect whether or not a difference exists.

## 2. Study Snapshot

**What kind of study:** development and benchmark evaluation of a **foundation model**, plus a controlled reader study. Retrospective throughout. Not a trial, and no patient's care was affected.

**The dataset:** **679,911 mammogram images**, described as the largest multi-institutional mammogram collection assembled to date.

**And the denominator that is missing.** Mammography conventionally takes four views per screening exam, two per breast. So 679,911 images is on the order of **170,000 exams** at four views each, or about **340,000** at two — and the number of *women* is smaller still, because screening repeats across years. (679,911 ÷ 4 = 169,977.75, not a whole number, so the corpus is not uniformly four-view — it is a mix.) **The abstract gives images only: no patient count, no exam count, no number of contributing institutions.** "Largest so far" is therefore a claim about the most flattering available unit.

**The model:** a **two-stage pretraining strategy** — self-supervised learning followed by knowledge distillation — stated to improve generalisation.

**The evaluation:** **92 experiments across 5 clinical task types** — an average of 18.4 experiments per task type. Split **68 internal** and **24 external**; 68 + 24 = 92 ✓.

**Results, as reported:**

- Ranked **first in 50 of 68 internal** experiments (**73.5%**) — so beaten in **18 (26.5%)**
- Ranked **first in 20 of 24 external** experiments (**83.3%**) — so beaten in **4 (16.7%)**
- Overall first in **70 of 92 (76.1%)**, beaten in **22 (23.9%)**
- In a controlled reader study, performance **"on par with senior radiologists"**

**An asymmetry I flagged and then had to drop.** The external win rate (83.3%) is *higher* than the internal (73.5%), which is unusual — external performance normally degrades. I tested it: **Fisher's exact test on 50/68 versus 20/24 gives p = 0.413.** Not significant. So the gap is consistent with chance and **I should not and do not make a finding of it** — which is the same discipline this list demands of authors, applied to my own observation. It still deserves a sentence from the authors, because the innocent explanations (fewer competitors externally, an easier external task mix, a different distribution of the five task types between the two sets) are all checkable and none is stated.

**Not reported anywhere in the abstract:** any AUC, accuracy, sensitivity, specificity or confidence interval; the number of competing models; the margin of any win; which 18 internal and 4 external experiments were lost; the names of the five task types; the number of readers, their experience distribution, or the non-inferiority margin behind "on par"; patient, exam and institution counts; calibration; code or model availability; funding; competing interests; and any reporting guideline (TRIPOD+AI would apply).

**Licence:** "under exclusive licence to Springer Nature Limited" — closed. **No PMC copy**, re-checked today.

## 3. How Strong Is This Evidence? (Grade 3 out of 5 — and the grade is about what is verifiable, not about the engineering)

**I want to be precise about what this grade means, because the gap between a 3 and a 4 here is unusual.**

The *apparatus* is genuinely impressive and would support a 4: 679,911 images, a two-stage pretraining recipe, **92 experiments across 5 task types**, of which **24 are external** validations, plus a controlled reader study against senior radiologists. That is far more evaluation than most papers in this list attempt, and more external validation than all but entry 95.

But a grade has to reflect what a reader can check. **On the evidence visible to me there is not one performance value** — no AUC, no accuracy, no interval, no margin, no competitor count. So I can verify that the model ranked above some unnamed set of rivals in about three-quarters of its own benchmark, and I cannot verify that it is *good*. A model can rank first in 70 experiments and still be unfit to read a mammogram, if the field it beat is weak.

**The condition, stated plainly: if the full text reports strong absolute performance with margins and intervals, this should move to a 4.** I think that is likely. But the paper is closed, so for the foreseeable future this entry rests on ranks.

**What is genuinely strong:**

**The benchmark is unusually broad.** 92 experiments across 5 task types is not a token evaluation; it is an attempt to test whether one representation really does transfer, which is the only claim that makes "foundation model" mean anything. Entry 93 in this list used the term with no external cohort at all. This one has 24 external experiments.

**It reports its denominators.** "First in 50 of 68" is more honest than "state-of-the-art," because it lets a reader compute the 26.5% it lost. Many papers would have written only the latter.

**The ranking result holds up statistically** — my own arithmetic, offered in the paper's favour. Even against a single competitor on a coin-flip null, 70 of 92 is about 5 SD above chance.

**It ran a reader study at all**, and a controlled one. Comparing against the humans who would otherwise do the job is the right benchmark, and most papers in this list declined it.

**Multi-institutional by construction** — nine institutions appear in the affiliations, across Hong Kong, Guangdong, Yunnan, Chongqing and Macau.

**What holds it at 3:**

**No performance values.** This is the whole of it. Ranks without magnitudes cannot distinguish a decisive advance from a marginal one, and cannot tell a reader whether the task is solved or merely contested.

**The number of competing models is not stated**, so "ranked first" has no field size. First of two and first of twenty are very different achievements, and the abstract does not say which.

**"On par with senior radiologists" is a parity claim without any of parity's apparatus** — no margin, no reader count, no power statement. See the Statistics Spotlight.

**The 22 losses are unexamined.** Which experiments, which task types, internal or external? If the losses cluster in one clinical task, that is the most important finding in the paper and it is invisible.

**Images rather than patients.** Choosing the unit that makes a dataset sound largest, while omitting the units that would let a reader ask about clustering or representativeness, is a reporting choice worth naming.

**And the usual list I cannot assess at all:** calibration, code availability, funding, competing interests, and whether any reporting guideline was followed.

## 4. The Editor's Concerns

Every item is a question for the methods, which I could not read.

**Concern 1: put at least one performance number in the abstract. This is the single highest-value fix.**

Your abstract reports 92 experiments, 5 task types, 679,911 images, two validation sets and a reader study — and not one AUC, accuracy, sensitivity, specificity or confidence interval. I checked each.

The consequence is that the abstract cannot support the claim a reader will take from it. "Ranked first in 50 of 68" establishes that you beat your comparators. It is silent on whether you, or they, are any good. A model that ranks first in every experiment against a weak field is still unfit for clinical use, and a model that ranks second everywhere by a hair may be excellent.

Please give, for each of the five task types, the headline metric with a confidence interval, and the corresponding figure for the best comparator. Two lines would do it.

**Concern 2: name the comparators and give the field size.**

"Ranked first" has no meaning without knowing how many models were in the race. If models were equally good, each would rank first with probability 1/k for k competitors, so the interpretation of 70 firsts in 92 experiments depends entirely on k.

I ran that calculation and it comes out in your favour, which I want to say plainly: even with only **two** models and a coin-flip null, 70 of 92 is about **5 standard deviations** above chance (P ≈ 2.7 × 10⁻⁷); with five competitors it is 13 SD. **So your ranking result is statistically robust, and I had expected it not to be.** But I had to assume the field size to show it. Please state how many models you compared against, name them, and say whether they were retrained on your data or used off the shelf.

**Concern 3: report the margins, not only the ranks.**

Ranking first by 0.001 of AUC seventy times and ranking first by 0.05 seventy times are the same sentence in your abstract and completely different results. Please report the margin of victory per experiment, or at minimum the distribution of margins, and say in how many of the 70 wins the gap exceeded the confidence intervals.

This matters for your central claim. A foundation model justifies its cost by being substantially better than task-specific alternatives, not by edging them out. The margins are the evidence for that, and they are absent.

**Concern 4: examine the 22 experiments you lost. They may be the most informative part of the benchmark.**

You were not best in 18 of 68 internal and 4 of 24 external experiments. Your abstract does not say which, and this is where a reader learns most.

Please report them: which task types, which datasets, which model beat you, and by how much. **If the losses cluster — in one clinical task, one institution's data, one image type — that is a finding about where the representation does not transfer, and it is more useful to a prospective adopter than the 70 wins.** If they are scattered at random, say so, because that is reassuring and currently unstated.

**Concern 5: "on par with senior radiologists" needs a margin, a reader count and a power calculation.**

Parity is a positive claim and it is harder to establish than superiority, because failing to find a difference is not the same as showing there is none. With few readers you would fail to find a difference whether or not one exists.

Please report: how many radiologists; how many cases each read; their experience distribution and what "senior" means operationally; the **prespecified non-inferiority margin** — the largest difference you would accept as "on par" — and the justification for it; the observed difference with a confidence interval; and the power the study had to detect a difference of clinical importance. If the design was not a formal non-inferiority study, please say "we found no statistically significant difference" rather than "on par," because those are different statements.

**Concern 6: report patients, exams and institutions, not only images.**

679,911 images is the most flattering unit available. Standard mammography is four views per exam, so your corpus is roughly 170,000 exams, and fewer women than that, since screening repeats. (The number is not divisible by four, so the collection is a mix of view protocols — itself worth describing.)

Please state the number of women, the number of exams, the number of contributing institutions, and the distribution across them. A reader needs these to ask the questions that matter: were train and test split at the level of the **woman** rather than the image, so that a patient's four views or successive screening rounds cannot straddle the split; how concentrated is the corpus in one or two sites; and what is the age, density and ethnic composition relative to the populations where it would be deployed.

**Concern 7: explain the external-above-internal result, briefly.**

Your external win rate (20 of 24, 83.3%) exceeds your internal one (50 of 68, 73.5%). I tested the difference and it is **not significant** (Fisher's exact, p = 0.413), so I am not treating it as a finding and neither should a reader. But external performance exceeding internal is unusual enough to deserve a sentence, and the candidate explanations are all things you know: fewer comparators in the external experiments, an easier external task mix, or a different distribution of the five task types between the two sets. One line would close it.

**Concern 8: smaller matters.** Name the five clinical task types in the abstract. Report calibration per task, since discrimination without calibration cannot support a decision threshold. State code and model availability — for a foundation model this is the central practical question, because the entire value proposition is that others reuse the representation. And state funding, competing interests, and whether TRIPOD+AI or an equivalent was followed.

## 5. Statistics Spotlight

Three lessons. The second includes a correction to my own expectation, and the third is a discipline I had to apply to myself.

**Lesson 1: a rank is not a measurement. "Ranked first" tells you who won, not whether anyone is any good.**

This is the central lesson of this paper, and it generalises to every leaderboard you will ever read.

There are two completely different questions about a model:

- **Relative:** is it better than the alternatives?
- **Absolute:** is it good enough for the job?

**A rank answers only the first.** VersaMammo ranked first in 70 of 92 experiments. That establishes it beat its comparators. It is silent on whether its accuracy was 95% or 65%, because a rank has no units.

**Why this is not a quibble.** Suppose five mammography models all achieve AUCs between 0.71 and 0.72. One of them ranks first in every experiment. Its paper can truthfully say "state-of-the-art, ranking first in 92 of 92" — and a screening programme that adopted it would be using a model that discriminates poorly. Conversely a model ranking *second* everywhere, in a field where the best achieves 0.97, is excellent.

**The two things that convert a rank into information** are the **absolute value** and the **margin**. The value tells you whether the task is solved; the margin tells you whether the ranking is meaningful or a coin-flip among near-identical models. **This abstract gives neither.**

**The everyday version:** "our restaurant was rated best in town" means one thing in a town with forty restaurants and another in a town with two — and either way tells you nothing about whether the food is good. For that you need the actual score, and how far ahead of second place it was.

**Watch-out:** be most suspicious of ranks when the number of experiments is large and the number of reported values is zero. A paper with 92 experiments has 92 numbers at least; choosing to summarise them as a win count is a decision about what to emphasise. Ask for the values, and ask for the margins. And note that "state of the art" is a *relative* phrase that readers reliably hear as an *absolute* one.

**Lesson 2: before calling multiplicity, compute what chance would give — and the field size is the number you need.**

**I got this wrong in advance, and the correction is instructive.** When I shelved this paper I wrote that "ranked first in 50 of 68 internal and 20 of 24 external" was a selective-reporting problem at a scale this list had not seen: run 92 experiments and something will look good by luck.

Here is the calculation I should have done first. If several models are **equally good**, then in any one experiment each ranks first by chance, with probability 1/k for k models. So the expected number of firsts across 92 experiments is 92/k.

- **k = 2** (just one competitor): expected 46 firsts, standard deviation 4.80. Observed 70. That is **(70 − 46)/4.80 = 5.0 standard deviations** above chance, with P(≥70) ≈ **2.7 × 10⁻⁷**.
- **k = 5:** expected 18.4, observed 70 — **13.4 SD**.
- **k = 10:** expected 9.2, observed 70 — **21.1 SD**.

**So even on the most conservative assumption available — a two-horse race decided by coin flip — the result is wildly beyond chance.** You cannot get 70 wins out of 92 from luck. The multiplicity objection fails, and it fails by orders of magnitude.

**This is the second time in six entries that this has happened to me.** In entry 93 I had recorded a 1,887-of-3,210 finding as the largest multiplicity problem the list would face, and one multiplication (0.05 × 3,210 = 160.5 expected under a complete null, against 1,887 observed) dissolved it. **The habit worth building: a count that looks suspiciously high is only suspicious relative to what chance produces, and computing that takes one line.** The comparison is never against zero.

**What the objection should have been, and is.** The right criticism was never "70 of 92 might be luck." It is that **the ranking is the wrong quantity** (Lesson 1) — statistically solid and substantively uninformative. Getting the objection right required doing the arithmetic that killed the wrong one.

**The everyday version:** if someone wins 70 of 92 hands of cards you should not suspect luck — you should ask what the stakes were, and whether they were playing anyone good.

**Watch-out:** when a paper reports wins across many comparisons, the field size is the hidden parameter. Ask for k. Then compute 92/k and compare. If the observed count is close to 92/k, the ranking is noise; if it is far above, the ranking is real and you should move straight on to asking about magnitudes.

**Lesson 3: "on par with" is a positive claim, and absence of a difference is not evidence of equivalence.**

The abstract says the model performed "on par with senior radiologists." This is a **parity** or **non-inferiority** claim, and it is harder to support than a claim of superiority — which is the opposite of most people's intuition.

**Why.** Ordinary statistical testing is built to detect differences. When it finds none, there are two possible reasons: there genuinely is none, or the study was too small to see one. **These are indistinguishable from a non-significant result alone.** So "we found no significant difference between model and radiologists" is compatible with the model being substantially worse, if the study had few readers.

**What a real parity claim requires, and none of it is here:**

1. **A prespecified non-inferiority margin** — the largest difference you would accept as "on par," chosen in advance and justified clinically. For mammography that might be a tolerable loss in sensitivity, since a missed cancer is the costly error.
2. **A confidence interval on the difference**, with parity established by that interval lying entirely within the margin. Not by a p-value exceeding 0.05.
3. **Enough readers**, with a power calculation showing the study could have detected a clinically important difference.

The abstract gives no margin, no reader count, no interval and no power statement.

**A tiny worked example.** Two radiologists each read 50 cases; the model scores 84% and the radiologists 88%. With numbers that small the difference is not significant, and a paper could write "on par." But the confidence interval on a 4-point difference from 50 cases might run from −18 to +10 points — so the data are equally consistent with the model being 18 points *worse*. Calling that parity is reading the absence of evidence as evidence of absence.

**The everyday version:** tasting two coffees once each and declaring them equally good. You have not shown they taste the same; you have shown one sip cannot tell them apart.

**Watch-out:** treat "comparable to," "on par with," "non-inferior to" and "matched the performance of" as claims requiring a stated margin and a power calculation. Where those are missing, mentally rewrite the sentence as "we looked for a difference and did not find one," and then ask how hard they looked. **This also applies in the other direction, and I had to apply it to myself** — see below.

**A note on applying this to my own reading.** I noticed that VersaMammo's external win rate (83.3%) exceeded its internal one (73.5%) and flagged it as odd. Then I tested it: **Fisher's exact test on 50/68 versus 20/24 gives p = 0.413.** Not significant. So the gap is consistent with chance, and making a finding of it would have been exactly the error this lesson describes — reading a difference into noise. I dropped it to a request for one explanatory sentence. **This list has 426 techniques for interrogating papers; the same tests apply to the reader's own observations, and it is worth running them before publishing a concern.**

## 6. Jargon Translator

**Mammogram** — an X-ray of the breast, used to find cancer before it can be felt. A standard screening exam takes **four views**, two of each breast.

**Screening** — testing people with no symptoms. The contrast is **diagnostic** imaging, done because something was found.

**Foundation model** — a model trained once on a very large, varied dataset so that its learned representation can be reused for many later tasks, rather than training a separate model per task. The word's whole content is **transfer**: the claim is that one representation serves many jobs.

**Self-supervised learning** — training without human labels, by giving the model a puzzle it can mark itself (predicting a hidden patch of an image, say). It lets a model learn from hundreds of thousands of unlabelled images, which is why foundation models are feasible at all.

**Knowledge distillation** — training a smaller "student" model to imitate a larger "teacher," so you keep most of the performance at a fraction of the computational cost. The second of this paper's two pretraining stages.

**Two-stage pretraining** — here, self-supervised learning followed by distillation, before the model is adapted to any specific clinical task.

**Internal versus external validation** — internal means testing on data from the same sources used in development; external means data from somewhere else entirely. External is much the harder test, and 24 of this paper's 92 experiments are external.

**Benchmark** — a standard set of tasks and datasets on which competing models are compared. Useful for ranking models, and silent on whether any of them is good enough to use. See Lesson 1.

**"Ranked first" / state-of-the-art** — a **relative** claim: better than the specific alternatives compared against. It carries no information about absolute performance, and its meaning depends on how many models were in the comparison.

**Margin** — how far ahead the winner was. A win by 0.001 and a win by 0.05 are the same rank and very different results.

**Reader study** — a controlled experiment in which radiologists read the same cases as the model, so the two can be compared on identical material.

**Non-inferiority margin** — the largest amount by which a new thing may be worse than the standard while still counting as acceptable. Must be set *before* the study and justified clinically. Without one, a claim of parity has no content.

**Power** — the chance a study would detect a real difference of a given size. Low power means a non-significant result tells you almost nothing.

**AUC / AUROC** — the chance a model ranks a case above a non-case. 0.5 is a coin flip, 1.0 perfect. **None is reported here.**

**Calibration** — whether a predicted probability matches observed frequency. Separate from discrimination, and necessary before a score can set a referral threshold. Not reported.

**Clustering** — when measurements are not independent because several come from the same person. With four views per exam and repeat screening across years, one woman can contribute many images — which is why splits must be made at the level of the **woman**, not the image.

**Fisher's exact test** — a test of whether two proportions differ, valid with small counts. Used here on 50/68 versus 20/24, giving p = 0.413.

**TRIPOD+AI** — the reporting checklist for AI prediction models. Not named in the abstract.

## 7. What You Can (and Can't) Say

**You can say:**

- A team built **VersaMammo**, a foundation model for mammogram interpretation, trained on **679,911 images** described as the largest multi-institutional mammogram collection to date, using self-supervised learning followed by knowledge distillation.
- It was evaluated across **92 experiments spanning 5 clinical task types**, including **24 external** validation experiments — a broader evaluation than most work in this area.
- It **ranked first in 50 of 68 internal and 20 of 24 external** experiments, so **first in 70 of 92 overall (76.1%)**.
- That win rate is **far beyond chance**: even against a single competitor on a coin-flip null it is about **5 standard deviations** above what luck would produce.
- A controlled reader study reported performance the authors describe as "on par with senior radiologists."

**You can't say:**

- **"VersaMammo is as accurate as a radiologist."** "On par" is a parity claim with no stated margin, no reader count, no confidence interval and no power calculation. On the evidence available it may mean only "we looked for a difference and did not find one."
- **"VersaMammo achieves state-of-the-art accuracy for reading mammograms."** It achieves state-of-the-art *ranks*. **The abstract reports no accuracy, no AUC, no sensitivity and no specificity** — so nobody reading it can say how accurate it is, only that it beat its comparators.
- **"It beat every other model."** It was beaten in **22 of 92 experiments** — 18 internal and 4 external, nearly a quarter of its own benchmark. Which ones is not stated.
- **"It outperformed N competing models."** The number of comparators is not reported, so the size of the achievement cannot be judged. First of two and first of twenty are different things.
- **"It generalises better than it fits"** — from the external win rate (83.3%) exceeding the internal (73.5%). I tested that gap: **p = 0.413**, not significant. It is consistent with chance.
- **"It was trained on 679,911 patients."** Those are **images**. Standard mammography is four views per exam, so the corpus is on the order of 170,000 exams and fewer women than that. Patient, exam and institution counts are not reported.
- **"It's ready for screening programmes."** No absolute performance figures, no calibration, no prospective evaluation, no trial, and no stated code or model availability.
- **Anything about the methods.** Competitor identities, win margins, the five task types, reader-study design, calibration, funding and competing interests are all in a paper I could not read; my concerns are questions.

**This is education, not medical advice.** If you are due for a mammogram, or have been called back after one, the people to talk to are your doctor and the breast service. AI tools are already in use in some screening programmes under specific regulatory approvals, and this is not one of them — VersaMammo is a research model. Nothing here changes screening recommendations or how your images will be read.

## 8. Bottom Line for Your Life

**For reading papers:** three habits, and one of them is about reading yourself.

**Separate the relative claim from the absolute one.** "Ranked first," "state-of-the-art," "outperformed existing methods" are all *relative*: they say the model beat its comparators. They carry no information about whether it is good enough for the job. The two numbers that convert a rank into information are the **absolute value** and the **margin of victory** — and when a paper reports 92 experiments and not one performance figure, as this abstract does, you have learned who won a race whose finishing times are secret.

**Before calling multiplicity, compute what chance would produce.** I shelved this paper expecting its 92 experiments to be a winner's-curse problem, and one line of arithmetic showed otherwise: even against a single competitor, 70 wins in 92 is five standard deviations beyond luck. That is the second time in six entries I have had to retract a multiplicity worry. **The comparison is never against zero — it is against what the null actually gives**, and for ranking claims the hidden parameter you need is how many models were in the race.

**And run your own tests on your own observations before publishing them.** I noticed the external win rate exceeded the internal one and thought it odd. Fisher's exact test said p = 0.413 — noise. Had I written it up as a finding, I would have committed exactly the error I spend these summaries warning about. **The techniques in this list are not only for other people's papers.**

**For the subject itself:** the ambition is sound. Mammography screening is high-volume, repetitive, and consequential, and a representation learned once from hundreds of thousands of images that transfers to many downstream tasks is a genuinely useful thing to build — far more useful than a hundred bespoke single-task models. Testing it across 92 experiments with 24 external validations is a serious attempt to show that transfer actually happens, which is more than the word "foundation model" usually earns. Entry 93 in this list used the same term with no external cohort at all.

What the paper establishes, as far as I can see it, is that this representation beats its comparators in about three-quarters of a broad benchmark, and that the margin by which it does so is unknown. What it does not establish — and could, in a Methods section I cannot read — is whether the model is accurate enough to read a mammogram, whether its probabilities can be acted on, where the 22 losses cluster, or whether "on par with senior radiologists" means anything more than a null result from a small reader study.

A closing note on access. The licence field told me in one call that this paper is closed and no free copy is coming — the same check that told me two days ago that another paper in the same journal, on the same day, was open. **Of the last eight papers this list has decoded, seven were readable only as abstracts.** That is not bad luck in sampling; it is what the field's highest-impact journals now are. For this paper the cost is specific and measurable: a reader without a subscription gets 92 experiments summarised as a win count, and no way to find out how good the winner was.

---

## Appendix: pre-registered questions, verification, landmark screen, and status on 2026-12-05

### The three questions written down before reading, and two corrections to my own expectations

Recorded on 2026-12-03 and sharpened on 2026-12-04.

**Question 1.** *"Were the 92 experiments and the ranking metric PRESPECIFIED or assembled after the fact, and is 'first in 50 of 68' a primary analysis or a tally (311, 401, 410)? Note that 92 experiments make best-of-92 exactly the quantity that does not replicate."*

**Not answerable from the abstract — and the premise was wrong, which is the more useful outcome.** Whether the benchmark was prespecified is not stated, and there is no registry for a model-development paper (entry 96 established that this genre has none). **But the winner's-curse worry I shelved the paper on does not survive arithmetic.** If models were equally good, each ranks first with probability 1/k; even at **k = 2**, the expected count is 46 with SD 4.80, and the observed 70 is **5.0 SD above chance** (P ≈ 2.7 × 10⁻⁷). At k = 5 it is 13.4 SD; at k = 10, 21.1 SD. **You cannot get 70 of 92 from luck.** This is the second time in six entries a multiplicity worry of mine has dissolved on one multiplication — entry 93 was the first. Became technique 428.

**The objection that replaced it is stronger: the ranking is the wrong quantity.** Became technique 427.

**Question 2.** *"'On par with senior radiologists' is a PARITY claim: what is the non-inferiority MARGIN, how many readers, and was the study POWERED FOR EQUIVALENCE or merely failing to find a difference (367, 423)?"*

**Not answerable, and every component is missing: no margin, no reader count, no cases per reader, no confidence interval on the difference, no power statement, and no operational definition of "senior."** So the claim cannot be distinguished from a null result in an underpowered comparison. Became technique 429.

**Question 3.** *"Which 18 internal and 4 external experiments did it LOSE, and is there a pattern (394, 418)?"*

**Not answerable — not one of the 22 losses is identified.** Re-derived precisely: **lost 18 of 68 internal (26.5%), 4 of 24 external (16.7%), 22 of 92 overall (23.9%)**. Whether they cluster by task type, dataset or institution is the most informative question in the benchmark and is entirely invisible.

**A fourth finding I had not pre-registered, and it is the entry's centre:** **the abstract contains no performance value of any kind.** I checked for each of: AUC, accuracy, sensitivity, specificity, confidence interval, competitor count, win margin, reader count, non-inferiority margin, and patient/exam/institution counts. **None is present.** A paper reporting 92 experiments and zero measurements. Became technique 427, and it is why technique 424 — convert accuracy to an error rate and compare against what the task tolerates — **could not be applied at all**, there being no accuracy to convert.

**A fifth, and a correction to myself:** I flagged the external win rate (83.3%) exceeding the internal (73.5%) as an oddity, then tested it. **Fisher's exact on 50/68 versus 20/24 gives p = 0.413 — not significant.** The gap is consistent with chance and I dropped it from a finding to a request for one explanatory sentence. Became technique 431, on applying 367 to one's own observations.

### Verification performed

Arithmetic checked with an independent script (`verify_versamammo.py`).

**Confirmed internally consistent:** 68 internal + 24 external = **92** ✓, matching the stated total.

**Derived by me, not in the paper:**

- Win rates: **73.5%** internal (50/68), **83.3%** external (20/24), **76.1%** overall (70/92)
- **Loss counts: 18 internal (26.5%), 4 external (16.7%), 22 of 92 overall (23.9%)**
- Chance baselines for "ranked first" at various field sizes k: expected **46.0** firsts at k=2 (SD 4.80, observed **5.0 SD** above, P ≈ 2.67 × 10⁻⁷); **18.4** at k=5 (13.4 SD); **9.2** at k=10 (21.1 SD); **4.6** at k=20 (31.3 SD)
- Internal versus external win rate: **Fisher's exact p = 0.413**, not significant
- Scale in other units: 679,911 images ÷ 4 views = **169,977.75** exams, **not a whole number**, so the corpus is not uniformly four-view; ~**339,956** exams at two views; women fewer still, since screening repeats
- Experiments per task type: 92 / 5 = **18.4**

**Not retrievable (statements about my access, not the paper):** the entire Methods section; every performance value; the number and identity of competing models; the margin of any win; which 22 experiments were lost; the names of the five clinical task types; the reader study's design, reader count, margin and power; patient, exam and institution counts; the train/test split unit; calibration; code and model availability; funding; competing interests; and any reporting guideline.

**Licence, re-confirmed:** *"© 2026. The Author(s), under exclusive licence to Springer Nature Limited"* — Springer Nature's **subscription** form, against the bare "© The Author(s)" that marked entry 96 as open access in the same journal on the same day. **PMC re-checked today: still no copy.** So this entry is **final, not provisional**.

**Link verification:** the DOI was searched against the live PubMed index today and resolves uniquely to PMID 43126994; the article record was retrieved from the live PubMed record on 2026-12-03 with its licence checked the same day; PMC availability re-checked today. Publisher and resolver hosts DNS-blocked, so live-record verification is the basis per the standing rule. **Nothing was reproduced that was not read.**

### Landmark screen, 2026-11-28 → 12-05

**Four records, all previously assessed, nothing new.** **43126994** — today's pick. **43126993** — ORacle, entry 96. **43127050** — the *Nature* Perspective on AI and public-opinion research, out of scope. **43112877** — ScreenTrustMRI, entry 94. The *Nature* Author Correction (43104024) has now dropped out of the rolling window after seven consecutive days of assessment. **The queue was not displaced.**

### Watch items checked today

**PMID 43126993 (ORacle, entry 96): no PMC copy yet.** Its copyright line is Springer Nature's open-access form, so one is still expected; the scheduled re-check remains **around 2026-12-17**, and the entry should be re-graded then, when its event rates, clinician protocol, lead-gap handling and calibration become checkable.

### Status

**Queue:** entry 98 is the list's first decode of a **benchmark-sweep** paper — one whose central result is a win count rather than a measurement.

**Shelf: ONE spare, and a RESTOCK IS NOW BLOCKING.**

- **(T)** the *Lancet Digital Health* AI-literacy systematic review, PMID 43078740, OSF-preregistered — **and technique 422 downgraded that preregistration's value on 2026-12-04, since OSF is as unreachable here as PROSPERO.** It remains a worthwhile decode on its substance (70 studies, 21 countries, 4,095 records screened, and clinicians' own top-ranked competency need being the ability to appraise AI before adoption), and it is the only remaining spare.

**The restock must happen in the next run**, by the method established on 2026-12-03: topic-search, then `get_article_metadata` in small batches to read the PMC identifier directly (the `pmc[sb]` filter returns nothing in this environment), then a **licence check on every survivor before anything is shelved** — reading the copyright **statement** and not only the open-access flag (421). **And registration should be counted only where a tool reaches the registry** (422): clinical-trial registries yes, PROSPERO and OSF no.

**The access constraint, quantified again.** **Seven of the last eight decodes have been abstract-only.** Entry 96 is the sole provisional one. This is a property of the field's highest-impact journals, not of the sampling, and the licence check settles it in one call per candidate.

**Standing watch items:** PM Heart trial results (protocol PMID 42893738), quarterly. **NCT04832594** (ScreenTrustMRI), quarterly — harms data, the composite's component breakdown, the baseline-MRI detection count. **PMID 43126993** (ORacle), re-check around 2026-12-17 for a PMC copy and re-grade.

**Standing offers, not yet taken up:** upgrade the abstract-only entries (Gulshan #2, Ardila #8, McKinney #10, Gabet #93, Salim #94, Croon #95, Ghanem #96, Gorenshtein #97, Huang #98) if PDFs are supplied — **entry 98 would benefit as much as any, since a single table of per-task metrics would turn its ranks into measurements**; retrofit summary #1 (Vishwanath) with a Statistics Spotlight; upgrade entries 68, 76 and 82 if PMC bodies appear.

**Techniques added today: 427–431.** The queue now holds 431 numbered techniques.

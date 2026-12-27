# 47 studies asked whether the plan looked right. Six asked whether anyone got better.

**Entry 119 — decoded 2026-12-27**

Wu J, Yu X, Ho IMK, Poon ET, Yang X, Liu H.
"Large Language Model-Generated Exercise Prescriptions and Training Plans: A Systematic Review of Content Evaluation and Implementation Evidence."
*Journal of Sports Science and Medicine* 2026;25(4):1078–1108.

Sports Coaching College, Beijing Sport University, with the Technological and Higher Education Institute of Hong Kong, the University of Zagreb, the Chinese University of Hong Kong, Beijing Forestry University, and the University of Limerick.

**Verified source links**

- DOI: https://doi.org/10.52082/jssm.2026.1078
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43129713/
- PubMed Central record: https://pmc.ncbi.nlm.nih.gov/articles/PMC13826523/ (deposit exists; **see the access note below — the full text could not be retrieved from it**)

**Basis of this analysis: THE STRUCTURED ABSTRACT AND THE AUTHORS' FOUR "KEY POINTS" ONLY. THIS IS AN ABSTRACT-ONLY DECODE, AND THE GRADE IS CAPPED BECAUSE OF IT.** **According to PubMed**, this is the record for [DOI 10.52082/jssm.2026.1078](https://doi.org/10.52082/jssm.2026.1078).

**What was tried, and what failed — recorded in full, because this is a new failure mode for this list.** The paper was shelved on 2026-12-14 *because* a PubMed Central deposit existed, which normally guarantees full text. **At decode the deposit is confirmed present (PMC13826523) but PMC returned no full text, reporting that some publishers do not permit it to release their full text as XML.** Four further routes were then tried and all failed: the PMC article page, the publisher's own page, and the DOI resolver were each refused at this environment's network proxy; the secondary record store reports `hasFulltext: false` with a null full-text field; and a preprint lookup returned no candidates. **Five routes, no full text.** The analysis below rests on the abstract and the Key Points, which are unusually informative, and the limits of that are stated throughout rather than glossed.

**A second verification failure, recorded rather than smoothed over.** The review states a PROSPERO registration, **CRD420261306360**. **That identifier could not be checked from here** — the registry was unreachable when this paper was shelved, and today every external article host was refused at the proxy, so no verification route exists in this environment. **It is therefore recorded as asserted but unverified.** That is not an accusation; it is the distinction between a registration that has been *stated* and one that has been *checked*, and this list keeps the two apart on principle.

**Link verification basis:** the PubMed record and the PMC identifier were retrieved live and both return title, author list, journal, volume, issue, pages and DOI matching the text quoted here. Publisher and resolver hosts are blocked, so the live PubMed and PMC records are the verification basis.

**Why this paper, today.** It was shelved on 2026-12-14 for one number: **47 versus 6**. This list has argued paper by paper — at entries 97 and 106 especially — that the literature on language models in health care measures whether the output *looks* right far more often than whether anyone *gets better*. This review screened 9,828 records and counted the ratio.

## 1. The Gist

If you ask a chatbot for a twelve-week running plan, you will get one. It will have weeks, days, distances and rest. **The question this review asks is whether that plan is any good — and, separately, whether anyone who followed one ended up fitter or safer.**

The authors searched eleven database sources for everything published between January 2022 and October 2026 on exercise prescriptions and training plans written by general-purpose language models. **They screened 9,828 records and included 52.**

**Then they sorted those 52 by what each one actually measured, and this is the finding.**

**Forty-seven of them evaluated the generated content** — they showed plans to experts, who rated them for accuracy, appropriateness or quality.

**Six of them followed actual participants** who used model-generated guidance to see what happened.

(One study did both, which is why 47 and 6 add to 53 rather than 52.)

**So about nine in ten studies in this field asked whether the plan looked right, and about one in ten asked whether it worked.**

**What the 47 found.** Models "produced recognizable program structures and sometimes received favorable expert ratings" — but with recurring failures in **exercise dose, progression, individualization, and safety-related guidance.** Pause on that list. Dose is how much. Progression is how it gets harder. Individualization is whether it fits *you*. Safety is what not to do. **Those four things are what make a prescription a prescription rather than a list of exercises.** The authors put it plainly in their own summary: the models "could draft structured plans, but the plans did not consistently specify the exercise dose, explain how to progress training, or address individual needs and safety precautions."

**What the six found.** "Mixed, context-specific findings limited by small samples, short follow-up, unclear allocation procedures, missing data, or uncontrolled confounding." And then the sentence that matters: these studies **"did not establish consistent comparative benefits, sustained effectiveness, or the safety of autonomous exercise prescription."**

**Read those together and the honest summary of this entire literature is: after 9,828 records screened and 52 reports included, the number of studies establishing that a person benefited is zero.** Not "small"; not "preliminary". The six that looked could not establish it.

**And the authors say so.** Their conclusion "does not support replacing qualified coaches, exercise professionals, or healthcare professionals," and asks for "adequately powered comparative designs." **A review declining to overclaim on behalf of the field it reviews is rarer than it should be, and it is the main thing this entry credits.**

**The single best sentence in the paper, worth memorising:** *"Higher ratings alone do not establish that a plan produces better outcomes when followed."*

## 2. Study Snapshot

**Design.** Systematic review following **PRISMA 2020**, typed by the National Library of Medicine as a Systematic Review. **Registered in PROSPERO as CRD420261306360 — asserted, not verifiable from here.**

**Search.** **PubMed, Web of Science Core Collection, and nine EBSCOhost sources** — eleven sources in total. Reports published **1 January 2022 through 5 October 2026** (30 September for EBSCOhost).

**Eligibility.** Reports providing "separately evaluable assessments of exercise-specific content or participant outcomes following implementation of model-generated guidance." **General-purpose large language models**, not purpose-built exercise software.

**Yield.** **9,828 records identified → 52 reports included.** By subject: **12 on training plans, 40 on exercise prescriptions** (12 + 40 = 52, which checks). By what was measured: **47 evaluated generated content, 6 examined participant-level implementation, 1 contributed to both** (47 + 6 − 1 = 52, which also checks).

**Appraisal — two instruments, for two different things.** A **METRICS-informed descriptive appraisal** assessed reporting features. The **Mixed Methods Appraisal Tool (MMAT)** evaluated the quantitative implementation components.

**Synthesis.** **Narrative.** "Heterogeneity in methods and outcomes precluded meta-analysis" — no pooled estimate. **"Evidence certainty was not formally assessed"** — no GRADE.

**Findings on content (the 47).** Recognizable program structures; sometimes favourable expert ratings; recurring limitations in dose, progression, individualization and safety guidance. **More detailed prompts "improved selected ratings in some tasks, but benefits were inconsistent."**

**Reporting gaps named in the primary studies.** **Model settings, query timing, repeated generation, and rater reliability.** Section 5 explains why the last two in particular are not minor.

**Findings on implementation (the 6).** Mixed and context-specific, limited by small samples, short follow-up, unclear allocation, missing data and uncontrolled confounding. **No consistent comparative benefit, no sustained effectiveness, no established safety of autonomous prescription.**

**Conclusion.** Supports "further evaluation of LLM-generated drafts with professional review and supervision"; **does not support replacing qualified professionals.**

**Not available to this analysis, because full text could not be retrieved:** the PRISMA flow detail behind 9,828 → 52, the screening and extraction procedures, the per-study characteristics of the 52, **the individual designs, sample sizes and follow-up of the six implementation studies**, the MMAT scores, the METRICS appraisal results, funding and competing interests, and whether prompt variants were prespecified anywhere.

## 3. How Strong Is This Evidence? (Grade 3 out of 5 — capped by access, not by apparent quality)

**This grade needs explaining, because it is lower than the paper probably deserves.**

**On the abstract alone, this looks like a 4.** It follows PRISMA 2020, states a registration, searches eleven sources across nearly five years, uses two appraisal instruments for two different purposes, **declines to meta-analyse rather than forcing a pooled number out of incompatible studies**, and **declines to conclude in its own field's favour**. Every one of those is a mark of a careful review.

**But a systematic review's quality lives almost entirely in its methods, and I could not read them.** I cannot check the search strings, the screening procedure, whether screening was done in duplicate, how disagreements were resolved, the extraction form, the appraisal results, or — most importantly for the central claim — **the individual characteristics of the six implementation studies that carry the entire outcome argument.** The headline ratio of 47 to 6 is a count I am taking on trust from the abstract.

**So the cap reflects what could not be verified, and this list grades verified evidence.** Awarding a 4 on the strength of a well-written abstract would be exactly the behaviour this reading list warns against in other papers.

**What would lift it to a 4, concretely:** the PRISMA flow diagram, the characteristics table for the 52 reports, and the six implementation studies' designs and sample sizes. **What would lift it to a 5:** those, plus a formal certainty assessment, plus a verifiable PROSPERO record matching the published methods.

**What the grade is NOT saying.** It is not saying the review is unreliable, and it is not a judgement on the authors. **The internal arithmetic that can be checked, checks** — 12 + 40 = 52 and 47 + 6 − 1 = 52 both reconcile exactly, which is a small but real sign of care. **And the conclusions are drawn in the cautious direction**, which is the direction in which a narrative synthesis is least likely to mislead.

**A 3 here means: trust the structural finding, treat the rest as unverified, and read the full text before citing any specific number from it.**

## 4. The Editor's Concerns

**First, and it is the authors' concern too: the field has been measuring the wrong thing, and this review proves it with a count.**

**Forty-seven studies rated text. Six followed people.** That is not a criticism of this review; it is this review's finding, and it is the most useful thing in it. **But it reframes every confident headline about chatbots and exercise advice**, because almost all of them come from the 47 — and a favourable expert rating of a document is a statement about the document.

**Second: "sometimes received favorable expert ratings" is a count of studies, not a weighted estimate — and it cannot be anything else.**

The review states that heterogeneity "precluded meta-analysis" and that "evidence certainty was not formally assessed." **With no pooling and no GRADE, the synthesis is necessarily narrative**, so words like "sometimes" and "inconsistent" describe how many studies pointed which way, not how much evidence there is. **Vote counting treats a 20-rater study and a 200-rater study as one vote each** and ignores how big each effect was.

**The mitigating fact, and it matters: the vote count is pointed at insufficiency, not at success.** The review uses the narrative synthesis to say the evidence does not establish benefit. **That is the direction in which vote counting is least dangerous** — concluding "we cannot tell" from a messy pile of studies is far safer than concluding "it works". A review that had tallied the same 47 studies and announced that chatbots write good exercise plans would be making a serious error. This one does not.

**Third: "more detailed prompts improved selected ratings in some tasks, but benefits were inconsistent" is a selective-reporting problem in the underlying studies.**

**"Selected ratings" and "some tasks" are the vocabulary of results chosen after the fact.** If a study tries several prompt styles across several tasks and several rating dimensions, some combination will look better by chance alone. **Whether any of those comparisons were prespecified is exactly what I could not check without the full text** — and the review's own list of reporting gaps suggests the primary studies were not in the habit of prespecifying much.

**Fourth, and this one is specific to language models: "repeated generation" appears in the list of reporting gaps, and it is not a minor omission.**

**Ask a model the same question twice and you get two different plans.** A study that queries once, shows that single output to raters, and reports a score has measured one draw from a distribution whose spread it never estimated. **The reported number then carries an uncertainty nobody computed.** Section 5 develops this; it is the most transferable idea in the paper and connects directly to entry 115, where every one of 23 studies that looked for output instability found it.

**Fifth: "rater reliability" is also on the gap list, and when your outcome is a human judgement, the raters are the measuring instrument.**

If a plan's quality is a 1-to-5 score from two experts and nobody reports how often those experts agreed, **the headline score has unknown measurement error.** Section 5 covers this too.

**Sixth, on what cannot be assessed at all.** **Funding and competing interests do not appear in what could be retrieved**, so sponsorship is recorded as unresolved rather than inferred. **The PROSPERO identifier is asserted and unverified.** And the **publication venue is a specialist sports-science journal** rated at the baseline peer-reviewed tier by the journal-quality measure available here — which is a fact about the venue, not a judgement of the work, and is noted only because readers weighing a single review should know it is not appearing in a general medical journal.

## 5. Statistics Spotlight

Three ideas, and the first is the reason this paper was shelved.

### A. Content ratings are a surrogate outcome — and a three-link chain is only as strong as the links nobody measured

**What it is.** A **surrogate outcome** is something you measure *instead of* the thing you actually care about, because it is faster or cheaper. Cholesterol instead of heart attacks. A test score instead of whether someone can do the job. **An expert's rating of an exercise plan instead of whether the person who followed it got fitter.**

**How this paper applied it.** The review's central split *is* this distinction, quantified: **47 reports measured the surrogate (content quality), 6 measured the outcome (what happened to participants).** And the authors state the inferential gap outright: **"Higher ratings alone do not establish that a plan produces better outcomes when followed."**

**The theory, as a chain.** For a chatbot exercise plan to help somebody, three things must all be true:

1. **The plan is sound.** ← measured 47 times
2. **The person actually follows it.** ← barely measured
3. **Following it makes them fitter or safer, more than whatever they'd have done otherwise.** ← measured 6 times, inconclusively

**A rating establishes link one only.** And link two is where exercise interventions historically fail — adherence, not plan quality, is the usual reason people do not get fitter. **So the literature has concentrated on the link least likely to be the bottleneck.**

**The everyday version.** Imagine rating restaurants by how appetising the menu descriptions are. You could do that 47 times, very rigorously, with trained menu-raters, and learn a great deal about menu-writing. **You would learn nothing about the food.** Six people did eat there, and they could not agree whether the meal was any good.

**Watch out for:** this is the single most common headline shape in the language-models-in-health literature — "model-generated advice was rated appropriate by specialists", "comparable to clinician responses", "accurate in X% of cases". **Every one of those is a statement about text.** The question to ask is always: *did anyone follow this advice, and what happened to them?* When the answer is no, the finding may still be worth having — but it is evidence about a document, not about care. **The reason this entry exists is that somebody finally counted how lopsided the ratio is: roughly nine to one.**

### B. When the outcome is a human rating, the raters are the instrument — so ask how much they agreed

**What it is.** **Inter-rater reliability** is how much two or more people assessing the same thing give it the same score. **It is reported as a statistic — Cohen's kappa for two raters on categories, weighted kappa or an intraclass correlation for scores — and it is not the same as the percentage of times they agreed.**

**How this paper applied it.** The review lists **rater reliability among the recurring reporting gaps** across the 47 content studies. So in much of this literature, the quality score *is* the outcome, and **how reliably that score could be produced often went unreported.**

**The theory, and why raw agreement misleads.** Suppose two experts each rate plans "adequate" or "inadequate", and each calls 90% of plans adequate. **They would agree about 82% of the time purely by chance** — 0.9 × 0.9 plus 0.1 × 0.1. So "our raters agreed 85% of the time" sounds reassuring and is barely better than two people answering at random with the same habit. **Kappa exists to subtract that chance agreement**: it asks how much of the agreement beyond chance was achieved, so a kappa near 0 means the raters added nothing, and a kappa near 1 means they genuinely saw the same thing.

**The everyday version.** Two judges score a diving competition. If both reflexively give nearly everyone a 7, their scores will look highly consistent — and tell you nothing about the dives. **Consistency that comes from a shared habit is not the same as consistency that comes from seeing the same thing.**

**Watch out for:** any paper whose outcome is a quality, accuracy or appropriateness score and which does not report an agreement statistic. **Without it, you do not know whether the headline number is a measurement or an opinion.** Also watch for the opposite failure: a single rater, where no agreement statistic is even possible — then the finding is one expert's view, however many decimal places it carries.

### C. A stochastic system queried once has a variance you never measured

**What it is.** Language models are **stochastic** — they sample from a distribution of possible answers, so the same question produces different outputs on different occasions. **"Repeated generation" means asking more than once and reporting the spread.**

**How this paper applied it.** The review names **repeated generation** — along with **model settings** and **query timing** — among the recurring reporting gaps. In other words, across much of this literature it is unclear how many times each prompt was run, at what settings, when, or how much the answers varied.

**The theory.** Ask once, rate that output, and your study reports a single draw from an unmeasured distribution. **The published score then has two sources of error — the raters' and the model's — and only one of them, at best, was estimated.** Query timing compounds it: commercial models are updated without notice, so "GPT-4 scored 4.1 out of 5" is a measurement of a specific model version on a specific date, not a durable property.

**The everyday version.** Measuring a room with a tape measure that gives a slightly different answer each time you pull it out. **One measurement is not wrong — it is just a number with an error bar you declined to calculate.** The fix is cheap: measure five times and report the spread.

**Watch out for:** any evaluation of a language model that reports one number per prompt. **Ask how many generations, at what temperature, on what date, against which model version.** This connects directly to entry 115, where **every one of the 23 reviewed studies that examined output stability found instability** — so this is not a hypothetical risk but the documented default behaviour.

## 6. Jargon Translator

**Large language model (LLM)** — the technology behind chatbots. **General-purpose** here means an off-the-shelf chatbot, not software built for exercise.

**Exercise prescription** — a structured plan specifying what exercise, how much, how often, how hard, and how it progresses. **Dose, progression, individualization and safety are its defining components** — the four this review found were most often missing.

**Systematic review** — a review that states its search and inclusion rules in advance so others can reproduce it, as opposed to an author summarising what they happen to know.

**PRISMA 2020** — the reporting checklist for systematic reviews.

**PROSPERO** — the public register where reviews record their plan before starting, so that changes of plan are visible. **CRD420261306360 is this review's stated identifier; it could not be verified from here.**

**METRICS** — a reporting checklist specific to studies evaluating generative AI in health.

**Mixed Methods Appraisal Tool (MMAT)** — an instrument for judging study quality across different designs.

**Narrative synthesis** — describing findings in words because the studies are too different to combine numerically.

**Meta-analysis** — pooling results into one weighted estimate. **"Precluded by heterogeneity" means the studies were too dissimilar to pool honestly** — a legitimate reason not to.

**GRADE / certainty of evidence** — a formal rating of how much confidence a body of evidence deserves. **"Not formally assessed" means this step was not done.**

**Implementation study** — one that gives the thing to real people and measures what happens, as opposed to evaluating the output on its own.

**Surrogate outcome** — a stand-in measure used instead of the outcome you actually care about.

**Inter-rater reliability / Cohen's kappa** — how much independent assessors agree, after subtracting the agreement expected by chance.

**Stochastic** — produces a different answer each time it is asked.

## 7. What You Can (and Can't) Say

**You can say:** a PRISMA 2020 systematic review screened 9,828 records across eleven database sources and included 52 reports on exercise prescriptions and training plans generated by general-purpose language models.

**You can say — and this is the headline —** that **47 of those 52 evaluated the generated content while only 6 followed actual participants**, and that the six **"did not establish consistent comparative benefits, sustained effectiveness, or the safety of autonomous exercise prescription."**

**You can say** that models produced recognizable plan structures but with recurring failures in **exercise dose, progression, individualization and safety guidance** — the components that make a prescription a prescription.

**You can say** that the authors conclude the evidence **"does not support replacing qualified coaches, exercise professionals, or healthcare professionals."**

**You cannot say** that chatbot exercise plans have been shown to work. **Six studies looked and could not establish it.**

**You cannot say** they have been shown not to work either. **"Did not establish" is not "ruled out"** — small samples and short follow-up produce uninformative nulls, which is the opposite of a precise one.

**You cannot say** that favourable expert ratings mean the plans are safe or effective. **The authors say the reverse in their own words.**

**You cannot say** that better prompting fixes it. **"Improved selected ratings in some tasks, but benefits were inconsistent"** is a weak and selectively-reported finding.

**You cannot cite specific numbers from this review beyond the ones above.** **This decode is abstract-only** — the per-study detail, the appraisal results and the flow diagram could not be retrieved.

**You cannot treat the registration as verified.** The PROSPERO identifier is stated by the authors and **could not be checked from this environment.**

## 8. Bottom Line for Your Life

**If you have asked a chatbot for a workout plan — and plenty of people have — here is the state of the evidence.** It will give you something that looks like a training plan, and experts who have reviewed such plans often find the shape of them reasonable. **What those plans most often get wrong is how much, how to progress, how to fit it to you, and what to be careful of.** If you are healthy and the plan is "walk more, start gently," the stakes are low. **If you have a heart condition, a recent injury, or are returning to exercise after a long gap, those four things are the whole ballgame** — and they are precisely the parts the models handle worst.

**The useful move is the one the authors recommend: treat the output as a draft.** A chatbot plan is a reasonable starting point to take to a physiotherapist, a coach or your doctor — "here's what I was thinking, what's wrong with it?" is a much better question than either following it blindly or not asking at all.

**And the habit worth stealing, which applies far beyond exercise:** when something is praised as high quality, **ask whether anyone measured what happened to the people who used it.** This review found roughly nine studies rating the output for every one that followed a human being. **That ratio shows up everywhere** — in software, in training programmes, in policy. *It was rated highly* and *it worked* are different claims, and the first is much cheaper to produce.

*This is education, not medical advice. Decisions about exercising with a heart condition, an injury, or any medical diagnosis belong with you and your own clinician — which is, as it happens, this review's own conclusion.*

## Appendix: access failure, the four pre-registered questions, landmark screen, and status

**THE ACCESS FAILURE IS THE FIFTH TOOL-AVAILABILITY FINDING OF THIS LIST, AND THE MOST INSTRUCTIVE.** The previous four were the secondary full-text tool going paid (entry 108), the GitHub server retirement, rate limiting on the primary literature tool (entry 114), and that tool's date filters silently malfunctioning (entry 117, confirmed again at 118 and 119). **This one is different in kind: the licence check at shelving did its job correctly and still produced a wrong prediction.** A PMC deposit was confirmed present on 2026-12-14, which has meant full text on every prior occasion. **At decode, PMC held the record but would not serve its full text, reporting that some publishers do not permit XML release.** **The standing rule was already right — "PMC copy PRESENT, so EXPECT FULL TEXT — confirm by fetching the body (421)" — and confirming by fetching the body is exactly what caught this.** The rule stands, strengthened: **a PMC identifier predicts full text; it does not guarantee it, and the only proof is the retrieved body.**

**The four pre-registered questions, answered honestly — two of four.** **(1) Is "sometimes received favorable expert ratings" a count of studies rather than a weighted estimate? YES, NECESSARILY — the review states that heterogeneity precluded meta-analysis and that evidence certainty was not formally assessed, so no weighted estimate exists; 384's vote-count problem applies, though it is mitigated because the count is pointed at insufficiency rather than at success.** **(2) Extract the six implementation studies' designs, sample sizes and follow-up individually — NOT ANSWERABLE WITHOUT FULL TEXT. Only the aggregate critique is available (small samples, short follow-up, unclear allocation, missing data, uncontrolled confounding). This was the question that most needed the body of the paper, and it is the clearest cost of the access failure.** **(3) Were prompt variants prespecified anywhere? NOT ANSWERABLE. The phrasing "improved selected ratings in some tasks" is consistent with post-hoc selection, and the review's own gap list suggests prespecification was rare, but neither can be confirmed.** **(4) Does the review report that LLMs reproduce the FORM of a training plan without its content, and do the authors say so plainly? YES ON BOTH — and this shelf prediction was confirmed almost verbatim. The recurring limitations are "exercise dose, progression, individualization, and safety-related guidance", and Key Point 2 states that models "could draft structured plans, but the plans did not consistently specify the exercise dose, explain how to progress training, or address individual needs and safety precautions." The shelf entry's hypothesis, written two weeks before the paper was read, was that the review "may be reporting that LLMs reproduce the FORM of a training plan without its content". It is.**

**The comparison the shelf entry set up, now resolvable.** Against entry 106, this review **explicitly declines to claim replacement** and asks for "adequately powered comparative designs." **That makes it the systematic-review analogue of entry 107 declining its own headline** — a paper refusing to overclaim on behalf of its field. **Credited, and it is the main reason the grade is capped by access rather than by quality.**

**Landmark check, 2026-12-20 → 12-27 — THIRTY records reviewed, nothing displaced today's paper.** Run through the fallback database, the primary tool's date filters being still untrusted; the fallback again returned records in the expected range. Four were already in the index or queue. **Thirteen were CONFERENCE ABSTRACTS from a single neurology meeting, declined by genre as a block** — they carry no peer-reviewed full report, and several have no PMID at all, which is itself the reason to decline them. **Notable among them for the record: "External Validation Reveals Dataset-dependent Performance Of Cortical Thickness-based Machine Learning Models", which sits exactly on this list's transportability thread (499, 519, 523) and would be a strong candidate if it ever appears as a full paper — WATCH FOR IT.** Declined by genre as reviews, editorials or conceptual pieces: 43237331, 43233843, 43173054, 43231540, 42535540, and 43229590 ("Do large language models 'hallucinate' electric sheep?", a terminology argument in *Brain* — interesting, but not evidence). Declined by subject as cognitive science rather than clinical care: 43222595. Reviewed and held without shelving: 43222484 (supervised machine learning versus LLMs for screening speech difficulties — a genuine comparative evaluation, but narrow), and **the JAMA Ophthalmology pair 43231447 ("Combining Blinding and Evidence Checks in Large Language Model Peer Review") and 43231477 ("Author Status and Large Language Model Evaluation of Ophthalmology Abstracts") — the second of which is a genuine BIAS EXPERIMENT, testing whether a model's evaluation of an abstract shifts with the authors' prestige. Both are likely short research letters; NOTED AS CANDIDATES rather than shelved, since the shelf is full.**

**NO RESTOCK TODAY. The shelf stands at THREE after this tick, and the threshold is two.** **One candidate pre-identified for the next restock, following the practice that worked at entry 118: PMID 43234281, "Automated methods for linkage between clinical trial registrations and corresponding publications: a scoping review", *Journal of Clinical Epidemiology*, 2026-12-23. It earns the pre-identification because registry-first retrieval is this list's single most productive habit (455, 466, 472, 504, 513, 517) and this paper is about automating exactly that linkage — so it is the one paper this year most likely to improve the method rather than supply another case. Re-fetch its metadata and licence afresh at restock; nothing is verified beyond title, journal, PMID and date.**

**Shelf status: THREE.** Order: **(AA)** RaDaR (PMID 43161440), which **goes next**; then **(AO)** the HFpEF machine-learning-versus-traditional-scores comparison (PMID 41859834, CLOSED, expect abstract-only) and **(AP)** the sepsis triple-organ-support model with external validation (PMID 43240192, CLOSED, expect abstract-only).

**Watch items.** PM Heart (protocol PMID 42893738), quarterly. NCT04832594 (94). NCT06281769 (103). NCT06805162 (105 — prespecification UNRESOLVED). NCT04405557 (107). PMID 43147260 (108). 43156274 (109). 43177711 (110). ChiCTR2400086869 (111). 43212040 (112). 43199534 (113). 43199291 and NCT04053816 (114). 43185231 (115). 43228893, ChiCTR2300073307 and ChiCTR2600125858 (116). 43222198 (117). 43162642 (118 — the prospective cohort that would convert detection into prediction; low priority). **PMID 43129713 (entry 119), NEW TODAY — watch for (a) a retrievable full text, by any route, since this decode is abstract-only and the per-study detail would materially improve it, and (b) the "adequately powered comparative designs" the authors call for, which would be the first real outcome evidence in this field. ALSO: re-attempt PROSPERO CRD420261306360 whenever registry access becomes possible, since an unverified registration is a standing open item under 470.** **PMID 43180403** and **PMID 43224043** — two *Nature*-family corrections. **PMID 43126993** (ORacle, 96) — next check **2027-03-17**.

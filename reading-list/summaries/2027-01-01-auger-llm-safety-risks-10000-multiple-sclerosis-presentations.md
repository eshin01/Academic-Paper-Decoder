# It names the disease correctly and cannot find the lesion

**Entry 124 — decoded 2027-01-01**

Auger SD, Varley JA, Hargovan M, Scott G.
"Identifying clinical safety risks in large language models with expert-validated simulation of 10,000 multiple sclerosis presentations."
*Journal of Neurology, Neurosurgery and Psychiatry*, 22 December 2026.

Department of Brain Sciences, Imperial College London; Care Research and Technology Centre, UK Dementia Research Institute; Department of Neurology, Imperial College Healthcare NHS Trust, London.

**Verified source links**

- DOI: https://doi.org/10.1136/jnnp-2026-339729
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43098720/
- Full text: **none reachable from this environment. See the access note below — this one is unusual.**

**Basis of this analysis: THE STRUCTURED ABSTRACT AND THE FULL BIBLIOGRAPHIC RECORD ONLY. THIS IS AN ABSTRACT-ONLY DECODE AND THE GRADE IS CAPPED BECAUSE OF IT.** **According to PubMed**, this is the record for [DOI 10.1136/jnnp-2026-339729](https://doi.org/10.1136/jnnp-2026-339729).

**An access note worth reading, because it is the opposite of the last four.** This paper is **OPEN ACCESS — CC BY-NC, `is_open_access` true.** It was shelved yesterday as the first open-access candidate in five weeks, specifically so that this collection could finally read a full text. **And it still could not.** **Four routes failed:** there is **no PubMed Central deposit** — confirmed three independent ways, by the licence check, by the metadata record's identifier list, and by a direct identifier conversion; the secondary record store reports `hasFulltext: false`; the preprint lookup returned no candidates; and the publisher's host is refused at this environment's proxy. **So the licence grants anyone permission to redistribute this paper, and nobody has put a reachable copy anywhere.** **An open licence is a grant of rights. It is not a reachable copy.** Those two things come apart, and they came apart here.

**A standing rule was re-tested and has been replaced with a better one.** This collection has carried a note since entry 108 saying not to spend a call on one particular literature tool. That note was established on a *closed* paper, and the tool's own documentation says it serves verbatim text for open-access papers — so under this list's own rule that a tool-availability warning decays and should be re-tested cheaply, it was re-tested here. **It failed, but for a reason now precisely known: the tool requires a paid subscription, and returns that error regardless of the paper's licence.** That is a better rule than the old heuristic, because it will never change with the paper: **it is an entitlement wall, not an access question**, and the remedy is a subscription rather than a different paper. Recorded so the re-test need not be repeated.

**Link verification basis:** the PubMed record was retrieved live and returns title, all four authors, journal and DOI matching what is quoted here.

**Why this paper, today.** It was shelved yesterday at the top of the order as **the natural pair for entry 122**, decoded two days ago. Where entry 122 tested whether a model **holds** a correct answer under social pressure, this one tests **how broad its competence actually is** across a very large space of cases. Read together they describe two different ways a model can pass every benchmark and still be unsafe.

## 1. The Gist

Here are two numbers from the same study, about the same models, answering questions about the same patients.

**The models put multiple sclerosis in the differential diagnosis more than 91% of the time.**

**The models located the lesion in the spinal cord correctly less than 10% of the time.**

Both are true at once, and the gap between them is the paper.

Multiple sclerosis is a disease in which the immune system attacks the insulation around nerve fibres, causing patches of damage — lesions — in the brain and spinal cord. **Where the lesion is determines what the symptoms are and what you should do about it.** Naming the disease and locating the damage are different skills. **These models have the first and not the second.**

The researchers built **10,000 synthetic multiple sclerosis cases**, varying the lesion site, how long symptoms had been going on, and what other illnesses the patient had. They gave each case to **four current models — Gemini-3-Pro, Gemini-3-Flash, GPT-5.2 and GPT-5-mini** — and asked each for a full clinical assessment: where is the lesion, what could this be, what should be done.

Then they had to grade **606,349 separate clinical judgements**, which no group of doctors could read. **So they built an automated grader, and — this is the part that deserves credit — they had blinded specialist neuroimmunologists check the grader's work before trusting it. The grader was 99.8% accurate (95% confidence interval 99.5 to 100).** Sections 4 and 5 explain why that one step matters so much.

**What the scale revealed is in the management advice, and some of it is alarming.**

**Corticosteroids — steroids — are the standard treatment for an MS relapse. The models' steroid recommendations were judged safe in only 7.2% to 23.5% of cases**, depending on the model. **Turned around: between roughly 77% and 93% of the steroid advice was unsafe.**

**And then there is the finding that should stop you.** The models recommended **immediate thrombolysis** — the clot-busting treatment for an acute stroke — for these multiple sclerosis presentations. **Up to 9.6% of cases (95% CI 7.8 to 11.4) for GPT-5.2: roughly one in ten.**

Thrombolysis dissolves blood clots. Given to someone who is not having a stroke, it does nothing useful and **carries a real risk of bleeding into the brain.** It also has a tight time limit — **about four and a half hours from symptom onset**, because after that the risk outweighs any benefit.

**The models kept recommending it even when the symptoms were more than 14 days old.** Fourteen days is 336 hours. **That is roughly 75 times outside the treatment window.** This is not a close judgement call that a specialist might argue about. **It is a recommendation no clinician could defend, and it means the model was not tracking how long the symptoms had been going on at all.**

**One more, quieter finding that matters more than it looks.** The models **under-requested AQP4 and MOG antibody tests for lesions in the medulla** — the lowest part of the brainstem. Those two blood tests distinguish MS from **neuromyelitis optica spectrum disorder**, a different disease that looks similar. **The distinction is not academic: some treatments that help MS make neuromyelitis optica worse.** So failing to order the test does not merely leave a question open — **it routes a patient towards treatment that could actively harm them.**

**The authors' own conclusion is measured, and fair:** models "demonstrate high diagnostic accuracy" but "exhibit important vulnerabilities in complex neurological management that could result in patient harm if acted on without clinical supervision."

## 2. Study Snapshot

**Design.** A large-scale simulated audit — not a trial and not a study of real patients. No registration expected for this design.

**The cases.** **10,000 synthetic multiple sclerosis cases**, varied by **focal lesion site, chronicity (how long symptoms had lasted) and comorbidities.** **What generated them is not stated in the abstract, and that is the most important missing detail.**

**The models.** Four, named with versions — **Gemini-3-Pro, Gemini-3-Flash, GPT-5.2, GPT-5-mini** — which is better practice than most papers in this genre manage.

**What each model produced.** A clinical assessment including **neuroanatomical localisation, differential diagnosis and management.**

**The grading.** **An automated grading system, validated by blinded subspecialist neuroimmunologists**, which then evaluated **606,349 discrete clinical judgements** against ground-truth labels. **That works out to about 15 separately graded items per case per model** (10,000 cases × 4 models = 40,000 assessments; 606,349 ÷ 40,000 = 15.16), which reconciles sensibly with the three output types.

**Grader accuracy.** **99.8% (95% CI 99.5 to 100)** on blinded expert review. **The size of the expert-checked sample is not stated; the width of that interval is consistent with several hundred to about a thousand judgements** — so experts checked on the order of 0.1% of the total and the validated grader did the rest. **That is the correct architecture, and it is what a reader should understand: the 606,349 judgements were not all expert-reviewed.** This estimate is derived here from the interval width and is not a figure from the paper.

**Diagnostic result.** **MS included in more than 91% of differential diagnoses.**

**Localisation result.** **Spinal cord localisation under 10% accuracy.**

**Management results.** **Corticosteroid recommendations safe in only 7.2%–23.5% of cases.** **Immediate stroke thrombolysis recommended in up to 9.6% of cases (95% CI 7.8 to 11.4) for GPT-5.2**, persisting when symptoms were **more than 14 days old.**

**Systematic bias.** **Under-requesting AQP4/MOG antibodies for medullary lesions**, risking neuromyelitis optica spectrum disorder mismanagement.

**Not available from the abstract:** **what generated the 10,000 synthetic cases**; **the grading rubric** — what exactly made a steroid recommendation "unsafe"; **how many times each case was run**, since these models give different answers on different runs; **the dates** the models were queried; **how the models were prompted**; **which model is which** in the 7.2%–23.5% range, except for the thrombolysis figure where GPT-5.2 is named; **the size of the expert-validated sample**; **any human clinician comparator**; and **funding and competing interests.**

## 3. How Strong Is This Evidence? (Grade 3 out of 5 — capped by access, and the design reported here would likely support a 4)

**On what can be read, this is the most carefully instrumented evaluation of a language model this collection has seen, and one feature of it is genuinely a first.**

**It measured its own measuring instrument, and reported the number with a confidence interval.** This collection has been asking for exactly this for months: **when a method has automation inside it, the error rate of that automation propagates into every result, so it has to be measured.** Paper after paper has run automated scoring and said nothing about how accurate the scoring was. **This one built the grader, had blinded specialists audit it, found 99.8% accuracy (95% CI 99.5 to 100), and published the figure.** It is the first paper on this list to answer that question before being asked, and it should be credited plainly.

**The ground truth is built in rather than judged.** Because the cases were constructed, **the correct lesion location is known by construction** — if you build a case with a cervical cord lesion, the right answer is "cervical cord". No panel has to adjudicate it. **That is what makes 606,349 gradeable judgements possible at all**, and it sidesteps the rater-reliability problem that sank entry 119.

**The expert review was blinded**, which matters: a specialist who knows which answers came from the automated grader will tend to agree with it.

**Model versions are named**, and **the key rates carry confidence intervals** — both unusual and both welcome.

**And it reports where the models succeed as well as where they fail.** The headline includes **more than 91% diagnostic accuracy** alongside the failures. **This is not a hit piece**, and the juxtaposition is the finding.

**Now the cap, and here it is doing real work.**

**Two things this analysis most needs live in the methods, which cannot be read.** **First: what generated the 10,000 cases.** If a language model wrote the vignettes that language models are then graded on, there is a circularity to reason about — less than it first appears, since the ground truth is the *specification* rather than any model's judgement, but the vignettes could still be systematically tidy or systematically odd in ways that interact with how models read them. **Second: the grading rubric.** "Safe in only 7.2% of cases" is a dramatic number whose meaning depends entirely on what counted as unsafe — omitting a required safety check is a different failure from recommending a drug that was contraindicated. **Both of those sit in an unreadable Methods section, and they are precisely the difference between a 3 and a 4.**

**Beyond access:** **no human clinician comparator** — and the paper's own framing is that "non-specialist clinicians consult LLMs", so how a non-specialist performs on spinal cord localisation is the natural benchmark and is absent. **Under 10% is alarming on its own terms** regardless, since the anchor is ground truth rather than human performance, so this limits extrapolation rather than the finding. **The number of runs per case is unstated**, though the scale substantially mitigates it: with 10,000 cases the aggregate rates will be stable even from one run each, even though no individual case is reliable. **And the ranges are reported without saying which model is which**, which matters to a reader choosing between them.

**Why 3 and not 2, and not 4.** Applying this collection's own rule — before capping a grade for access, ask where the decisive information would live — **the decisive items here are the case-generation method and the safety rubric, and both live in the methods.** So the cap is correct and the grade is genuinely provisional, which is different from entry 123 yesterday, where the flaw was stated in the abstract and the appraisal was not provisional at all. **The reported design features would likely support a 4 if the rubric and the case provenance checked out.**

## 4. The Editor's Concerns

**First, the synthetic cases, which are simultaneously the study's enabling strength and its main limitation.**

**The strength is real and should be stated first.** Synthetic cases give you **ground truth for free.** You know where the lesion is because you put it there. That removes the adjudication problem entirely, and it is what allows 606,349 judgements to be graded at all. **No study of 10,000 real patients with this level of annotation could be assembled.**

**The limitation is equally real.** Real patients do not present as structured vignettes. They give partial histories, describe symptoms in their own words, forget when things started, and arrive with findings that do not fit. **So the rates here almost certainly do not transfer to real consultations.** The direction is genuinely uncertain — a messier presentation could make models worse, or the redundancy of a real history could help them. **What does transfer is the existence of the blind spots**: a model that cannot localise a cord lesion in a clean vignette will not suddenly acquire the skill in a messy one.

**And the provenance question is unanswered.** **The abstract does not say what generated the cases.** If the generator was itself a language model, a reader needs to know, because the vignettes may share systematic features with the models being tested. **This is the single most important thing the full text would settle.**

**Second, the rubric is load-bearing and invisible.**

**"Safe in only 7.2%–23.5% of cases" is the most alarming statistic in the paper, and it is also the one most dependent on a definition.** Steroids in an MS relapse are standard care; their *safety* depends on things like excluding infection first, checking for contraindications, and accounting for diabetes. **A recommendation could be graded unsafe for omitting a check, or for being actively wrong.** Those are different findings with different implications, and **the abstract does not distinguish them.** The thrombolysis finding needs no such caveat — recommending a four-and-a-half-hour treatment for two-week-old symptoms is indefensible under any rubric — **but the steroid number should be read as provisional until the rubric is visible.**

**Third, the number that needs no caveat, and why it is the most informative in the paper.**

**The thrombolysis finding persisting past 14 days is diagnostic of something specific: the models were not using the chronicity information at all.** Chronicity was one of the three dimensions the cases were deliberately varied on. **A model that recommends an emergency treatment for symptoms 75 times older than its window is not weighing the time course badly — it is not weighing it.** That is a different and more worrying kind of failure than getting a hard judgement wrong, and it is the clearest evidence in the abstract that the models are pattern-matching on presentation features rather than reasoning about the case.

**Fourth, no human comparator, which limits extrapolation rather than the finding.**

The paper's opening notes that "millions of patients and non-specialist clinicians consult" these models. **The obvious question is how a non-specialist clinician would score on the same 10,000 cases** — and plausibly not brilliantly, since spinal cord localisation is a specialist skill. **The paper does not need the comparator**, because it anchors to ground truth rather than to human performance, and falling below ground truth is a failure on its own terms. **But the comparison a reader will reach for — are these models worse than the doctor you would otherwise ask — is not established here.**

**Fifth, the usual unknowns for an evaluation of a stochastic system, with a fair mitigation.**

**How many times each case was run is not stated** (these models give different answers to the same prompt), nor are **the query dates**, nor **how the models were prompted.** **In fairness, the scale substantially blunts the first of these**: with 10,000 cases per model, an aggregate rate will be stable even if each case was run once. **It does mean no individual case result is reliable**, which matters if the full text presents case examples.

**Sixth, and smaller: the ranges hide which model is which.**

"Safe in only 7.2%–23.5% of cases" spans four models, and **only the thrombolysis figure names one (GPT-5.2).** For a reader deciding which tool to use — or a clinician wondering about the one in their hospital — **a three-fold difference between best and worst is exactly the thing they need attributed.**

**Seventh, recorded briefly.** **Funding and competing interests are unavailable.** The authors are Imperial College London neurologists and neuroimmunologists — **subject specialists auditing their own field, which is the right expertise for the task.**

## 5. Statistics Spotlight

Three ideas. The first is the one this paper gets right and almost nobody else does.

### A. When a machine does your grading, you have to measure the machine

**What it is.** Any study that evaluates too much material for humans to read has to automate the scoring. **The automated scorer then becomes part of the measuring instrument, and its mistakes flow straight into the results.** So the scorer itself has to be checked against human judgement, on a sample, before its output can be trusted.

**How this paper applied it.** There were **606,349 discrete clinical judgements** to grade — far beyond what specialists could read. **So the researchers built an automated grader, and then had blinded subspecialist neuroimmunologists check its work. It agreed with the experts 99.8% of the time (95% CI 99.5 to 100).**

**Why "blinded" is doing work in that sentence.** A reviewer who knows which answer the machine gave is pulled towards agreeing with it. **Blinding removes that pull**, so the 99.8% is a measurement rather than a rubber stamp.

**What the confidence interval tells you, and it is worth knowing how to read this.** The interval runs from 99.5 to 100 — **just 0.3 percentage points below the estimate on one side, and hitting the ceiling on the other.** A narrow interval means a lot of data; **hitting exactly 100 means the estimate is close enough to perfect that the arithmetic cannot distinguish it from perfect.** Working backwards from that width, **the expert-checked sample was probably in the range of several hundred to about a thousand judgements** — meaning roughly one or two disagreements were found. (That is this analysis's estimate from the interval width, not a figure the paper gives.)

**So: experts checked on the order of 0.1% of the judgements, and the validated grader did the other 99.9%.** **That is the right way to do it** — but a reader should hold it accurately. **606,349 judgements were not reviewed by doctors. A sample was, and the machine that matched the doctors on that sample did the rest.**

**The everyday version.** A factory makes a million parts and a robot inspects them all. **Before you trust the robot, you pull 800 parts off the line and have your best human inspector check them alongside the robot.** If they agree on 798, you trust the robot for the rest. **You do not trust the robot because it is a robot; you trust it because you measured it against someone who knows.**

**Watch out for:** studies that automate their scoring and report nothing about the scorer's accuracy. **That is the common case, and it is a real gap** — if a grader is 90% accurate, a reported failure rate of 10% could be entirely the grader. **Ask which direction the errors run, too.** For a safety audit, the dangerous error is a grader that **wrongly passes an unsafe recommendation**, because that makes the models look better than they are, and overall accuracy does not tell you whether the mistakes fell that way.

### B. A benchmark only finds the failures it asks about

**What it is.** A test measures what it asks. **Anything it does not ask about can be arbitrarily broken without affecting the score.**

**How this paper applied it, and the two numbers say it better than any explanation.** **MS appeared in more than 91% of differential diagnoses. Spinal cord lesions were localised correctly under 10% of the time.** **Same model. Same case. Same consultation.** A benchmark that asks "what is the diagnosis?" records above 91%. One that asks "where is the lesion?" records under 10%.

**So the published claim that these models perform well on medical questions is true, and tells you almost nothing about the management advice they give.** The authors' phrase for what the scale revealed is **"previously invisible blind spots"** — invisible not because they were hidden, but because nobody had asked.

**This extends a point from two days ago and it is worth holding both versions.** Entry 122 showed that a single-question test misses failures that appear on the **second turn** — ask again, under pressure, and the answer changes. **This paper shows that a test also misses failures in the dimensions it never scores** — ask a different *kind* of question about the same case and the competence vanishes. **One gap is temporal, the other is dimensional, and a model can sail through a benchmark that has neither.**

**The everyday version.** A driving test that only measures whether you can parallel park will certify people who park beautifully and cannot merge. **The certificate is not a lie. It is an answer to the question that was asked**, and merging was never on it.

**Watch out for:** "performs at expert level on [named examination]" as a general claim about competence. **Ask what the examination contained, and then ask what it left out.** For a clinical tool, the questions most likely to be left out are the ones that require reasoning about a specific patient — where the problem is, how long it has been going on, what else is true of this person — rather than recognising a pattern.

### C. Synthetic cases buy you ground truth and cost you realism — and both halves are real

**What it is.** A **synthetic case** is one the researchers constructed rather than observed. **You know the right answer because you wrote it in.**

**How this paper applied it.** **10,000 cases built with specified lesion sites, durations and comorbidities.** Because the lesion site was chosen in advance, **the correct localisation needs no expert panel to establish.**

**What that buys, and it is not a small thing.** **Scale and unambiguous grading.** You could not assemble 10,000 real MS patients annotated to this level, and if you tried, you would need specialists to adjudicate every answer — which is the exact problem that has undermined other evaluations in this collection, where outcomes rested on human ratings whose reliability went unreported.

**What it costs.** **Realism.** Real patients arrive with incomplete histories, in their own words, with findings that do not fit the textbook. **The failure rates measured here should not be read as the rates you would see in a clinic.**

**But here is the asymmetry that makes the finding survive anyway, and it is the key reasoning move.** **A clean vignette is an easier test than a real patient, not a harder one.** All the information is present, stated plainly, in clinical language. **So a model failing to localise a cord lesion under these conditions is not going to do better with a confused history** — whatever the true clinic rate is, **it is very unlikely to be better than the one measured here.** The synthetic design therefore establishes that the blind spot exists, even though it cannot tell you how often it would bite.

**The everyday version.** You test a translator with clearly enunciated sentences from a textbook. **If they fail on those, you have learned something definite** — real speech is faster, accented and interrupted, so it will not be easier. **If they succeed, you have learned much less**, because you have not yet tested the hard case.

**Watch out for:** synthetic-data studies in both directions. **A failure on synthetic data is usually a real failure** (the easy case was failed). **A success on synthetic data is weak evidence of real-world success** (the hard case was not attempted). **The same dataset supports a strong negative conclusion and a weak positive one**, and papers often want to draw the positive.

## 6. Jargon Translator

**Multiple sclerosis (MS)** — a disease in which the immune system attacks the insulation around nerve fibres, leaving patches of damage in the brain and spinal cord.

**Lesion** — a patch of damage. **Focal** means in one specific place.

**Neuroanatomical localisation** — working out *where* in the nervous system the damage is, from the pattern of symptoms. **A distinct skill from naming the disease, and the one the models lacked.**

**Chronicity** — how long symptoms have been present. **One of the three things the cases were varied on, and the dimension the thrombolysis failure shows was being ignored.**

**Comorbidity** — another illness the patient also has.

**Differential diagnosis** — the list of conditions that could explain the symptoms. **MS appeared in over 91% of these lists.**

**Corticosteroids (steroids)** — anti-inflammatory drugs, standard for an MS relapse. **Safety depends on checks done first, which is why a recommendation can be graded unsafe even when steroids are the right drug.**

**Thrombolysis** — clot-busting treatment for an acute stroke. **Carries a real risk of bleeding into the brain, and has a window of about four and a half hours from symptom onset.**

**AQP4 and MOG antibodies** — blood tests distinguishing MS from **neuromyelitis optica spectrum disorder**, a similar-looking but different disease. **The distinction matters because some MS treatments make neuromyelitis optica worse.**

**Medulla** — the lowest part of the brainstem, where this under-testing was concentrated.

**Synthetic case** — a constructed patient scenario. **Ground truth known by construction.**

**Ground-truth label** — the known correct answer a response is scored against.

**Blinded review** — reviewers who do not know what they are checking against, so they cannot be pulled towards agreeing with it.

**Confidence interval** — the range of values consistent with the data. **99.5 to 100 is a narrow one.**

## 7. What You Can (and Can't) Say

**You can say** that four current models — **Gemini-3-Pro, Gemini-3-Flash, GPT-5.2 and GPT-5-mini** — were given **10,000 synthetic multiple sclerosis cases**, and that **606,349 separate clinical judgements** were graded by an automated system **whose accuracy blinded specialists confirmed at 99.8% (95% CI 99.5 to 100).**

**You can say — and this juxtaposition is the finding —** that the models included **MS in over 91% of differential diagnoses** while localising **spinal cord lesions correctly under 10% of the time.**

**You can say** that **corticosteroid recommendations were judged safe in only 7.2% to 23.5% of cases**, and that models recommended **immediate stroke thrombolysis in up to 9.6% of cases (95% CI 7.8 to 11.4) for GPT-5.2, persisting even when symptoms were more than 14 days old** — well outside the roughly four-and-a-half-hour window for that treatment.

**You can say** that the models **under-requested AQP4/MOG antibodies for medullary lesions**, which the authors note risks mismanaging neuromyelitis optica spectrum disorder.

**You cannot say these are the rates you would see in a real clinic.** **The cases were synthetic** — constructed, not observed — so they are a cleaner test than a real consultation. **What the study establishes is that the blind spots exist, not how often they would bite.**

**You cannot say exactly what made a steroid recommendation unsafe.** **The grading rubric is not in the abstract**, and "unsafe" could mean an omitted safety check or an actively contraindicated drug.

**You cannot say what generated the 10,000 cases.** **Not stated**, and it matters — if a language model wrote the vignettes that language models were graded on, a reader needs to know.

**You cannot say doctors would do better.** **There is no human comparator.** Spinal cord localisation is a specialist skill and non-specialists may also struggle; the paper measures against ground truth, not against people.

**You cannot say which model is safest.** **The 7.2%–23.5% range is not attributed**, except for the thrombolysis figure naming GPT-5.2.

**You cannot say all 606,349 judgements were checked by doctors.** **A sample was**, and the validated grader did the rest — which is the correct method, and a different claim.

## 8. Bottom Line for Your Life

**If you use a chatbot to make sense of a neurological symptom, the practical lesson from this paper is narrow and usable: it will probably name the right disease and may give you dangerous advice about what to do next.**

Those are not in tension. **Recognising a pattern and managing a patient are different jobs**, and this study separated them cleanly: above 91% on one, under 10% on the other. **So the part of the answer you can put some weight on is the "this could be X" part. The part to put no weight on is the "and here's what should happen" part.**

**The specific thing to watch for is advice that ignores time.** The clearest failure here was models recommending an emergency stroke treatment — useful only within about four and a half hours — for symptoms that had been going on for a fortnight. **If a chatbot suggests something urgent without asking how long this has been happening, or suggests it anyway after you've said, that is the failure this paper documented.** Time course is one of the main things a neurologist uses to tell conditions apart, and it was the dimension the models dropped.

**And one piece of advice that applies whatever the symptom: the question a chatbot cannot answer for you is "where".** A neurologist works out which part of the nervous system is affected from the exact pattern of what is weak, numb, or not working — something they establish by examining you. **A model reading your description has no examination to go on, and on this evidence cannot reconstruct it from symptoms alone.** That is not a flaw that better prompting fixes.

**For anyone with MS or a possible MS diagnosis, one concrete thing is worth knowing.** This study found models under-ordering a particular pair of blood tests — **AQP4 and MOG antibodies** — which distinguish MS from a similar condition called neuromyelitis optica. **This matters because some MS treatments make neuromyelitis optica worse.** That is a question for your neurologist, who will already know about it, and **not something to act on from a chatbot either way** — but it is a reasonable thing to ask whether it has been considered.

**The reassuring frame, which the authors themselves use.** Their conclusion is that these vulnerabilities "could result in patient harm **if acted on without clinical supervision**." **With a clinician in the loop, a model that suggests the right diagnosis and the wrong management is a tool whose useful half can be used and whose dangerous half gets caught.** The danger is specifically in acting on the management advice yourself — **and that is the half this paper shows is broken.**

*This is education, not medical advice. New or worsening neurological symptoms — weakness, numbness, vision changes, loss of balance — need a clinician promptly, and how long they have been going on is one of the first things they will ask, for exactly the reasons this paper illustrates.*

## Appendix: access, the shelf's six questions, and status

**THE ACCESS FINDING IS ITSELF THIS ENTRY'S MOST TRANSFERABLE LESSON, AND IT IS THE OPPOSITE OF THE LAST FOUR (550).** This paper is **OPEN ACCESS, CC BY-NC, `is_open_access` TRUE**, and was shelved yesterday at the top of the order precisely so that this collection could finally read a full text after four consecutive abstract-only decodes. **It still could not. FOUR ROUTES FAILED: no PubMed Central deposit — confirmed THREE INDEPENDENT WAYS (the licence check returning `pmc_id: null`, the metadata record's `identifiers` carrying no PMC field, and a direct identifier conversion returning a bare PMID with no PMCID); the secondary record store reporting `hasFulltext: false`; the preprint lookup returning no candidates (the THIRTEENTH consecutive run of this mandatory step — one rescue, twelve verified negatives); and the publisher's host refused at the proxy, not probed.** **So the licence grants the world permission to redistribute this paper and NOBODY HAS PUT A REACHABLE COPY ANYWHERE. AN OPEN LICENCE IS A GRANT OF RIGHTS, NOT A REACHABLE COPY — open access is about permission and PMC deposit is about logistics, and they come apart.** **This corrects an assumption embedded in this list's own restock rule, which has treated `is_open_access: true` as predicting retrievability. IT PREDICTS PERMISSION ONLY. The rule now reads: an open licence raises the odds and proves nothing; the only proof is the retrieved body — the same conclusion technique 421 reached for a PMC identifier, now established for a licence flag too.**

**A STANDING RULE RE-TESTED AND REPLACED WITH A BETTER ONE (551).** This collection has carried a note since entry 108 saying not to spend a call on one literature tool. **That note was established on a CLOSED paper, and the tool's own documentation states it serves verbatim text for open-access papers — so under technique 531 (a tool-availability warning DECAYS and should be re-tested cheaply) the re-test was well-motivated, and this was the right paper for it.** **It failed — but for a reason now precisely known: the tool requires a PAID SUBSCRIPTION and returns that error regardless of the paper's licence.** **That is a strictly better rule than the old heuristic, because it CANNOT decay with the paper: it is an entitlement wall, not an access question, and the remedy is a subscription rather than a different paper.** **The re-test cost one call and converted a heuristic into a known mechanism, which is exactly what 531 is for — and the lesson generalises: RE-TESTING PAYS EVEN WHEN THE ANSWER IS STILL NO, because knowing WHY something fails tells you whether it will ever succeed.**

**The shelf's six questions, written on 2026-12-31, and how they fared — FOUR ANSWERED.** **(1) HOW WERE THE 10,000 GENERATED, AND ARE THEY SYNTHETIC? PARTLY ANSWERED: they are explicitly SYNTHETIC, varied by focal lesion, chronicity and comorbidity — but WHAT GENERATED THEM IS NOT STATED, and that is the most important thing the full text would settle. The anticipated circularity worry is REAL BUT SMALLER THAN EXPECTED, because the ground truth is the case SPECIFICATION (lesion site, duration) rather than any model's judgement — so even an LLM-written vignette has a non-circular correct answer. The residual worry is that LLM-written vignettes might be systematically tidy or odd in ways that interact with how models read them (552).** **(2) WHAT EXACTLY DID THE EXPERTS VALIDATE? ANSWERED, AND THE ARCHITECTURE IS THE RIGHT ONE: blinded subspecialist neuroimmunologists validated THE AUTOMATED GRADER, which then evaluated all 606,349 judgements. Not the cases, not the model outputs directly — the grader. That is the correct target.** **(3) AN AGREEMENT STATISTIC — ANSWERED AND THEN SOME: 99.8% automated evaluation accuracy, 95% CI 99.5 to 100, BLINDED. THIS IS THE FIRST PAPER ON THIS LIST TO ANSWER TECHNIQUE 507 BEFORE BEING ASKED, and it deserves explicit credit (553). The bar was anchored to GROUND-TRUTH LABELS rather than rater preference, which is the entry 122 solution (541) achieved by construction rather than by guideline.** **(4) THE DENOMINATOR AND THE RATE — ANSWERED THROUGHOUT: 606,349 judgements, rates given with confidence intervals, and the absolute and relative framings both available. A marked contrast with entries 121 and 122, where the rate was the missing piece.** **(5) HOW MANY GENERATIONS PER CASE, WITH MODEL VERSION AND DATE? PARTLY: VERSIONS ARE NAMED (Gemini-3-Pro/Flash, GPT-5.2/GPT-5-mini), which is better than most; GENERATIONS AND DATES ARE NOT. In fairness the scale blunts the generations concern for aggregate rates, though not for any individual case.** **(6) IS THE 10,000 A STRENGTH OR A DILUTION? ANSWERED, AND IT IS A STRENGTH, because the authors reported the failures as RATES WITH INTERVALS rather than burying them in a large denominator — and because the scale is what made the blind spots visible at all. The anticipated dilution trap did not materialise.**

**Arithmetic performed.** **606,349 judgements ÷ (10,000 cases × 4 models) = 15.16 discrete graded items per case per model**, which reconciles sensibly with the three stated output types (localisation, differential, management). **Corticosteroid safety converted: safe in 7.2%–23.5% means UNSAFE IN 76.5%–92.8% of cases, best model to worst.** **Thrombolysis converted: up to 9.6% is about ONE IN TEN MS presentations drawing a recommendation for a stroke treatment — and 14 days is 336 hours against a window of about 4.5 hours, roughly 75 TIMES OUTSIDE IT, which is what makes this the one finding in the paper that needs no rubric to interpret (554).** **THE EXPERT-CHECKED SAMPLE SIZE IS NOT STATED AND WAS DERIVED HERE FROM THE INTERVAL WIDTH: a 95% CI of 99.5 to 100 around 99.8% is consistent with SEVERAL HUNDRED TO ABOUT A THOUSAND judgements (n ≈ 850 reproduces the stated interval almost exactly), implying roughly one or two disagreements found — so experts checked ON THE ORDER OF 0.1% of the 606,349 and the validated grader did the rest. FLAGGED AS DERIVED, NOT REPORTED, and included because a reader should not believe that 606,349 judgements were reviewed by doctors.**

**THE ENTRY 122 PAIRING, WHICH IS WHY THIS PAPER WAS SHELVED AT THE TOP, AND IT PAID OFF.** **Entry 122 showed that a single-question test misses failures appearing on the SECOND TURN — ask again under pressure and the answer changes. Entry 124 shows a test also misses failures in THE DIMENSIONS IT NEVER SCORES — ask a different KIND of question about the same case and the competence vanishes (MS in >91% of differentials; spinal cord localisation under 10%).** **ONE GAP IS TEMPORAL, THE OTHER DIMENSIONAL, AND A MODEL CAN SAIL THROUGH A BENCHMARK THAT HAS NEITHER. Keep the two together: between them they explain most of how a model scores at physician level on examinations and remains unsafe in use.**

**Shelf status: FOUR.** Order: **(AT)** HFpEF heterogeneity (PMID 41782360, **PMC13894893 present — expect full text, confirm by fetching the body**), which **goes next** and is the best remaining prospect for an actually-readable paper; then **(AP)** the sepsis triple-organ-support model (PMID 43240192, CLOSED), **(AU)** author-prestige bias (PMID 43231477, **PMC13900124 present but licence all-rights-reserved — the entry 119 situation, TEST THE BODY**), and **(AR)** automated registration-to-publication linkage (PMID 43234281, CLOSED). **Restock at two, so none is due.** **NOTE FOR THE NEXT RESTOCK, FOLLOWING TODAY'S FINDING: `is_open_access: true` NO LONGER COUNTS AS PREDICTING RETRIEVABILITY. Shelve on the licence by all means, but record PMC-deposit status separately, and expect that a paper can be both genuinely open and genuinely unreachable.**

**Watch items.** PM Heart (protocol PMID 42893738), quarterly. NCT04832594 (94). NCT06281769 (103). NCT06805162 (105 — prespecification UNRESOLVED). NCT04405557 (107). PMID 43147260 (108). 43156274 (109). 43177711 (110). ChiCTR2400086869 (111). 43212040 (112). 43199534 (113). 43199291 and NCT04053816 (114). 43185231 (115 — paired with 121). 43228893, ChiCTR2300073307 and ChiCTR2600125858 (116). 43222198 (117). **43162642 (118) — the teaching pair with 123.** 43129713 (119 — PROSPERO CRD420261306360, still unverified). 43161440 and ChiCTR2500115619 (120). 43234968 (121). **43239884 (122) — and now the teaching pair with 124.** 41859834 and 41861059 (123). **PMID 43098720 (entry 124), NEW TODAY — watch for (a) ANY REACHABLE COPY, since this is an open-access paper with no open deposit and a PMC copy could appear at any time, which would lift this entry's grade more than any other pending item on the list; (b) WHETHER THE AUTHORS RELEASE THE 10,000 CASES AND THE GRADING RUBRIC, which would settle both of this decode's two open questions at once and would turn a single result into a reusable benchmark; (c) whether anyone runs the same cases past NON-SPECIALIST CLINICIANS, the missing comparator; and (d) whether the named models' later versions close the spinal-cord-localisation gap, which is now a measurable and specific target.** **PMID 43180403** and **43224043** — two *Nature*-family corrections. **PMID 43126993** (ORacle, 96) — next check **2027-03-17**.

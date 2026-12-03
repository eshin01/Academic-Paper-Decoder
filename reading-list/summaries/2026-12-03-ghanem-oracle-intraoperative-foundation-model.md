# ORacle: a physiologic foundation model for intraoperative care

**Entry 96 — decoded 2026-12-03**

Ghanem M, Deverett B, Chung P, Han L, Goodell AJ, James T, Sadeghi MA, Seong D, Cobbinah B, Fang Y, Yan Y, Jain AC, Drusinsky M, Ariss ABE, Skaf R, Ando K, Angst MS, Bateman BT, Burbridge M, Carvalho B, Gaudillière B, Goodnough CL, Gross ER, Hong HJ, Kalra P, Kim RK, Kothari P, McAvoy J, Nasiri M, Nguyen T, Patel R, Pearl R, Rasouli MR, Rodbumrung T, Saffary R, Stockert E, Sultan P, Wong BJ, Xie J, Zhang Y, Aghaeepour N.
"A foundation model for proactive, personalized and counterfactual-guided intraoperative care."
*Nature Biomedical Engineering* 2026 Dec 2. Online ahead of print. 41 authors.

Stanford University School of Medicine — Department of Anesthesiology, Perioperative and Pain Medicine; Department of Pediatrics; Department of Biomedical Data Science; with contributions from the Medical Scientist Training Program, Immunology Program and Department of Health Policy.

**Verified source links**

- DOI: https://doi.org/10.1038/s41551-026-01847-9
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43126993/
- Journal full text: **not available today.** No PubMed Central copy exists yet.

**Link verification basis:** the DOI was searched against the live PubMed index today and resolves uniquely to PMID 43126993. The article record and licence were retrieved from the live PubMed record today. Publisher and resolver hosts are DNS-blocked in this environment, so verification against the live PubMed/NLM record is the basis, as the standing rule permits.

## Basis of this analysis: the abstract. But unusually, this one may become readable.

**This entry is abstract-only — and it is the first in a week that is NOT final.**

Applying the licence check this list adopted on 2026-11-30, with a refinement that emerged today. The record carries **`"© 2026. The Author(s)."`** — and that matters. Springer Nature uses two distinct copyright forms: subscription articles read *"© The Author(s), under exclusive licence to Springer Nature"*, while open-access articles read simply *"© The Author(s)"*. This paper has the **open-access form**, with no exclusive-licence clause. The `is_open_access` flag reads false and the licence type is null, but those fields are frequently unpopulated for a paper published yesterday, and PMC deposition lags open-access publication by days to weeks.

For contrast, I licence-checked two sibling papers today: the VersaMammo mammography foundation model in the same journal carries *"© 2026. The Author(s), under exclusive licence to Springer Nature Limited"* — the closed form — and a *Lancet Digital Health* review carries Elsevier's "all rights reserved". Those two are shut. This one probably is not.

**So: abstract-only today, with a full text likely to appear, and this entry should be re-graded when it does.** That is a materially different status from entries 93, 94 and 95, all of which were permanently closed.

What I have: the abstract, which is numerically dense. What I do not have: the Methods — no event rates, no clinician-comparison protocol, no calibration, no lead-time handling, no comparator model identities, no funding or competing-interest text.

**One further source, and I want to be precise about its standing.** A literature search surfaced five papers tackling the same forecasting task, and I use their figures below to place ORacle's in context. **Those comparator numbers come from abstracts returned by a search tool and were NOT independently verified against their primary records.** I cite them as context and as a prompt for questions, never as established fact, and I flag each use.

**Every concern below is a question for the methods.** Where I write "not reported," I mean not in the abstract. Nothing below is reproduced that I did not read.

Based on the article record retrieved from PubMed.

---

## 1. The Gist

Under general anaesthesia, somebody has to keep you stable. Blood pressure drifts, drugs take effect on delays, blood is lost, and the anaesthetist is continuously predicting a few minutes ahead and acting now. Getting it wrong matters: sustained low blood pressure during surgery is linked to kidney injury and worse outcomes afterwards.

That is a forecasting problem, and this Stanford team built a model for it. **ORacle** was trained on **29 million minutes of intraoperative recording from more than 168,000 procedures** — continuous physiology plus the drugs given, minute by minute. (Those numbers work out to 172.6 minutes per case, about 2.9 hours, which is a plausible average operation and a sign the two figures are internally consistent.)

Four claims come out of it, and they are of very different evidential weight.

**One: it forecasts physiology reasonably well**, with correlations of 0.70 to 0.83 internally and 0.72 to 0.87 at an **independent hospital**.

**Two — and this is the interesting one — it was compared head-to-head against practising anaesthesiologists on identical tasks.** Forecasting mean arterial pressure, the model's average error was **13.3%** against the clinicians' **18.3%**, with p < 0.001. This reading list has had almost no genuine human-versus-model comparison, and it is the single most valuable thing in the paper.

**Three: it flags impending low blood pressure before it happens**, with an AUROC of 0.90 — and, to the authors' credit, they also report an AUPRC of 0.46 beside it.

**Four: they ran retrospective "counterfactual" simulations**, re-running cases with different vasopressor decisions, and report that this **shifted 20.1% of high-risk patients into lower kidney-injury risk categories.**

**Now the three things a careful reader should take away.**

**The clinician comparison is real but much closer than "beats doctors" suggests.** The model's error was 13.3% ± 8.0 and the clinicians' 18.3% ± 11.5. **Those spreads are larger than the 5-point gap between them.** Work through the overlap and **a randomly chosen clinician forecast is more accurate than a randomly chosen model forecast about 36% of the time.** The model is better on average. It loses better than one comparison in three.

**Two of the four headline numbers cannot be interpreted at all, because the event rates are missing.** An AUPRC has a floor equal to how often the event happens. An AUPRC of 0.46 is excellent if hypotension occurred in 6.6% of windows — a seven-fold lift — and nearly worthless if it occurred in 40%, which would be a 1.15-fold lift. The paper reports 0.46 and not the rate. Same for the kidney-injury AUPRC of 0.37. Reporting AUPRC at all is better practice than most; reporting it without its floor leaves the reader unable to use it.

**And the counterfactual claim is the one to be most careful with.** A "risk stratum" here is an output of ORacle itself. Changing an input and observing that ORacle's own predicted risk falls tells you what ORacle believes about its own inputs. It is not evidence that giving those drugs to those patients would prevent any actual kidney injury. The authors frame this correctly — they say "pending validation in randomized trials" — but the sentence is one short step from being read as a treatment effect, and it will be.

## 2. Study Snapshot

**What kind of study:** retrospective development and validation of a machine-learning model on routinely collected operating-room data, plus a reader-style comparison against clinicians and a retrospective simulation exercise. **Not a trial.** Nobody's anaesthetic was changed.

**Scale:** **29 million intraoperative minutes** from **more than 168,000 procedures** — 172.6 minutes per case on average. By minutes of physiology this is among the largest datasets in this reading list.

**What the model ingests:** continuous physiologic data **and** medication data, integrated. The medication stream is the notable part: most hypotension-prediction work uses vital signs alone, and drugs are the thing the anaesthetist is actually manipulating.

**Development site:** Stanford. The author list is 41 people, almost entirely one department — Anesthesiology, Perioperative and Pain Medicine — with Biomedical Data Science and Pediatrics.

**Result 1 — physiologic forecasting.** Pearson r **0.70 to 0.83** internally; **0.72 to 0.87** at an independent hospital. Converted to variance explained: **49.0% to 68.9%** internally, **51.8% to 75.7%** externally.

**An oddity worth flagging: the external range sits ABOVE the internal range.** External performance exceeding internal is unusual. It has innocent explanations — an easier external case mix, or the two ranges covering different physiologic variables — and one that is not innocent, namely that min-to-max ranges across unnamed tasks are not comparable quantities at all. The per-variable values are not reported, so a reader cannot tell which.

**Result 2 — the clinician comparison.** Forecasting mean arterial pressure on identical tasks: model mean absolute error **13.3% ± 8.0**, clinicians **18.3% ± 11.5**, **P < 0.001**. Absolute difference 5.0 percentage points; relative reduction 27.3%.

**Not reported:** how many anaesthesiologists, how many cases each, whether the comparison was paired, whether clinicians saw the same continuous physiologic and medication streams the model had, how long they were given, and whether they were forecasting prospectively or reading from a retrospective record.

**Result 3 — hypotension detection before onset.** **AUROC 0.90, AUPRC 0.46.** Event rate **not reported**.

**Result 4 — acute kidney injury prediction** from learned embeddings. **AUROC 0.74, AUPRC 0.37.** Event rate **not reported**.

**Result 5 — counterfactual simulation.** Retrospective vasopressor simulations "shifted **20.1%** of high-risk patients to lower acute kidney injury risk strata." The denominator — how many patients were high-risk — is **not reported**, so the count behind the 20.1% is unknown.

**A genuine validity check worth naming:** the model **reconstructed canonical drug-response curves**. That is a face-validity test — does the thing recover pharmacology we already know? — and passing it is meaningful evidence the model learned physiology rather than dataset artefacts. Few papers in this list run anything equivalent.

**Comparators:** described only as "alternative benchmark models." **Not named.**

**Authors' stated limitation:** the model "provides a basis for proactive, patient-specific intraoperative decision support, **pending validation in randomized trials**." Appropriately self-limiting.

**Calibration, decision-curve analysis, funding, competing interests, ethics approval, code and data availability, reporting guideline (TRIPOD+AI would apply):** all **not retrievable** from the abstract.

## 3. How Strong Is This Evidence? (Grade 4 out of 5 — lower end, and conditional)

**What this grade means, and the condition attached.** The clinician head-to-head, the independent-hospital validation, the drug-response-curve reconstruction, the decision to report AUPRC alongside AUROC, and the explicit randomised-trial caveat together earn a 4. It sits at the **lower** end because two of its four headline metrics are uninterpretable as published, its comparators are unnamed, and its most striking claim is model-internal.

**The condition, stated plainly: this grade assumes the missing event rates are favourable.** If hypotension occurred in roughly 7% of windows, an AUPRC of 0.46 is a seven-fold lift and excellent. If it occurred in 30–40%, the same 0.46 is a 1.2-to-1.5-fold lift and the discrimination claim is much weaker than the AUROC of 0.90 implies. **I cannot tell which, and the grade should move if the full text says.** Since this paper's copyright line is Springer Nature's open-access form, that may be checkable within weeks — unlike the last three entries.

**For calibration against recent entries:** entry 94 (a registered randomised trial) sits at the upper end of a 4; entry 95 (retrospective, eight external cohorts, two stress tests) at the lower end. This sits beside entry 95 — fewer validation cohorts, but it has the clinician comparison entry 95 lacked.

**What is genuinely excellent:**

**It compared itself against the humans it would assist, on identical tasks, with a statistical test.** This is rare and it is the right experiment. A forecasting model's benchmark is not another model, it is the anaesthetist who would otherwise be doing the forecasting. Nearly every paper in this list declined this comparison; this one ran it.

**It reconstructed known drug-response curves.** This is a mechanistic sanity check and a strong one: a model that has learned spurious correlations has no reason to recover the shape of a dose-response relationship it was never told about. It is the closest thing in this paper to the disease-mimic stress test that impressed me in entry 95.

**It reports AUPRC alongside AUROC**, for both classification tasks. Most papers report AUROC alone, which flatters a rare-event problem. Reporting both is better practice even though the floors are missing.

**External validation at an independent hospital**, with correlations that did not degrade.

**The medication stream is integrated**, not just vital signs — which is both a modelling advance and the reason the counterfactual exercise was possible at all.

**The conclusion names the right next study.** "Pending validation in randomized trials" is exactly the correct frame for a retrospective counterfactual, and the authors wrote it themselves.

**What holds it at the lower end:**

**Both AUPRCs are uninterpretable without their event rates**, and neither is given. This is the single easiest thing to fix and the one that most limits what a reader can conclude.

**The clinician comparison's spreads exceed its effect.** Standard deviations of 8.0 and 11.5 against a 5.0-point difference give a Cohen's d of 0.505 and roughly a **36% chance that a clinician forecast beats a model forecast** on any given comparison. "Lower error than practising anaesthesiologists" is true and is not "better than doctors."

**The comparators are unnamed.** "Outperformed alternative benchmark models" cannot be assessed. And for external context — flagged as unverified, from search-tool abstracts — a 2026 *PLoS Medicine* transformer trained on 319,699 cases reports AUROCs of 0.904, 0.892 and 0.882 at 5, 10 and 15 minutes. If that figure is right, **ORacle's 0.90 is in line with the published field rather than ahead of it**, which makes naming the comparators more important, not less.

**The counterfactual claim is circular as stated.** Risk strata are ORacle's own output. A simulation showing that ORacle's predicted risk falls when you change ORacle's inputs is internally consistent and evidentially empty with respect to patients.

**A specific unaddressed question about the hypotension task.** Among the comparator papers — again, unverified, from a search tool — one reports that training without "lead-gap filtering" inflated AUROC by 16.7%, and concludes that unfiltered models learn to **detect hypotension already underway** rather than predict future events. ORacle says it "detected impending hypotension before onset." How the lead time was enforced is exactly what determines whether 0.90 is prediction or detection, and the abstract does not say.

**No calibration reported**, for a model intended to guide drug decisions.

**Ranges instead of values.** Correlations given as 0.70–0.83 and 0.72–0.87 across unnamed variables cannot be compared with each other, which is why the external-above-internal oddity cannot be resolved.

**Single development institution**, and 41 authors from substantially one department — so the independent-hospital validation is an external site, not an external team.

## 4. The Editor's Concerns

Every item is a question for the methods, which I could not read.

**Concern 1: report the event rate beside every AUPRC. This is the highest-value fix in the paper.**

You report AUPRC 0.46 for hypotension and 0.37 for acute kidney injury, and you deserve credit for reporting them at all — most papers give AUROC alone and let a rare-event problem look easier than it is.

But an AUPRC's floor is the event rate, and you do not give it. Here is what your 0.46 means across plausible rates: at 6.6% it is a **7.0-fold** lift over chance; at 10%, 4.6-fold; at 15%, 3.1-fold; at 20%, 2.3-fold; at 30%, 1.5-fold; at 40%, **1.15-fold**. The same number is a triumph at one end of that range and almost nothing at the other.

For your kidney-injury AUPRC of 0.37, at a 5% event rate that is 7.4-fold, at 10% it is 3.7-fold, at 15% it is 2.5-fold.

Please state the number of windows and the number of events for each task, and report each AUPRC as a ratio to its own floor. One number per task closes this.

**Concern 2: report the clinician comparison properly, including how often the clinician won.**

Your point estimates — 13.3% versus 18.3% — favour the model, and p < 0.001 says the difference is not chance. But your own standard deviations, 8.0 and 11.5, are each larger than the 5.0-point difference. That gives a Cohen's d of about 0.505, and implies that **a randomly drawn clinician forecast beats a randomly drawn model forecast roughly 36% of the time.**

That is not a criticism of the result; it is the result, stated in the form a reader needs. Please report the proportion of paired comparisons the model won, the distribution of per-case differences, and a confidence interval on the difference in mean absolute error rather than only a p-value.

And please describe the protocol, because its details decide what the comparison means. How many anaesthesiologists, how many cases each, and was the design paired? Did the clinicians see the same continuous physiologic and medication streams ORacle had, or a summary? How much time did they have per forecast? Were they forecasting prospectively in the room, or reading a retrospective record with the benefit of knowing a case was selected for study? A clinician forecasting from a chart excerpt under time pressure is not the same benchmark as a clinician standing at the machine.

**Concern 3: the counterfactual analysis measures your model's beliefs, not patient outcomes. Say so where the claim is made.**

You report that retrospective counterfactual vasopressor simulations shifted 20.1% of high-risk patients to lower kidney-injury risk strata. Those strata are produced by your model. So the finding is: when ORacle's inputs are altered in a direction ORacle associates with lower risk, ORacle predicts lower risk. That is a coherence check on the model, and a reasonable one — a model that failed it would be worrying.

It is not evidence about patients. The observed data cannot tell you what would have happened under different treatment, because the treatment actually given was chosen by clinicians responding to information — some of it not in your dataset — that also predicts the outcome. That is confounding by indication, and no amount of model capacity removes it.

Your conclusion's "pending validation in randomized trials" is the right frame and I want to credit it. But the 20.1% sentence will be quoted without that clause. Please attach the caveat to the claim itself, state how many patients the 20.1% represents, and if you have done any formal causal analysis — a sensitivity analysis for unmeasured confounding, a negative-control outcome, an instrumental variable — report it. If you have not, say that the simulation is a model-internal consistency exercise.

**Concern 4: name your comparators, and position your AUROC against the published field.**

"Outperformed alternative benchmark models" cannot be evaluated. Please name them, with their architectures and the data they were trained on, and state whether they were re-trained on your data or taken off the shelf.

And please position the result against published work. I note — flagging this as context from a literature search rather than a verified figure — that a 2026 *PLoS Medicine* transformer trained on 319,699 cases reports AUROCs of 0.904, 0.892 and 0.882 at 5, 10 and 15 minutes for the same outcome, and a 2026 *BMC Anesthesiology* model reports an internal 5-minute AUROC of 0.9442. If those are comparable, your 0.90 is within the existing range, and your paper's contribution is the medication integration, the scale, the clinician comparison and the counterfactual machinery — not the discrimination number. That is still a substantial contribution, and it would be better served by saying so.

**Concern 5: state the lead time and how you enforced it.**

You report detecting "impending hypotension before onset" at AUROC 0.90. The central question for any such claim is how far before, and what prevented the model from simply recognising hypotension already in progress.

Among the comparator literature — again unverified context — one 2026 paper reports that removing "lead-gap filtering" inflated its AUROC by 16.7%, and concludes that unfiltered models learn to detect ongoing rather than future hypotension. That is a large effect and it bears directly on your headline.

Please state the prediction horizon, the gap enforced between the last input sample and the event, whether windows containing hypotension at prediction time were excluded, and performance at several horizons. A model that holds 0.90 at a ten-minute lead with a strict gap is a different and better object than one that achieves it at one minute.

**Concern 6: report calibration.**

Your intended use is drug decisions. A clinician needs to know not only that ORacle ranks patients correctly but that a stated 30% risk corresponds to roughly 30% of such patients experiencing the event. Discrimination without calibration cannot support a treatment threshold. Entry 90 in this reading list transported its discrimination almost perfectly to an external cohort and saw its usable operating point collapse; only calibration reveals that. Please report calibration per task, per site, with a decision-curve or net-benefit analysis.

**Concern 7: give per-variable values, not ranges, and explain the external-above-internal result.**

Your internal correlations are 0.70–0.83 and your external ones 0.72–0.87. **The external range sits above the internal range**, which is unusual enough to need a sentence. If the two ranges cover different physiologic variables they are not comparable and the apparent improvement is an artefact of presentation. If they cover the same variables, the external site's case mix was easier and that is worth saying. Per-variable numbers for both sites would resolve it.

**Concern 8: smaller matters.** Name a reporting guideline — TRIPOD+AI applies. State funding and competing interests. State code and model availability, which decides whether "provides a basis for decision support" is actionable by anyone else. And describe the external hospital: its size, case mix, and whether any of its data informed development.

## 5. Statistics Spotlight

Three lessons. The first and third are about reading a comparison correctly; the second is the most reusable arithmetic in this entry.

**Lesson 1: when a model "beats" humans, look at the spread, not just the means.**

The headline: model mean absolute error **13.3% ± 8.0**, clinicians **18.3% ± 11.5**, p < 0.001.

Three separate questions hide in there, and people routinely answer only the first.

**Is the difference real?** That is what the p-value addresses, and p < 0.001 says yes — a gap this large is very unlikely if the two were equally good.

**How big is the difference?** 5.0 percentage points, a 27.3% relative reduction. Useful, not dramatic.

**How often does the model actually win?** This is the question nobody asks, and it is answerable. Standardise the difference by the spread: **Cohen's d = difference ÷ pooled standard deviation**. The pooled SD is √((8.0² + 11.5²)/2) = 9.91, so d = 5.0/9.91 = **0.505** — a medium effect by convention.

Now convert that into a win rate. For two roughly normal error distributions, the chance a clinician's error is smaller than the model's is:

**Φ( (model mean − clinician mean) / √(model SD² + clinician SD²) ) = Φ( −5.0 / √(64 + 132.25) ) = Φ(−0.357) = 36.1%**

**So the clinician is more accurate than the model in roughly 36 of every 100 comparisons.** The model is genuinely better on average and loses more than a third of the time.

**The intuition:** the SDs (8.0, 11.5) are each **larger** than the gap between the means (5.0). When variation within each group dwarfs the difference between groups, the distributions overlap heavily, and a difference in averages coexists with frequent individual reversals. A p-value is insensitive to this, because with enough comparisons even a tiny mean difference becomes significant.

**Everyday version:** a basketball team averaging 95 points to their rivals' 90 is better, and loses plenty of games. "Higher average score" and "wins every time" are different claims.

**Watch-out:** whenever you see "model outperformed clinicians," look for two things: the spread beside each mean, and the **proportion of cases the model won**. If a paper gives only means and a p-value, compute d yourself and convert it to a win rate. A medium effect with a tiny p-value usually means a large sample, not a large advantage. (My calculation assumes the two sets of errors are independent; a paired design would give a sharper test but would not reduce the overlap, which is a property of the distributions.)

**Lesson 2: an AUPRC is meaningless without its floor, and the floor is the event rate.**

This list has made this point before. ORacle lets me make it with unusual force, because the field supplies a natural experiment.

**AUROC** asks: does the model rank a patient who has the event above one who does not? Its floor is always **0.5**, regardless of how rare the event is. That fixed floor is why AUROC is comfortable and also why it flatters rare-event problems.

**AUPRC** (area under the precision-recall curve) asks something closer to what a clinician needs: among the cases you flag, how many are real? **Its floor is not 0.5. It is the event rate itself.** A model that flags at random achieves an AUPRC equal to the proportion of positives.

So the same AUPRC means wildly different things at different event rates. ORacle's hypotension AUPRC of **0.46**:

- at a 6.6% event rate → floor 0.066 → a **7.0-fold** lift. Excellent.
- at 10% → **4.6-fold**
- at 15% → **3.1-fold**
- at 20% → **2.3-fold**
- at 30% → **1.5-fold**
- at 40% → floor 0.40 → a **1.15-fold** lift. Almost nothing.

**The paper reports 0.46 and not the rate.** Its kidney-injury AUPRC of 0.37 has the same problem: 7.4-fold at a 5% event rate, 2.5-fold at 15%.

**Now the natural experiment, and it is striking.** Five papers tackling intraoperative hypotension prediction report — and I flag these as unverified figures from search-tool abstracts, used as context — the following. A *BMC Anesthesiology* model: AUROC 0.9442, **AUPRC 0.9387**. A *Frontiers in Medicine* model: AUROC 0.857, AUPRC 0.413 internally and 0.894/0.540 externally. A conference paper: AUROC 0.7360, **AUPRC 0.1794** — and that paper does the right thing, stating its floor explicitly at 0.0657 and its lift at **2.73-fold**.

**Line those up: AUROCs span 0.736 to 0.944, a narrow band. AUPRCs span 0.179 to 0.939 — a five-fold spread on the same clinical task.** That spread is not mostly about model quality. It is about how each study defined its event and sampled its windows, which sets each study's floor. The 0.9387 implies a nearly balanced sample; the 0.1794 sits on a 0.0657 floor and represents a harder problem solved respectably. **On lift, the model with the lowest AUPRC may be the better model.**

**Everyday version:** "I found 46% of the hidden coins" means one thing on a beach where 7% of the sand has coins and quite another where 40% does. Without knowing the ground, the number is not a score.

**Watch-out:** never compare AUPRCs across studies without each study's event rate — and never accept one within a study without it either. Ask for the ratio of AUPRC to the event rate. And when a paper reports a high AUROC beside a modest AUPRC, as here (0.90 and 0.46), that gap is itself informative: it is the signature of a rare event, and it means the model ranks well while still producing many false alarms at any useful sensitivity.

**Lesson 3: a counterfactual simulated by a model is the model talking to itself.**

This is new territory for this reading list, and it is the claim most likely to be misread.

ORacle re-ran past cases with different vasopressor decisions and reports that this moved **20.1% of high-risk patients into lower kidney-injury risk strata.** It is easy to hear that as "giving these drugs differently would reduce kidney injury in one in five high-risk patients." It does not say that.

**What the exercise actually does.** The risk strata are ORacle's own predictions. The simulation changes an input and re-reads ORacle's output. So the finding is: *when you move an input in a direction the model has learned to associate with lower risk, the model predicts lower risk.* That is a coherence property of the model. A model that failed it would be broken — so passing is reassuring and not surprising.

**Why it cannot be a treatment effect.** To know what would have happened under different treatment, you need to rule out that the treatment given was chosen *because of* things that also drive the outcome. In an operating room it plainly was: the anaesthetist gave vasopressors to the patients who looked like they needed them, using information including things no dataset captures — the surgical field, the conversation with the surgeon, how the patient looks. Sicker patients got more drug, and sicker patients had worse kidneys. A model trained on that history has absorbed the clinicians' decision rule along with the physiology, and it cannot separate "this drug helps" from "this drug was given to people who were already in trouble." That is **confounding by indication**, and more data and bigger models do not fix it; only randomisation, or a careful causal design with explicit assumptions, does.

**The everyday version:** from hospital records, people given umbrellas get wet more often. A model trained on that data, asked to simulate "what if we gave this person an umbrella," will predict they get wetter. The model is faithfully reporting a real pattern in its data and the causal reading is backwards.

**Watch-out — and this is a checklist for any "counterfactual" or "what-if" claim from observational data.** Ask: (1) Is the outcome an observed event, or the same model's own prediction? Here it is the latter, which makes the claim circular. (2) What rules out confounding by indication — a stated causal assumption, a sensitivity analysis for unmeasured confounding, a negative-control outcome, an instrument? (3) Is the counterfactual inside the range of what the data actually contains, or is the model extrapolating to drug decisions nobody made? (4) Does the paper call it a hypothesis or a finding?

ORacle passes the last test — the authors say "pending validation in randomized trials," which is exactly right. **The word "counterfactual" in a paper title should make you read more carefully, not less.**

## 6. Jargon Translator

**Intraoperative** — during surgery. **Perioperative** — the whole period around it.

**Anaesthesiologist / anaesthetist** — the doctor who keeps you unconscious, pain-free and physiologically stable through an operation, continuously adjusting drugs.

**Mean arterial pressure (MAP)** — the average blood pressure through one heartbeat cycle; the number anaesthetists watch most. Roughly below 65 mmHg is the usual threshold of concern.

**Intraoperative hypotension** — blood pressure dropping too low during surgery. Associated with kidney injury, heart injury and death afterwards.

**Vasopressor** — a drug that raises blood pressure by tightening blood vessels. The main lever for treating hypotension in theatre.

**Acute kidney injury (AKI)** — a sudden drop in kidney function, here measured after surgery. A common and serious complication.

**Foundation model** — a model trained broadly on a large dataset so that its learned representation can be reused for many later tasks. The term's content is **transfer**: that one trained object serves several purposes.

**Learned embeddings** — the numbers a model produces to summarise its input, which can then feed other tasks. Here, embeddings from the physiologic model were reused to predict kidney injury.

**Physiologic forecasting** — predicting what a measurement will be a few minutes from now.

**Pearson's r** — how tightly two measurements track on a straight line, from −1 to +1. **r²** is the fraction of variation explained, and is the more honest number: r = 0.70 sounds like 70% and is 49%.

**Mean absolute error (MAE)** — the average size of the mistake, ignoring direction. Lower is better. Reported here as a percentage of the true value.

**Standard deviation (±)** — how spread out the individual errors were. Crucial here, because the spreads exceed the difference between model and clinicians.

**Cohen's d** — a difference divided by the pooled spread, so effects can be compared across scales. About 0.2 small, 0.5 medium, 0.8 large. Here 0.505.

**p-value** — the probability of seeing a difference this large if there were truly none. Says whether an effect exists, never how large or how useful. With a big sample, tiny differences get tiny p-values.

**AUROC** — the chance the model ranks an event case above a non-event case. Floor 0.5 **always**, whatever the event rate.

**AUPRC (area under the precision-recall curve)** — closer to "of the cases I flag, how many are real?" **Its floor is the event rate**, not 0.5 — which is why it cannot be read without that rate. See Lesson 2.

**Precision / positive predictive value** — of those flagged, the fraction that are genuine. **Recall / sensitivity** — of the genuine cases, the fraction flagged.

**Calibration** — whether a predicted probability matches observed frequency. Distinct from discrimination, and not reported here.

**Counterfactual** — what would have happened under a different choice. From observational data this requires causal assumptions; see Lesson 3.

**Confounding by indication** — treatments are given to the people who seem to need them, so treatment is entangled with severity. The central obstacle to reading any observational treatment comparison causally.

**Risk strata** — groups formed by predicted risk (high, medium, low). Note that in this paper they are the model's own output, which is why a shift between them is a statement about the model.

**Drug-response curve** — the known relationship between a drug's dose or concentration and its physiologic effect. Recovering a canonical one the model was never told about is a face-validity check.

**Lead time / lead gap** — how far in advance a prediction is made, and the enforced interval between the last input and the event. Without a gap, a model can score well by noticing an event already beginning — detection dressed as prediction.

**Retrospective** — using data already collected. The contrast is **prospective**, collecting it going forward. **External validation** — testing at a different site; here one independent hospital.

**TRIPOD+AI** — the reporting checklist for AI prediction models. Not named in the abstract.

## 7. What You Can (and Can't) Say

**You can say:**

- A Stanford team built a model, ORacle, on 29 million minutes of operating-room recording from more than 168,000 procedures, integrating continuous physiology with the drugs given.
- It forecast physiologic variables with correlations of 0.70–0.83 internally and 0.72–0.87 at an independent hospital — roughly half to three-quarters of the variation explained.
- Compared head-to-head with practising anaesthesiologists on identical blood-pressure forecasting tasks, the model's average error was **13.3%** against the clinicians' **18.3%** (p < 0.001) — a 27.3% relative reduction.
- It flagged impending low blood pressure with an AUROC of 0.90, and the authors also reported an AUPRC of 0.46 beside it, which most papers omit.
- The model reconstructed known drug-response curves it was not taught — a meaningful sign it learned physiology rather than dataset quirks.
- The authors state that the approach awaits validation in randomised trials.

**You can't say:**

- **"AI beats anaesthesiologists."** The model is better on average, and the standard deviations (8.0 and 11.5) exceed the 5-point gap. A clinician forecast is more accurate than a model forecast in roughly **36% of comparisons**.
- **"It predicts hypotension with 90% accuracy."** 0.90 is an AUROC — a ranking measure — not an accuracy. And the AUPRC of 0.46 cannot be judged at all without the event rate, which is not reported: it is a 7-fold lift over chance if hypotension occurred in 6.6% of windows, and a 1.15-fold lift if it occurred in 40%.
- **"Changing vasopressor use would cut kidney injury in 20% of high-risk patients."** The 20.1% describes a shift in **the model's own predicted risk** when its inputs were altered, not in observed outcomes. Treatment in theatre is given to the patients who appear to need it, so observational data cannot separate the drug's effect from the reason it was given. The authors say randomised trials are needed; that caveat belongs with the number.
- **"It's better than existing hypotension prediction models."** The comparators are unnamed. For context — unverified, from a literature search — a 2026 *PLoS Medicine* transformer reports AUROC 0.904 on the same task, so 0.90 appears to be within the published range rather than beyond it.
- **"It works in operating rooms generally."** Developed at one institution, validated at one further hospital, with 41 authors from substantially one department. External site, not external team.
- **"It's ready to guide drug decisions."** No calibration is reported, no prospective evaluation, and no randomised trial. A model intended to support dosing needs a predicted risk that means what it says, not only one that ranks correctly.
- **Anything about the methods** — event rates, the clinician protocol, lead times, calibration, funding, competing interests. I could not read them; my concerns are questions.

**This is education, not medical advice.** If you are having surgery and are worried about blood pressure or kidney risk, the people to ask are your anaesthetist and surgeon at the pre-operative visit; existing practice already monitors these things continuously. ORacle is a research model, not available in any operating room, and nothing here changes how anaesthesia is given today.

## 8. Bottom Line for Your Life

**For reading papers:** three habits, and the first two take a minute each.

**When something "beats" humans, find the spread.** Means and a p-value answer whether a difference exists; they do not tell you how often the winner wins. Divide the difference by the pooled standard deviation to get Cohen's d, then convert: the chance the comparator beats the model is Φ(−d/√2)·(roughly). Here that turned "13.3% versus 18.3%, p < 0.001" into "the clinician is more accurate about 36% of the time." Both statements are true; only the second tells you what to expect in a given case.

**When you see an AUPRC, demand its floor.** An AUROC's floor is always 0.5; an AUPRC's floor is the event rate. So an AUPRC of 0.46 is a seven-fold lift at a 7% event rate and essentially nothing at 40%, and a paper that gives the number without the rate has given you a quantity you cannot use. The five comparator papers here make the point unanswerable: AUROCs across them span a narrow 0.736 to 0.944 while AUPRCs span 0.179 to 0.939 — a five-fold spread driven by how each study defined its event, not by how good the models are.

**And treat the word "counterfactual" as a reason to slow down.** Ask whether the outcome being shifted is a real event or the same model's own prediction. Here it is the prediction, which makes the claim a coherence check on the model rather than evidence about patients. Then ask what rules out confounding by indication — the fact that treatments go to the people who seem to need them. In an operating room that confounding is overwhelming, and no quantity of data removes it.

**For the subject itself:** two things deserve separating.

The problem is real and well chosen. Keeping someone physiologically stable under anaesthesia is a genuine minute-to-minute forecasting task that humans do under load, and sustained low blood pressure during surgery really is linked to harm afterwards. A model that integrates the **drugs** alongside the vital signs — rather than vital signs alone, as most of this literature does — is attacking the part a clinician actually controls. And two of this paper's choices are better than its field's norm: it compared itself against the humans it would assist, and it checked that it had recovered pharmacology nobody told it about.

What it establishes is that a large model forecasts intraoperative physiology at one hospital and one external site somewhat better than clinicians do on a constructed task, with discrimination roughly in line with existing published models. What it does not establish is how often it would help in any individual case, whether its probabilities can be acted on, whether its 0.90 reflects prediction or partial detection of events already beginning, or — most importantly — that acting on its counterfactual suggestions would prevent a single kidney injury. The authors name the study that would settle the last of those, and they are right that it is a randomised trial.

A closing note on access, and for once it is good news. The last three entries in this list were permanently closed — paywalled with all rights reserved, no PMC body ever coming. This one carries Springer Nature's **open-access** copyright line, which means the full text should become readable, and the missing event rates, the clinician protocol and the calibration analysis may all be checkable within weeks. **This entry is therefore provisional, and the licence field is what told me so** — one call, at the moment of shelving, deciding whether a paper is worth returning to.

---

## Appendix: pre-registered questions, verification, landmark screen, restock, and status on 2026-12-03

### The three questions written down before retrieval

**Question 1.** *"The clinician head-to-head — same inputs, same horizon, prospective or from a chart? How many clinicians, how many cases, paired or not (286, 384)?"*

**Not answerable from the abstract — and the quantitative half turned out to be answerable anyway, which is the entry's first finding.** The protocol is entirely absent: no count of clinicians, no cases per clinician, no statement of whether the comparison was paired, what the clinicians saw, how long they had, or whether they forecast prospectively. **But the reported means and standard deviations are enough to compute the overlap**: d = 5.0/9.91 = **0.505**, and P(clinician beats model) = Φ(−5.0/√196.25) = **36.1%**. Became technique 417.

**Question 2.** *"AUROC 0.90 with AUPRC 0.46, and 0.74 with 0.37 — what is each event rate, since an AUPRC must be read against its own floor (380)?"*

**Neither event rate is reported, so neither AUPRC is interpretable** — and the range of possible meanings is enormous: 0.46 is a **7.00-fold** lift at a 6.57% event rate and a **1.15-fold** lift at 40%. The literature search then produced an unusually clean demonstration: across five papers on the same task, **AUROCs span 0.736–0.944 while AUPRCs span 0.179–0.939**, a five-fold spread driven by event definition rather than model quality, with one comparator explicitly reporting its floor (0.0657) and lift (2.73-fold). Became technique 418.

**Question 3.** *"The counterfactual — does 'shifted 20.1% to lower risk strata' mean the model's predicted risk changed, or observed outcomes?"*

**Answered from the abstract's own wording: it is the model's predicted risk.** Risk strata are ORacle's output, so the simulation shows the model's prediction moving when the model's inputs move — a coherence check, not evidence about patients, and confounded by indication in a setting where confounding by indication is overwhelming. The denominator is not given, so the count behind 20.1% is unknown. The authors' "pending validation in randomized trials" is the correct frame. Became technique 419.

**A fourth question raised by the comparator literature, which I had not pre-registered and which is the sharpest methodological question in the entry:** one comparator reports that removing **lead-gap filtering** inflated AUROC by **16.7%**, concluding that unfiltered models learn to detect hypotension *already underway* rather than predict future events. ORacle claims detection "before onset" at AUROC 0.90 and states no lead time or gap. Became technique 420.

### Verification performed

Arithmetic checked with an independent script (`verify_oracle.py`).

**Confirmed internally consistent:** 29,000,000 minutes / 168,000 procedures = **172.6 minutes per case**, i.e. 2.88 hours — a plausible mean operation length, so the two scale figures corroborate each other.

**Derived by me, not in the paper:**

- Clinician comparison: difference **5.0** percentage points, **27.3%** relative reduction, pooled SD **9.91**, Cohen's **d = 0.505**, **P(clinician better) = 36.1%**
- AUPRC lifts for hypotension (0.46): **7.00×** at 6.57%, 4.60× at 10%, 3.07× at 15%, 2.30× at 20%, 1.53× at 30%, **1.15×** at 40%
- AUPRC lifts for AKI (0.37): 7.40× at 5%, 3.70× at 10%, 2.47× at 15%, 1.85× at 20%
- Variance explained: internal r 0.70–0.83 → **49.0%–68.9%**; external r 0.72–0.87 → **51.8%–75.7%**
- The **external correlation range sits above the internal range**, which is unusual and unresolvable from the abstract because per-variable values are not given

**Comparator context, and its standing stated precisely.** Five papers on intraoperative hypotension prediction were surfaced by a literature search and are used above as context and as a source of questions. **Their figures come from abstracts returned by that search tool and were NOT independently verified against their primary records**, so they are cited as prompts, never as established fact, and each use is flagged. They are: a *BMC Anesthesiology* hybrid model (AUROC 0.9442, AUPRC 0.9387); a *PLoS Medicine* transformer trained on 319,699 cases (AUROC 0.904/0.892/0.882 at 5/10/15 min); a *Frontiers in Medicine* dynamic model (internal AUROC 0.857 / AUPRC 0.413, external 0.894 / 0.540); an arXiv physics-informed model; and a conference paper reporting AUROC 0.7360, AUPRC 0.1794 against a stated 0.0657 floor with a 2.73-fold lift and the lead-gap finding above.

**Not retrievable (statements about my access, not the paper):** the entire Methods section; event rates and window counts for both classification tasks; the clinician-comparison protocol in all respects; the lead time and gap for hypotension detection; the identity of the "alternative benchmark models"; per-variable correlations for either site; calibration; decision-curve or net-benefit analysis; the denominator behind the 20.1%; any formal causal analysis; the external hospital's size and case mix; funding; competing interests; ethics approval; code and model availability; and any named reporting guideline.

**Licence status, and the refinement that emerged today.** The record carries **`"© 2026. The Author(s)."`** — Springer Nature's **open-access** copyright form, with **no** "under exclusive licence" clause. The `is_open_access` flag reads false and `license.type` is null, but both are routinely unpopulated for a paper published the previous day. **So unlike entries 93, 94 and 95, this entry is PROVISIONAL and should be re-graded when the full text appears.** Two sibling papers licence-checked today confirm the contrast: VersaMammo in the same journal reads *"under exclusive licence to Springer Nature Limited"* (closed), and a *Lancet Digital Health* review reads Elsevier "all rights reserved" (closed). Became technique 421.

**Link verification:** the DOI was searched against the live PubMed index today and resolves uniquely to PMID 43126993; the article record and licence were retrieved from the live PubMed record today. Publisher and resolver hosts are DNS-blocked here, so live-record verification is the basis, as the standing rule permits. **Nothing was reproduced that was not read.**

### Landmark screen, 2026-11-26 → 12-03, and a displacement MADE

**Five records. Three new, and two were genuine landmarks published 2026-12-02.**

**43126993 — ORacle, decoded today as entry 96.** It displaced shelf item (Q) because it carries the **head-to-head clinician comparison** this list has almost never had, reports **AUPRC alongside AUROC** for two tasks, runs a **drug-response-curve face-validity check**, and makes a **counterfactual causal claim** that is new territory here and the most instructive thing to take apart in weeks.

**43126994 — VersaMammo**, a mammography foundation model in the same journal: 679,911 images, "ranked first in 50 of 68 internal and 20 of 24 external validation experiments" across 92 experiments, with a reader study reporting parity with senior radiologists. **Licence-checked: closed.** **Shelved as (S)** — see below.

**43127050** — a *Nature* Perspective on AI and public opinion research. Thoughtful, and about survey methodology rather than medical AI, so out of scope. **Not shelved.**

**43112877** — ScreenTrustMRI, decoded 2026-12-01 as entry 94. **43104024** — the *Nature* Author Correction, assessed on five previous days; changes no reported result.

**Shelf item (Q) was NOT decoded and stays unticked.**

### RESTOCK COMPLETED — the blocking item from yesterday is cleared

Yesterday's restock failed twice over: the `pmc[sb]` filter returns zero results in this environment, and `convert_article_ids` errored at every batch size. **Today the amended method worked.** The converter functioned normally (yesterday's `API_ERROR` was transient), and every candidate was **licence-checked at the moment of shelving** rather than after days of re-checks — the discipline technique 406 exists to enforce.

**Two items added, taking the shelf from one spare to three:**

**(S) VersaMammo — a versatile foundation model for AI-enabled mammogram interpretation.** PMID 43126994, DOI 10.1038/s41551-026-01799-0, *Nat Biomed Eng* 2026 Dec 2, Huang F et al. (HKUST; Sun Yat-sen; Kunming Medical; Chongqing). **No PMC copy; licence-checked as "under exclusive licence to Springer Nature Limited", so CLOSED and abstract-only — final, not provisional.** **679,911 images**, the largest multi-institutional mammogram dataset reported; two-stage pretraining by self-supervised learning plus knowledge distillation; **a benchmark of 92 experiments across 5 clinical task types, ranking first in 50 of 68 internal and 20 of 24 external validation experiments**; and a controlled reader study reporting performance "on par with senior radiologists." **Why it earns a slot: the "ranked first in 50 of 68" framing is a selective-reporting and multiplicity problem of a kind this list has not yet had in this exact shape — it means the model LOST 18 of 68 internal and 4 of 24 external comparisons, and 92 experiments invite the winner's-curse question (311) at a scale nothing here has reached.** **First questions: were the 92 experiments prespecified or assembled, and is "ranked first in 50 of 68" a prespecified primary analysis or a tally after the fact (311, 401)? What is the non-inferiority margin behind "on par with senior radiologists", how many readers, and was the reader study powered for equivalence or merely failing to find a difference (367)? And it pairs directly with entry 94's ScreenTrustMRI — both are breast screening, one randomised with a clinical endpoint and one a benchmark sweep, which is the cleanest available contrast between evidence that changes care and evidence that ranks models.**

**(T) Artificial intelligence literacy among health-care professionals: a systematic review of reported competency needs.** PMID 43078740, DOI 10.1016/j.landig.2026.101108, *Lancet Digital Health* 2026 Nov 24, Herpertz J et al. (Charité; Beth Israel Deaconess; Oxford; Mayo Clinic Platform; corresponding author Torous J). **No PMC copy; licence-checked as Elsevier "All rights reserved", so CLOSED and abstract-only — final.** **70 studies from 21 countries after screening 4,095 records**, 42 empirical and 28 perspective papers, **PRISMA 2020**, and **preregistered on the Open Science Framework** — which technique 415 has just established as the most valuable property a candidate can have, since a registration is a primary source no paywall controls. Reported competency domains: AI fundamentals 88.1%, ethical reasoning 71.4%, tools and applications 71.4%; and in 20 studies ranking competencies by importance, tools-and-applications and **pre-adoption evaluation** ranked highest. **Why it earns a slot: "the ability to evaluate AI before adoption" ranking top among clinicians' own stated needs is a description of exactly what this reading list does, which makes it the closest thing to a mirror the list has encountered. First move: retrieve the OSF preregistration and run the 410 ladder against it.**

**Shelf after today: THREE spares — (Q), (S), (T) — and all three are abstract-only.** That is the access constraint, not a sampling failure: of five candidates licence-checked across today and yesterday, **zero** were open access.

### Status

**Queue:** entry 96 is the list's first head-to-head human-versus-model comparison with a statistical test, and its first counterfactual causal claim.

**Shelf: three spares, all abstract-only.** **(Q)** LLM-in-clinical-neurology scoping review, PROSPERO-registered, **next**; **(S)** VersaMammo; **(T)** the AI-literacy review, OSF-preregistered.

**The access picture, stated once more because it now shapes the list's method.** Entries 93, 94, 95 and the two newly shelved items are all permanently closed. **Entry 96 is the first in a week that is merely provisional**, and the licence field is what distinguished it — Springer Nature's bare "© The Author(s)" versus its "under exclusive licence" form. **That distinction is now part of the shelving check**, alongside the registration criterion from 415: a registered or preregistered study is worth more than an unregistered one of equal design, because its prespecification survives a paywall. **Both (Q) and (T) qualify on that ground, which is the main reason they are on the shelf.**

**Standing watch items:** PM Heart trial results (protocol PMID 42893738), quarterly. **NCT04832594** (ScreenTrustMRI), quarterly — harms data, the composite's component breakdown, the baseline-MRI detection count. **NEW — PMID 43126993 (ORacle), re-check for a PMC copy in about two weeks:** its copyright line is the open-access form, so a full text is expected, and the event rates, clinician protocol, lead-gap handling and calibration would all then be checkable. **This is the first entry added to a watch list for its own upgrade rather than for someone else's follow-on.**

**Standing offers, not yet taken up:** upgrade the abstract-only entries (Gulshan #2, Ardila #8, McKinney #10, Gabet #93, Salim #94, Croon #95, Ghanem #96) if PDFs are supplied — **entry 96 is the one most likely to resolve on its own**; retrofit summary #1 (Vishwanath) with a Statistics Spotlight; upgrade entries 68, 76 and 82 if PMC bodies appear.

**Techniques added today: 417–421.** The queue now holds 421 numbered techniques.

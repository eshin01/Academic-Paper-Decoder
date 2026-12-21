# Ninety-two experts catalogued eighteen ways AI validation goes wrong — and I used it to audit this reading list's own 498 techniques

**Entry 113 — decoded 2026-12-21**

Reinke A, Li ZO, Tizabi MD, André P, Knopp M, Rother MM, Machado IP, Altieri MS, Alapatt D, Bano S, … Madani A, Stoyanov D, Speidel S, Hashimoto DA, Kolbinger FR, Maier-Hein L.
"Current validation practice undermines surgical AI development."
*Nature Biomedical Engineering*, published online 16 December 2026.

Roughly 100 authors across 99 institutions, led from the German Cancer Research Center (DKFZ) Heidelberg, Division of Intelligent Medical Systems. **The author list includes employees of Google DeepMind, NVIDIA, Intuitive, Medtronic, Verb Surgical, KARL STORZ, EnAcuity and Scialytics** — companies that sell surgical AI or the hardware it runs on.

**Verified source links**

- DOI: https://doi.org/10.1038/s41551-026-01841-1
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43199534/
- **Full text read: the arXiv preprint, https://arxiv.org/abs/2511.03769 (v4, 14 October 2026)**

**Basis of this analysis: THE COMPLETE PREPRINT, including all 18 pitfall descriptions, the Delphi methodology with per-round participation rates, the full systematic-screening results, the experiments and the limitations — about 252,000 characters.**

**An important caveat about which version I read.** The journal copy is closed (`pmc_id` null, `is_open_access` false), but a **preprint with an exact title match** exists on arXiv, and that is what I read. **The preprint is v4, dated 14 October 2026; the journal version appeared 16 December 2026.** Everything I quote is from the preprint, and the two could differ — the journal abstract and the preprint agree on every figure I was able to compare (92 experts, 18 pitfalls, three categories), but a reader relying on this summary for the version of record should know the distinction. **Checking for a preprint before accepting a paper as closed is a practice adopted only yesterday, and it paid off immediately.**

**Why this paper, today.** It was shelved on 2026-12-18 and scheduled for a reason unlike any other entry: **it is a catalogue of exactly the errors this reading list has spent 112 entries finding one at a time, assembled independently by 92 experts.** That makes it the first and only chance to audit this list's accumulated technique set from the outside — not to check whether the techniques are right, but to find **which ones are missing.** Section 4 reports what that audit found, and the answer is four real gaps.

## 1. The Gist

Surgical AI barely reaches patients. The paper opens with the number: since 2017 the US Food and Drug Administration has authorised **over 1,000 AI-enabled medical devices**, but the panel covering general and plastic surgery has approved **six**.

The authors argue that a large part of the reason is that the field validates its algorithms badly, and they set out to prove it in three ways.

**First, they built a catalogue.** Over three years, **92 experts from 99 institutions** — surgeons, machine-learning researchers, biostatisticians and regulatory specialists — went through **six rounds of structured consensus-building**, keeping only items that more than 80% agreed on. The result is **18 validation pitfalls** in three groups: problems with the **data**, problems with the **metrics chosen**, and problems with **how results are added up and reported**.

**Second, they counted how common the pitfalls are**, by screening every paper at a major medical-imaging conference. The numbers are bleak. Among the 46 relevant papers: **only one reported confidence intervals.** **98% did not report inter-rater variability.** **66%** did not describe how they combined their results. Among studies with hierarchical data — frames within videos within patients — **only 5% accounted for that structure.** And **exactly one paper** contained enough detail to be reproduced.

**Third, they showed what the pitfalls cost**, using real benchmark data. The headline experiment: when you correctly account for the fact that video frames from the same patient are not independent observations, **confidence intervals get between 2.1 and 13.3 times wider.** The uncertainty was always there; the usual analysis simply hides it.

**And the finding that makes this more than a complaint:** in one benchmark, the algorithm ranked best on average score could not be shown to beat several rivals once the intervals were computed properly. **The pitfalls do not merely flatter results. They change which method appears to win.**

## 2. Study Snapshot

**Component 1 — the consensus catalogue.** A four-to-six-stage Delphi process. A **Delphi** is a structured method where experts answer questionnaires individually, see the group's anonymised responses, then revise — repeating until agreement stabilises, which avoids the loudest voice in a meeting dominating. The panel began at **60 experts from the Surgical Data Science initiative and grew to 92 across 99 institutions**, spanning technical and clinical backgrounds. **Six rounds were conducted. Participation rates were 64%, 70%, 48%, 53%, 46% and 60%.** In the final rounds, **only items with agreement above 80% were kept.** Pitfall candidates came from a literature review, **agentic internet search tools**, and the panel itself.

**The 18 pitfalls.** **Data (6):** non-representative, low-quality or irrelevant data; limited sample size or imbalance; **spurious correlations and shortcut learning**; incomplete annotation; unreliable or inconsistent annotation; **poor data splitting and leakage**. **Metrics (7):** mismatch with clinical needs; **no metrics for temporal aspects**; poor handling of annotation uncertainty; lack of robustness to real-world conditions; non-standardised metric definitions; **hyperparameters imported from other domains**; intrinsic mathematical limitations of individual metrics. **Aggregation and reporting (5):** **non-independence within the test set**; clinically uninformative aggregation; **lack of contextualisation of performance values**; lack of uncertainty analysis; insufficient reporting.

**Component 2 — the prevalence screening.** All papers at **MICCAI 2023** (n = 730) were screened; **51 were surgical data science papers** and **46 met inclusion criteria**; 74% used surgical video. A **follow-up screening of MICCAI 2025 surgical papers (n = 89)** used a simplified protocol and was **conducted by a single rater**.

**What the screening found.** Median dataset: **37 training, 10 validation and 22 test videos** — minimums of 6, 2 and 2. **79% of datasets were used only once.** Only **47%** explicitly reported an untouched test set, unclear in 37%. **77%** assessed no temporal properties and **a single paper** used a temporal consistency metric. **41 metrics were used only once**; the commonest was accuracy; only **30%** justified their metric choice and **20%** cited popularity alone; in **80%** it was unclear whether clinical relevance had been considered. Aggregation was unclear or undescribed in **66%**; only **5%** of studies with hierarchical structure accounted for it; **80%** gave no context for their performance values. **59%** did not fully report dataset sizes; **one** reported confidence intervals; **98%** omitted inter-rater variability; **78%** lacked ethical reporting, **89%** ignored fairness or bias, **91%** omitted governance. **Only one paper reported enough to enable reproducibility.**

**The 2025 re-screen** was "largely consistent," with **no systematic trend towards improvement** — and two things got worse: unclear reporting of an untouched test set rose from **37% to 74%**, and the proportion of metrics used only once rose markedly.

**Component 3 — the experiments**, deliberately confined to the aggregation-and-reporting category. On the **RobustMIS 2019** instrument-segmentation benchmark and the **CholecTriplet** action-recognition dataset, naïve bootstrap confidence intervals were compared against a **hierarchical bootstrap** that respects video and patient structure. Widening factors: **Dice 2.3×, normalised surface Dice 2.1×, mean average precision 13.3×, weighted mAP 10.9×, top-5 accuracy 7.2×.** A separate analysis of the top six RobustMIS algorithms (**2,231 frames from 10 videos**) showed the leading algorithm's advantage over several competitors was not supported once hierarchical intervals of the pairwise differences were computed — **the intervals included zero.** A third experiment on temporal grounding showed that pass/fail accuracy within a time tolerance hides whether a prediction missed by seconds or by minutes.

**Funding and conflicts.** Multiple grants listed, including a Clinical and Translational Sciences Award and European funding. **Industry-affiliated co-authors are named above.**

## 3. How Strong Is This Evidence? (Grade 4 out of 5)

This is a useful and honest piece of work, and the grade reflects two real limits that the authors themselves name.

**What makes it strong.** The Delphi was **large, long and genuinely multidisciplinary** — 92 experts over three years, including biostatisticians and regulatory specialists rather than only engineers, which is exactly the mix that makes a methods consensus worth having. **The 80% agreement threshold is stated**, and the **per-round participation rates are published**, which most Delphi papers do not do. The experiments use **real benchmark data with multi-team predictions**, not simulations, and they quantify the damage rather than asserting it. And the **ranking experiment** is the strongest single result: it converts "your intervals are too narrow" into "your leaderboard may be wrong," which is the version a field actually responds to.

**What holds it to a 4.**

**The prevalence claim rests on a narrower base than "systematic review" suggests.** The journal abstract says "A systematic review of surgical AI papers reveals that these pitfalls are widespread." What was done is a **screening of one conference, one year — 46 included papers.** MICCAI is the leading venue, so it is a defensible sample of methodological practice, and the 2025 re-screen of 89 papers adds reassurance. But **46 papers from a single computer-science conference is not the surgical AI literature**, and it systematically excludes the clinical journals where translational surgical AI also appears. The preprint is careful to call it a "literature screening"; the journal abstract's "systematic review" is the stronger word.

**The experiments cover one of the three categories.** The authors state this plainly — "we focused our experiments on pitfalls concerning metric aggregation and reporting [P3]." So **13 of the 18 pitfalls have no experimental demonstration**, and the empirical weight of the paper sits behind five of them. That is a reasonable scoping decision, not a flaw, but it means the catalogue's data and metric sections rest on consensus and citation rather than measurement.

**Delphi participation dipped below half in two rounds** — 48% and 46%. The authors flag it: "Participation varied across Delphi rounds, raising the potential for biases in the weighting." Section 5 explains why that matters more than it sounds.

**The 2025 re-screen was done by a single rater.** Acknowledged, and it is the component carrying the "no improvement over time" claim.

**A 4 means: treat the 18-pitfall catalogue as a genuinely authoritative checklist, treat the clustering experiments as solid quantified evidence, and treat "widespread across the literature" as established for methodological conference papers and plausible but unproven beyond them.**

## 4. The Editor's Concerns

Because this paper is a catalogue of criticisms, the useful thing is not to list its flaws at length but to do what it invites: **use it, and report what using it revealed.** That is the first and longest concern below, and it is about this reading list rather than about the paper.

**First: I audited this list's 498 techniques against the 18 pitfalls. Roughly ten map well, four map partially, and four are genuine gaps.**

**Where this list converges with the consensus — and the convergence is sometimes exact.** Pitfall **P3.1, non-independence within the test set**, is this list's techniques 483 and 495, derived independently twice: once from an entry whose authors used a case-cluster bootstrap on seven readers reading 200 slides, and again two days ago from an advertising study, where the published interval's width revealed that a quarter of a million model calls carried roughly 396 units of information. **The paper's experiment puts a number on the same thing: hierarchical intervals 2.1 to 13.3 times wider than naïve ones.** Two days ago I computed that one paper's interval was **7.2 times** wider than naïve; the paper's top-5 accuracy case is **7.2 times**. The coincidence of digits is luck, but the order of magnitude is not, and seeing an independent group measure in real benchmark data what this list inferred from a published interval is the strongest external validation the technique set has had.

Pitfall **P3.3, lack of contextualisation of performance values** — results reported "without comparison to human performance, inter-rater agreement, or a meaningful performance threshold" — is this list's technique **476** (a study with no comparator reports a number where the decision needs a difference) and **487** (compute what you would score by guessing the commonest answer). Pitfall **P3.4, lack of uncertainty analyses**, is the whole 473/482/496 family. **P2.7, intrinsic limitations of individual metrics**, with accuracy in imbalanced data as the stated example, is **487** again. **P1.5, unreliable or inconsistent annotation**, is the reference-standard thread running through three recent entries — and the screening's finding that **98% of papers did not report inter-rater variability** is precisely the criticism made of an entry three days ago, where eleven attendings supplied reference scores with no duplicate rating.

**And the four gaps, which are the point of the exercise.**

**P1.3, spurious correlations and shortcut learning** — a model "achieving seemingly good performance by associating certain surgical outcomes with specific recording conditions, such as particular camera types used at different hospitals, or inferring the presence of instruments from irrelevant features such as glove colour." **This list has no technique for this at all.** In 112 entries it has never once asked whether a model might be reading a confound rather than the thing it claims to read. That is a serious omission, because it applies to every imaging-AI paper the list has decoded, and because it is invisible to every check the list does run: a shortcut-learning model has good discrimination, good calibration, honest intervals and a clean confusion matrix. **It fails only when the shortcut disappears, which is to say on deployment.**

**P1.6, poor data splitting and leakage** — especially "when data from the same patient is included in both training and test sets," which "allows the model to leverage patient-specific characteristics, leading to overly optimistic performance estimates." **This list has no standing check for leakage either.** One entry recorded that training-set contamination "could neither be confirmed nor ruled out," but as a disclosure to credit, not as a question to ask of every paper. **It should be asked of every paper**, and the paper adds a modern wrinkle worth recording: leakage "is currently becoming even more severe with the emergence of generalist models trained on unknown cohorts, where the lack of transparency in the data composition makes proper separation especially challenging." For a foundation model, nobody can prove the test set was not in the training data.

**P2.2, lack of metrics assessing temporal aspects**, and **P2.6, non-suitability of hyperparameters imported from other domains**, are the other two gaps. Both are more domain-specific — this list has decoded no video or streaming work — but P2.6 generalises: a threshold that is sensible in general computer vision may be wrong for a clinical task, and nobody checks.

**Partial coverage, worth recording as partial rather than claiming:** P1.1 (non-representative data) is covered for population mismatch and enrichment but **not** for the paper's "operator-related heterogeneity" — multiple surgeons of different experience contributing to one procedure. P1.4 (incomplete annotation causing underestimated sensitivity), P2.5 (the same metric computed differently), and P3.2 (unstratified aggregation hiding failures in rare but critical segments) are noticed case by case in this list without having become standing checks.

**Second, about the paper: the strongest claim in the abstract is the one with the least room to be wrong, and the weakest is the one most likely to be quoted.**

"Experiments on surgical video datasets show that ignoring temporal and hierarchical data structures can understate uncertainty, obscure critical failure modes and alter algorithm rankings" is well supported — the numbers are in the paper and they are large.

"A systematic review of surgical AI papers reveals that these pitfalls are widespread" is the one to read carefully, for the reasons in section 3. **One conference, one year, 46 papers.**

**Third: the industry authorship is extensive and the conflict runs in an unusual direction.**

Employees of Google DeepMind, NVIDIA, Intuitive, Medtronic, Verb Surgical, KARL STORZ, EnAcuity and Scialytics are among the authors. **The usual worry — that industry authors soften criticism of their products — does not obviously apply**, because the paper's conclusion is that the field's validation is inadequate, which is not a commercially convenient message for anyone selling surgical AI.

**But there is a subtler version worth naming.** A consensus on *how to validate* sets the bar that future products must clear, and a bar is an asset to whoever can already clear it. Recommendations requiring large multi-institutional datasets, hierarchical statistical analysis and extensive external validation are easier for well-resourced manufacturers than for academic groups or entrants. **I am not alleging that happened** — the recommendations look like what the evidence supports, and the pitfalls are real. It is simply the question a reader should hold when a standards document is co-authored by the parties it will regulate, and it is the reason I checked whether any recommendation looked arbitrary rather than evidence-driven. None did.

**Fourth: the field is not improving, and one measure went sharply backwards.**

The 2025 re-screen found "no systematic trend towards improved validation practices" — two years on from a 2023 baseline, in the same venue. And **the proportion of papers where it was unclear whether an untouched test set existed rose from 37% to 74%**, which is a doubling of the most basic form of methodological opacity. The authors report it without emphasis. **It deserves emphasis**: the one unambiguously worsening number is the one about whether anyone can tell if the results were measured on data the model had never seen.

## 5. Statistics Spotlight

Two ideas, and the first is the quantified version of something this reading list arrived at independently.

### A. Frames in a video are not separate patients — and the hierarchical bootstrap puts a number on the difference

This is the paper's central experimental finding and the clearest demonstration of it I have seen.

**The problem.** A surgical video might be 50,000 frames. Run your algorithm on all of them and you have 50,000 measurements — but they come from **one patient, one surgeon, one hospital, one camera.** Consecutive frames are nearly identical. Treating them as 50,000 independent observations is like interviewing one person 50,000 times and reporting a survey of 50,000 people.

**The fix is the bootstrap, in its hierarchical form.** A bootstrap estimates uncertainty by simulation rather than formula: build many fake datasets by drawing from your real one with replacement, recompute your statistic each time, and the spread of those values is your uncertainty. **The naïve version draws individual frames. The hierarchical version draws whole videos, keeping all their frames together** — which respects the fact that frames travel in bundles.

**What it cost in this paper's data:**

- Instrument segmentation: intervals **2.3× wider** for Dice, **2.1× wider** for normalised surface Dice.
- Action-triplet recognition: **13.3× wider** for mean average precision, **10.9× wider** for weighted mAP, **7.2× wider** for top-5 accuracy.

**A thirteenfold widening is not a technicality.** It is the difference between "we have measured this precisely" and "we barely know."

**And the consequence that should end the argument.** On the RobustMIS benchmark's top six algorithms — 2,231 frames from 10 videos — the algorithm with the best average Dice score **could not be shown to beat several competitors** once the intervals on the pairwise differences were computed hierarchically: **the intervals included zero.** The leaderboard order was an artefact of pretending frames were patients.

**The everyday version.** You want to know which of six coffee shops makes the best espresso, so you buy 400 cups from each. You have 2,400 ratings — but if all 400 came from the same barista on the same morning with the same beans, you have learned a great deal about **one morning** at each shop, and almost nothing about the shops. **Your real sample size is six mornings.**

**Watch out for:** any study with repeated measurement inside a unit — frames in a video, pixels in an image, visits by a patient, pupils in a school, calls to a model — that reports a confidence interval without saying how dependence was handled. **The screening found only 5% of relevant papers did.** And note the direction is always the same: ignoring clustering makes intervals **too narrow** and results look **more certain** than they are, never less. This connects to the finding two days ago that a published interval seven times wider than naïve was evidence the authors had handled clustering correctly — **the same arithmetic, run forwards to check a paper or backwards to diagnose one.**

### B. A Delphi measures expert agreement, not truth — so read the participation rates

The 18 pitfalls carry authority because 92 experts agreed on them. It is worth understanding exactly what that does and does not establish.

**What a Delphi is.** Experts answer a questionnaire alone; responses are anonymised and fed back; they answer again, seeing where the group stands. Repeating this several times lets views converge without the senior person in the room setting the answer. It is a good method for questions where no experiment is possible — such as "what are the recurring ways this field validates badly?"

**What it produces is a measurement of consensus.** Eighteen pitfalls agreed by 92 experts means these are the things that experienced people, thinking carefully and independently, converged on. **It does not mean these are the 18 most damaging pitfalls**, and it cannot surface a problem the panel collectively does not know about. A Delphi's blind spots are the field's blind spots. **The authors took this seriously, complementing the panel with a literature review and agentic internet search "to reduce blind spots"** — which is the right mitigation and is worth copying.

**Now the number to look for, and the reason this paper gets credit.** Delphi panels shrink. People drop out between rounds, and the ones who stay are not a random sample — they tend to be the more engaged and the more invested, which can turn apparent convergence into **consensus by attrition**: the disagreers leave, and the agreement figure rises without anyone changing their mind.

**So the first thing to ask of any Delphi is what proportion responded in each round.** Most papers do not say. **This one does: 64%, 70%, 48%, 53%, 46%, 60%.**

Read those honestly. **Two rounds fell below half.** Round 5, at 46%, is one of the rounds where the 80%-agreement filter was applied to the best practices. So "agreement above 80%" in that round means above 80% **of the 46% who answered** — which could be as few as about 34 of the 92. That is not a reason to dismiss the catalogue, and the final round recovered to 60%. **It is a reason to read "92 experts" as the size of the panel rather than the size of any particular agreement**, and the authors say so themselves: "Participation varied across Delphi rounds, raising the potential for biases in the weighting."

**The everyday version.** A committee of 92 votes six times on a long agenda. By the fifth meeting fewer than half are turning up. A motion passing with "over 80% support" at that meeting had the support of maybe a third of the committee — unanimity among those still in the room. **The headline number is the membership; the meaningful number is the quorum.**

**Watch out for:** consensus statements, guidelines and Delphi panels quoting only the total number of experts and the final agreement threshold. **Ask for per-round participation**, and treat a paper that publishes it as more trustworthy than one that does not — which is the position this paper earns.

## 6. Jargon Translator

**Surgical data science (SDS)** — the field combining surgery, data science and AI, formally named in 2017.

**Validation** — testing how well an algorithm performs before trusting it. The subject of this paper, and distinct from *verification* (does it do what the spec says) and *clinical trials* (does it help patients).

**Delphi process** — structured consensus-building through repeated anonymous questionnaires with feedback between rounds. See section 5B.

**Shortcut learning / spurious correlation** — when a model gets the right answer for the wrong reason, by latching onto something incidentally associated with the answer, such as which hospital's camera recorded the video. **One of the four gaps in this list's own technique set.**

**Data leakage** — when information from the test set reaches the model during training, most commonly by putting the same patient in both. Makes performance look better than it is.

**Hierarchical / clustered data** — data nested inside larger units: frames in videos in patients in hospitals. Measurements within a unit are not independent.

**Hierarchical bootstrap** — estimating uncertainty by resampling whole units rather than individual measurements. Produced intervals **2.1 to 13.3 times wider** here.

**Dice similarity coefficient (DSC)** — a 0-to-1 measure of overlap between a predicted region and the true one. Standard in image segmentation.

**Temporal grounding** — locating when something happens in a video. Scored as correct if within a time tolerance of the truth — which, as the paper shows, hides whether you missed by seconds or minutes.

**MICCAI** — Medical Image Computing and Computer Assisted Intervention, the leading conference in the field and the source of the screened papers.

**Untouched test set** — data held back and used exactly once, at the end. Using it to pick a model, tune anything, or run ablations destroys its purpose. **Unclear in 74% of the 2025 papers.**

## 7. What You Can (and Can't) Say

**You can say:** a consortium of 92 experts across 99 institutions, over six Delphi rounds, produced a consensus catalogue of 18 validation pitfalls in surgical AI, grouped into data, metric selection, and aggregation and reporting.

**You can say:** when video frames from the same patient are correctly treated as non-independent, confidence intervals on real benchmark data widen by factors of **2.1 to 13.3** — and in one benchmark the top-ranked algorithm's lead over several competitors disappears.

**You can say:** among 46 surgical AI papers at MICCAI 2023, **one** reported confidence intervals, **98%** omitted inter-rater variability, **5%** of those with hierarchical data accounted for it, and **one** contained enough detail to be reproduced.

**You can say** that a re-screen two years later found no systematic improvement, and that unclear reporting of an untouched test set **doubled, from 37% to 74%**.

**You cannot say** these pitfalls are proven widespread across "the surgical AI literature." The evidence is **one conference, two years, 46 and 89 papers**, which excludes the clinical journals where translational work also appears.

**You cannot say** all 18 pitfalls are experimentally demonstrated. **The experiments address only the aggregation-and-reporting category**, by the authors' explicit choice; the other 13 rest on consensus and citation.

**You cannot say** the 80% agreement threshold means 80% of 92 experts. **Participation fell to 46% and 48% in two rounds**, which the authors disclose.

**You cannot say** the catalogue is complete. A Delphi cannot surface what its panel does not collectively know, which the authors mitigated with a literature review and search tools but could not eliminate.

**You cannot assume** this is the version of record. **I read the arXiv preprint (v4, October 2026), not the journal article published in December**, and they may differ.

## 8. Bottom Line for Your Life

**If you are a patient, this paper is about why the AI you have heard about is not in your operating theatre.** Its answer is unglamorous: much of the research is tested in ways that cannot tell you whether it works. **Six FDA approvals in surgery against more than a thousand across medicine** is the shape of that problem. This is not a reason for alarm about surgical AI; it is the reason there is so little of it to be alarmed about.

**If you read research of any kind, two numbers from this paper are worth carrying.** **One** paper in 46 reported confidence intervals, and **one** contained enough detail to be reproduced. Those are from the leading conference in the field. The usual assumption — that published means checked — is doing more work than it can bear, and the fix is not cynicism but the habit of asking what was actually measured and how certain anyone really is.

**The habit worth stealing, and this paper proves it with numbers:** when a study reports a very large number of measurements, **ask how many independent things were measured.** Fifty thousand frames from one operation is one operation. The paper shows that getting this right widens the honest uncertainty by a factor of **2 to 13** — and in one case flips which algorithm appears to be best. **Ignoring it always makes results look more certain than they are, never less.**

**And a note on how I used this paper, because it applies to anyone who keeps a mental checklist.** I checked this list's 498 accumulated techniques against the experts' 18 pitfalls and **found four things I had never thought to look for** — most importantly whether a model might be succeeding for an irrelevant reason, and whether the same patient appeared in both the training and the test data. Both are invisible to every other check: a model with a hidden shortcut has good accuracy, good calibration and honest error bars, right up until the shortcut vanishes. **A checklist built from experience is always shaped by what you happen to have seen. Testing it against someone else's is the only way to find the shape of your own blind spot**, and it is worth doing deliberately rather than waiting to be caught out.

*This is education, not medical advice.*

## Appendix: the convergence audit in full, access, landmark screen, and status on 2026-12-21

**The audit result, recorded precisely so a future run can act on it.** Of the 18 consensus pitfalls, **approximately ten map onto existing techniques** (P1.2 to 423 and the external-validation thread; P1.5 to the reference-standard thread of entries 108–110; P2.1 to 476 and 486; P2.3 to the annotation-uncertainty thread; P2.7 to 487; P3.1 to **483 and 495**; P3.3 to **476 and 487**; P3.4 to the 473/482/496 family; P3.5 to the reporting-candour thread and 498). **Four map only partially** and are recorded as partial rather than claimed: P1.1 lacks the operator-heterogeneity case; P1.4 (incomplete annotation underestimating sensitivity); P2.5 (the same metric computed differently); P3.2 (unstratified aggregation hiding rare-but-critical failures). **Four are genuine gaps and become new techniques 499–502: P1.3 shortcut learning and spurious correlations; P1.6 data splitting and patient-level leakage; P2.2 temporal metrics; P2.6 hyperparameters imported from other domains.** The two that matter most for this list's actual diet are **shortcut learning** and **leakage**, both of which apply to every diagnostic-AI paper decoded here and neither of which this list has ever asked about.

**The convergence on clustering is the most satisfying result.** This list arrived at the non-independence problem twice independently — from an entry whose authors used a case-cluster bootstrap, and from an advertising study where the interval's width revealed the effective sample size — and derived a **7.2×** discrepancy two days ago. **This paper measures 2.1× to 13.3× in real benchmark data, with 7.2× for one of its five metrics.** An independent 92-expert consensus ranking the same problem as a top-category pitfall, and measuring the same magnitude, is the strongest external validation the technique set has received.

**Access.** The journal version is closed (`pmc_id` null, `is_open_access` false, "© 2026. The Author(s)."). **A preprint with an exact title match was found on arXiv at 2511.03769 and read in full (v4, 14 October 2026).** This vindicates the preprint-check step added to the restock protocol yesterday: without it, this would have been an abstract-only decode of a paper whose entire value is in its catalogue. **Recorded for future runs: the arXiv/bioRxiv/medRxiv title lookup is cheap, and for methods papers from computer-science-adjacent groups it should be the FIRST route tried, not the last.** The caveat that the preprint may differ from the version of record is stated in the summary header rather than buried.

**Verification performed.** The 18 pitfalls were read individually from Supplementary Note 1 rather than taken from the abstract's three-category summary. The Delphi participation rates, the 80% threshold, the MICCAI 2023 screening totals (730 → 51 → 46), the 2025 re-screen (n = 89, single rater) and all five interval-widening factors were read from the preprint's own text. **The arithmetic claim in section 5B — that 80% agreement in a 46%-participation round could represent roughly 34 of 92 experts — is derived here and is not stated in the paper.**

**Landmark check, 2026-12-14 → 12-21 — nine high-impact records, ALL previously assessed, nothing new and NOTHING SHELVED.** This is the first week in some time with no additions, which is the intended consequence of the standing instruction to prefer declining good papers over letting shelved ones age.

**Shelf status: FIVE after today's tick — down from six, as intended.** Order: **(AJ)** the prospectively validated atrial-fibrillation prediction models, which **goes next**; then **(AL)** the qualitative-research review that used LLMs to screen itself, **(AH)** the carotid model where logistic regression won, **(AD)** the LLM exercise-prescription review, and **(AA)** RaDaR. **No restock until it reaches two.**

**Watch items.** PM Heart (protocol PMID 42893738), quarterly. NCT04832594 (ScreenTrustMRI, entry 94). NCT06281769 (PCAVISION, entry 103). NCT06805162 (I-ReductAI, entry 105 — prespecification UNRESOLVED). NCT04405557 (PREDICT, entry 107). PMID 43147260 (entry 108). PMID 43156274 (entry 109). PMID 43177711 (entry 110). ChiCTR2400086869 (entry 111). PMID 43212040 (entry 112 — whether a replication on current models or any per-model breakdown appears). **PMID 43199534 (entry 113), NEW TODAY — compare the JOURNAL version against the arXiv v4 preprint read here if an open copy ever appears, since this decode rests on the preprint; and watch for a MICCAI 2027 re-screen, the authors having established a two-point trend with no improvement.** **PMID 43180403** — the *Nature Medicine* GPT-4 RCT Author Correction. **PMID 43126993** (ORacle, entry 96) — next check 2027-03-17.

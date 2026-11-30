# A gait foundation model for prediction of multisystem health phenotypes from 3D skeletal motion

**Entry 93 — decoded 2026-11-30**

Gabet A, Kohn S, Lutsker G, Gelman S, Godneva A, Sasson G, Zulti A, Krongauz D, Shaulitch R, Rotem A, Doron O, Brodsky Y, Weinberger A, Segal E.
"A gait foundation model for prediction of multisystem health phenotypes from 3D skeletal motion."
*Nature Medicine* 2026 Nov;32(11):4256–4267. Electronically published 2026-11-06.

Weizmann Institute of Science (Departments of Computer Science and Applied Mathematics, and of Molecular Cell Biology); Newton VR LTD, Tel Aviv-Yafo; BioPilot AI, Newton, MA; Mohamed bin Zayed University of Artificial Intelligence, Abu Dhabi.

**Verified source links**

- DOI: https://doi.org/10.1038/s41591-026-04724-9
- PubMed: https://pubmed.ncbi.nlm.nih.gov/42995231/
- Full text: **none available.** No PubMed Central copy exists.

## ⚠ THIS ANALYSIS IS BASED ON THE ABSTRACT ONLY

**Read this before anything else.** I could not obtain the full text, and the grade and every concern below are provisional on that.

What I tried, over 22 consecutive days of checking: PubMed Central (no PMC identifier exists for this PMID, re-confirmed today, day 22); the DOI resolver; the publisher's article page at nature.com; and a third-party full-text index. All publisher and resolver hosts are DNS-blocked in this environment, and the third-party full-text service requires a paid plan this session does not have.

**Today the wait was finally settled, and the answer is that it will not resolve.** The article record carries the line *"© 2026. The Author(s), under exclusive licence to Springer Nature America, Inc."* — this paper is **not open access**. That is why no PMC copy has appeared in 22 days, and why one is unlikely ever to appear. I have therefore stopped checking, and this entry is final as an abstract-only reading rather than provisional pending a full text.

**What this means for what follows.** Everything in sections 4 and 5 is phrased as a *question for the methods*, not as an established failing. A paper in *Nature Medicine* from this group will very likely have addressed several of them — multiple-comparison correction above all — in text I cannot see. Where I say "not reported," I mean **not reported in the abstract**, which is a statement about my access and not about the paper. I flag each place where the full text would probably settle the matter. Nothing below is reproduced that I did not read.

Based on the article record retrieved from PubMed. The abstract, author list, affiliations, journal, volume, issue, pages, MeSH terms and publication dates were read from the live PubMed/NLM record and independently corroborated against a second bibliographic index, which returned the same abstract text verbatim.

---

## 1. The Gist

How you walk is informative. Clinicians have known for a century that a shuffling step, a shortened stride or a slow turn can signal Parkinson's disease, a stroke, arthritis or general frailty. But gait has always been treated as a *symptom of a particular illness* — you look at someone's walk to confirm the thing you already suspect.

This team asked a much larger question: is how you move a readout of your **whole body's** condition, the way blood pressure or pulse is? Not a sign of one disease, but a general-purpose vital sign.

They recorded 3,328 adults with a single depth camera — one off-the-shelf device, no markers stuck to the skin, no laboratory — while each person performed 5 motor tasks. The camera reconstructs a moving three-dimensional skeleton. Then, instead of reducing that skeleton to the handful of numbers gait researchers traditionally use (cadence, stride length, walking speed), they trained a model to compress the whole pattern of movement into what the paper calls **learned embeddings**: lists of numbers describing how all the joints move together over time. Think of the difference between describing a piece of music as "120 beats per minute, key of C" and keeping the actual recording.

The participants were "deeply phenotyped," meaning each had been measured in enormous detail — body composition scans, sleep tracking, blood work, grip strength, diagnoses, medications. That gave **3,210 health measurements** to try to predict.

The results, as stated: the learned embeddings beat the traditional engineered features at predicting age (correlation 0.69), body mass index (0.91) and visceral fat area (0.83). Across the full sweep, the embeddings **"significantly predicted 1,887 of 3,210 tested phenotypes"** — 58.8% of everything they tried. Compared against a baseline that already knew each person's age, BMI, visceral fat and height, gait embeddings improved prediction in all 18 body systems in men and 17 of 18 in women. And when they blanked out parts of the body, leg movement carried the metabolic and frailty predictions while torso movement carried sleep and lifestyle.

Two things to hold onto, and the first is a correction to my own expectation.

**I came to this paper expecting its headline to be a multiplicity disaster, and the arithmetic says it is not.** Calling 58.8% of 3,210 tests significant sounds like a statistical free-for-all. But if gait predicted *nothing at all*, pure chance at the usual 5% threshold would hand you about **160** significant results. They report **1,887** — nearly **twelve times** that. Even in the worst case, assuming no correction was applied whatsoever, only about **8.5%** of the declared findings would be expected flukes. The aggregate claim that gait carries broad, multisystem information survives easily. I was wrong to pre-judge it.

**The real problem is quieter, and it is hiding inside the word "significantly."** With 3,328 people, a correlation of just **0.034** clears the p < 0.05 bar. That is a correlation explaining **one-tenth of one percent** of the variation in a measurement — utterly undetectable in any individual. So "significantly predicted 1,887 of 3,210 phenotypes" is entirely compatible with most of those 1,887 being correlations near 0.05, which would be statistically real and clinically worthless. The abstract showcases three results at 0.69, 0.91 and 0.83 — between 20 and 27 times the significance threshold — and then tells you nothing about where the remaining 1,884 sit. That gap between "how many were significant" and "how big were they" is the whole interpretive question, and the abstract does not close it.

And a third thing, which may be the most important: **a depth camera sees your body shape, not just your motion.** The two strongest results are BMI (0.91) and visceral fat (0.83) — which are, fundamentally, measurements of body size and habitus. A reconstructed skeleton encodes limb lengths and proportions. So the showcase numbers are as consistent with the model having learned to be a very good tape measure as with it having learned anything about *how a person moves*. That is a checkable question, and I return to it below.

## 2. Study Snapshot

**What kind of study:** a cross-sectional modelling study on a deeply phenotyped adult cohort. Not a trial, not a longitudinal follow-up — everything is measured at roughly one time and correlated. **This matters:** the paper's framing ("vital sign," "biosignal," "prediction") is predictive language applied to what the abstract describes as concurrent measurement. Nothing in the abstract indicates that gait recorded today was used to forecast a health state arriving later.

**Who:** 3,328 "deeply phenotyped adults." The abstract does not give the cohort's name, country, age range, sex split, or recruitment method. MeSH indexing confirms Adult and Middle Aged, and both Male and Female. The sex split is not reported in the abstract, which matters for reading the 18-versus-17 claim.

**What was recorded:** three-dimensional skeletal motion from **a single depth camera** during **5 motor tasks**. The five tasks are not named in the abstract. This is worth noticing: "gait" in the title implies walking, but five motor tasks captured on a depth camera could include standing, sit-to-stand, turning or balance work. If so, the paper is about motor function broadly, and "gait" is doing some rhetorical work.

**What was predicted:** 3,210 health phenotypes spanning **18 body systems**, plus clinical diagnoses and medication use. Named examples in the abstract: grip strength, sleep quality, age, body mass index, visceral adipose tissue area.

**The model:** a "foundation model" producing learned embeddings of joint motion over time. Architecture, embedding dimension, training objective, and whether pretraining was self-supervised are all absent from the abstract.

**The two comparators, and credit where it is due.** The paper runs not one but two baselines, which is more than most:

- **Engineered gait features** — the traditional measurements such as cadence and stride length. This is a genuine like-for-like comparator, and testing against the established method rather than against nothing is the practice this reading list has had to ask for repeatedly.
- **A clinical covariate model** using age, BMI, visceral adipose tissue and height alone. This is a real "what does a clinician already know" baseline — exactly the thing yesterday's paper (entry 92) never fitted.

**Headline results, as reported:**

- Learned embeddings beat engineered features for age (Pearson r = 0.69), BMI (r = 0.91), visceral adipose tissue area (r = 0.83)
- Embeddings "significantly predicted" 1,887 of 3,210 tested phenotypes
- Over the covariate baseline: improvement in 18 of 18 systems in males, 17 of 18 in females
- Also improved prediction of clinical diagnoses and medication use
- Anatomical ablation: leg dynamics dominated metabolic and frailty predictions; torso dynamics encoded sleep and lifestyle phenotypes

**Code availability — a genuine positive, found outside the abstract.** A public source-code deposit exists under the title *"AdamGabet/GaitPredict: Foundation Model for Gait source code,"* indexed on Zenodo and explicitly describing itself as the code for this manuscript. I found this record in a bibliographic index; **I could not fetch the deposit itself, so I do not assert what it contains and do not give a URL I have not verified.** But a named, citable code deposit by the first author is real evidence of reproducibility practice, and it is more than most papers in this list offer.

**Industry involvement, stated plainly in the affiliations:** three co-authors are affiliated with **Newton VR LTD** (Tel Aviv-Yafo) and one of those also with **BioPilot AI** (Newton, Massachusetts). The depth-camera capture system is plausibly a commercial product. **The abstract carries no competing-interest statement** — *Nature Medicine* requires one, so it exists in the full text and I simply cannot see it. Recorded as **not retrievable**, not as absent.

**Funding:** not retrievable from the abstract. **Ethics approval:** not retrievable. **Registration:** not applicable to this design, and none mentioned. **Reporting guideline:** none named in the abstract.

## 3. How Strong Is This Evidence? (Grade 3 out of 5 — provisional, abstract-only)

**What this grade means and does not mean.** A 3 here is not the same as a 3 awarded after reading a full paper. It reflects a study with an ambitious and genuinely novel central idea, two real comparators, an interpretable ablation, shared code, and a headline that survives the obvious statistical objection — assessed through a window that shows me roughly 300 words of a 12-page paper. Several of my concerns are the kind a *Nature Medicine* methods section would very likely dispatch in a sentence. **If the full text becomes available, this entry should be re-graded, and it could move up.**

**What is genuinely strong, on the evidence I can see:**

**The central idea is new and the framing is the right one.** Treating gait as a systemic biomarker rather than a disease-specific sign is a real conceptual move, and testing it across 18 systems rather than cherry-picking one is the honest way to test it. Most papers would have found the single best system and written that up.

**The aggregate finding is robust to the objection I expected to sink it.** 1,887 significant of 3,210 is 11.8 times what a complete null would produce. Even assuming no correction at all, roughly 8.5% of the declared findings would be chance. You cannot explain this result away as multiple testing, and I had expected to be able to.

**Two comparators, including a clinical one.** Beating engineered features shows the embeddings add something over the established method. Beating age, BMI, visceral fat and height shows they add something over what a clinician measures in a minute. Running both is better practice than this reading list usually encounters, and the second one is precisely what yesterday's entry lacked.

**The ablation produces an interpretable, falsifiable, and anatomically sensible result.** Leg dynamics carrying metabolic and frailty signal, torso dynamics carrying sleep and lifestyle, is the kind of finding that could have come out backwards and didn't. It is also a real constraint on the "it's just a tape measure" worry — a pure body-size encoder has no obvious reason to split that way by body region.

**A public code deposit exists**, named for this manuscript and citable.

**What holds the grade down:**

**"Significantly predicted" does the heaviest lifting in the abstract and is the weakest word in it.** At n = 3,328 the significance threshold is r = 0.034, or 0.116% of variance explained. The three showcased correlations are 20 to 27 times that. The distribution of the other 1,884 is not given, and without it the headline count cannot be converted into a claim about usefulness. This is the shelf's longest-standing lesson — significant is not useful — operating at a scale of 1,887 findings at once.

**The two best results are the two most confoundable with body shape.** BMI at r = 0.91 and visceral fat at r = 0.83 are measures of body habitus, and a depth camera reconstructing a skeleton sees habitus directly. The missing control is simple and almost certainly cheap to run: do the embeddings predict BMI as well from a single static frame as from the full motion sequence?

**The baseline contains three of the four things the model predicts best.** The covariate baseline is age, BMI, visceral fat and height; the embeddings predict age at 0.69, BMI at 0.91 and visceral fat at 0.83. So the model substantially *reconstructs its own baseline*. That does not invalidate the incremental finding, but it makes the increment hard to interpret: improvement over a BMI the model can itself estimate at 83% of variance may be new biology, or may be the model using a better-measured version of BMI than the scale provides.

**No external cohort is mentioned.** One cohort, one country, one camera model, one capture protocol. For an ordinary prediction paper that is a normal limitation. For something called a **foundation model** — a term whose entire content is that representations transfer to new settings and tasks — the absence of any second population or second device from the abstract is the gap that matters most.

**The sex asymmetry is one system out of eighteen, reported in a way that invites more.** "All 18 in males and 17 of 18 in females" differs by a single system, with no test comparing the sexes and no sex split given. This is a difference in significance presented where a reader will hear a significant difference.

**Design-level: this is concurrent correlation described in predictive language.** "Prediction," "biosignal" and "vital sign" are forward-looking words. A cross-sectional design supports "gait covaries with" far more comfortably than "gait predicts."

**What I cannot assess at all, and would need to grade properly:** the multiple-comparison procedure; the distribution of effect sizes among the 1,887; whether train/test splits were at person level; whether the 3,210 phenotypes are statistically independent or a hierarchy of related traits; whether any held-out set existed; calibration; the five tasks; the cohort's composition; funding; and competing interests. That is a great deal, and it is why the grade is provisional.

## 4. The Editor's Concerns

Every item here is a **question for the methods**, not a demonstrated flaw. I have not read the methods.

**Concern 1: give the reader the distribution of effect sizes, not just the count of significant ones.**

This is the one change that would most improve the paper, and it costs a single figure.

"Embeddings significantly predicted 1,887 of 3,210 tested phenotypes" tells me how many tests cleared a threshold. It tells me nothing about whether clearing that threshold means anything. At n = 3,328 the threshold is |r| = 0.034, which is 0.116% of variance. Your three showcased results sit at 0.69, 0.91 and 0.83 — 20.3×, 26.8× and 24.4× the threshold respectively. Where are the other 1,884?

Please report a histogram of the 1,887 correlations, and three counts: how many exceed r = 0.1 (1% of variance), r = 0.3 (9%), and r = 0.5 (25%). If 1,400 of the 1,887 fall below r = 0.1, that is still a genuinely interesting result about the breadth of weak multisystem signal — but it is a very different paper from the one a reader currently constructs from the abstract, and you should be the one to say which it is.

I will note for balance that your headline is far more robust than it first appears, and I came to it expecting otherwise. 1,887 is 11.8 times the 160 that a complete null would yield, and even with no correction at all only about 8.5% of your declared findings would be chance. The aggregate claim is safe. It is the *reading* of that aggregate as a set of usable individual predictions that needs the distribution.

**Concern 2: state the multiple-comparison procedure in the abstract.**

Related but separate: with 3,210 tests, the correction method is not a methodological footnote, it is part of the result. "Significantly" in an abstract reporting 3,210 tests should carry its procedure — Benjamini-Hochberg at some q, Bonferroni, a permutation null, or none.

At FDR q = 0.05 you would expect at most 94 of the 1,887 to be false; at q = 0.01, at most 19. Those are reassuring numbers and you should claim them if you are entitled to them. As written, a reader must assume the worst case and work out the 8.5% themselves.

And a point that survives whichever procedure you used: **aggregate validity is not individual validity.** If roughly 160 of 1,887 findings are flukes and nobody can tell which, then any *one* phenotype a reader cares about carries roughly a 1-in-12 chance of being noise. Your paper will be cited one phenotype at a time — "gait predicts sleep quality," "gait predicts grip strength" — and each of those citations is a single-finding claim drawing on a family-wise guarantee. A sentence distinguishing the two would prevent a great deal of downstream over-reading.

**Concern 3: run the static-frame control. This is the concern I would press hardest.**

Your strongest results are BMI (r = 0.91) and visceral adipose tissue area (r = 0.83). Both are measurements of body size and composition. Your sensor is a depth camera, and your representation is a reconstructed three-dimensional skeleton — which necessarily encodes limb lengths, segment proportions, body breadth and posture.

So there is an alternative explanation for your two headline numbers that has nothing to do with movement: the model has learned to measure the body. Predicting BMI at 83% of variance from a depth image of a person is impressive engineering, but it is anthropometry, not gait.

The control is cheap and decisive. **Recompute the BMI and visceral-fat predictions from a single static frame, or from a temporally shuffled sequence, and report them beside the full-motion numbers.** If a static frame reaches r = 0.88 where motion reaches 0.91, your headline is largely a tape measure and the interesting findings are elsewhere in the 18 systems. If a static frame reaches r = 0.55, you have shown that *dynamics* carry body composition, which is a much stronger and more surprising claim than the one you currently make.

I should say that your ablation analysis argues partly in your favour here, and I want to give it full weight. A pure body-size encoder has no obvious reason to put metabolic signal in the legs and sleep signal in the torso. That regional specialisation is real evidence that something beyond habitus is being captured. But it does not separate static shape from motion, because leg *shape* and torso *shape* differ too.

**Concern 4: the baseline reconstructs itself.**

Your covariate baseline is age, BMI, visceral adipose tissue and height. Your embeddings predict age at r = 0.69, BMI at r = 0.91 and visceral fat at r = 0.83 — so the embeddings contain most of three of the four baseline variables, and a skeleton trivially contains the fourth.

This makes the incremental-value claim ambiguous in an interesting way. When gait embeddings beat (age, BMI, VAT, height) at predicting, say, sleep quality, two readings fit equally well: gait carries information those four variables do not; or gait carries a *more accurate rendering* of those same four variables than the clinical measurements do. A bioimpedance BMI and a camera-derived body habitus are not the same measurement, and the latter may simply be less noisy.

The clean test is a baseline built from the **model's own estimates** of age, BMI, VAT and height, rather than from the measured values. If embeddings still improve on that, the increment is genuinely new information. If the improvement largely vanishes, you have found that gait is an excellent anthropometer — still a result, but a different one.

**Concern 5: "foundation model" is a transfer claim, and the abstract shows no transfer.**

The term carries a specific promise: representations learned once that carry to new populations, new devices and new tasks. What the abstract establishes is that embeddings learned on 3,328 adults predict phenotypes *in those same 3,328 adults*, across one camera and one protocol.

That is a strong within-cohort result. It is not yet a foundation model in the sense the name claims. The ladder a reader needs: within-cohort held-out individuals; a second cohort from the same protocol; a different camera or capture system; a different population with different age and disease mix; and a task the model was not built for. If the full text climbs some of those rungs, the abstract badly undersells it. If it climbs none, the title is ahead of the evidence.

Depth-camera skeletal reconstruction is also known to be sensitive to capture geometry, lighting, clothing and occlusion. A representation that encodes body proportions is exactly the kind that can shift when the device or room changes.

**Concern 6: 18 of 18 versus 17 of 18 is one system.**

You report improvement in all 18 systems in males and 17 of 18 in females. The difference is a single system out of eighteen. No test comparing males and females is reported, and the sex split of the 3,328 is not given.

A reader will take this as evidence that gait is more informative in men. It is not evidence of that. If the cohort is sex-imbalanced, the smaller group has less power, and one system falling below threshold is exactly what noise looks like. **Please either report a formal test of the sex difference with a confidence interval on the gap, or present the result as "17 or 18 of 18 systems in both sexes" and decline the comparison.** Name the system that differed, too — if it is the reproductive system, the asymmetry is biologically expected and far less interesting than it looks.

**Concern 7: "prediction" in a cross-sectional design.**

"Vital sign," "biosignal" and "prediction" are forward-looking words, and the abstract describes concurrent measurement. A blood-pressure cuff earns the name "vital sign" partly because the reading forecasts future events.

If any phenotype was measured at a later visit than the gait recording, say so prominently — it would be the most clinically important sentence in the paper. If everything is concurrent, "gait encodes" is the defensible verb, and the recommendation to integrate gait into routine assessment needs the longitudinal study named as the next step rather than implied as already done.

**Concern 8: smaller matters, mostly things the full text will answer.**

**Name the five motor tasks in the abstract.** "Gait" implies walking; five motor tasks on a depth camera may include sit-to-stand, turning or balance. If so the finding is about motor function broadly, which is a *larger* claim, not a smaller one, and the title undersells it.

**State whether the 3,210 phenotypes are independent.** A hierarchy of related traits — twenty lipid fractions, fifteen sleep metrics — means the effective number of tests is far below 3,210, which makes any correction more forgiving and the 58.8% far less surprising. This cuts in your favour and you should claim it.

**State the splits.** Were embeddings learned and phenotypes predicted on disjoint sets of *people*? With one record per participant the usual clustering trap is absent, but if the five tasks were treated as separate samples, person-level splitting becomes essential.

**Give the cohort's name and composition.** Age range, sex split, country, recruitment, and how "deeply phenotyped" was achieved. Readers need to know who these 3,328 adults are before judging where the model applies.

**Competing interests.** Three co-authors are affiliated with Newton VR LTD and one with BioPilot AI, and the capture hardware may be a commercial product. *Nature Medicine* requires a declaration, so one exists; it simply is not visible to an abstract-only reader. I record it as not retrievable rather than absent, and note that the industry affiliations are disclosed openly in the author list, which is the first thing a reader should check.

## 5. Statistics Spotlight

Three lessons, the first of which is a correction to my own expectation.

**Lesson 1: before calling a multiplicity problem, compute what chance alone would have produced.**

I came to this paper with "1,887 of 3,210 significant — 58.8% of all tests" written down as the largest multiplicity problem this reading list had faced. That was a bad prior, and the arithmetic that fixes it takes one line.

Under a **complete null** — gait carries no information about anything — how many of 3,210 tests would clear p < 0.05 by chance? The threshold is defined as a 5% false-positive rate, so:

**0.05 × 3,210 = 160.5 significant results, expected, from pure noise.**

They report 1,887. That is **11.76 times** the null expectation. You cannot produce 1,887 hits from 3,210 coin flips weighted at 5%; the probability is beyond astronomical.

Now bound the damage in the worst case. Suppose no correction was applied at all. The expected number of false positives is still only 160.5, so the fraction of the *declared* findings that are flukes is:

**160.5 / 1,887 = 8.5%**

So even under the least charitable assumption, roughly 91.5% of the 1,887 are real signal. And if Benjamini-Hochberg was used — which a *Nature Medicine* paper almost certainly did — the bound tightens to at most 5% at q = 0.05 (94 findings) or 1% at q = 0.01 (19 findings).

**The intuition, and why the percentage misleads.** A high *proportion* of significant tests is only alarming when the expected null yield is close to what you observed. If you run 3,210 tests and get 200 hits, you should be worried — that is barely above the 160 chance gives you. If you get 1,887, the multiple-testing explanation is dead. **The number to compare against is never 0; it is α times the number of tests.** 58.8% sounds like a scandal and 11.76× sounds like a finding, and they are the same two numbers.

**The watch-out, and it cuts the other way.** This is a *family-wise* guarantee, and it does not transfer to individual findings. If about 160 of 1,887 results are flukes and nobody can identify which, then any single phenotype you want to cite carries roughly a **1-in-12** chance of being noise. "This set of findings is overwhelmingly real" and "this particular finding is probably real" are different claims with different strengths, and a paper like this one will be cited almost entirely in the second form. The everyday version: a metal detector that beeps 1,887 times on a beach and finds real metal 91.5% of the time is an excellent detector — but that is no reason to be confident about the specific spot you are digging.

**Lesson 2: "significant" is a statement about sample size, not about size of effect. At n = 3,328 it costs almost nothing.**

This is the lesson the headline actually turns on, and it is the one the abstract leaves open.

For a Pearson correlation, the threshold for two-sided p < 0.05 is approximately:

**|r| > 1.96 / √(n − 2)**

With n = 3,328: 1.96 / √3,326 = 1.96 / 57.67 = **0.034**.

Square it to get variance explained: r² = 0.00116, or **0.116% of the variation**.

So in this study, **a correlation of 0.034 is "significantly predicted."** Knowing the gait embedding would tell you one part in 862 of what you wanted to know about that phenotype. It is real — it is not chance — and it is useless for any individual.

Set the three showcased results against that floor:

- age, r = 0.69 → r² = 0.476 → **47.6% of variance**, 20.3× the threshold
- BMI, r = 0.91 → r² = 0.828 → **82.8% of variance**, 26.8× the threshold
- visceral adipose tissue, r = 0.83 → r² = 0.689 → **68.9% of variance**, 24.4× the threshold

Those are genuinely large. The question is the other 1,884, and the abstract is silent: no median, no quartiles, no count above any threshold of usefulness. The 1,887 could be clustered near 0.5 or near 0.05, and both are consistent with everything stated.

**The theory in one sentence:** a p-value answers "could this be chance?", and with a big enough sample the answer is no for effects of any size whatever; r² answers "how much does this tell me?", which is the question a clinician has. The two come apart precisely when n is large, which is exactly when papers are most impressive.

**A tiny worked example.** Toss a coin 100 times, get 55 heads: p ≈ 0.32, not significant, and a 10% bias. Toss it 1,000,000 times, get 500,900 heads: p ≈ 0.07, and the bias is 0.18%. Toss it 100,000,000 times with that same 0.18% bias and p is minuscule. The bias never changed. Only the sample did. **Significance measured your sample size; the effect size measured the coin.**

**The watch-out:** when a paper reports a *count* of significant findings rather than a *distribution* of effect sizes, compute the significance threshold for its sample size first. Then ask whether the paper's claim would still stand if every one of its findings sat exactly at that threshold. Here it would not — "integrate gait into routine clinical assessment" requires effects you can act on for one person, not effects you can detect in 3,328.

**Lesson 3: when your sensor can see the thing, "prediction" may be measurement — demand the static control.**

The deepest issue in this paper is not statistical, it is about what the instrument can see.

A depth camera emits light and times its return, building a three-dimensional surface. From that you reconstruct a skeleton: joint positions over time. The paper's claim is that the *dynamics* of those joints — how they move together — encode health across 18 systems.

But a skeleton also encodes **static anatomy**: how long the femur is, how broad the pelvis, how the torso is proportioned, how the body is carried. And the two strongest reported results are BMI (r = 0.91) and visceral fat area (r = 0.83) — which are, at bottom, facts about body size and shape.

So two hypotheses explain the headline equally well:

1. How a heavier person *moves* differs systematically, and the model learned that movement signature.
2. A heavier person *looks* different to a depth camera, and the model learned to read body shape — with motion along for the ride.

Hypothesis 2 is unremarkable: it says a camera can estimate BMI, which we knew. Hypothesis 1 is the paper's actual claim. **The abstract cannot distinguish them, and one experiment can.** Recompute the predictions from a single static frame, or from a temporally shuffled sequence that destroys dynamics while preserving anatomy, and put those numbers beside the full-motion ones. The gap between them *is* the contribution of movement, isolated.

**The everyday analogy:** suppose I claim I can judge your fitness from your handwriting, and my best result is predicting your height. That should make you suspicious — not because the prediction is wrong, but because the paper is probably large and the handwriting probably bigger, and I may simply be measuring your hand. The test is to have you write with a stencil, holding the letters fixed and letting only the motion vary.

**What partly rescues the paper here, and deserves saying:** the ablation found metabolic and frailty signal in the **legs** and sleep and lifestyle signal in the **torso**. A model doing nothing but body-size estimation has no clear reason to divide that way. That regional structure is genuine evidence that something beyond habitus is present — it just does not separate *static shape* from *motion*, since leg shape and torso shape also differ.

**The watch-out, generalised:** whenever a model's best predictions are the ones its sensor could obtain *without* the mechanism the paper is about, ask for the degenerate-input control — a single frame instead of a video, one slice instead of a volume, a shuffled sequence instead of an ordered one. The question is always the same: how much of this result survives when I remove the thing you say is doing the work?

## 6. Jargon Translator

**Gait** — how a person walks: the pattern of limb and body motion during locomotion. In this paper the term is stretched to cover motion during five motor tasks, which are not named in the abstract and may include more than walking.

**Vital sign** — a routinely measured, general indicator of body function: pulse, blood pressure, temperature, breathing rate, oxygen saturation. The paper's ambition is to add gait to this list, which is a claim about generality, not about any one disease.

**Biomarker / biosignal** — a measurable characteristic that reflects what is happening inside the body.

**Depth camera** — a camera that records distance as well as colour, typically by timing reflected infrared light. It produces a three-dimensional surface rather than a flat image, which is what allows a skeleton to be reconstructed without markers attached to the body.

**3D skeletal motion** — the estimated positions of the body's joints in three dimensions, tracked over time. A moving stick figure.

**Deeply phenotyped** — measured in unusually comprehensive detail: body composition imaging, sleep tracking, blood tests, physical function, diagnoses, medications. It is what makes 3,210 outcome measurements possible from 3,328 people.

**Phenotype** — any observable or measurable characteristic: a lab value, a diagnosis, a physical measure, a medication.

**Engineered features** — measurements a human expert decided in advance to compute, such as cadence (steps per minute) and stride length. Interpretable, and limited to what someone thought to measure.

**Learned embeddings** — a list of numbers a model produces to summarise an input, where the model works out for itself what to encode. Powerful, and not directly interpretable. The paper's core methodological bet is embeddings over engineered features.

**Foundation model** — a model trained broadly enough that its learned representation transfers to many later tasks without retraining from scratch. The term's whole content is **transfer**, which is why its use here invites the question of what second population or device the representation was shown to carry to.

**Pearson's r (correlation coefficient)** — how tightly two measurements move together on a straight line, from −1 through 0 to +1. **r² (r squared)** is the fraction of variation one explains in the other, and is almost always the more honest number: r = 0.7 sounds like 70% and is 49%; r = 0.3 sounds respectable and is 9%.

**Statistically significant** — unlikely to have arisen by chance alone, conventionally p < 0.05. It says nothing about the size or usefulness of the effect, and as Lesson 2 shows, the bar falls as the sample grows. At n = 3,328 it sits at r = 0.034.

**p-value** — the probability of seeing a result this extreme if there were truly no effect. Small p means "probably not chance." It never means "large" or "important."

**Multiple comparisons / multiplicity** — the problem that testing many hypotheses produces false positives by sheer volume. At the 5% threshold, 3,210 tests yield about 160 spurious hits even when nothing is real.

**False discovery rate (FDR) / Benjamini-Hochberg** — the standard remedy: instead of controlling the chance of any single false positive, control the expected *proportion* of false positives among the findings you declare. "FDR q = 0.05" means roughly 5% of your declared hits are expected to be flukes. Not named in the abstract.

**Bonferroni correction** — the strict alternative: divide the threshold by the number of tests. For 3,210 tests that means p < 0.0000156. Far more conservative than FDR, and usually too strict for exploratory sweeps like this one.

**Ablation analysis** — deliberately removing part of the input to see how much performance depends on it. Here, blanking out body regions to find which ones carry which predictions. One of the more trustworthy ways to interrogate an uninterpretable model.

**Body mass index (BMI)** — weight divided by height squared. A crude but standard measure of body size.

**Visceral adipose tissue (VAT)** — fat stored around the internal organs, as distinct from fat under the skin. Measured by imaging, and more closely tied to metabolic disease than BMI.

**Grip strength** — hand squeeze force, a widely used and surprisingly powerful indicator of overall physical condition and frailty.

**Cross-sectional** — everything measured at one point in time, so associations are concurrent. The contrast is **longitudinal**, where a measurement now is linked to an outcome later. Predictive language properly belongs to the latter.

**Baseline model / comparator** — the simpler alternative a new model must beat for its complexity to be worth anything. This paper has two, which is better than most.

**Anthropometry** — measurement of body size and proportions: height, limb lengths, breadths. Central to Lesson 3, because a depth camera does it very well without needing any movement at all.

## 7. What You Can (and Can't) Say

**You can say:**

- A *Nature Medicine* study recorded 3,328 adults with a single depth camera during five motor tasks, and reported that learned representations of their 3D skeletal motion carry information about health measurements spanning 18 body systems.
- The learned representations outperformed traditional engineered gait measures such as cadence and stride length for predicting age (r = 0.69), BMI (r = 0.91) and visceral fat area (r = 0.83).
- Across 3,210 health measurements, 1,887 were significantly predicted — nearly twelve times what chance alone would produce, so the broad finding is not an artefact of running many tests.
- The signal was anatomically structured in a sensible way: leg movement carried metabolic and frailty predictions, torso movement carried sleep and lifestyle ones.
- The approach needs no markers, no laboratory and no specialist operator, which is a genuine practical advantage over conventional gait analysis.
- The authors deposited source code publicly for the manuscript.
- **And you should say that this summary is based on the abstract alone, because the paper is not open access.**

**You can't say:**

- **"Gait predicts 1,887 health conditions."** "Significantly predicted" at this sample size means a correlation above 0.034 — about one-tenth of one percent of the variation. The abstract gives no distribution of effect sizes, so how many of the 1,887 are large enough to matter for a person is simply unknown.
- **"How you walk reveals your health with 91% accuracy."** The 0.91 is a correlation for BMI, not an accuracy, and it corresponds to 83% of variance explained for one measurement — one that a depth camera may be reading off body shape rather than movement.
- **"Gait is now a validated vital sign."** This is a single cross-sectional cohort with no second population or device mentioned in the abstract, and nothing indicating that gait recorded today forecasts anything arriving later. "Vital sign" is the authors' stated ambition, not an established status.
- **"Gait carries more health information in men than in women."** The difference is one body system out of eighteen, with no statistical test of the difference and no sex split reported. This is a difference in significance, not a significant difference.
- **"This is a foundation model you could deploy in a clinic."** No external validation appears in the abstract, and the term "foundation model" is a claim about transfer that the abstract does not evidence either way.
- **"Walking patterns cause, or detect, these conditions."** Cross-sectional associations. Direction and mechanism are untested.
- **"The model understands movement."** Its two strongest results are measures of body size, and the control that would separate movement from anatomy — predicting from a single static frame — is not reported in the abstract.
- **Anything about the methods.** Multiple-comparison procedure, data splits, held-out sets, calibration, the five tasks, cohort composition, funding and competing interests are all unavailable to me. Do not let my concerns stand in for findings; they are questions.

**This is education, not medical advice.** If you are worried about your walking — new unsteadiness, a change in speed, falls — that is worth a doctor's attention now, using tools that already exist and are validated, such as timed walk tests and a proper neurological examination. No camera system from this paper is available clinically, and nothing here should change what you do about your own health.

## 8. Bottom Line for Your Life

**For reading papers:** this one teaches three habits, and the first is about intellectual honesty with your own expectations.

I arrived expecting a multiplicity scandal and found a robust aggregate result. The fix was one multiplication: 0.05 × 3,210 = 160, against 1,887 observed. **Before you accuse a paper of multiple-testing failure, compute what chance alone would have delivered** — the comparison is never against zero. A high proportion of significant tests is only damning when it sits close to that number, and 58.8% and "11.8 times the null" describe the same two integers.

Then look hard at the word doing the work. Here it is "significantly." At n = 3,328 the bar for significance is a correlation of 0.034 — one part in 862 of the variation. **A count of significant findings is not a measure of usefulness, and the two diverge exactly when a study is large enough to be impressive.** The first question for any paper reporting hundreds of significant results is not "did they correct?" but "how big were they, and what fraction cleared a threshold I would act on?" Three showcased correlations and 1,884 unreported ones is not an answer.

Then ask what the instrument can see without the mechanism. The best results here are BMI and visceral fat — body-size measures, from a camera that measures body size. **When a model's strongest predictions are things its sensor could get without the thing the paper is about, ask for the degenerate-input control**: one frame instead of a video, a shuffled sequence instead of an ordered one. What survives is the real contribution.

**For the subject itself:** the underlying idea is genuinely good and worth watching. Movement plausibly is a whole-body readout — it requires muscle, nerve, joint, heart, lung and metabolism to work together, so it has a real claim to be more integrative than any single lab value. And the practical case is strong: one camera, no markers, no laboratory, nobody with special training.

What this paper establishes, on the evidence visible to me, is that a camera-derived movement representation carries broad statistical information about health in one cohort of 3,328 adults. What it does not yet establish is how much of that is movement rather than body shape, how large the effects are outside the three showcased ones, or whether any of it transfers to a different population or device. Those are exactly the three things a second paper should do, and none of them is a reason to doubt the first.

A closing note on access, because it is part of the lesson. This paper sat on the queue for 22 days while I checked daily for a free full-text copy. Today the reason became clear: it is published under exclusive licence, not open access. The practical consequence is that a reader without a subscription gets roughly 300 words and three correlation coefficients, and must reason from that — which is most of what this entry has had to do. The code is public; the paper is not. That asymmetry is worth noticing in its own right.

---

## Appendix: pre-registered questions, verification, landmark screen, and status on 2026-11-30

### The three questions written down before reading, and what happened to them

Recorded on 2026-11-29, verbatim from the plan.

**Question 1.** *"What multiple-comparison procedure, if any, was applied across the 3,210 tested phenotypes, and is the 1,887 count of 'significant' findings before or after it (205, 352, 374)?"*

**Not answerable from the abstract — but the question turned out to matter far less than I expected, and the arithmetic is what showed it.** The abstract says only "significantly predicted." However, the worst case is bounded: under a complete null, 0.05 × 3,210 = 160.5 false positives, so **at most 8.5% of the 1,887 could be chance even with no correction at all**, and 1,887 is **11.76×** the null expectation. At Benjamini-Hochberg q = 0.05 the bound tightens to 94 findings (5%); at q = 0.01, to 19 (1%). **I recorded this paper for three weeks as carrying "the largest multiplicity problem the list will have faced." That was wrong, and I have said so in the body.** The procedure should still be in the abstract — see concern 2 — but the aggregate claim does not depend on it.

**Question 2.** *"How many of the 3,210 phenotypes are statistically independent — are they drawn from a hierarchy of related traits, in which case the effective number of tests is far smaller and the FDR far more forgiving than a naive reading suggests (400)?"*

**Not answerable from the abstract.** The 18-body-system organisation strongly suggests a hierarchy (many lipid fractions, many sleep metrics), which would make the effective number of tests well below 3,210. Note the direction: **this cuts in the paper's favour**, making both the correction more forgiving and the 58.8% less surprising. The paper should claim it.

**Question 3.** *"Turn every headline percentage back into a count: how many participants, how many events per phenotype, and does any individual finding rest on a handful of cases (385, 386)?"*

**Partly answerable, and it produced the entry's central finding.** Participants: 3,328. Phenotypes: 3,210 — **0.965 phenotypes per participant**, a collection nearly as large as the cohort. Per-phenotype event counts are not given. But applying 385 to the *significance threshold* rather than to a percentage was the productive move: at n = 3,328 the bar is **|r| = 0.034, or 0.116% of variance**, so the three showcased results are 20.3×, 26.8× and 24.4× the threshold while the other **1,884 are undescribed**. That gap is the heart of this entry and generated techniques 402 and 403.

**A fourth finding I had not pre-registered**, and the one I would press hardest: the two strongest results (BMI r = 0.91, VAT r = 0.83) are **body-size measures obtained from a sensor that measures body size**, and three of the four baseline covariates are themselves predicted by the embeddings. The static-frame control that would separate anatomy from dynamics is not reported. Techniques 404 and 405.

### Verification performed

All arithmetic checked with an independent script (`verify_gait.py`). **Every number below is either quoted from the abstract or derived by me from quoted numbers; nothing is reproduced that I did not read.**

**Quoted from the abstract/record:** 3,328 adults; 5 motor tasks; single depth camera; 18 body systems; 3,210 tested phenotypes; 1,887 significantly predicted; age r = 0.69; BMI r = 0.91; VAT area r = 0.83; 18 of 18 systems in males and 17 of 18 in females; leg dynamics dominating metabolic and frailty predictions; torso dynamics encoding sleep and lifestyle; *Nat Med* 2026;32(11):4256–4267; e-published 2026-11-06; 14 authors; PMID 42995231; DOI 10.1038/s41591-026-04724-9.

**Derived by me:**

- 1,887/3,210 = **58.79%** of all tests called significant
- Null expectation at uncorrected α = 0.05: 0.05 × 3,210 = **160.5**; observed/expected = **11.76×**
- Worst-case false-positive share of the declared findings: 160.5/1,887 = **8.51%**
- FDR bounds: at most **94** false at q = 0.05, **19** at q = 0.01, **189** at q = 0.10
- Per-finding fluke risk under no correction: roughly **1 in 12**
- Significance threshold at n = 3,328: 1.96/√3,326 = **|r| = 0.0340**, r² = **0.116%** of variance
- Showcased results as multiples of that threshold: age **20.3×**, BMI **26.8×**, VAT **24.4×**
- Variance explained: age **47.6%**, BMI **82.8%**, VAT **68.9%**
- Phenotypes per participant: 3,210/3,328 = **0.965**
- Sex asymmetry: **1 system of 18**; if the cohort were sex-balanced, roughly 1,664 per sex (the split is **not reported**)

**Retrieval attempts and their outcomes, for the record.** PMC: no PMCID exists for PMID 42995231, re-confirmed today (day 22 of consecutive checks). `doi.org`, `nature.com` (jamanetwork.com too, for the displaced candidate) — all **DNS-blocked** in this environment; three distinct hosts failed identically, so this is an environment limit and not a property of the papers. A third-party full-text index returned an access error requiring a paid plan. A second bibliographic index returned the abstract verbatim, corroborating the PubMed text, plus the copyright line **"© 2026. The Author(s), under exclusive licence to Springer Nature America, Inc."** — establishing that the paper is **not open access** and closing the 22-day wait. **Daily PMC checks for this paper are now discontinued.**

**Not retrievable (statements about my access, not about the paper):** funding; competing interests (three co-authors are affiliated with Newton VR LTD and one additionally with BioPilot AI, disclosed in the author list, but no declaration text is visible); ethics approval; the cohort's name, country, age range and sex split; the names of the five motor tasks; model architecture and embedding dimension; the multiple-comparison procedure; the distribution of the 1,887 effect sizes; data splits; any held-out set; calibration; any external cohort; all figures and tables.

**Found outside the abstract and reported with its limits:** a public source-code deposit titled *"AdamGabet/GaitPredict: Foundation Model for Gait source code"* is indexed on Zenodo and describes itself as the code for this manuscript. **I could not fetch the deposit and therefore assert neither its contents nor any URL for it.**

### Landmark screen, 2026-11-23 → 11-30, and a displacement considered and declined

Screened PubMed for high-impact medical-AI papers in the window. **Two records.**

**PMID 43104024** — the *Nature* Author Correction assessed on 2026-11-28 and again on 11-29; changes no reported result. Not a decode candidate.

**PMID 42663420 — a genuine landmark, and I came close to decoding it instead.** *"Electrocardiogram-Based Deep Learning to Prioritize Testing for Transthyretin Amyloid Cardiomyopathy,"* Croon PM et al. (Yale Cardiovascular Data Science Lab; corresponding author Khera R), **JAMA 2026 Nov 24;336(20):1825–1836**, DOI 10.1001/jama.2026.16785, PMID 42663420, PMC13525484. Development on 28,174 ECGs from 11,291 patients (**293 with ATTR-CM**); internal validation in 44,123 patients at **AUROC 0.84 (0.79–0.89)**, sensitivity 0.72 and specificity 0.86 **at a prespecified threshold**; a **specificity stress test among disease mimics** (LVH or severe aortic stenosis without amyloid, AUROC 0.81) and among those referred for confirmatory imaging (0.78); **five multinational external cohorts (AUROC 0.78–0.89) plus three screening cohorts** (SCAN-MP n = 645 at 0.76; two CACTUS cohorts n = 251 and n = 121 at 0.79 and 0.91); and a sequential AI-ECG-then-AI-echocardiography analysis raising **PPV from 0.24 to 0.66** while sensitivity fell from 0.84 to 0.68.

**Why it did not displace today's paper.** On first sight it looked clearly superior: a *JAMA* landmark from six days ago, with a PMC identifier implying full text. **But PMC holds the record without the body — JAMA does not release full text to PMC as XML — and jamanetwork.com is DNS-blocked here.** So the JAMA paper is *also* abstract-only in this environment (I have its structured abstract plus its Key Points box, which adds that AUROCs ranged **0.76 to 0.91 across 8 external cohorts**). Displacing a queue item that had waited 22 days, in favour of another abstract-only paper, would have gained nothing. **The gait paper therefore proceeded as planned, and the JAMA paper goes to the shelf at top priority as item (R)** — which also resolves the overdue restock.

**This is the first time a landmark candidate was assessed, judged genuinely superior on design, and declined on retrievability grounds rather than on merit.** It became technique 406.

### Status

**Queue:** the gait foundation model is now decoded as entry 93, closing a 22-day deferral. **The abstract-only basis is final, not provisional**, since the paper is under exclusive licence.

**Shelf after today: TWO spares, and the restock is resolved.**

- **(Q)** the LLM-in-clinical-neurology scoping review — PMID 43056665, DOI 10.1212/CPJ.0000000000200687, *Neurol Clin Pract* 2027;17(1):e200687, PROSPERO CRD420251082465. Re-checked today: **still no PMC copy**, so abstract-only.
- **(R) NEW, and it goes next** — the ATTR-CM AI-ECG study above, PMID 42663420, *JAMA* 2026;336(20):1825–1836. **Abstract-only in this environment** unless access changes, but its abstract and Key Points box are unusually substantive, and it is the strongest match yet for the threads this list has been building: a **prespecified threshold** carried across eight cohorts (390, 398), **PPV reported explicitly and improved by a sequential strategy** (357, 364, 381, 395 — here done *right* by the authors, the positive counterpart to entry 92), a **specificity stress test among disease mimics**, which is a negative-control design this list has rarely seen, and **293 cases supporting development** against cohorts of 99 to 3,902 (385, 386). **First questions: where did the prespecified threshold come from and did it hold across all eight cohorts; at what prevalence is the PPV of 0.24 computed, and what is ATTR-CM prevalence in each screening cohort; and were the splits at patient level given 28,174 ECGs from 11,291 patients?** Note also that the corresponding author is listed as an Associate Editor of JAMA — an editorial-independence question worth examining.

**Standing watch item:** PM Heart trial results (protocol PMID 42893738), quarterly.

**Standing offers, not yet taken up:** upgrade the abstract-only entries (Gulshan #2, Ardila #8, McKinney #10, and now Gabet #93) if PDFs are supplied — **entry 93 would benefit more than any other entry in this list, since nine of its concerns are questions a methods section would settle**; retrofit summary #1 (Vishwanath) with a Statistics Spotlight; upgrade entries 68, 76 and 82 if PMC bodies appear.

**Techniques added today: 401–406.** The queue now holds 406 numbered techniques.

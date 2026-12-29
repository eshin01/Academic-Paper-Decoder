# The citations that were never written, and the real people credited for them

**Entry 121 — decoded 2026-12-29**

Zhao Z, Wang Y, Stuart T, de Vaan M, Ginsparg P, Yin Y.
"Large language model use distorts the scientific record with hallucinated citations."
*Nature*, published 23 December 2026.

Department of Information Science, Cornell University; Department of Sociology, UCLA; Haas School of Business, University of California, Berkeley.

**Verified source links**

- DOI: https://doi.org/10.1038/s41586-026-11457-9
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43234968/
- Full text: **none. There is no PubMed Central copy and the paper is behind a paywall.**

**Basis of this analysis: THE ABSTRACT AND THE FULL BIBLIOGRAPHIC RECORD ONLY. THIS IS AN ABSTRACT-ONLY DECODE AND THE GRADE IS CAPPED BECAUSE OF IT.** **According to PubMed**, this is the record for [DOI 10.1038/s41586-026-11457-9](https://doi.org/10.1038/s41586-026-11457-9).

**Access, re-checked at decode.** Shelved yesterday as closed; **re-checked today and still closed** — "© 2026. The Author(s), under exclusive licence to Springer Nature Limited", `is_open_access` false, **no PMC copy**. **Three retrieval routes failed:** no PMC deposit, the preprint lookup returned no candidates, and the secondary record store reports `hasFulltext: false`. Publisher and resolver hosts are refused at this environment's proxy. **The abstract is unusually substantive, and the analysis below works that for everything it carries — but the methods, which are the whole question for a study like this, could not be read.**

**Link verification basis:** the PubMed record was retrieved live and returns title, all six authors, journal and DOI matching what is quoted here. Publisher and resolver hosts are blocked, so the live PubMed record is the verification basis.

**Why this paper, today.** It was shelved yesterday **at the top of the order despite being closed**, for an unusual reason: **it is about this reading list's own working method.** Every summary here rests on verified identifiers, and the one discipline enforced most consistently — never include an unverified or guessed link, never invent a DOI, PMID or URL — exists precisely because fabricated references are cheap to produce and expensive to catch. **This is a *Nature* paper measuring what they have already cost.**

## 1. The Gist

When a language model does not know something, it does not usually say so. It produces something plausible. **A fabricated citation is the purest example: a title that sounds right, authors who sound right, a journal and a year that fit — attached to a paper that does not exist.**

Citations are also unusually easy to check. **Either the article exists or it does not.** That makes them, as the authors put it, "a tractable ground truth for understanding hallucinations in the wild" — a rare chance to measure how often these models invent things in real use, rather than in a test.

**So the researchers checked, across four scientific archives covering 5.5 million papers: arXiv, bioRxiv, SSRN and PubMed Central.**

**What they found.** References to **non-existent articles rose sharply after language models came into widespread use**, amounting to an estimated **more than 100,000 hallucinated citations in 2025 alone.**

**Where they concentrate.** The errors are "diffusely embedded across many papers" rather than clumped in a few bad ones — but they are most pronounced in **fields taking up AI fastest**, in **manuscripts bearing linguistic signatures of AI-assisted writing**, in **smaller teams**, and among **authors with fewer past publications.**

**And here is the finding that makes this more than a tally, and that this entry would not have predicted.** The fabricated references are **often attributed to real scholars** — the model invents a paper and assigns it to someone who actually exists. **And it does not do this evenly: credit goes disproportionately to scholars who are already prominent, and to men.**

Think about what that means. **The machine is guessing who plausibly wrote a paper on a topic, and "plausible" is learned from a record in which prominent men are over-represented.** So the fabrications **inherit the field's existing inequities and then amplify them**, assigning phantom credit along the same lines the real citation record already favours. The authors note this "potentially reinforc[es] existing inequities in scientific recognition."

**It is also a double-edged harm.** Being credited for work you never did is unearned attention — and it is a liability, because a reference with your name on it that leads nowhere is a mark against your reliability. The authors name exactly this: "risks to the credibility of researchers."

**And the last finding is the one with teeth for policy.** **Preprint moderation, peer review and journal editorial processes "screen out only a fraction of these errors."** The safeguards that are supposed to catch this are catching some of it. **The conclusion the authors draw is that "the spread of hallucinated content has outpaced existing safeguards."**

## 2. Study Snapshot

**Design.** An observational study of the published and preprint record — scientometrics, not a trial. **No registration is expected or applicable for this design.**

**Corpora.** **Four archives encompassing 5.5 million papers: arXiv** (physics, maths, computer science and more), **bioRxiv** (biology preprints), **SSRN** (social sciences) and **PubMed Central** (biomedical). **Note that one author, Paul Ginsparg, founded arXiv** — relevant to data access, and a fact about provenance rather than a criticism.

**What was measured.** **References to non-existent articles.** Section 4 explains why that narrow definition is a strength.

**Headline estimate.** **More than 100,000 hallucinated citations in 2025 alone**, following a sharp rise after widespread LLM adoption.

**Distribution.** "Diffusely embedded across many papers."

**Correlates, all four reported without magnitudes:** fields with rapid AI uptake; manuscripts with linguistic signatures of AI-assisted writing; smaller teams; authors with fewer past publications.

**Attribution finding.** Hallucinated references are **often attributed to actual scholars**, and **disproportionately to already prominent and male scholars.**

**Safeguards.** Preprint moderation, peer review and journal editorial processes **screen out only a fraction.**

**Not available from the abstract, and all of it matters:** **how many references were checked** (so the rate cannot be computed — only the absolute count is given); **how a reference was adjudicated non-existent**, and that method's own error rate; the time-series specification and whether improved *detection* was separated from rising *incidence*; how "linguistic signatures of AI-assisted writing" were identified and validated; **any effect size or confidence interval for any of the four correlates**; whether fabricated references are themselves subsequently cited; what fraction the safeguards do catch; and funding and competing interests.

## 3. How Strong Is This Evidence? (Grade 3 out of 5 — capped by access, not by apparent quality)

**On the abstract alone, this looks like strong work, and the design choices visible from outside are the right ones.**

**The outcome is binary and checkable.** "Does this article exist?" has an answer. **Most research on model hallucination depends on human judges rating whether an output was accurate** — which brings all the rater-reliability problems this list catalogued only two days ago. **This study picked the one hallucination outcome that needs no judge**, and that is a genuinely clever design decision.

**The scale is real:** four corpora, 5.5 million papers, spanning physics through biomedicine through the social sciences. **A finding that holds across four archives with different cultures and screening regimes is harder to explain away than one from a single field.**

**There is a temporal comparison**, which is the control the shelf entry asked for: the claim is that fabricated references **rose** after LLM adoption, not merely that they exist. **Citation errors long predate chatbots**, so a before-and-after design is the minimum needed to attribute any of this to language models, and the authors ran one.

**It goes beyond counting to mechanism and consequence.** The correlates point at who is most exposed; the attribution finding identifies a distinct harm; the safeguards finding says the system is not self-correcting. **That is a complete argument rather than a statistic.**

**Now the cap, and it is the same as the last two entries.**

**The methods could not be read, and for this study the methods are the entire question.** **How a reference was judged non-existent determines the headline.** If the checking was automated — and at this scale it must largely have been — then **the error rate of the checker propagates directly into the result**, and a reference that is merely mistyped, or published under a different title, or in a venue the checker does not index, can look non-existent while being perfectly real. **None of that can be assessed from here.**

**The central confound is not addressed in the abstract.** Fabricated references rose after 2022 — **but so did the tools for catching them, and so did attention to the problem.** A rise in *detected* fabrications is not automatically a rise in *actual* ones. The authors may well handle this rigorously; the abstract does not say.

**And not one of the four correlates comes with a number.** "Most pronounced in smaller teams" could be a doubling or a few per cent. **Claims without magnitudes cannot be weighed**, and three of the four touch on who gets blamed.

**What would lift this to a 4:** the number of references checked, the adjudication method with its validation, and effect sizes for the correlates. **To a 5:** those plus explicit handling of detection-versus-incidence, and the downstream-citation analysis.

**A 3 here means: the central claim is almost certainly directionally right and the attribution finding is important and novel — and the magnitude, the rate, and every correlate remain unchecked.**

## 4. The Editor's Concerns

**First, the thing this entry most wants and cannot get: the denominator.**

The paper reports **more than 100,000 hallucinated citations in 2025**. **It does not report how many references were checked.** So the headline is an absolute count without a rate.

**Both framings are true and they feel completely different.** Rough arithmetic — **my own, on assumed reference counts, not from the paper** — puts the per-reference rate somewhere around **one in a few hundred to one in a thousand**. Depending on how many papers the 2025 slice holds and how many references each carries, 100,000 against tens of millions of references lands between roughly 0.14% and 0.42%.

**So: "99.8% of citations are fine" and "more than 100,000 fabricated citations appeared in one year" describe the same finding.** Section 5 develops why both deserve stating, and why the paper's own framing — the absolute number, plus "diffusely embedded" — is the honest pairing.

**What this list would actually want is the rate, and it is not published in the abstract.** A rate is what tells a reader whether a given reference list is likely to contain one.

**Second, and it is the main methodological worry: did fabrication rise, or did detection?**

The claim rests on a rise after LLM adoption. **Everything about finding fabricated citations also improved over the same period** — reference-checking tools, publisher screening, and simple awareness that this is something to look for. **A graph of detected fabrications rising after 2022 is compatible with fabrication rising, with detection rising, or with both.**

**This is a real and well-known problem, not a quibble** — it is the same shape as a disease that appears to surge when a new test arrives. **The authors are at Cornell and Berkeley working in a *Nature* paper and will very likely have addressed it**, perhaps by applying one consistent checking method retrospectively across the whole period, which would settle it cleanly. **But the abstract does not say so, and a reader cannot assume it.**

**Third: "linguistic signatures of AI-assisted writing" is an inferred exposure, not an observed one.**

Nobody recorded which authors used a chatbot. **The study infers AI assistance from features of the text** — characteristic word choices, phrasings, rhythms. So the reported association is **between one inferred thing and another inferred thing**, and if the two inference methods share any error mode, the association is inflated by that overlap.

**Concretely: both AI-writing detectors and unusual citation behaviour can be driven by the same third factor — an author writing in a second language.** Non-native English writing is flagged by AI detectors at higher rates, and non-native authors may also rely more on tools for reference formatting. **That mechanism would produce exactly the reported association without the causal story.** The abstract gives no indication how this was handled.

**Fourth, and this one deserves care: three of the four correlates point at less powerful researchers, and none comes with a number.**

"Smaller teams" and "authors with fewer past publications" is, in plain terms, **junior and less-resourced researchers**. That may be entirely true and even unsurprising — a large lab has more people to check a reference list, and a senior author has more experience of what a real citation looks like.

**But it is also exactly the finding most likely to be quoted as a reason to scrutinise early-career and lower-resourced authors more harshly**, and it arrives with no effect size. **Without magnitudes, a reader cannot tell whether this is a strong signal or a faint one**, and faint signals about who to distrust do real damage when repeated as fact. **The same caution applies to the geography this list cannot see: nothing in the abstract says whether institutional or national differences were examined, or whether language was adjusted for.**

**Fifth, on the attribution finding, which is the paper's best contribution and still needs a question asked of it.**

That fabricated references are attributed to real and disproportionately prominent men is a striking result with an obvious mechanism: **a model guessing a plausible author draws on a record in which prominent men are over-represented, so its guesses reproduce that skew.**

**The question the abstract leaves open is what the comparison is.** Real citations are *also* skewed toward prominent and male scholars — that is the documented inequity the paper invokes. **So the interesting quantity is whether hallucinated citations are *more* skewed than real ones**, which would mean the machine amplifies the bias rather than merely inheriting it. **"Disproportionately" implies a comparison was made; which comparison is not stated**, and the two claims differ substantially in what they imply about fixing it.

**Sixth, on what "distorts the scientific record" means.**

A reference that leads nowhere is a defect in a paper. **Distortion in the strong sense would mean the fabrications propagate — that other papers cite them, or that a false claim becomes established because its support appears to exist.** The attribution finding is genuine distortion of credit, so the title is earned on that count. **Whether fabricated references are themselves subsequently cited is the stronger question, and nothing in the abstract addresses it.**

**Seventh, recorded briefly.** **Funding and competing interests are unavailable.** **One author founded arXiv**, one of the four corpora — almost certainly the reason such access was possible, and worth stating as provenance rather than conflict. And the irony is worth one line only: **a paper about unverifiable references is itself, from here, unverifiable beyond its abstract.**

## 5. Statistics Spotlight

Three ideas. The first is the one this paper is built on.

### A. A rate and an absolute number are the same fact wearing different clothes

**What it is.** A **rate** is how often something happens per opportunity — per citation, per patient, per flight. An **absolute number** is how many times it happened in total. **Multiply a rate by a large enough population and a tiny rate becomes an enormous count.**

**How this paper applied it.** The headline is an absolute number: **more than 100,000 hallucinated citations in 2025 alone.** The corpora hold **5.5 million papers**, and a scientific paper carries on the order of thirty to fifty references — so the number of references in play is in the **tens of millions**. **Rough arithmetic puts the per-reference rate at roughly one in a few hundred to one in a thousand** (my own estimate on assumed reference counts; **the abstract does not publish the reference-level denominator**).

**Both descriptions are accurate.** "Around 99.8% of references are fine" is true. "Over 100,000 fabricated citations entered the record in a single year" is also true. **They are the same finding and they provoke opposite reactions.**

**Why both matter here, which is the real lesson.** **For you, reading one paper, the rate is what counts** — it tells you a given reference is very probably real. **For the record as a whole, the absolute number is what counts**, because 100,000 fabrications do not sit quietly: they are "diffusely embedded", meaning spread thinly across a great many papers rather than concentrated where they could be quarantined. **A thousand ruined papers could be retracted. A hundred thousand bad references spread across the literature cannot be.**

**The everyday version.** A factory has a 0.1% defect rate, which sounds excellent. **It makes ten million units a year, so ten thousand defective ones ship.** If those were all in one batch you could recall it. **If they are scattered one per thousand across every shipment, you cannot find them — and every customer now has to check.** The rate describes the process; the count describes the mess; the *distribution* decides whether you can clean it up.

**Watch out for:** the choice of framing is where the spin lives. **An advocate quotes the absolute number; a defender quotes the rate.** Ask for both, and then ask **how the cases are distributed**, because a rate and a count together still do not tell you whether the problem is concentrated or diffuse — and that is what determines whether anything can be done. **This paper reports the count and the diffuseness, which is the honest pairing; the rate is the piece a reader must still ask for.**

### B. When something rises after a new tool arrives, ask whether the thing rose or the looking did

**What it is.** **Ascertainment bias**: an apparent increase caused by better detection rather than by more of the thing. It is one of the most common ways a real-looking trend turns out to be an artefact.

**How it applies here.** The core claim is that fabricated references **rose sharply after widespread LLM adoption.** **But detection improved over the same window** — reference-checking tools, publisher screening, and plain awareness all increased after 2022, for the same reason the problem did. **A rise in *detected* fabrications is therefore compatible with three different worlds: fabrication rose, detection rose, or both.**

**The clean fix, and it is worth knowing because it generalises.** Apply **one consistent detection method retrospectively across the entire period**, including years before chatbots existed. **Then the measuring instrument is held fixed and any change over time is change in the thing itself.** A study with 5.5 million papers and a largely automated checker is well placed to do exactly that, and this study may well have; **the abstract does not say, so a careful reader cannot assume it.**

**The everyday version.** A town installs speed cameras and recorded speeding triples. **Did people start driving faster, or did the town start noticing?** The honest way to answer is to measure speeds the same way before and after — not to compare "tickets issued" across a period when the ticketing changed.

**Watch out for:** any "cases of X have risen sharply" claim that coincides with a new test, a new tool, a new awareness campaign or a new reporting requirement. **The question is always: was the ruler the same length at both ends?** This applies well beyond citations — it is the standard difficulty in reading trends in autism diagnosis, in food allergy, in concussion, and in reported fraud of every kind.

### C. An inferred exposure is not an observed one, and shared error inflates the link

**What it is.** An **exposure** is the thing whose effect you want to measure — here, whether an author used a language model. **Nobody recorded that.** The study **infers** it from "linguistic signatures of AI-assisted writing."

**Why inference on both sides is the problem.** The outcome is also inferred, by an automated check of whether a reference exists. **So the reported association links two estimates, each with its own error — and if those errors are correlated, the association is inflated by the correlation rather than by any real relationship.**

**The concrete worry, which is not hypothetical.** **AI-writing detectors flag text by non-native English writers at elevated rates** — this is well documented. Non-native authors may also lean more on tools for reference handling. **That single third factor would generate the reported association with no causal link between AI writing and fabricated references at all.**

**This does not mean the finding is wrong.** It means the finding needs a specific defence — adjusting for author language or country, or validating the detector against cases where AI use is known — and whether that defence exists cannot be seen from the abstract.

**The everyday version.** You want to know whether people who drink coffee sleep badly. **You do not ask them; you guess who drinks coffee from whether they seem jittery in a video, and you guess who sleeps badly from whether they look tired in the same video.** The two guesses now share a cause — the video was shot at 6 a.m. — and the link you find is partly that shared cause.

**Watch out for:** any study where the exposure is detected rather than recorded, especially by a classifier. **Ask how the classifier was validated, and ask what else it might be picking up.** A detector that fires on unusual phrasing picks up non-native writing, unusual disciplines, and translated text as well as the thing it was built for.

## 6. Jargon Translator

**Hallucination** — when a language model produces confident, plausible, false content. **A hallucinated citation is a reference to a paper that does not exist.**

**Citation / reference** — a pointer to another work. **Either the pointed-to article exists or it does not, which is what makes this measurable.**

**Preprint** — a paper posted publicly before peer review. **arXiv, bioRxiv and SSRN are preprint archives; PubMed Central holds published biomedical papers.**

**Corpus (plural corpora)** — a body of documents analysed as a dataset. **Four here, 5.5 million papers.**

**Ground truth** — the verifiable correct answer against which a claim is scored. **The authors call citations "a tractable ground truth" because existence can simply be checked.**

**Rate versus absolute number** — how often per opportunity, versus how many in total. **A small rate across a huge population yields a large count.**

**Denominator** — the "out of how many". **The reference-level denominator is not published here, which is why the rate cannot be computed.**

**Ascertainment bias** — an apparent rise caused by improved detection rather than by more of the thing.

**Exposure** — the factor whose effect is being measured. **Here it is inferred from text features rather than observed.**

**Linguistic signature** — statistical fingerprints in writing — word choice, phrasing, rhythm — used to guess how text was produced.

**Peer review / preprint moderation** — the checks a paper passes before publication or posting. **Both "screen out only a fraction" of these errors.**

**Attribution of credit** — who gets recognised for a piece of work. **The novel harm here: credit assigned for work that was never done.**

## 7. What You Can (and Can't) Say

**You can say:** across four scientific archives covering 5.5 million papers, **references to non-existent articles rose sharply after language models came into widespread use**, with an estimated **more than 100,000 hallucinated citations in 2025 alone.**

**You can say** these errors are **diffusely spread across many papers**, and most pronounced in fields adopting AI fastest, in manuscripts with linguistic signatures of AI-assisted writing, in smaller teams, and among authors with fewer past publications.

**You can say — and it is the most novel finding —** that **fabricated references are often attributed to real scholars, disproportionately to those already prominent and to men**, which the authors argue may reinforce existing inequities in scientific recognition.

**You can say** that **preprint moderation, peer review and journal editorial processes screen out only a fraction** of these errors.

**You cannot say what fraction of citations are fabricated.** **The number of references checked is not in the abstract, so no rate can be computed** — the estimate in Section 4 is this analysis's own arithmetic on assumed reference counts, not the paper's.

**You cannot say by how much any group is worse.** **None of the four correlates comes with an effect size**, so "most pronounced in smaller teams" cannot be quantified — **and that matters most for the correlates that point at junior researchers.**

**You cannot say** the rise is definitely in fabrication rather than in detection. **The abstract does not describe how improved detection was separated from rising incidence**, though the authors may well have addressed it.

**You cannot say** that AI-assisted writing causes fabricated citations. **The exposure was inferred from text, not observed**, and plausible third factors — writing in a second language among them — could produce the same association.

**You cannot say** fabricated references are spreading by being cited in turn. **The abstract does not report downstream citation of the fabrications.**

**You cannot cite any specific number from this paper beyond those above** — the body could not be read.

## 8. Bottom Line for Your Life

**The practical fact first: a reference you see in a paper is still very probably real.** The per-reference rate is small. **If you look something up and it is missing, your first thought should be that you typed it wrong, not that it was invented.**

**But if you ever rely on a citation — for an argument, an essay, a health decision, a brief — click it.** That is the whole lesson. **A fabricated reference is indistinguishable from a real one until you try to open it**, and it is specifically engineered, by the way these models work, to look right. The title will be in the right style. The authors will be real people who work in the right field. The journal will be the one where such a paper would appear. **Nothing on the surface will give it away.**

**And if you use a chatbot to help you write anything that cites sources — a report, an assignment, a submission — check every reference it gives you, every time.** Not a sample. Every one. **This paper's finding about who gets caught out is the uncomfortable part: it was researchers in smaller groups, with less experience, who had the most fabricated references make it through.** Not because they were careless in some unusual way, but plausibly because nobody else was checking behind them. **If you are working alone, you are the only line of defence, and this is the specific thing to defend against.**

**One thing worth knowing if you are a researcher: you may be credited for papers you never wrote.** The fabrications attach to real names, and preferentially to well-known ones. **It costs nothing to search your own name occasionally and see whether anything is attributed to you that you do not recognise.**

**And the broader habit, which is this reading list's own rule and now has a *Nature* paper behind it:** **a reference is not evidence until you have opened it.** Every summary in this collection carries links that were fetched and checked against the record, and the reason is exactly what this paper measures. **The discipline costs a few seconds. Not having it has cost the scientific record more than a hundred thousand citations in a single year.**

*This is education, not medical advice. If you are checking a health claim, the fact that it cites a source is not the same as the source existing or saying what the claim says — open it, or ask a clinician who will.*

## Appendix: access, the shelf's six questions, landmark screen, and status

**Access failure, recorded.** **Three routes failed:** no PMC deposit (the licence check at shelving and the re-check today both returned closed, with `is_open_access` false and the Springer Nature exclusive-licence statement); the preprint lookup returned no candidates (the tenth consecutive run on which this mandatory step has been taken, and it has now rescued one paper and returned a verified negative nine times); and the secondary record store reports `hasFulltext: false` with a null full-text field. **Publisher and resolver hosts are refused at this environment's proxy and were not probed, per the standing rule.** **The irony is noted in one line and not laboured: a paper about unverifiable references is, from here, unverifiable beyond its abstract.**

**The shelf's six questions — FOUR ANSWERED FROM THE ABSTRACT, which is the best return an abstract-only decode has produced on this list.** **(1) WHAT IS THE DENOMINATOR? PARTLY — the PAPER-level denominator is published (four corpora, 5.5 million papers) but the REFERENCE-level denominator is not, so the rate cannot be computed and only the absolute count of >100,000 for 2025 is available. Section 4 gives this analysis's own order-of-magnitude estimate, clearly flagged as derived and not from the paper.** **(2) HOW WAS A CITATION ADJUDICATED AS HALLUCINATED? ANSWERED AT THE LEVEL OF DEFINITION, AND THE ANSWER IS THE BEST OF THE FOUR THE SHELF ANTICIPATED: "references to NON-EXISTENT articles", which is the narrowest and most defensible of the four candidate failure modes and needs no human judge — a genuinely clever design choice, and the one that makes this study possible. HOW non-existence was established is still unknown.** **(3) ERROR RATE OF THE DETECTION METHOD? NOT ANSWERED, and at this scale the checking must largely be automated, so 507 applies in full: a real reference that is mistyped, retitled or in an unindexed venue can look non-existent, and the audit that matters runs in the direction where being wrong is invisible.** **(4) COUNT OF CITATIONS OR OF AFFECTED PAPERS? ANSWERED — BOTH, and the answer is more informative than either alone: >100,000 citations, "diffusely embedded across many papers", which is precisely the distribution that cannot be cleaned up by retraction.** **(5) HOW IS LLM-CAUSED FABRICATION SEPARATED FROM THE PRE-EXISTING BASELINE? ANSWERED IN DESIGN, NOT IN DETAIL — there IS a temporal comparison ("rose sharply following widespread adoption"), which is the control the shelf asked for, but whether improved DETECTION was separated from rising INCIDENCE is not stated, and that is this entry's main methodological reservation (536).** **(6) WHAT DOES "DISTORTS THE SCIENTIFIC RECORD" MEAN OPERATIONALLY? ANSWERED IN TWO OF THE THREE SENSES THE SHELF LISTED — unresolvable references, and misattributed credit, which is genuine distortion and earns the title. The third and strongest sense, downstream papers citing the fabrications, is not addressed.**

**A FINDING THE SHELF DID NOT ANTICIPATE, and it is the paper's best contribution: hallucinated references are attributed to REAL scholars, disproportionately to the already prominent and to men.** **The mechanism is plain once stated — a model guessing a plausible author draws on a record in which prominent men are over-represented, so its guesses reproduce that skew — and it makes this a study about the DISTRIBUTION of a harm and not merely its size (537).** **The question it leaves open is the comparison: real citations are also skewed that way, so the quantity that matters is whether the fabrications are MORE skewed than the genuine record, which would mean amplification rather than inheritance. "Disproportionately" implies a comparison was made; which one is not stated.**

**An unverifiable metadata observation, recorded with its uncertainty rather than quoted as a finding.** The secondary record store reports a **citation count of 70** for a paper published **six days ago**. **That is implausible as post-publication citation and this analysis does not know how the field is constructed** — it may merge preprint-stage or early-access citations, or count something else entirely. **It is recorded here as an example of exactly the kind of number this list teaches readers to interrogate rather than repeat, and it is NOT cited anywhere in the analysis above.**

**Landmark check, 2026-12-22 → 12-29 — 25 records reviewed, nothing displaced today's paper.** Run through the fallback database, the primary tool's date filters being still untrusted. **Four conference abstracts suppressed before reading** and **six already in the index or queue.** Declined by genre as reviews, editorials or conceptual pieces: 43237331, 43231540, 43229590, 43173054, 43240627, 42663032, 42647379. Declined by subject as chemistry or methods engineering: 43154994, 43240383. **Reviewed and HELD as candidates, since the shelf stands at three and the restock threshold is two:** **43245088** (AI-driven versus traditional platforms for oncology trial matching, *JNCI* — a direct comparative evaluation) and **43244562** (AI and electronic records in primary aldosteronism).

**TWO STRONG CANDIDATES PRE-IDENTIFIED FOR THE NEXT RESTOCK, following the practice that has now carried a candidate forward intact twice (entries 118→120 and 119→120).** **FIRST: PMID 43239884, "Abandonment of safe medical advice by large language models under patient resistance", *Science*, 2026-12-24 — the strongest candidate seen in several weeks. It tests what happens when a patient PUSHES BACK against correct advice, which is a failure mode no paper on this list has examined: every evaluation here has measured a model answering a question once, not a model holding its position under pressure. A model that gives safe advice and then abandons it when contradicted would pass every benchmark this list has read and still be dangerous in use.** **SECOND: PMID 43098720, "Identifying clinical safety risks in large language models with expert-validated simulation of 10,000 multiple sclerosis presentations", *JNNP*, 2026-12-22 — expert-validated simulation at scale, where the questions will be how the 10,000 presentations were generated, whether they are synthetic (compare entry 120's 68% synthetic training data), and what the experts validated.** **Also still queued from yesterday: PMID 43231477, the JAMA Ophthalmology author-prestige bias experiment, whose licence returned the THIRD STATE and must be re-checked. Re-fetch metadata and licence for all three afresh at restock.**

**Shelf status: THREE.** Order: **(AO)** the HFpEF machine-learning-versus-traditional-scores comparison (PMID 41859834, CLOSED), which **goes next**; then **(AP)** the sepsis triple-organ-support model (PMID 43240192, CLOSED) and **(AR)** automated registration-to-publication linkage (PMID 43234281, CLOSED). **All three closed; the fifth consecutive week of a uniformly paywalled pool.**

**Watch items.** PM Heart (protocol PMID 42893738), quarterly. NCT04832594 (94). NCT06281769 (103). NCT06805162 (105 — prespecification UNRESOLVED, in continuing contrast with entry 120's confirmed pass). NCT04405557 (107). PMID 43147260 (108). 43156274 (109). 43177711 (110). ChiCTR2400086869 (111). 43212040 (112). 43199534 (113). 43199291 and NCT04053816 (114). **43185231 (115) — now explicitly PAIRED with entry 121: entry 115 established the RATE AT WHICH RESEARCHERS LOOK for hallucination (22 of the 29 studies that looked reported it, with 7 more explicitly finding none), and entry 121 estimates WHAT IT HAS COST (>100,000 fabricated citations in 2025). Read them together.** 43228893, ChiCTR2300073307 and ChiCTR2600125858 (116). 43222198 (117). 43162642 (118). 43129713 (119 — a retrievable full text, and PROSPERO CRD420261306360, still unverified). 43161440 and ChiCTR2500115619 (120 — results being posted to the registry, any open copy, and independent evaluation at a non-specialist centre). **PMID 43234968 (entry 121), NEW TODAY — watch for (a) any open-access, author or accepted-manuscript copy, since the detection method and the reference-level denominator are the two things that would most change this entry; (b) whether the authors release their detection code or the list of identified hallucinated references, which would let others check the checker; and (c) any publisher or preprint-server policy response, since the safeguards finding is the one with direct operational consequences.** **PMID 43180403** and **43224043** — two *Nature*-family corrections. **PMID 43126993** (ORacle, 96) — next check **2027-03-17**.

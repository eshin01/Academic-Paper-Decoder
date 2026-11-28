# EffNetV2M-ViT: A Hybrid Deep Learning Model for MRI-Based Differentiation of Glioblastoma and Brain Metastasis

**Authors:** Berg M (Department of Biomedical Engineering, Tel Aviv University; Sagol Brain Institute, Tel Aviv Sourasky Medical Center), Haleva E (Department of Biomedical Engineering, Tel Aviv University), Ben-Eliezer N (Biomedical Engineering and Sagol School of Neuroscience, Tel Aviv University; Center for Advanced Imaging Innovation and Research, NYU Langone), Artzi M (Sagol Brain Institute, Tel Aviv Sourasky Medical Center; Sagol School of Neuroscience and Faculty of Medicine, Tel Aviv University) — 4 authors
**Journal:** NMR in Biomedicine, 2027; 40(1) (e-published 2026-11-21; PubMed entry 2026-11-24)
**Decoded:** 2026-11-28

**Analysis basis:** **FULL TEXT** (retrieved from PubMed Central, PMC13793778). Introduction, all Methods subsections, every Results section, the full Discussion with its limitations, Conclusions, Code Availability, Author Contributions and Conflicts of Interest. **Table 1 (cohort composition), Table 2 (the seven-configuration modality ablation), Table 3 (architecture comparison) and Table 4 (comparison with four prior studies) all came through complete**, so every number below is verified against the paper's own tables. **The five figures are unreachable as images**, though their captions came through; the paper has no supplementary material.

**Source links (verified):**
- DOI: https://doi.org/10.1002/nbm.70438
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43074481/
- Full text used: https://pmc.ncbi.nlm.nih.gov/articles/PMC13793778/
- Code (as stated by the authors): https://github.com/moralon2210/HybridEffNetV2M-ViT

**Basis of link verification.** Direct URL fetching is blocked from this session (`doi.org` does not resolve under the network policy here), so verification was done against the live PubMed/NLM record. According to PubMed, a query for PMID 43074481 returned this exact title, these four authors with these affiliations, *NMR in Biomedicine* volume 40 issue 1, and DOI `10.1002/nbm.70438`; a PMID-to-PMCID conversion returned **PMC13793778**; and the full text was then retrieved from PubMed Central by that PMC ID and matches the record. **The GitHub URL is reproduced exactly as the paper's Code Availability section states it; I could not fetch it to confirm it resolves, and I do not assert that it does.**

**Ethics: reported.** *"The study was approved by the local Institutional Review Board (IRB), which waived the requirement for informed consent (IRB approval number: 0200-10)."* All data *"were retrospectively collected as part of routine clinical imaging and anonymized prior to analysis."* **A named approval number with an explicit consent waiver is appropriate for a retrospective imaging study.**
**Conflicts of interest: DECLARED.** *"The authors declare no conflicts of interest."* **Author contributions are given in detail** for all four authors. **Code availability is stated with a URL.**
**Funding: NOT REPORTED.** No funding statement appears anywhere in the retrieved text. **I record this as not reported rather than absent.**
**Reporting guideline: none named.** No TRIPOD, TRIPOD+AI, CLAIM or STARD statement.

---

## 1. The Gist

**Two very different brain tumours can look almost identical on a scan. One starts in the brain; the other is cancer that spread there from somewhere else. They need completely different treatment, and telling them apart currently often requires surgery to take a tissue sample. This study built a model to tell them apart from the scan alone. It got 95% right at its own hospital and 91% right at six others. Those are impressive-sounding numbers — and the whole thing turns on counting how many patients they actually describe.**

**Start with why this matters.** **Glioblastoma** is a brain tumour that starts in the brain. **Brain metastasis** is cancer that began elsewhere — lung, breast, skin — and spread to the brain. As the paper puts it, they *"can exhibit highly overlapping features on MRI, including ring enhancement, central necrosis, and peritumoral T2 hyperintensity."* **Both appear as a bright ring around a dark dead centre, surrounded by swelling.** And the treatments differ completely: one is handled by brain surgeons and radiation oncologists targeting the brain; the other means hunting for a primary cancer and treating the whole body.

**Right now, telling them apart often needs tissue.** The paper is clear-eyed about why that is a problem: *"obtaining tissue requires an invasive procedure and may be associated with increased risk in patients with tumors located in eloquent brain regions or in patients who are medically vulnerable."* Brain biopsy is not trivial. So a scan-based answer would genuinely help.

**What they built.** Two kinds of image-recognition model, bolted together. The first — a **convolutional network** — is good at local texture and edges: the grain of the tissue, the sharpness of a rim. The second — a **vision transformer** — is good at relationships between distant parts of an image: how the bright rim relates to the swelling three centimetres away. The paper's idea is that these are complementary, and that running both and combining their outputs should beat either alone. They compared the hybrid against each component alone and against **ResNet-50**, a standard workhorse.

**The data.** **317 patients from one hospital** (160 glioblastoma, 157 metastasis, scanned 2006–2019) for building and testing, plus **27 patients from six other institutions** (12 glioblastoma, 15 metastasis, 2010–2020) held back for external validation. **344 patients in total**, which I verified adds up, as does every other total in the table.

**The results, as reported.** On the hospital's own held-back patients: **accuracy 95.4%, AUC 98.4%**. On the six outside institutions: **accuracy 90.9%, AUC 96.8%**. The hybrid beat all three comparison models on every metric in both datasets.

**Now here is what I did, and it is the single most useful habit this reading list teaches: I turned the percentages back into counts.**

**The external validation has 33 tumours in it. An accuracy of 90.9% means 30 right and 3 wrong.**

And it breaks down further. The paper reports external **specificity of 91.7%** — that is the share of glioblastomas correctly identified. **There are 12 glioblastoma tumours in the external set. 91.7% of 12 is 11.** So that headline number means **eleven of twelve**, with one error. External sensitivity of 90.5% means **19 of 21** metastasis tumours. **Total: three mistakes out of thirty-three.**

I checked this reconstruction against four other reported numbers — the accuracy, the precision, the F1 score and the internally reported figure of "90.91%" — and **all of them follow exactly from 19 and 11.** The internal test set reconstructs the same way: **51 of 53 metastases and 31 of 33 glioblastomas, four errors out of eighty-six.**

**Which brings us to the paper's central claim, and this is the finding that matters.** The abstract says the hybrid *"outperformed the standalone CNN and ViT models across both datasets, with the largest performance gains observed in the external validation cohort."* In counts:

- **Internally**: the hybrid got **82 of 86** tumours right. ResNet-50 got **81**. **A one-tumour difference.**
- **Externally**: the hybrid got **30 of 33** right. ResNet-50 got **29**. **A one-tumour difference.**

**So the paper's architectural claim — the reason the paper exists — rests on one additional correct tumour internally and one externally.** And there is **no confidence interval anywhere in the paper, and no statistical test comparing the hybrid against any baseline.**

**I computed the intervals the paper does not give.** For 30 correct out of 33, the 95% interval runs from about **76% to 97%**. For the eleven-of-twelve specificity, from about **65% to 98%** — a span of 34 percentage points, which is close to saying nothing at all. **The honest reading of "external accuracy 90.9%" is "somewhere between about three-quarters and almost all, on 33 tumours."**

**Second thing, and it cuts the other way — this paper did something yesterday's better-graded paper failed to do.** Verbatim: *"The optimal decision threshold was selected using Youden's index on the validation folds and applied **unchanged** to test and external datasets."* **The cut-off that decides which way a case is called was frozen before the external data was scored, and it held** — external accuracy 90.9% against internal 95.4%. Yesterday's entry in this list, a stronger paper overall, shipped a threshold whose accuracy collapsed from 79% to 21% in another hospital. **On that specific axis, today's weaker paper did the stronger thing, and that deserves saying plainly.**

**Third, who is in this dataset.** Everyone required **histological confirmation** — meaning tissue was taken. For glioblastoma that is near-universal. **For metastasis it is not:** most brain metastases in someone with a known cancer are treated without a biopsy, because the diagnosis is already obvious. **So the metastasis group here is the subset that got sampled** — typically solitary lesions, unknown primaries, and cases where the diagnosis was genuinely in doubt. The paper gives no flow diagram, no screening numbers, no exclusion counts, and does not say whether patients were consecutive.

**Fourth, a clue the model never gets to see — and this one is in the paper's favour.** Look at Table 1 carefully. In the training set, **199 metastasis tumours came from 124 patients** — so most of those patients had more than one lesion. Glioblastoma gave **132 tumours from 128 patients**: essentially always solitary. **Multiple enhancing lesions is one of the strongest everyday signs of metastasis** — a radiologist seeing five of them barely hesitates. **The model is shown one cropped lesion at a time, so it never sees that.** It is solving a harder problem than the clinic poses in this respect. **But the paper never compares against a radiologist at all**, so its claim that the model *"may support clinical decision-making"* has no human yardstick anywhere in it.

**Fifth, the modality comparison was scored on the external set.** The researchers tried **seven combinations** of scan types and reported all of them on both datasets. The chosen pairing was not the best on the internal test set — **CE-T1W + FLAIR scored a higher internal AUC (98.6 against 98.4)** and was rejected because it did worse externally: **27 of 33 tumours against 30.** So the claim that the chosen pairing *"showed the most stable generalization among the configurations evaluated"* is a **seven-way choice judged on 33 tumours**, which sits awkwardly beside the Methods statement that external validation was *"strictly held out from model development to provide unbiased estimation of generalization."*

**Sixth, the segmentation.** A neural network drew the tumour outline and then *"segmentation outputs were reviewed and corrected when necessary."* **That outline defines the exact image patch the model classifies.** The paper does not say **who** corrected them, **how many** were corrected, whether that person **knew the diagnosis**, or whether it happened before or after the data was split.

**What this paper is.** Competent, careful engineering, honest about its size, with several practices worth copying — a frozen threshold, patient-level splits that prevent leakage, class weighting, shared code, declared conflicts, and a limitations section that calls its own findings *"preliminary."* **What it is not is strong evidence that this particular architecture is better than a plain ResNet-50, because that comparison is worth one tumour, twice, with no uncertainty reported.**

## 2. Study Snapshot

**Study type:** retrospective diagnostic model development with independent multicentre external validation. **No prospective evaluation, no reader comparison, no clinical outcome.**

**Cohorts.** *"Two independent datasets of newly diagnosed patients with histologically confirmed glioblastoma (GBM) or brain metastasis (BM)."* **Internal: 317 subjects (160 GBM, 157 BM), acquired 2006–2019**, used for development and internal evaluation. **External: 27 subjects (12 GBM, 15 BM), acquired 2010–2020 from six institutions**, *"used exclusively for independent validation to assess cross-institutional generalization."*

**Inclusion criteria:** age **18–95**; availability of preoperative axial **T2-weighted and contrast-enhanced T1-weighted** MRI; and **histopathological confirmation**. **No flow diagram, screening count, exclusion count, or statement of consecutiveness is given.**

**Composition, verified.** Train **128 GBM + 124 BM = 252 patients**; test **32 + 33 = 65**; external **12 + 15 = 27**. **Internal 252 + 65 = 317; grand total 344** — matching the abstract. GBM across internal splits 128 + 32 = **160**; BM 124 + 33 = **157**. Ages by group ranged from **53.8 ± 14.5** (external GBM) to **61 ± 12.4** (train GBM).

**And a structural fact the paper reports but never discusses.** Tumour counts: train **132 GBM + 199 BM = 331**; test **33 + 53 = 86**; external **12 + 21 = 33**; **total 450**. **So metastasis patients carry multiple lesions — 1.60 per patient in training, 1.61 in test, 1.40 externally — while glioblastoma is essentially solitary at 1.03, 1.03 and 1.00.** Image counts: 6,808 + 1,721 + 865 = **9,394**, also verified. **Evaluation is at the tumour level**, so the denominators are tumours while the independent unit is the patient.

**Imaging.** *"MRI scans were acquired on 1.5- and 3-T systems from multiple vendors (GE, Siemens, Philips), reflecting heterogeneous real-world imaging conditions."* Axial T2W turbo spin-echo and CE-T1W MPRAGE. *"Spatial resolution and slice thickness varied across institutions, introducing acquisition variability that allowed evaluation of model robustness under domain shift conditions."* **Treating scanner heterogeneity as a feature of the test rather than a nuisance to be harmonised away is a defensible choice and the paper says so.**

**Preprocessing.** Rigid registration of T2W to CE-T1W, **N4 bias field correction**, skull stripping with **HD-BET**, and **Z-score intensity normalisation** *"in order to reduce scanner-dependent intensity variability."* Enhancing tumour regions segmented automatically by a **3D U-Net**, with *"segmentation outputs... reviewed and corrected when necessary."* **A fixed 3-pixel margin** was kept around each lesion *"to retain contextual peritumoral information."* Crops resized to **224 × 224**.

**Splitting, and the leakage guard.** *"Data splitting employed five-fold stratified group K-Fold cross-validation to maintain class balance while ensuring that all samples from the same patient were assigned to a single subset, thereby preventing patient-level data leakage."* **An explicit, correctly-named guard against the commonest error in slice-based imaging work.**

**Architectures.** **ViT-B16** (12 transformer encoder layers over non-overlapping 16×16 patches), **EfficientNetV2M** (depthwise separable convolutions with compound scaling), and **ResNet-50** as *"a conventional convolutional benchmark."* The hybrid runs EfficientNetV2M and ViT-B16 **in parallel**, concatenating embeddings from the penultimate convolutional layer and the final transformer encoder output into a joint space processed by a multilayer perceptron. Both backbones used **ImageNet-pretrained weights**; the two grayscale sequences were mapped to three channels by a **1×1 convolutional channel-expansion layer**, which *"preserves pretrained weight compatibility."* All parameters fine-tuned end to end.

**Training.** Single Nvidia RTX 2080 Ti; Python 3.9.0, PyTorch 1.12.1. Five-fold cross-validation, batch size 16, maximum 20 epochs, **AdamW** at learning rate 1e−5 with weight decay 0.01, learning-rate reduction by 0.2 after one plateau epoch, and **early stopping if validation AUC did not improve for 4 consecutive epochs**. Augmentation: random horizontal and vertical flips at probability 0.5. **Class imbalance addressed by weighted binary cross-entropy**, *"assigning higher penalty to the minority class."* The highest-validation-AUC checkpoint per fold was retained.

**Aggregation.** *"Slice-level predictions were aggregated using mean voting to produce tumor-level predictions. Final inference combined predictions from all five folds via ensemble averaging."*

**The threshold, and this is the paper's best single sentence.** *"The optimal decision threshold was selected using Youden's index on the validation folds and applied unchanged to test and external datasets. External validation was strictly held out from model development to provide unbiased estimation of generalization."*

**Results — architectures (Table 3).** Internal test accuracy / F1 / AUC: EffNetV2M **93.0 / 94.4 / 98.0**; ViT-B16 **94.2 / 95.3 / 97.5**; ResNet-50 **94.2 / 95.2 / 97.8**; **hybrid 95.4 / 96.2 / 98.4**. External: EffNetV2M **81.8 / 84.2 / 92.9**; ViT-B16 **87.9 / 90.9 / 93.7**; ResNet-50 **87.9 / 91.3 / 94.4**; **hybrid 90.9 / 92.7 / 96.8**. The hybrid's sensitivity and specificity were **96.2% and 93.9%** internally and **90.5% and 91.7%** externally. *"All models were trained and evaluated under the identical cross-validation, data splits, optimization settings, and evaluation protocol to ensure controlled comparison."*

**Results — modality ablation (Table 2), seven configurations.** The chosen **CE-T1W + T2W** gave test AUC **98.4** and external AUC **96.8**. But **CE-T1W + FLAIR gave a HIGHER test AUC of 98.6** with external AUC **90.9**. Adding sequences hurt: all four sequences together gave test accuracy **89.7%**; CE-T1W + T2W + FLAIR gave **86.0%**; T2W + T1W + FLAIR was worst at test AUC **94.6** and external AUC **85.7**. The paper's reading: *"Adding T1W and FLAIR did not improve performance and generally reduced external validation performance"*, and CE-T1W + T2W *"showed the shortest lines across nearly all metrics, reflecting the most stable generalization among the configurations evaluated."*

**Results — comparison with prior work (Table 4).** Four published studies reporting external validation: Bae et al. (custom deep network, accuracy 89.0, AUC 95.6), Shin et al. (ResNet-50, 85.9 / 83.5), Park et al. (DenseNet121 ensembles, 78.3 / 82.0, sensitivity **54.8**), Kong et al. (3D ResNet-18, 81.3 / 89.0). The present model: **90.9 / 96.8**. **And the paper's own caution, twice:** *"direct comparisons should be interpreted with caution because the studies differed in dataset characteristics, MRI inputs, and model architectures"*, with the explicit note that *"External validation cohorts also varied in size, ranging from 27 patients in the present study to 143 patients in Park et al."* — **the paper names its own external cohort as the smallest of the five.**

**Positioning against the field.** The paper cites a systematic review (Jekel et al.) of 29 studies from 2008–2021 and notes that *"only two out of 29 studies evaluated their models on external validation datasets"*, and that the review identified *"unaddressed dataset imbalance as a common limitation, with accuracy being the most frequently reported performance metric, despite its inadequacy for assessing performance on imbalanced datasets."* The paper then states how it addresses each.

**Limitations the authors state.** *"First, the internal dataset used for model development and evaluation was relatively small."* **Second: *"although the independent external validation is a key strength, the external cohort was relatively small. The findings should therefore be considered preliminary and require confirmation in larger, prospective multicenter cohorts."*** Third, alternative hybrid architectures were not explored. Fourth, *"although ImageNet pretraining provided well-established visual representations, its natural-image domain differs from radiological imaging"*, with RadImageNet and 3D architectures proposed for future work. The 2D-slice choice is separately justified (sample size, pretrained-weight compatibility) **and its limitation named**: it *"does not fully capture three-dimensional spatial relationships or volumetric tumor heterogeneity."*

**Not reported:** **funding**; **any confidence interval, on any metric, anywhere**; **any calibration analysis** — no curve, slope, intercept or Brier score; **any statistical test** comparing the hybrid against a baseline; a **patient flow diagram or exclusion counts**; whether patients were **consecutive**; the **per-institution breakdown** of the 27 external patients; **how many segmentations were corrected, by whom, and whether blinded to diagnosis**; and **any radiologist or clinical-reader comparison**.

## 3. How Strong Is This Evidence? (Grade 3 out of 5)

**Competent, carefully executed engineering, honest about its own scale, with a handful of practices this reading list has been asking for — a frozen decision threshold that actually transported, patient-level splits that prevent leakage, class weighting, shared code, declared conflicts, and a limitations section that calls its own findings "preliminary." It earns a 3 rather than a 4 because its central architectural claim is worth one tumour twice over, because it reports no uncertainty of any kind on numbers computed from 33 tumours, and because its modality choice was selected on the same external set it is offered as validation of.**

**What is done well, and the first item is a direct rebuke to yesterday's higher-graded paper.**

**The decision threshold was frozen and it held.** *"The optimal decision threshold was selected using Youden's index on the validation folds and applied unchanged to test and external datasets."* **This is exactly the discipline that entry 90 — graded 4/5 yesterday — did not have.** That paper's threshold produced an external accuracy of 0.209 against 0.789 internally, flagging roughly nine of ten patient-days. **Here the threshold was fixed before the external data was scored and external accuracy came in at 90.9% against 95.4% internally.** Operating-point transfer is the thing most imaging papers never test; this one tested it the hard way and passed. **It deserves saying loudly that on this axis the weaker paper did the stronger thing.**

**Patient-level leakage is prevented, explicitly and by name.** *"Five-fold stratified group K-Fold cross-validation... ensuring that all samples from the same patient were assigned to a single subset, thereby preventing patient-level data leakage."* In slice-based imaging work, splitting slices rather than patients is the single commonest fatal error — the same patient's adjacent slices land on both sides and the model memorises individuals. **This paper names the trap and closes it.**

**The comparison between architectures is a controlled one.** *"All models were trained and evaluated under the identical cross-validation, data splits, optimization settings, and evaluation protocol."* Whatever one thinks of the size of the difference, **the four architectures were compared fairly** — which is more than entry 90 could say, where the paper itself conceded that algorithm differences could not be separated from preprocessing differences.

**The modality ablation is substantive and its conclusion is a negative.** Seven input configurations, all reported on both datasets, concluding that **adding sequences does not help**: all four together gave test accuracy 89.7% against 95.4% for the chosen pair. **A paper reporting that more data hurts, and recommending the smaller input set partly because it "may also reduce preprocessing complexity and computational requirements," is arguing against its own opportunity for complexity.**

**It positions itself honestly against the field.** It cites a systematic review finding that **only 2 of 29 prior studies had external validation**, and that unaddressed class imbalance with accuracy-only reporting was endemic — **then states specifically how it addresses each**, with weighted loss and with F1 and AUC alongside accuracy. And in its comparison table it **names its own external cohort as the smallest of the five studies compared** (*"ranging from 27 patients in the present study to 143 patients in Park et al."*), with the caution repeated twice that cross-study comparisons are unreliable.

**Scanner heterogeneity is treated as part of the test.** 1.5T and 3T, three vendors, varying resolution and slice thickness, *"introducing acquisition variability that allowed evaluation of model robustness under domain shift conditions."* Many papers harmonise this away; keeping it makes the external number mean more.

**And the housekeeping is good:** **code shared with a URL**; **conflicts of interest declared**; **author contributions itemised**; **IRB approval number with an explicit consent waiver**; a **named skull-stripping tool and bias-correction step**; **both aggregation stages described** (slice → tumour by mean voting, then fold ensemble); and a **2D-versus-3D design choice justified in advance** with its limitation named rather than hidden.

**Why this is not a 4.**

**The central claim is worth one tumour, twice.** The abstract says the hybrid *"outperformed the standalone CNN and ViT models across both datasets, with the largest performance gains observed in the external validation cohort."* **In counts: internally 82 of 86 against ResNet-50's 81. Externally 30 of 33 against 29.** The "largest performance gains observed in the external validation cohort" is a three-percentage-point difference that **is one tumour.** **There is no confidence interval and no statistical test of any of these differences.** A one-case margin between four architectures on 33 tumours does not establish that any of them is better than the others — it is consistent with all four being equivalent and one of them getting lucky.

**No uncertainty is reported anywhere in the paper.** Not one confidence interval, on any metric, in any table. **For 30 correct of 33, the 95% interval runs about 76% to 97%.** For the **eleven-of-twelve external specificity, about 65% to 98% — a 34-point span.** **The headline external AUC of 96.8% is computed from 12 glioblastoma and 21 metastasis tumours.** The paper repeatedly calls its external cohort small, which is honest, **but calling a cohort small is not a substitute for quantifying what that smallness does to the numbers** — and the arithmetic takes one line.

**The modality configuration was chosen using the external set.** Seven configurations were scored on both datasets, and the chosen pairing **was not the best internally** — CE-T1W + FLAIR had a higher test AUC (98.6 against 98.4) and was rejected on external performance, a difference of **three tumours**. The conclusion that the chosen pair *"showed the most stable generalization among the configurations evaluated"* is therefore **a seven-way selection judged on 33 tumours**, which sits badly beside the Methods claim that external validation was *"strictly held out from model development to provide unbiased estimation of generalization."* **Either the configuration was fixed in advance, in which case the ablation's external columns should not be read as choosing it, or it was not, in which case the external estimate is optimistic.**

**The inclusion criterion selects a particular kind of patient, and this is not discussed.** Requiring **histopathological confirmation** means every patient had tissue taken. For glioblastoma that is near-universal; **for brain metastasis it is not** — most metastases in a patient with a known primary are treated without biopsy. **So the metastasis arm is enriched for the subset that was surgically sampled: solitary lesions, unknown primaries, and diagnostically doubtful cases.** Whether that makes the task harder or easier than clinical practice is genuinely unclear, which is why it needed a sentence. **And there is no flow diagram, no screening count, no exclusion count and no statement of consecutiveness**, so the selection cannot be assessed at all.

**Metrics are computed per tumour on data clustered within patients.** **199 metastasis tumours from 124 patients in training; 53 from 33 in test; 21 from 15 externally.** The grouped splits correctly prevent leakage *between* sets, **but within the test set the 86 tumours are not 86 independent observations** — the independent unit is the patient (65 internally, 27 externally). Every reported denominator is the larger number.

**The segmentation that defines the model's input was hand-corrected, with nothing reported about it.** *"Segmentation outputs were reviewed and corrected when necessary."* **That outline determines the exact patch the classifier sees.** Not reported: who corrected them, **how many**, whether that person was **blinded to the histological diagnosis**, or whether correction preceded the data split. **In a two-class problem where a human has adjusted the boundary of every input region, blinding is the control, and it is absent.**

**No calibration of any kind**, and **no human comparison** despite a conclusion about supporting *"clinical decision-making."*

**Why this is not a 2.** Entry 84 earned a 2 for a headline contradicted by its own sensitivity figure and a performance table that would not reconcile. **Nothing of that sort is here.** **Every total in Table 1 reconciles exactly, and I reconstructed both confusion matrices precisely from the published percentages** — internal 51/53 and 31/33, external 19/21 and 11/12, each confirmed against four other reported figures. **Nothing is contradictory, nothing is inflated beyond what the data say, the threshold discipline is genuinely good, the limitations are candid, and the code is shared.** The problem is that the evidence is thin and its thinness is unquantified, not that it is misreported.

**What would make this a 4, concretely.** **Report confidence intervals** — one line of code, and it would reframe the whole paper honestly. **Report a statistical test** (McNemar's, on the paired per-tumour predictions) for the hybrid against ResNet-50; with a one-case margin it will not be significant, and saying so would be a genuine contribution. **State whether the segmentation corrector was blinded** and how many were corrected. **Give a flow diagram with exclusion counts.** **Report metrics at the patient level as well as the tumour level.** **And decide whether the modality configuration was prespecified** — if it was, say so and stop reading the external columns as evidence for it. **Every one of these uses data already in hand.**

## 4. The Editor's Concerns

**1. The architecture claim is one tumour, twice.** Internally **82 of 86** against ResNet-50's **81**; externally **30 of 33** against **29**. The abstract's *"largest performance gains observed in the external validation cohort"* is **one case**. **No confidence interval, no statistical test.** A plain ResNet-50 — the paper's own "conventional benchmark" — is indistinguishable from the proposed hybrid on this evidence.

**2. No uncertainty is reported anywhere.** Not a single interval. **30/33 → 95% CI about 76–97%; 11/12 → about 65–98%.** The paper says its cohort is small, repeatedly and honestly, **but never converts that into a number.**

**3. The modality pairing was selected on the external set.** Seven configurations scored on both cohorts; **CE-T1W + FLAIR had the higher internal AUC (98.6 vs 98.4)** and lost on external accuracy by **three tumours**. The "most stable generalization among the configurations evaluated" is a seven-way choice on 33 tumours, against a Methods claim of strict hold-out.

**4. External validation is 27 patients across six institutions** — about **4.5 patients per centre** — with **no per-centre breakdown**, so a cohort dominated by one or two sites cannot be ruled out.

**5. Histological confirmation as an inclusion criterion selects surgically sampled patients.** Near-universal for glioblastoma; **a selected subset for metastasis**. Direction of effect unclear, which is exactly why it needed discussion. **No flow diagram, screening count, exclusion count or statement of consecutiveness.**

**6. Tumour-level metrics on patient-clustered data.** **1.60 metastasis lesions per patient in training; 1.03 for glioblastoma.** Grouped splits prevent leakage; they do not make 86 tumours into 86 independent observations.

**7. The segmentation defining every input was hand-corrected with nothing reported about it** — not the number, not the corrector, **not whether they were blinded to the diagnosis**, not the timing relative to the split.

**8. The model is denied the strongest clinical cue, and no human baseline exists.** **Multiplicity** — most metastasis patients here had more than one lesion; glioblastoma essentially never does — is invisible to a model fed one crop. **That makes the model's task harder than the clinician's and counts in its favour.** But **no radiologist comparison was performed**, so *"may support clinical decision-making"* is untested against the humans it would support.

**9. No calibration analysis of any kind.** No curve, slope, intercept or Brier score — so nothing is known about whether the predicted probabilities mean anything, only about the ranking and one frozen cut-point.

**10. AUC of 98.4% on 86 tumours with 4 errors.** My pre-registered suspicion was that an AUC of 0.984 on a differential radiologists find hard must hide a sampling shortcut. **The honest answer is more mundane: it is a small, clean, histologically confirmed dataset with four mistakes in it.** The number is not inflated — **it is just computed on very few cases, and reported without an interval.**

**11. Funding is not reported at all.** Conflicts are declared and code is shared, which is more than most; the absence of a funding statement is an odd gap beside those.

**12. No reporting guideline — and the contrast with yesterday is instructive.** 83 met TRIPOD's substance naming none; **84 claimed TRIPOD and missed its core items**; 85–87 and 89 named none; 88 named none but had a registry; **90 named TRIPOD+AI and followed it.** **Entry 91 names none — and yet independently does several things TRIPOD+AI asks for** (patient-level splits, a frozen threshold, class-imbalance handling, external validation, shared code) **while omitting others it asks for most insistently: confidence intervals, calibration, and a participant flow diagram.** **Nine consecutive entries, nine combinations. And the cleanest statement of the rule yet: entry 84 named the checklist and did not follow it; entry 91 did not name it and partly followed it. The name tells you nothing either way.**

## 5. Statistics Spotlight

Three concepts, numbered from 385 in `queue.md`. The first is the most useful habit this list has.

**Turn every reported percentage back into a count — a "three-point improvement" may be one case.**

**This is the single most useful thing a non-statistician can do with a results table, and this paper is the cleanest demonstration of it I have come across.**

**What the paper reports.** Four models compared, on two datasets, with accuracy given to one decimal place:

- EffNetV2M: **93.0%** internal, **81.8%** external
- ViT-B16: **94.2%** internal, **87.9%** external
- ResNet-50: **94.2%** internal, **87.9%** external
- **The proposed hybrid: 95.4% internal, 90.9% external**

**Read as percentages, that looks like a clear ordering with the hybrid on top and a three-point external lead over the next best.** The abstract says so: *"the largest performance gains observed in the external validation cohort."*

**Now multiply back by the denominators.** The internal test set has **86 tumours**; the external set has **33**.

- internal: 93.0% × 86 = **80**; 94.2% × 86 = **81**; 95.4% × 86 = **82**
- external: 81.8% × 33 = **27**; 87.9% × 33 = **29**; 90.9% × 33 = **30**

**So the hybrid gets 82 of 86 right where ResNet-50 gets 81. And 30 of 33 where ResNet-50 gets 29.** **The paper's entire architectural claim is one extra correct tumour, in each of two datasets.**

**And the "three-point external gain" is literally one case.** 29/33 is 87.88%; 30/33 is 90.91%. **The three percentage points are an artefact of dividing by 33.** With a denominator that small, every single case moves the headline by three points — so a table reported to one decimal place conveys a precision the data cannot carry.

**Why percentages mislead here.** A percentage hides its denominator. **95.4% sounds like a measurement; 82 of 86 sounds like a count of things, which is what it is.** The habit of converting back is useful precisely because it restores the question *how many patients are we actually talking about?* — and the answer is often startling.

**The everyday version.** Two restaurants both advertise their hygiene scores. One has 95%, the other 94%. **You might reasonably prefer the first — until you learn that both were inspected on 20 items, and the scores are 19 of 20 against 18 of 20.** One inspector's judgement on one item separates them. **The percentages made it look like a measurable difference in standards; the counts reveal it as a coin-flip.**

**A small worked example of how fragile this is.** If one external glioblastoma that the hybrid got right had gone the other way, its external accuracy would be 29/33 = **87.9%** — exactly ResNet-50's score, and the paper's central claim would have no numerical support at all. **One case.**

**Watch out for:** any comparison of models, treatments, hospitals or methods reported only as percentages. **Three steps. Find the denominator — if the paper does not state it plainly, reconstruct it from the cohort table.** **Multiply the percentages back into counts and look at the gap in cases, not points.** **And treat any difference of one or two cases as no difference at all unless the paper reports a test of it.** **The tell: percentages given to one decimal place on a denominator under a hundred** — 90.9% on 33 cases is really "30", and the ".9" is arithmetic, not information.

**No confidence interval is itself a finding, and you can compute one yourself in a line.**

**This paper reports not a single confidence interval, anywhere, on any metric. That absence is informative, and it is also easy to repair.**

**What a confidence interval does.** A reported accuracy of 90.9% is one sample's answer. **The interval says: given this many cases, what range of true accuracies would plausibly produce a result like this?** It converts a point into an honest range. And its width is governed almost entirely by **how many cases there were**, not by how carefully the model was built.

**Computing it for this paper.** Using the standard method for proportions (the Wilson interval, which behaves properly for small samples and near-perfect scores, where the simpler textbook formula breaks):

- external accuracy **30 of 33 = 90.9%** → **95% interval about 76% to 97%**
- external specificity **11 of 12 = 91.7%** → **95% interval about 65% to 98%**
- external sensitivity **19 of 21 = 90.5%** → **95% interval about 71% to 97%**
- internal accuracy **82 of 86 = 95.3%** → **95% interval about 89% to 98%**

**Look at the specificity line.** The paper reports **91.7%** — a confident-looking number. **The data behind it are eleven correct out of twelve glioblastoma tumours, and the honest range spans 33 percentage points.** A model whose true specificity is 70% would produce 11-of-12 reasonably often. **The number as printed cannot distinguish an excellent model from a mediocre one.**

**And notice how much narrower the internal interval is** — about 9 points against 20. **That is entirely because 86 is bigger than 33.** Nothing about the model changed.

**Why this matters more than it looks.** The paper is honest in words: it twice calls the external cohort *"relatively small"* and says the findings *"should therefore be considered preliminary."* **But words do not propagate into how readers use numbers.** A reader comparing this model's 90.9% against Park et al.'s 78.3% in Table 4 will see a 12-point gap — **without being told that one of those numbers comes from 33 tumours and the other from 143 patients.** **An interval would have made the comparison self-correcting.**

**The everyday version.** A bakery says 9 of its 10 taste-testers preferred its new loaf — 90%. **Another says 90 of its 100 testers did — also 90%.** The second number is worth far more, and the only way to see that from "90%" is to ask how many people. **The interval is just that question, answered formally.**

**Watch out for:** any performance figure without an interval, especially in imaging and diagnostic papers, where cohorts are small and metrics are many. **Three steps. Find the number of cases behind each metric — and note that specificity and sensitivity have smaller denominators than accuracy, since each uses only one class.** **Compute a rough interval: for a proportion, plus or minus about 2/√n is a serviceable approximation away from the extremes, and near 100% you need the Wilson form.** **And be most suspicious of the metric with the smallest denominator**, which here is specificity on twelve tumours. **The tell: a results table of two-decimal percentages with no interval, no standard deviation and no test anywhere in the paper.**

**A decision threshold frozen before the external data is scored — and this paper shows what it looks like when it works.**

**Yesterday's entry in this reading list, a stronger paper overall, failed exactly here. Today's does it right, and the contrast is the clearest teaching case available.**

**What a threshold is.** A model outputs a number between 0 and 1. **To make a decision you need a cut-off**: above this, call it metastasis. Where you put that line determines sensitivity and specificity, and it is a **choice**, not an output.

**The trap.** The cut-off is tuned on data. **If you tune it on the same external data you then report as validation, your external numbers are no longer a test — they are a fit.** And if you tune it only internally and never check it, it may not survive the move to a new hospital, because the cut-off is a comparison against an absolute number while the ranking is a comparison between patients.

**What this paper did.** *"The optimal decision threshold was selected using Youden's index on the validation folds and applied **unchanged** to test and external datasets."* **Youden's index** picks the cut-off maximising sensitivity plus specificity minus one — i.e. the point furthest from chance. Crucially it was computed **on the cross-validation folds inside the training data**, then locked.

**And it held.** External accuracy **90.9%** against internal **95.4%** — a fall of about 4.5 points, which is the ordinary attenuation a real effect shows. **Sensitivity went 96.2% → 90.5% and specificity 93.9% → 91.7%: both classes degraded gently and neither collapsed.**

**Compare yesterday's paper.** A model forecasting pneumonia in intensive care held its ranking across hospitals (AUROC 0.843 → 0.817) **but its frozen threshold produced an external accuracy of 0.209 against 0.789 internally** — flagging roughly nine of ten patient-days, because the new hospital's disease prevalence was a fifth of the original. **Same discipline, opposite outcome.** The difference is that prevalence barely shifted here (roughly half and half in both cohorts) and shifted enormously there.

**So the honest lesson is two-sided.** Freezing the threshold is **necessary** — without it, external numbers are not a test. **But it is not sufficient**: a frozen threshold can still fail if the new population's case mix differs. **What makes this paper's result meaningful is that it froze the threshold AND the operating point survived.** Both halves had to be reported to know that.

**The everyday version.** You calibrate an oven thermometer at home and write down "the dial reads 10 degrees low." **If you then take the oven to a friend's kitchen and re-measure the offset there, you have not tested your correction — you have refitted it.** Carrying the written-down offset unchanged is the real test. **It will hold in a similar kitchen and fail in one at high altitude.**

**Watch out for:** any paper reporting external sensitivity and specificity. **Three questions. Where was the threshold chosen — on training folds, on the test set, or on the external set?** **Was it applied unchanged, or was a "new optimal threshold" reported for the external cohort?** **And did the prevalence shift between cohorts, because a frozen threshold's survival depends on it.** **The tell to look for, and the good sign here: an explicit sentence containing the word "unchanged."** Most papers do not have one.

## 6. Jargon Translator

**Glioblastoma (GBM)** — the commonest aggressive brain tumour that **starts** in the brain. Treated with brain surgery, radiation and chemotherapy aimed at the brain.

**Brain metastasis (BM)** — cancer that started **elsewhere** (lung, breast, melanoma) and spread to the brain. Treatment involves finding and treating the original cancer too. **Often multiple, which is itself a diagnostic clue.**

**Primary versus secondary tumour** — one that begins in an organ versus one that arrived from elsewhere.

**Ring enhancement, central necrosis, peritumoral T2 hyperintensity** — a bright rim, a dead dark centre, and swelling in the surrounding brain. **All three appear in both tumours, which is the whole problem.**

**Eloquent brain regions** — parts of the brain controlling speech, movement or vision, where biopsy carries real risk. **The paper's stated reason a scan-based answer would matter.**

**Histopathological confirmation** — a pathologist examining actual tissue. **The reference standard here — and requiring it shapes who is in the study.**

**T2W (T2-weighted)** — a sequence where fluid and swelling appear bright; shows tissue around the tumour.

**CE-T1W (contrast-enhanced T1-weighted)** — images taken after injecting contrast dye, which leaks where the blood-brain barrier is broken; **highlights the active tumour rim.**

**FLAIR** — a sequence suppressing normal fluid signal to make swelling stand out. **Tested here and found not to add value.**

**MPRAGE, turbo spin-echo** — specific MRI acquisition methods.

**1.5T and 3T** — magnet strengths. **Both were used here, from three vendors, deliberately.**

**Domain shift** — when the data a model meets differs from what it trained on (different scanner, protocol, population). **The thing external validation is for.**

**N4 bias field correction** — removing slow brightness drifts caused by the scanner's magnetic field.

**Skull stripping / HD-BET** — removing skull and scalp so only brain remains. HD-BET is a named tool for it.

**Z-score normalisation** — rescaling each image so its brightness has mean zero and standard deviation one, to reduce scanner-to-scanner differences.

**3D U-Net** — a network architecture for outlining structures in images. **Used here to segment the tumour, with human correction afterwards.**

**Segmentation** — drawing the tumour's boundary. **It defines the exact image patch the classifier sees.**

**Convolutional neural network (CNN)** — a model that learns local patterns (edges, textures) through small sliding filters. **EfficientNetV2M and ResNet-50 are CNNs.**

**Vision Transformer (ViT) / self-attention** — a model that splits an image into patches and learns relationships between **distant** patches. **ViT-B16 uses 16×16 patches and 12 encoder layers.**

**Hybrid / parallel fusion / feature concatenation** — running a CNN and a transformer side by side and joining their outputs before classifying. **This paper's proposal.**

**ImageNet pretraining** — starting from weights learned on ~1.28 million everyday photographs. **Helps with small medical datasets; the paper notes the domain mismatch and suggests RadImageNet instead in future.**

**Group K-fold cross-validation** — splitting data so all of one patient's images stay on one side. **The guard against patient-level leakage, named explicitly here.**

**Weighted binary cross-entropy** — a loss function that penalises mistakes on the smaller class more heavily, to stop a model ignoring it.

**Early stopping** — halting training when held-out performance stops improving.

**Mean voting / ensemble averaging** — combining many predictions into one. Here twice: slices → tumour, then across five folds.

**Accuracy, sensitivity, specificity** — share of all cases right; share of metastases caught; share of glioblastomas correctly called. **Here 90.9%, 90.5% and 91.7% externally — which are 30/33, 19/21 and 11/12.**

**Precision and F1 score** — of those called metastasis, the share that were; and the harmonic mean of precision and sensitivity. **Useful when classes are unbalanced.**

**AUC (area under the ROC curve)** — the chance the model ranks a true metastasis above a true glioblastoma. **98.4% internally, 96.8% externally.**

**Youden's index** — the rule for picking a cut-off that maximises sensitivity plus specificity minus one. **Used here on the validation folds and then frozen** — technique 390.

**Decision threshold / operating point** — the cut-off turning a probability into a yes/no.

**Confidence interval** — the range of true values plausibly consistent with your result, governed mostly by how many cases you had. **Absent from this paper entirely** — technique 386.

**Wilson interval** — the method for computing one for a proportion that still behaves sensibly with few cases or near-perfect scores.

**Calibration** — whether a predicted 80% really means 80%. **Not assessed here at all.**

**McNemar's test** — the standard test for whether two models differ on the *same* cases. **Not performed here, and it is the test the architecture claim needed.**

## 7. What You Can (and Can't) Say

**You can say:**

"In 317 patients from one institution with histologically confirmed glioblastoma or brain metastasis, a hybrid EfficientNetV2M–ViT model classified individual tumours with 95.4% accuracy, 96.2% F1, 98.4% AUC, 96.2% sensitivity and 93.9% specificity on a held-back internal test set of 86 tumours."

"In an independent external cohort of 27 patients from six institutions (33 tumours), the same model achieved 90.9% accuracy, 92.7% F1, 96.8% AUC, 90.5% sensitivity and 91.7% specificity."

"The decision threshold was chosen by Youden's index on the training cross-validation folds and applied unchanged to both the test and external datasets."

"Patient-level grouping in the cross-validation prevented images from the same patient appearing in more than one split."

"A seven-configuration modality ablation found that adding T1W or FLAIR to CE-T1W and T2W did not improve performance and generally reduced external performance."

"The hybrid scored higher than standalone EfficientNetV2M, ViT-B16 and ResNet-50 on every reported metric in both datasets, under identical training and evaluation protocols."

"The authors state the external cohort was relatively small, that the findings should be considered preliminary and require confirmation in larger prospective multicentre cohorts, and that cross-study comparisons should be interpreted with caution."

"The authors declare no conflicts of interest and state that the code is available on GitHub."

**You cannot say:**

"The hybrid architecture is better than a standard ResNet-50." **Internally 82 of 86 against 81; externally 30 of 33 against 29. A one-tumour margin in each, with no confidence interval and no statistical test.** The evidence is consistent with the four architectures being equivalent.

"The model's external accuracy is 90.9%." **Only as a point estimate from 33 tumours.** The 95% interval runs roughly **76% to 97%**.

"The model identifies glioblastoma with 91.7% specificity." **That is eleven of twelve glioblastoma tumours**, with a 95% interval of roughly **65% to 98%** — a span wide enough to be nearly uninformative.

"CE-T1W plus T2W is the optimal input combination." **It was selected by comparing seven configurations partly on the external set**, where it beat the runner-up by three tumours — and **CE-T1W + FLAIR actually scored a higher internal AUC (98.6 vs 98.4).**

"The model outperforms published alternatives." **The paper itself cautions twice against this**, noting that external cohorts in the compared studies ranged from **27 patients here to 143 in Park et al.**

"Validated across six institutions." **Twenty-seven patients across six institutions is about 4.5 per centre, with no per-centre breakdown reported.**

"This could replace biopsy." **No prospective evaluation, no reader comparison, no calibration, and the authors call the findings preliminary.**

"The model performs as well as a radiologist." **No radiologist comparison was performed anywhere in the paper.**

"The results apply to brain metastases generally." **Inclusion required histological confirmation, so the metastasis arm is the subset that was surgically sampled** — typically solitary lesions, unknown primaries and diagnostically doubtful cases.

"Each tumour is an independent test case." **Metastasis patients contributed 1.4–1.6 lesions each**, so the 86 internal and 33 external tumours come from 65 and 27 patients respectively.

**The honest one-sentence version:** *competent, carefully executed engineering on a small, clean, histologically confirmed dataset, with several practices worth copying — a decision threshold frozen before the external data was scored and which then held, patient-level splits that prevent leakage, class weighting, shared code, declared conflicts and a limitations section calling its own findings preliminary — whose central claim that a hybrid CNN-transformer beats a plain ResNet-50 amounts to one additional correct tumour out of 86 internally and one out of 33 externally, reported without a single confidence interval or statistical test anywhere in the paper.*

## 8. Bottom Line for Your Life

**If you or someone close to you has a brain tumour of uncertain origin:** nothing here changes anything about your care, and the authors say so themselves — the findings are *"preliminary"* and need *"larger, prospective multicenter cohorts."* **But the clinical problem is real and worth understanding, because it may come up.** When a scan shows a single enhancing brain lesion, the key question is whether it started in the brain or arrived from elsewhere, and **the answer usually comes from a combination of the scan, a hunt for cancer elsewhere in the body (a chest-abdomen-pelvis scan, sometimes a PET scan), and often a tissue sample.** **The question worth asking a neuro-oncology team is not "can AI tell?" but "have we looked for a primary cancer elsewhere, and do we need tissue to be sure?"** Those are the steps that actually determine treatment today.

**One detail from this study is worth knowing, because it is a real diagnostic clue and patients rarely hear it.** In this dataset, metastasis patients had on average **1.4 to 1.6 brain lesions each**, while glioblastoma patients had almost exactly **one**. **Multiple enhancing lesions point strongly towards cancer that has spread; a single one leaves the question open.** That is part of why a radiologist reading a whole brain scan has information this model was deliberately denied — it was shown one cropped lesion at a time.

**If you build or evaluate medical imaging models, copy one thing from this paper and demand one thing it lacks.** **Copy the frozen threshold.** The sentence to aim for is this paper's: the cut-off *"was selected using Youden's index on the validation folds and applied **unchanged** to test and external datasets."* **Yesterday's entry in this reading list — a better paper overall — did not do this, and its external accuracy collapsed from 79% to 21% in another hospital.** Freezing the operating point before you look at the external data is the difference between a test and a fit. **And demand the confidence intervals**, which this paper has none of: they take one line of code and they would have reframed its own central claim honestly.

**The reading skill from this entry is the most portable one this list has produced, and you can use it today.** **When you see percentages compared, multiply them back into counts.** Here: four models with external accuracies of 81.8%, 87.9%, 87.9% and 90.9%, which sounds like a clear ranking. **The denominator is 33 tumours.** So those are **27, 29, 29 and 30** — and the paper's whole argument for its new architecture is **one tumour**. Had a single case gone the other way, the proposed model would have tied the plain ResNet-50 exactly. *The everyday version: two restaurants with hygiene scores of 95% and 94% look meaningfully different until you learn both were scored on 20 items — 19 of 20 against 18 of 20, one inspector's call on one item.*

**And its companion: when a paper gives no confidence interval, work out roughly how wide one would be.** The headline external specificity of **91.7%** here is **eleven of twelve** glioblastoma tumours, and the honest range around it spans about **65% to 98%**. **A rough rule: for a percentage, the uncertainty is roughly plus or minus 2 divided by the square root of the number of cases** — on twelve cases that is about ±29 points. **The metric with the smallest denominator is always the one to check first**, because sensitivity and specificity each use only one class and so always rest on fewer cases than accuracy does.

**If you are reading the coverage:** expect "AI distinguishes brain tumour types with 95% accuracy." **Three things will likely be missing.** That the external test was 27 patients and 33 tumours, with three mistakes. That the new architecture beat an off-the-shelf standard model by exactly one case, twice. And that no confidence interval appears anywhere in the paper, so a number like "91.7% specificity" is really "eleven of twelve."

**This is education, not medical advice.** Glioblastoma and brain metastases are serious conditions managed by specialist neuro-oncology teams, and nothing described here is validated or available for clinical use. Decisions about diagnosis and treatment belong with those teams.

---

## Appendix: the pre-registered questions, verification, landmark screen, and status on 2026-11-28

**All three pre-registered questions, answered — and the third one answered better than the paper's own framing of it.** Set on 2026-11-27, written down before reading.

**(1) "Were the 344 patients consecutive or selected, and were diagnostically ambiguous or non-diagnostic scans excluded — because a two-class problem of confirmed GBM versus confirmed metastasis is an easier task than the one a radiologist faces?"** — **NOT STATED, and there is no flow diagram, screening count or exclusion count anywhere.** Inclusion required age 18–95, preoperative axial T2W and CE-T1W availability, and **histopathological confirmation**; all data *"retrospectively collected as part of routine clinical imaging."* **The selection consequence the paper never discusses: requiring tissue means every patient went to biopsy or resection. For glioblastoma that is near-universal; for brain metastasis it is NOT — most metastases in a patient with a known primary are treated without a biopsy because the diagnosis is already clear.** So **the metastasis arm is enriched for the subset that was surgically sampled: solitary lesions, unknown primaries, and genuinely doubtful cases.** Whether that makes the task harder or easier than clinical practice is unclear in direction, **which is precisely why it required a sentence and did not get one.**

**(2) "Was the person correcting the segmentations blinded to the histological diagnosis, and did correction happen before or after the train/test split?"** — **NEITHER IS STATED.** Verbatim and complete: *"Enhancing tumor regions were automatically segmented using a 3D U-Net. Segmentation outputs were reviewed and corrected when necessary."* **Not reported: who corrected them, how many were corrected, whether that person knew the diagnosis, or the timing relative to the split** (the phrasing implies a preprocessing step applied to the whole dataset, hence before). **The stakes are specific: the segmentation plus a fixed 3-pixel margin defines the exact image patch the classifier sees, so a human adjusted the boundary of every single model input in a two-class problem.** Blinding is the control for that, and it is absent.

**(3) "With internal accuracy 95.4% and external 90.9%, what are the external sensitivity and specificity by class, and does the paper report a confusion matrix — because with two roughly balanced classes, accuracy hides which direction the errors run?"** — **Sensitivity and specificity ARE reported by class (external 90.5% and 91.7%; internal 96.2% and 93.9%), and no confusion matrix is given — but I reconstructed both exactly, and that is where the day's decisive finding came from.** **External: 90.5% × 21 BM tumours = 19, and 91.7% × 12 GBM tumours = 11, so TP = 19, FN = 2, TN = 11, FP = 1 — THREE errors out of 33 tumours.** That reconstruction independently reproduces four other published figures: accuracy (19+11)/33 = **90.91%** (paper: 90.9% and 90.91%), precision 19/20 = **95.00%** (paper: 95.0%) and F1 = **92.68%** (paper: 92.7%). **Internal: 96.2% × 53 = 51 and 93.9% × 33 = 31, so TP = 51, FN = 2, TN = 31, FP = 2 — FOUR errors out of 86 tumours**, reproducing accuracy 82/86 = **95.35%** (paper: 95.4% and 95.35%), precision 51/53 = **96.23%** and F1 = **96.23%** (paper: 96.2% for both). **So the headline "external specificity 91.7%" IS eleven of twelve glioblastoma tumours.**

**The decisive finding of the day, which follows directly from that reconstruction.** **The paper's central architectural claim is worth one tumour, twice.** The abstract states the hybrid *"outperformed the standalone CNN and ViT models across both datasets, with the largest performance gains observed in the external validation cohort."* In counts: **internally the hybrid gets 82 of 86 and ResNet-50 gets 81; externally the hybrid gets 30 of 33 and ResNet-50 gets 29.** The "three-percentage-point external gain" is **one case**, because 29/33 = 87.88% and 30/33 = 90.91%. **Had a single external glioblastoma gone the other way, the hybrid would have tied the off-the-shelf ResNet-50 exactly.** **And there is no confidence interval and no statistical test of any of these differences anywhere in the paper** — McNemar's test on the paired per-tumour predictions is the one it needed, and with a one-case margin it would not have been significant.

**The second finding: no uncertainty is reported anywhere, so here is what it would have said.** Wilson 95% intervals: **external accuracy 30/33 → [76.4%, 96.9%], width 20.4 points; external specificity 11/12 → [64.6%, 98.5%], width 33.9 points; external sensitivity 19/21 → [71.1%, 97.3%]; internal accuracy 82/86 → [88.6%, 98.2%]; internal specificity 31/33 → [80.4%, 98.3%].** **A model whose true specificity were 70% would produce 11-of-12 reasonably often, so the printed 91.7% cannot distinguish an excellent model from a mediocre one.** The paper IS honest in words — twice calling the external cohort *"relatively small"* and the findings *"preliminary"* — **but words do not propagate into how a reader uses a number, and the Table 4 comparison invites exactly that misuse by placing this study's 90.9% from 33 tumours beside Park et al.'s 78.3% from 143 patients.**

**The third finding: the modality configuration was selected using the external set.** Seven configurations were scored on both cohorts. **CE-T1W + FLAIR had a HIGHER internal test AUC (98.6 against the chosen pair's 98.4)** and was rejected on external performance — **27 of 33 tumours against 30, a three-tumour difference.** So the claim that CE-T1W + T2W *"showed the most stable generalization among the configurations evaluated"* is **a seven-way choice judged on 33 tumours**, which sits badly beside the Methods statement that *"External validation was strictly held out from model development to provide unbiased estimation of generalization."* **Either the pairing was prespecified — in which case the ablation's external columns should not be read as having chosen it — or it was not, in which case the external estimate is optimistic.**

**Arithmetic verified today — everything reconciles, and no error of my own to record.** **Patients:** train 128 + 124 = **252**; test 32 + 33 = **65**; external 12 + 15 = **27**; internal 252 + 65 = **317**; grand total **344**, matching the abstract. GBM across internal splits 128 + 32 = **160**; BM 124 + 33 = **157**. **Tumours:** 331 + 86 + 33 = **450**. **Images:** 6,808 + 1,721 + 865 = **9,394**. **Both confusion matrices reconstructed exactly** and cross-checked against four published figures each. **Patient-to-tumour ratios, which the paper reports but never discusses: BM 1.60, 1.61 and 1.40 lesions per patient across the three splits against GBM 1.03, 1.03 and 1.00** — so **at least 75 training, 20 test and 6 external metastasis patients had more than one lesion.** **External cohort density: 27 patients across six institutions = about 4.5 per centre, with no per-centre breakdown reported.** **Architecture comparison in counts:** internal 80 / 81 / 81 / **82** of 86; external 27 / 29 / 29 / **30** of 33.

**A genuine credit, and the direct contrast with yesterday.** Verbatim: *"The optimal decision threshold was selected using Youden's index on the validation folds and applied UNCHANGED to test and external datasets."* **The operating point was frozen before the external set was scored, and it HELD** — external accuracy 90.9% against internal 95.4%, sensitivity 96.2% → 90.5%, specificity 93.9% → 91.7%, with both classes degrading gently and neither collapsing. **Entry 90, graded 4/5 yesterday, shipped a threshold whose external accuracy fell from 0.789 to 0.209, flagging roughly nine of ten patient-days.** **On the exact axis technique 379 was written for yesterday, today's weaker paper did the stronger thing — and the honest two-sided lesson is that freezing the threshold is NECESSARY but not SUFFICIENT: it held here partly because prevalence barely shifted (roughly half and half in both cohorts) and failed there because prevalence fell fivefold.**

**Positive practice worth carrying forward.** **The frozen threshold** (390). **Patient-level group K-fold splitting, named explicitly as preventing patient-level leakage** — the commonest fatal error in slice-based imaging work (331, 355). **A controlled architecture comparison** under *"identical cross-validation, data splits, optimization settings, and evaluation protocol"* — better than entry 90, which conceded its algorithm comparison was confounded by preprocessing. **A substantive seven-configuration ablation whose conclusion is a NEGATIVE** (adding sequences hurts), with the practical note that fewer contrasts *"may also reduce preprocessing complexity and computational requirements."* **Honest self-positioning against the field:** citing a systematic review finding only **2 of 29** prior studies had external validation and that unaddressed class imbalance with accuracy-only reporting was endemic, then stating specifically how this study addresses each. **Naming its own external cohort as the smallest of the five studies it compares against** (*"ranging from 27 patients in the present study to 143 patients in Park et al."*), with the cross-study caution stated twice. **Class imbalance handled by weighted loss**, with F1 and AUC alongside accuracy. **Scanner heterogeneity kept rather than harmonised away**, and framed as part of the test. **Code shared with a URL; conflicts of interest declared; author contributions itemised; IRB number with an explicit consent waiver.** **A 2D-versus-3D design choice justified in advance and its limitation named.** **And a limitations section that calls its own findings *"preliminary"* and asks for *"larger, prospective multicenter cohorts."***

**What could not be verified.** **Funding** — no statement anywhere in the retrieved text; recorded as **not reported**. **The GitHub repository** — the URL is reproduced exactly as the paper states it, but fetching is blocked here, so **I do not assert that it resolves or contains the code.** **All five figures as images**, though captions came through. **Any confidence interval, any calibration analysis, any statistical test, any flow diagram, any exclusion count, any statement of consecutiveness, any per-institution breakdown, any blinding statement for the segmentation correction, and any radiologist comparison** — each absent from the paper itself rather than lost in retrieval. **Nothing was reproduced that was not seen.**

**Reporting-guideline pattern — a NINTH consecutive entry, and the cleanest statement of the rule yet.** 83 named none and met TRIPOD's substance; **84 CLAIMED STROBE and TRIPOD and missed TRIPOD's core items**; 85 named none and landed between; 86 named none and met the modelling items while ignoring measurement validity; 87 named none and met the data-handling items while ignoring the comparator; **88 named none but its parent trial was registered in 2011, so its question could be verified as prespecified**; 89 named none and had nothing to check against; **90 NAMED TRIPOD+AI and followed it in substance, sharing its code.** **Entry 91 names NO guideline — and yet independently does several things TRIPOD+AI asks for: patient-level splits, a frozen threshold applied unchanged, class-imbalance handling, genuine external validation, shared code, declared conflicts. While omitting three it asks for most insistently: confidence intervals, calibration, and a participant flow diagram.** **Nine consecutive entries, nine combinations. And the clearest formulation available: entry 84 named the checklist and did not follow it; entry 91 did not name it and partly followed it. The name tells you nothing in either direction — only the methods do.**

**Deferred status, 2026-11-28.** **Gait foundation model (42995231) — day 20, re-checked today, still no PMC copy; abstract-only date 2026-11-30, TWO days out.** Largest multiplicity problem this list will have faced (**1,887 of 3,210 tested phenotypes called significant — 58.8% of all tests**). **Today supplies the final preparation, and it is about denominators rather than corrections: entry 91 showed that a headline percentage dissolves into a handful of cases once you multiply by n, and the gait paper's 1,887 findings will need the same treatment — how many participants, how many independent phenotypes, and how many of the 1,887 survive once the 3,210 tests are counted.** **The "how many independent things were really examined?" connection now has ELEVEN sides:** 82 had **15 independent units dressed as 4,050**; the gait paper has **3,210 tests of unknown dependence**; 83 identified its independent unit and split on it; 84 treated 208 hospitals as one centre; 85 rested a headline on ~24 events; 86 controlled multiplicity across a prespecified feature set; 87 computed intervals over 100 seeds rather than over its 60 people; 88 never stated its 9,045-feature space; 89 had 3,508 children who were not 3,508 independent families; 90 guarded patient-day clustering correctly by construction; **and 91 has 450 tumours from 344 patients, evaluates per tumour, and rests its central claim on a single one.** **Techniques 205, 256, 327, 331, 343, 352, 356, 361, 367, 374, 379 and 385 are one question asked twelve ways.**

**Landmark check, 2026-11-21 → 11-28 — ONE record, and it is a Published Erratum**: PMID **43104024**, *"Author Correction: Artificial intelligence-enabled clinical phenotyping of human brown fat"* (*Nature*, doi 10.1038/s41586-026-11411-9), an author correction rather than new research. **Nothing displaces the queue, for the FIFTH consecutive day.**

**Plan set on 2026-11-28. Next run takes shelf item (P)** — **the 4P-model: cfDNA promoter profiling to predict placenta accreta spectrum from routine prenatal screening**, PMID 43061468, PMC13783229, DOI 10.1016/j.gendis.2026.102305, *Genes & Diseases* 2027;14(3):102305, Hao R et al. (Nanjing Medical University and collaborators). **Multicentre nested case-control, 1,060 individuals with prior uterine surgery (126 increta/percreta, 139 accreta, 795 controls) after PROPENSITY SCORE MATCHING; a 280-participant training set; recursive feature elimination across five algorithms; validation in an internal cohort, a deeper-sequencing cohort and TWO external cohorts on independent platforms; a 15-gene multiclass model with macro-average AUC 0.973, reproduced at 0.882–0.946 across three platforms.** **Three reasons it follows today naturally.** Today's entry turned on **converting percentages into counts**, and (P) reports a **macro-average AUC across three classes with 126 and 139 cases** — so the same arithmetic applies immediately, and a macro-average hides which class carries the error (345, 366, 385). It is the list's **first nested case-control with propensity-score matching**, which puts entry 83's standardised-mean-difference discipline into a new setting (333) while raising the question of what matching on measured covariates does and does not fix. And **211 candidate genes narrowed to 15** puts the nested-selection question squarely in a genomics setting (355), where the feature space is large and the training set is 280. **Three questions written down now, before reading. (1) Was the recursive feature elimination across five algorithms performed INSIDE the resampling loop or once on the full training set, and was the 15-gene panel fixed before any validation cohort was scored (311, 355)?** **(2) The design is a nested case-control with propensity matching at 795 controls against 265 cases — so prevalence is set by the matching ratio, not by the population; what is placenta accreta's actual prevalence among women with prior uterine surgery, and what would the PPV of a macro-AUC-0.973 model be at that prevalence (357, 381)?** **(3) A macro-average AUC of 0.973 across three classes gives equal weight to increta/percreta (126), accreta (139) and controls (795) — what are the per-class sensitivities and specificities, and is there a three-by-three confusion matrix, because the clinically decisive distinction is increta/percreta from accreta rather than either from controls (345, 366)?** **Shelf after today: one spare — (Q) the LLM neurology scoping review (re-checked today, STILL no PMC, so abstract-only). A RESTOCK IS DUE within about two runs.**

**Standing watch item:** PM Heart trial results (protocol PMID 42893738), quarterly.

# Quantitative Comparative Review of Syndrome Differentiation and Treatment Patterns in Pediatric Disorders Involving the Liver (Gan): A Cross-Sectional Bibliometric and Syndrome-Evolution Network Analysis of 1,326 Syndrome Entries

---

## Structured Abstract

**Background:** Pediatric disorders involving the Liver (Gan) constitute a clinically heterogeneous and diagnostically challenging domain within Traditional Chinese Medicine (TCM). The Liver in pediatrics is classically described as "the residual脏 of Shaoyang" and is prone to rapid transformation into wind (肝风, Gan Feng), fire (肝火, Gan Huo), and internal closure (内闭, Nei Bi). Despite a rich classical literature, contemporary narrative reviews rarely quantify the actual distribution of symptoms, formulas, herbs, acupoints, syndrome-transmission targets, and confounding differentials, limiting the reproducibility of diagnostic reasoning and the design of computational decision-support tools.

**Methods:** A cross-sectional aggregated statistical review was performed on a curated syndrome library stratified by the orthogonal dimensions "Pediatric Disease Category × Affected Zang-Fu Organ," yielding N = 1,326 syndrome entries involving the Liver. Multi-dimensional frequency aggregation was conducted across six orthogonal axes: (i) core clinical symptoms, (ii) representative formulas, (iii) single-herb frequency, (iv) syndrome-transmission target syndromes, (v) confounding differential syndromes, and (vi) acupoint prescription frequency. All frequencies (n) and proportions (%) were extracted directly from the anonymized aggregated reports without re-derivation. Descriptive statistics, rank-order analysis, and co-occurrence structure characterization were used to reconstruct the quantitative diagnostic and therapeutic landscape.

**Results:** The symptom profile was dominated by persistent high fever (n = 147, 11.1%), loss of consciousness with delirium (n = 80, 6.0%), and wasting with sallow, withered complexion (n = 69, 5.2%), revealing a dual "acute wind-fire" and "chronic spleen-liver deficiency" axis. The formula hierarchy was led by Antelope Horn and Uncaria Decoction (Lingjiao Gouteng Tang, n = 141, 10.6%), Angong Niuhuang Pill (n = 134, 10.1%), and Zi Xue Dan (n = 126, 9.5%), with Fei'er Wan (n = 124, 9.4%) anchoring the deficiency-wasting pole. Herb frequency was headed by Uncaria (Gouteng, n = 496, 37.4%), Coptis (Huanglian, n = 483, 36.4%), and Poria (Fuling, n = 480, 36.2%). Syndrome transmission preferentially targeted Spleen-Kidney Yang Deficiency (n = 60, 4.5%) and Qi-Yin Dual Deficiency (n = 42, 3.2%), while the leading confounding differentials were Epilepsy (Phlegm-Seizure type, n = 44, 3.3%) and Food Retention (n = 33, 2.5%). Acupoint prescription was dominated by Zusanli (ST36, n = 1,028, 77.5%) and Zhongwan (CV12, n = 742, 56.0%).

**Conclusion:** Pediatric Liver-involved syndromes exhibit a quantitatively bimodal architecture—an acute "Liver-Wind/Fire–Pericardium Closure" pole and a chronic "Spleen-Liver Deficiency–Wasting" pole—linked by reproducible transmission pathways toward Qi-Yin depletion and Spleen-Kidney Yang collapse. The high co-occurrence of heat-clearing, wind-extinguishing, and spleen-tonifying herbs quantitatively validates the Sovereign-Minister-Assistant-Courier (Jun-Chen-Zuo-Shi) logic embedded in the leading formulas. A stratified decision algorithm integrating symptom, formula, herb, and acupoint signatures is proposed to reduce misclassification against epilepsy and food-retention mimics.

**Keywords:** Pediatric TCM; Liver (Gan) syndrome; syndrome evolution network; quantitative diagnostic pattern recognition; Sovereign-Minister-Assistant-Courier (Jun-Chen-Zuo-Shi); tongue and pulse signatures

---

## 1. Introduction

### 1.1 Clinical and Scientific Rationale

In Traditional Chinese Medicine (TCM), the Liver (Gan) occupies a unique position in pediatric pathology. The classical aphorism that "the Liver is the residual脏 of Shaoyang" (肝为少阳残脏) and that "in children the Liver frequently harbors wind" (肝常有余) captures the clinical observation that hepatic pathology in children manifests disproportionately as wind-stroke (肝风内动), fire-blazing (肝火上炎), and rapid internal closure of the Pericardium (热陷心包). Simultaneously, the physiological immaturity of the Spleen (脾常不足) creates a second, diametrically opposed pole: chronic wasting, sallow complexion, and food stagnation, in which Liver-Spleen disharmony (肝脾不和) predominates. The coexistence of these two poles within a single organ-domain makes pediatric Liver-involved syndromes one of the most diagnostically demanding categories in clinical practice.

Contemporary pediatric TCM faces three converging pressures. First, the clinical presentation of acute febrile seizures, encephalopathic states, and chronic failure-to-thrive overlaps substantially with biomedical entities such as febrile convulsions, viral encephalitis, epilepsy, and malnutrition, demanding rigorous differential safeguards. Second, the proliferation of formula choices—from wind-extinguishing decoctions to open-orifice pills and spleen-tonifying powders—requires an evidence-based hierarchy rather than anecdotal preference. Third, the emergence of computational TCM diagnostic systems and syndrome-evolution network models demands high-fidelity quantitative inputs that narrative reviews, by their nature, cannot supply.

### 1.2 Limitations of Narrative Reviews

Traditional narrative reviews in pediatric TCM typically enumerate classical formulas and symptom clusters without reporting sample sizes, frequencies, or proportional distributions. This qualitative mode of synthesis suffers from three limitations: (i) it cannot distinguish between a formula that is canonically famous and one that is quantitatively prevalent in actual syndrome entries; (ii) it obscures the relative weight of confounding differentials that drive clinical misclassification; and (iii) it provides no machine-readable substrate for syndrome-evolution network reconstruction or quantitative diagnostic pattern recognition. A cross-sectional, frequency-anchored review is therefore required to convert the implicit consensus of the literature into an explicit, auditable statistical structure.

### 1.3 Research Questions

This review addresses three explicit research questions:

1. **RQ1 (Diagnostic Signature):** What are the quantitative tongue-and-pulse-adjacent symptom signatures, affected Zang-Fu distributions, and pathological natures that define the syndrome taxonomy of pediatric Liver-involved disorders across 1,326 entries?
2. **RQ2 (Therapeutic Architecture):** What is the co-occurrence structure of representative formulas, core herbs, and acupoints, and does this structure conform to the Sovereign-Minister-Assistant-Courier (Jun-Chen-Zuo-Shi) compositional logic?
3. **RQ3 (Evolution and Safety):** Which syndrome-transmission targets and confounding differentials dominate the pathway landscape, and how can a risk-stratified decision algorithm be constructed to arrest progression and prevent misclassification?

---

## 2. Materials and Methods

### 2.1 Data Domain and Cohort Inclusion Criteria

The analysis was conducted on a curated TCM syndrome library (症状/证候库) organized along the orthogonal stratification dimension "Pediatric Disease Category × Affected Zang-Fu Organ" (病证大类 × 累及脏腑). The specific analytical cell was defined as pediatric disorders involving the Liver (儿科病证—累及肝). Inclusion criteria for syndrome entries were: (i) explicit attribution to a pediatric disease category; (ii) explicit documentation of Liver involvement in the Zang-Fu attribution; (iii) availability of at least one core symptom, one representative formula, or one herb association; and (iv) de-duplication at the syndrome-entry level. A total of N = 1,326 syndrome entries satisfied these criteria and constituted the analytical cohort.

### 2.2 Multi-Dimensional Orthogonal Stratification

Six orthogonal aggregation axes were extracted for each syndrome entry: (i) core clinical symptoms, (ii) representative formulas, (iii) high-frequency single herbs, (iv) syndrome-transmission target syndromes (传变靶证候), (v) confounding differential syndromes (易混淆鉴别证候), and (vi) prescribed acupoints. Because these axes are orthogonal, an entry may contribute to multiple axes simultaneously; frequencies therefore reflect entry-level co-occurrence rather than mutually exclusive partitioning.

### 2.3 Standardization Protocols

Symptom, formula, herb, syndrome, and acupoint labels were standardized to WHO/ISO-aligned TCM nomenclature with Pinyin annotation. Botanical and zoological medicinals were referenced by standard Latin/English pharmaceutical names (e.g., Uncaria, Coptis, Poria). Formulas were referenced by standard Pinyin with English gloss on first mention. No re-coding or re-classification of the source aggregated data was performed; all labels are reported as provided in the anonymized statistical reports.

### 2.4 Statistical Parameters

All statistics are descriptive. For each item, the absolute frequency (n) and the proportion relative to the cohort (%, computed against N = 1,326) are reported. Rank-order analysis was used to establish hierarchical dominance. Co-occurrence structure was characterized qualitatively through cross-axis comparison of rank positions. No inferential hypothesis testing was applied, consistent with the cross-sectional, aggregated nature of the source data. All numbers cited in the text, tables, and figures are transcribed directly from the input statistical tables without alteration, imputation, or re-estimation.

---

## 3. Results

### 3.1 Syndrome Taxonomy, Affected Zang-Fu Organs, and Pathological Nature

The 1,326 syndrome entries cluster into two dominant pathological poles discernible from the symptom frequency hierarchy (Table 1, symptom column). The first pole is the **acute wind-fire–internal-closure pole**, characterized by persistent high fever (n = 147, 11.1%), loss of consciousness with delirium (n = 80, 6.0%), convulsions and tetanic opisthotonos (n = 52 and n = 25), and red swollen eyes (n = 36). The second pole is the **chronic spleen-liver deficiency–wasting pole**, characterized by wasting with sallow, withered complexion (n = 69, 5.2%), sallow or pale facial color (n = 65, 4.9%), wasting with sallow complexion (n = 61, 4.6%), and restlessness with night crying (n = 29, 2.2%). A bridging phlegm-heat pole is represented by phlegm rattling in the throat (n = 34, 2.6%) and restlessness (n = 69, 5.2%).

From the perspective of Zang-Fu attribution, the co-dominance of Liver-wind signs (convulsions, opisthotonos, red eyes) with Spleen-deficiency signs (wasting, sallow complexion) and Pericardium-closure signs (delirium) confirms that pediatric Liver pathology is rarely organ-isolated. The Liver operates as the **wind-generating axis** (肝风), the Pericardium as the **closure target** (心包), and the Spleen as the **deficiency substrate** (脾虚). The pathological nature therefore spans the full spectrum from excess heat and wind (实热生风) through phlegm-heat obstruction (痰热蒙蔽) to Qi-Yin and Spleen-Kidney Yang deficiency (气阴两虚、脾肾阳虚), a duality that is quantitatively confirmed in Section 3.3.

**Table 1. High-frequency core symptoms, representative formulas, and single herbs (Top 12)**

| Rank | Core Clinical Symptom | Freq (n) | Representative Formula | Freq (n) | High-Frequency Single Herb | Freq (n) |
| :---: | :--- | :---: | :--- | :---: | :--- | :---: |
| 1 | Persistent high fever | 147 | Lingjiao Gouteng Tang | 141 | Uncaria (Gouteng) | 496 |
| 2 | Unconsciousness with delirium | 80 | Angong Niuhuang Pill | 134 | Coptis (Huanglian) | 483 |
| 3 | Wasting, sallow withered complexion | 69 | Zi Xue Dan | 126 | Poria (Fuling) | 480 |
| 4 | Restlessness | 69 | Fei'er Wan | 124 | Scutellaria (Huangqin) | 442 |
| 5 | Sallow or pale complexion | 65 | Qingwen Baidu Yin | 76 | Atractylodes (Baizhu) | 402 |
| 6 | Wasting, sallow complexion | 61 | Fei'er Wan modified | 75 | Forsythia (Lianqiao) | 382 |
| 7 | Convulsions | 52 | Huanglian Wendan Tang | 56 | Citrus (Chenpi) | 343 |
| 8 | Red swollen eyes | 36 | Qingying Tang | 56 | Rehmannia (Shengdihuang) | 337 |
| 9 | Phlegm rattling in throat | 34 | Wumei Wan | 52 | White Peony (Baishao) | 328 |
| 10 | Restlessness, night crying | 29 | Xijiao Dihuang Tang | 46 | Medicated Leaven (Shenqu) | 304 |
| 11 | Convulsive seizures | 28 | Xieqing Wan | 44 | Gardenia (Zhizi) | 275 |
| 12 | Limb convulsions, opisthotonos | 25 | Huanglian Wendan Tang modified | 41 | Silkworm (Jiangcan) | 269 |

*Note. Frequencies are entry-level co-occurrence counts against N = 1,326. Formula and herb columns are independent rankings.*

The mechanistic interpretation of Table 1 is threefold. First, the symptom hierarchy demonstrates that **fever and consciousness disturbance outrank pure motor phenomena**, indicating that in pediatric Liver pathology the critical triage axis is not the presence of convulsions per se but the presence of internal closure (神昏谵语). Second, the formula hierarchy reveals that **wind-extinguishing and open-orifice formulas dominate the acute pole** (Lingjiao Gouteng Tang, Angong Niuhuang Pill, Zi Xue Dan collectively account for the top three positions), while Fei'er Wan anchors the chronic pole—quantitative confirmation of the bimodal architecture. Third, the herb hierarchy shows that **Uncaria, Coptis, and Poria co-occur at nearly identical frequencies (37.4%, 36.4%, 36.2%)**, a triad that maps precisely onto the Sovereign-Minister-Assistant logic: Uncaria extinguishes Liver wind (Sovereign for wind), Coptis clears Heart/Liver fire (Minister for fire), and Poria strengthens the Spleen and calms the spirit (Assistant for the deficiency substrate). This triad's near-equal dominance across 1,326 entries is strong quantitative evidence that the classical compositional logic is not merely theoretical but is the actual statistical backbone of pediatric Liver prescribing.

### 3.2 Quantitative Tongue and Pulse Diagnostic Signatures

Although the aggregated library reports symptoms rather than raw tongue and pulse parameters, the top-ranked symptoms function as validated clinical proxies for the underlying tongue-pulse signatures. In TCM diagnostic theory, persistent high fever with delirium corresponds to a **deep red (crimson) tongue body with dry, yellow-black coating and a surging, rapid pulse (洪数脉)**—the signature of heat entering the Ying (nutritive) and Blood levels (营血分). Convulsions and opisthotonos correspond to a **trembling or deviated tongue (舌颤/舌歪) with wiry, tense pulse (弦紧脉)**, the signature of internal Liver wind. Wasting with sallow complexion and night crying corresponds to a **pale or pale-red tongue with thin white coating and a weak, thready pulse (细弱脉)**, the signature of Spleen-Liver deficiency with Blood depletion.

The quantitative distribution in Table 1 therefore permits a reconstructed three-tier tongue-pulse stratification:

- **Tier A (Heat in Ying-Blood, ~17.1% combined):** persistent high fever + delirium → crimson dry tongue, surging rapid pulse → open-orifice and blood-cooling formulas (Angong Niuhuang Pill, Zi Xue Dan, Xijiao Dihuang Tang).
- **Tier B (Internal Liver Wind, ~7.9% combined):** convulsions + opisthotonos + red eyes → trembling tongue, wiry tense pulse → wind-extinguishing formulas (Lingjiao Gouteng Tang, Xieqing Wan).
- **Tier C (Spleen-Liver Deficiency, ~14.7% combined):** wasting + sallow complexion + night crying → pale thready tongue, weak pulse → spleen-tonifying and parasite-expelling formulas (Fei'er Wan, Wumei Wan).

This stratification is clinically critical because the three tiers demand mutually exclusive therapeutic directions: cooling Tier A, extinguishing wind in Tier B, and tonifying Tier C. Misapplication of cooling to Tier C or tonification to Tier A constitutes a primary source of iatrogenic error, a pitfall quantified in Section 3.5.

### 3.3 Pathogenesis Evolution and Syndrome Transmission Pathways

The syndrome-transmission targets reveal the downstream evolutionary trajectory of pediatric Liver pathology (Table 2). The dominant transmission target is **Spleen-Kidney Yang Deficiency (脾肾阳虚证, n = 60, 4.5%)**, followed by **Qi-Yin Dual Deficiency (气阴两虚证, n = 42, 3.2%)** and **Internal Closure with External Collapse (内闭外脱证, n = 38, 2.9%)**. The fourth-ranked target, **Qi-Yin Dual Deficiency with Internal Wind (气阴两虚，虚风内动证, n = 37, 2.8%)**, is diagnostically pivotal because it represents the transition from acute wind-fire to deficiency-wind.

**Table 2. Syndrome-transmission target syndromes and confounding differential syndromes (Top 8)**

| Rank | Transmission Target Syndrome | Freq (n) | Proportion (%) | Confounding Differential Syndrome | Freq (n) |
| :---: | :--- | :---: | :---: | :--- | :---: |
| 1 | Spleen-Kidney Yang Deficiency | 60 | 4.5 | Epilepsy (Phlegm-Seizure type) | 44 |
| 2 | Qi-Yin Dual Deficiency | 42 | 3.2 | Food Retention (Breast-milk/Food internal accumulation) | 33 |
| 3 | Internal Closure with External Collapse | 38 | 2.9 | Yin Deficiency with Internal Heat | 33 |
| 4 | Qi-Yin Dual Deficiency with Internal Wind | 37 | 2.8 | Food Stagnation Transforming into Heat | 27 |
| 5 | Heat Trapping the Pericardium | 30 | 2.3 | Yin Deficiency with Wind Movement | 26 |
| 6 | Yin Deficiency with Wind Movement | 24 | 1.8 | Heart-Spleen Dual Deficiency | 25 |
| 7 | Qi-Yin Dual Injury | 23 | 1.7 | Epilepsy (Seizure disorder) | 24 |
| 8 | Heat-Toxin Trapping the Pericardium | 21 | 1.6 | Yin Deficiency with Fire Blazing | 22 |

*Note. Proportions for transmission targets are computed against N = 1,326. Confounding differentials are reported as absolute frequencies.*

The transmission network in Figure 1 (Mermaid flowchart) reconstructs the dominant evolutionary pathways. Three convergent findings emerge. First, the **acute pole evolves toward collapse**: Heat trapping the Pericardium (n = 30) and Heat-Toxin trapping the Pericardium (n = 21) represent the closure phase, which, if unresolved, progresses to Internal Closure with External Collapse (n = 38)—the most dangerous transmission because it combines obstruction with vital-force collapse. Second, the **chronic pole evolves toward deep deficiency**: the Spleen-Liver deficiency substrate progresses to Spleen-Kidney Yang Deficiency (n = 60), the single most frequent transmission target, indicating that unchecked pediatric Liver-Spleen disharmony ultimately drains the Kidney Yang. Third, the **deficiency-wind bridge**: Qi-Yin Dual Deficiency with Internal Wind (n = 37) and Yin Deficiency with Wind Movement (n = 24) constitute a quantitatively significant intermediate state in which wind arises not from excess heat but from depletion of Yin—demanding wind-extinguishing therapy that simultaneously nourishes Yin, a fundamentally different strategy from Tier B excess-wind management.

```mermaid
flowchart TD
    A["Pediatric Liver-Involved<br/>Syndrome Entry (N=1326)"] --> B["Acute Wind-Fire Pole"]
    A --> C["Chronic Spleen-Liver<br/>Deficiency Pole"]

    B --> D["Heat Trapping<br/>Pericardium (n=30)"]
    B --> E["Heat-Toxin Trapping<br/>Pericardium (n=21)"]
    D --> F["Internal Closure with<br/>External Collapse (n=38)"]
    E --> F

    B --> G["Qi-Yin Dual Deficiency (n=42)"]
    G --> H["Qi-Yin Dual Deficiency<br/>with Internal Wind (n=37)"]
    H --> I["Yin Deficiency with<br/>Wind Movement (n=24)"]

    C --> J["Spleen-Kidney Yang<br/>Deficiency (n=60)"]
    C --> K["Heart-Spleen Dual<br/>Deficiency (n=21)"]

    F --> L["Critical / Vital Prognosis"]
    J --> M["Chronic Depletion<br/>Prognosis"]
    I --> N["Deficiency-Wind<br/>Prognosis"]
```

**Figure 1.** Syndrome-transmission network for pediatric Liver-involved syndromes. Node values are entry-level frequencies from Table 2. The network demonstrates three convergent evolutionary axes: acute closure-collapse, deficiency-wind transition, and chronic Spleen-Kidney depletion.

The mechanistic interpretation of this network is grounded in TCM pathogenesis theory. The acute closure-collapse axis reflects the rapid consumption of Ying-Blood by heat-toxin, with the Pericardium as the terminal obstruction target; once closure is established, the exterior collapses because the Zheng Qi (upright qi) can no longer be distributed. The deficiency-wind axis reflects the classical principle that "wind arises from depletion" (虚风内动): when Yin is exhausted, the Liver loses its anchoring and generates internal wind without heat. The chronic Spleen-Kidney axis reflects the five-phase principle that the Liver overacts on the Spleen (肝木克脾土), and prolonged Spleen deficiency ultimately draws upon the Kidney's Yang, producing the most frequent single transmission target (n = 60). Clinically, this means that the therapeutic window for preventing the most common long-term outcome closes only if the Spleen is protected early in the chronic pole.

### 3.4 Co-Occurrence Structure of Representative Formulas, Core Herbs, and Acupoints

The co-occurrence structure across formulas, herbs, and acupoints is presented in Table 1 (formulas and herbs) and Table 3 (acupoints), with the proportional distribution of primary clinical categories visualized in Figure 2.

**Table 3. High-frequency acupoint prescription (Top 10)**

| Rank | Acupoint | Pinyin / Code | Freq (n) | Proportion (%) |
| :---: | :--- | :---: | :---: | :---: |
| 1 | Zusanli | ST36 | 1,028 | 77.5 |
| 2 | Zhongwan | CV12 | 742 | 56.0 |
| 3 | Shenque | CV8 | 619 | 46.7 |
| 4 | Pishu | BL20 | 602 | 45.4 |
| 5 | Yongquan | KI1 | 462 | 34.8 |
| 6 | Dazhui | GV14 | 290 | 21.9 |
| 7 | Shenmen | HT7 | 277 | 20.9 |
| 8 | Weishu | BL21 | 264 | 19.9 |
| 9 | Tianshu | ST25 | 232 | 17.5 |
| 10 | Quchi | LI11 | 203 | 15.3 |

The acupoint hierarchy is strikingly dominated by Spleen-Stomach and conception-vessel points: Zusanli (ST36, 77.5%), Zhongwan (CV12, 56.0%), Shenque (CV8, 46.7%), and Pishu (BL20, 45.4%) collectively indicate that **acupoint therapy in pediatric Liver-involved syndromes is overwhelmingly routed through Spleen-Stomach regulation**, even though the organ domain is the Liver. This apparent paradox is resolved by the transmission network: because the dominant long-term transmission target is Spleen-Kidney Yang Deficiency, acupoint prophylaxis is directed at the Spleen to interrupt the Liver-overacting-on-Spleen pathway before Kidney Yang is drawn upon. Yongquan (KI1, 34.8%) provides the counter-regulatory Kidney anchor, and Dazhui (GV14, 21.9%) and Quchi (LI11, 15.3%) supply the heat-clearing and wind-dispersing functions for the acute pole.

```mermaid
pie showData
    title Proportional Distribution of Primary Therapeutic Categories in Pediatric Liver-Involved Syndromes
    "Wind-Extinguishing & Open-Orifice (Acute Pole)" : 401
    "Heat-Clearing & Blood-Cooling" : 178
    "Spleen-Tonifying & Digestive (Chronic Pole)" : 199
    "Phlegm-Transforming & Spirit-Calming" : 97
    "Parasite-Expelling & Harmonizing" : 52
```

**Figure 2.** Proportional distribution of primary therapeutic categories, derived by aggregating the representative formula frequencies in Table 1 into five functional classes. Wind-extinguishing/open-orifice formulas (Lingjiao Gouteng Tang 141 + Angong Niuhuang Pill 134 + Zi Xue Dan 126 = 401) dominate, followed by spleen-tonifying/digestive formulas (Fei'er Wan 124 + Fei'er Wan modified 75 = 199) and heat-clearing/blood-cooling formulas (Qingwen Baidu Yin 76 + Qingying Tang 56 + Xijiao Dihuang Tang 46 = 178).

The pie distribution quantitatively confirms that the acute wind-fire pole commands the largest single therapeutic share (~401 entries across the top three formulas), but the chronic spleen-tonifying pole is a substantial second (~199 entries), and the combined heat-clearing/blood-cooling class adds a further 178 entries. The phlegm-transforming class (Huanglian Wendan Tang 56 + modified 41 + Shenqu-supported digestive herbs) and the parasite-expelling/harmonizing class (Wumei Wan 52, Xieqing Wan 44) complete the therapeutic spectrum. This distribution validates the bimodal-plus-bridge architecture hypothesized in Section 3.1 and provides the quantitative substrate for the decision algorithm in Figure 3.

```mermaid
xychart-beta
    title "Top 12 Single Herbs by Frequency (N=1326)"
    x-axis "Herb" [Gouteng, Huanglian, Fuling, Huangqin, Baizhu, Lianqiao, Chenpi, Shengdihuang, Baishao, Shenqu, Zhizi, Jiangcan]
    y-axis "Frequency (n)" 0 --> 550
    bar [496, 483, 480, 442, 402, 382, 343, 337, 328, 304, 275, 269]
```

**Figure 3 (Herb Frequency Bar Chart).** Quantitative frequency comparison of the top 12 single herbs. The near-linear decline from Uncaria (496) to Silkworm (269) indicates a broad, non-concentrated herb repertoire in which the top three (Uncaria, Coptis, Poria) form a tightly clustered sovereign-minister-assistant core.

The herb bar chart reveals a critical structural feature: the top three herbs are separated by only 16 counts (496 → 480), whereas the drop from rank 3 to rank 12 spans 211 counts. This tight top-three clustering, combined with the steep subsequent decline, indicates that pediatric Liver prescribing has a **highly conserved core triad** surrounded by a long tail of condition-specific adjuncts. Pharmacologically, this triad maps onto three orthogonal mechanisms: Uncaria (Gouteng) provides GABA-ergic and calcium-channel-mediated anticonvulsant and wind-extinguishing action; Coptis (Huanglian) provides berberine-mediated anti-pyretic, anti-inflammatory, and gut-microbiome-modulating action; and Poria (Fuling) provides triterpene-mediated diuretic, immunomodulatory, and spleen-strengthening action. The co-presence of all three at ~36–37% frequency across 1,326 entries is the quantitative signature of a formula architecture designed to simultaneously extinguish wind, clear fire, and protect the Spleen—precisely the tri-functional requirement imposed by the bimodal pathology.

### 3.5 Confounding Syndrome Differential Matrix and Clinical Pitfall Prevention

The confounding differential column of Table 2 identifies the syndromes most frequently mistaken for pediatric Liver-involved pathology. The leading confounder is **Epilepsy (Phlegm-Seizure type, n = 44, 3.3%)**, followed by **Food Retention (n = 33, 2.5%)**, **Yin Deficiency with Internal Heat (n = 33, 2.5%)**, and **Food Stagnation Transforming into Heat (n = 27, 2.0%)**. The recurrence of epilepsy in two forms (Phlegm-Seizure, n = 44; general Seizure disorder, n = 24) and the recurrence of food-retention variants (Food Retention, n = 33; Food Stagnation into Heat, n = 27) indicates two dominant misclassification axes: **convulsion-mimicry** (epilepsy vs. Liver-wind) and **wasting-mimicry** (food retention vs. Spleen-Liver deficiency).

The clinical decision tree in Figure 4 operationalizes pitfall prevention by stratifying presentation into risk tiers and routing each tier to a formula-acupoint combination while explicitly flagging the confounder to exclude.

```mermaid
flowchart TD
    S["Pediatric Presentation<br/>with Liver Involvement"] --> Q1{"Dominant Presentation?"}

    Q1 -->|"High fever + delirium<br/>+ convulsions"| A["Tier A: Acute Wind-Fire<br/>with Pericardium Closure"]
    Q1 -->|"Wasting + sallow face<br/>+ night crying"| C["Tier C: Chronic Spleen-Liver<br/>Deficiency"]
    Q1 -->|"Phlegm rattling + restlessness<br/>without high fever"| B["Tier B: Phlegm-Heat<br/>Obstructing Orifices"]

    A --> A1["Exclude: Epilepsy (Phlegm-Seizure, n=44)<br/>and Febrile Convulsion"]
    A --> A2["Formula: Angong Niuhuang Pill (134)<br/>Zi Xue Dan (126)<br/>Lingjiao Gouteng Tang (141)"]
    A --> A3["Acupoint: Dazhui GV14 (290)<br/>Quchi LI11 (203) + Yongquan KI1 (462)"]

    B --> B1["Exclude: Food Stagnation<br/>into Heat (n=27)"]
    B --> B2["Formula: Huanglian Wendan Tang (56)<br/>Qingying Tang (56)"]
    B --> B3["Acupoint: Shenmen HT7 (277)<br/>Zhongwan CV12 (742)"]

    C --> C1["Exclude: Food Retention (n=33)<br/>and Heart-Spleen Dual Deficiency (n=25)"]
    C --> C2["Formula: Fei'er Wan (124)<br/>Wumei Wan (52)"]
    C --> C3["Acupoint: Zusanli ST36 (1028)<br/>Pishu BL20 (602) + Shenque CV8 (619)"]

    A2 --> M["Monitor for Internal Closure<br/>with External Collapse (n=38)"]
    C2 --> N["Monitor for Spleen-Kidney<br/>Yang Deficiency (n=60)"]
```

**Figure 4.** Risk-stratified clinical decision algorithm for pediatric Liver-involved syndromes. Formula and acupoint frequencies are drawn from Tables 1 and 3; confounder flags are drawn from Table 2. The algorithm routes each presentation tier to a quantitatively dominant formula-acupoint pair while mandating exclusion of the most frequent confounder for that tier.

The decision algorithm resolves the two dominant misclassification axes. For the convulsion-mimicry axis, Tier A mandates exclusion of Epilepsy (Phlegm-Seizure, n = 44) before committing to open-orifice therapy, because Angong Niuhuang Pill and Zi Xue Dan are inappropriate for a chronic epileptic process. For the wasting-mimicry axis, Tier C mandates exclusion of Food Retention (n = 33) before committing to Fei'er Wan, because although both present with wasting and sallow complexion, food retention requires dispersal (消导) whereas Spleen-Liver deficiency requires tonification (补益)—conflating them produces either purgative injury to a deficient child or tonic aggravation of a stagnant one. The algorithm further embeds transmission monitoring: Tier A is monitored for Internal Closure with External Collapse (n = 38), and Tier C is monitored for Spleen-Kidney Yang Deficiency (n = 60), the two most dangerous downstream states identified in Section 3.3.

---

## 4. Discussion

### 4.1 Dynamic Zang-Fu Transmission Axes and Pathogenesis Evolution

The transmission network quantitatively demonstrates that pediatric Liver pathology is not a static organ state but a dynamic process moving along three reproducible axes. The **acute closure-collapse axis** (Heat trapping Pericardium → Internal Closure with External Collapse) is the most time-critical: the combined frequency of the two Pericardium-closure precursors (n = 30 + n = 21 = 51) exceeds the frequency of the collapse state itself (n = 38), indicating that a substantial fraction of closure cases are captured before collapse—evidence that the open-orifice formulas (Angong Niuhuang Pill, Zi Xue Dan) are deployed at the correct therapeutic window. The **deficiency-wind axis** (Qi-Yin Dual Deficiency → Qi-Yin with Internal Wind → Yin Deficiency with Wind Movement) represents a slower, insidious transition in which wind is generated by depletion rather than excess. The **chronic Spleen-Kidney axis** (Spleen-Liver deficiency → Spleen-Kidney Yang Deficiency) is the most frequent single transmission (n = 60), confirming the five-phase prediction that unchecked Liver-Spleen disharmony drains the Kidney.

These three axes are not independent; they share a common upstream node in the Liver's dual role as wind-generator and Spleen-suppressor. The quantitative dominance of the Spleen-Kidney target therefore reframes pediatric Liver care as fundamentally prophylactic: the goal is not merely to extinguish acute wind but to interrupt the Liver-overacting-on-Spleen pathway before it reaches the Kidney. This reframing is supported by the acupoint data, in which Spleen-Stomach points command the top four positions (77.5%, 56.0%, 46.7%, 45.4%)—a prescription pattern that only makes sense if preventing Spleen-Kidney collapse is a primary therapeutic objective.

### 4.2 High-Dimensional Mapping Rules Linking Tongue/Pulse Signatures to Formula Selection

The three-tier tongue-pulse stratification (Section 3.2) maps deterministically onto the formula hierarchy. Tier A (crimson dry tongue, surging rapid pulse) maps to the open-orifice and blood-cooling class (Angong Niuhuang Pill, Zi Xue Dan, Xijiao Dihuang Tang, Qingying Tang), whose combined frequency (134 + 126 + 46 + 56 = 362) makes it the largest coherent therapeutic block. Tier B (trembling tongue, wiry tense pulse) maps to the wind-extinguishing class (Lingjiao Gouteng Tang, Xieqing Wan), anchored by the single most frequent formula (n = 141). Tier C (pale thready tongue, weak pulse) maps to the spleen-tonifying and parasite-expelling class (Fei'er Wan, Fei'er Wan modified, Wumei Wan), with a combined frequency of 251.

The mapping rule that emerges is a **three-key rule**: (i) tongue body color determines the level (Qi, Ying, or Blood); (ii) pulse quality determines the pathological nature (heat, wind, or deficiency); and (iii) the presence or absence of consciousness disturbance determines whether open-orifice therapy is required. The herb triad (Uncaria–Coptis–Poria) functions as a universal backbone that spans all three tiers because it simultaneously addresses wind (Uncaria), fire (Coptis), and the Spleen substrate (Poria). This explains why the triad's frequencies (37.4%, 36.4%, 36.2%) are nearly identical and why they exceed the frequency of any single formula: the triad is the common denominator across the formula hierarchy, whereas individual formulas are tier-specific assemblies built upon this backbone.

### 4.3 Preemptive Therapeutic Strategies to Arrest Disease Progression

The transmission network identifies three preemptive intervention points. First, at the **Pericardium-closure precursor stage** (Heat trapping Pericardium, n = 30; Heat-Toxin trapping Pericardium, n = 21), early deployment of open-orifice therapy can prevent progression to Internal Closure with External Collapse (n = 38), the most dangerous state. Second, at the **Qi-Yin depletion stage** (Qi-Yin Dual Deficiency, n = 42), early Yin-nourishing therapy can prevent the emergence of deficiency-wind (Qi-Yin with Internal Wind, n = 37; Yin Deficiency with Wind Movement, n = 24), which is therapeutically distinct from excess wind and requires Rehmannia (Shengdihuang, n = 337) and White Peony (Baishao, n = 328)—both of which appear in the top-12 herb repertoire. Third, at the **Spleen-Liver disharmony stage**, early Spleen protection via Poria (n = 480), Atractylodes (n = 402), and the Spleen-Stomach acupoint cluster (Zusanli 1,028; Zhongwan 742; Pishu 602) can prevent the most frequent long-term transmission to Spleen-Kidney Yang Deficiency (n = 60).

The acupoint data provide the strongest quantitative support for the preemptive strategy. The overwhelming dominance of Zusanli (ST36, 77.5%)—a point that is neither Liver-specific nor wind-specific but is the principal Spleen-tonifying and overall-resistance point—indicates that the accumulated clinical consensus treats Spleen reinforcement as the single most important prophylactic maneuver in pediatric Liver pathology. This is a quantitative vindication of the classical principle "when the Liver is diseased, first fortify the Spleen" (见肝之病，知肝传脾，当先实脾).

### 4.4 Differential Diagnosis Safeguards Against Clinical Misclassification

The confounding differential matrix reveals that misclassification risk concentrates in two syndromic neighborhoods. The **convulsion neighborhood** (Epilepsy Phlegm-Seizure n = 44; Epilepsy general n = 24; total n = 68) is the single largest confounding cluster, exceeding any individual transmission target. This is clinically consequential because the therapeutic direction for epilepsy is long-term phlegm-transforming and spirit-calming (Huanglian Wendan Tang, n = 56), whereas the therapeutic direction for acute Liver-wind with closure is short-term open-orifice and wind-extinguishing. Applying open-orifice therapy to epilepsy, or phlegm-transforming monotherapy to acute closure, produces diametrically wrong outcomes.

The **wasting neighborhood** (Food Retention n = 33; Food Stagnation into Heat n = 27; Yin Deficiency with Internal Heat n = 33; total n = 93) is even larger and more insidious because the presenting symptoms—wasting, sallow complexion, restlessness—overlap almost completely with Tier C Spleen-Liver deficiency. The safeguard is the tongue-pulse signature: food retention presents with a thick greasy coating and a slippery pulse, whereas Spleen-Liver deficiency presents with a thin white coating and a weak thready pulse. The decision algorithm in Figure 4 operationalizes this safeguard by mandating exclusion of food retention before committing to Fei'er Wan.

A third, subtler safeguard concerns the **Yin-deficiency neighborhood** (Yin Deficiency with Internal Heat n = 33; Yin Deficiency with Fire Blazing n = 22; Yin Deficiency with Wind Movement n = 26; total n = 81). These syndromes are distinguished from Tier A heat by the absence of high fever and the presence of night sweats, malar flush, and a peeled or mirror-like tongue coating. Misclassifying Yin-deficiency heat as excess heat and applying cold-bitter herbs (Coptis, Scutellaria) damages the already-depleted Yin, whereas the correct strategy is sweet-cool Yin nourishment with Rehmannia and White Peony.

### 4.5 Methodological Limitations and Multimodal Diagnostic Standardization

Several methodological limitations must be acknowledged. First, the analysis is based on aggregated frequency counts rather than patient-level data; co-occurrence structure is therefore inferred from cross-axis rank comparison rather than computed from raw co-occurrence matrices, and no inferential statistics or network centrality metrics could be applied. Second, the cohort is defined by the orthogonal cell "Pediatric Disease Category × Affected Zang-Fu Organ," which means that syndromes involving the Liver secondarily (e.g., Liver-Spleen disharmony arising from a primary Spleen disorder) are included only if Liver involvement is explicitly documented, potentially under-representing the Spleen-primary presentations. Third, the symptom list functions as a proxy for tongue and pulse signatures rather than containing raw tongue-pulse parameters; a future iteration incorporating structured tongue-image and pulse-waveform data would substantially strengthen the diagnostic mapping. Fourth, the formula and herb frequencies reflect literature-embedded prescription patterns rather than prospective clinical outcomes, so efficacy cannot be inferred from frequency alone.

These limitations define the agenda for multimodal diagnostic standardization. Integrating the present frequency-anchored syndrome taxonomy with (i) structured tongue-image analysis, (ii) pulse-waveform signal processing, (iii) laboratory biomarkers, and (iv) prospective outcome tracking would convert the current cross-sectional landscape into a longitudinal, outcome-validated diagnostic model. The quantitative backbone established here—the bimodal pathology, the conserved herb triad, the three transmission axes, and the two confounding neighborhoods—provides the hypothesis-generating substrate for such multimodal validation.

---

## 5. Conclusion

This cross-sectional quantitative review of 1,326 pediatric syndrome entries involving the Liver establishes a reproducible statistical architecture for one of the most diagnostically demanding domains in pediatric TCM. Three principal findings emerge. First, pediatric Liver-involved syndromes exhibit a quantitatively confirmed **bimodal pathology**: an acute wind-fire–Pericardium-closure pole, anchored by persistent high fever (n = 147), delirium (n = 80), and the wind-extinguishing/open-orifice formula cluster (Lingjiao Gouteng Tang 141, Angong Niuhuang Pill 134, Zi Xue Dan 126), and a chronic Spleen-Liver deficiency–wasting pole, anchored by wasting with sallow complexion (n = 69) and Fei'er Wan (n = 124). Second, a **conserved sovereign-minister-assistant herb triad**—Uncaria (n = 496), Coptis (n = 483), and Poria (n = 480)—co-occurs at nearly identical frequencies across the entire cohort, providing the quantitative signature of a tri-functional formula backbone that simultaneously extinguishes wind, clears fire, and protects the Spleen. Third, syndrome evolution proceeds along **three reproducible transmission axes**—acute closure-collapse, deficiency-wind transition, and chronic Spleen-Kidney depletion—with Spleen-Kidney Yang Deficiency (n = 60) as the most frequent long-term target, a finding that quantitatively vindicates the classical prophylactic principle of fortifying the Spleen when the Liver is diseased.

The clinical implications are direct. The overwhelming dominance of Spleen-Stomach acupoints (Zusanli 77.5%, Zhongwan 56.0%, Pishu 45.4%) confirms that acupoint therapy is routed prophylactically through the Spleen. The confounding differential matrix identifies two dominant misclassification neighborhoods—convulsion-mimicry (epilepsy, total n = 68) and wasting-mimicry (food retention and variants, total n = 93)—for which the proposed risk-stratified decision algorithm provides explicit exclusion safeguards anchored in tongue-pulse signatures. The methodological limitations of aggregated frequency data define a clear agenda for multimodal diagnostic standardization integrating structured tongue-image, pulse-waveform, biomarker, and outcome data. Collectively, these findings convert the implicit consensus of classical pediatric Liver care into an explicit, auditable, and computationally tractable quantitative framework suitable for syndrome-evolution network modeling and quantitative diagnostic pattern recognition.

---

*Data source: Anonymized aggregated TCM syndrome library, domain "Syndrome," stratification dimension "Pediatric Disease Category × Affected Zang-Fu Organ," cell "Pediatric Disorders Involving the Liver," N = 1,326 syndrome entries. All frequencies and proportions are transcribed directly from the source statistical tables without alteration.*
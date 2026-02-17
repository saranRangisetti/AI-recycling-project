# AI-Driven Recycling Project: Spectral Pseudo-Barcodes for Intelligent Plastic Sorting

## Project Overview

This project develops a novel approach to solving one of the biggest bottlenecks in plastic recycling: **accurately identifying and sorting different plastics at high speed**. Instead of relying on existing sorting technologies that read a plastic's inherent properties, we embed tiny amounts of specially engineered fluorescent nanoparticles (Mg-doped Zinc Oxide phosphors) into plastics during manufacturing. These nanoparticles glow with unique light signatures — functioning as invisible "barcodes" — that an AI system can read and decode at the recycling stage.

The project sits at the intersection of **materials science**, **machine learning**, and **circular economy operations**, and is conducted at the **University of South Florida**.

---

## The Problem

Global plastic production exceeds 400 million tonnes per year, yet less than 10% is effectively recycled. The core issue is not collection — it is **sorting**. Recycled plastic must be separated into highly pure streams of a single polymer type. Even small contamination (2–5% of the wrong plastic) ruins the batch and forces "downcycling" into lower-value products.

The current industry-standard sorting technology is **Near-Infrared (NIR) spectroscopy**, which identifies plastics by shining infrared light on them and reading the reflected spectrum. NIR has three critical weaknesses:

1. **Cannot see black plastics** — Carbon black pigment absorbs all NIR light, making ~15–20% of plastic waste invisible to the sorter.
2. **Cannot distinguish grades** — NIR tells you it is "PET" but not whether it is food-grade or industrial-grade PET.
3. **Carries no provenance information** — There is no way to know who made the plastic, what it contained, or how it should be recycled.

---

## Our Solution: Spectral Pseudo-Barcodes

We take a fundamentally different approach called **Tracer-Based Sorting (TBS)**:

### Step 1: Embed fluorescent nanoparticles during manufacturing
Tiny quantities (parts-per-million) of **Mg-doped ZnO phosphor nanoparticles** are added to the plastic resin when products are manufactured. These amounts are so small they do not affect the plastic's appearance, strength, or safety (ZnO is FDA-approved and already used in food packaging and sunscreen).

### Step 2: Create unique spectral fingerprints
By varying the synthesis parameters of the ZnO nanoparticles — specifically the **magnesium doping ratio**, **calcination temperature**, and **PVA surfactant mass** — we create phosphors that glow with distinctly different light patterns when excited by UV light. Each unique combination of parameters produces a different **photoluminescence (PL) emission spectrum**, effectively creating a library of distinguishable "colours" that serve as barcodes.

### Step 3: Decode with AI at the recycling plant
At the recycling facility, a UV light source excites the embedded nanoparticles, and a detector captures the resulting glow. A **machine learning model** (Random Forest classifier) analyses the spectrum and identifies which barcode is present — telling the system exactly what type of plastic it is, who made it, and how it should be sorted.

---

## Experimental Design

### Phosphor Synthesis

We synthesised **15 unique ZnO phosphor samples** using a PVA-stabilised sol-gel method, varying three parameters in a factorial design:

| Parameter | Values |
|-----------|--------|
| Mg molar doping ratio | 0.1, 0.2 |
| Calcination temperature | 700°C, 875°C, 950°C |
| PVA surfactant mass | 1g, 12g |

This produced 12 unique combinations (Sample IDs: 1, 2, 3, 4, 11, 12, 13, 14, 21, 22, 23, 24) plus 3 replicate samples (122, 222, 223) for reproducibility testing.

### Sample Parameter Table

| Sample ID | Mg % | Calcining Temp (°C) | PVA Mass (g) |
|-----------|------|---------------------|--------------|
| 1         | 0.2  | 875                 | 1            |
| 2         | 0.1  | 875                 | 12           |
| 3         | 0.1  | 875                 | 1            |
| 4         | 0.2  | 875                 | 12           |
| 11        | 0.2  | 700                 | 1            |
| 12        | 0.1  | 700                 | 12           |
| 13        | 0.1  | 700                 | 1            |
| 14        | 0.2  | 700                 | 12           |
| 21        | 0.2  | 950                 | 1            |
| 22        | 0.1  | 950                 | 12           |
| 23        | 0.1  | 950                 | 1            |
| 24        | 0.2  | 950                 | 12           |
| 122       | 0.1  | 700                 | 12           |
| 222       | 0.1  | 875                 | 12           |
| 223       | 0.1  | 950                 | 12           |

### Spectral Data Collection

Each sample was excited at **370 nm** using a spectrofluorometer, and its emission spectrum was recorded across **400–850 nm** at 1 nm resolution (~450 data points per spectrum). Additional measurements at 365 nm and 375 nm excitation were performed for bulk synthesis samples. **Fluorescence lifetime measurements** were also collected for selected samples under nitrogen atmosphere, yielding decay times of approximately **2.35 microseconds**.

---

## Machine Learning Pipeline

The AI component of the project transforms raw spectral data into accurate predictions of what barcode is present. The pipeline has four stages:

### Stage 1: Data Preprocessing
- Raw spectra are loaded and merged with synthesis parameter labels
- Each spectrum is normalised (Min-Max scaling to [0,1]) and standardised (z-score)

### Stage 2: Feature Engineering
Two complementary approaches extract meaningful features from the spectra:

**Gaussian Peak Fitting** — A Gaussian curve is fitted to each emission spectrum, extracting three physically meaningful parameters:
- **Amplitude (A):** How bright the peak emission is
- **Centre wavelength (λ₀):** Where the peak is located
- **Width (σ):** How broad or narrow the emission band is

**Principal Component Analysis (PCA)** — Reduces the ~450 wavelength channels down to 2–5 principal components that capture the most important spectral variations. PC1 and PC2 together capture the dominant variance, with PC1 driven by red-emission wavelengths and PC2 by blue-green wavelengths.

### Stage 3: Model Training
**Random Forest** models are trained using the combined feature set (PCA components + Gaussian parameters). The project explored a systematic progression of models:

1. Baseline Random Forest with Gaussian features only
2. Random Forest with 3-fold cross-validation
3. Random Forest using all PCA components
4. Random Forest using top-2 PCs only
5. Random Forest with top-5 combined features (PCs + Gaussian) per target
6. Per-target Random Forest models
7. Hyperparameter-tuned Random Forest via GridSearchCV

Both **regression** (predicting exact parameter values) and **classification** (predicting parameter categories) were performed.

### Stage 4: Evaluation
Models were evaluated using:
- **Regression:** R² and RMSE with 3-fold cross-validation and holdout test sets
- **Classification:** Accuracy, F1-score, and confusion matrices

---

## Key Results

### Classification Performance
| Target | Task | Result |
|--------|------|--------|
| Calcination Temperature | 3-class (700°C, 875°C, 950°C) | **~100% test accuracy** |
| PVA Mass | Binary (1g vs. 12g) | High accuracy |
| Mg Doping Ratio | Binary (0.1 vs. 0.2) | Moderate-high accuracy |

The standout result is that **calcination temperature can be identified with near-perfect accuracy** from the spectral data alone. This proves that the pseudo-barcode concept works — the AI can reliably "read" at least one encoded parameter.

### PCA Insights
- Samples cluster clearly by calcination temperature in PC1-PC2 space
- The three temperature groups (700°C, 875°C, 950°C) show minimal overlap
- Mg doping and PVA mass create subtler but still detectable spectral differences

### Feature Importance
- **PC1** is the strongest predictor of calcination temperature
- **Gaussian width and centre** are important for predicting Mg% and PVA mass
- The combination of PCA + Gaussian features outperforms either alone

### Fluorescence Lifetime
- Sample 4 showed a stable lifetime of τ ≈ 2.354 μs with <0.1% variation
- Lifetime provides an additional information channel beyond spectral shape

---

## Project Files and Data

### Datasets
| File | Description |
|------|-------------|
| `Synthesis ParametersCSVUTF8.csv` | Synthesis parameters for all 15 samples |
| `370nmExcitationallSamplesCSVUTF8.csv` | PL emission spectra (400–850 nm) for all samples at 370 nm excitation |
| `BulkSynthesisParametersSamples1and4CSVUTF8.csv` | Parameters for bulk synthesis experiments (Samples 1 and 4) |
| `BulkSpectraSamples1and4Excited365370375nmCSVUTF8.csv` | Spectra at multiple excitation wavelengths for Samples 1 and 4 |
| `lifetime measurements - sample-4 FL66YYLC.csv` | Fluorescence lifetime data for Sample 4 |
| `lifetime measurements - sample-223- in N2 FL66YYLC.csv` | Fluorescence lifetime data for Sample 223 |

### Code
| File | Description |
|------|-------------|
| `Copy_of_IntrotoDataFinalCodeThomasBrandtemKI(3).ipynb` | Main Jupyter notebook containing the full ML pipeline (22+ cells covering data loading, normalisation, EDA, Gaussian fitting, PCA, RF regression, RF classification, hyperparameter tuning) |

### Reference Literature
| File | Topic |
|------|-------|
| `Red luminescent and structural properties of Mg-doped ZnO phosphors.pdf` | Properties of Mg-doped ZnO phosphors |
| `Structuralandphotoluminescence propertiesofMgsubstitutedZnOnanoparticles.pdf` | Structural and PL properties of Mg-substituted ZnO |
| `Concentration-dependent behaviors of ZnO-reinforced PVA-ZnO NanoComposites.pdf` | PVA-ZnO nanocomposite behaviour |
| `Dielectric Anomaly in Mg Doped ZnO Thin Film.pdf` | Mg-doped ZnO thin film properties |
| `83043.pdf` | Additional reference material |

### Reports and Presentations
| File | Description |
|------|-------------|
| `Report.docx` | Strategic research gap analysis for business journal publication |
| `Research Update 5-21-25.docx` | Research progress update |
| `DataProjectPresentationThomasBrandtemKV.pdf` | Project presentation slides |
| `ThesisDefensePresentationThomasBrandtemKI.pptx` | Thesis defense presentation |
| `annotated-SaiSaran_FinalReport_IndependentStudy.pdf` | Independent study final report |

---

## Why This Matters: Real-World Impact

### For Recycling Operations
- Solves the **black plastic problem** that NIR cannot address
- Enables **grade-level sorting** (food-grade vs. industrial), unlocking closed-loop recycling
- Increases sorted stream purity, commanding **higher prices** for recycled resin

### For Manufacturers
- Provides a mechanism for **Extended Producer Responsibility** compliance
- Enables **brand-level traceability** of packaging through the waste stream
- Supports **ESG reporting** with verifiable recycling data

### For the Circular Economy
- Creates a **physical-to-digital bridge** for Digital Product Passports
- Reduces **information asymmetry** between producers and recyclers
- Shifts the economics from "downcycling" to **true closed-loop recycling**

### For Supply Chain Management
- Enables **verified material provenance** without relying on paper trails
- Supports **blockchain-enabled circularity** by providing a tamper-proof physical identifier
- Opens new **contract structures** between producers and recyclers based on verified quality

---

## Technology Comparison

| Feature | NIR Sorting (Current) | AI + Spectral Pseudo-Barcodes (Ours) |
|---------|----------------------|--------------------------------------|
| Black plastic identification | No | Yes |
| Polymer grade distinction | No | Yes |
| Manufacturer traceability | No | Yes |
| Works through contamination | Limited | Under investigation |
| Speed (industrial) | Proven at 2–4 m/s | To be validated |
| Infrastructure cost | Established | Requires PL sensor addition |
| Information encoded | Polymer type only | Customisable multi-parameter barcode |

---

## Team and Affiliation

- **University of South Florida**
- Key contributors: Sai Saran, Thomas Brandte (Max), and collaborators
- The project spans materials science (phosphor synthesis and characterisation), data science (ML pipeline development), and business strategy (operations management and circular economy framing)

---

## Future Directions

1. **Expand the phosphor library** — Add Europium (Eu) and Erbium (Er) co-doping to increase the number of distinguishable barcodes
2. **Polymer embedding tests** — Measure spectral properties of phosphors embedded in actual plastic matrices (PET, HDPE, PP)
3. **Industrial speed validation** — Test detection and classification at MRF conveyor belt speeds (2–4 m/s)
4. **Noise robustness studies** — Evaluate ML accuracy under simulated real-world conditions (dirt, aging, mixed waste)
5. **Cost-benefit modelling** — Quantify the economics of deploying tracer-based sorting at industrial scale
6. **Digital Product Passport integration** — Develop the software bridge between physical spectral readout and digital DPP infrastructure

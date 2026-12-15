# SINTESIS JATIM: East Java Stunting FPCM Panel Clustering & Web GIS

[![Live Dashboard](https://img.shields.io/badge/Live%20Web%20GIS-sintesis--jatim.netlify.app-10B981?style=for-the-badge&logo=netlify&logoColor=white)](https://sintesis-jatim.netlify.app/)
[![Competition](https://img.shields.io/badge/Competition-ASEC%202026%20(UNAIR)-0F172A?style=for-the-badge)](https://github.com/dzakysaswitra/sintesis-jatim-stunting-fpcm)
[![Method](https://img.shields.io/badge/Method-Fuzzy%20Possibilistic%20C--Means%20(FPCM)-F59E0B?style=for-the-badge)](#methodology--statistical-validation)

**SINTESIS JATIM** (*Sistem Informasi dan Navigasi Trajektori Intervensi Stunting Jawa Timur*) is a panel multivariate clustering study and interactive **Web GIS Decision Support Platform** built for the **Airlangga Statistics Essay Competition (ASEC) 2026** (Universitas Airlangga).

It transforms **4 years of panel data (`2021–2024`) across all 38 regencies and cities in East Java** into dynamic **Fuzzy Possibilistic C-Means (FPCM)** clusters, regional migration trajectories, and an open-access policy simulator designed for local planners (Bappeda, Dinas Kesehatan, and TPPS).

- **Live Interactive Dashboard:** [**https://sintesis-jatim.netlify.app/**](https://sintesis-jatim.netlify.app/)
- **Offline Standalone HTML:** Open [`dashboard/index.html`](./dashboard/index.html) directly in any browser without server hosting costs.

![SINTESIS JATIM Dashboard Overview](./assets/sintesis_dashboard_overview.png)

---

## Architecture & Pipeline Flow

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dzakysaswitra/sintesis-jatim-stunting-fpcm/main/assets/sintesis_architecture_light.svg" />
  <picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dzakysaswitra/sintesis-jatim-stunting-fpcm/main/assets/sintesis_architecture_light.svg" />
  <img src="./assets/sintesis_architecture.svg" alt="SINTESIS JATIM FPCM Architecture" />
</picture>
</picture>

---

## Methodology & Statistical Validation

Five **Indeks Khusus Penanganan Stunting (IKPS)** determinants (`2021–2024`) from BPS and Dinas Kesehatan Provinsi Jawa Timur were audited across all **38** regencies/cities (**152** panel observations):

- `X1`: Safe Drinking Water Access (%) — mean `95.88%`
- `X2`: Complete Basic Immunization (%) — mean `91.33%`
- `X3`: Exclusive Breastfeeding (%) — mean `73.07%`
- `X4`: Early Childhood Education / PAUD Participation (%) — mean `25.98%`
- `X5`: Health Insurance Coverage / JKN (%) — mean `63.14%`
- `Y`: Toddler Stunting Prevalence (%) — mean `18.73%` (range `6.40%`–`37.00%`)

### Pre-Clustering Multivariate Diagnostics

| Diagnostic Check | 2021 | 2022 | 2023 | 2024 | Conclusion |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Bartlett's Test of Sphericity (`p`)** | `0.00095` | `0.01247` | `0.00019` | `0.00006` | Significant correlation structure (`p < 0.05`) |
| **Kaiser-Meyer-Olkin (KMO)** | `0.5152` | `0.5669` | `0.6060` | `0.5451` | Adequate sampling (`KMO > 0.50`) |
| **Max VIF across `X1`–`X5`** | `1.70` | `1.55` | `1.54` | `2.02` | Free from multicollinearity (`VIF < 10`) |
| **Multivariate Outliers (Mahalanobis)** | `0` | `2` | `1` | `1` | Retained all 38 jurisdictions for policy completeness |

### Optimal Partition Selection (`c = 2` via FPCM)

Evaluating `c ∈ {2, 3, 4, 5}` using Partition Coefficient (**PC**), Partition Entropy (**PE**), Modified Partition Coefficient (**MPC**), and external one-way ANOVA on Stunting Prevalence (`Y`) confirmed **`c = 2`** (**Cluster 1: Vulnerable** vs **Cluster 2: Advantaged**) as optimal (`PC = 0.5890–0.6181`, `PE = 0.5876–0.6310`, **`F(Y) = 5.0299`**).

---

## Key Empirical Findings: 4-Category Migration Matrix (`2021–2024`)

Tracking annual cluster membership shifts revealed stark structural disparities — led by a **24.62 percentage-point gap in Health Insurance coverage** (`50.40%` Vulnerable vs `75.02%` Advantaged) and an **8.40 pp gap in Exclusive Breastfeeding**:

| Trajectory Category | Count | Regions | Policy Priority |
| :--- | :---: | :--- | :--- |
| **Upgrading (*Naik Kelas*)** | **2** | Kab. Bondowoso, Kab. Tuban | Achieved fastest stunting reduction (**-19.80 pp**) as health insurance reached `72.07%`; institutionalize convergence budgets via Regional Regulation (*Perbup*). |
| **Consistently Advantaged (*Konsisten Unggul*)** | **17** | 9 Autonomous Cities + 8 Industrial/Pantura Regencies | Stable low stunting (`16.73%`) and `85.55%` insurance coverage; focus on urban slum sanitation & lactation rooms. |
| **Downgrading (*Turun Kelas*)** | **4** | Kab. Kediri, Kab. Nganjuk, Kab. Ngawi, Kab. Ponorogo | Early-warning signal; activate rapid JKN reactivation & tightened Posyandu surveillance. |
| **Persistently Vulnerable (*Konsisten Rentan*)** | **15** | Concentrated in Madura, Tapal Kuda Timur & South Coast | Lowest social protection (`55.12%`); prioritize PBID health subsidies & piped water/sanitation infrastructure. |

---

## SINTESIS JATIM Platform Modules (5 Interactive Views)

1. **Executive Summary** — Provincial stunting KPIs, cluster split (`19` Advantaged / `19` Vulnerable in 2024), and RPJMD `≤ 12.0%` target tracker.
2. **Interactive Leaflet Web GIS** — Proportional-radius spatial map with instant regional trajectory cards.
3. **Head-to-Head 5D Radar Comparator** — Compares any regency/city against provincial benchmarks across all 5 IKPS indicators.
4. **Interactive Policy Simulator** — Projects provincial stunting reduction under simulated basic-service interventions.
5. **Open Master Data Matrix** — Filterable tabular database covering all 38 regencies/cities (`2021–2024`).

---

## Repository Structure

```text
sintesis-jatim-stunting-fpcm/
├── assets/
│   ├── sintesis_architecture.svg        # 4-stage FPCM & Web GIS architecture diagram
│   └── sintesis_dashboard_overview.png  # Live SINTESIS JATIM Web GIS screenshot
├── dashboard/
│   └── index.html                       # Standalone 5-module interactive Web GIS app
├── data/
│   ├── Data_Tableau_Jatim_Stunting.csv
│   ├── Hasil_Klaster_Panel_2021_2024.csv
│   └── Hasil_Trajektori_Migrasi_2021_2024.csv
├── notebooks/
│   └── Analisis_FPCM_Stunting_Jatim_Colab.ipynb
└── README.md
```

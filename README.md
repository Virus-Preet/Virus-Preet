<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1200&color=58A6FF&center=true&vCenter=true&width=680&lines=Quantitative+research+in+the+open;212+predictors+%C3%97+1%2C200+months;797%2C826+option+trades%2C+one+surface;Every+README+number+is+checked+by+a+test" alt="Typing SVG" />

<p>
  <a href="https://github.com/Virus-Preet/factor-zoo-lab"><img alt="Factor Zoo Lab" src="https://img.shields.io/badge/Factor%20Zoo%20Lab-212%20predictors%20%C3%97%201%2C200%20months-1f6feb?style=for-the-badge&logo=github&logoColor=white"></a>
  <a href="https://github.com/Virus-Preet/vol-surface-lab"><img alt="Vol Surface Lab" src="https://img.shields.io/badge/Vol%20Surface%20Lab-797%2C826%20option%20trades-1f6feb?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
  <img alt="Three.js" src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white">
  <img alt="License MIT" src="https://img.shields.io/badge/Open%20source-MIT-3fb950?style=for-the-badge&logo=opensourceinitiative&logoColor=white">
</p>

</div>

---

## 🧑‍🔬 About

I build self-contained quantitative research repos: a pinned public dataset, a
pipeline that reproduces its source numbers, and every claim in the README
re-derived by a test. My interest is the part of finance that is actually hard
to fake — multiple-testing control, out-of-sample decay, arbitrage-free
surfaces, execution.

On the research side I'm a **WorldQuant BRAIN Research Consultant** —
selected into the platform's consultant programme for systematic equity alpha
research — and I write up my independent labs here.

---

## 🧰 Stack & skills

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=py,cpp,ts,js,html,css,threejs,git,github,linux,bash,npm,vscode&theme=dark" alt="skill icons" />
  </a>
</p>

**Quant tooling** `NumPy` · `pandas` · `SciPy` · `Matplotlib` · `PyArrow / Parquet` · `openpyxl` · `pytest`
**Languages & web** `Python` · `C++` · `TypeScript` · `JavaScript` · `HTML / CSS` · `WebGL / Three.js` · `Bash`
**Workflow** `Git` · `Linux` · `npm / WXT` · `VS Code`
**Statistics for finance** multiple-testing control (Benjamini–Hochberg, Benjamini–Yekutieli, Holm, Bonferroni, Harvey–Liu–Zhu, bootstrap max-t) · out-of-sample decay · stochastic volatility (SSVI / SVI, Black-76, risk-neutral densities) · systematic alpha research

---

## 📊 Featured projects

### [Factor Zoo Replication Lab](https://github.com/Virus-Preet/factor-zoo-lab)

> Does the factor zoo survive multiple testing? A replication on the full
> Chen–Zimmermann *Open Source Asset Pricing* panel — **212 predictors, 1,200
> months (1926 → 2025)**.

| Test | Survivors |
| --- | --- |
| Uncorrected \|t\| > 1.96 | 174 / 212 (82%) |
| Benjamini–Hochberg FDR 5% | 167 (79%) |
| Harvey–Liu–Zhu \|t\| > 3.0 | 134 (63%) |
| Bootstrap max-t 95% (i.i.d. months, \|t\| > 3.44) | 107 (50%) |
| Bonferroni FWER 5% | 96 (45%) |
| Bootstrap max-t 95% (12-month blocks, \|t\| > 4.07) | 85 (40%) |

- The pipeline first reproduces the dataset's own published t-statistics
  **212 of 212** (to the source file's rounding), then runs the corrections on
  verified inputs.
- The zoo is far from independent: over the last 300 months the mean pairwise
  correlation is 0.047 and the effective number of independent bets is
  **12.3, not 194**.
- Published edges decay: after each predictor's original sample ends, mean
  monthly return drops **68.8 bp → 33.5 bp (−51%)** and the median t-stat
  **3.30 → 1.37**.
- Fully pinned (HuggingFace release `Data-Release-2026.10`, commit hash in
  `src/fetch_data.py`), 15 tests, `run_all.py` builds everything in ~5 s.

### [Vol Surface Lab](https://github.com/Virus-Preet/vol-surface-lab)

> Arbitrage-free implied volatility surfaces from free public option data:
> SSVI calibration, risk-neutral density extraction, and a formally tested
> relative-value signal.

| Result | Number |
| --- | --- |
| SSVI surface | 14 parameters for the whole surface (vs 55 for a free SVI fit), RMSE **3.4254** vol pts on BTC |
| Arbitrage | all six fitted surfaces butterfly- and calendar-clean by construction |
| Risk-neutral density | reprices to **7.58e-5** relative error; mass 0.99945–1.00000 |
| Panel | **797,826** option trades over 90 days (Bybit chain snapshot + Deribit history) |
| Signal | deviation from the surface mean-reverts with φ = **0.4234/day** (Newey–West t = 11.22); 32 of 60 grid variants survive Benjamini–Yekutieli |
| Honest caveat | the free SVI slice is not a usable benchmark out of sample — reported, not hidden |

- Frozen inputs ship with the repo, so a clone reproduces every artifact
  without downloading anything.
- 77 tests, including 12 that re-derive each README number from `results/`.

---

## 🛠️ Also building

| Project | What it is |
| --- | --- |
| [Kavach](https://github.com/Virus-Preet/Kavach) | A local privacy shield for AI chats. A Chrome/Firefox extension that finds Indian personal data (Aadhaar, PAN, bank, names, addresses) in pasted text, screenshots, PDFs and PowerPoint files and masks it **on-device** before it reaches ChatGPT, Gemini or Claude — OCR, QR/barcode and face blurring, reversible placeholders. *Hacktoberfest Hack Day Pune 2026, Track 1: Best Open-Source AI Project.* MIT. |
| [minigit](https://github.com/Virus-Preet/minigit) | Git rebuilt from scratch in dependency-free Python: object store, SHA-1 content addressing, trees, commits, branches, staging area. It writes **real Git objects**, so `git log` reads its repositories. *Hello FOSS 2026* (WnCC, IIT Bombay). |
| [portfolio](https://github.com/Virus-Preet/portfolio) | Personal site with a hand-written Three.js scene — [preet-portfolio-nu.vercel.app](https://preet-portfolio-nu.vercel.app) |

---

## 🎯 Fun facts from the labs

- 🧮 **The factor zoo is smaller than it looks** — 194 published predictors are worth about **12.3 independent bets**.
- 📉 **Edges decay** — the mean predictor loses **51%** of its monthly return after its sample ends.
- 🎲 **One 14-parameter surface beats 55** — and still reprices a risk-neutral density to 7.58e-5.
- 🕵️ **0 bytes leave your laptop** — Kavach masks Aadhaar numbers, QR codes and faces locally before the chat ever sees them.

---

## 📈 GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Virus-Preet&theme=tokyonight&hide_border=true" alt="streak stats" />
</p>

---

## 🚀 Currently

- Extending the lab series: **market impact and execution scheduling**, then
  **order-flow-imbalance stat arb**.
- Interested in reproducible quantitative finance, open datasets and peer
  review of research code.

<p align="center"><sub>Every number above is taken from the linked repo's own verified results.</sub></p>

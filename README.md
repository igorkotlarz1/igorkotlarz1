<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Igor Kotlarz — foundation models × satellite data × earth observation" src="./assets/header-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/igorkotlarz"><img src="https://img.shields.io/badge/LinkedIn-igorkotlarz-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Focus-Earth_Observation_×_ML-2dd4bf?style=for-the-badge&logo=satellite&logoColor=white" alt="Focus">
  <img src="https://img.shields.io/badge/Based_in-Silesia,_PL-f0a35e?style=for-the-badge" alt="Location">
</p>

```text
$ whoami
igor — CS engineering student @ Silesian University of Technology (Politechnika Śląska)
       I squeeze Earth-observation models until they fit on a satellite.

$ cat mission.log
[ NOW  ] final semester · engineering thesis: foundation models compressed for on-board satellite hardware
[ NOW  ] FieldEye — drone-borne crop anomaly detection (RPi + FPGA + camera)
[ NEXT ] thesis defense · 02/2027
[ NEXT ] MSc in ML / computer vision / Earth observation
[ ALWAYS ] hackathons — as many as the calendar physically allows
```

## 🛰️ Current mission

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/mission-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/mission-light.svg">
  <img alt="Pipeline: foundation model → compression → INT8 model → Vitis AI → AMD Versal AI Edge" src="./assets/mission-dark.svg" width="100%">
</picture>

**Foundation Models in Orbit: Hardware-Aware Knowledge Distillation and Quantization for FPGA-Based Satellite Computers** *(working title)*

Geospatial foundation models like **Prithvi-EO-2.0** and **TerraMind** are trained on the ground. A satellite has a tight power and memory budget. My thesis compresses their tiny variants, **Prithvi-EO-2.0-tiny** and **TerraMind-1.0-tiny**, for wildfire **burn scar segmentation** on HLS Burn Scars, and compares full precision on a PC with INT8 on **AMD Versal AI Edge**. The work is in progress, so there are no results yet.

| Step | Idea |
|---|---|
| **Full-precision baseline** | train and measure both models on a PC |
| **Post-training quantization** | convert the trained model to INT8 with a small calibration set |
| **Knowledge distillation** *(planned)* | train a small student to reproduce a large teacher |
| **On-board benchmark** | burn scar IoU, size, latency, throughput, memory, power and the NPU vs CPU split |

Paper target: IEEE IGARSS 2027.

The code repository is private while the thesis is in progress.

## 🚀 Flight log

<table>
<tr>
<td width="50%" valign="top">

### 🌾 FieldEye
**Crop anomaly detection from drone flights.** A custom payload with a camera, Raspberry Pi, sensors and an FPGA for on-board image processing. Team PBL project at university.

`Python` `Computer Vision` `Raspberry Pi` `FPGA`

[→ Fieldeye-Dev/fieldeye_models_prototype](https://github.com/Fieldeye-Dev/fieldeye_models_prototype) · AI software, team repo

</td>
<td width="50%" valign="top">

### 🛰️ HYPERVIEW Challenge
**Soil chemistry from 150 spectral bands.** P, K, Mg and pH estimated from hyperspectral field patches (ESA Φ-lab challenge). The pipeline uses mask-aware smoothing, spectral derivatives, per-target feature selection and leak-free repeated CV.

`Python` `scikit-learn` `XGBoost` `Remote Sensing`

[→ igorkotlarz1/io-hyperview-challenge](https://github.com/igorkotlarz1/io-hyperview-challenge)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🐷 Skarbonka
**Local-first app for settling household expenses.** Import a bank CSV, let rules and ML categorise the spending, untick what's personal, and get a PDF + Excel settlement in a Gmail draft. No transaction ever reaches a cloud AI.

`FastAPI` `PostgreSQL` `scikit-learn` `React`

[→ igorkotlarz1/skarbonka](https://github.com/igorkotlarz1/skarbonka)

</td>
<td width="50%" valign="top">

### ☕ Quadernote
**My notebook for learning Italian.** Words typed in class are saved offline, a dictionary built from open data and then the Claude API fill the gaps, and FSRS spaced repetition picks what to review.

`React` `TypeScript` `FastAPI` `PostgreSQL` `Claude API`

[→ igorkotlarz1/quadernote](https://github.com/igorkotlarz1/quadernote)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💧 Waternet Graph ETL
**From a water network file to a graph you can trust.** EPANET data is checked by 16 dbt rules in PostGIS, a quality gate stops broken objects, and only clean data reaches Neo4j. A seeded error injector measures the rules. Course project.

`Python` `PostGIS` `dbt` `Neo4j`

[→ igorkotlarz1/waternet-graph-etl](https://github.com/igorkotlarz1/waternet-graph-etl)

</td>
<td width="50%" valign="top">

### ☀️ SolarSight
**Solar PV production forecasting, hackathon-built** at ETHSilesia 2026 (Tauron AI Challenge). I built the Flask backend, the weather-API orchestration and a *what-if* simulation endpoint.

`Python` `Flask` `Forecasting` `REST`

[→ Fieldeye-Dev/Solar-Sight](https://github.com/Fieldeye-Dev/Solar-Sight)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🚶 Walk Cycle EDA
**Does cognitive load erase gait differences?** Motion-capture data from autistic and control walkers, analysed with non-parametric tests and effect sizes. Under a Stroop task the differences mostly disappear.

`R` `tidyverse` `Mann–Whitney U` `Cohen's d`

[→ igorkotlarz1/Walk-cycle-EDA](https://github.com/igorkotlarz1/Walk-cycle-EDA)

</td>
<td width="50%" valign="top">

### ⚡ Sobel SIMD
**Edge detection in hand-written x64 assembly.** The Sobel operator written twice, as scalar C++ and as SSE assembly that computes 8 pixels per instruction, behind a C# app that benchmarks the two. The assembly runs about 4× faster than plain C++ and comes with a test harness that checks it pixel by pixel and verifies the Windows calling convention.

`x64 ASM` `SSE` `C++` `C#`

[→ igorkotlarz1/sobel-edge-detection](https://github.com/igorkotlarz1/sobel-edge-detection)

</td>
</tr>
</table>

## 🧰 Payload

<p>
  <img src="https://skillicons.dev/icons?i=py,pytorch,sklearn,c,cpp,java,spring,flask,postgres,docker,linux,raspberrypi,opengl,git&perline=14" alt="Tech stack">
</p>

<p>
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA">
  <img src="https://img.shields.io/badge/MPI-parallel_computing-555?style=flat-square" alt="MPI">
  <img src="https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white" alt="Neo4j">
  <img src="https://img.shields.io/badge/PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostGIS">
  <img src="https://img.shields.io/badge/Sentinel--2-remote_sensing-2dd4bf?style=flat-square" alt="Sentinel-2">
  <img src="https://img.shields.io/badge/Hyperspectral-imaging-f0a35e?style=flat-square" alt="Hyperspectral imaging">
</p>

**ML / EO:** foundation models, transfer learning, hyperspectral imaging, remote sensing · **Data:** ETL, data warehousing, SQL, graph and spatial databases · **Systems:** parallel computing (CUDA, MPI), systems programming in C/C++, computer graphics

📜 Corporate Readiness Certificate: *Data Science in Practice* (2025) · *Data & AI Fundamentals* (2026)

## 🏔️ Off-orbit

```text
climbing  ██████████  10 years on the rock, still falling off it
sailing   ██████▒▒▒▒  reading wind is just feature engineering
running   ████▒▒▒▒▒▒  half-marathon build, Feb 2027
guitar    ███████▒▒▒  metalhead, unapologetically
```

## 📫 Ground station

Up for **hackathon teams, research collaborations and Earth-observation side quests**. The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/igorkotlarz).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg">
  <img alt="ground station signing off" src="./assets/footer-dark.svg" width="100%">
</picture>

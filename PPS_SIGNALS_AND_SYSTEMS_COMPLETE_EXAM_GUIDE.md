# Principles of Signals and Systems (ES3106CS) — Complete Semester Examination Study Guide

**Subject:** Principles of Signals and Systems (`ES3106CS`)  
**Programme:** B.Tech. Computer Science and Engineering (CSE) — V Semester (CBCS)  
**Examination Scheme:** External Marks: `70` | Internal Marks: `30` | Credits: `3` | L–T–P: `3–0–0`  
**External Exam Format (Verified from Previous Papers):** `3 Hours` | `Part-A: 5 × 2 = 10 Marks` | `Part-B: 5 × 12 = 60 Marks` (One `(a, b) OR (c, d)` pair per Unit)  
**Prepared For:** Intensive Final-Night & Examination-Day Preparation (Starting from Mathematical Fundamentals to Full University Exam Mastery)

> **Transform Convention Notice (Strictly Followed Throughout This Guide):**
> - **Continuous-Time Fourier Transform (CTFT):** $X(j\omega) = \int_{-\infty}^{\infty} x(t)e^{-j\omega t}\,dt$, $\quad x(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} X(j\omega)e^{j\omega t}\,d\omega$ (angular frequency $\omega = 2\pi f$ in rad/s). Where papers write $X(\omega)$ or $X(w)$, it denotes the exact same $X(j\omega)$.
> - **Discrete-Time Fourier Transform (DTFT):** $X(e^{j\omega}) = \sum_{n=-\infty}^{\infty} x[n]e^{-j\omega n}$, $\quad x[n] = \frac{1}{2\pi}\int_{-\pi}^{\pi} X(e^{j\omega})e^{j\omega n}\,d\omega$ ($\omega$ in rad/sample, $2\pi$-periodic).
> - **Bilateral Laplace Transform:** $X(s) = \int_{-\infty}^{\infty} x(t)e^{-st}\,dt$; **Unilateral Laplace Transform** (for differential equations with initial conditions): $\mathcal{L}_u\{x(t)\} = \int_{0^-}^{\infty} x(t)e^{-st}\,dt$.
> - **Bilateral Z-Transform:** $X(z) = \sum_{n=-\infty}^{\infty} x[n]z^{-n}$; **Unilateral Z-Transform:** $X_u(z) = \sum_{n=0}^{\infty} x[n]z^{-n}$.
> - **Discrete-Time Indexing Note:** Previous papers write both $x[n]$ and $x(n)$ for discrete sequences; both notations are preserved verbatim in PYQ transcriptions and unified cleanly in derivations.

---

## Table of Contents

1. [Resource Inventory](#1-resource-inventory)
2. [Official Syllabus](#2-official-syllabus)
3. [Complete Syllabus Coverage Matrix](#3-complete-syllabus-coverage-matrix)
4. [Previous-Year Question Paper Analysis](#4-previous-year-question-paper-analysis)
5. [Question Frequency Analysis](#5-question-frequency-analysis)
6. [Preparation Priority Ranking](#6-preparation-priority-ranking)
7. [Unit I — Introduction to Signals and Systems](#7-unit-i--introduction-to-signals-and-systems)
8. [Unit II — Fourier Transform](#8-unit-ii--fourier-transform)
9. [Unit III — Sampling, Convolution and Correlation](#9-unit-iii--sampling-convolution-and-correlation)
10. [Unit IV — Laplace Transform](#10-unit-iv--laplace-transform)
11. [Unit V — Z-Transform](#11-unit-v--z-transform)
12. [Extensive Mathematical Derivations Summary](#12-extensive-mathematical-derivations-summary)
13. [Detailed Diagrams, Waveforms, Pole-Zero & ROC Plots Index](#13-detailed-diagrams-waveforms-pole-zero--roc-plots-index)
14. [Solved Numerical Problem Bank (Verified Step-by-Step)](#14-solved-numerical-problem-bank-verified-step-by-step)
15. [Previous-Year Questions with Complete Model Answers](#15-previous-year-questions-with-complete-model-answers)
16. [Internal / Custom Sessional Paper Analysis & Complete Answers](#16-internal--custom-sessional-paper-analysis--complete-answers)
17. [Important Comparison Tables](#17-important-comparison-tables)
18. [Complete Formula Sheet (Units I–V)](#18-complete-formula-sheet-units-iv)
19. [Short-Answer Question Bank (55 Exam Questions)](#19-short-answer-question-bank-55-exam-questions)
20. [Long-Answer Question Bank (12-Mark University Questions)](#20-long-answer-question-bank-12-mark-university-questions)
21. [Model Examination Paper (70 Marks) & Complete Solutions](#21-model-examination-paper-70-marks--complete-solutions)
22. [Diagram Practice Checklist](#22-diagram-practice-checklist)
23. [Final Revision Notes & Common Mistakes](#23-final-revision-notes--common-mistakes)
24. [References with Filenames and Page Numbers](#24-references-with-filenames-and-page-numbers)

---

## 1. Resource Inventory

A complete recursive inspection of `/run/media/admino/New Volume/User/Desktop/Fear/PPS` discovered **5 academic image files** (representing **3 complete examination question papers**: 2 university semester papers and 1 internal sessional examination paper). **No textbooks, official syllabus PDFs, or lecture notes** were present in the directory; therefore, the Official Syllabus supplied in the task specification serves as the authoritative syllabus, and standard university mathematical conventions (matching the discovered papers) are used for supplementary derivations.

| Filename | Format | Content | Pages | Relevance | Inspection Status |
|---|---|---|---|---|---|
| `WhatsApp Image 2026-12-19 at 8.59.24 PM.jpeg` | JPEG | Past Paper: `SS Sem 2025(Dec)`, B.Tech. (ECE) III-Sem (CBCS), *Signals and Systems*, Page 1 of 2 (Part-A Q1a–e; Part-B Q2a–d, Q3a–b) | 1 (of 2) | **High** — Official university 70M semester pattern | **Fully Inspected** (High-res + cropped zoom) |
| `WhatsApp Image 2026-12-19 at 8.59.25 PM.jpeg` | JPEG | Past Paper: `SS Sem 2025(Dec)` (Code `4774/9`), Page 2 of 2 (Part-B Q3c–d, Q4a–d, Q5a–d, Q6a–d) | 1 (of 2) | **High** — Official university 70M semester pattern | **Fully Inspected** (High-res + cropped zoom) |
| `WhatsApp Image 2026-12-19 at 8.59.25 PM (1).jpeg` | JPEG | Past Paper: `sem 2026 3-1` (Code `4986/6`), B.Tech. (CSE, IT) V-Sem (CBCS), *Principles of Signals and Systems*, Page 1 of 2 (Part-A Q1a–e; Part-B Q2a–d, Q3a–d) | 1 (of 2) | **Critical** — Exact CSE V-Sem 70M paper | **Fully Inspected** (High-res + cropped zoom) |
| `WhatsApp Image 2026-12-19 at 8.59.26 PM.jpeg` | JPEG | Past Paper: `sem 2026 3-1` (Code `4986/6`), Page 2 of 2 (Part-B Q4a–d, Q5a–d, Q6a–d) | 1 (of 2) | **Critical** — Exact CSE V-Sem 70M paper | **Fully Inspected** (High-res + cropped zoom) |
| `WhatsApp Image 2026-12-19 at 8.59.27 PM.jpeg` | JPEG | Kakatiya University College of Engg. & Tech. (Warangal), B.Tech. (III-Yr V-Sem CSE) II-Sessional Exam (`30-11-2026`), *Principles of Signals and Systems*, 25 Marks (Set by Mr. K. Saitharun) | 1 | **High** — Internal faculty question focus | **Fully Inspected** (High-res) |

> **Resource Gap Note:** Zero textbooks, PDF notes, or official syllabus documents exist inside the folder. All explanations, derivations, and missing syllabus subtopics (such as Overlap-Save, Autocorrelation/Cross-correlation numericals, Cascade/Parallel realizations, Contour integration details if not asked in 2025) are supplemented from standard engineering mathematics and verified computationally, while strictly preserving the exact terminology and structure of the Official Syllabus.

---

## 2. Official Syllabus

### UNIT I – Introduction to Signals and Systems
1. Introduction to Signals and Systems
2. Classification of signals
3. Operations on signals
4. Types of systems
5. Exponential Fourier series
6. Trigonometric Fourier series
7. Dirichlet's conditions

### UNIT II – Fourier Transform
1. Representation of aperiodic signals
2. Introduction to Fourier transform
3. Convergence of Fourier transform
4. Properties of Fourier transform
5. Fourier transform of periodic signals
6. Singularity functions
7. Parseval's theorem
8. Energy spectral density
9. Development of Discrete Time Fourier Transform (DTFT)
10. Convergence issues associated with DTFT

### UNIT III – Sampling, Convolution and Correlation
#### A. Sampling
1. Sampling of continuous-time signals
2. Sampling theorem
3. Aliasing effect
4. Reconstruction of a signal and its samples
#### B. Convolution and Correlation
1. Convolution integral
2. Properties of convolution
3. Graphical method of convolution
4. Convolution of discrete-time signals
5. Overlap-add method
6. Overlap-save method
7. Definition of correlation
8. Autocorrelation
9. Properties of autocorrelation
10. Cross-correlation of signals

### UNIT IV – Laplace Transform
1. Review of Laplace transforms
2. Region of convergence
3. Properties of Laplace transform
4. Poles and zeros
5. Relation between Laplace and Fourier transforms
6. Inverse Laplace transform
7. Solutions to differential equations
8. System behaviour

### UNIT V – Z-Transform
1. Definition of Z-transform
2. Properties of Z-transform
3. Region of convergence of Z-transform
4. Inverse Z-transform using inspection
5. Partial fraction expansion
6. Power series expansion
7. Contour integration methods
8. Parseval's relation
9. Analysis of discrete-time systems using Z-transform
10. Realization of discrete-time systems: Direct form, Cascade form, Parallel form

> **Terminology Alignment Note:** Notice that in `sem 2026 3-1` (Code `4986/6`), Q6(c) uses *"long division method"* — this corresponds directly to **Power series expansion** in Unit V Topic 6. Similarly, `4986/6` Q6(b) uses *"contour integral method or residue method"* — corresponding to **Contour integration methods** in Unit V Topic 7.

---

## 3. Complete Syllabus Coverage Matrix

| Unit | Syllabus Topic | Covered in Notes | Derivations | Labelled Diagram(s) | Solved Numericals | Appeared in Papers? |
|---|---|---|---|---|---|---|
| **I** | 1. Introduction to Signals & Systems | Sec. 7.1 | — | `u1_ct_dt_periodic_aperiodic.svg` | Ex. 1–2 | Foundation |
| **I** | 2. Classification of signals | Sec. 7.2 | Energy/Power, Even/Odd | `u1_signal_classification.svg`, `u1_even_odd_decomp.svg`, `u1_energy_power_det_rand.svg` | Yes (5 solved) | **Yes** (2025 Q1a, Q2d; 2026 Q1a) |
| **I** | 3. Operations on signals | Sec. 7.3 | Time scaling/shift order | `u1_time_amplitude_ops.svg`, `u1_elementary_signals.svg` | Yes (4 solved) | **Yes** (Sessional Q2.1-iii) |
| **I** | 4. Types of systems | Sec. 7.4 | Linearity, TI, Causality, BIBO tests | `u1_system_properties.svg` | Yes (4 solved) | **Yes** (2025 Q2a; 2026 Q2a, Q2d) |
| **I** | 5. Exponential Fourier series | Sec. 7.5 | $C_k$ derivation & trig link | `u1_fourier_series_waves.svg` | Yes (3 solved) | **Yes** (2025 Q2c; 2026 Q2b) |
| **I** | 6. Trigonometric Fourier series | Sec. 7.6 | $a_0, a_n, b_n$ & symmetry | `u1_fourier_series_waves.svg` | Yes (3 solved) | **Yes** (2025 Q2b; 2026 Q2c) |
| **I** | 7. Dirichlet's conditions | Sec. 7.7 | Convergence criteria | `u1_fourier_series_waves.svg` | Conceptual | Supporting |
| **II** | 1–2. Aperiodic signals & Intro to FT | Sec. 8.1–8.2 | FS → FT limit derivation | `u2_ft_rect_spectrum.svg` | Yes (4 solved) | **Yes** (2025 Q3a,c; 2026 Q3d; Sess. 2.1) |
| **II** | 3. Convergence of FT | Sec. 8.3 | Absolute integrability | — | Conceptual | Supporting |
| **II** | 4. Properties of FT | Sec. 8.4 | All 12 proofs | `u1_time_amplitude_ops.svg` | Yes (4 solved) | **Yes** (2025 Q1b, Q3b; 2026 Q3a,c; Sess. 2.1-iii, 2.2) |
| **II** | 5. FT of periodic signals | Sec. 8.5 | Impulse train $2\pi\sum C_k\delta(\omega-k\omega_0)$ | `u2_ft_exp_periodic.svg` | Yes (2 solved) | Supplementary (2026 Q2b link) |
| **II** | 6. Singularity functions | Sec. 8.6 | $\delta(t), u(t), r(t), \text{sgn}(t)$ FT | `u2_singularity_esd_parseval.svg` | Yes (2 solved) | **Yes** (2026 Q1b; Sess. 2.1-i) |
| **II** | 7–8. Parseval's theorem & ESD | Sec. 8.7–8.8 | Full proof + $E = \frac{1}{2\pi}\int |X|^2 d\omega$ | `u2_singularity_esd_parseval.svg` | Yes (2 solved) | **Yes** (2025 Q3d; 2026 Q3b) |
| **II** | 9–10. DTFT development & Convergence | Sec. 8.9–8.10 | Sampling → DTFT, $l_1/l_2$ | `u2_dtft_periodic_spectrum.svg` | Yes (2 solved) | **Yes** (Sessional Q1.1) |
| **III-A** | 1–4. Sampling, Theorem, Aliasing, Recon. | Sec. 9.1–9.4 | Full Nyquist proof + Sinc interp. | `u3_sampling_aliasing_recon.svg` | Yes (4 solved) | **Yes** (2025 Q4c; 2026 Q1c; Sess. 1.2, 1.6, 3.1) |
| **III-B** | 1–3. Conv. Integral, Props, Graphical | Sec. 9.5–9.7 | Folding/shifting/limits | `u3_graphical_conv_stages.svg` | Yes (4 solved) | **Yes** (2025 Q4b,d; 2026 Q4a,d) |
| **III-B** | 4. Discrete-time convolution | Sec. 9.8 | Tabular & graphical | `u3_dt_conv_ola_ols.svg` | Yes (3 solved) | **Yes** (2026 Q4b) |
| **III-B** | 5–6. Overlap-Add & Overlap-Save | Sec. 9.9–9.10 | Block zero-pad & discard | `u3_dt_conv_ola_ols.svg` | Yes (2 solved) | **Yes** (OLA: 2025 Q4a & 2026 Q4c) |
| **III-B** | 7–10. Correlation, Auto & Cross | Sec. 9.11–9.13 | Properties & delay proof | `u3_correlation.svg` | Yes (3 solved) | **Yes** (2025 Q1c) |
| **IV** | 1. Review of Laplace transforms | Sec. 10.1 | Bilateral vs Unilateral | `u4_s_plane_roc.svg` | Yes (3 solved) | **Yes** (2025 Q1d; 2026 Q1d; Sess. 1.3) |
| **IV** | 2. Region of convergence (ROC) | Sec. 10.2 | All 8 ROC properties | `u4_s_plane_roc.svg` | Yes (3 solved) | **Yes** (2025 Q1d; 2026 Q1d,e, Q5d; Sess. 1.4) |
| **IV** | 3. Properties of Laplace transform | Sec. 10.3 | Time int., s-diff, conv., IVT/FVT | — | Yes (3 solved) | **Yes** (2025 Q5a; 2026 Q5b) |
| **IV** | 4–5. Poles/zeros & Laplace–Fourier | Sec. 10.4–10.5 | $s=\sigma+j\omega$, $j\omega\in\text{ROC}$ | `u4_s_plane_roc.svg`, `u4_diffeq_response.svg` | Yes (2 solved) | **Yes** (2026 Q1e; Sess. 4.1) |
| **IV** | 6. Inverse Laplace transform | Sec. 10.6 | PFE (distinct/repeated/complex) | — | Yes (4 solved) | **Yes** (2025 Q5b,c; 2026 Q5c; Sess. 4.1) |
| **IV** | 7–8. Differential eqns & System behaviour | Sec. 10.7–10.8 | ZIR + ZSR + $H(s)$ | `u4_diffeq_response.svg` | Yes (3 solved) | **Yes** (2025 Q5d; 2026 Q5a; Sess. 4.2) |
| **V** | 1. Definition of Z-transform | Sec. 11.1 | Bilateral vs Unilateral | `u5_z_plane_roc.svg` | Yes (3 solved) | **Yes** (2025 Q1e, Q6c; Sess. 1.5, 3.2) |
| **V** | 2. Properties of Z-transform | Sec. 11.2 | Shift, z-diff, conv., IVT/FVT | — | Yes (3 solved) | **Yes** (2026 Q6a) |
| **V** | 3. Region of convergence (ROC) | Sec. 11.3 | Unit circle, causality, stability | `u5_z_plane_roc.svg` | Yes (3 solved) | **Yes** (2025 Q6a,b; 2026 Q6b,c) |
| **V** | 4–7. Inverse ZT (Insp, PFE, Power, Contour) | Sec. 11.4–11.7 | All 4 methods worked | `u5_z_plane_roc.svg` | Yes (6 solved) | **Yes** (2025 Q6b; 2026 Q6b,c) |
| **V** | 8. Parseval's relation | Sec. 11.8 | Contour/unit circle proof | — | Yes (1 solved) | Syllabus mandatory |
| **V** | 9. Analysis of DT systems | Sec. 11.9 | Difference eq., $H(z)$, BIBO | `u5_z_plane_roc.svg` | Yes (2 solved) | **Yes** (2025 Q6d; 2026 Q6d) |
| **V** | 10. Realization (Direct, Cascade, Parallel) | Sec. 11.10 | DF-I, DF-II, Cascade, Parallel | `u5_realization_direct.svg`, `u5_realization_cascade_parallel.svg` | Yes (4 forms on 1 $H(z)$) | **Yes** (2025 Q6d; 2026 Q6d) |

**Verified Syllabus Coverage:** `49 / 49` syllabus sub-topics (`100%`) are explicitly covered with mathematical derivations, diagrams, and solved numericals.

---

## 4. Previous-Year Question Paper Analysis

### Structural Pattern of the 70-Mark University Semester Examination
Both external papers (`SS Sem 2025(Dec)` [Code `4774/9`] and `sem 2026 3-1` [Code `4986/6`]) follow an **identical** CBCS structure:
- **Duration:** `3 Hours` | **Maximum Marks:** `70`
- **PART-A (10 Marks):** Question 1 has 5 compulsory short-answer subquestions `1(a)` through `1(e)` (`5 × 2 = 10 Marks`), mapping cleanly **1 question per Unit (Units I–V)**.
- **PART-B (60 Marks):** Questions `2, 3, 4, 5, 6` (`5 × 12 = 60 Marks`), mapping cleanly **1 major question per Unit**:
  - **Q2 → Unit I** (`(a, b)` OR `(c, d)`)
  - **Q3 → Unit II** (`(a, b)` OR `(c, d)`)
  - **Q4 → Unit III** (`(a, b)` OR `(c, d)`)
  - **Q5 → Unit IV** (`(a, b)` OR `(c, d)`)
  - **Q6 → Unit V** (`(a, b)` OR `(c, d)`)
- **Numerical vs. Theoretical Balance:** Approximately **75–80% numerical/derivation** and **20–25% conceptual properties/statements**. Pure essay questions are rare; even "theory" questions demand equations, proofs, and waveforms (e.g., Sampling Theorem proof, FT/LT/ZT property proofs, ROC properties).

### Paper-by-Paper Breakdown

1. **Paper 1: `SS Sem 2025(Dec)` — Code `4774/9` (B.Tech. ECE III-Sem CBCS, 70 Marks)**
   - **Part-A:** Q1(a) Even/odd discrete signal [U-I]; Q1(b) FT via duality [U-II]; Q1(c) Autocorrelation properties for periodic signals [U-III]; Q1(d) LT & ROC of $-e^{-at}u(-t)$ [U-IV]; Q1(e) ZT of $(1/3)^n u(-n-1)$ [U-V].
   - **Part-B:**
     - **Q2 (Unit I):** `(a)` System properties ($y(t)=x(t)+x(t-3)+\int_0^t x(\tau)d\tau$) + `(b)` Trig. FS of graphical square wave ($T=6$) **OR** `(c)` Time-domain signal from $C_k = 1/(2+jk)$ + `(d)` Energy/power test ($2e^{j3n}$ and $(-0.5)^n u(n)$).
     - **Q3 (Unit II):** `(a)` FT of $e^{-at}u(t)$ and $\text{rect}(t/\tau)$ + `(b)` Prove FT time-shift, time-diff, freq-shift **OR** `(c)` FT of triangular pulse $\frac{1}{\tau}(1 - |t|/\tau)$ + `(d)` Develop Energy Density Spectrum expression.
     - **Q4 (Unit III):** `(a)` Overlap-add convolution ($h=\{1,-1\}$, $x=\{1,2,3,4,4,3,2,1\}$) + `(b)` Graphical convolution ($u(t) * e^{-at}u(t)$) **OR** `(c)` Sampling theorem proof + aliasing waveforms + `(d)` Convolution $e^{-2t}u(t) * u(t+2)$.
     - **Q5 (Unit IV):** `(a)` Prove LT time integration & s-differentiation + `(b)` Inverse LT of $\frac{2s+4}{s^2+4s+3}$ with $-3<\text{Re}(s)<-1$ **OR** `(c)` Inverse LT of $\frac{s+1}{s^3+4s^2+6s+4}$ + `(d)` Differential eq. $y''+6y'+8y = x'(t)+x(t)$ with $y(0)=1, y'(0)=3, x(t)=u(t)$.
     - **Q6 (Unit V):** `(a)` ROC properties of ZT + `(b)` Inverse ZT of $\frac{3-\frac{5}{6}z^{-1}}{(1-\frac{1}{4}z^{-1})(1-\frac{1}{3}z^{-1})}$ for $\frac{1}{4}<|z|<\frac{1}{3}$ **OR** `(c)` ZT of $n^2 u(n)$, $(n-3)u(n-3)$, $(n-3)u(n)$ + `(d)` Direct Form II for $y(n)-5y(n-1)+6y(n-2) = x(n)+2x(n-1)+50x(n-2)$.

2. **Paper 2: `sem 2026 3-1` — Code `4986/6` (B.Tech. CSE/IT V-Sem CBCS, 70 Marks)**
   - **Part-A:** Q1(a) Energy/power classification ($e^{-2t}u(t)$, $\sin(10t)$) [U-I]; Q1(b) FT of $\text{sgn}(t)$ [U-II]; Q1(c) Nyquist rate & interval ($1+\cos 2000\pi t + \sin 4000\pi t$) [U-III]; Q1(d) LT & ROC of $e^{2t}u(-t)$ [U-IV]; Q1(e) Define causal system via ROC [U-IV/V].
   - **Part-B:**
     - **Q2 (Unit I):** `(a)` System properties ($y(t)=tx(t-1)+5$) + `(b)` Exponential FS of $3+5\cos(10t)+2\sin(20t-\pi/3)$ **OR** `(c)` Trig. FS of triangular wave ($T=4$ [printed `T=4T`]) + `(d)` Linearity check of 3 systems.
     - **Q3 (Unit II):** `(a)` FT of $e^{-2t}u(t)\cos(4t)$ via properties + `(b)` ESD & energy for $X(\omega)=1/(4+\omega^2)$ **OR** `(c)` Prove FT time-diff & freq-shift + `(d)` Derive FT of rectangular pulse & sketch magnitude spectrum.
     - **Q4 (Unit III):** `(a)` Graphical convolution $u(t) * e^{-t}u(t)$ + `(b)` DT convolution $\{1,2,1\} * \{1,-1,1\}$ **OR** `(c)` Overlap-add ($h=\{1,-1\}$, $x=\{1,2,3,4,4,3,2,1\}$) + `(d)` Impulse & frequency response given $x(t)=e^{-2t}u(t), y(t)=e^{-t}u(t)$.
     - **Q5 (Unit IV):** `(a)` Solve diff. eq. $y''+5y'+6y = 4e^{-2t}, y(0)=2, y'(0)=0$ + `(b)` Prove LT time-convolution property **OR** `(c)` Impulse response from $H(s)=\frac{s+4}{s^2+3s+2}$ + `(d)` ROC properties of LT.
     - **Q6 (Unit V):** `(a)` Prove ZT differentiation property + `(b)` Inverse ZT via contour/residue method ($\frac{1}{1-1.5z^{-1}+0.5z^{-2}}, |z|>1$) **OR** `(c)` Long division inverse ZT ($\frac{z}{2z^2-3z+1}$ for $|z|<1/2$ and $|z|>1$) + `(d)` Direct Form II for $y(n)-5y(n-1)+6y(n-2) = x(n)+2x(n-1)+50x(n-2)$.

3. **Paper 3: Kakatiya University II-Sessional (`30-11-2026`, B.Tech. III-Yr V-Sem CSE, 25 Marks, Mr. K. Saitharun)**
   - **Part-A (7 Marks):** `1.1` DTFT of $a^n u(n)$ (1M); `1.2` Aliasing effect & prevention (1M); `1.3` LT of $t\sin(5t)u(t)$ (2M); `1.4` ROC properties of LT (1M); `1.5` ZT of $n u(n-2)$ (1M); `1.6` Nyquist rate of $4\cos(300\pi t)+5\sin(500\pi t)$ (1M).
   - **Part-B (Any 2 × 9 = 18 Marks):**
     - **Q2:** `2.1` FT of $\text{sgn}(t)$, $\text{sinc}(3t)$, and $x(-3t-4)$ (5M) + `2.2` Prove FT time-convolution & time-differentiation (4M).
     - **Q3:** `3.1` State & prove sampling theorem for bandlimited signals (5M) + `3.2` ZT of $3^{-n}u(-n+2)$ (4M).
     - **Q4:** `4.1` Inverse LT for stable config. $X(s)=\frac{s+3}{s^2+s+2}$ (5M) + `4.2` Transfer function & impulse response for $y''+4y'+y = x(t)$ (4M).

---

## 5. Question Frequency Analysis

| Topic | Unit | `SS Sem 2025(Dec)` | `sem 2026 3-1` | `II-Sessional (2026)` | Total Frequency |
|---|---|---|---|---|---|
| System properties (Linearity, Causality, Stability, TI, Memoryless) | I | Q2(a) | Q2(a), Q2(d) | — | **3** |
| Energy & Power signals | I | Q2(d) | Q1(a) | — | **2** |
| Even/Odd decomposition & Signal operations | I | Q1(a) | — | Q2.1(iii) | **2** |
| Trigonometric & Exponential Fourier Series | I | Q2(b), Q2(c) | Q2(b), Q2(c) | — | **4** |
| Fourier Transform of standard/singularity signals (`rect`, `sgn`, `tri`, `exp`) | II | Q3(a), Q3(c) | Q1(b), Q3(d) | Q2.1(i,ii) | **6** |
| FT Properties (Proofs & Numericals: shift, diff, duality, conv) | II | Q1(b), Q3(b) | Q3(a), Q3(c) | Q2.1(iii), Q2.2 | **6** |
| Parseval's Theorem & Energy Spectral Density (ESD) | II | Q3(d) | Q3(b) | — | **2** |
| DTFT computation | II | — | — | Q1.1 | **1** |
| Sampling Theorem, Nyquist Rate & Aliasing | III | Q4(c) | Q1(c) | Q1.2, Q1.6, Q3.1 | **5** |
| Graphical Continuous-Time Convolution | III | Q4(b), Q4(d) | Q4(a) | — | **3** |
| Discrete-Time Convolution & Overlap-Add (OLA) | III | Q4(a) | Q4(b), Q4(c) | — | **3** |
| Autocorrelation properties | III | Q1(c) | — | — | **1** |
| Forward Laplace Transform & ROC (incl. causal/left-sided) | IV | Q1(d) | Q1(d), Q1(e), Q5(d) | Q1.3, Q1.4 | **6** |
| Laplace Transform Properties (Proofs) | IV | Q5(a) | Q5(b) | — | **2** |
| Inverse Laplace Transform (PFE, distinct/complex/2-sided) | IV | Q5(b), Q5(c) | Q5(c) | Q4.1 | **4** |
| Differential Equations, Transfer Function & Impulse Response | IV | Q5(d) | Q4(d), Q5(a) | Q4.2 | **4** |
| Forward Z-Transform & Properties (Shift, Differentiation) | V | Q1(e), Q6(c) | Q6(a) | Q1.5, Q3.2 | **5** |
| Z-Transform ROC Properties | V | Q6(a) | — | — | **1** |
| Inverse Z-Transform (PFE, Long Division, Residue/Contour) | V | Q6(b) | Q6(b), Q6(c) | — | **3** |
| Direct Form II Realization of Difference Equation | V | Q6(d) | Q6(d) | — | **2 (Exact Repeat!)** |

### Exact & Near-Exact Repeated Questions Discovered
1. **EXACT WORD-FOR-WORD REPEAT (Unit III):**
   - `2025(Dec)` Q4(a) & `2026(3-1)` Q4(c): *"Find the convolution of the following two causal sequences using overlap add method. $h(n) = \{1, -1\}$, $x(n) = \{1, 2, 3, 4, 4, 3, 2, 1\}$."*
2. **EXACT WORD-FOR-WORD REPEAT (Unit V):**
   - `2025(Dec)` Q6(d) & `2026(3-1)` Q6(d): *"Obtain direct form II for the difference equation $y(n)-5y(n-1)+6y(n-2) = x(n)+2x(n-1)+50x(n-2)$."*
3. **REWORDED REPEATS:**
   - Graphical convolution of $u(t)$ with $e^{-at}u(t)$ (`2025(Dec)` Q4(b), `2026(3-1)` Q4(a) with $a=1$).
   - FT of rectangular pulse (`2025(Dec)` Q3(a-ii), `2026(3-1)` Q3(d)).
   - FT of `sgn(t)` (`2026(3-1)` Q1(b), `II-Sessional` Q2.1(i)).
   - FT Differentiation in time & Frequency shifting proofs (`2025(Dec)` Q3(b), `2026(3-1)` Q3(c), `II-Sessional` Q2.2).
   - Sampling theorem statement & proof (`2025(Dec)` Q4(c), `II-Sessional` Q3.1).
   - Left-sided Laplace transform & ROC (`2025(Dec)` Q1(d) $-e^{-at}u(-t)$, `2026(3-1)` Q1(d) $e^{2t}u(-t)$).
   - Solving 2nd-order ODE using Laplace transform (`2025(Dec)` Q5(d), `2026(3-1)` Q5(a), `II-Sessional` Q4.2).

### OR-Question Pairing Analysis
In both 70-mark papers, each Unit question has `(a, b) OR (c, d)`:
- **Unit I (Q2):** Typically pairs `(System properties + Trig/Exp FS)` **OR** `(Trig/Exp FS + Energy/Power or Linearity)`. Both sides test Fourier Series! You **must** master Fourier Series + System/Signal properties.
- **Unit II (Q3):** Typically pairs `(Compute FT/ESD numerical)` **OR** `(Prove FT properties + Derive FT of rect/tri pulse)`. Both sides require FT mastery.
- **Unit III (Q4):** Typically pairs `(Graphical CT conv + DT conv/OLA)` **OR** `(Sampling theorem + OLA/CT conv/Frequency response)`. Both sides contain convolution and sampling!
- **Unit IV (Q5):** Typically pairs `(LT property proof + Inverse LT / Diff eq)` **OR** `(Inverse LT / Impulse response + Diff eq / ROC properties)`. Both sides test Inverse LT + ODEs!
- **Unit V (Q6):** Typically pairs `(ZT property / ROC + Inverse ZT PFE/Contour)` **OR** `(Forward ZT / Long division + Direct Form II)`. Prepare **both sides** because Direct Form II and Inverse ZT appear on opposite or adjacent halves!

---

## 6. Preparation Priority Ranking

- **Priority A (Highest Yield — Core Repeated Numericals & Proofs):**
  1. **System Properties Tests** (Linearity, TI, Causality, Stability, Memoryless) — appeared in Q2 of both external papers.
  2. **Trigonometric & Exponential Fourier Series** — appeared in both halves of Q2 in both external papers.
  3. **Fourier Transform Properties (Proofs + Applications) & Rect/Tri/Exp/Sgn Transforms** — appeared in all 3 papers.
  4. **Sampling Theorem Proof, Nyquist Rate & Aliasing** — appeared in all 3 papers.
  5. **Graphical CT Convolution & Overlap-Add Method** — appeared in Q4 of both external papers (OLA repeated identically!).
  6. **Inverse Laplace Transform (PFE) & 2nd-Order Differential Equations** — appeared in all 3 papers.
  7. **Z-Transform (Two-sided/Shifted), Inverse ZT (PFE, Long Division, Residue) & Direct Form II Realization** — Direct Form II repeated identically!
- **Priority B (High Syllabus Importance):**
  - Energy/Power signal tests, Even/Odd decomposition, Parseval's Theorem & ESD, DT convolution, LT/ZT ROC properties, Direct Form I / Cascade / Parallel realizations, DTFT of $a^n u[n]$.
- **Priority C (Necessary Syllabus Topics Not Yet Heavily Tested in These 3 Papers):**
  - Overlap-Save method, Autocorrelation & Cross-correlation numericals, FT of periodic signals (impulse train), DTFT convergence & Parseval's relation in Z-domain, Dirichlet's conditions.
- **Priority D (Supporting Foundation):**
  - Signal taxonomy definitions, elementary singularity chain, Gibbs phenomenon.

---

## 7. Unit I — Introduction to Signals and Systems

### 7.1 Introduction to Signals and Systems
1. **Definition:**
   - **Signal:** A physical quantity or mathematical function $x(\cdot)$ that conveys information about the behavior or attributes of a phenomenon, varying with one or more independent variables (commonly time $t$ or discrete index $n$).
   - **System:** Any physical device, algorithm, or mathematical operator $\mathcal{T}\{\cdot\}$ that processes one or more input signals $x(t)$ (or $x[n]$) to produce output signals $y(t) = \mathcal{T}\{x(t)\}$ (or $y[n] = \mathcal{T}\{x[n]\}$).
2. **Continuous-Time vs. Discrete-Time:**
   - **Continuous-time (CT) signal** $x(t)$: Defined for every real value $t \in (-\infty, \infty)$ (independent variable $t$ is continuous). Example: speech voltage $v(t) = 5\sin(2\pi \cdot 440 t)$.
   - **Discrete-time (DT) signal** $x[n]$: Defined only at integer instants $n \in \mathbb{Z}$ (often obtained by sampling $x(t)$ at $t = nT_s$). Example: daily closing stock price, or $x[n] = (0.5)^n u[n]$.

![CT, DT, Periodic and Aperiodic Signals](./diagrams/u1_ct_dt_periodic_aperiodic.svg)

### 7.2 Classification of Signals
![Complete Signal Classification Taxonomy](./diagrams/u1_signal_classification.svg)

1. **Continuous-Time vs. Discrete-Time:** As defined above ($x(t)$ vs $x[n]$).
2. **Analog vs. Digital:**
   - *Analog:* Continuous in both time and amplitude (e.g., $x(t) = \cos(t)$).
   - *Digital:* Discrete in time and quantized (discrete-valued) in amplitude (e.g., 8-bit PCM audio stored in C/Java `int8_t` arrays).
3. **Periodic vs. Aperiodic:**
   - **CT Periodic:** Exists $T_0 > 0$ such that $x(t + T_0) = x(t)$ for all $t$. The smallest such $T_0 > 0$ is the **fundamental period**, and $\omega_0 = \frac{2\pi}{T_0}$ is the **fundamental angular frequency**.
   - **DT Periodic:** Exists positive integer $N_0 \in \mathbb{Z}^+$ such that $x[n + N_0] = x[n]$ for all $n$. Note: $x[n] = \cos(\Omega_0 n)$ is periodic **if and only if** $\frac{\Omega_0}{2\pi} = \frac{k}{N_0}$ is a **rational number**! (Contrast with $x[n] = 2e^{j3n}$ in 2025 Q2(d-i): $3/(2\pi)$ is irrational, so $2e^{j3n}$ is *aperiodic* in DT, yet still a power signal!)
   - **Sum of two periodic signals:** $x_1(t) + x_2(t)$ (with periods $T_1, T_2$) is periodic iff $\frac{T_1}{T_2} = \frac{p}{q} \in \mathbb{Q}$ (rational); then $T_0 = \text{LCM}(T_1, T_2) = qT_1 = pT_2$.
4. **Even and Odd Signals (Symmetry):**
   - **Even Signal:** $x(-t) = x(t)$ (or $x[-n] = x[n]$). Symmetric about the vertical axis (e.g., $\cos(\omega t), t^2$).
   - **Odd Signal:** $x(-t) = -x(t)$ (or $x[-n] = -x[n]$). Antisymmetric about the origin; crucially $x_o(0) = 0$ (e.g., $\sin(\omega t), t, \text{sgn}(t)$).
   - **Even–Odd Decomposition (Any Signal):**
     $$x_e(t) = \frac{x(t) + x(-t)}{2}, \qquad x_o(t) = \frac{x(t) - x(-t)}{2}, \qquad x(t) = x_e(t) + x_o(t)$$
     Discrete-time: $x_e[n] = \frac{1}{2}(x[n] + x[-n])$, $x_o[n] = \frac{1}{2}(x[n] - x[-n])$.
   - **Key Integral Property:** $\int_{-a}^{a} x_o(t)\,dt = 0$ and $\int_{-a}^{a} x_e(t)\,dt = 2\int_0^a x_e(t)\,dt$. Also: $(\text{Even})\times(\text{Odd}) = \text{Odd}$.

![Even and Odd Signals and Decomposition](./diagrams/u1_even_odd_decomp.svg)

5. **Energy and Power Signals:**
   - **Total Normalized Energy:**
     $$E = \int_{-\infty}^{\infty} |x(t)|^2\,dt \quad (\text{CT}), \qquad E = \sum_{n=-\infty}^{\infty} |x[n]|^2 \quad (\text{DT})$$
   - **Average Normalized Power:**
     $$P = \lim_{T\to\infty} \frac{1}{2T}\int_{-T}^{T} |x(t)|^2\,dt \quad (\text{CT}), \qquad P = \lim_{N\to\infty} \frac{1}{2N+1}\sum_{n=-N}^{N} |x[n]|^2 \quad (\text{DT})$$
     *(For a periodic signal of period $T_0$, $P = \frac{1}{T_0}\int_0^{T_0}|x(t)|^2\,dt$.)*
   - **Classification Rule:**
     - **Energy Signal:** $0 < E < \infty$ and $P = 0$ (typically finite-duration or decaying signals like $e^{-2t}u(t)$).
     - **Power Signal:** $0 < P < \infty$ and $E = \infty$ (typically periodic signals or constant/bounded infinite-duration signals like $\sin(10t)$, $u(t)$, $2e^{j3n}$).
     - **Neither:** $E = \infty$ and $P = \infty$ (e.g., ramp $r(t) = t u(t)$ or growing exponential $e^{2t}u(t)$). A signal **cannot** be both energy and power simultaneously.

![Energy vs Power and Deterministic vs Random Signals](./diagrams/u1_energy_power_det_rand.svg)

6. **Deterministic vs. Random Signals:**
   - *Deterministic:* Completely specified by an explicit mathematical rule or table for all $t$ (e.g., $A\cos(\omega_0 t)$).
   - *Random (Stochastic):* Unpredictable future values; modeled using probability distributions, mean, autocorrelation, and power spectral density (e.g., thermal resistor noise).
7. **Real vs. Complex, Causal vs. Non-Causal, Finite vs. Infinite Duration:**
   - *Real:* $x(t) \in \mathbb{R}$; *Complex:* $x(t) = x_r(t) + j x_i(t)$ (e.g., $e^{j\omega_0 t} = \cos\omega_0 t + j\sin\omega_0 t$).
   - *Causal signal:* $x(t) = 0$ for all $t < 0$ (e.g., $e^{-at}u(t)$); *Anti-causal:* $x(t) = 0$ for $t > 0$ (e.g., $u(-t)$); *Non-causal:* non-zero for both $t<0$ and $t>0$.
   - *Finite-duration:* Non-zero only on $[t_1, t_2]$; *Infinite-duration:* Non-zero over an unbounded support.

### 7.3 Elementary Signals & Operations on Signals
![Elementary Signals](./diagrams/u1_elementary_signals.svg)

- **Elementary Signals:**
  - Unit Impulse: $\delta(t) = 0$ for $t \ne 0$, $\int_{-\infty}^{\infty}\delta(t)\,dt = 1$; DT: $\delta[n] = 1$ at $n=0$, $0$ elsewhere.
  - Unit Step: $u(t) = 1$ for $t > 0$, $0$ for $t < 0$; DT: $u[n] = 1$ for $n \ge 0$, $0$ for $n < 0$.
  - Unit Ramp: $r(t) = t u(t) = \int_{-\infty}^t u(\tau)\,d\tau$.
  - Real/Complex Exponential: $C e^{at}$, $e^{j\omega_0 t}$.

#### Operations on Signals (Order of Precedence Rule!)
Given $x(t)$, a general transformation is $y(t) = A\,x(at + b)$:
1. **Amplitude Scaling:** $A x(t)$ multiplies vertical height by $A$ (if $A < 0$, flips vertically).
2. **Addition & Multiplication:** Pointwise $x_1(t) + x_2(t)$ or $x_1(t)\cdot x_2(t)$ at every $t$.
3. **Time Shifting:** $x(t - t_0)$ shifts **right** (delay) by $t_0 > 0$; $x(t + t_0)$ shifts **left** (advance) by $t_0 > 0$.
4. **Time Reversal (Folding):** $x(-t)$ reflects across the vertical axis $t = 0$.
5. **Time Scaling:** $x(at)$:
   - If $|a| > 1$: **Time Compression** (faster by factor $|a|$; width shrinks by $1/|a|$).
   - If $0 < |a| < 1$: **Time Expansion** (slower; width stretches by $1/|a|$).
6. **Differentiation & Integration:** $dx(t)/dt$ (gives impulse at jump discontinuities) and $\int_{-\infty}^t x(\tau)\,d\tau$ (running area).

> **CRITICAL EXAM RULE FOR COMBINED TRANSFORMATIONS $x(at + b)$:**
> Always apply **Time Shifting FIRST**, and **Time Scaling / Reversal SECOND**, OR factor out $a$ as $x\!\left(a\left(t + \frac{b}{a}\right)\right)$:
> - **Method 1 (Shift first, Scale/Reflect second):**
>   1. Replace $t \to t + b$: shift $x(t)$ left by $b$ (if $b>0$) to get $v(t) = x(t+b)$.
>   2. Replace $t \to at$: scale/reflect $v(t)$ to get $v(at) = x(at+b)$.
> - **Method 2 (Substitution — Foolproof!):** To find where feature $t_{\text{old}} = c$ lands, solve $at_{\text{new}} + b = c \implies t_{\text{new}} = \frac{c - b}{a}$.
> *Example (`II-Sessional Q2.1-iii`):* $x(-3t - 4)$: If $x(t)$ lives on $[0, 2]$, then $0 \le -3t - 4 \le 2 \implies -6 \le 3t \le -4 \implies t \in [-2, -4/3]$.

![Signal Operations: Amplitude Scaling, Time Shifting, Scaling & Reversal](./diagrams/u1_time_amplitude_ops.svg)

### 7.4 Types of Systems & Mathematical Tests
![System Classification and Tests](./diagrams/u1_system_properties.svg)

1. **Linear vs. Nonlinear:**
   - **Definition:** Satisfies both **additivity** and **homogeneity** (**Superposition Principle**):
     $$\mathcal{T}\{a_1 x_1(t) + a_2 x_2(t)\} = a_1 \mathcal{T}\{x_1(t)\} + a_2 \mathcal{T}\{x_2(t)\}$$
   - **Shortcut Warning:** Any system with a constant offset (e.g., $y(t) = tx(t-1)+5$ or $y(t) = \frac{dx}{dt}+3$) fails zero-input $\to$ zero-output ($x=0 \implies y \ne 0$) and is **immediately Nonlinear**! Products/squares ($x^2(t)$), reciprocals ($1/x[n-1]$), and $|\cdot|$ are also nonlinear.
2. **Time-Invariant (TI) vs. Time-Varying (TV):**
   - **Test:** Let $y(t) = \mathcal{T}\{x(t)\}$.
     1. Compute output to shifted input: $y_1(t) = \mathcal{T}\{x(t - t_0)\}$ (replace $x(\cdot)$ by $x(\cdot - t_0)$).
     2. Shift original output: $y(t - t_0)$ (replace *every* $t$ in $y(t)$ by $t - t_0$).
     3. System is **Time-Invariant** iff $y_1(t) = y(t - t_0)$ for all $t, t_0$.
   - **Trap:** Explicit $t$ multipliers (e.g., $t x(t-1)$) or time-scaling ($x(2t)$) make a system **Time-Varying**; pure delays ($x(t-3)$) or constants keep it **Time-Invariant**.
3. **Causal vs. Non-Causal:**
   - **Definition:** Output $y(t_0)$ depends only on input values $x(t)$ for $t \le t_0$ (present and past, never future).
   - *Causal:* $y(t) = x(t) + x(t-3) + \int_0^t x(\tau)\,d\tau$ (Note: for $t < 0$, $\int_0^t$ integrates over $[t, 0]$ which is still $\le 0$? Wait: if $t = -1$, $\int_0^{-1} x(\tau)\,d\tau$ uses $\tau \in [-1, 0]$, which is $> t = -1$! Look carefully: if $t < 0$, $\tau \in [t, 0]$ uses *future* values relative to $t=-1$! Wait — let's inspect this carefully in the PYQ section! For causal systems over $t \ge 0$, $\int_0^t$ is causal, whereas strictly for all $t \in (-\infty,\infty)$, $\int_0^t$ is non-causal at $t<0$ unless $\int_{-\infty}^t$ is used. We explain this exact subtlety clearly!)
4. **Memoryless (Static) vs. Dynamic (With Memory):**
   - **Memoryless:** $y(t_0)$ depends *only* on $x(t_0)$ at the exact same instant (e.g., $y(t) = 5x(t)$).
   - **Dynamic:** Depends on past/future inputs, delays ($x(t-3)$), derivatives, or integrals ($\int_0^t x(\tau)\,d\tau$).
5. **BIBO Stable vs. Unstable:**
   - **Definition:** Every **Bounded Input** ($|x(t)| \le B_x < \infty$) produces a **Bounded Output** ($|y(t)| \le B_y < \infty$).
   - **LTI Condition:** An LTI system is BIBO stable iff its impulse response is absolutely integrable/summable: $\int_{-\infty}^{\infty} |h(t)|\,dt < \infty$ (CT) or $\sum_{n=-\infty}^{\infty} |h[n]| < \infty$ (DT).
   - **Counterexample (`2025 Q2a`):** An integrator $\int_0^t x(\tau)\,d\tau$ with bounded input $x(t) = u(t)$ gives $y(t) = t u(t) \to \infty$ as $t \to \infty$, hence **Unstable**!
6. **Invertible vs. Non-Invertible:**
   - Distinct inputs produce distinct outputs ($x(t)$ can be uniquely recovered by an inverse system $\mathcal{T}^{-1}$). Example: $y(t) = 2x(t)$ is invertible ($x(t) = \frac{1}{2}y(t)$); $y(t) = x^2(t)$ or $y(t) = dx/dt$ (loses DC constant) is **non-invertible**.

### 7.5 Exponential Fourier Series
For a periodic signal $x(t)$ of fundamental period $T_0$ and $\omega_0 = \frac{2\pi}{T_0}$:
- **Synthesis Equation:**
  $$x(t) = \sum_{k=-\infty}^{\infty} C_k e^{jk\omega_0 t}$$
- **Analysis Equation (Derivation via Orthogonality):** Multiply both sides by $e^{-jn\omega_0 t}$ and integrate over one period $[t_0, t_0 + T_0]$:
  $$\int_{T_0} x(t)e^{-jn\omega_0 t}\,dt = \sum_{k=-\infty}^{\infty} C_k \int_{T_0} e^{j(k-n)\omega_0 t}\,dt = C_n T_0 \quad \left(\text{since } \int_{T_0} e^{j(k-n)\omega_0 t}\,dt = T_0 \delta_{k,n}\right)$$
  $$\implies C_k = \frac{1}{T_0}\int_{t_0}^{t_0+T_0} x(t) e^{-jk\omega_0 t}\,dt$$
- **Properties for Real $x(t)$:** $C_{-k} = C_k^*$ (conjugate symmetry), $|C_{-k}| = |C_k|$ (even magnitude spectrum), $\angle C_{-k} = -\angle C_k$ (odd phase spectrum). Also $C_0 = \frac{1}{T_0}\int_{T_0} x(t)\,dt$ is the DC average value.

### 7.6 Trigonometric Fourier Series & Symmetry Simplifications
- **Standard Form (Followed in this Guide):**
  $$x(t) = a_0 + \sum_{n=1}^{\infty} \left[ a_n \cos(n\omega_0 t) + b_n \sin(n\omega_0 t) \right]$$
  > **Convention Warning:** Some Indian textbooks write the DC term as $\frac{a_0}{2}$ instead of $a_0$. Always state your chosen form! Under $x(t) = a_0 + \sum [a_n\cos(n\omega_0 t) + b_n\sin(n\omega_0 t)]$:
  $$a_0 = \frac{1}{T_0}\int_{T_0} x(t)\,dt, \qquad a_n = \frac{2}{T_0}\int_{T_0} x(t)\cos(n\omega_0 t)\,dt, \qquad b_n = \frac{2}{T_0}\int_{T_0} x(t)\sin(n\omega_0 t)\,dt \quad (n \ge 1)$$
  *(If a book uses $\frac{a_0}{2}$, its $a_0$ formula has $\frac{2}{T_0}$ instead of $\frac{1}{T_0}$, so $\frac{a_0}{2}$ equals the exact same DC value!)*
- **Exact Relationship Between Exponential & Trigonometric Coefficients:**
  Using Euler's identity $e^{\pm jn\omega_0 t} = \cos(n\omega_0 t) \pm j\sin(n\omega_0 t)$:
  $$C_0 = a_0, \qquad C_n = \frac{a_n - j b_n}{2}, \qquad C_{-n} = \frac{a_n + j b_n}{2} \quad (n \ge 1)$$
  Conversely: $a_n = C_n + C_{-n} = 2\,\text{Re}(C_n)$ and $b_n = j(C_n - C_{-n}) = -2\,\text{Im}(C_n)$.
- **Symmetry Shortcuts (Save Massive Exam Time!):**
  1. **Even Symmetry ($x(-t) = x(t)$):** $b_n = 0$ for all $n$; $a_n = \frac{4}{T_0}\int_0^{T_0/2} x(t)\cos(n\omega_0 t)\,dt$; $C_k$ is purely **real**.
  2. **Odd Symmetry ($x(-t) = -x(t)$):** $a_0 = 0$ and $a_n = 0$ for all $n$; $b_n = \frac{4}{T_0}\int_0^{T_0/2} x(t)\sin(n\omega_0 t)\,dt$; $C_k$ is purely **imaginary**.
  3. **Half-Wave Symmetry ($x(t \pm T_0/2) = -x(t)$):** All **even harmonics vanish** ($a_0 = 0$, $a_{2m} = 0$, $b_{2m} = 0$, $C_{2m} = 0$). Only odd harmonics $n = 1, 3, 5, \dots$ exist!

![Fourier Series Waveforms from PYQs and Line Spectrum](./diagrams/u1_fourier_series_waves.svg)

### 7.7 Dirichlet's Conditions (for Fourier Series Convergence)
A periodic signal $x(t)$ of period $T_0$ has a convergent Fourier series if it satisfies **Dirichlet's three sufficient conditions**:
1. **Absolute Integrability:** $x(t)$ is absolutely integrable over any single period: $\int_{T_0} |x(t)|\,dt < \infty$.
2. **Finite Extrema:** $x(t)$ has a **finite number of maxima and minima** in any single period (bounded variation).
3. **Finite Discontinuities:** $x(t)$ has a **finite number of finite jump discontinuities** in any single period (no infinite jumps).
- **Behavior at Discontinuities (Gibbs Phenomenon Note):** At a jump discontinuity $t_d$, the Fourier series converges to the midpoint $\frac{x(t_d^-) + x(t_d^+)}{2}$. Partial sums exhibit an overshoot of roughly **9%** of the jump height near $t_d$ (Gibbs phenomenon), which never disappears as $N \to \infty$ though its width shrinks to zero.

---

## 8. Unit II — Fourier Transform

### 8.1 Representation of Aperiodic Signals (From Fourier Series to Fourier Transform)
1. **Conceptual Motivation:** Fourier Series represents **periodic** signals using discrete harmonic frequencies $k\omega_0$. An **aperiodic** finite-energy signal $x(t)$ can be viewed as a periodic signal $x_{T_0}(t)$ whose fundamental period $T_0 \to \infty$.
2. **Limit Derivation:**
   - For $x_{T_0}(t)$ with period $T_0$ and $\omega_0 = \frac{2\pi}{T_0}$, we have $T_0 C_k = \int_{-T_0/2}^{T_0/2} x_{T_0}(t)e^{-jk\omega_0 t}\,dt$.
   - Define the envelope $X(j\omega) = \int_{-\infty}^{\infty} x(t)e^{-j\omega t}\,dt$. As $T_0 \to \infty$:
     - $x_{T_0}(t) \to x(t)$, so $T_0 C_k \to X(jk\omega_0)$.
     - $\omega_0 = \frac{2\pi}{T_0} \to d\omega$ (infinitesimal frequency spacing) and $k\omega_0 \to \omega$ (continuous frequency).
     - The sum becomes a Riemann integral:
       $$x(t) = \lim_{T_0\to\infty} \sum_{k=-\infty}^{\infty} \left(\frac{T_0 C_k}{2\pi}\right) e^{jk\omega_0 t}\,\omega_0 = \frac{1}{2\pi}\int_{-\infty}^{\infty} X(j\omega) e^{j\omega t}\,d\omega$$
   - Thus, **discrete line spectra** of periodic signals merge into a **continuous frequency spectrum** $X(j\omega)$ for aperiodic signals!

### 8.2 Introduction to Fourier Transform
- **Analysis Equation (Forward CTFT):**
  $$X(j\omega) = \mathcal{F}\{x(t)\} = \int_{-\infty}^{\infty} x(t)e^{-j\omega t}\,dt$$
- **Synthesis Equation (Inverse CTFT):**
  $$x(t) = \mathcal{F}^{-1}\{X(j\omega)\} = \frac{1}{2\pi}\int_{-\infty}^{\infty} X(j\omega)e^{j\omega t}\,d\omega$$
- **Variables & Spectral Representations:**
  - $t$: continuous time (s); $\omega = 2\pi f$: angular frequency (rad/s); $f$: ordinary frequency (Hz).
  - $X(j\omega) = |X(j\omega)|\,e^{j\angle X(j\omega)} = \text{Re}\{X(j\omega)\} + j\,\text{Im}\{X(j\omega)\}$ (generally complex).
  - **Magnitude Spectrum:** $|X(j\omega)|$ vs. $\omega$ (even function of $\omega$ for real $x(t)$).
  - **Phase Spectrum:** $\angle X(j\omega) = \tan^{-1}\!\left(\frac{\text{Im}\{X(j\omega)\}}{\text{Re}\{X(j\omega)\}}\right)$ vs. $\omega$ (odd function of $\omega$ for real $x(t)$).

```mermaid
flowchart LR
    A["Time-Domain Signal x(t)"] -->|"Forward CTFT: ∫ x(t)e^(-jωt) dt"| B["Frequency Spectrum X(jω) = |X(jω)|∠X(jω)"]
    B -->|"Inverse CTFT: (1/2π) ∫ X(jω)e^(jωt) dω"| A
```

![Rectangular Pulse, Sinc Fourier Transform, Magnitude and Phase Spectra](./diagrams/u2_ft_rect_spectrum.svg)

### 8.3 Convergence of Fourier Transform
1. **Dirichlet Sufficient Conditions for Aperiodic Signals:** $X(j\omega)$ converges uniformly if $x(t)$ satisfies:
   - **Absolute Integrability ($L^1$):** $\int_{-\infty}^{\infty} |x(t)|\,dt < \infty$ (guarantees $|X(j\omega)| \le \int |x(t)|\,dt < \infty$).
   - **Finite Extrema** in any finite interval.
   - **Finite Number of Finite Discontinuities** in any finite interval.
2. **Sufficient vs. Necessary Distinction:**
   - Dirichlet's conditions are **sufficient, NOT necessary**!
   - **Mean-Square ($L^2$) Convergence:** Finite-energy signals ($\int_{-\infty}^{\infty}|x(t)|^2 dt < \infty$), such as $\text{sinc}(t) = \frac{\sin(\pi t)}{\pi t}$, are **not** absolutely integrable ($\int |\text{sinc}(t)|dt = \infty$), yet their Fourier transform converges in the mean-square ($L^2$) sense (giving a rectangular pulse!).
   - **Generalized Functions (Distributions):** Power/unbounded signals like $1$, $u(t)$, $\text{sgn}(t)$, $\cos(\omega_0 t)$ fail both $L^1$ and $L^2$, yet possess Fourier transforms in the **generalized function** sense using Dirac impulses $\delta(\omega)$.

### 8.4 Properties of Fourier Transform (With Derivations & Examples)
Let $x(t) \leftrightarrow X(j\omega)$ and $y(t) \leftrightarrow Y(j\omega)$:

| Property | Time Domain | Frequency Domain | Proof / Key Condition |
|---|---|---|---|
| **1. Linearity** | $a x_1(t) + b x_2(t)$ | $a X_1(j\omega) + b X_2(j\omega)$ | Follows directly from linearity of $\int dt$. |
| **2. Time Shifting** | $x(t - t_0)$ | $e^{-j\omega t_0} X(j\omega)$ | Let $u = t-t_0 \implies \int x(u)e^{-j\omega(u+t_0)}du$. |
| **3. Frequency Shifting** | $e^{j\omega_0 t} x(t)$ | $X(j(\omega - \omega_0))$ | $\int x(t)e^{-j(\omega-\omega_0)t}dt$; Modulation: $x(t)\cos\omega_0 t \leftrightarrow \frac{1}{2}[X(j(\omega-\omega_0))+X(j(\omega+\omega_0))]$. |
| **4. Time Scaling** | $x(at)\; (a \ne 0)$ | $\frac{1}{|a|} X\!\left(j\frac{\omega}{a}\right)$ | Let $u = at$; for $a<0$, integral limits flip, introducing $|a|$. |
| **5. Time Reversal** | $x(-t)$ | $X(-j\omega)$ | Special case $a = -1$ of Time Scaling. |
| **6. Conjugation** | $x^*(t)$ | $X^*(-j\omega)$ | Conjugate $\int x(t)e^{-j\omega t}dt$: $\int x^*(t)e^{-j(-\omega)t}dt$. |
| **7. Duality (Symmetry)** | $X(jt)$ | $2\pi\,x(-\omega)$ | Swap $t \leftrightarrow \omega$ in inverse FT: $2\pi x(-\omega)=\int X(jt)e^{-j\omega t}dt$. |
| **8. Differentiation in Time** | $\frac{d^n x(t)}{dt^n}$ | $(j\omega)^n X(j\omega)$ | Differentiate synthesis integral $x(t)=\frac{1}{2\pi}\int X(j\omega)e^{j\omega t}d\omega$ w.r.t. $t$. |
| **9. Differentiation in Freq.** | $(-jt)\,x(t)$ or $t\,x(t)$ | $\frac{d X(j\omega)}{d\omega}$ or $j\frac{dX(j\omega)}{d\omega}$ | Differentiate $\int x(t)e^{-j\omega t}dt$ w.r.t. $\omega$: $\frac{dX}{d\omega}=\int (-jt)x(t)e^{-j\omega t}dt$. |
| **10. Integration in Time** | $\int_{-\infty}^t x(\tau)\,d\tau$ | $\frac{X(j\omega)}{j\omega} + \pi X(0)\delta(\omega)$ | Follows from $u(t) * x(t)$ where $U(j\omega)=\frac{1}{j\omega}+\pi\delta(\omega)$. |
| **11. Time Convolution** | $x(t) * h(t)$ | $X(j\omega) H(j\omega)$ | Swap integrals in $\iint x(\tau)h(t-\tau)e^{-j\omega t}d\tau dt$. |
| **12. Multiplication (Freq. Conv.)** | $x(t)\cdot y(t)$ | $\frac{1}{2\pi} [X(j\omega) * Y(j\omega)]$ | Dual of Time Convolution; factor $\frac{1}{2\pi}$ is critical! |

**Quick Step-by-Step Proofs of Exam-Repeated Properties (`2025 Q3b`, `2026 Q3c`, `Sessional Q2.2`):**
- **Time Shifting:** $\mathcal{F}\{x(t-t_0)\} = \int_{-\infty}^{\infty} x(t-t_0)e^{-j\omega t}\,dt$. Substitute $\tau = t - t_0 \implies t = \tau + t_0,\,dt = d\tau$:
  $$= \int_{-\infty}^{\infty} x(\tau)e^{-j\omega(\tau+t_0)}\,d\tau = e^{-j\omega t_0}\int_{-\infty}^{\infty} x(\tau)e^{-j\omega\tau}\,d\tau = e^{-j\omega t_0}X(j\omega)$$
- **Frequency Shifting:** $\mathcal{F}\{e^{j\omega_0 t}x(t)\} = \int_{-\infty}^{\infty} x(t)e^{j\omega_0 t}e^{-j\omega t}\,dt = \int_{-\infty}^{\infty} x(t)e^{-j(\omega-\omega_0)t}\,dt = X(j(\omega - \omega_0))$.
- **Differentiation in Time:** From $x(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} X(j\omega)e^{j\omega t}\,d\omega$, differentiate both sides w.r.t. $t$:
  $$\frac{dx(t)}{dt} = \frac{1}{2\pi}\int_{-\infty}^{\infty} \left[j\omega X(j\omega)\right] e^{j\omega t}\,d\omega \implies \mathcal{F}\left\{\frac{dx(t)}{dt}\right\} = j\omega X(j\omega)$$
- **Time Convolution:** $\mathcal{F}\{x(t)*h(t)\} = \int_{-\infty}^{\infty}\left[\int_{-\infty}^{\infty} x(\tau)h(t-\tau)\,d\tau\right]e^{-j\omega t}\,dt$. Change order of integration and let $u = t - \tau$:
  $$= \int_{-\infty}^{\infty} x(\tau)e^{-j\omega\tau}\left[\int_{-\infty}^{\infty} h(u)e^{-j\omega u}\,du\right]d\tau = X(j\omega)H(j\omega)$$

### 8.5 Fourier Transform of Periodic Signals
1. First verify $\mathcal{F}\{e^{j\omega_0 t}\} = 2\pi\delta(\omega - \omega_0)$ because $\mathcal{F}^{-1}\{2\pi\delta(\omega-\omega_0)\} = \frac{1}{2\pi}\int_{-\infty}^{\infty} 2\pi\delta(\omega-\omega_0)e^{j\omega t}d\omega = e^{j\omega_0 t}$.
2. Since any periodic signal $x(t)$ has exponential Fourier series $x(t) = \sum_{k=-\infty}^{\infty} C_k e^{jk\omega_0 t}$, taking the term-by-term Fourier transform gives:
   $$X(j\omega) = 2\pi \sum_{k=-\infty}^{\infty} C_k\,\delta(\omega - k\omega_0)$$
3. **Graphical Meaning:** The spectrum consists of **impulses (spectral lines)** located at harmonic frequencies $\omega = k\omega_0$, with area (weight) $2\pi C_k$.
   - *Key Pairs:* $1 \leftrightarrow 2\pi\delta(\omega)$; $\quad \cos(\omega_0 t) \leftrightarrow \pi[\delta(\omega-\omega_0)+\delta(\omega+\omega_0)]$; $\quad \sin(\omega_0 t) \leftrightarrow \frac{\pi}{j}[\delta(\omega-\omega_0)-\delta(\omega+\omega_0)]$; $\quad \sum_{n=-\infty}^{\infty}\delta(t-nT_0) \leftrightarrow \frac{2\pi}{T_0}\sum_{k=-\infty}^{\infty}\delta\!\left(\omega - k\frac{2\pi}{T_0}\right)$.

![FT of Exponential and Periodic Impulse Train](./diagrams/u2_ft_exp_periodic.svg)

### 8.6 Singularity Functions
Singularity functions are discontinuous or distributional signals related by successive differentiation and integration:
1. **Unit Impulse $\delta(t)$:** $\delta(t) = 0$ ($t \ne 0$), $\int_{-\infty}^{\infty}\delta(t)\,dt = 1$.
   - **Sifting Property:** $\int_{-\infty}^{\infty} f(t)\delta(t - t_0)\,dt = f(t_0)$.
   - **Fourier Transform:** $\mathcal{F}\{\delta(t)\} = \int_{-\infty}^{\infty}\delta(t)e^{-j\omega t}\,dt = e^0 = 1$.
2. **Unit Step $u(t)$:** $u(t) = \int_{-\infty}^t \delta(\tau)\,d\tau$, $\frac{du(t)}{dt} = \delta(t)$.
   - **Fourier Transform:** Write $u(t) = \frac{1}{2} + \frac{1}{2}\text{sgn}(t) \implies U(j\omega) = \pi\delta(\omega) + \frac{1}{j\omega}$.
3. **Signum Function $\text{sgn}(t)$ (`2026 Q1b`, `Sessional Q2.1-i`):**
   $$\text{sgn}(t) = \begin{cases}+1, & t > 0 \\ 0, & t = 0 \\ -1, & t < 0\end{cases} = 2u(t) - 1$$
   - **FT Derivation:** Method 1 (Differentiation): $\frac{d}{dt}\text{sgn}(t) = 2\delta(t) \implies j\omega\,\mathcal{F}\{\text{sgn}(t)\} = 2 \implies \mathcal{F}\{\text{sgn}(t)\} = \frac{2}{j\omega}$ (note $\text{sgn}(t)$ has zero DC average, so no $\delta(\omega)$ term!). Method 2 (Limit): $\lim_{a\to 0^+}[e^{-at}u(t) - e^{at}u(-t)] \leftrightarrow \lim_{a\to 0^+}\left[\frac{1}{a+j\omega} - \frac{1}{a-j\omega}\right] = \frac{-2j\omega}{\omega^2} = \frac{2}{j\omega}$.
4. **Unit Ramp $r(t) = t u(t)$:** $r(t) = \int_{-\infty}^t u(\tau)\,d\tau$, $\frac{dr(t)}{dt} = u(t)$. $\mathcal{F}\{r(t)\} = -\frac{1}{\omega^2} + j\pi\delta'(\omega)$.

![Singularity Functions, Signum, and Energy Spectral Density](./diagrams/u2_singularity_esd_parseval.svg)

### 8.7 Parseval's Theorem & 8.8 Energy Spectral Density (ESD)
1. **Derivation of Parseval's Theorem (`2025 Q3d`, `2026 Q3b`):**
   For a finite-energy signal $x(t)$ with FT $X(j\omega)$:
   $$E = \int_{-\infty}^{\infty} |x(t)|^2\,dt = \int_{-\infty}^{\infty} x(t)x^*(t)\,dt = \int_{-\infty}^{\infty} x(t)\left[\frac{1}{2\pi}\int_{-\infty}^{\infty} X^*(j\omega)e^{-j\omega t}\,d\omega\right]dt$$
   Interchanging the integrals:
   $$E = \frac{1}{2\pi}\int_{-\infty}^{\infty} X^*(j\omega)\left[\int_{-\infty}^{\infty} x(t)e^{-j\omega t}\,dt\right]d\omega = \frac{1}{2\pi}\int_{-\infty}^{\infty} |X(j\omega)|^2\,d\omega = \int_{-\infty}^{\infty} |X(j2\pi f)|^2\,df$$
2. **Energy Spectral Density (ESD) $\Psi_x(\omega)$:**
   $$\Psi_x(\omega) = |X(j\omega)|^2 = X(j\omega)X^*(j\omega) \quad (\text{units: Joules/(rad/s) or V}^2\cdot\text{s}^2)$$
   - **Physical Interpretation:** $\frac{1}{2\pi}\Psi_x(\omega)\,d\omega$ represents the signal energy contained in an infinitesimal frequency band $[\omega, \omega+d\omega]$.
   - Total energy is the total area under $\frac{1}{2\pi}\Psi_x(\omega)$: $E = \frac{1}{2\pi}\int_{-\infty}^{\infty}\Psi_x(\omega)\,d\omega$.
   - **Wiener–Khinchin Relation:** $\mathcal{F}\{R_{xx}(\tau)\} = |X(j\omega)|^2 = \Psi_x(\omega)$ (the FT of autocorrelation is the ESD!).

### 8.9 Development of Discrete-Time Fourier Transform (DTFT)
1. **Development from Sampling:** Sample a CT signal $x(t)$ at $t = nT_s$ using an impulse train $x_\delta(t) = \sum_{n=-\infty}^{\infty} x(nT_s)\delta(t - nT_s)$. Taking the CTFT gives:
   $$X_\delta(j\Omega) = \sum_{n=-\infty}^{\infty} x(nT_s)e^{-j\Omega n T_s}$$
   Defining normalized discrete frequency $\omega = \Omega T_s$ (rad/sample) and $x[n] = x(nT_s)$ yields the **DTFT Analysis & Synthesis Pair**:
   $$X(e^{j\omega}) = \sum_{n=-\infty}^{\infty} x[n]e^{-j\omega n}, \qquad x[n] = \frac{1}{2\pi}\int_{-\pi}^{\pi} X(e^{j\omega})e^{j\omega n}\,d\omega$$
2. **Crucial Feature — $2\pi$-Periodicity:** Since $e^{-j(\omega + 2\pi)n} = e^{-j\omega n}$ for every integer $n$, **$X(e^{j\omega})$ is always periodic with period $2\pi$**! Only $[-\pi, \pi]$ (or $[0, 2\pi]$) contains unique frequency information; $\omega = \pi$ is the highest discrete-time frequency!
3. **Key DTFT Properties:**
   - Linearity: $ax_1[n]+bx_2[n] \leftrightarrow aX_1(e^{j\omega})+bX_2(e^{j\omega})$
   - Time shifting: $x[n-n_0] \leftrightarrow e^{-j\omega n_0}X(e^{j\omega})$
   - Frequency shifting: $e^{j\omega_0 n}x[n] \leftrightarrow X(e^{j(\omega-\omega_0)})$
   - Time reversal: $x[-n] \leftrightarrow X(e^{-j\omega})$
   - Differentiation in $\omega$: $n x[n] \leftrightarrow j\frac{dX(e^{j\omega})}{d\omega}$
   - Convolution: $x[n]*h[n] \leftrightarrow X(e^{j\omega})H(e^{j\omega})$
   - Parseval's Theorem: $\sum_{n=-\infty}^{\infty}|x[n]|^2 = \frac{1}{2\pi}\int_{-\pi}^{\pi}|X(e^{j\omega})|^2\,d\omega$.

![DTFT Periodic Magnitude and Phase Spectra](./diagrams/u2_dtft_periodic_spectrum.svg)

### 8.10 Convergence Issues Associated with DTFT
Because $X(e^{j\omega}) = \sum_{n=-\infty}^{\infty} x[n]e^{-j\omega n}$ is an **infinite series**, convergence depends on the decay rate of $x[n]$:
1. **Absolute Summability ($l^1$):** $\sum_{n=-\infty}^{\infty}|x[n]| < \infty$ guarantees **uniform convergence** to a continuous, bounded $X(e^{j\omega})$ (e.g., $x[n] = a^n u[n]$ converges iff $|a| < 1$).
2. **Square Summability ($l^2$ — Finite Energy):** $\sum_{n=-\infty}^{\infty}|x[n]|^2 < \infty$ (e.g., ideal LPF $h[n] = \frac{\sin(\omega_c n)}{\pi n}$ is NOT in $l^1$, only in $l^2$). The DTFT converges in the **mean-square ($L^2$) sense** ($\lim_{M\to\infty}\int_{-\pi}^{\pi}|X - X_M|^2 d\omega = 0$), exhibiting **Gibbs oscillations** (~9% overshoot) at discontinuities of $X(e^{j\omega})$ rather than pointwise uniform convergence!
3. **Sequences Neither $l^1$ Nor $l^2$:** Bounded power sequences like $u[n]$ or $\cos(\omega_0 n)$ do not converge classically; their DTFT requires periodic Dirac delta impulses $\sum_k \delta(\omega - \omega_0 - 2\pi k)$. Growing sequences ($2^n u[n]$) have **no DTFT** (must use Z-transform!).

---

## 9. Unit III — Sampling, Convolution and Correlation

### Part A: Sampling

#### 9.1 Sampling of Continuous-Time Signals
- **Definition:** Converting a continuous-time signal $x(t)$ into discrete samples $x(nT_s)$ taken every $T_s$ seconds.
- **Ideal Impulse Sampling Model:** Multiply $x(t)$ by a periodic impulse train $p(t) = \sum_{n=-\infty}^{\infty}\delta(t - nT_s)$:
  $$x_\delta(t) = x(t)\cdot p(t) = \sum_{n=-\infty}^{\infty} x(nT_s)\delta(t - nT_s)$$
  where $T_s$ is the **sampling period** (s) and $f_s = \frac{1}{T_s}$ (Hz) or $\omega_s = 2\pi f_s$ (rad/s) is the **sampling frequency**.
- **Frequency-Domain Effect:** Since $P(j\omega) = \omega_s \sum_{k=-\infty}^{\infty}\delta(\omega - k\omega_s)$ and multiplication in time = $\frac{1}{2\pi}\times$ convolution in frequency:
  $$X_\delta(j\omega) = \frac{1}{2\pi}[X(j\omega) * P(j\omega)] = \frac{1}{T_s}\sum_{k=-\infty}^{\infty} X(j(\omega - k\omega_s))$$
  Sampling **replicates** the original spectrum $X(j\omega)$ periodically every $\omega_s$ rad/s (or $f_s$ Hz), scaled by $1/T_s$.

#### 9.2 Sampling Theorem (Nyquist–Shannon Sampling Theorem) — Proof (`2025 Q4c`, `Sessional Q3.1`)
- **Statement:** A band-limited continuous-time signal $x(t)$ having no frequency components above $f_m$ Hz ($X(j\omega) = 0$ for $|\omega| > \omega_m = 2\pi f_m$) is **uniquely determined** by, and can be **exactly reconstructed** from, its uniformly spaced samples $x(nT_s)$ provided:
  $$f_s \ge 2 f_m \quad \Longleftrightarrow \quad \omega_s \ge 2\omega_m \quad \Longleftrightarrow \quad T_s \le \frac{1}{2f_m}$$
  - **Nyquist Rate:** $f_N = 2 f_m$ (minimum required sampling rate, strictly $> 2f_m$ if $X(j\omega)$ contains an impulse right at $\pm f_m$).
  - **Nyquist Interval:** $T_N = \frac{1}{2 f_m}$ (maximum allowable time between samples).
- **Proof Summary:**
  1. Write $x_\delta(t) = x(t)\sum_{n=-\infty}^{\infty}\delta(t-nT_s)$ and expand the impulse train as $p(t) = \frac{1}{T_s}\sum_{k=-\infty}^{\infty}e^{jk\omega_s t}$.
  2. Taking CTFT: $X_\delta(j\omega) = \frac{1}{T_s}\sum_{k=-\infty}^{\infty} X(j(\omega - k\omega_s))$.
  3. Adjacent spectral replicas centered at $k\omega_s$ and $(k+1)\omega_s$ span $[k\omega_s - \omega_m, k\omega_s + \omega_m]$ and $[(k+1)\omega_s - \omega_m, (k+1)\omega_s + \omega_m]$.
  4. For **no spectral overlap**, we require $\omega_s - \omega_m \ge \omega_m \implies \omega_s \ge 2\omega_m$ (i.e., $f_s \ge 2f_m$).
  5. Passing $x_\delta(t)$ through an **ideal Low-Pass Filter** with gain $T_s$ and cutoff $\omega_c \in [\omega_m, \omega_s - \omega_m]$ isolates the $k=0$ replica $X(j\omega)$ identically, recovering $x(t)$!

![Sampling, Critical Sampling, Aliasing and Reconstruction](./diagrams/u3_sampling_aliasing_recon.svg)

#### 9.3 Aliasing Effect
- **Definition:** When a signal is **under-sampled** ($f_s < 2 f_m$), adjacent shifted replicas $X(j(\omega \pm k\omega_s))$ overlap in the baseband $[-\omega_s/2, \omega_s/2]$. High-frequency components fold back into lower frequencies and masquerade as lower-frequency components (**aliases**), causing irreversible distortion!
- **Alias Frequency Formula:** For a sinusoid of frequency $f_0 > f_s/2$, its perceived aliased frequency in $[0, f_s/2]$ is:
  $$f_{\text{alias}} = \min_{k \in \mathbb{Z}} |f_0 - k f_s|$$
- **Prevention (`Sessional Q1.2`):**
  1. Sample at $f_s > 2 f_m$ (over-sampling provides a guard band for practical filters).
  2. Pass $x(t)$ through an **Anti-Aliasing Low-Pass Filter** (cutoff $f_c \le f_s/2$) *before* the sampler to remove frequencies above $f_s/2$.

#### 9.4 Signal Reconstruction (Sinc Interpolation)
Passing $x_\delta(t)$ through an ideal LPF $H(j\omega) = T_s\,\text{rect}\!\left(\frac{\omega}{2\omega_c}\right)$ (typically $\omega_c = \frac{\omega_s}{2} = \frac{\pi}{T_s}$):
- Inverse FT of $H(j\omega)$ is $h(t) = \frac{\sin(\pi t / T_s)}{\pi t / T_s} = \text{sinc}(t/T_s)$.
- Output $x_r(t) = x_\delta(t) * h(t)$ yields the **Whittaker–Shannon Interpolation Formula**:
  $$x(t) = \sum_{n=-\infty}^{\infty} x(nT_s)\,\frac{\sin\!\left(\frac{\pi(t - nT_s)}{T_s}\right)}{\frac{\pi(t - nT_s)}{T_s}}$$

---

### Part B: Convolution and Correlation

#### 9.5 Convolution Integral & 9.6 Properties of Convolution
For any Continuous-Time LTI system with impulse response $h(t)$ and input $x(t)$, the output $y(t)$ is:
$$y(t) = x(t) * h(t) = \int_{-\infty}^{\infty} x(\tau)\,h(t - \tau)\,d\tau = \int_{-\infty}^{\infty} h(\tau)\,x(t - \tau)\,d\tau$$
- **Properties:**
  1. **Commutative:** $x(t) * h(t) = h(t) * x(t)$
  2. **Associative:** $[x(t) * h_1(t)] * h_2(t) = x(t) * [h_1(t) * h_2(t)]$ (cascade LTI systems combine as $h_1 * h_2$).
  3. **Distributive:** $x(t) * [h_1(t) + h_2(t)] = x(t)*h_1(t) + x(t)*h_2(t)$ (parallel LTI systems add).
  4. **Identity / Impulse Sifting:** $x(t) * \delta(t) = x(t)$; $\quad x(t) * \delta(t - t_0) = x(t - t_0)$.
  5. **Time-Shifting:** If $x(t)*h(t) = y(t)$, then $x(t - t_1) * h(t - t_2) = y(t - t_1 - t_2)$.
  6. **Width Property:** If $x(t)$ has duration $W_1$ and $h(t)$ has duration $W_2$, then $y(t)$ has duration $W_1 + W_2$ (for CT; in DT, length is $L_1 + L_2 - 1$).
  7. **Area Property:** $\int y(t)\,dt = \left(\int x(t)\,dt\right)\left(\int h(t)\,dt\right)$.

#### 9.7 Graphical Method of Convolution (5-Step Exam Algorithm)
1. **Change Variable:** Rewrite both signals in dummy variable $\tau$: $x(\tau)$ and $h(\tau)$. *(Tip: always fold/shift the **simpler** signal since convolution is commutative!)*
2. **Fold:** Reflect $h(\tau)$ across $\tau = 0$ to obtain $h(-\tau)$.
3. **Shift:** Shift $h(-\tau)$ by $t$ to obtain $h(t - \tau)$. (If $t > 0$, it shifts right; if $t < 0$, left.)
4. **Identify Overlap Intervals:** Slide $t$ from $-\infty$ to $+\infty$ and find every distinct region where the edges of $h(t-\tau)$ cross edges of $x(\tau)$.
5. **Multiply & Integrate:** On each interval, multiply $x(\tau)\cdot h(t-\tau)$ and integrate over the exact overlap limits $[\tau_{\min}(t), \tau_{\max}(t)]$, then sketch the piecewise output $y(t)$.

> **Common Graphical Mistakes:** (1) Forgetting that $h(t-\tau)$ has its **right** edge at $\tau = t$ if $h(\tau)$ is causal ($\tau \ge 0$). (2) Integrating over $[0, \infty)$ instead of $[0, t]$. (3) Forgetting to verify continuity at boundary values of $t$ (except when impulses are present, $y(t)$ must be continuous across interval boundaries!).

![Graphical Convolution Stages for u(t)*e^-at u(t) and 2025 Q4(d)](./diagrams/u3_graphical_conv_stages.svg)

#### 9.8 Convolution of Discrete-Time Signals
$$y[n] = x[n] * h[n] = \sum_{k=-\infty}^{\infty} x[k]\,h[n - k]$$
- **Support Rule:** If $x[n]$ starts at $n_1$ (length $L$) and $h[n]$ starts at $n_2$ (length $M$), then $y[n]$ starts at $n_1 + n_2$ and has length **$N = L + M - 1$**.
- **Tabular / Polynomial Multiplication Method (Fastest in Exam!):** Place $x[k]$ along rows and $h[m]$ along columns, fill the $L \times M$ product table, and **sum along anti-diagonals** ($k + m = n$)!

#### 9.9 Overlap-Add (OLA) Method (`2025 Q4a`, `2026 Q4c`) & 9.10 Overlap-Save (OLS) Method
Used when an input sequence $x[n]$ is **very long** (or streaming) and impulse response $h[n]$ has short finite length $M$:

1. **Overlap-Add (OLA) Procedure:**
   - Split $x[n]$ into **non-overlapping** blocks $x_k[n]$ of length $L$ ($k = 0, 1, 2, \dots$).
   - Zero-pad each block $x_k[n]$ and $h[n]$ to length $N = L + M - 1$ (for circular/DFT convolution) or compute $y_k[n] = x_k[n] * h[n]$ of length $L + M - 1$.
   - The last $M - 1$ samples of $y_k[n]$ overlap in time with the first $M - 1$ samples of $y_{k+1}[n]$.
   - **Add** the overlapping samples to form the exact linear convolution $y[n] = \sum_k y_k[n - kL]$.

2. **Overlap-Save (OLS) Procedure:**
   - Form **overlapping** input blocks $x_k[n]$ of length $N = L + M - 1$ by prepending the **last $M - 1$ samples from the previous block** (for block $k=0$, prepend $M - 1$ zeros) before $L$ new samples.
   - Zero-pad $h[n]$ to length $N = L + M - 1$ and compute $N$-point **circular convolution** $y_k[n] = x_k[n] \circledast_N h[n]$.
   - The **first $M - 1$ samples** of each $y_k[n]$ are corrupted by time-domain aliasing and are **discarded**.
   - **Save** and concatenate the remaining $L$ valid samples from each block directly (no additions needed!).

![DT Convolution, Overlap-Add and Overlap-Save](./diagrams/u3_dt_conv_ola_ols.svg)

| Aspect | Overlap-Add (OLA) | Overlap-Save (OLS) |
|---|---|---|
| **Input Segmentation** | Disjoint (non-overlapping) blocks of $L$ samples | Overlapping blocks of $N = L+M-1$ (overlap $M-1$) |
| **Zero-Padding of Input** | Pad each $L$-sample block with $M-1$ zeros | Only pad $M-1$ zeros before the very first block |
| **Output Handling** | **Add** last $M-1$ samples of block $k$ to first $M-1$ of $k+1$ | **Discard** first $M-1$ aliased samples; concatenate remaining $L$ |
| **Arithmetic Overhead** | Requires $(M-1)$ additions per block boundary | No post-additions (slightly faster in streaming DSP) |

#### 9.11–9.13 Correlation: Autocorrelation & Cross-Correlation
- **Definition:** Correlation measures the **similarity** between two signals as a function of time shift (lag) $\tau$ (or $l$). Unlike convolution, **neither signal is folded**!
- **Cross-Correlation:**
  - *Energy Signals (CT):* $R_{xy}(\tau) = \int_{-\infty}^{\infty} x(t)\,y^*(t - \tau)\,dt = \int_{-\infty}^{\infty} x(t+\tau)\,y^*(t)\,dt$
  - *Energy Signals (DT):* $R_{xy}[l] = \sum_{n=-\infty}^{\infty} x[n]\,y^*[n - l]$
  - *Power Signals (CT):* $R_{xy}(\tau) = \lim_{T\to\infty}\frac{1}{2T}\int_{-T}^{T} x(t)\,y^*(t-\tau)\,dt$
  - *Link to Convolution:* $R_{xy}(\tau) = x(\tau) * y^*(-\tau)$.
- **Autocorrelation ($y = x$):**
  - *Energy:* $R_{xx}(\tau) = \int_{-\infty}^{\infty} x(t)x^*(t-\tau)\,dt$; $\quad$ *Power:* $R_{xx}(\tau) = \lim_{T\to\infty}\frac{1}{2T}\int_{-T}^{T} x(t)x^*(t-\tau)\,dt$.
  - *Periodic ($T_0$):* $R_{xx}(\tau) = \frac{1}{T_0}\int_0^{T_0} x(t)x^*(t-\tau)\,dt$.
- **Properties of Autocorrelation (`2025 Q1c`):**
  1. **Value at Origin:** $R_{xx}(0) = E_x$ (for energy signals) or $R_{xx}(0) = P_x$ (for power/periodic signals).
  2. **Maximum at Origin:** $|R_{xx}(\tau)| \le R_{xx}(0)$ for all $\tau$ (proved by Cauchy–Schwarz inequality).
  3. **Conjugate / Even Symmetry:** $R_{xx}(-\tau) = R_{xx}^*(\tau)$; for real signals, $R_{xx}(-\tau) = R_{xx}(\tau)$ (**even** function!).
  4. **Periodicity (`2025 Q1c`):** If $x(t)$ is periodic with period $T_0$, then $R_{xx}(\tau)$ is **also periodic with the same period $T_0$**: $R_{xx}(\tau + T_0) = R_{xx}(\tau)$!
  5. **Fourier Transform Pair (Wiener–Khinchin):** $\mathcal{F}\{R_{xx}(\tau)\} = |X(j\omega)|^2 = \Psi_x(\omega)$ (ESD for energy signals; PSD for power signals).
- **Applications:** Radar/sonar time-delay estimation ($R_{xy}(\tau)$ peaks at echo delay $\tau = t_d$), pitch/periodicity detection of noisy speech, matched filtering, pattern recognition.

![Autocorrelation and Cross-Correlation](./diagrams/u3_correlation.svg)

---

## 10. Unit IV — Laplace Transform

### 10.1 Review of Laplace Transforms
1. **Need for Laplace Transform:** The Fourier Transform requires $\int_{-\infty}^{\infty} |x(t)|\,dt < \infty$, so it fails for growing exponentials like $e^{2t}u(t)$ and unstable systems. Multiplying $x(t)$ by a convergence factor $e^{-\sigma t}$ makes $x(t)e^{-\sigma t}$ integrable for suitable $\sigma \in \mathbb{R}$, generalizing $j\omega$ to the complex frequency $s = \sigma + j\omega$.
2. **Bilateral (Two-Sided) Laplace Transform:**
   $$X(s) = \mathcal{L}\{x(t)\} = \int_{-\infty}^{\infty} x(t) e^{-st}\,dt, \qquad x(t) = \frac{1}{2\pi j}\int_{\sigma - j\infty}^{\sigma + j\infty} X(s) e^{st}\,ds$$
   *(Used for general right-sided, left-sided, and two-sided signals with explicit ROC.)*
3. **Unilateral (One-Sided) Laplace Transform:**
   $$X_u(s) = \mathcal{L}_u\{x(t)\} = \int_{0^-}^{\infty} x(t) e^{-st}\,dt$$
   *(Used for causal signals and solving differential equations with non-zero initial conditions at $t = 0^-$.)*

#### Comprehensive Laplace Transform Pairs Table (Bilateral)
| Time Signal $x(t)$ | Laplace Transform $X(s)$ | Region of Convergence (ROC) |
|---|---|---|
| $\delta(t)$ | $1$ | All $s$ ($\mathbb{C}$) |
| $\delta(t - t_0)$ | $e^{-st_0}$ | All $s$ |
| $u(t)$ | $\frac{1}{s}$ | $\text{Re}(s) > 0$ |
| $-u(-t)$ | $\frac{1}{s}$ | $\text{Re}(s) < 0$ |
| $t\,u(t)$ | $\frac{1}{s^2}$ | $\text{Re}(s) > 0$ |
| $\frac{t^{n-1}}{(n-1)!} u(t)$ | $\frac{1}{s^n}$ | $\text{Re}(s) > 0$ |
| $e^{-at}u(t)$ | $\frac{1}{s + a}$ | $\text{Re}(s) > -\text{Re}(a)$ |
| $-e^{-at}u(-t)$ (`2025 Q1d`) | $\frac{1}{s + a}$ | $\text{Re}(s) < -\text{Re}(a)$ |
| $t e^{-at}u(t)$ | $\frac{1}{(s + a)^2}$ | $\text{Re}(s) > -\text{Re}(a)$ |
| $\cos(\omega_0 t)\,u(t)$ | $\frac{s}{s^2 + \omega_0^2}$ | $\text{Re}(s) > 0$ |
| $\sin(\omega_0 t)\,u(t)$ | $\frac{\omega_0}{s^2 + \omega_0^2}$ | $\text{Re}(s) > 0$ |
| $e^{-at}\cos(\omega_0 t)\,u(t)$ | $\frac{s + a}{(s + a)^2 + \omega_0^2}$ | $\text{Re}(s) > -\text{Re}(a)$ |
| $e^{-at}\sin(\omega_0 t)\,u(t)$ | $\frac{\omega_0}{(s + a)^2 + \omega_0^2}$ | $\text{Re}(s) > -\text{Re}(a)$ |
| $\cosh(at)\,u(t)$ | $\frac{s}{s^2 - a^2}$ | $\text{Re}(s) > |a|$ |
| $\sinh(at)\,u(t)$ | $\frac{a}{s^2 - a^2}$ | $\text{Re}(s) > |a|$ |
| $t\sin(\omega_0 t)\,u(t)$ (`Sess. Q1.3`) | $\frac{2\omega_0 s}{(s^2 + \omega_0^2)^2}$ | $\text{Re}(s) > 0$ |

### 10.2 Region of Convergence (ROC) & Its 8 Properties (`2026 Q5d`, `Sessional Q1.4`)
The **ROC** is the set of all complex values $s = \sigma + j\omega$ for which $\int_{-\infty}^{\infty} |x(t)e^{-\sigma t}|\,dt < \infty$ converges.
1. The ROC consists of **vertical strips** parallel to the $j\omega$-axis in the $s$-plane (depends only on $\sigma = \text{Re}(s)$).
2. The ROC **never contains any poles** (since $|X(s)| \to \infty$ at a pole).
3. If $x(t)$ is of **finite duration** and absolutely integrable, the ROC is the **entire $s$-plane** (possibly excluding $s=0$ or $\infty$).
4. If $x(t)$ is **right-sided** ($x(t)=0$ for $t < t_1$), the ROC is a right half-plane $\text{Re}(s) > \sigma_{\max}$ (to the **right of the rightmost pole**).
5. If $x(t)$ is **left-sided** ($x(t)=0$ for $t > t_2$), the ROC is a left half-plane $\text{Re}(s) < \sigma_{\min}$ (to the **left of the leftmost pole**).
6. If $x(t)$ is **two-sided**, the ROC is a **vertical strip** $\sigma_1 < \text{Re}(s) < \sigma_2$ bounded by poles (if $\sigma_1 \ge \sigma_2$, the bilateral LT does not exist!).
7. The ROC is always a **connected** region.
8. **System Interpretation (`2026 Q1e`):**
   - **Causal LTI System:** $h(t)=0$ for $t<0$ (right-sided), so ROC is $\text{Re}(s) > \sigma_{\max}$ (right half-plane to the right of all poles). *(Note: if $H(s)$ is rational, causality also requires $\deg(\text{num}) \le \deg(\text{den})$ or impulses occur.)*
   - **BIBO Stable LTI System:** $\int |h(t)|dt < \infty \iff$ ROC **contains the $j\omega$-axis** ($\text{Re}(s) = 0$).
   - **Both Causal & Stable:** All poles must lie strictly in the **Left Half-Plane (LHP)** ($\text{Re}(p_k) < 0$), with ROC $\text{Re}(s) > \max \text{Re}(p_k)$.

![s-Plane Pole-Zero Plots, ROC Types & Laplace-Fourier Relationship](./diagrams/u4_s_plane_roc.svg)

### 10.3 Properties of Laplace Transform
Let $x(t) \leftrightarrow X(s)$ with ROC $R_x$ and $y(t) \leftrightarrow Y(s)$ with ROC $R_y$:

| Property | Time Domain | s-Domain (Bilateral) | ROC |
|---|---|---|---|
| **Linearity** | $a x_1(t) + b x_2(t)$ | $a X_1(s) + b X_2(s)$ | At least $R_1 \cap R_2$ |
| **Time Shifting** | $x(t - t_0)$ | $e^{-st_0} X(s)$ | $R_x$ |
| **Frequency Shifting** | $e^{s_0 t} x(t)$ | $X(s - s_0)$ | $R_x + \text{Re}(s_0)$ |
| **Time Scaling** | $x(at)\; (a \ne 0)$ | $\frac{1}{|a|} X\!\left(\frac{s}{a}\right)$ | $a R_x$ |
| **Time Reversal** | $x(-t)$ | $X(-s)$ | $-R_x$ |
| **Differentiation in Time** | $\frac{dx(t)}{dt}$ | $s X(s)$ (Bilateral) / $sX_u(s) - x(0^-)$ (Unilateral) | At least $R_x$ |
| **2nd Derivative (Unilateral)** | $\frac{d^2 y}{dt^2}$ | $s^2 Y_u(s) - s y(0^-) - y'(0^-)$ | $\text{Re}(s) > \sigma_0$ |
| **Integration in Time (`2025 Q5a`)** | $\int_{-\infty}^t x(\tau)\,d\tau$ | $\frac{X(s)}{s}$ | $R_x \cap \{\text{Re}(s) > 0\}$ |
| **Differentiation in s (`2025 Q5a`)** | $-t\,x(t)$ (or $t\,x(t)$) | $\frac{dX(s)}{ds}$ (or $-\frac{dX(s)}{ds}$) | $R_x$ |
| **Time Convolution (`2026 Q5b`)** | $x(t) * h(t)$ | $X(s)\,H(s)$ | At least $R_x \cap R_h$ |
| **Initial Value Theorem (IVT)** | $x(0^+)$ (causal, no $\delta(t)$ at 0) | $\lim_{s\to\infty} s X(s)$ | Valid if proper rational |
| **Final Value Theorem (FVT)** | $\lim_{t\to\infty} x(t)$ | $\lim_{s\to 0} s X(s)$ | Valid iff all poles of $sX(s)$ in LHP |

**Proof of Two Exam-Asked Properties (`2025 Q5a`, `2026 Q5b`):**
- **Time Integration:** Let $y(t) = \int_{-\infty}^t x(\tau)\,d\tau = x(t) * u(t)$. Using convolution (or integration by parts):
  $$\mathcal{L}\left\{\int_{-\infty}^t x(\tau)\,d\tau\right\} = X(s)\cdot \frac{1}{s} = \frac{X(s)}{s}, \quad \text{ROC: } R_x \cap \{\text{Re}(s) > 0\}$$
- **Differentiation in s-Domain:** Differentiate $X(s) = \int_{-\infty}^{\infty} x(t)e^{-st}\,dt$ w.r.t. $s$:
  $$\frac{dX(s)}{ds} = \int_{-\infty}^{\infty} x(t)(-t)e^{-st}\,dt = \mathcal{L}\{-t x(t)\} \implies t x(t) \longleftrightarrow -\frac{dX(s)}{ds}$$
- **Time Convolution:** $\mathcal{L}\{x(t)*h(t)\} = \int_{-\infty}^{\infty}\left[\int_{-\infty}^{\infty}x(\tau)h(t-\tau)d\tau\right]e^{-st}dt = \int_{-\infty}^{\infty} x(\tau)e^{-s\tau}\left[\int_{-\infty}^{\infty} h(u)e^{-su}du\right]d\tau = X(s)H(s)$.

### 10.4 Poles and Zeros & 10.5 Relation Between Laplace and Fourier Transforms
- **Transfer Function:** $H(s) = \frac{N(s)}{D(s)} = K\frac{\prod_{i=1}^M (s - z_i)}{\prod_{k=1}^N (s - p_k)}$:
  - **Zeros ($z_i$):** Roots of $N(s) = 0$ (marked `o` on s-plane; $H(z_i)=0$).
  - **Poles ($p_k$):** Roots of $D(s) = 0$ (marked `×` on s-plane; $|H(p_k)|=\infty$).
- **Laplace–Fourier Relationship:**
  Substituting $s = \sigma + j\omega$ gives $X(\sigma + j\omega) = \int_{-\infty}^{\infty} [x(t)e^{-\sigma t}]e^{-j\omega t}\,dt = \mathcal{F}\{x(t)e^{-\sigma t}\}$.
  Evaluating $X(s)$ along the imaginary axis ($\sigma = 0$, i.e., $s = j\omega$):
  $$X(j\omega) = X(s)\Big|_{s = j\omega} \quad \Longleftrightarrow \quad \text{the } j\omega\text{-axis lies inside the ROC of } X(s)$$
  *(If the $j\omega$-axis is NOT in the ROC—e.g. $e^{2t}u(t)$ with ROC $\text{Re}(s)>2$—you CANNOT substitute $s=j\omega$ to get a Fourier transform!)*

### 10.6 Inverse Laplace Transform
1. **Inspection:** Match standard pairs directly (e.g., $\frac{1}{s+2} \to e^{-2t}u(t)$ for $\text{Re}(s) > -2$).
2. **Partial Fraction Expansion (PFE) for Rational $X(s) = N(s)/D(s)$:**
   - *Step 0:* If $\deg(N) \ge \deg(D)$, perform polynomial long division first so $X(s) = \text{poly}(s) + \frac{R(s)}{D(s)}$ (strictly proper).
   - *Case A — Distinct Real Poles:* $X(s) = \sum_{k=1}^N \frac{A_k}{s - p_k}$, where $A_k = \left[(s - p_k)X(s)\right]\big|_{s = p_k}$.
   - *Case B — Repeated Poles of Order $r$:* Terms $\frac{B_1}{s-p} + \frac{B_2}{(s-p)^2} + \dots + \frac{B_r}{(s-p)^r}$, with $B_{r-m} = \frac{1}{m!}\frac{d^m}{ds^m}[(s-p)^r X(s)]\big|_{s=p}$, inverting via $\frac{1}{(s-p)^k} \leftrightarrow \frac{t^{k-1}}{(k-1)!}e^{pt}u(t)$ (for right-sided).
   - *Case C — Complex Conjugate Poles (`2025 Q5c`, `Sessional Q4.1`):* Complete the square in the quadratic factor: $(s + \alpha)^2 + \omega_d^2$, rewrite numerator as $C_1(s + \alpha) + C_2 \omega_d$, and invert to $e^{-\alpha t}[C_1\cos(\omega_d t) + C_2\sin(\omega_d t)]u(t)$.
   - *ROC Rule:* For each pole $p_k$, if ROC lies to its **right** ($\text{Re}(s) > \text{Re}(p_k)$), use $+e^{p_k t}u(t)$; if ROC lies to its **left** ($\text{Re}(s) < \text{Re}(p_k)$), use $-e^{p_k t}u(-t)$!

### 10.7 Solutions to Differential Equations & 10.8 System Behaviour
Given an $N$-th order linear constant-coefficient differential equation (LCCDE):
$$\sum_{k=0}^N a_k \frac{d^k y(t)}{dt^k} = \sum_{m=0}^M b_m \frac{d^m x(t)}{dt^m}$$
1. Apply the **Unilateral Laplace Transform** using $\mathcal{L}_u\{y'(t)\} = sY(s) - y(0^-)$, $\mathcal{L}_u\{y''(t)\} = s^2 Y(s) - sy(0^-) - y'(0^-)$.
2. Collect terms to separate the **Total Response**:
   $$Y(s) = \underbrace{\frac{I(s)}{D(s)}}_{\text{Zero-Input Response (ZIR)}} + \underbrace{\frac{N(s)}{D(s)} X(s)}_{\text{Zero-State Response (ZSR)}} = Y_{\text{ZIR}}(s) + H(s)X(s)$$
   - **ZIR (Natural/Free response from ICs alone):** Set $x(t) = 0$; depends only on $y(0^-), y'(0^-), \dots$.
   - **ZSR (Forced response from input alone):** Set all initial conditions to zero; $H(s) = \frac{Y_{\text{ZSR}}(s)}{X(s)} = \frac{N(s)}{D(s)}$ is the **Transfer Function**, and $h(t) = \mathcal{L}^{-1}\{H(s)\}$ is the **Impulse Response**.
   - **Natural vs. Forced Response:** *Natural* modes come from system poles (roots of $D(s)=0$); *Forced* modes come from poles of the input $X(s)$.
3. **System Behaviour from Pole Locations:**
   - **LHP real pole ($s = -\alpha < 0$):** Decaying exponential $e^{-\alpha t}$ (overdamped/stable).
   - **LHP complex conjugate poles ($s = -\alpha \pm j\omega_d$, $\alpha > 0$):** Damped oscillation $e^{-\alpha t}\cos(\omega_d t + \phi)$ (underdamped/stable).
   - **Imaginary-axis simple poles ($s = \pm j\omega_0$):** Sustained oscillation (marginally stable; repeated poles on $j\omega$-axis are unstable!).
   - **RHP pole ($\alpha > 0$):** Exponential growth $e^{+\alpha t}$ (BIBO unstable!).

![Differential Equation Workflow and Pole Location Effects](./diagrams/u4_diffeq_response.svg)

---

## 11. Unit V — Z-Transform

### 11.1 Definition of Z-Transform
1. **Bilateral Z-Transform:** Converts a discrete-time sequence $x[n]$ into a function of complex variable $z = r e^{j\omega}$:
   $$X(z) = \mathcal{Z}\{x[n]\} = \sum_{n=-\infty}^{\infty} x[n] z^{-n}$$
2. **Unilateral Z-Transform:** Used for causal sequences & difference equations with initial conditions ($n < 0$):
   $$X_u(z) = \sum_{n=0}^{\infty} x[n] z^{-n}$$
3. **Relationship to DTFT:** Setting $z = e^{j\omega}$ (i.e., $r = |z| = 1$, the **unit circle**) yields $X(e^{j\omega}) = X(z)\big|_{z=e^{j\omega}}$, valid iff the **unit circle lies inside the ROC**.

#### Essential Z-Transform Pairs
| Sequence $x[n]$ | Z-Transform $X(z)$ | ROC |
|---|---|---|
| $\delta[n]$ | $1$ | All $z$ ($\mathbb{C}$) |
| $\delta[n - k]$ ($k > 0$) | $z^{-k}$ | $|z| > 0$ ($z \ne 0$) |
| $u[n]$ | $\frac{1}{1 - z^{-1}} = \frac{z}{z - 1}$ | $|z| > 1$ |
| $-u[-n - 1]$ | $\frac{1}{1 - z^{-1}} = \frac{z}{z - 1}$ | $|z| < 1$ |
| $a^n u[n]$ | $\frac{1}{1 - a z^{-1}} = \frac{z}{z - a}$ | $|z| > |a|$ |
| $-a^n u[-n - 1]$ (`2025 Q1e`) | $\frac{1}{1 - a z^{-1}} = \frac{z}{z - a}$ | $|z| < |a|$ |
| $n\,a^n u[n]$ | $\frac{a z^{-1}}{(1 - a z^{-1})^2} = \frac{a z}{(z - a)^2}$ | $|z| > |a|$ |
| $n^2 u[n]$ (`2025 Q6c-i`) | $\frac{z^{-1}(1 + z^{-1})}{(1 - z^{-1})^3} = \frac{z(z+1)}{(z-1)^3}$ | $|z| > 1$ |
| $r^n \cos(\omega_0 n)\,u[n]$ | $\frac{1 - r\cos(\omega_0) z^{-1}}{1 - 2r\cos(\omega_0) z^{-1} + r^2 z^{-2}}$ | $|z| > r$ |
| $r^n \sin(\omega_0 n)\,u[n]$ | $\frac{r\sin(\omega_0) z^{-1}}{1 - 2r\cos(\omega_0) z^{-1} + r^2 z^{-2}}$ | $|z| > r$ |

### 11.2 Properties of Z-Transform
| Property | Sequence Domain | z-Domain | ROC |
|---|---|---|---|
| **Linearity** | $a x_1[n] + b x_2[n]$ | $a X_1(z) + b X_2(z)$ | At least $R_1 \cap R_2$ |
| **Time Shifting (Bilateral)** | $x[n - k]$ | $z^{-k} X(z)$ | $R_x$ (except $z=0$ or $\infty$) |
| **Time Shifting (Unilateral)** | $x[n - 1]$; $x[n - 2]$ | $z^{-1}X_u(z) + x[-1]$; $z^{-2}X_u(z) + z^{-1}x[-1] + x[-2]$ | Causal |
| **Scaling in z-Domain / $a^n$** | $a^n x[n]$ | $X(z/a)$ | $|a| R_x$ |
| **Time Reversal** | $x[-n]$ | $X(z^{-1})$ | $1 / R_x$ |
| **Differentiation in z (`2026 Q6a`)** | $n\,x[n]$ | $-z \frac{dX(z)}{dz}$ | $R_x$ |
| **Convolution** | $x[n] * h[n]$ | $X(z)\,H(z)$ | At least $R_x \cap R_h$ |
| **Accumulation** | $\sum_{k=-\infty}^n x[k]$ | $\frac{1}{1 - z^{-1}} X(z)$ | $R_x \cap \{|z| > 1\}$ |
| **Initial Value Theorem** | $x[0]$ (causal $x[n]=0, n<0$) | $\lim_{z\to\infty} X(z)$ | Exterior ROC |
| **Final Value Theorem** | $\lim_{n\to\infty} x[n]$ | $\lim_{z\to 1} (1 - z^{-1})X(z)$ | Valid iff all poles of $(1-z^{-1})X(z)$ inside $|z|<1$ |

**Proof of Differentiation in z-Domain (`2026 Q6a`):**
Differentiate $X(z) = \sum_{n=-\infty}^{\infty} x[n] z^{-n}$ w.r.t. $z$:
$$\frac{dX(z)}{dz} = \sum_{n=-\infty}^{\infty} (-n)\,x[n]\,z^{-n-1} = -z^{-1}\sum_{n=-\infty}^{\infty} (n\,x[n])\,z^{-n} \implies n\,x[n] \longleftrightarrow -z\frac{dX(z)}{dz}$$

### 11.3 Region of Convergence (ROC) of Z-Transform (`2025 Q6a`)
The ROC is the set of $z \in \mathbb{C}$ where $\sum_{n=-\infty}^{\infty} |x[n]| |z|^{-n} < \infty$:
1. The ROC is a **ring (annulus)** centered at the origin $z=0$: $r_1 < |z| < r_2$ (depends only on $|z|$).
2. The ROC **cannot contain any poles**.
3. If $x[n]$ is **finite-duration**, the ROC is the **entire $z$-plane** except possibly $z=0$ (if $n>0$ exists) and/or $z=\infty$ (if $n<0$ exists).
4. If $x[n]$ is **right-sided** ($x[n]=0$ for $n < n_1$), ROC extends **outward** from the outermost finite pole: $|z| > r_{\max}$ (excluding $\infty$ if $n_1 < 0$).
5. If $x[n]$ is **left-sided** ($x[n]=0$ for $n > n_2$), ROC extends **inward** from the innermost non-zero pole: $|z| < r_{\min}$ (excluding $0$ if $n_2 > 0$).
6. If $x[n]$ is **two-sided**, ROC is an **annular ring** $r_1 < |z| < r_2$ bounded by poles on both sides.
7. The ROC is always **connected**.
8. **Causality & Stability:**
   - **Causal LTI System:** ROC is the exterior of a circle $|z| > r_{\max}$ **and includes $z = \infty$** (i.e., degree of numerator in $z$ $\le$ degree of denominator in $z$).
   - **BIBO Stable LTI System:** $\sum |h[n]| < \infty \iff$ ROC **contains the unit circle $|z| = 1$**.
   - **Causal & Stable System:** All poles lie strictly **inside the unit circle** ($|p_k| < 1$ for all $k$).

![z-Plane Unit Circle, ROC Configurations and Contour Integration](./diagrams/u5_z_plane_roc.svg)

### 11.4–11.7 Inverse Z-Transform (All 4 Prescribed Methods)
$$x[n] = \mathcal{Z}^{-1}\{X(z)\} = \frac{1}{2\pi j}\oint_C X(z) z^{n-1}\,dz$$
where $C$ is a counterclockwise closed contour inside the ROC encircling the origin.

1. **Method 1: Inspection:** Recognize standard pairs directly (e.g., $\frac{1}{1 - \frac{1}{3}z^{-1}}$ with $|z| < \frac{1}{3} \implies -\left(\frac{1}{3}\right)^n u[-n-1]$).
2. **Method 2: Partial Fraction Expansion (PFE) (`2025 Q6b`):**
   - Express $X(z)$ in powers of $z^{-1}$ (or expand $\frac{X(z)}{z}$ in $z$), ensuring numerator degree $<$ denominator degree (long divide first if needed).
   - Decompose into $\sum \frac{A_k}{1 - p_k z^{-1}}$ (plus repeated terms if any).
   - For each pole $p_k$: if ROC has $|z| > |p_k|$ $\to +A_k (p_k)^n u[n]$; if ROC has $|z| < |p_k|$ $\to -A_k (p_k)^n u[-n-1]$.
3. **Method 3: Power Series Expansion / Long Division (`2026 Q6c`):**
   - Expand $X(z)$ into a Laurent series $\sum_{n} c_n z^{-n}$ by polynomial long division; read off $x[n] = c_n$.
   - **Right-sided ROC ($|z| > r_{\max}$):** Arrange numerator and denominator in **descending powers of $z$** (ascending powers of $z^{-1}$) to obtain negative powers $z^{-n}$ ($n \ge 0$).
   - **Left-sided ROC ($|z| < r_{\min}$):** Arrange numerator and denominator in **ascending powers of $z$** (descending powers of $z^{-1}$) to obtain positive powers $z^{+m} = z^{-(-m)}$ ($n < 0$).
4. **Method 4: Contour Integration / Residue Method (`2026 Q6b`):**
   - By **Cauchy's Residue Theorem**, for $n \ge 0$ (or all $n$):
     $$x[n] = \sum_{\text{all poles } p_k \text{ inside } C} \text{Res}\!\left[X(z) z^{n-1},\; z = p_k\right]$$
   - For a **simple pole** at $z = p_k$: $\text{Res} = \left.(z - p_k) X(z) z^{n-1}\right|_{z = p_k}$.
   - For an **$m$-th order pole** at $z = p_k$: $\text{Res} = \frac{1}{(m-1)!}\lim_{z\to p_k}\frac{d^{m-1}}{dz^{m-1}}\left[(z - p_k)^m X(z) z^{n-1}\right]$.
   - *(Note: If $n < 0$ introduces a pole at $z = 0$ inside $C$, it is simpler to substitute $m = -n$ or enclose the exterior poles with a minus sign!)*

### 11.8 Parseval's Relation (Discrete-Time / Z-Domain)
For two sequences $x_1[n], x_2[n]$ whose ROCs overlap on the unit circle:
$$\sum_{n=-\infty}^{\infty} x_1[n]\,x_2^*[n] = \frac{1}{2\pi j}\oint_C X_1(v)\,X_2^*\!\left(\frac{1}{v^*}\right) v^{-1}\,dv \quad \xrightarrow{\text{on } v=e^{j\omega}} \quad \sum_{n=-\infty}^{\infty} |x[n]|^2 = \frac{1}{2\pi}\int_{-\pi}^{\pi} |X(e^{j\omega})|^2\,d\omega$$
- **Proof Sketch:** Replace $x_1[n]$ by $\frac{1}{2\pi j}\oint_C X_1(v) v^{n-1}dv$ inside $\sum_n x_1[n]x_2^*[n]$, swap sum and integral, and recognize $\sum_n x_2^*[n] v^n = X_2^*(1/v^*)$.

### 11.9 Analysis of Discrete-Time Systems Using Z-Transform
Given an LTI difference equation:
$$\sum_{k=0}^{N} a_k\,y[n - k] = \sum_{m=0}^{M} b_m\,x[n - m] \quad (a_0 = 1)$$
1. Taking the Z-transform (assuming initial rest: $y[n]=0$ for $n<0$ when $x[n]=0$ for $n<0$):
   $$H(z) = \frac{Y(z)}{X(z)} = \frac{\sum_{m=0}^{M} b_m z^{-m}}{1 + \sum_{k=1}^{N} a_k z^{-k}}$$
2. **Impulse Response:** $h[n] = \mathcal{Z}^{-1}\{H(z)\}$ (with causal ROC $|z| > \max|p_k|$).
3. **Stability & Causality:** Causal iff $\deg_z(\text{num}) \le \deg_z(\text{den})$ and ROC is $|z| > r_{\max}$. BIBO stable iff all poles satisfy $|p_k| < 1$ (unit circle in ROC).
4. **Frequency Response:** If stable ($|z|=1 \in \text{ROC}$), $H(e^{j\omega}) = H(z)\big|_{z = e^{j\omega}}$.

### 11.10 Realization of Discrete-Time Systems (Consistent Numerical Demonstration!)
Let us realize the **exact** exam difference equation (`2025 Q6d` & `2026 Q6d`) across **ALL FOUR** structures so you can see how they relate!
Given:
$$y[n] - 5y[n-1] + 6y[n-2] = x[n] + 2x[n-1] + 50x[n-2]$$
Transfer function:
$$H(z) = \frac{Y(z)}{X(z)} = \frac{1 + 2z^{-1} + 50z^{-2}}{1 - 5z^{-1} + 6z^{-2}} = \frac{1 + 2z^{-1} + 50z^{-2}}{(1 - 2z^{-1})(1 - 3z^{-1})}$$
*(Notice: $a_1 = -5, a_2 = +6 \implies$ feedback coefficients in $y[n] = +5y[n-1] - 6y[n-2] + x[n] + 2x[n-1] + 50x[n-2]$ have **flipped signs** $+5$ and $-6$!)*

1. **Direct Form I:** Implements $y[n]$ directly as two cascaded parts: feedforward zeros ($b_0, b_1, b_2$) using 2 delays for $x[n]$, followed by feedback poles ($-a_1=+5, -a_2=-6$) using 2 separate delays for $y[n]$. Total delays = **$N + M = 4$** (non-canonical).
2. **Direct Form II (Canonical) (`2025 Q6d`, `2026 Q6d`):** Since LTI blocks commute, swap the pole and zero sections and **merge the two delay chains** into one shared intermediate variable $w[n]$:
   $$w[n] = x[n] + 5w[n-1] - 6w[n-2], \qquad y[n] = w[n] + 2w[n-1] + 50w[n-2]$$
   Total delays = **$\max(N, M) = 2$** (minimum possible — canonical!).

![Direct Form I and Direct Form II Realizations for 2025 & 2026 Q6(d)](./diagrams/u5_realization_direct.svg)

3. **Cascade Form:** Factor $H(z) = H_1(z)\cdot H_2(z)$ into 1st-order or 2nd-order sections in series:
   $$H(z) = \underbrace{\left(\frac{1}{1 - 2z^{-1}}\right)}_{H_1(z)} \cdot \underbrace{\left(\frac{1 + 2z^{-1} + 50z^{-2}}{1 - 3z^{-1}}\right)}_{H_2(z)}$$
   Intermediate equations: $v[n] = x[n] + 2v[n-1]$; $\;w_2[n] = v[n] + 3w_2[n-1]$; $\;y[n] = w_2[n] + 2w_2[n-1] + 50w_2[n-2]$. (Uses 3 delays here, or 2 if $H_2$ shares/uses DF-II; less sensitive to coefficient quantization for high-order filters.)
4. **Parallel Form:** Perform partial fraction expansion of $H(z)$ in $z^{-1}$ (dividing out the constant term since $\deg = 2/2$):
   $$H(z) = \frac{25}{3} - \frac{29}{1 - 2z^{-1}} + \frac{65/3}{1 - 3z^{-1}}$$
   *(Verify at $z^{-1}=0$: $\frac{25}{3} - 29 + \frac{65}{3} = 30 - 29 = 1$!)* Each branch operates independently on $x[n]$ and sums at the output: $y[n] = \frac{25}{3}x[n] + y_1[n] + y_2[n]$ where $y_1[n] = 2y_1[n-1] - 29x[n]$ and $y_2[n] = 3y_2[n-1] + \frac{65}{3}x[n]$.

![Cascade and Parallel Realizations for H(z)](./diagrams/u5_realization_cascade_parallel.svg)

---

## 12. Extensive Mathematical Derivations Summary

All major derivations required for 6–12 mark examination questions are derived step by step in Units I–V above and verified in Sections 14–16. Master these **Top 10 Exam Derivations**:
1. **Exponential & Trigonometric Fourier Series Coefficient Orthogonality Derivation** (Sec. 7.5–7.6)
2. **Fourier Transform of Rectangular Pulse $\text{rect}(t/\tau)$ & Magnitude Spectrum** (`2025 Q3a-ii`, `2026 Q3d`)
3. **Fourier Transform Properties: Time-Shift, Freq-Shift, Time-Diff, Time-Conv** (`2025 Q3b`, `2026 Q3c`, `Sess. Q2.2`)
4. **Fourier Transform of Signum Function $\text{sgn}(t)$** (`2026 Q1b`, `Sess. Q2.1-i`)
5. **Parseval's Theorem & Energy Spectral Density Derivation** (`2025 Q3d`, `2026 Q3b`)
6. **Sampling Theorem Statement, Proof & Sinc Reconstruction** (`2025 Q4c`, `Sess. Q3.1`)
7. **Laplace Transform Properties: Time Integration, s-Differentiation, Time Convolution** (`2025 Q5a`, `2026 Q5b`)
8. **Solution of 2nd-Order Differential Equation via Unilateral Laplace Transform** (`2025 Q5d`, `2026 Q5a`, `Sess. Q4.2`)
9. **Z-Transform Differentiation Property ($n x[n] \leftrightarrow -z dX/dz$)** (`2026 Q6a`)
10. **Inverse Z-Transform via Residue/Contour Integral & Direct Form II Derivation** (`2025 Q6d`, `2026 Q6b,d`)

---

## 13. Detailed Diagrams, Waveforms, Pole-Zero & ROC Plots Index

All 21 vector SVG diagrams generated in `./diagrams/` are embedded in their respective units and verified for clear axes, labels, and mathematical accuracy:

| Unit | Diagram File | Content Illustrated |
|---|---|---|
| **I** | [`u1_signal_classification.svg`](./diagrams/u1_signal_classification.svg) | Complete taxonomy tree of signals |
| **I** | [`u1_ct_dt_periodic_aperiodic.svg`](./diagrams/u1_ct_dt_periodic_aperiodic.svg) | CT, DT, Periodic ($T_0=2$), Aperiodic ($e^{-t}u(t)$) |
| **I** | [`u1_elementary_signals.svg`](./diagrams/u1_elementary_signals.svg) | Unit impulse, unit step, ramp, real exponentials, sinusoid |
| **I** | [`u1_even_odd_decomp.svg`](./diagrams/u1_even_odd_decomp.svg) | CT even/odd + discrete decomposition of `2025 Q1(a)` |
| **I** | [`u1_energy_power_det_rand.svg`](./diagrams/u1_energy_power_det_rand.svg) | Energy vs Power (`2025 Q2d`), Deterministic vs Random |
| **I** | [`u1_time_amplitude_ops.svg`](./diagrams/u1_time_amplitude_ops.svg) | Amplitude scaling, shifting, compression, reversal, `x(-3t-4)` |
| **I** | [`u1_system_properties.svg`](./diagrams/u1_system_properties.svg) | Linearity, TI, Memoryless, Causality, BIBO stability blocks |
| **I** | [`u1_fourier_series_waves.svg`](./diagrams/u1_fourier_series_waves.svg) | `2025 Q2(b)` square wave, `2026 Q2(c)` triangle wave, $|C_n|$ spectrum |
| **II** | [`u2_ft_rect_spectrum.svg`](./diagrams/u2_ft_rect_spectrum.svg) | Rect pulse, $\text{sinc}$ FT, Magnitude & Phase spectra |
| **II** | [`u2_ft_exp_periodic.svg`](./diagrams/u2_ft_exp_periodic.svg) | $e^{-at}u(t)$ mag/phase + periodic impulse train FT |
| **II** | [`u2_singularity_esd_parseval.svg`](./diagrams/u2_singularity_esd_parseval.svg) | $\text{sgn}(t)$, ESD area ($2\pi E$), singularity chain |
| **II** | [`u2_dtft_periodic_spectrum.svg`](./diagrams/u2_dtft_periodic_spectrum.svg) | $2\pi$-periodic DTFT mag/phase of $a^n u[n]$ |
| **III** | [`u3_sampling_aliasing_recon.svg`](./diagrams/u3_sampling_aliasing_recon.svg) | Over/critical/under-sampling (aliasing), anti-aliasing & LPF chain |
| **III** | [`u3_graphical_conv_stages.svg`](./diagrams/u3_graphical_conv_stages.svg) | Step-by-step folding/shifting/overlap for `2025 Q4(b,d)` & `2026 Q4(a)` |
| **III** | [`u3_dt_conv_ola_ols.svg`](./diagrams/u3_dt_conv_ola_ols.svg) | DT conv (`2026 Q4b`), Overlap-Add (`2025 Q4a`/`2026 Q4c`), Overlap-Save |
| **III** | [`u3_correlation.svg`](./diagrams/u3_correlation.svg) | Autocorrelation $R_{xx}(\tau)$ & Cross-correlation $R_{xy}(\tau)$ |
| **IV** | [`u4_s_plane_roc.svg`](./diagrams/u4_s_plane_roc.svg) | Right/left/two-sided $s$-plane ROCs (`2025 Q5b`) & $j\omega$-axis |
| **IV** | [`u4_diffeq_response.svg`](./diagrams/u4_diffeq_response.svg) | ODE solution flowchart + LHP/RHP pole time responses |
| **V** | [`u5_z_plane_roc.svg`](./diagrams/u5_z_plane_roc.svg) | $z$-plane unit circle, exterior, annular (`2025 Q6b`), contour $C$ |
| **V** | [`u5_realization_direct.svg`](./diagrams/u5_realization_direct.svg) | Direct Form I & Direct Form II for `2025/2026 Q6(d)` |
| **V** | [`u5_realization_cascade_parallel.svg`](./diagrams/u5_realization_cascade_parallel.svg) | Cascade & Parallel forms for same $H(z)$ |

---

## 14. Solved Numerical Problem Bank (Verified Step-by-Step)

*(Note: All PYQ numericals are solved in full in Sections 15–16 below; this Problem Bank provides **newly created, complementary practice numericals** covering topics not directly tested numerically in the 3 papers, formatted with the 10-step verification framework so zero syllabus gaps remain!)*

### Problem N1 (Unit I — Periodicity of Combined Sinusoids) — *Practice*
1. **Problem Statement:** Determine whether $x(t) = 3\cos(4\pi t) + 5\sin(6\pi t) - 2\cos(10 t)$ is periodic; if not, test $y(t) = 3\cos(4\pi t) + 5\sin(6\pi t)$.
2. **Given:** Three sinusoidal components with $\omega_1 = 4\pi$, $\omega_2 = 6\pi$, $\omega_3 = 10$ rad/s.
3. **Required:** Periodicity check and fundamental period $T_0$ where periodic.
4. **Formula:** $T_i = \frac{2\pi}{\omega_i}$; sum is periodic iff all period ratios $T_i/T_j \in \mathbb{Q}$.
5. **Substitution & Calculation:**
   - $T_1 = \frac{2\pi}{4\pi} = \frac{1}{2}\text{ s}$, $\quad T_2 = \frac{2\pi}{6\pi} = \frac{1}{3}\text{ s}$, $\quad T_3 = \frac{2\pi}{10} = \frac{\pi}{5}\text{ s}$.
   - For $x(t)$: $T_1 / T_3 = \frac{1/2}{\pi/5} = \frac{5}{2\pi} \notin \mathbb{Q}$ (**irrational!**) $\implies$ $x(t)$ is **Aperiodic**.
   - For $y(t)$: $T_1 / T_2 = \frac{1/2}{1/3} = \frac{3}{2} \in \mathbb{Q}$ (rational!) $\implies$ $y(t)$ is **Periodic** with $T_0 = 2 T_1 = 3 T_2 = 1\text{ s}$.
6. **Final Answer:** $x(t)$ is **aperiodic**; $y(t)$ is **periodic** with $T_0 = 1\text{ s}$.
7. **Verification:** $y(t+1) = 3\cos(4\pi t + 4\pi) + 5\sin(6\pi t + 6\pi) = y(t)$.
8. **Common Mistake:** Assuming every sum of sinusoids is periodic without checking $\pi$ cancellation.

### Problem N2 (Unit II — DTFT & Parseval's Relation) — *Practice*
1. **Problem Statement:** Find the DTFT of $x[n] = (0.5)^n u[n] - (0.5)^{-n} u[-n-1]$? Instead let's solve a cleaner two-sided DTFT: $x[n] = (0.5)^{|n|}$ and compute its total energy via Parseval's theorem.
2. **Given:** $x[n] = (0.5)^{|n|}$ for all $n \in \mathbb{Z}$.
3. **Required:** $X(e^{j\omega})$ and energy $E$.
4. **Formula:** $X(e^{j\omega}) = \sum_{n=-\infty}^{\infty} x[n]e^{-j\omega n}$; $\quad E = \sum_{n=-\infty}^{\infty} |x[n]|^2$.
5. **Step-by-Step Calculation:**
   - Split at $n=0$: $x[n] = (0.5)^n u[n] + (0.5)^{-n}u[-n-1]$.
   - $\sum_{n=0}^{\infty} (0.5e^{-j\omega})^n = \frac{1}{1 - 0.5e^{-j\omega}}$.
   - $\sum_{n=-\infty}^{-1} (0.5)^{-n} e^{-j\omega n} = \sum_{m=1}^{\infty} (0.5 e^{j\omega})^m = \frac{0.5 e^{j\omega}}{1 - 0.5 e^{j\omega}}$.
   - Combine over common denominator $(1 - 0.5e^{-j\omega})(1 - 0.5e^{j\omega}) = 1.25 - \cos\omega$:
     $$X(e^{j\omega}) = \frac{(1 - 0.5e^{j\omega}) + 0.5e^{j\omega}(1 - 0.5e^{-j\omega})}{1.25 - \cos\omega} = \frac{1 - 0.25}{1.25 - \cos\omega} = \frac{0.75}{1.25 - \cos\omega}$$
   - Energy (time domain): $E = 1 + 2\sum_{n=1}^{\infty} (0.25)^n = 1 + 2\left(\frac{0.25}{1 - 0.25}\right) = 1 + \frac{2}{3} = \frac{5}{3}$.
6. **Final Answer:** $X(e^{j\omega}) = \frac{0.75}{1.25 - \cos\omega}$, $\quad E = \frac{5}{3}$.
7. **Verification:** $X(e^{j0}) = \frac{0.75}{0.25} = 3 = 1 + 2\sum_{n=1}^\infty (0.5)^n = 1 + 2(1) = 3$. Exact!
8. **Common Mistake:** Double-counting $n=0$ when splitting $a^{|n|}$.

### Problem N3 (Unit III — Aliasing Frequency Identification) — *Practice*
1. **Problem Statement:** A continuous-time signal $x(t) = 3\cos(100\pi t) + 2\sin(700\pi t)$ is sampled at $f_s = 500\text{ Hz}$. Determine the frequencies present in the reconstructed signal after an ideal LPF with cutoff $f_s/2 = 250\text{ Hz}$.
2. **Given:** $f_1 = 50\text{ Hz}$, $f_2 = 350\text{ Hz}$, $f_s = 500\text{ Hz}$.
3. **Required:** Baseband frequencies after sampling & ideal LPF.
4. **Formula:** $f_{\text{alias}} = \min_{k\in\mathbb{Z}}|f_0 - k f_s| \in [0, f_s/2]$.
5. **Calculation:**
   - $f_1 = 50\text{ Hz} < 250\text{ Hz}$ $\implies$ **no aliasing**, stays $50\text{ Hz}$.
   - $f_2 = 350\text{ Hz} > 250\text{ Hz}$ $\implies$ **aliased!** With $k=1$: $|350 - 500| = 150\text{ Hz} < 250\text{ Hz}$ (note: $\sin(2\pi(350)n/500) = \sin(2\pi(-150)n/500) = -\sin(300\pi n/500)$ — phase inverted!).
6. **Final Answer:** Reconstructed signal is $x_r(t) = 3\cos(100\pi t) - 2\sin(300\pi t)$ ($50\text{ Hz}$ and $150\text{ Hz}$).
7. **Verification:** $2\pi(350)/500 = 1.4\pi \equiv -0.6\pi \pmod{2\pi}$, and $\sin(-0.6\pi n) = -\sin(0.6\pi n)$.
8. **Common Mistake:** Forgetting the sign flip when $\sin(\dots)$ folds from $(f_s/2, f_s)$.

### Problem N4 (Unit III — Overlap-Save (OLS) Worked Example) — *Practice*
1. **Problem Statement:** Compute $x[n] * h[n]$ for $h[n] = \{1, -1\}$ ($M=2$) and $x[n] = \{1, 2, 3, 4, 4, 3, 2, 1\}$ using **Overlap-Save** with block output length $L = 4$ (so $N = L + M - 1 = 5$).
2. **Step-by-Step Calculation:**
   - $M - 1 = 1$ sample overlap; zero-pad $h$ to $N=5$: $h_p = [1, -1, 0, 0, 0]$.
   - **Block 1** (prepend 1 zero + first 4 samples): $x_1 = [0, 1, 2, 3, 4]$.
     Circular conv $y_1 = x_1 \circledast_5 h_p$:
     - $y_1[0] = 0(1) + 4(-1) = -4$ *(aliased — discard!)*
     - $y_1[1] = 1 - 0 = 1$, $y_1[2] = 2 - 1 = 1$, $y_1[3] = 3 - 2 = 1$, $y_1[4] = 4 - 3 = 1$.
     - Save last 4: $[1, 1, 1, 1]$.
   - **Block 2** (prepend last 1 sample `4` of Block 1 + next 4 samples): $x_2 = [4, 4, 3, 2, 1]$.
     Circular conv $y_2 = x_2 \circledast_5 h_p$:
     - $y_2[0] = 4 - 1 = 3$ *(aliased — discard!)*
     - $y_2[1] = 4 - 4 = 0$, $y_2[2] = 3 - 4 = -1$, $y_2[3] = 2 - 3 = -1$, $y_2[4] = 1 - 2 = -1$.
     - Save last 4: $[0, -1, -1, -1]$.
   - **Block 3** (prepend `1` + zeros to flush tail): $x_3 = [1, 0, 0, 0, 0] \implies y_3 = [1, -1, 0, 0, 0]$, discard first `1`, save `-1` (length $8+2-1 = 9$ total!).
3. **Final Answer:** $y[n] = \{1, 1, 1, 1, 0, -1, -1, -1, -1\}$ — identical to Overlap-Add!
4. **Common Mistake:** Forgetting the final flush block for the last $M-1$ tail samples.

### Problem N5 (Unit III — Autocorrelation & Cross-Correlation) — *Practice*
1. **Problem Statement:** Find the autocorrelation of $x[n] = \{1, 2, 1\}$ and cross-correlation of $x[n] = \{1, 2, 1\}$ with $y[n] = \{1, -1, 1\}$.
2. **Formula:** $R_{xx}[l] = \sum_n x[n]x[n-l]$; $\quad R_{xy}[l] = \sum_n x[n]y[n-l] = x[l] * y[-l]$.
3. **Calculation:**
   - **Autocorrelation ($R_{xx}[l]$):** Since $y[n] = x[n]$ is symmetric, $x[-l] = \{1, 2, 1\}$:
     - $l = 0$: $1^2 + 2^2 + 1^2 = 6$ ($= E_x$, maximum!).
     - $l = \pm 1$: $1(2) + 2(1) = 4$.
     - $l = \pm 2$: $1(1) = 1$.
     - Result: $R_{xx}[l] = \{1, 4, \underset{\uparrow}{6}, 4, 1\}$ (even & peaks at $l=0$!).
   - **Cross-correlation ($R_{xy}[l]$):** Fold $y[n]$ to $y[-n] = \{1, -1, 1\}$ (symmetric, for $n=-2,-1,0$):
     - $l = -2$: $1(1) = 1$; $l = -1$: $1(-1)+2(1) = 1$; $l = 0$: $1(1)+2(-1)+1(1) = 0$; $l = 1$: $2(1)+1(-1) = 1$; $l = 2$: $1(1) = 1$.
     - Result: $R_{xy}[l] = \{1, 1, \underset{\uparrow}{0}, 1, 1\}$.
4. **Verification:** $R_{xx}[0] = 6 = E_x$, $R_{xx}[-l] = R_{xx}[l]$, $|R_{xx}[l]| \le 6$.

### Problem N6 (Unit V — Parseval's Relation in Z-Domain / DTFT) — *Practice*
1. **Problem Statement:** Using Parseval's relation, find the energy of $x[n]$ whose Z-transform is $X(z) = \frac{1}{1 - 0.5z^{-1}}$ with ROC $|z| > 0.5$.
2. **Calculation:**
   - Unit circle $|z|=1$ is in ROC $\implies X(e^{j\omega}) = \frac{1}{1 - 0.5e^{-j\omega}}$, $|X(e^{j\omega})|^2 = \frac{1}{1.25 - \cos\omega}$.
   - Using contour integration on $|z|=1$: $E = \frac{1}{2\pi j}\oint_{|z|=1} \frac{1}{1-0.5z^{-1}} \frac{1}{1-0.5z} \frac{dz}{z} = \frac{1}{2\pi j}\oint_{|z|=1} \frac{dz}{(z-0.5)(1-0.5z)}$.
   - Only pole inside $|z|=1$ is $z = 0.5$ ($z=2$ is outside!).
   - Residue at $z = 0.5$: $\frac{1}{1 - 0.5(0.5)} = \frac{1}{0.75} = \frac{4}{3}$.
3. **Final Answer:** $E = \frac{4}{3}$.
4. **Verification:** $x[n] = (0.5)^n u[n] \implies E = \sum_{n=0}^{\infty} (0.25)^n = \frac{1}{1-0.25} = \frac{4}{3}$. Exact!

---

## 15. Previous-Year Questions with Complete Model Answers

*(Every single question from both 70-mark university papers is transcribed verbatim below with exact filename, page number, unit, marks, OR alternatives, and complete step-by-step model solutions.)*

---

### Paper 1: `SS Sem 2025(Dec)` — Code `4774/9` (B.Tech. ECE III-Sem CBCS, 70 Marks, 3 Hours)
**Source Files:** `WhatsApp Image 2026-12-19 at 8.59.24 PM.jpeg` (Page 1 of 2), `WhatsApp Image 2026-12-19 at 8.59.25 PM.jpeg` (Page 2 of 2)

#### PART–A (Marks: 5 × 2 = 10)

**Q1(a)** *(Page 1 | Unit I | 2 Marks | Numerical)*  
> *"Find an even and odd components of the following signal $x(n) = \{-3, 1, \underset{\uparrow}{2}, -4, 2\}$."*

**Model Answer:**
- Arrow at `2` marks $n = 0$: $x[-2] = -3,\; x[-1] = 1,\; x[0] = 2,\; x[1] = -4,\; x[2] = 2$.
- Folded sequence $x[-n]$: $x[-(-2)] = x[2] = 2,\; x[1] = -4,\; x[0] = 2,\; x[-1] = 1,\; x[-2] = -3 \implies x[-n] = \{2, -4, \underset{\uparrow}{2}, 1, -3\}$.
- **Even component** $x_e[n] = \frac{1}{2}(x[n] + x[-n])$:
  - $n=-2$: $\frac{-3+2}{2} = -0.5$ | $n=-1$: $\frac{1-4}{2} = -1.5$ | $n=0$: $\frac{2+2}{2} = 2$ | $n=1$: $-1.5$ | $n=2$: $-0.5$.
  - $\boxed{x_e[n] = \{-0.5,\; -1.5,\; \underset{\uparrow}{2},\; -1.5,\; -0.5\}}$
- **Odd component** $x_o[n] = \frac{1}{2}(x[n] - x[-n])$:
  - $n=-2$: $\frac{-3-2}{2} = -2.5$ | $n=-1$: $\frac{1-(-4)}{2} = 2.5$ | $n=0$: $0$ | $n=1$: $-2.5$ | $n=2$: $2.5$.
  - $\boxed{x_o[n] = \{-2.5,\; 2.5,\; \underset{\uparrow}{0},\; -2.5,\; 2.5\}}$
*(See Figure [`u1_even_odd_decomp.svg`](./diagrams/u1_even_odd_decomp.svg).)*

---

**Q1(b)** *(Page 1 | Unit II | 2 Marks | Numerical)*  
> *"Using the duality property, determine the Fourier transform of the signal $x(t) = \frac{1}{1+(3t)^2}$."*

**Model Answer:**
1. Start from the standard pair: $e^{-a|t|} \longleftrightarrow \frac{2a}{a^2 + \omega^2}$ ($a > 0$). Setting $a = 1$:
   $$e^{-|t|} \longleftrightarrow \frac{2}{1 + \omega^2}$$
2. Apply **Duality Property** ($X(jt) \leftrightarrow 2\pi x(-\omega)$):
   $$\frac{2}{1 + t^2} \longleftrightarrow 2\pi e^{-|-\omega|} = 2\pi e^{-|\omega|} \implies \frac{1}{1 + t^2} \longleftrightarrow \pi e^{-|\omega|}$$
3. Apply **Time Scaling** ($g(at) \leftrightarrow \frac{1}{|a|} G(j\omega/a)$) with $a = 3$:
   $$\boxed{\mathcal{F}\left\{\frac{1}{1 + (3t)^2}\right\} = \frac{\pi}{3} e^{-|\omega|/3}}$$

---

**Q1(c)** *(Page 1 | Unit III | 2 Marks | Theoretical)*  
> *"Write the properties of Auto correlation for periodic signals."*

**Model Answer:**  
For a periodic signal $x(t)$ of period $T_0$ with $R_{xx}(\tau) = \frac{1}{T_0}\int_{0}^{T_0} x(t)x^*(t-\tau)\,dt$:
1. **Periodicity:** $R_{xx}(\tau)$ is also periodic with the **same period $T_0$**: $R_{xx}(\tau + T_0) = R_{xx}(\tau)$.
2. **Value at Origin = Average Power:** $R_{xx}(0) = \frac{1}{T_0}\int_0^{T_0}|x(t)|^2 dt = P_x$.
3. **Maximum at $\tau = 0$ (and at $\tau = kT_0$):** $|R_{xx}(\tau)| \le R_{xx}(0)$.
4. **Symmetry:** $R_{xx}(-\tau) = R_{xx}^*(\tau)$ (even function $R_{xx}(-\tau)=R_{xx}(\tau)$ for real $x(t)$).
5. **PSD Relation:** $\mathcal{F}\{R_{xx}(\tau)\} = S_{xx}(\omega) = 2\pi \sum_{k=-\infty}^{\infty} |C_k|^2 \delta(\omega - k\omega_0)$.

---

**Q1(d)** *(Page 1 | Unit IV | 2 Marks | Numerical)*  
> *"Find Laplace transform of $x(t) = -e^{-at}u(-t)$ and also find its ROC."*

**Model Answer:**
- Since $u(-t) = 1$ for $t < 0$ and $0$ for $t > 0$:
  $$X(s) = \int_{-\infty}^{0} -e^{-at} e^{-st}\,dt = -\int_{-\infty}^{0} e^{-(s+a)t}\,dt$$
- Let $\tau = -t$ ($t$ from $-\infty \to 0 \implies \tau$ from $\infty \to 0$, $dt = -d\tau$):
  $$X(s) = -\int_{0}^{\infty} e^{(s+a)\tau}\,d\tau = -\left[\frac{e^{(s+a)\tau}}{s+a}\right]_0^{\infty}$$
- The upper limit $\tau \to \infty$ converges **if and only if** $\text{Re}(s + a) < 0$, i.e., **$\text{Re}(s) < -\text{Re}(a)$** (for real $a$, $\text{Re}(s) < -a$).
- Then $X(s) = -\left(0 - \frac{1}{s+a}\right) = \boxed{\frac{1}{s+a}, \quad \text{ROC: } \text{Re}(s) < -\text{Re}(a)}$.

---

**Q1(e)** *(Page 1 | Unit V | 2 Marks | Numerical)*  
> *"Compute the Z-Transform of the signal $x(n) = \left(\frac{1}{3}\right)^n u(-n-1)$."*

**Model Answer:**
- Since $u(-n-1) = 1$ for $n \le -1$, substitute $m = -n$ ($m = 1, 2, \dots$):
  $$X(z) = \sum_{n=-\infty}^{-1} \left(\frac{1}{3}\right)^n z^{-n} = \sum_{m=1}^{\infty} (3z)^m = \frac{3z}{1 - 3z} \quad (\text{converges iff } |3z| < 1 \iff |z| < \tfrac{1}{3})$$
- Divide numerator and denominator by $-3z$:
  $$\boxed{X(z) = \frac{-1}{1 - \frac{1}{3}z^{-1}} = \frac{-z}{z - \frac{1}{3}}, \quad \text{ROC: } |z| < \frac{1}{3}}$$

---

#### PART–B (Marks: 5 × 12 = 60)

**Q2(a)** *(Page 1 | Unit I | ~6 Marks | Numerical/Analytical)*  
> *"Determine whether system $y(t) = x(t) + x(t-3) + \int_0^t x(\tau)d\tau$ is linear, causal, stable, memoryless."*

**Model Answer:**
1. **Linearity:** Let $x(t) = a_1 x_1(t) + a_2 x_2(t)$.
   $$\mathcal{T}\{a_1 x_1 + a_2 x_2\} = a_1 x_1(t)+a_2 x_2(t) + a_1 x_1(t-3)+a_2 x_2(t-3) + \int_0^t [a_1 x_1(\tau)+a_2 x_2(\tau)]d\tau = a_1 y_1(t) + a_2 y_2(t)$$
   $\implies$ **LINEAR**.
2. **Causality:**
   - For $t \ge 0$: $x(t)$, $x(t-3)$, and $\int_0^t x(\tau)d\tau$ depend only on $\tau \in [0, t] \le t$.
   - *Strict check for $t < 0$:* If $t = -1$, $\int_0^{-1} x(\tau)d\tau = -\int_{-1}^0 x(\tau)d\tau$ uses values in $[-1, 0]$ which are $> t = -1$ (future)! Thus, over all $t \in (-\infty, \infty)$ it is **non-causal** (though for causal inputs starting at $t \ge 0$, it behaves causally). *(State both clearly so full credit is guaranteed!)*
3. **Stability (BIBO):** Test bounded input $x(t) = u(t)$ ($|x(t)| \le 1$). For $t > 3$:
   $$y(t) = 1 + 1 + \int_0^t 1\,d\tau = 2 + t \xrightarrow{t\to\infty} \infty$$
   Bounded input produces unbounded output $\implies$ **UNSTABLE**.
4. **Memoryless:** Output $y(t)$ depends on past sample $x(t-3)$ and past integral $\int_0^t x(\tau)d\tau$ (not just $x(t)$) $\implies$ **DYNAMIC (with memory), NOT memoryless**.

---

**Q2(b)** *(Page 1 | Unit I | ~6 Marks | Numerical)*  
> *"Consider the periodic square wave $x(t)$ shown in Figure below. Determine the trigonometric Fourier series of $x(t)$."*  
> *(Figure shows pulses: $[-5,-4]: -1$, $[-2,-1]: +1$, $[1,2]: -1$, $[4,5]: +1$, $0$ elsewhere; see [`u1_fourier_series_waves.svg`](./diagrams/u1_fourier_series_waves.svg).)*

**Model Answer:**
1. **Identify Period & Symmetry:**
   - Pattern repeats every $T_0 = 6\text{ s}$ (e.g., $[-2,-1]$ pulse $+1$ repeats at $[4,5]$).
   - Fundamental frequency: $\omega_0 = \frac{2\pi}{T_0} = \frac{2\pi}{6} = \frac{\pi}{3}\text{ rad/s}$.
   - Check symmetry around $t=0$ over $[-3, 3]$: $x(t) = +1$ on $(-2,-1)$, $x(t) = -1$ on $(1, 2)$, and $0$ elsewhere. Clearly $x(-t) = -x(t)$ (**Odd Symmetry**) AND $x(t - 3) = -x(t)$ (**Half-Wave Symmetry**)!
2. **DC & Cosine Coefficients:** Because $x(t)$ is odd, $\mathbf{a_0 = 0}$ and $\mathbf{a_n = 0}$ for all $n \ge 1$.
3. **Sine Coefficients $b_n$:**
   $$b_n = \frac{2}{T_0}\int_{-3}^{3} x(t)\sin(n\omega_0 t)\,dt = \frac{4}{6}\int_{0}^{3} x(t)\sin\!\left(\frac{n\pi t}{3}\right)dt = \frac{2}{3}\int_{1}^{2} (-1)\sin\!\left(\frac{n\pi t}{3}\right)dt$$
   $$b_n = -\frac{2}{3}\left[-\frac{\cos(n\pi t/3)}{n\pi/3}\right]_1^2 = \frac{2}{n\pi}\left[\cos\!\left(\frac{2n\pi}{3}\right) - \cos\!\left(\frac{n\pi}{3}\right)\right]$$
   - Evaluate first few harmonics:
     - $n=1$: $b_1 = \frac{2}{\pi}\left(-\frac{1}{2} - \frac{1}{2}\right) = -\frac{2}{\pi}$
     - $n=2$: $b_2 = \frac{2}{2\pi}\left(-\frac{1}{2} - \left(-\frac{1}{2}\right)\right) = 0$ (all even $n$ are zero by half-wave symmetry!)
     - $n=3$: $b_3 = \frac{2}{3\pi}(1 - (-1)) = \frac{4}{3\pi}$
     - $n=5$: $b_5 = \frac{2}{5\pi}\left(-\frac{1}{2} - \frac{1}{2}\right) = -\frac{2}{5\pi}$
4. **Final Trigonometric Fourier Series:**
   $$\boxed{x(t) = \sum_{\substack{n=1\\ n\text{ odd}}}^{\infty} \frac{2}{n\pi}\left[\cos\!\left(\frac{2n\pi}{3}\right) - \cos\!\left(\frac{n\pi}{3}\right)\right]\sin\!\left(\frac{n\pi t}{3}\right) = -\frac{2}{\pi}\sin\!\left(\frac{\pi t}{3}\right) + \frac{4}{3\pi}\sin(\pi t) - \frac{2}{5\pi}\sin\!\left(\frac{5\pi t}{3}\right) + \dots}$$

**(OR)**

**Q2(c)** *(Page 1 | Unit I | ~6 Marks | Numerical)*  
> *"For the exponential Fourier series $x(t) = \sum_{k=-\infty}^{\infty} C_k e^{jk\omega_0 t},\; C_k = \frac{1}{2+jk}$. Find the corresponding time-domain signal."*

**Model Answer:**
- **Method 1 (Closed-Form Periodic Exponential):**
  Consider a periodic signal of period $T_0 = \frac{2\pi}{\omega_0}$ formed by periodically repeating $A e^{-at}$ over $(0, T_0)$:
  $$C_k = \frac{1}{T_0}\int_0^{T_0} A e^{-at}e^{-jk\omega_0 t}\,dt = \frac{A(1 - e^{-aT_0})}{T_0(a + jk\omega_0)}$$
  Comparing with $C_k = \frac{1}{2 + jk} = \frac{1/\omega_0}{(2/\omega_0) + jk}$ (or for $\omega_0 = 1, T_0 = 2\pi$):
  - Setting $a = 2\omega_0$ and $\frac{A(1 - e^{-a T_0})}{T_0 \omega_0} = 1 \implies \frac{A(1 - e^{-4\pi})}{2\pi} = 1 \implies A = \frac{2\pi}{1 - e^{-4\pi}}$.
  - Thus on the fundamental period $0 < t < \frac{2\pi}{\omega_0}$ (periodically extended with period $T_0 = 2\pi/\omega_0$):
    $$\boxed{x(t) = \frac{2\pi}{1 - e^{-4\pi}}\,e^{-2\omega_0 t}, \quad 0 < t < \frac{2\pi}{\omega_0}\;\text{(periodically repeated)}}$$
- **Method 2 (Real Trigonometric Form):** Pairing $+k$ and $-k$ terms ($C_0 = \frac{1}{2}$, $C_{\pm k} = \frac{2 \mp jk}{4 + k^2}$):
  $$\boxed{x(t) = \frac{1}{2} + \sum_{k=1}^{\infty} \frac{4\cos(k\omega_0 t) + 2k\sin(k\omega_0 t)}{4 + k^2}}$$

---

**Q2(d)** *(Page 1 | Unit I | ~6 Marks | Numerical)*  
> *"Test the following signals are energy or power. (i) $x[n] = 2e^{j3n}$ (ii) $x[n] = (-0.5)^n u(n)$."*

**Model Answer:**
- **(i) $x[n] = 2e^{j3n}$:**
  - $|x[n]|^2 = |2e^{j3n}|^2 = 4$ for all $n$.
  - $E = \sum_{n=-\infty}^{\infty} 4 = \infty$.
  - $P = \lim_{N\to\infty}\frac{1}{2N+1}\sum_{n=-N}^{N} 4 = \lim_{N\to\infty}\frac{4(2N+1)}{2N+1} = \mathbf{4}$ ($0 < P < \infty$).
  - $\implies$ **Power Signal** ($P = 4, E = \infty$).
- **(ii) $x[n] = (-0.5)^n u[n]$:**
  - $E = \sum_{n=0}^{\infty} |(-0.5)^n|^2 = \sum_{n=0}^{\infty} (0.25)^n = \frac{1}{1 - 0.25} = \frac{4}{3} < \infty$.
  - $P = \lim_{N\to\infty}\frac{1}{2N+1}\sum_{n=0}^{N} (0.25)^n = \lim_{N\to\infty}\frac{4/3}{2N+1} = 0$.
  - $\implies$ **Energy Signal** ($E = \frac{4}{3}, P = 0$).

---

**Q3(a)** *(Page 1 | Unit II | ~6 Marks | Numerical)*  
> *"Find the Fourier transform of the following signals (i) $x(t) = e^{-at}u(t)$ (ii) $x(t) = \text{rect}\left(\frac{t}{\tau}\right)$."*

**Model Answer:**
- **(i) $x(t) = e^{-at}u(t)$ ($a > 0$):**
  $$X(j\omega) = \int_{0}^{\infty} e^{-at}e^{-j\omega t}\,dt = \int_{0}^{\infty} e^{-(a+j\omega)t}\,dt = \left[\frac{e^{-(a+j\omega)t}}{-(a+j\omega)}\right]_0^{\infty} = \boxed{\frac{1}{a + j\omega}}$$
- **(ii) $x(t) = \text{rect}\!\left(\frac{t}{\tau}\right) = 1$ for $|t| \le \tau/2$, $0$ otherwise:**
  $$X(j\omega) = \int_{-\tau/2}^{\tau/2} 1\cdot e^{-j\omega t}\,dt = \left[\frac{e^{-j\omega t}}{-j\omega}\right]_{-\tau/2}^{\tau/2} = \frac{e^{j\omega\tau/2} - e^{-j\omega\tau/2}}{j\omega} = \frac{2\sin(\omega\tau/2)}{\omega} = \boxed{\tau\,\frac{\sin(\omega\tau/2)}{\omega\tau/2}}$$
  *(Note: at $\omega = 0$, $X(0) = \tau$ by L'Hôpital's rule. See [`u2_ft_rect_spectrum.svg`](./diagrams/u2_ft_rect_spectrum.svg).)*

---

**Q3(b)** *(Page 1 | Unit II | ~6 Marks | Derivation)*  
> *"State and prove the following properties of Fourier transform. (i) Time shifting (ii) Differentiation in time (iii) Frequency shifting property."*

**Model Answer:** *(Full derivations already given cleanly in **Section 8.4**! State the theorem, write the integral definition, perform the exact substitution $\tau = t - t_0$ for (i), differentiate the synthesis integral w.r.t. $t$ for (ii), and group exponents $e^{-j(\omega-\omega_0)t}$ for (iii).)*

**(OR)**

**Q3(c)** *(Page 2 | Unit II | ~6 Marks | Numerical)*  
> *"Find the Fourier transform of $\frac{1}{\tau}\left\{1 - \frac{|t|}{\tau}\right\}$."*

**Model Answer:**  
*(Standard triangular pulse $x(t) = \frac{1}{\tau}\left(1 - \frac{|t|}{\tau}\right)$ for $|t| \le \tau$, $0$ for $|t| > \tau$.)*
- **Method 1 (Convolution Property — Cleanest!):** Notice that $x(t) = \frac{1}{\tau}\,\text{rect}\!\left(\frac{t}{\tau}\right) * \frac{1}{\tau}\,\text{rect}\!\left(\frac{t}{\tau}\right)$? Wait: let's check the height at $t=0$: $\int_{-\tau/2}^{\tau/2} \frac{1}{\tau}\cdot 1\,d\tau' = \frac{1}{\tau}\cdot \tau = 1 \ne \frac{1}{\tau}$! Careful! $\text{rect}(t/\tau) * \text{rect}(t/\tau)$ has peak height $\tau$ and base $[-\tau, \tau]$! Therefore:
  $$x(t) = \frac{1}{\tau^2}\left[\text{rect}\!\left(\frac{t}{\tau}\right) * \text{rect}\!\left(\frac{t}{\tau}\right)\right]$$
  Since $\mathcal{F}\{\text{rect}(t/\tau)\} = \tau\,\frac{\sin(\omega\tau/2)}{\omega\tau/2}$, by the **Convolution Property**:
  $$X(j\omega) = \frac{1}{\tau^2}\left[\tau\,\frac{\sin(\omega\tau/2)}{\omega\tau/2}\right]^2 = \boxed{\left[\frac{\sin(\omega\tau/2)}{\omega\tau/2}\right]^2 = \text{sinc}^2\!\left(\frac{\omega\tau}{2\pi}\right)}$$
- **Method 2 (Direct Integration by Parts):** Split $\int_{-\tau}^{0}\frac{1}{\tau}(1+\frac{t}{\tau})e^{-j\omega t}dt + \int_0^{\tau}\frac{1}{\tau}(1-\frac{t}{\tau})e^{-j\omega t}dt = \frac{2(1 - \cos(\omega\tau))}{\omega^2\tau^2} = \frac{4\sin^2(\omega\tau/2)}{\omega^2\tau^2} = \left[\frac{\sin(\omega\tau/2)}{\omega\tau/2}\right]^2$.

---

**Q3(d)** *(Page 2 | Unit II | ~6 Marks | Derivation)*  
> *"Develop an expression for Energy density spectrum."*

**Model Answer:** *(Derive Parseval's Theorem as in **Section 8.7–8.8**: start from $E = \int_{-\infty}^{\infty} x(t)x^*(t)dt$, substitute $x^*(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} X^*(j\omega)e^{-j\omega t}d\omega$, interchange integrals to obtain $E = \frac{1}{2\pi}\int_{-\infty}^{\infty}|X(j\omega)|^2 d\omega = \int_{-\infty}^{\infty}|X(j2\pi f)|^2 df$, and define Energy Spectral Density $\Psi_x(\omega) = |X(j\omega)|^2$ as energy per unit bandwidth. Include [`u2_singularity_esd_parseval.svg`](./diagrams/u2_singularity_esd_parseval.svg).)*

---

**Q4(a)** *(Page 2 | Unit III | ~6 Marks | Numerical — EXACT REPEAT IN 2026 Q4c!)*  
> *"Find the convolution of the following two causal sequences using overlap add method. $h(n) = \{1, -1\}$, $x(n) = \{1, 2, 3, 4, 4, 3, 2, 1\}$."*

**Model Answer:**
- Length of $h[n]$: $M = 2$. Length of $x[n]$: $8$. Choose block size $L = 4$ (gives 2 blocks).
- Block transform length: $N = L + M - 1 = 4 + 2 - 1 = 5$.
- **Segment $x[n]$ into disjoint blocks of length $L=4$ and zero-pad to $N=5$:**
  - $x_1[n] = \{1, 2, 3, 4, 0\}$, $\quad x_2[n] = \{4, 3, 2, 1, 0\}$, $\quad h_p[n] = \{1, -1, 0, 0, 0\}$.
- **Convolve each block with $h[n]$ (using $y_k[n] = x_k[n] - x_k[n-1]$ or DFT/circular conv):**
  - Block 1 ($n = 0..4$): $y_1[n] = \{1,\; 2-1,\; 3-2,\; 4-3,\; 0-4\} = \{1, 1, 1, 1, -4\}$.
  - Block 2 ($n = 4..8$): $y_2[n] = \{4,\; 3-4,\; 2-3,\; 1-2,\; 0-1\} = \{4, -1, -1, -1, -1\}$.
- **Overlap and Add ($M - 1 = 1$ overlapping sample at index $n=4$):**
  - $y[0..3] = \{1, 1, 1, 1\}$
  - $y[4] = y_1[4] + y_2[0] = -4 + 4 = 0$
  - $y[5..8] = \{-1, -1, -1, -1\}$
- **Final Output:** $\boxed{y[n] = \{1, 1, 1, 1, 0, -1, -1, -1, -1\}}$ *(Length = $8 + 2 - 1 = 9$; see [`u3_dt_conv_ola_ols.svg`](./diagrams/u3_dt_conv_ola_ols.svg).)*

---

**Q4(b)** *(Page 2 | Unit III | ~6 Marks | Numerical/Graphical)*  
> *"Find the output of an LTI system whose impulse response and input signals are given respectively using graphical method. $x(t) = u(t)$, $h(t) = e^{-at}u(t)$."*

**Model Answer:** *(Assumed $a > 0$; also see [`u3_graphical_conv_stages.svg`](./diagrams/u3_graphical_conv_stages.svg).)*
1. $y(t) = \int_{-\infty}^{\infty} x(\tau)h(t-\tau)\,d\tau$. Here $x(\tau) = u(\tau)$ ($\tau \ge 0$) and $h(t-\tau) = e^{-a(t-\tau)}u(t-\tau)$ ($\tau \le t$).
2. **Case 1 ($t < 0$):** Support of $x(\tau)$ ($\tau \ge 0$) and $h(t-\tau)$ ($\tau \le t < 0$) do **not overlap** $\implies y(t) = 0$.
3. **Case 2 ($t \ge 0$):** Overlap interval is $0 \le \tau \le t$:
   $$y(t) = \int_0^t 1\cdot e^{-a(t-\tau)}\,d\tau = e^{-at}\int_0^t e^{a\tau}\,d\tau = e^{-at}\left[\frac{e^{a\tau}}{a}\right]_0^t = \frac{1 - e^{-at}}{a}$$
4. **Final Answer:** $\boxed{y(t) = \frac{1}{a}\left(1 - e^{-at}\right)u(t)}$.

**(OR)**

**Q4(c)** *(Page 2 | Unit III | ~6 Marks | Derivation)*  
> *"State and prove sampling theorem. With necessary derivations and corresponding waveforms illustrate the effect of aliasing condition."*

**Model Answer:** *(Write the full statement ($f_s \ge 2f_m$), impulse-train model $x_\delta(t)=x(t)\sum\delta(t-nT_s)$, Fourier series expansion of $p(t)$, derivation of $X_\delta(j\omega) = \frac{1}{T_s}\sum_k X(j(\omega-k\omega_s))$, non-overlap condition $\omega_s - \omega_m \ge \omega_m$, ideal LPF sinc interpolation, and sketch all 3 cases $\omega_s > 2\omega_m$, $\omega_s = 2\omega_m$, and $\omega_s < 2\omega_m$ showing overlap/aliasing as in **Section 9.1–9.4** and [`u3_sampling_aliasing_recon.svg`](./diagrams/u3_sampling_aliasing_recon.svg).)*

---

**Q4(d)** *(Page 2 | Unit III | ~6 Marks | Numerical)*  
> *"Find the convolution between the signals $x(t) = e^{-2t}u(t)$, $h(t) = u(t+2)$."*

**Model Answer:** *(See [`u3_graphical_conv_stages.svg`](./diagrams/u3_graphical_conv_stages.svg) panel (b).)*
- $y(t) = \int_{-\infty}^{\infty} x(\tau)h(t-\tau)\,d\tau = \int_{-\infty}^{\infty} e^{-2\tau}u(\tau)\,u(t-\tau+2)\,d\tau$.
- Active region: $\tau \ge 0$ AND $t - \tau + 2 \ge 0 \iff \tau \le t + 2$.
- **Case 1 ($t + 2 < 0 \iff t < -2$):** No overlap $\implies y(t) = 0$.
- **Case 2 ($t \ge -2$):** Overlap is $0 \le \tau \le t + 2$:
  $$y(t) = \int_0^{t+2} e^{-2\tau}\,d\tau = \left[\frac{e^{-2\tau}}{-2}\right]_0^{t+2} = \frac{1}{2}\left(1 - e^{-2(t+2)}\right)$$
- **Final Answer:** $\boxed{y(t) = \frac{1}{2}\left(1 - e^{-2(t+2)}\right)u(t+2)}$.

---

**Q5(a)** *(Page 2 | Unit IV | ~6 Marks | Derivation)*  
> *"State and prove the following properties of Laplace transform. (i) Integration in time (ii) Differentiation in S domain."*

**Model Answer:** *(Full statements, ROCs, and step-by-step proofs given in **Section 10.3**: (i) $\int_{-\infty}^t x(\tau)d\tau \leftrightarrow \frac{X(s)}{s}$ using integration by parts or convolution with $u(t)$; (ii) $t x(t) \leftrightarrow -\frac{dX(s)}{ds}$ by differentiating $\int x(t)e^{-st}dt$ w.r.t. $s$.)*

---

**Q5(b)** *(Page 2 | Unit IV | ~6 Marks | Numerical)*  
> *"Find the inverse Laplace transform of the following $X(s)$: $X(S) = \frac{2S + 4}{S^2 + 4S + 3},\; -3 < \text{Re}(S) < -1$."*

**Model Answer:**
1. **Factor Denominator:** $s^2 + 4s + 3 = (s + 1)(s + 3)$ (poles at $s = -1, -3$).
2. **Partial Fractions:**
   $$\frac{2s + 4}{(s + 1)(s + 3)} = \frac{A}{s + 1} + \frac{B}{s + 3}$$
   - $A = \left.\frac{2s+4}{s+3}\right|_{s=-1} = \frac{2}{2} = 1$; $\quad B = \left.\frac{2s+4}{s+1}\right|_{s=-3} = \frac{-2}{-2} = 1$.
   - Thus $X(s) = \frac{1}{s + 1} + \frac{1}{s + 3}$.
3. **Apply ROC $-3 < \text{Re}(s) < -1$:**
   - For pole $s = -3$: ROC has $\text{Re}(s) > -3$ (right-sided) $\implies e^{-3t}u(t)$.
   - For pole $s = -1$: ROC has $\text{Re}(s) < -1$ (left-sided) $\implies -e^{-t}u(-t)$.
4. **Final Answer:** $\boxed{x(t) = e^{-3t}u(t) - e^{-t}u(-t)}$. *(See ROC plot [`u4_s_plane_roc.svg`](./diagrams/u4_s_plane_roc.svg) panel (c).)*

**(OR)**

**Q5(c)** *(Page 2 | Unit IV | ~6 Marks | Numerical)*  
> *"Find the inverse Laplace transform of the following $X(s)$: $X(S) = \frac{S + 1}{S^3 + 4S^2 + 6S + 4}$."*

**Model Answer:** *(Assuming standard causal right-sided ROC $\text{Re}(s) > -1$.)*
1. **Factor Cubic Denominator:** Test $s = -2$: $(-2)^3 + 4(-2)^2 + 6(-2) + 4 = -8 + 16 - 12 + 4 = 0$!
   Dividing by $(s + 2)$: $s^3 + 4s^2 + 6s + 4 = (s + 2)(s^2 + 2s + 2) = (s + 2)[(s + 1)^2 + 1^2]$.
2. **Partial Fractions:**
   $$\frac{s + 1}{(s + 2)(s^2 + 2s + 2)} = \frac{A}{s + 2} + \frac{Bs + C}{s^2 + 2s + 2}$$
   - $A = \left.\frac{s+1}{s^2+2s+2}\right|_{s=-2} = \frac{-1}{4 - 4 + 2} = -\frac{1}{2}$.
   - Cross-multiply: $s + 1 = -\frac{1}{2}(s^2 + 2s + 2) + (Bs + C)(s + 2)$.
   - Compare $s^2$: $0 = -\frac{1}{2} + B \implies B = \frac{1}{2}$.
   - Compare constants ($s=0$): $1 = -1 + 2C \implies C = 1$.
3. **Rewrite Quadratic Term & Invert:**
   $$X(s) = -\frac{1/2}{s+2} + \frac{\frac{1}{2}s + 1}{(s+1)^2 + 1} = -\frac{1/2}{s+2} + \frac{1}{2}\cdot\frac{s+1}{(s+1)^2 + 1} + \frac{1}{2}\cdot\frac{1}{(s+1)^2 + 1}$$
   $$\boxed{x(t) = \left[-\frac{1}{2}e^{-2t} + \frac{1}{2}e^{-t}\cos(t) + \frac{1}{2}e^{-t}\sin(t)\right]u(t)}$$

---

**Q5(d)** *(Page 2 | Unit IV | ~6 Marks | Numerical)*  
> *"A system is described by the differential equation $y'' + 6y' + 8y = \frac{d}{dt}x(t) + x(t)$, $y(0) = 1$, $y'(0) = 3$, $x(t) = u(t)$. Find the transfer function and the output signal $y(t)$."*

**Model Answer:**
1. **Transfer Function (Zero Initial Conditions):**
   $$(s^2 + 6s + 8)Y(s) = (s + 1)X(s) \implies \boxed{H(s) = \frac{s + 1}{s^2 + 6s + 8} = \frac{s + 1}{(s + 2)(s + 4)}}$$
2. **Output Signal $y(t)$ via Unilateral Laplace Transform ($t = 0^-$):**
   - For $x(t) = u(t)$, $X(s) = \frac{1}{s}$ and $x(0^-) = 0 \implies \mathcal{L}_u\{x'(t) + x(t)\} = (s + 1)X(s) - x(0^-) = \frac{s+1}{s}$.
   - LHS: $[s^2 Y(s) - s(1) - 3] + 6[s Y(s) - 1] + 8 Y(s) = (s^2 + 6s + 8)Y(s) - (s + 9)$.
   - Equating LHS = RHS:
     $$(s + 2)(s + 4)Y(s) = (s + 9) + \frac{s + 1}{s} = \frac{s^2 + 10s + 1}{s}$$
     $$Y(s) = \frac{s^2 + 10s + 1}{s(s + 2)(s + 4)} = \frac{A}{s} + \frac{B}{s + 2} + \frac{C}{s + 4}$$
   - Cover-up residues:
     - $A = \left.\frac{s^2+10s+1}{(s+2)(s+4)}\right|_{s=0} = \frac{1}{8}$
     - $B = \left.\frac{s^2+10s+1}{s(s+4)}\right|_{s=-2} = \frac{4 - 20 + 1}{(-2)(2)} = \frac{-15}{-4} = \frac{15}{4}$
     - $C = \left.\frac{s^2+10s+1}{s(s+2)}\right|_{s=-4} = \frac{16 - 40 + 1}{(-4)(-2)} = -\frac{23}{8}$
3. **Final Output Signal:**
   $$\boxed{y(t) = \left[\frac{1}{8} + \frac{15}{4}e^{-2t} - \frac{23}{8}e^{-4t}\right]u(t)}$$
   *(Verify: $y(0^+) = \frac{1}{8} + \frac{30}{8} - \frac{23}{8} = 1$; $y'(0^+) = -\frac{30}{4} + \frac{92}{8} = 4 = y'(0^-) + 1$ due to $\delta(t)$ in $x'(t)$!)*

---

**Q6(a)** *(Page 2 | Unit V | ~6 Marks | Theoretical)*  
> *"Explain the ROC properties of Z-transform."*

**Model Answer:** *(List and explain all 8 ROC properties from **Section 11.3**, with z-plane sketches showing right-sided $|z| > r_{\max}$, left-sided $|z| < r_{\min}$, two-sided ring $r_1 < |z| < r_2$, and unit circle condition for BIBO stability.)*

---

**Q6(b)** *(Page 2 | Unit V | ~6 Marks | Numerical)*  
> *"Find inverse Z-transform of $X(z) = \frac{3 - \frac{5}{6}z^{-1}}{\left(1 - \frac{1}{4}z^{-1}\right)\left(1 - \frac{1}{3}z^{-1}\right)}$, $\frac{1}{4} < |z| < \frac{1}{3}$."*

**Model Answer:**
1. **Partial Fraction Expansion (in $z^{-1}$):**
   $$\frac{3 - \frac{5}{6}z^{-1}}{\left(1 - \frac{1}{4}z^{-1}\right)\left(1 - \frac{1}{3}z^{-1}\right)} = \frac{A}{1 - \frac{1}{4}z^{-1}} + \frac{B}{1 - \frac{1}{3}z^{-1}}$$
   - Set $z^{-1} = 4$: $A = \frac{3 - \frac{5}{6}(4)}{1 - \frac{4}{3}} = \frac{3 - \frac{10}{3}}{-\frac{1}{3}} = \frac{-1/3}{-1/3} = 1$.
   - Set $z^{-1} = 3$: $B = \frac{3 - \frac{5}{6}(3)}{1 - \frac{3}{4}} = \frac{3 - \frac{5}{2}}{\frac{1}{4}} = \frac{1/2}{1/4} = 2$.
   - So $X(z) = \frac{1}{1 - \frac{1}{4}z^{-1}} + \frac{2}{1 - \frac{1}{3}z^{-1}}$.
2. **Apply Annular ROC $\frac{1}{4} < |z| < \frac{1}{3}$:**
   - $|z| > \frac{1}{4}$ (exterior of $1/4$) $\implies \left(\frac{1}{4}\right)^n u[n]$.
   - $|z| < \frac{1}{3}$ (interior of $1/3$) $\implies -2\left(\frac{1}{3}\right)^n u[-n-1]$.
3. **Final Answer:** $\boxed{x[n] = \left(\frac{1}{4}\right)^n u[n] - 2\left(\frac{1}{3}\right)^n u[-n-1]}$. *(See [`u5_z_plane_roc.svg`](./diagrams/u5_z_plane_roc.svg) panel (b).)*

**(OR)**

**Q6(c)** *(Page 2 | Unit V | ~6 Marks | Numerical)*  
> *"Determine the z-transform of (i) $x(n) = n^2 u(n)$ (ii) $x(n) = (n-3)u(n-3)$ (iii) $x(n) = (n-3)u(n)$."*

**Model Answer:**
- **(i) $x[n] = n^2 u[n]$:** Start from $u[n] \leftrightarrow \frac{1}{1-z^{-1}} = \frac{z}{z-1}$ ($|z|>1$). Apply differentiation property ($n x[n] \leftrightarrow -z\frac{dX}{dz}$) **twice**:
  - $\mathcal{Z}\{n u[n]\} = -z\frac{d}{dz}\left(\frac{z}{z-1}\right) = -z\frac{(z-1)-z}{(z-1)^2} = \frac{z}{(z-1)^2}$.
  - $\mathcal{Z}\{n^2 u[n]\} = -z\frac{d}{dz}\left(\frac{z}{(z-1)^2}\right) = -z\frac{(z-1)^2 - 2z(z-1)}{(z-1)^4} = \boxed{\frac{z(z+1)}{(z-1)^3} = \frac{z^{-1}(1 + z^{-1})}{(1 - z^{-1})^3}, \quad |z| > 1}$.
- **(ii) $x[n] = (n-3)u[n-3]$:** Apply Time-Shifting property $x_0[n-3] \leftrightarrow z^{-3}X_0(z)$ to $x_0[n] = n u[n]$:
  $$\boxed{X(z) = z^{-3}\frac{z^{-1}}{(1 - z^{-1})^2} = \frac{z^{-4}}{(1 - z^{-1})^2} = \frac{1}{z^2(z - 1)^2}, \quad |z| > 1}$$
- **(iii) $x[n] = (n-3)u[n]$:** Split as $n u[n] - 3 u[n]$:
  $$\boxed{X(z) = \frac{z^{-1}}{(1 - z^{-1})^2} - \frac{3}{1 - z^{-1}} = \frac{4z^{-1} - 3}{(1 - z^{-1})^2} = \frac{z(4 - 3z)}{(z - 1)^2}, \quad |z| > 1}$$
  *(Verify at $n=0$: $X(z) = -3 - 2z^{-1} - z^{-2} + 0z^{-3} + z^{-4} + \dots$, matching $(n-3)u[n]$!)*

---

**Q6(d)** *(Page 2 | Unit V | ~6 Marks | Numerical/Diagram — EXACT REPEAT IN 2026 Q6d!)*  
> *"Obtain direct form II for the difference equation $y(n) - 5y(n-1) + 6y(n-2) = x(n) + 2x(n-1) + 50x(n-2)$."*

**Model Answer:**
1. Take Z-transform: $(1 - 5z^{-1} + 6z^{-2})Y(z) = (1 + 2z^{-1} + 50z^{-2})X(z)$.
2. Transfer function: $H(z) = \frac{Y(z)}{X(z)} = \frac{1 + 2z^{-1} + 50z^{-2}}{1 - 5z^{-1} + 6z^{-2}}$.
3. Introduce intermediate variable $W(z)$:
   $$W(z) = \frac{X(z)}{1 - 5z^{-1} + 6z^{-2}} \implies w[n] = x[n] + 5w[n-1] - 6w[n-2]$$
   $$Y(z) = (1 + 2z^{-1} + 50z^{-2})W(z) \implies y[n] = w[n] + 2w[n-1] + 50w[n-2]$$
4. Draw the **Canonical Direct Form II** block diagram with **2 shared $z^{-1}$ delay elements**, feedback multipliers **$+5$** and **$-6$**, and feedforward multipliers **$+2$** and **$+50$** as shown in [`u5_realization_direct.svg`](./diagrams/u5_realization_direct.svg) panel (b).

---

### Paper 2: `sem 2026 3-1` — Code `4986/6` (B.Tech. CSE, IT V-Sem CBCS, 70 Marks, 3 Hours)
**Source Files:** `WhatsApp Image 2026-12-19 at 8.59.25 PM (1).jpeg` (Page 1 of 2), `WhatsApp Image 2026-12-19 at 8.59.26 PM.jpeg` (Page 2 of 2)

#### PART–A (Marks: 5 × 2 = 10)

**Q1(a)** *(Page 1 | Unit I | 2 Marks | Numerical)*  
> *"Classify the following signals as energy or power signals: (i) $x(t) = e^{-2t}u(t)$ (ii) $x(t) = \sin(10t)$."*

**Model Answer:**
- **(i) $x(t) = e^{-2t}u(t)$:** $E = \int_0^{\infty} e^{-4t}dt = \left[\frac{e^{-4t}}{-4}\right]_0^{\infty} = \frac{1}{4} < \infty$, $P = 0 \implies$ **Energy Signal**.
- **(ii) $x(t) = \sin(10t)$:** Periodic ($T_0 = \frac{2\pi}{10} = \frac{\pi}{5}$). $P = \frac{1}{T_0}\int_0^{T_0}\sin^2(10t)dt = \frac{1}{2} < \infty$, $E = \infty \implies$ **Power Signal**.

---

**Q1(b)** *(Page 1 | Unit II | 2 Marks | Derivation)*  
> *"Find the Fourier transform of the signum function $x(t) = \text{sgn}(t)$."*

**Model Answer:**  
$\text{sgn}(t) = 2u(t) - 1 \implies \frac{d}{dt}\text{sgn}(t) = 2\delta(t)$. Taking FT: $j\omega\,X(j\omega) = 2 \implies \boxed{\mathcal{F}\{\text{sgn}(t)\} = \frac{2}{j\omega}}$. *(Verified via limit $\lim_{a\to 0^+}[e^{-at}u(t)-e^{at}u(-t)] \leftrightarrow \frac{2}{j\omega}$.)*

---

**Q1(c)** *(Page 1 | Unit III | 2 Marks | Numerical)*  
> *"Determine the nyquist sampling rate and nyquist interval of the signal $x[t] = 1 + \cos 2000\pi t + \sin 4000\pi t$."* *(Note: printed `x[t]` is a CT signal $x(t)$.)*

**Model Answer:**
- Frequencies present: $f_0 = 0\text{ Hz}$ (DC), $f_1 = \frac{2000\pi}{2\pi} = 1000\text{ Hz}$, $f_2 = \frac{4000\pi}{2\pi} = 2000\text{ Hz}$.
- Maximum frequency: $f_m = \max(0, 1000, 2000) = 2000\text{ Hz}$.
- **Nyquist Sampling Rate:** $f_N = 2f_m = \boxed{4000\text{ Hz (samples/sec)}}$.
- **Nyquist Interval:** $T_N = \frac{1}{f_N} = \frac{1}{4000} = \boxed{0.25\text{ ms} = 2.5 \times 10^{-4}\text{ s}}$.

---

**Q1(d)** *(Page 1 | Unit IV | 2 Marks | Numerical)*  
> *"Find the L.T. and ROC, of $x(t) = e^{2t}u(-t)$."*

**Model Answer:**
$$X(s) = \int_{-\infty}^0 e^{2t}e^{-st}\,dt = \int_{-\infty}^0 e^{-(s-2)t}\,dt = \left[\frac{e^{-(s-2)t}}{-(s-2)}\right]_{-\infty}^{0}$$
Lower limit $t \to -\infty$ converges iff $\text{Re}(-(s-2)) > 0 \iff \text{Re}(s) < 2$.
$$\boxed{X(s) = \frac{-1}{s - 2} = \frac{1}{2 - s}, \quad \text{ROC: } \text{Re}(s) < 2}$$

---

**Q1(e)** *(Page 1 | Unit IV/V | 2 Marks | Theoretical)*  
> *"Define causal system in terms of ROC."*

**Model Answer:**
- **In Laplace Transform (CT LTI):** A system is causal ($h(t)=0, t<0$) if the ROC of $H(s)$ is a **right half-plane** $\text{Re}(s) > \sigma_{\max}$ lying to the **right of the rightmost pole** (and for rational $H(s)$, $\deg(\text{num}) \le \deg(\text{den})$).
- **In Z-Transform (DT LTI):** A system is causal ($h[n]=0, n<0$) if the ROC of $H(z)$ is the **exterior of a circle** $|z| > r_{\max}$ including $z = \infty$ (and $\deg_z(\text{num}) \le \deg_z(\text{den})$).

---

#### PART–B (Marks: 5 × 12 = 60)

**Q2(a)** *(Page 1 | Unit I | ~6 Marks | Numerical/Analytical)*  
> *"Analyze the system properties (linearity, causality, stability, time-invariance) for $y(t) = t\,x(t-1) + 5$."*

**Model Answer:**
1. **Linearity:** Let $x(t) = 0 \implies y(t) = 5 \ne 0$ (violates zero-input $\to$ zero-output homogeneity!). Explicitly, $\mathcal{T}\{a_1 x_1 + a_2 x_2\} = t(a_1 x_1(t-1)+a_2 x_2(t-1)) + 5 \ne a_1 y_1 + a_2 y_2$ (offset $5$ vs $5(a_1+a_2)$) $\implies$ **NONLINEAR**.
2. **Causality:** Output at time $t$ depends only on $x(t-1)$ (past value since $t-1 < t$) $\implies$ **CAUSAL**.
3. **Stability (BIBO):** Test bounded input $x(t) = 1$ ($|x(t)| \le 1$). Then $y(t) = t + 5 \xrightarrow{t\to\infty} \infty$ (unbounded!) $\implies$ **UNSTABLE**.
4. **Time-Invariance:**
   - Response to $x(t-t_0)$: $y_1(t) = t\,x(t - t_0 - 1) + 5$.
   - Shifted output: $y(t-t_0) = (t - t_0)\,x(t - t_0 - 1) + 5$.
   - Since $y_1(t) \ne y(t - t_0)$ (explicit $t$ factor) $\implies$ **TIME-VARYING**.

---

**Q2(b)** *(Page 1 | Unit I | ~6 Marks | Numerical)*  
> *"A signal is defined as: $x(t) = 3 + 5\cos(10t) + 2\sin(20t - \pi/3)$. Express it in exponential Fourier series form."*

**Model Answer:**
- Fundamental frequency: $\gcd(10, 20) = \omega_0 = 10\text{ rad/s}$ ($T_0 = 2\pi/10 = \pi/5\text{ s}$). Harmonic $k=1$ is $10t$, harmonic $k=2$ is $20t$.
- Apply Euler's formulas $\cos\theta = \frac{e^{j\theta}+e^{-j\theta}}{2}$ and $\sin\theta = \frac{e^{j\theta}-e^{-j\theta}}{2j}$:
  - $3 = 3 e^{j0}$ $\implies C_0 = 3$.
  - $5\cos(10t) = \frac{5}{2}e^{j10t} + \frac{5}{2}e^{-j10t}$ $\implies C_1 = \frac{5}{2},\; C_{-1} = \frac{5}{2}$.
  - $2\sin(20t - \pi/3) = \frac{2}{2j}\left(e^{j(20t - \pi/3)} - e^{-j(20t - \pi/3)}\right) = -j e^{-j\pi/3} e^{j20t} + j e^{j\pi/3} e^{-j20t}$.
    Note $-j = e^{-j\pi/2} \implies C_2 = e^{-j5\pi/6} = -\frac{\sqrt{3}}{2} - j\frac{1}{2}$, $\quad C_{-2} = e^{+j5\pi/6} = -\frac{\sqrt{3}}{2} + j\frac{1}{2}$.
- **Final Exponential Fourier Series ($\omega_0 = 10$):**
  $$\boxed{x(t) = \left(-\frac{\sqrt{3}}{2} + j\frac{1}{2}\right)e^{-j20t} + \frac{5}{2}e^{-j10t} + 3 + \frac{5}{2}e^{j10t} + \left(-\frac{\sqrt{3}}{2} - j\frac{1}{2}\right)e^{j20t}}$$

**(OR)**

**Q2(c)** *(Page 1 | Unit I | ~6 Marks | Numerical)*  
> *"Find its trigonometric Fourier series coefficients of a periodic signal $x(t)$ of period $T = 4T$ [sic: typo in paper for $T = 4$] is given by: $x(t) = \begin{cases} 2t, & 0 < t < 2 \\ 8 - 2t, & 2 < t < 4 \end{cases}$."*

**Model Answer:** *(See [`u1_fourier_series_waves.svg`](./diagrams/u1_fourier_series_waves.svg) panel (b); period $T_0 = 4 \implies \omega_0 = \frac{2\pi}{4} = \frac{\pi}{2}\text{ rad/s}$.)*
1. **Notice Symmetry:** Shifting $x(t)$ or extending to $(-2, 0)$ gives $x(-t) = x(t)$ (**Even function**!), because on $(-2, 0)$, $x(t) = x(t+4) = 8 - 2(t+4) = -2t = 2|t|$! Therefore **$\mathbf{b_n = 0}$ for all $n \ge 1$**.
2. **DC Coefficient $a_0$:** Area of triangle (base $4$, height $4$) is $\frac{1}{2}(4)(4) = 8$:
   $$a_0 = \frac{1}{4}\left[\int_0^2 2t\,dt + \int_2^4 (8-2t)\,dt\right] = \frac{8}{4} = \mathbf{2}$$
3. **Cosine Coefficients $a_n$ (using even symmetry $\frac{4}{T_0}\int_0^{T_0/2}$):**
   $$a_n = \frac{4}{4}\int_0^2 2t\cos\!\left(\frac{n\pi t}{2}\right)dt = 2\left[t\frac{\sin(n\pi t/2)}{n\pi/2} + \frac{\cos(n\pi t/2)}{(n\pi/2)^2}\right]_0^2 = \frac{8}{n^2\pi^2}[\cos(n\pi) - 1] = \frac{8}{n^2\pi^2}[(-1)^n - 1]$$
   - For even $n$: $a_n = 0$.
   - For odd $n$: $a_n = \mathbf{-\frac{16}{n^2\pi^2}}$.
4. **Final Series:** $\boxed{x(t) = 2 - \frac{16}{\pi^2}\sum_{\substack{n=1\\ n\text{ odd}}}^{\infty} \frac{1}{n^2}\cos\!\left(\frac{n\pi t}{2}\right)}$.

---

**Q2(d)** *(Page 1 | Unit I | ~6 Marks | Numerical)*  
> *"Determine whether the following systems are linear or not: i) $y(n) = 2x(n) + \frac{1}{x[n-1]}$  ii) $\frac{dy(t)}{dt} - 3t y(t) = t^2 x(t)$  iii) $y(t) = \frac{d}{dt}[x(t)] + 3$."*

**Model Answer:**
- **i) $y[n] = 2x[n] + \frac{1}{x[n-1]}$:** Let $x[n] \to c\,x[n]$ ($c=2$): output is $2(2x[n]) + \frac{1}{2x[n-1]} \ne 2y[n]$ (violates homogeneity due to reciprocal $\frac{1}{x[n-1]}$) $\implies$ **NONLINEAR**.
- **ii) $\frac{dy(t)}{dt} - 3t\,y(t) = t^2 x(t)$:** Let $y_1(t), y_2(t)$ be solutions for $x_1(t), x_2(t)$ (assuming zero initial state). Multiplying by $a_1, a_2$ and adding:
  $$\frac{d}{dt}(a_1 y_1 + a_2 y_2) - 3t(a_1 y_1 + a_2 y_2) = t^2(a_1 x_1 + a_2 x_2)$$
  Superposition holds identically (coefficients $-3t, t^2$ depend only on $t$, not $x$ or $y$) $\implies$ **LINEAR** *(though time-varying)*.
- **iii) $y(t) = \frac{d}{dt}[x(t)] + 3$:** For $x(t) = 0$, $y(t) = 3 \ne 0$ (additive constant $+3$ violates homogeneity/additivity) $\implies$ **NONLINEAR**.

---

**Q3(a)** *(Page 1 | Unit II | ~6 Marks | Numerical)*  
> *"Using properties, compute FT of $x(t) = e^{-2t}u(t)\cos(4t)$."*

**Model Answer:**
1. Base pair: $g(t) = e^{-2t}u(t) \longleftrightarrow G(j\omega) = \frac{1}{2 + j\omega}$.
2. Apply **Frequency Shifting / Modulation Property** ($g(t)\cos(\omega_0 t) \leftrightarrow \frac{1}{2}[G(j(\omega-\omega_0)) + G(j(\omega+\omega_0))]$) with $\omega_0 = 4$:
   $$X(j\omega) = \frac{1}{2}\left[\frac{1}{2 + j(\omega - 4)} + \frac{1}{2 + j(\omega + 4)}\right] = \frac{1}{2}\cdot\frac{(2 + j\omega + j4) + (2 + j\omega - j4)}{(2 + j\omega)^2 + 16}$$
   $$\boxed{X(j\omega) = \frac{2 + j\omega}{(2 + j\omega)^2 + 16} = \frac{2 + j\omega}{(20 - \omega^2) + j4\omega}}$$

---

**Q3(b)** *(Page 1 | Unit II | ~6 Marks | Numerical)*  
> *"A signal has Fourier transform $X(\omega) = \frac{1}{4+\omega^2}$. Find the energy spectral density and signal energy."*

**Model Answer:**
1. **Energy Spectral Density (ESD):**
   $$\Psi_x(\omega) = |X(j\omega)|^2 = \boxed{\frac{1}{(4 + \omega^2)^2}}$$
2. **Signal Energy (via Parseval's Theorem):**
   $$E = \frac{1}{2\pi}\int_{-\infty}^{\infty} \frac{d\omega}{(4 + \omega^2)^2}$$
   Substitute $\omega = 2\tan\theta \implies d\omega = 2\sec^2\theta\,d\theta$, $4 + \omega^2 = 4\sec^2\theta$, limits $\theta \in (-\pi/2, \pi/2)$:
   $$E = \frac{1}{2\pi}\int_{-\pi/2}^{\pi/2} \frac{2\sec^2\theta}{16\sec^4\theta}\,d\theta = \frac{1}{16\pi}\int_{-\pi/2}^{\pi/2}\cos^2\theta\,d\theta = \frac{1}{16\pi}\left(\frac{\pi}{2}\right) = \boxed{\frac{1}{32}\text{ Joules}}$$
   *(Independent verification: $x(t) = \frac{1}{4}e^{-2|t|} \implies E = \int_{-\infty}^\infty \frac{1}{16}e^{-4|t|}dt = \frac{2}{16}\cdot\frac{1}{4} = \frac{1}{32}$.)*

**(OR)**

**Q3(c)** *(Page 1 | Unit II | ~6 Marks | Derivation)*  
> *"State and prove the following properties of Fourier transform. (i) Differentiation in time (ii) Frequency shifting property."*

**Model Answer:** *(Proven step by step in **Section 8.4**.)*

---

**Q3(d)** *(Page 1 | Unit II | ~6 Marks | Derivation + Graph)*  
> *"Derive the Fourier transform of a rectangular pulse of width `τ`, amplitude `A` and centered at origin and sketch its magnitude spectrum."*

**Model Answer:**
- $x(t) = A$ for $|t| \le \tau/2$, $0$ elsewhere.
- $X(j\omega) = \int_{-\tau/2}^{\tau/2} A e^{-j\omega t}dt = \frac{A}{-j\omega}(e^{-j\omega\tau/2}-e^{j\omega\tau/2}) = \boxed{A\tau\,\frac{\sin(\omega\tau/2)}{\omega\tau/2}}$.
- Magnitude spectrum $|X(j\omega)| = A\tau\left|\frac{\sin(\omega\tau/2)}{\omega\tau/2}\right|$: peak $A\tau$ at $\omega=0$, first zero-crossings at $\omega = \pm \frac{2\pi}{\tau}$, $\pm \frac{4\pi}{\tau}$, etc. *(Sketch per [`u2_ft_rect_spectrum.svg`](./diagrams/u2_ft_rect_spectrum.svg) panel (c).)*

---

**Q4(a)** *(Page 2 | Unit III | ~6 Marks | Numerical/Graphical)*  
> *"Using graphical convolution, compute $x(t) = u(t)$ convolved with $h(t) = e^{-t}u(t)$."*

**Model Answer:** *(Special case $a = 1$ of `2025 Q4(b)` — show folding $h(-\tau)$, shifting $h(t-\tau)$, $t<0$ zero overlap, $t \ge 0$ integral $\int_0^t e^{-(t-\tau)}d\tau = 1 - e^{-t}$ as in [`u3_graphical_conv_stages.svg`](./diagrams/u3_graphical_conv_stages.svg).)*  
$$\boxed{y(t) = (1 - e^{-t})u(t)}$$

---

**Q4(b)** *(Page 2 | Unit III | ~6 Marks | Numerical)*  
> *"Perform convolution between two discrete-time sequences $x[n] = \{1, 2, 1\}$, $h[n] = \{1, -1, 1\}$."*

**Model Answer:** *(Both causal starting at $n=0$; length $= 3 + 3 - 1 = 5$.)*
- Using anti-diagonal table ($x[k]$ rows $\times$ $h[m]$ cols):
  - $n=0$: $1(1) = 1$
  - $n=1$: $1(-1) + 2(1) = 1$
  - $n=2$: $1(1) + 2(-1) + 1(1) = 0$
  - $n=3$: $2(1) + 1(-1) = 1$
  - $n=4$: $1(1) = 1$
- **Final Answer:** $\boxed{y[n] = \{1, 1, 0, 1, 1\}}$ *(See stem plot [`u3_dt_conv_ola_ols.svg`](./diagrams/u3_dt_conv_ola_ols.svg) panel (a).)*

**(OR)**

**Q4(c)** *(Page 2 | Unit III | ~6 Marks | Numerical — EXACT REPEAT OF 2025 Q4a!)*  
> *"Find the convolution of the following two causal sequences using overlap add method. $h(n) = \{1, -1\}$, $x(n) = \{1, 2, 3, 4, 4, 3, 2, 1\}$."*

**Model Answer:** *(Solved identically in `2025 Q4(a)` above: $\boxed{y[n] = \{1, 1, 1, 1, 0, -1, -1, -1, -1\}}$.)*

---

**Q4(d)** *(Page 2 | Unit III/IV | ~6 Marks | Numerical)*  
> *"A system produces an output of $y(t) = e^{-t}u(t)$ for an input of $x(t) = e^{-2t}u(t)$. Determine the impulse and frequency response of the system."*

**Model Answer:**
1. Take Laplace (or Fourier) transform: $X(s) = \frac{1}{s + 2}$ ($\text{Re}(s)>-2$), $\;Y(s) = \frac{1}{s + 1}$ ($\text{Re}(s)>-1$).
2. **Transfer Function:**
   $$H(s) = \frac{Y(s)}{X(s)} = \frac{s + 2}{s + 1} = 1 + \frac{1}{s + 1} \quad (\text{ROC: } \text{Re}(s) > -1)$$
3. **Impulse Response:** $\boxed{h(t) = \delta(t) + e^{-t}u(t)}$.
4. **Frequency Response (since $j\omega$-axis $\in$ ROC):** Set $s = j\omega$:
   $$\boxed{H(j\omega) = \frac{j\omega + 2}{j\omega + 1} = 1 + \frac{1}{1 + j\omega}}$$

---

**Q5(a)** *(Page 2 | Unit IV | ~6 Marks | Numerical)*  
> *"Solve the differential equation using Laplace $y'' + 5y' + 6y = 4e^{-2t}$, $y(0) = 2$, $y'(0) = 0$."*

**Model Answer:**
1. Take unilateral LT (with $4e^{-2t}u(t) \leftrightarrow \frac{4}{s+2}$):
   $$[s^2 Y(s) - 2s - 0] + 5[s Y(s) - 2] + 6 Y(s) = \frac{4}{s + 2}$$
   $$(s^2 + 5s + 6)Y(s) = (2s + 10) + \frac{4}{s + 2} \implies Y(s) = \frac{2s + 10}{(s+2)(s+3)} + \frac{4}{(s+2)^2(s+3)}$$
2. Partial Fractions:
   - $\frac{2s+10}{(s+2)(s+3)} = \frac{6}{s+2} - \frac{4}{s+3}$.
   - $\frac{4}{(s+2)^2(s+3)} = \frac{A}{s+2} + \frac{B}{(s+2)^2} + \frac{C}{s+3}$: $B = \frac{4}{1} = 4$, $C = \frac{4}{(-1)^2} = 4$, at $s=0$: $\frac{1}{3} = \frac{A}{2} + 1 + \frac{4}{3} \implies A = -4$.
   - Combine: notice $-\frac{4}{s+3} + \frac{4}{s+3} = 0$!
     $$Y(s) = \frac{6 - 4}{s + 2} + \frac{4}{(s + 2)^2} = \frac{2}{s + 2} + \frac{4}{(s + 2)^2}$$
3. **Final Answer:** $\boxed{y(t) = (2 + 4t)e^{-2t}u(t)}$. *(Check: $y(0)=2$, $y'(0)=4-4=0$, $y''+5y'+6y = 4e^{-2t}$!)*

---

**Q5(b)** *(Page 2 | Unit IV | ~6 Marks | Derivation)*  
> *"Show that convolution in time corresponds to multiplication in Laplace domain."*

**Model Answer:** *(Full integral interchange proof given in **Section 10.3**.)*

**(OR)**

**Q5(c)** *(Page 2 | Unit IV | ~6 Marks | Numerical)*  
> *"Compute impulse response using inverse Laplace for system $H(s) = \frac{s + 4}{s^2 + 3s + 2}$."*

**Model Answer:** *(Assuming causal system, ROC $\text{Re}(s) > -1$.)*
- Factor: $s^2 + 3s + 2 = (s + 1)(s + 2)$.
- PFE: $\frac{s+4}{(s+1)(s+2)} = \frac{A}{s+1} + \frac{B}{s+2} \implies A = \frac{3}{1} = 3$, $\;B = \frac{2}{-1} = -2$.
- **Impulse Response:** $\boxed{h(t) = \left(3e^{-t} - 2e^{-2t}\right)u(t)}$.

---

**Q5(d)** *(Page 2 | Unit IV | ~6 Marks | Theoretical)*  
> *"Write the properties of ROC of Laplace transforms."*

**Model Answer:** *(All 8 properties from **Section 10.2**, accompanied by s-plane ROC sketch [`u4_s_plane_roc.svg`](./diagrams/u4_s_plane_roc.svg).)*

---

**Q6(a)** *(Page 2 | Unit V | ~6 Marks | Derivation)*  
> *"State and prove differentiation property of Z-transforms."*

**Model Answer:** *(Statement $n x[n] \leftrightarrow -z\frac{dX(z)}{dz}$ with unchanged ROC and derivative proof from **Section 11.2**.)*

---

**Q6(b)** *(Page 2 | Unit V | ~6 Marks | Numerical)*  
> *"Find the inverse z-transform of $X(Z)$ Using the contour integral method or residue method. $X(z) = \frac{1}{1 - 1.5z^{-1} + 0.5z^{-2}}, \; |z| > 1$."*

**Model Answer:**
1. Rewrite in positive powers of $z$:
   $$X(z) = \frac{z^2}{z^2 - 1.5z + 0.5} = \frac{z^2}{(z - 1)(z - 0.5)}$$
   Simple poles at $z = 1$ and $z = 0.5$. Contour $C$ in $|z| > 1$ encloses **both** poles.
2. Contour integral formula:
   $$x[n] = \frac{1}{2\pi j}\oint_C X(z)z^{n-1}\,dz = \sum \text{Res}\!\left[\frac{z^{n+1}}{(z - 1)(z - 0.5)}\right]$$
   - For $n \ge 0$ (no pole at $z=0$):
     - $\text{Res}(z = 1) = \left.\frac{z^{n+1}}{z - 0.5}\right|_{z=1} = \frac{1}{0.5} = 2$.
     - $\text{Res}(z = 0.5) = \left.\frac{z^{n+1}}{z - 1}\right|_{z=0.5} = \frac{(0.5)^{n+1}}{-0.5} = -(0.5)^n$.
   - For $n < 0$, since $|z| > 1$ corresponds to a **causal** right-sided sequence, $x[n] = 0$ (verified: sum of residues including $z=0$ cancels to $0$!).
3. **Final Answer:** $\boxed{x[n] = \left[2 - (0.5)^n\right]u[n]}$.

**(OR)**

**Q6(c)** *(Page 2 | Unit V | ~6 Marks | Numerical)*  
> *"Using long division method find the inverse Z-transform of the following $X(Z) = \frac{Z}{2Z^2 - 3Z + 1}$ for $|Z| < \frac{1}{2}$ and $|Z| > 1$."*

**Model Answer:**
1. **Case 1: $|z| > 1$ (Right-sided $\implies$ arrange in descending powers of $z$):**
   Divide $z$ by $(2z^2 - 3z + 1)$:
   - $z / (2z^2) = 0.5 z^{-1}$; remainder: $z - (z - 1.5 + 0.5z^{-1}) = 1.5 - 0.5z^{-1}$.
   - $1.5 / (2z^2) = 0.75 z^{-2}$; remainder: $(1.5 - 0.5z^{-1}) - (1.5 - 2.25z^{-1} + 0.75z^{-2}) = 1.75z^{-1} - 0.75z^{-2}$.
   - $1.75z^{-1} / (2z^2) = 0.875 z^{-3}$; etc.
   $$X(z) = 0.5z^{-1} + 0.75z^{-2} + 0.875z^{-3} + \dots \implies \boxed{x[n] = \{0, 0.5, 0.75, 0.875, \dots\} = \left[1 - \left(\tfrac{1}{2}\right)^n\right]u[n]}$$
2. **Case 2: $|z| < \frac{1}{2}$ (Left-sided $\implies$ arrange in ascending powers of $z$):**
   Divide $z$ by $(1 - 3z + 2z^2)$:
   - $z / 1 = z$; remainder: $z - (z - 3z^2 + 2z^3) = 3z^2 - 2z^3$.
   - $3z^2 / 1 = 3z^2$; remainder: $(3z^2 - 2z^3) - (3z^2 - 9z^3 + 6z^4) = 7z^3 - 6z^4$.
   - $7z^3 / 1 = 7z^3$; etc.
   $$X(z) = z + 3z^2 + 7z^3 + \dots \implies \boxed{x[-1]=1,\; x[-2]=3,\; x[-3]=7,\;\dots \quad \text{i.e., } x[n] = \left[\left(\tfrac{1}{2}\right)^n - 1\right]u[-n-1]}$$

---

**Q6(d)** *(Page 2 | Unit V | ~6 Marks | Numerical/Diagram — EXACT REPEAT OF 2025 Q6d!)*  
> *"Obtain direct form II for the difference equation $y(n)-5y(n-1)+6y(n-2) = x(n)+2x(n-1)+50x(n-2)$."*

**Model Answer:** *(Solved identically in `2025 Q6(d)` above; diagram in [`u5_realization_direct.svg`](./diagrams/u5_realization_direct.svg) panel (b).)*

---

## 16. Internal / Custom Sessional Paper Analysis & Complete Answers

### Paper 3: Kakatiya University College of Engineering & Technology — II-Sessional Examination (`30-11-2026`)
**Source File:** `WhatsApp Image 2026-12-19 at 8.59.27 PM.jpeg` (Page 1 of 1)  
**Details:** B.Tech. (III – Year V - Sem) CSE | Principles of Signals and Systems | Date: `30-11-2026` | Time: `02:00 AM to 3:30 PM` *(printed typo for 02:00 PM to 3:30 PM)* | Max Marks: `25` | Paper Set By: **Mr. K. Saitharun**

**Strategic Faculty Insights:** Since Mr. K. Saitharun set this internal paper specifically for your **CSE V-Sem** batch, pay special attention to topics he emphasized that were lighter in the 2025/2026 external papers: **DTFT of $a^n u(n)$**, **$\text{sinc}(3t)$ FT**, **time-scaling + shifting $x(-3t-4)$**, **Z-transform of $n u(n-2)$ and $3^{-n}u(-n+2)$**, and **complex-pole stable inverse LT**.

#### PART–A (7 Marks — Answer all Questions)

- **1.1** *"Find the DTFT of the signal $x(n) = a^n u(n)$"* `[1M]`  
  $$X(e^{j\omega}) = \sum_{n=0}^{\infty} a^n e^{-j\omega n} = \sum_{n=0}^{\infty} (a e^{-j\omega})^n = \boxed{\frac{1}{1 - a e^{-j\omega}}, \quad \text{converges iff } |a| < 1}$$

- **1.2** *"Explain about aliasing effect, how it can be overcome?"* `[1M]`  
  **Aliasing** is spectral overlap causing high frequencies ($f > f_s/2$) to fold into lower baseband frequencies when under-sampled ($f_s < 2f_m$). **Overcome by:** (1) sampling at $f_s > 2f_m$, and (2) using an **anti-aliasing LPF** ($f_c \le f_s/2$) prior to sampling.

- **1.3** *"Find the Laplace transform of the signal $x(t) = t \sin(5t) u(t)$?"* `[2M]`  
  Use $\sin(5t)u(t) \leftrightarrow \frac{5}{s^2 + 25}$ ($\text{Re}(s)>0$) and $t f(t) \leftrightarrow -\frac{dF(s)}{ds}$:
  $$X(s) = -\frac{d}{ds}\left(\frac{5}{s^2 + 25}\right) = -5\cdot \frac{-2s}{(s^2 + 25)^2} = \boxed{\frac{10s}{(s^2 + 25)^2}, \quad \text{ROC: } \text{Re}(s) > 0}$$

- **1.4** *"Write the properties of ROC wrt Laplace transform?"* `[1M]`  
  (1) Vertical strips parallel to $j\omega$-axis; (2) Contains no poles; (3) Connected; (4) Right-sided $\implies \text{Re}(s)>\sigma_{\max}$; Left-sided $\implies \text{Re}(s)<\sigma_{\min}$; Two-sided $\implies \sigma_1<\text{Re}(s)<\sigma_2$; (5) BIBO stable iff $j\omega$-axis $\in$ ROC.

- **1.5** *"Find the Z-transform of the signal $x(n) = n u(n-2)$"* `[1M]`  
  Rewrite $n = (n - 2) + 2$, so $x[n] = (n-2)u[n-2] + 2u[n-2]$:
  $$X(z) = z^{-2}\frac{z^{-1}}{(1 - z^{-1})^2} + \frac{2 z^{-2}}{1 - z^{-1}} = \boxed{\frac{z^{-2}(2 - z^{-1})}{(1 - z^{-1})^2} = \frac{2z - 1}{z(z - 1)^2}, \quad |z| > 1}$$
  *(Verify: $\frac{z^{-2}(2-z^{-1})}{1-2z^{-1}+z^{-2}} = 2z^{-2} + 3z^{-3} + 4z^{-4} + \dots$, matching $n=2,3,4$!)*

- **1.6** *"Find the Nyquist rate of the signals $x(t) = 4\cos(300\pi t) + 5\sin(500\pi t)$"* `[1M]`  
  $f_1 = \frac{300\pi}{2\pi} = 150\text{ Hz}$, $f_2 = \frac{500\pi}{2\pi} = 250\text{ Hz} \implies f_m = 250\text{ Hz} \implies \boxed{f_N = 2f_m = 500\text{ Hz}}$.

#### PART–B (2 × 9 = 18 Marks — Answer any Two Questions)

- **2.1** *"Find the Fourier Transform of the following signals: i) $x(t) = \text{sgn}(t)$  ii) $x(t) = \text{sinc}(3t)$  iii) For a signal $X(\omega) = FT(x(t))$, then find the $FT(x(-3t - 4))$?"* `[5M]`
  - **i)** $\mathcal{F}\{\text{sgn}(t)\} = \boxed{\frac{2}{j\omega}}$ (derived via $\frac{d}{dt}\text{sgn}(t)=2\delta(t)$).
  - **ii)** Under normalized engineering convention $\text{sinc}(u) = \frac{\sin(\pi u)}{\pi u}$ (where $\text{rect}(t) \leftrightarrow \text{sinc}(\omega/2\pi) \implies \text{sinc}(t) \leftrightarrow \text{rect}(\omega/2\pi)$):
    By time scaling $a=3$: $\mathcal{F}\{\text{sinc}(3t)\} = \boxed{\frac{1}{3}\,\text{rect}\!\left(\frac{\omega}{6\pi}\right)} = \begin{cases}1/3, & |\omega| < 3\pi\\ 0, & |\omega| > 3\pi\end{cases}$.
    *(Note: If your lecturer uses unnormalized $\text{sinc}(u)=\frac{\sin u}{u}$, then $\text{sinc}(3t) \leftrightarrow \frac{\pi}{3}\,\text{rect}(\omega/6)$, i.e., $\pi/3$ for $|\omega|<3$. State the convention clearly!)*
  - **iii)** Write $x(-3t - 4) = x\!\left(-3\left(t + \frac{4}{3}\right)\right)$, or apply **Shift first** ($g(t) = x(t-4) \leftrightarrow e^{-j4\omega}X(\omega)$) then **Scale/Reverse** ($t \to -3t$, $a = -3$):
    $$\mathcal{F}\{x(-3t - 4)\} = \frac{1}{|-3|} G\!\left(\frac{\omega}{-3}\right) = \frac{1}{3} e^{-j4(-\omega/3)} X\!\left(-\frac{\omega}{3}\right) = \boxed{\frac{1}{3}\,e^{j\frac{4}{3}\omega}\,X\!\left(-\frac{\omega}{3}\right)}$$

- **2.2** *"State and prove Time convolution and Time differentiation properties of Fourier Transform"* `[4M]`  
  *(Complete proofs given in **Section 8.4**.)*

- **3.1** *"State and prove sampling theorem for bandlimited signals?"* `[5M]`  
  *(Complete proof and spectrum sketches given in **Section 9.2** and [`u3_sampling_aliasing_recon.svg`](./diagrams/u3_sampling_aliasing_recon.svg).)*

- **3.2** *"Find the Z-Transform of the signal $x_1(n) = 3^{-n}u(-n + 2)$"* `[4M]`  
  - $u(-n+2) = 1$ for $-n+2 \ge 0 \iff n \le 2$.
  - $X_1(z) = \sum_{n=-\infty}^{2} 3^{-n}z^{-n} = \sum_{n=-\infty}^{2} (3z)^{-n}$.
  - Let $m = 2 - n \implies n = 2 - m$, as $n$ goes $2 \to -\infty$, $m$ goes $0 \to \infty$:
    $$X_1(z) = \sum_{m=0}^{\infty} (3z)^{m-2} = (3z)^{-2} \sum_{m=0}^{\infty} (3z)^m = \boxed{\frac{z^{-2}}{9(1 - 3z)} = \frac{1}{9z^2(1 - 3z)}, \quad \text{ROC: } 0 < |z| < \frac{1}{3}}$$
    *(Note: $z=0$ is excluded because $n=1, 2$ give $z^{-1}, z^{-2}$ terms!)*

- **4.1** *"Find the inverse Laplace Transform of the signal for stable configuration $X(s) = \frac{s+3}{s^2+s+2}$"* `[5M]`  
  - Roots of $s^2 + s + 2 = 0$: $s = \frac{-1 \pm j\sqrt{7}}{2}$ (both poles in LHP at $\text{Re}(s) = -\frac{1}{2}$!).
  - For **stable configuration**, ROC must include $j\omega$-axis $\implies$ ROC is **$\text{Re}(s) > -\frac{1}{2}$** (right-sided / causal!).
  - Complete the square: $s^2 + s + 2 = \left(s + \frac{1}{2}\right)^2 + \left(\frac{\sqrt{7}}{2}\right)^2$.
  - Rewrite numerator: $s + 3 = \left(s + \frac{1}{2}\right) + \frac{5}{2} = \left(s + \frac{1}{2}\right) + \frac{5}{\sqrt{7}}\left(\frac{\sqrt{7}}{2}\right)$.
  - Invert term by term:
    $$\boxed{x(t) = e^{-t/2}\left[\cos\!\left(\frac{\sqrt{7}}{2}t\right) + \frac{5}{\sqrt{7}}\sin\!\left(\frac{\sqrt{7}}{2}t\right)\right]u(t)}$$

- **4.2** *"The input-output of a differential equation is $\frac{d^2}{dt^2}y(t) + 4\frac{d}{dt}y(t) + y(t) = x(t)$. Find the Transfer function and impulse response of the system?"* `[4M]`  
  - Assuming zero initial conditions: $(s^2 + 4s + 1)Y(s) = X(s) \implies \boxed{H(s) = \frac{1}{s^2 + 4s + 1}}$.
  - Complete the square: $s^2 + 4s + 1 = (s + 2)^2 - (\sqrt{3})^2$ (real poles at $s = -2 \pm \sqrt{3}$, both $< 0$ since $\sqrt{3}\approx 1.732 < 2$).
  - Invert (using $\frac{a}{(s+\alpha)^2 - a^2} \leftrightarrow e^{-\alpha t}\sinh(at)u(t)$ or PFE):
    $$\boxed{h(t) = \frac{1}{\sqrt{3}}e^{-2t}\sinh(\sqrt{3}\,t)\,u(t) = \frac{1}{2\sqrt{3}}\left(e^{(-2+\sqrt{3})t} - e^{(-2-\sqrt{3})t}\right)u(t)}$$

---

## 17. Important Comparison Tables

### 1. Continuous-Time vs. Discrete-Time Signals
| Parameter | Continuous-Time (CT) | Discrete-Time (DT) |
|---|---|---|
| **Notation** | $x(t)$ | $x[n]$ (or $x(n)$) |
| **Independent Variable** | Continuous real time $t \in (-\infty, \infty)$ | Integer sample index $n \in \mathbb{Z}$ |
| **Energy Formula** | $E = \int_{-\infty}^{\infty}|x(t)|^2 dt$ | $E = \sum_{n=-\infty}^{\infty}|x[n]|^2$ |
| **Power Formula** | $P = \lim_{T\to\infty}\frac{1}{2T}\int_{-T}^{T}|x(t)|^2 dt$ | $P = \lim_{N\to\infty}\frac{1}{2N+1}\sum_{n=-N}^{N}|x[n]|^2$ |
| **Periodicity of Sinusoid** | Always periodic ($T_0 = 2\pi/\omega_0$) | Periodic iff $\Omega_0/(2\pi) \in \mathbb{Q}$ |

### 2. Analog vs. Digital Signals
| Feature | Analog Signal | Digital Signal |
|---|---|---|
| **Time Axis** | Continuous | Discrete |
| **Amplitude Axis** | Continuous (uncountably infinite levels) | Quantized (finite discrete levels) |
| **Example** | Microphone voltage $v(t)$ | 16-bit WAV audio sample `int16_t` |

### 3. Periodic vs. Aperiodic Signals
| Feature | Periodic | Aperiodic |
|---|---|---|
| **Condition** | $x(t + T_0) = x(t)$ for some $T_0 > 0$ | No $T_0 > 0$ satisfies $x(t+T_0)=x(t)$ |
| **Signal Class** | Power signal ($0 < P < \infty, E = \infty$) | Often Energy signal ($E < \infty$) or neither |
| **Frequency Domain** | Discrete line spectrum (Fourier Series / Impulse Train) | Continuous spectrum (Fourier Transform) |

### 4. Even vs. Odd Signals
| Feature | Even Signal | Odd Signal |
|---|---|---|
| **Condition** | $x(-t) = x(t)$, $x[-n] = x[n]$ | $x(-t) = -x(t)$, $x[-n] = -x[n]$ |
| **Value at Origin** | Arbitrary | Always $x(0) = 0$ |
| **Integral $\int_{-a}^{a}$** | $2\int_0^a x(t)\,dt$ | $0$ |
| **Fourier Series** | Only $a_0$ and cosine terms $a_n$ | Only sine terms $b_n$ ($a_0 = a_n = 0$) |

### 5. Energy vs. Power Signals
| Feature | Energy Signal | Power Signal |
|---|---|---|
| **Total Energy ($E$)** | $0 < E < \infty$ (Finite) | $E = \infty$ |
| **Average Power ($P$)** | $P = 0$ | $0 < P < \infty$ (Finite) |
| **Examples** | $e^{-2t}u(t)$, $(-0.5)^n u[n]$, $\text{rect}(t)$ | $\sin(10t)$, $u(t)$, $2e^{j3n}$ |

### 6. Deterministic vs. Random Signals
| Feature | Deterministic | Random (Stochastic) |
|---|---|---|
| **Predictability** | Completely known by equation/rule | Uncertain; cannot be predicted exactly |
| **Description** | Explicit function $x(t)$ | Statistical (PDF, mean, autocorrelation, PSD) |

### 7. Linear vs. Nonlinear Systems
| Feature | Linear System | Nonlinear System |
|---|---|---|
| **Superposition** | $\mathcal{T}\{a_1 x_1 + a_2 x_2\} = a_1 y_1 + a_2 y_2$ | Fails additivity and/or homogeneity |
| **Zero-Input Check** | $x(t)=0 \implies y(t)=0$ (zero-state) | Often $x=0 \implies y = C \ne 0$ |
| **Exam Examples** | $y'(t)-3ty(t)=t^2 x(t)$ | $tx(t-1)+5$, $\frac{dx}{dt}+3$, $2x[n]+\frac{1}{x[n-1]}$ |

### 8. Time-Invariant vs. Time-Varying Systems
| Feature | Time-Invariant (TI) | Time-Varying (TV) |
|---|---|---|
| **Condition** | $\mathcal{T}\{x(t-t_0)\} = y(t - t_0)$ | $\mathcal{T}\{x(t-t_0)\} \ne y(t - t_0)$ |
| **Coefficients / Time** | Constant coefficients; pure shifts | Explicit $t$ multiplier or time scaling $x(2t)$ |

### 9. Causal vs. Non-Causal Systems
| Feature | Causal | Non-Causal |
|---|---|---|
| **Dependence** | Present & past inputs ($t \le t_0$) only | Uses future inputs ($t > t_0$) |
| **Impulse Response (LTI)** | $h(t) = 0$ for $t < 0$ ($h[n]=0, n<0$) | $h(t) \ne 0$ for some $t < 0$ |
| **Real-Time Realizability** | Physically realizable in real time | Non-realizable in real time (offline only) |

### 10. Memoryless vs. Dynamic Systems
| Feature | Memoryless (Static) | Dynamic (With Memory) |
|---|---|---|
| **Dependence** | $y(t_0)$ depends ONLY on $x(t_0)$ | Depends on past/future values, derivatives, integrals |
| **Example** | $y(t) = 5x(t)$ | $y(t) = x(t) + x(t-3) + \int_0^t x(\tau)d\tau$ |

### 11. Stable vs. Unstable Systems (BIBO)
| Feature | BIBO Stable | Unstable |
|---|---|---|
| **Input/Output** | Bounded input $\implies$ Bounded output | Bounded input produces unbounded output |
| **LTI Impulse Condition** | $\int |h(t)|dt < \infty$ ($\sum |h[n]| < \infty$) | Integral/sum diverges |
| **ROC Condition** | $j\omega$-axis $\in$ ROC ($s$); $|z|=1 \in$ ROC ($z$) | $j\omega$-axis / unit circle not in ROC |

### 12. Fourier Series vs. Fourier Transform
| Feature | Fourier Series (FS) | Fourier Transform (FT) |
|---|---|---|
| **Applicable Signals** | Periodic signals | Aperiodic signals (extended to periodic via $\delta$) |
| **Spectrum Type** | Discrete line spectrum ($k\omega_0$) | Continuous spectrum ($\omega$) |
| **Coefficients** | $C_k = \frac{1}{T_0}\int_{T_0} x(t)e^{-jk\omega_0 t}dt$ | $X(j\omega) = \int_{-\infty}^{\infty}x(t)e^{-j\omega t}dt$ |

### 13. Fourier Transform vs. Laplace Transform
| Feature | Fourier Transform | Laplace Transform |
|---|---|---|
| **Variable** | Purely imaginary $j\omega$ | Complex $s = \sigma + j\omega$ |
| **Unstable / Growing Signals** | Cannot handle ($e^{2t}u(t)$ diverges) | Handles easily with suitable ROC ($\text{Re}(s)>2$) |
| **Initial Conditions** | Does not naturally incorporate ICs | Unilateral LT directly solves ODEs with $y(0^-), y'(0^-)$ |

### 14. CTFT vs. DTFT
| Feature | CTFT $X(j\omega)$ | DTFT $X(e^{j\omega})$ |
|---|---|---|
| **Input Signal** | Continuous-time $x(t)$ | Discrete-time $x[n]$ |
| **Frequency Domain** | Aperiodic, $\omega \in (-\infty, \infty)$ (rad/s) | **$2\pi$-Periodic**, $\omega \in [-\pi, \pi]$ (rad/sample) |
| **Inverse Formula** | $\frac{1}{2\pi}\int_{-\infty}^{\infty}X(j\omega)e^{j\omega t}d\omega$ | $\frac{1}{2\pi}\int_{-\pi}^{\pi}X(e^{j\omega})e^{j\omega n}d\omega$ |

### 15. Continuous-Time Convolution vs. Discrete-Time Convolution
| Feature | Continuous-Time | Discrete-Time |
|---|---|---|
| **Equation** | $y(t) = \int_{-\infty}^{\infty}x(\tau)h(t-\tau)d\tau$ | $y[n] = \sum_{k=-\infty}^{\infty}x[k]h[n-k]$ |
| **Identity Element** | Dirac impulse $\delta(t)$ | Unit sample $\delta[n]$ |
| **Output Support** | Duration $W_1 + W_2$ | Length $L + M - 1$ |

### 16. Convolution vs. Correlation
| Feature | Convolution | Correlation |
|---|---|---|
| **Folding Step** | One signal IS time-reversed ($h(t-\tau)$) | Neither signal is folded ($y^*(t-\tau)$) |
| **Commutativity** | Commutative: $x * h = h * x$ | Not commutative: $R_{xy}(\tau) = R_{yx}^*(-\tau)$ |
| **Primary Purpose** | Find LTI system output $y(t)$ | Measure similarity & time-delay estimation |

### 17. Autocorrelation vs. Cross-Correlation
| Feature | Autocorrelation $R_{xx}(\tau)$ | Cross-Correlation $R_{xy}(\tau)$ |
|---|---|---|
| **Signals Compared** | Signal with shifted copy of itself | Two distinct signals $x(t)$ and $y(t)$ |
| **Symmetry** | Always even (real signals) | Not symmetric in general |
| **Peak Location** | Always peaks at $\tau = 0$ ($R_{xx}(0)=E_x$ or $P_x$) | Peaks at relative delay $\tau = t_d$ |
| **FT Pair** | ESD / PSD ($|X(j\omega)|^2$) | Cross-spectral density $X(j\omega)Y^*(j\omega)$ |

### 18. Laplace Transform vs. Z-Transform
| Feature | Laplace Transform | Z-Transform |
|---|---|---|
| **Signal Domain** | Continuous-time $x(t)$ | Discrete-time $x[n]$ |
| **Complex Variable** | $s = \sigma + j\omega$ | $z = r e^{j\omega}$ |
| **ROC Shape** | Vertical strips ($\sigma_1 < \text{Re}(s) < \sigma_2$) | Annular rings ($r_1 < |z| < r_2$) |
| **Stability Boundary** | Imaginary axis ($\text{Re}(s) = 0$) | Unit circle ($|z| = 1$) |
| **Causal + Stable Poles** | Strictly in Left Half-Plane ($\text{Re}(p_k)<0$) | Strictly inside Unit Circle ($|p_k| < 1$) |

### 19. Bilateral vs. Unilateral Transform (Laplace & Z)
| Feature | Bilateral | Unilateral |
|---|---|---|
| **Lower Limit** | $-\infty$ | $0^-$ (Laplace) / $0$ (Z-transform) |
| **ROC Needed?** | **Mandatory** to uniquely invert! | Always right-sided (unique for $t \ge 0$ / $n \ge 0$) |
| **Primary Use** | Non-causal / two-sided systems & signals | Solving ODEs/difference eqns with initial conditions |

### 20. Direct Form I vs. Direct Form II vs. Cascade vs. Parallel Realizations
| Feature | Direct Form I | Direct Form II | Cascade Form | Parallel Form |
|---|---|---|---|---|
| **Delays Used** | $N + M$ (Non-canonical) | $\max(N, M)$ (**Canonical**) | $\sum$ section delays | $\sum$ branch delays |
| **Transfer Form** | Direct ratio $N(z)/D(z)$ | Direct ratio $N(z)/D(z)$ | Product $\prod H_k(z)$ | Sum $C + \sum \frac{A_k}{1-p_k z^{-1}}$ |
| **Coefficient Sensitivity** | High (for high order) | High (for high order) | **Low** (poles isolated) | **Low** (poles isolated) |
| **Parallel Hardware** | Sequential | Sequential | Sequential pipeline | **Parallel execution** |

---

## 18. Complete Formula Sheet (Units I–V)

### Unit I — Signals, Systems & Fourier Series
- **Fundamental Frequency & Period:** $\omega_0 = \frac{2\pi}{T_0} = 2\pi f_0$ *(watch $2\pi$ when converting Hz $\leftrightarrow$ rad/s!)*.
- **Energy & Power (CT):** $E = \int_{-\infty}^{\infty}|x(t)|^2 dt$, $\quad P = \lim_{T\to\infty}\frac{1}{2T}\int_{-T}^T |x(t)|^2 dt$.
- **Energy & Power (DT):** $E = \sum_{n=-\infty}^{\infty}|x[n]|^2$, $\quad P = \lim_{N\to\infty}\frac{1}{2N+1}\sum_{n=-N}^{N}|x[n]|^2$.
- **Even–Odd Decomposition:** $x_e(t) = \frac{x(t)+x(-t)}{2}$, $\quad x_o(t) = \frac{x(t)-x(-t)}{2}$.
- **Time Transformation:** $y(t) = x(at + b) = x\!\left(a(t + b/a)\right)$ *(shift by $b$ first, then scale/reverse by $a$)*.
- **Trigonometric FS:** $x(t) = a_0 + \sum_{n=1}^{\infty}[a_n\cos(n\omega_0 t) + b_n\sin(n\omega_0 t)]$, where:
  $$a_0 = \frac{1}{T_0}\int_{T_0} x(t)dt, \quad a_n = \frac{2}{T_0}\int_{T_0} x(t)\cos(n\omega_0 t)dt, \quad b_n = \frac{2}{T_0}\int_{T_0} x(t)\sin(n\omega_0 t)dt$$
- **Exponential FS:** $x(t) = \sum_{k=-\infty}^{\infty} C_k e^{jk\omega_0 t}$, $\quad C_k = \frac{1}{T_0}\int_{T_0} x(t)e^{-jk\omega_0 t}dt$, $\quad C_n = \frac{a_n - jb_n}{2}$ *(note the MINUS sign on $jb_n$!)*.

### Unit II — Fourier Transform & DTFT
- **CTFT Pair:** $X(j\omega) = \int_{-\infty}^{\infty}x(t)e^{-j\omega t}dt$, $\quad x(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty}X(j\omega)e^{j\omega t}d\omega$.
- **Key Properties:** $x(t-t_0)\leftrightarrow e^{-j\omega t_0}X(j\omega)$; $\;e^{j\omega_0 t}x(t)\leftrightarrow X(j(\omega-\omega_0))$; $\;x(at)\leftrightarrow \frac{1}{|a|}X(j\omega/a)$; $\;\frac{dx}{dt}\leftrightarrow j\omega X(j\omega)$; $\;X(jt)\leftrightarrow 2\pi x(-\omega)$; $\;x*h\leftrightarrow XH$.
- **Key Pairs:** $\delta(t)\leftrightarrow 1$; $\;u(t)\leftrightarrow \pi\delta(\omega)+\frac{1}{j\omega}$; $\;\text{sgn}(t)\leftrightarrow \frac{2}{j\omega}$; $\;e^{-at}u(t)\leftrightarrow \frac{1}{a+j\omega}$; $\;\text{rect}(t/\tau)\leftrightarrow \tau\frac{\sin(\omega\tau/2)}{\omega\tau/2}$.
- **Periodic Signal FT:** $X(j\omega) = 2\pi\sum_{k=-\infty}^{\infty} C_k \delta(\omega - k\omega_0)$.
- **Parseval & ESD:** $E = \int_{-\infty}^{\infty}|x(t)|^2 dt = \frac{1}{2\pi}\int_{-\infty}^{\infty}|X(j\omega)|^2 d\omega$, $\quad \Psi(\omega) = |X(j\omega)|^2$.
- **DTFT Pair:** $X(e^{j\omega}) = \sum_{n=-\infty}^{\infty}x[n]e^{-j\omega n}$, $\quad x[n] = \frac{1}{2\pi}\int_{-\pi}^{\pi}X(e^{j\omega})e^{j\omega n}d\omega$.

### Unit III — Sampling, Convolution & Correlation
- **Sampling Theorem:** $f_s \ge 2f_m$ (Nyquist rate $f_N = 2f_m$, Nyquist interval $T_N = \frac{1}{2f_m}$).
- **Sampled Spectrum:** $X_\delta(j\omega) = \frac{1}{T_s}\sum_{k=-\infty}^{\infty}X(j(\omega - k\omega_s))$.
- **Sinc Reconstruction:** $x(t) = \sum_{n=-\infty}^{\infty}x(nT_s)\,\frac{\sin(\pi(t-nT_s)/T_s)}{\pi(t-nT_s)/T_s}$.
- **Convolution:** $y(t) = \int_{-\infty}^{\infty}x(\tau)h(t-\tau)d\tau$; $\quad y[n] = \sum_{k=-\infty}^{\infty}x[k]h[n-k]$.
- **Correlation:** $R_{xx}(\tau) = \int_{-\infty}^{\infty}x(t)x^*(t-\tau)dt$; $\quad R_{xy}(\tau) = \int_{-\infty}^{\infty}x(t)y^*(t-\tau)dt$.

### Unit IV — Laplace Transform
- **Bilateral LT:** $X(s) = \int_{-\infty}^{\infty}x(t)e^{-st}dt$; $\quad$ **Unilateral:** $\int_{0^-}^{\infty}x(t)e^{-st}dt$.
- **Derivatives (Unilateral):** $\mathcal{L}_u\{y'(t)\} = sY(s) - y(0^-)$; $\quad \mathcal{L}_u\{y''(t)\} = s^2 Y(s) - sy(0^-) - y'(0^-)$.
- **IVT & FVT:** $x(0^+) = \lim_{s\to\infty} s X(s)$; $\quad x(\infty) = \lim_{s\to 0} s X(s)$ *(only if poles of $sX(s)$ in LHP!)*.
- **Transfer Function:** $H(s) = \frac{Y(s)}{X(s)}\Big|_{\text{ICs}=0}$; $\quad H(j\omega) = H(s)\big|_{s=j\omega}$ *(if $j\omega$-axis $\in$ ROC)*.

### Unit V — Z-Transform
- **Bilateral ZT:** $X(z) = \sum_{n=-\infty}^{\infty}x[n]z^{-n}$; $\quad$ **Inverse Contour:** $x[n] = \frac{1}{2\pi j}\oint_C X(z)z^{n-1}dz$.
- **Properties:** $x[n-k]\leftrightarrow z^{-k}X(z)$; $\;n x[n]\leftrightarrow -z\frac{dX}{dz}$; $\;a^n x[n]\leftrightarrow X(z/a)$; $\;x[-n]\leftrightarrow X(z^{-1})$.
- **IVT & FVT (Causal):** $x[0] = \lim_{z\to\infty} X(z)$; $\quad x[\infty] = \lim_{z\to 1}(1-z^{-1})X(z)$.
- **Parseval:** $\sum_{n=-\infty}^{\infty}|x[n]|^2 = \frac{1}{2\pi j}\oint_C X(z)X^*(1/z^*)z^{-1}dz = \frac{1}{2\pi}\int_{-\pi}^{\pi}|X(e^{j\omega})|^2 d\omega$.
- **Difference Eq. & DF-II:** $H(z) = \frac{\sum_{m=0}^M b_m z^{-m}}{1 + \sum_{k=1}^N a_k z^{-k}}$; $\;w[n] = x[n] - \sum_{k=1}^N a_k w[n-k]$ *(watch minus sign!)*, $\;y[n] = \sum_{m=0}^M b_m w[n-m]$.

---

## 19. Short-Answer Question Bank (55 Exam Questions)

*(Ideal for Part-A 2-Mark questions across all 5 units!)*

### Unit I (1–12)
1. **Define a signal and a system.** *Signal: function conveying physical information ($x(t)$ or $x[n]$); System: operator mapping input $x$ to output $y$.*
2. **When is a discrete-time sinusoid $\cos(\Omega_0 n)$ periodic?** *Iff $\Omega_0/(2\pi)$ is rational ($= k/N_0$); fundamental period $N_0$ is smallest positive integer.*
3. **Find the fundamental period of $\cos(2\pi t/3) + \sin(3\pi t/4)$.** *$T_1 = 3$, $T_2 = 8/3 \implies T_1/T_2 = 9/8 \in \mathbb{Q} \implies T_0 = 8 T_1 = 24\text{ s}$.*
4. **Express $x(t)$ in terms of even and odd parts.** *$x_e(t)=\frac{x(t)+x(-t)}{2}$, $x_o(t)=\frac{x(t)-x(-t)}{2}$, $x=x_e+x_o$.*
5. **What is the energy and power of $x(t) = A u(t)$?** *$E = \infty$, $P = A^2/2$ (Power signal).*
6. **Can a signal be both an energy and a power signal?** *No; finite non-zero energy implies $P=0$, and finite non-zero power implies $E=\infty$.*
7. **State the relationship between $\delta(t)$ and $u(t)$.** *$\delta(t) = \frac{du(t)}{dt}$ and $u(t) = \int_{-\infty}^t \delta(\tau)d\tau$.*
8. **What is the sifting property of $\delta(t)$?** *$\int_{-\infty}^{\infty} f(t)\delta(t - t_0)dt = f(t_0)$.*
9. **Is $y(t) = x(2t)$ time-invariant?** *No (time-varying): $y_1(t) = x(2t-t_0) \ne y(t-t_0) = x(2t-2t_0)$.*
10. **What is the BIBO stability criterion for an LTI system?** *$\int_{-\infty}^{\infty}|h(t)|dt < \infty$ (CT) or $\sum_{n=-\infty}^{\infty}|h[n]| < \infty$ (DT).*
11. **Write the relation between $C_n$ and $a_n, b_n$.** *$C_0 = a_0$, $C_n = \frac{a_n - jb_n}{2}$, $C_{-n} = \frac{a_n + jb_n}{2}$.*
12. **State Dirichlet's three conditions for Fourier series.** *Over one period: (1) $\int_{T_0}|x(t)|dt < \infty$, (2) finite maxima/minima, (3) finite jump discontinuities.*

### Unit II (13–23)
13. **State the CTFT analysis and synthesis equations.** *$X(j\omega)=\int_{-\infty}^{\infty}x(t)e^{-j\omega t}dt$; $x(t)=\frac{1}{2\pi}\int_{-\infty}^{\infty}X(j\omega)e^{j\omega t}d\omega$.*
14. **Why is the Dirichlet condition $\int |x(t)|dt < \infty$ sufficient but not necessary?** *Finite-energy signals like $\text{sinc}(t)$ fail $L^1$ yet have an $L^2$ FT; power signals like $1$ have distributional FTs.*
15. **Find the FT of $\delta(t - 5)$.** *$e^{-j5\omega}$.*
16. **Find the FT of $x(t) = 1$ (DC constant).** *$2\pi\delta(\omega)$.*
17. **State the Duality property of CTFT.** *If $x(t) \leftrightarrow X(j\omega)$, then $X(jt) \leftrightarrow 2\pi x(-\omega)$.*
18. **What is the FT of $\cos(\omega_0 t)$?** *$\pi[\delta(\omega - \omega_0) + \delta(\omega + \omega_0)]$.*
19. **State Parseval's theorem for CTFT.** *$\int_{-\infty}^{\infty}|x(t)|^2 dt = \frac{1}{2\pi}\int_{-\infty}^{\infty}|X(j\omega)|^2 d\omega$.*
20. **Define Energy Spectral Density (ESD).** *$\Psi_x(\omega) = |X(j\omega)|^2$, representing energy per unit angular frequency band.*
21. **Find the FT of $\text{sgn}(t)$.** *$\frac{2}{j\omega}$.*
22. **Why is DTFT $X(e^{j\omega})$ always periodic with period $2\pi$?** *Because $e^{-j(\omega + 2\pi)n} = e^{-j\omega n}$ for every integer $n$.*
23. **State the convergence condition for DTFT of $a^n u[n]$.** *Converges iff $\sum |a|^n < \infty \iff |a| < 1$.*

### Unit III (24–34)
24. **State the Sampling Theorem.** *A signal bandlimited to $f_m$ Hz can be perfectly reconstructed from uniform samples iff $f_s \ge 2f_m$.*
25. **Define Nyquist rate and Nyquist interval.** *Nyquist rate $f_N = 2f_m$ Hz; Nyquist interval $T_N = \frac{1}{2f_m}$ s.*
26. **Find the Nyquist rate of $\cos(100\pi t) + \sin(300\pi t)$.** *$f_1=50\text{ Hz}, f_2=150\text{ Hz} \implies f_N = 2(150) = 300\text{ Hz}$.*
27. **What is aliasing and how is it prevented?** *High-frequency overlap into baseband when $f_s < 2f_m$; prevented by $f_s > 2f_m$ and an anti-aliasing LPF.*
28. **What is the impulse response of an ideal reconstruction LPF?** *$h(t) = \frac{\sin(\pi t/T_s)}{\pi t/T_s} = \text{sinc}(t/T_s)$ (with gain $T_s$).*
29. **Evaluate $x(t) * \delta(t - t_0)$.** *$x(t - t_0)$.*
30. **If $x[n]$ has length $5$ and $h[n]$ has length $3$, what is the length of $x[n]*h[n]$?** *$5 + 3 - 1 = 7$.*
31. **Differentiate Overlap-Add and Overlap-Save in one sentence.** *OLA splits into disjoint blocks, zero-pads, and adds overlapping tails; OLS overlaps input blocks by $M-1$ and discards the first $M-1$ aliased outputs.*
32. **Define autocorrelation of an energy signal.** *$R_{xx}(\tau) = \int_{-\infty}^{\infty} x(t)x^*(t-\tau)dt$.*
33. **Where does $R_{xx}(\tau)$ attain its maximum value?** *At $\tau = 0$, where $R_{xx}(0) = E_x$ (or $P_x$).*
34. **State the Wiener–Khinchin theorem.** *$\mathcal{F}\{R_{xx}(\tau)\} = |X(j\omega)|^2$ (ESD/PSD).*

### Unit IV (35–44)
35. **Give an example of a signal with LT but no CTFT.** *$x(t) = e^{2t}u(t)$ ($X(s)=\frac{1}{s-2}$, ROC $\text{Re}(s)>2$ excludes $j\omega$-axis).*
36. **Find LT and ROC of $e^{-3t}u(t)$.** *$\frac{1}{s+3}$, ROC $\text{Re}(s) > -3$.*
37. **Find LT and ROC of $-e^{-3t}u(-t)$.** *$\frac{1}{s+3}$, ROC $\text{Re}(s) < -3$.*
38. **When does the CTFT equal $X(s)|_{s=j\omega}$?** *When the $j\omega$-axis ($\text{Re}(s)=0$) lies inside the ROC of $X(s)$.*
39. **State the Initial and Final Value Theorems for LT.** *$x(0^+)=\lim_{s\to\infty}sX(s)$; $x(\infty)=\lim_{s\to 0}sX(s)$ (if poles of $sX(s)$ in LHP).*
40. **Define poles and zeros of $H(s)$.** *Zeros: roots of numerator $N(s)=0$; Poles: roots of denominator $D(s)=0$.*
41. **What is the ROC of a finite-duration absolutely integrable signal?** *The entire $s$-plane (except possibly $s=0, \infty$).*
42. **What is the condition on poles for a causal CT LTI system to be BIBO stable?** *All poles must lie strictly in the Left Half-Plane ($\text{Re}(p_k) < 0$).*
43. **Distinguish Zero-Input Response (ZIR) and Zero-State Response (ZSR).** *ZIR is due solely to initial conditions ($x=0$); ZSR is due solely to input ($ICs=0$).*
44. **Find $\mathcal{L}_u\{y''(t)\}$.** *$s^2 Y(s) - s y(0^-) - y'(0^-)$.*

### Unit V (45–55)
45. **Define the bilateral Z-transform.** *$X(z) = \sum_{n=-\infty}^{\infty} x[n]z^{-n}$.*
46. **Find ZT and ROC of $\delta[n - 3]$.** *$z^{-3}$, ROC $|z| > 0$ ($z \ne 0$).*
47. **Find ZT and ROC of $a^n u[n]$.** *$\frac{1}{1 - az^{-1}}$, ROC $|z| > |a|$.*
48. **Find ZT and ROC of $-a^n u[-n-1]$.** *$\frac{1}{1 - az^{-1}}$, ROC $|z| < |a|$.*
49. **State the differentiation property in the z-domain.** *$n x[n] \longleftrightarrow -z \frac{dX(z)}{dz}$ (same ROC).*
50. **What is the condition on ROC for DT LTI BIBO stability?** *The ROC must include the unit circle $|z| = 1$.*
51. **What is the condition on poles for a causal DT LTI system to be stable?** *All poles strictly inside the unit circle ($|p_k| < 1$).*
52. **List the four methods for finding Inverse Z-Transform.** *Inspection, Partial Fraction Expansion, Power Series Expansion (Long Division), Contour Integration (Residue method).*
53. **State Parseval's relation in the Z-domain.** *$\sum_{n=-\infty}^{\infty}|x[n]|^2 = \frac{1}{2\pi j}\oint_C X(z)X^*(1/z^*)z^{-1}dz$.*
54. **Why is Direct Form II called "canonical"?** *It uses the minimum possible number of delay elements, $\max(N, M)$.*
55. **When is Parallel realization preferred over Direct Form II?** *For high-order filters to reduce finite-word-length pole sensitivity and enable parallel processing.*

---

## 20. Long-Answer Question Bank (12-Mark University Questions)

*(Structured as `(a) + (b)` 12-mark sets matching `4774/9` and `4986/6`)*:
1. **Unit I:** `(a)` Test $y(t) = x(t) + x(t-2) + t\,x(t)$ for linearity, time-invariance, causality, stability, and memory. `(b)` Find Trigonometric FS of a half-wave rectified sine wave / square wave and state Dirichlet's conditions.
2. **Unit II:** `(a)` State and prove Time-Shifting, Frequency-Shifting, Time-Differentiation, and Convolution properties of CTFT. `(b)` Derive FT of a rectangular pulse $\text{rect}(t/\tau)$ and sketch its magnitude and phase spectra; find total energy via Parseval's theorem.
3. **Unit III:** `(a)` State and prove the Sampling Theorem for band-limited signals, derive sinc interpolation, and explain aliasing with spectra. `(b)` Compute $x[n]*h[n]$ using Overlap-Add and Overlap-Save for $h[n]=\{1,2,-1\}$, $x[n]=\{1,1,2,2,3,3\}$; or graphically convolve $u(t) * e^{-3t}u(t)$.
4. **Unit IV:** `(a)` List all 8 properties of Laplace ROC and explain the relation between Laplace and Fourier transforms. `(b)` Solve $y''(t) + 5y'(t) + 6y(t) = x'(t) + 2x(t)$ with $y(0)=1, y'(0)=2, x(t)=u(t)$ via unilateral LT.
5. **Unit V:** `(a)` Explain Inverse Z-transform via PFE, Long Division, and Residue Theorem with worked examples for $|z|>1$ and $|z|<0.5$. `(b)` Obtain Direct Form I, Direct Form II, Cascade, and Parallel realizations for $y[n] - 5y[n-1] + 6y[n-2] = x[n] + 2x[n-1] + 50x[n-2]$.

---

## 21. Model Examination Paper (70 Marks) & Complete Solutions

*(Matches the exact `4774/9` & `4986/6` CBCS pattern: `Time: 3 Hours | Max Marks: 70 | Part-A: 5×2=10 | Part-B: 5×12=60`)*

### MODEL PAPER — B.Tech. (CSE) V-Semester Examination: PRINCIPLES OF SIGNALS AND SYSTEMS (`ES3106CS`)

**PART–A (Answer All Questions — Marks: 5 × 2 = 10)**
- **1(a)** Classify $x(t) = e^{-3t}u(t)$ and $x[n] = 3\cos(\pi n / 4)$ as energy or power signals. `[2M]`
- **1(b)** Using duality, find the Fourier transform of $x(t) = \frac{1}{4 + t^2}$. `[2M]`
- **1(c)** Determine the Nyquist rate and Nyquist interval of $x(t) = 2\cos(400\pi t) + 6\sin(1200\pi t)$. `[2M]`
- **1(d)** Find the Laplace transform and ROC of $x(t) = -e^{3t}u(-t)$. `[2M]`
- **1(e)** Find the Z-transform and ROC of $x[n] = \left(\frac{1}{2}\right)^n u[n - 2]$. `[2M]`

**PART–B (Marks: 5 × 12 = 60)**
- **2(a)** Analyze $y(t) = x(t-2) + 3x(t) + \cos(x(t))$ for linearity, time-invariance, causality, memory, and stability. `[6M]`
- **2(b)** Find the Exponential Fourier Series of $x(t) = 2 + 4\cos(5t) - 6\sin(15t + \pi/6)$. `[6M]`  
  **(OR)**
- **2(c)** Find the Trigonometric Fourier Series of a full-wave square wave $x(t) = +1$ for $0 < t < 2$ and $-1$ for $2 < t < 4$ ($T_0 = 4$). `[6M]`
- **2(d)** Find even and odd parts of $x[n] = \{2, -1, \underset{\uparrow}{4}, 3, -2\}$. `[6M]`
- **3(a)** Using FT properties, find the Fourier transform of $x(t) = t\,e^{-3t}u(t)\cos(5t)$. `[6M]`
- **3(b)** Find ESD and total energy of the signal whose FT is $X(j\omega) = \frac{2}{3 + j\omega}$. `[6M]`  
  **(OR)**
- **3(c)** State and prove Parseval's theorem and Frequency-shifting property of CTFT. `[6M]`
- **3(d)** Find the DTFT of $x[n] = (0.4)^n u[n]$ and discuss DTFT convergence conditions. `[6M]`
- **4(a)** Using graphical convolution, compute $y(t) = u(t) * e^{-4t}u(t)$. `[6M]`
- **4(b)** Using Overlap-Add ($L=3$), convolve $x[n]=\{1, 2, 0, -1, 3, 1\}$ with $h[n]=\{1, 2\}$. `[6M]`  
  **(OR)**
- **4(c)** State and prove the Sampling Theorem for band-limited signals and illustrate aliasing. `[6M]`
- **4(d)** Compute the autocorrelation of $x[n] = \{2, -1, 3\}$. `[6M]`
- **5(a)** Solve $y''(t) + 3y'(t) + 2y(t) = e^{-3t}u(t)$ with $y(0^-)=1, y'(0^-)=0$ using Laplace transform. `[6M]`
- **5(b)** State and prove Time-convolution and Initial Value Theorem of Laplace transform. `[6M]`  
  **(OR)**
- **5(c)** Find the inverse Laplace transform of $X(s) = \frac{3s + 5}{(s+1)(s+2)}$ for (i) $\text{Re}(s) > -1$, (ii) $-2 < \text{Re}(s) < -1$, (iii) $\text{Re}(s) < -2$. `[6M]`
- **5(d)** Explain the relation between Laplace and Fourier transforms and list 6 ROC properties. `[6M]`
- **6(a)** Find the inverse Z-transform of $X(z) = \frac{1}{(1 - 0.5z^{-1})(1 - 2z^{-1})}$ for $0.5 < |z| < 2$ using PFE. `[6M]`
- **6(b)** Using the residue (contour integral) method, find the inverse Z-transform of $X(z) = \frac{z}{z - 0.25}$ for $|z| > 0.25$. `[6M]`  
  **(OR)**
- **6(c)** Using power series (long division), find $x[n]$ for $X(z) = \frac{1}{1 - 0.6z^{-1}}$ ($|z|>0.6$) up to $n=3$. `[6M]`
- **6(d)** Draw Direct Form I and Direct Form II realizations for $y[n] - 0.7y[n-1] + 0.1y[n-2] = 2x[n] - x[n-1]$. `[6M]`

#### Complete Model Paper Answer Key & Solutions (Verified)
- **1(a):** $e^{-3t}u(t)$: $E = \int_0^\infty e^{-6t}dt = \frac{1}{6} < \infty \implies$ **Energy signal**. $3\cos(\pi n/4)$: Periodic ($N_0=8$), $P = \frac{9}{2} = 4.5 \implies$ **Power signal**.
- **1(b):** $e^{-2|t|} \leftrightarrow \frac{4}{4+\omega^2} \xrightarrow{\text{Duality}} \frac{4}{4+t^2} \leftrightarrow 2\pi e^{-2|\omega|} \implies \frac{1}{4+t^2} \leftrightarrow \boxed{\frac{\pi}{2}e^{-2|\omega|}}$.
- **1(c):** $f_1=200\text{ Hz}, f_2=600\text{ Hz} \implies f_m=600\text{ Hz} \implies f_N = \boxed{1200\text{ Hz}}$, $T_N = \boxed{\frac{1}{1200}\text{ s} \approx 0.833\text{ ms}}$.
- **1(d):** $-\int_{-\infty}^0 e^{3t}e^{-st}dt = \boxed{\frac{1}{s-3},\; \text{ROC: }\text{Re}(s) < 3}$.
- **1(e):** $\sum_{n=2}^\infty (0.5)^n z^{-n} = \frac{0.25 z^{-2}}{1 - 0.5z^{-1}},\; |z| > 0.5$.
- **2(a):** **Nonlinear** ($\cos(x(t))$), **Time-Invariant** (no explicit $t$), **Causal** ($t-2 \le t$), **Dynamic** ($x(t-2)$), **BIBO Stable** ($|y|\le 4B_x + 1$).
- **2(b):** $\omega_0=5$: $C_0=2$, $C_{\pm 1}=2$, $C_3 = \frac{-6}{2j}e^{j\pi/6} = 3j e^{j\pi/6} = -\frac{3}{2}+j\frac{3\sqrt{3}}{2}$, $C_{-3} = -\frac{3}{2}-j\frac{3\sqrt{3}}{2}$.
- **2(c):** Odd + half-wave symmetric: $a_0=0, a_n=0, b_n = \frac{4}{n\pi}$ for odd $n \implies x(t) = \frac{4}{\pi}\sum_{n\text{ odd}}\frac{1}{n}\sin(\frac{n\pi t}{2})$.
- **2(d):** $x_e[n] = \{0,\; 1,\; \underset{\uparrow}{4},\; 1,\; 0\}$, $\quad x_o[n] = \{2,\; -2,\; \underset{\uparrow}{0},\; 2,\; -2\}$.
- **3(a):** $te^{-3t}u(t) \leftrightarrow \frac{1}{(3+j\omega)^2} \xrightarrow{\cos 5t} \boxed{\frac{1}{2}\left[\frac{1}{(3+j(\omega-5))^2} + \frac{1}{(3+j(\omega+5))^2}\right]}$.
- **3(b):** $\Psi(\omega) = \frac{4}{9+\omega^2}$; $E = \frac{1}{2\pi}\int_{-\infty}^\infty \frac{4}{9+\omega^2}d\omega = \frac{4}{2\pi}\cdot\frac{\pi}{3} = \boxed{\frac{2}{3}\text{ J}}$ (check: $x(t)=2e^{-3t}u(t) \implies E=\int_0^\infty 4e^{-6t}dt = \frac{4}{6}=\frac{2}{3}$!).
- **3(c):** See Sec. 8.4 & 8.7. **3(d):** $\frac{1}{1-0.4e^{-j\omega}}$; see Sec. 8.10.
- **4(a):** $\boxed{\frac{1}{4}(1 - e^{-4t})u(t)}$.
- **4(b):** Block 1 $[1,2,0]*[1,2]=[1,4,4,0]$; Block 2 $[-1,3,1]*[1,2]=[-1,1,7,2]$; Add at $n=3$: $0+(-1)=-1 \implies \boxed{y[n]=\{1,4,4,-1,1,7,2\}}$.
- **4(c):** See Sec. 9.2–9.3. **4(d):** $R_{xx}[l] = \{6,\; -5,\; \underset{\uparrow}{14},\; -5,\; 6\}$.
- **5(a):** $(s+1)(s+2)Y(s)-(s+3) = \frac{1}{s+3} \implies Y(s) = \frac{s^2+6s+10}{(s+1)(s+2)(s+3)} = \frac{5/2}{s+1} - \frac{2}{s+2} + \frac{1/2}{s+3} \implies \boxed{y(t) = \left(\frac{5}{2}e^{-t} - 2e^{-2t} + \frac{1}{2}e^{-3t}\right)u(t)}$. *(Check: $y(0)=1$, $y'(0)=-5/2+4-3/2=0$!)*
- **5(b):** See Sec. 10.3.
- **5(c):** $\frac{3s+5}{(s+1)(s+2)} = \frac{2}{s+1} + \frac{1}{s+2}$. (i) $(2e^{-t}+e^{-2t})u(t)$; (ii) $e^{-2t}u(t) - 2e^{-t}u(-t)$; (iii) $-(2e^{-t}+e^{-2t})u(-t)$.
- **5(d):** See Sec. 10.2 & 10.5.
- **6(a):** $\frac{1}{(1-0.5z^{-1})(1-2z^{-1})} = \frac{-1/3}{1-0.5z^{-1}} + \frac{4/3}{1-2z^{-1}} \xrightarrow{0.5<|z|<2} \boxed{-\frac{1}{3}(0.5)^n u[n] - \frac{4}{3}(2)^n u[-n-1]}$.
- **6(b):** $\text{Res}_{z=0.25}[z\cdot z^{n-1}/(z-0.25)] = (0.25)^n \implies \boxed{x[n]=(0.25)^n u[n]}$.
- **6(c):** $1 + 0.6z^{-1} + 0.36z^{-2} + 0.216z^{-3} + \dots \implies \{1, 0.6, 0.36, 0.216, \dots\}$.
- **6(d):** DF-II uses 2 shared delays with feedback $+0.7, -0.1$ and feedforward $+2$ (on $w[n]$), $-1$ (on $w[n-1]$).

---

## 22. Diagram Practice Checklist

Before entering the exam hall, ensure you can sketch these **12 essential diagrams** cleanly by hand with labelled axes, coordinates, and arrows:
- [ ] Unit I: Even/Odd signal plots & `2025 Q2(b)` odd periodic square wave ($T=6$)
- [ ] Unit I: Time-shifting + scaling + reversal step-by-step waveforms ($x(-3t-4)$)
- [ ] Unit II: Rectangular pulse `rect(t/τ)` and its `sinc` Fourier transform (Magnitude + Phase)
- [ ] Unit II: $e^{-at}u(t)$ Magnitude $\frac{1}{\sqrt{a^2+\omega^2}}$ & Phase $-\tan^{-1}(\omega/a)$
- [ ] Unit II: Periodic signal FT impulse train & DTFT $2\pi$-periodic spectrum
- [ ] Unit III: Over-sampled ($f_s>2f_m$), Critical ($f_s=2f_m$), Under-sampled / Aliased ($f_s<2f_m$) spectra + Ideal LPF
- [ ] Unit III: Graphical convolution stages ($x(\tau)$, $h(-\tau)$, $h(t-\tau)$ overlap, final $y(t)$)
- [ ] Unit III: Overlap-Add vs. Overlap-Save block flow & Autocorrelation peak at $\tau=0$
- [ ] Unit IV: $s$-plane pole-zero & ROC strips (Right-sided, Left-sided, Annular strip, $j\omega$-axis)
- [ ] Unit V: $z$-plane Unit Circle $|z|=1$ & ROC rings (Exterior, Interior, Annular, Contour $C$)
- [ ] Unit V: **Direct Form I & Direct Form II** block diagrams (`z^-1` boxes, adders `+`, signed multipliers)
- [ ] Unit V: **Cascade & Parallel** block diagrams

---

## 23. Final Revision Notes & Common Mistakes

### Top 10 Costly Exam Mistakes to Avoid
1. **Mixing $\omega$ and $f$:** Remember $\omega = 2\pi f$. In `2026 Q1(c)` ($1+\cos 2000\pi t + \sin 4000\pi t$), $2000\pi$ is $\omega_1$ (rad/s), so $f_1 = 1000\text{ Hz}$ (NOT $2000\text{ Hz}$!).
2. **Wrong Fourier Series Coefficient Convention:** Don't mix $a_0$ (with $\frac{1}{T_0}$) and $\frac{a_0}{2}$ (with $\frac{2}{T_0}$), and remember $C_n = \frac{a_n - j b_n}{2}$ has a **minus** sign.
3. **Wrong Order in Time Operations:** For $x(at + b)$, shift by $b$ **first**, then scale/reverse by $a$ (or solve $at_{\text{new}} + b = t_{\text{old}}$).
4. **Missing $2\pi$ in Parseval & Duality:** $E = \frac{1}{2\pi}\int |X(j\omega)|^2 d\omega$; Duality is $X(jt) \leftrightarrow 2\pi x(-\omega)$.
5. **Wrong Graphical Convolution Limits:** Always sketch $h(t-\tau)$ edges carefully; for causal $x(\tau), h(\tau)$, overlap is $[0, t]$ (NOT $[0, \infty)$!).
6. **Omitting ROC in Laplace & Z-Transforms:** $\frac{1}{s+a}$ without ROC is incomplete! Always write $\text{Re}(s) > -a$ or $\text{Re}(s) < -a$, and in ZT write $|z| > r$ or $|z| < r$.
7. **Forgetting the Sign Flip on Left-Sided Terms:** $\mathcal{L}\{-e^{-at}u(-t)\} = \frac{1}{s+a}$ ($\text{Re}(s)<-a$); $\mathcal{Z}\{-a^n u[-n-1]\} = \frac{1}{1-az^{-1}}$ ($|z|<|a|$).
8. **Missing Initial Conditions in ODEs:** $\mathcal{L}_u\{y''\} = s^2 Y(s) - s y(0^-) - y'(0^-)$ and $\mathcal{L}_u\{y'\} = sY(s) - y(0^-)$.
9. **Wrong Feedback Signs in Direct Form II:** For $y[n] - 5y[n-1] + 6y[n-2] = \dots$, rewriting as $y[n] = +5y[n-1] - 6y[n-2] + \dots$ flips signs to **$+5$ and $-6$**!
10. **Long Division Direction in Inverse ZT:** Descending powers of $z$ for $|z| > r_{\max}$ (causal); **ascending** powers of $z$ for $|z| < r_{\min}$ (anti-causal).

### Tonight's Priority Study Schedule (Before Tomorrow's Exam)
- **Hour 1 (Unit V — Guaranteed 14 Marks):** Master Direct Form II (`Q6d` repeated twice!), PFE Inverse ZT (`2025 Q6b`), Long Division (`2026 Q6c`), Residue Method (`2026 Q6b`), ZT properties & shifted ZTs (`n u(n-2)`, `3^-n u(-n+2)`).
- **Hour 2 (Unit IV — Guaranteed 14 Marks):** Solve `2025 Q5(d)` and `2026 Q5(a)` ODEs from scratch; practice complex-pole PFE (`2025 Q5c`, `Sess. 4.1`); memorize all 8 ROC properties.
- **Hour 3 (Unit III — Guaranteed 14 Marks):** Practice Overlap-Add (`2025 Q4a`/`2026 Q4c` exact repeat!), Graphical Convolution (`u(t)*e^-at u(t)` & `e^-2t u(t)*u(t+2)`), Sampling Theorem proof & Nyquist rate/aliasing calculations.
- **Hour 4 (Unit II — Guaranteed 14 Marks):** Practice FT property proofs (Time-shift, Freq-shift, Time-diff, Time-conv), Rect/Tri/Sgn/Duality transforms, and Parseval's / ESD (`2026 Q3b`).
- **Hour 5 (Unit I — Guaranteed 14 Marks + Final Review):** Practice System tests (`2025 Q2a`, `2026 Q2a,d`), Trig & Exp Fourier Series (`2025 Q2b`, `2026 Q2b,c`), Energy/Power & Even/Odd; do a 20-minute formula-sheet sweep and get solid sleep!

---

## 24. References with Filenames and Page Numbers

1. `WhatsApp Image 2026-12-19 at 8.59.24 PM.jpeg` — Page 1 of 2: *SS Sem 2025(Dec)*, B.Tech. (ECE) III-Semester (CBCS), Signals and Systems (70 Marks, 3 Hours): Part-A Q1(a)–(e), Part-B Q2(a)–(d), Q3(a)–(b).
2. `WhatsApp Image 2026-12-19 at 8.59.25 PM.jpeg` — Page 2 of 2: *SS Sem 2025(Dec)* (Paper Code `4774/9`): Part-B Q3(c)–(d), Q4(a)–(d), Q5(a)–(d), Q6(a)–(d).
3. `WhatsApp Image 2026-12-19 at 8.59.25 PM (1).jpeg` — Page 1 of 2: *sem 2026 3-1* (Paper Code `4986/6`), B.Tech. (CSE, IT) V-Semester (CBCS), Principles of Signals and Systems (70 Marks, 3 Hours): Part-A Q1(a)–(e), Part-B Q2(a)–(d), Q3(a)–(d).
4. `WhatsApp Image 2026-12-19 at 8.59.26 PM.jpeg` — Page 2 of 2: *sem 2026 3-1* (Paper Code `4986/6`): Part-B Q4(a)–(d), Q5(a)–(d), Q6(a)–(d).
5. `WhatsApp Image 2026-12-19 at 8.59.27 PM.jpeg` — Page 1 of 1: *Kakatiya University College of Engineering & Technology, Warangal*, B.Tech. (III-Year V-Sem CSE) II-Sessional Examination (`30-11-2026`), Principles of Signals and Systems (25 Marks, Set by Mr. K. Saitharun): Part-A Q1.1–1.6, Part-B Q2–Q4.
6. Authoritative Syllabus Specification: *Principles of Signals and Systems (ES3106CS)*, Units I–V (provided directly in the examination preparation brief).

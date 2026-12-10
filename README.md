# UTEC Student Wellbeing: Statistical Analysis & Service Diagnostics

[![R / RStudio](https://img.shields.io/badge/R%20%2F%20RStudio-tidyverse%20%26%20ggplot2-276DC3?style=flat-square)](https://www.r-project.org/)
[![Dataset](https://img.shields.io/badge/Dataset-201%20Records%20%C2%B7%2029%20Variables-1F2937?style=flat-square)](#dataset--methodology)
[![Grade](https://img.shields.io/badge/Project%20Grade-20%2F20%20(Team%20Lead)-2EA043?style=flat-square)](#my-contribution)
[![Live Report](https://img.shields.io/badge/Live%20Report-HTML%20(GitHub%20Pages)-0076A8?style=flat-square)](https://sergio-beltran-abalos.github.io/utec-student-wellbeing-statistical-analysis/)
[![Slides](https://img.shields.io/badge/Presentation-HTML%20Slides-16325C?style=flat-square)](https://sergio-beltran-abalos.github.io/utec-student-wellbeing-statistical-analysis/presentacion.html)

> End-to-end **statistical analysis, probabilistic modeling, and operational service diagnostics** in **R / RStudio** evaluating the reach, adoption barriers, and academic impact of the **UTEC Student Wellbeing Mental Health Program** (*n* = 201 students, 29 variables). Awarded **20/20** in Statistics & Probability I (UTEC).

<p align="center">
  <img src="assets/hero_analytics_dashboard.png" alt="UTEC Student Wellbeing Statistical Diagnostics Dashboard" width="96%" />
</p>

---

## Overview & Methodology

University engineering students face sustained academic pressure, yet institutional mental-health programs often suffer from low adoption and operational bottlenecks. Using an anonymized primary survey of **201 UTEC students across 29 variables** (academic load, GPA across two terms, passed courses, sleep hours, stress levels, service awareness, wait times, satisfaction, and reported failures), we built a reproducible **R Markdown** analytical pipeline to:

1. **Clean and segment raw operational survey data** into complete service-user records (`DATOS_COMPLETOS.csv`, *n* = 45) and non-user records (`DATOS_FALTANTES.csv`, *n* = 156).
2. **Diagnose adoption barriers and root-cause service bottlenecks** using multi-response frequency breakdowns in `dplyr` and `ggplot2`.
3. **Test statistical dependence** between program attendance, stress levels, and academic outcomes via contingency tables, conditional probability, and **Bayes' Theorem** (`eulerr`).
4. **Fit continuous and discrete probability distributions** (`fitdistrplus`, `rriskDistributions`) validated through **Anderson–Darling (`ADGofTest`)** and **Kolmogorov–Smirnov (KS)** goodness-of-fit tests.

### My Contribution
- **Team Lead (5-member team):** Coordinated survey design, data cleaning, statistical validation, R Markdown report engineering, and executive presentation (**20/20 project grade**).
- Designed the probabilistic dependency tests (Bayes' Theorem & Total Probability), distribution goodness-of-fit pipeline, and root-cause operational recommendations.

---

## Exploratory Service Diagnostics

Only **22.4% (45/201)** of surveyed students used the wellbeing service despite **91.0% (183/201)** reporting **Medium to Very High stress** (and **57.2%** reporting High or Very High stress). Breaking down non-users vs. active users pinpointed clear demand-side and supply-side bottlenecks:

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/r_barriers_non_use.png" alt="Barriers to Service Adoption (ggplot2)" width="100%" />
      <p align="center"><sub><strong>Original R / ggplot2 output:</strong> Top reasons for non-use among non-users (<em>n</em> = 156).</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/r_service_deficiencies.png" alt="Operational Service Deficiencies (ggplot2)" width="100%" />
      <p align="center"><sub><strong>Original R / ggplot2 output:</strong> Operational deficiencies reported by users (<em>n</em> = 45).</sub></p>
    </td>
  </tr>
</table>

| Dimension | Top Reported Factor | Mentions | Share of Group | Operational Category |
| :--- | :--- | :---: | :---: | :--- |
| **Adoption Barrier** (*n* = 156) | Lack of time (`No contaba con tiempo`) | **80** | **51.3%** | Scheduling / Capacity |
| **Adoption Barrier** (*n* = 156) | Unaware of program (`No estaba enterado`) | **59** | **37.8%** | Outreach / Communication |
| **Adoption Barrier** (*n* = 156) | Schedule mismatch with free hours | **38** | **24.4%** | Slot Availability |
| **Service Failure** (*n* = 45) | Psychologist agendas fully booked | **34** | **75.6%** | **Primary Bottleneck** |
| **Service Failure** (*n* = 45) | Delayed responses (`Respuestas tardías`) | **14** | **31.1%** | SLA / Response Time |
| **Service Failure** (*n* = 45) | Booking web portal bugs (`Registra tu cita`) | **12** | **26.7%** | Platform Reliability |

---

## Probabilistic Modeling & Bayes' Theorem

We evaluated two core event pairs using empirical contingency tables, independence checks ($P(A \cap B) \neq P(A)P(B)$), and **Bayes' Theorem**:

| Experiment | Event Definitions | Marginal Probabilities | Joint $P(X \cap Y)$ | Conditional & Bayes Results | Independence Check |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **A. Program Use vs. Passed Courses** | **E:** Passed ≥ 4 courses (2022-2)<br>**A:** Used wellbeing service | $P(E) = 0.9801$<br>$P(A) = 0.2239$ | **0.2189** | $P(A \mid E) = 0.2234$<br>$P(E \mid A) = \mathbf{0.9778}$ | **Dependent** |
| **B. Stress Level vs. Academic GPA** | **E:** Stress Medium / High / Very High<br>**D:** Weighted GPA ≥ 14 (2022-2) | $P(E) = 0.9104$<br>$P(D) = 0.7065$ | **0.6368** | $P(D \mid E) = 0.6995$<br>$P(E \mid D) = \mathbf{0.9014}$ | **Dependent** |

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/r_euler_courses_attendance.png" alt="Euler Diagram: Passed Courses vs Service Attendance" width="100%" />
      <p align="center"><sub><strong>Experiment A (<code>eulerr</code>):</strong> Passed ≥ 4 courses (E) vs. service attendance (A).</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/r_euler_stress_gpa.png" alt="Euler Diagram: Stress Level vs High GPA" width="100%" />
      <p align="center"><sub><strong>Experiment B (<code>eulerr</code>):</strong> Medium–Very High stress (E) vs. GPA ≥ 14 (D).</sub></p>
    </td>
  </tr>
</table>

---

## Distribution Fitting & Goodness-of-Fit

Continuous GPA variables (`Promedio_2022_1`, `Promedio_2022_2`) and discrete course-completion counts were evaluated using `fit.cont`, `fitdistrplus`, **Anderson–Darling (`ADGofTest`)**, and **Kolmogorov–Smirnov (KS)** tests:

| Variable | Type | Best-Fit Model | Estimated Parameters | Key Probability Check |
| :--- | :---: | :--- | :--- | :--- |
| **`Promedio_2022_1`** | Continuous | **Logistic** | $\text{location} = 14.94,\ s = 0.97$ | $P(X \ge 10.5) = \mathbf{98.99\%}$ |
| **`Promedio_2022_2`** | Continuous | **Normal** | $\mu = 14.64,\ \sigma = 1.87$ | $P(X \ge 10.5) = \mathbf{99.0\%}$ |
| **`Cursos_aprobados_2022_1`** | Discrete | Empirical / Poisson benchmark | $\hat{\lambda} = 5.73$ | $P(X \le 6) = 0.6499$ |
| **`Cursos_aprobados_2022_2`** | Discrete | Empirical / Poisson benchmark | $\hat{\lambda} = 5.42$ | $P(Y \in \{4,5,6\}) = 0.6984$ |

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/r_gpa_density_comparison.png" alt="Empirical GPA Density Comparison 2022-1 vs 2022-2" width="100%" />
      <p align="center"><sub><strong>GPA Density Comparison:</strong> 2022-1 (median 15.00) vs. 2022-2 (median 14.75).</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/r_poisson_courses_2022_2.png" alt="Discrete Distribution Benchmark for Passed Courses" width="100%" />
      <p align="center"><sub><strong>Discrete Modeling (<code>fastGraph</code>):</strong> Course-completion probability mass benchmark.</sub></p>
    </td>
  </tr>
</table>

---

## Actionable Recommendations

Based on the root-cause analysis, three targeted operational improvements were proposed for Student Wellbeing management:
1. **Capacity & Slot Optimization:** Expand psychologist appointment slots during peak mid-term/finals windows and introduce flexible evening/virtual schedules to address the **75.6%** agenda-saturation rate and **51.3%** time-constraint barrier.
2. **Booking Portal Reliability ("Registra tu cita"):** Resolve recurring web scheduling errors (**26.7%**) and set clear response-time SLAs (**31.1%** delayed responses) with automated confirmation reminders.
3. **Proactive Outreach:** Deploy targeted digital communication campaigns across university channels to close the **37.8%** awareness gap among incoming and mid-degree students.

---

## Repository Structure

```text
utec-student-wellbeing-statistical-analysis/
├── README.md
├── assets/
│   ├── hero_analytics_dashboard.png      # Executive 2x2 summary dashboard (from DATA.csv)
│   ├── r_barriers_non_use.png            # Original ggplot2 non-use barrier breakdown
│   ├── r_service_deficiencies.png        # Original ggplot2 service failure breakdown
│   ├── r_euler_courses_attendance.png    # Original eulerr probability intersection (Exp. A)
│   ├── r_euler_stress_gpa.png            # Original eulerr probability intersection (Exp. B)
│   ├── r_gpa_density_comparison.png      # Empirical GPA density comparison (2022-1 vs 2022-2)
│   ├── r_courses_density_comparison.png  # Passed courses density comparison
│   ├── r_poisson_courses_2022_1.png      # Discrete Poisson benchmark (2022-1)
│   └── r_poisson_courses_2022_2.png      # Discrete Poisson benchmark (2022-2)
├── src/
│   ├── S6_Informe.Rmd                    # Reproducible R Markdown source
│   ├── DATA.csv                          # Anonymized master dataset (201 rows × 29 columns)
│   ├── DATOS_COMPLETOS.csv               # Active service-user subset (n = 45)
│   ├── DATOS_FALTANTES.csv               # Non-user subset (n = 156)
│   ├── logo.png
│   └── Planificacion.jpg
└── docs/
    ├── index.html                        # Self-contained compiled HTML report (GitHub Pages)
    └── presentacion.html                 # Self-contained compiled HTML slide deck
```

## Reproducibility (RStudio)

1. Clone this repository and open `src/S6_Informe.Rmd` in **RStudio**.
2. Set the working directory to `src/` (`setwd("src")`).
3. Click **Knit** — the setup chunk automatically installs/loads all CRAN dependencies (`tidyverse`, `dplyr`, `ggplot2`, `readr`, `fitdistrplus`, `rriskDistributions`, `ADGofTest`, `eulerr`, `fastGraph`, `prettydoc`).

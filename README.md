# Análisis Estadístico y Diagnóstico de Servicio — Bienestar Estudiantil (UTEC)

Estudio estadístico descriptivo, probabilístico y de ajuste de distribuciones en **R / RStudio** para evaluar el alcance, la adopción y las oportunidades de mejora operativa del **Programa de Salud Mental de Bienestar Estudiantil de UTEC** durante el año académico 2022.

> **Rol:** Líder de equipo (5 integrantes) · **Curso:** Estadística y Probabilidad I (UTEC) · **Nota del proyecto:** **20/20**

## Vista interactiva (HTML)
* **Informe completo:** [Ver informe en línea (GitHub Pages)](https://sergio-beltran-abalos.github.io/utec-student-wellbeing-statistical-analysis/) (`docs/index.html`)
* **Presentación de resultados:** [Ver presentación en línea](https://sergio-beltran-abalos.github.io/utec-student-wellbeing-statistical-analysis/presentacion.html) (`docs/presentacion.html`)

---

## Resumen del Dataset
* **Tamaño muestral:** **201 registros anonimizados** y **29 variables** (`src/DATA.csv`).
* **Segmentación y depuración:** Separación en usuarios con registro completo del servicio (`src/DATOS_COMPLETOS.csv`, *n* = 45) y no usuarios / registros parciales (`src/DATOS_FALTANTES.csv`, *n* = 156).
* **Variables analizadas:** género, carrera, ciclo, carga académica, horas de sueño, promedio ponderado (2022-1 y 2022-2), cursos aprobados, niveles de estrés, conocimiento y uso del programa, tiempos de espera, satisfacción y deficiencias reportadas.

---

## Metodología y Herramientas

* **Lenguaje y entorno:** `R`, `RStudio`, `R Markdown` (`prettydoc`).
* **Limpieza, transformación y visualización:** `tidyverse`, `dplyr`, `readr`, `ggplot2`, `eulerr`, `fastGraph`, `DiagrammeR`.
* **Modelamiento probabilístico y ajuste de distribuciones:**
  * Tablas de contingencia, análisis de independencia/dependencia, probabilidad condicional, **Teorema de Probabilidad Total** y **Teorema de Bayes**.
  * Análisis de variables aleatorias discretas (`Cursos_aprobados_2022_1`, `Cursos_aprobados_2022_2`).
  * Ajuste de variables aleatorias continuas (`Promedio_2022_1`, `Promedio_2022_2`) con `fitdistrplus`, `rriskDistributions` (`fit.cont`) y pruebas de bondad de ajuste **Anderson-Darling (`ADGofTest`)** y **Kolmogórov-Smirnov (KS)**.

---

## Principales Hallazgos
1. **Dependencia entre asistencia y rendimiento académico:** Se verificó dependencia estadística entre el uso del programa y aprobar ≥ 4 cursos ($P(E \mid A) \approx 0.978$, $P(A \mid E) \approx 0.223$), evidenciando una relación positiva entre acompañamiento y desempeño.
2. **Relación entre nivel de estrés y promedio ponderado:** Se demostró dependencia entre niveles de estrés Medio–Muy alto ($P(E) \approx 0.910$) y obtener promedio ≥ 14 ($P(D \mid E) \approx 0.699$, $P(E \mid D) \approx 0.901$).
3. **Ajuste de distribuciones continuas:** Mediante pruebas Anderson-Darling y KS se identificó que `Promedio_2022_1` se modela óptimamente mediante una **distribución Logística** ($\text{location} = 14.94$, $\text{scale} = 0.97$) y `Promedio_2022_2` mediante una **distribución Normal** ($P(X \ge 10.5) \approx 0.99$ en ambos periodos).
4. **Diagnóstico de causas raíz y cuellos de botella del servicio:** Las principales deficiencias operativas detectadas fueron la **saturación de agendas (falta de disponibilidad de citas)**, **problemas técnicos en la plataforma web "Registra tu cita"** y **tiempos de respuesta tardíos**, junto con desconocimiento del programa y falta de tiempo como barreras de adopción.

---

## Estructura del Repositorio

```text
utec-student-wellbeing-statistical-analysis/
├── README.md
├── src/
│   ├── S6_Informe.Rmd          # Código fuente reproducible en R Markdown
│   ├── DATA.csv                # Base principal anonimizada (201 registros, 29 variables)
│   ├── DATOS_COMPLETOS.csv     # Subconjunto de usuarios del servicio (n = 45)
│   ├── DATOS_FALTANTES.csv     # Subconjunto de no usuarios / datos parciales (n = 156)
│   ├── logo.png
│   └── Planificacion.jpg
└── docs/
    ├── index.html              # Informe HTML compilado (auto-contenido)
    └── presentacion.html       # Presentación HTML compilada (auto-contenido)
```

## Cómo reproducir el informe en RStudio

1. Clonar el repositorio y abrir `src/S6_Informe.Rmd` en **RStudio**.
2. Definir el directorio de trabajo en `src/` (`setwd("src")`).
3. Ejecutar **Knit** (el primer chunk instala y carga automáticamente las librerías requeridas de CRAN).

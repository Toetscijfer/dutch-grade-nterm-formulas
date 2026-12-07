# dutch-grade-nterm-formulas
Standard Dutch school grading, N-term (CvTE), and weighted average calculation formulas used on ToetsCijfer.nl.
# Dutch School Grade & N-Term Calculation Formulas

This repository documents standard mathematical formulas used in the Dutch education system (vmbo, havo, vwo, mbo, hbo) to calculate test grades, N-term adjustments, weighted averages, and multiple-choice guess probabilities.

Live interactive calculators using these formulas are available at **[ToetsCijfer.nl](https://toetscijfer.nl/)**.

## 1. Standard Test Grade (Cijfer Berekenen)
- **Linear scale (1.0 to 10.0):** `Grade = (Points Earned / Total Points) * 9 + 1`
- **With custom pass threshold (Cesuur):** Calculates proportionally below and above the 5.5 pass mark.
- Interactive tool: [Cijfer Berekenen](https://toetscijfer.nl/)

## 2. Dutch Central Exam N-Term Formula (CvTE)
- **Main formula:** `Grade = 9 * (Score / Max Score) + N-term` (subject to official CvTE boundary rules near 1.0 and 10.0).
- Interactive tool: [N-term Berekenen](https://toetscijfer.nl/n-term-berekenen/)

## 3. Weighted Average (Gewogen Gemiddelde)
- **Formula:** `Weighted Average = Sum(Grade * Weight) / Sum(Weights)`
- Interactive tool: [Gemiddelde Berekenen](https://toetscijfer.nl/gemiddelde-berekenen/)

## 4. Target Grade Calculator (Wat Moet Ik Halen)
- **Formula:** `Required Grade = (Target Average * Total Weight - Current Weighted Sum) / Next Exam Weight`
- Interactive tool: [Wat Moet Ik Halen](https://toetscijfer.nl/wat-moet-ik-halen/)

## 5. Multiple-Choice Guess Probability (Gokkans)
- **Expected score by guessing:** `Points = Number of Questions / Options per Question`
- Interactive tool: [Gokkans Berekenen](https://toetscijfer.nl/gokkans-berekenen/)

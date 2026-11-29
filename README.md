# SABIS Periodic/AMS/Exam Grade Approximator

**SABIS Periodic/AMS/Exam Grade Approximator** is a web tool to estimate your exam grade from computer MCQ mistakes and retakes, paper written marks, and section weightings.

---

## General Formula

**MCQ (Computer):**

$$G_{\text{MCQ}} = \frac{100}{Q}(Q - M) + \frac{100}{Q}\left(\frac{76}{100}\right)W + \frac{100}{Q}\left(\frac{60}{100}\right)S + \sum_{i=1}^{TP} \left[\frac{100}{Q}\left(\frac{\text{BCR}_i}{\text{PQ}_i}\right) + \frac{100}{Q}\left(\frac{76}{100}\right)\left(\frac{\text{ACR}_i}{\text{PQ}_i}\right)\right]$$

**Written (Paper) & Combined Grade:**

$$G_{\text{Written}} = \frac{\text{Marks Scored}}{\text{Total Marks}} \times 100$$

$$G_{\text{Final}} = G_{\text{MCQ}}\left(\frac{R_{\text{MCQ}}}{100}\right) + G_{\text{Written}}\left(\frac{R_{\text{Written}}}{100}\right)$$

*(Default retake weights are 76% for CA-style and 60% for static; both and the pass threshold can be changed in Settings.)*

---

## Features

- **MCQ (Computer)** tab with CA-style (`76%`), static 5-option (`60%`), and partial retake modules
- **Written (Paper)** tab with direct mark entry or an optional question-by-question counter
- **Target Grade** tab to calculate what you need on the MCQ or Written section to hit a target %
- Custom **MCQ / Written weight ratio** (presets or auto-balancing inputs)
- Mistake-count checks, step-by-step **Breakdown** view, and **Copy Summary** button
- **Settings** (pass threshold & retake weights) and **Dark Mode** saved in `localStorage`

---

## Usage

1. Open https://weroxin.github.io/SABIS-Periodic-AMS-Exam-Grade-Approximator/ in a browser
2. In **MCQ (Computer)**, enter **Total Questions (Q)**, **Initial Mistakes (M)**, **Fixed CA-Style (W)**, and **Fixed Static (S)**
3. Add **Partial Questions** (`PQ`, `BCR`, `ACR`) if applicable (keep them out of `W`, and include them in `M`)
4. In **Written (Paper)**, enter **Total Paper Marks** and **Marks Scored** (or add individual questions)
5. Set the **MCQ / Written ratio** to see your combined grade, or switch to **Target Grade** to see what score you need

---

## License

This project uses **[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)**:  

- Others can **fork or share** the repository  
- **Cannot sell or reuse the formula**  
- **Cannot modify the formula**  
- Must provide **credit** to the original author

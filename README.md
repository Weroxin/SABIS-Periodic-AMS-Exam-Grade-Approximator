# SABIS Periodic/AMS/Exam Grade Approximator

**SABIS Periodic/AMS/Exam Grade Approximator** is a web tool to estimate your exam grade based on computer MCQ mistakes, retakes, paper written marks, and section weightings.

---

## General Formula

**MCQ (Computer):**

$$G_{\text{MCQ}} = \frac{100}{Q}(Q - M) + \frac{100}{Q}\left(\frac{76}{100}\right)W + \frac{100}{Q}\left(\frac{60}{100}\right)S + \sum_{i=1}^{TP} \left[\frac{100}{Q}\left(\frac{\text{BCR}_i}{\text{PQ}_i}\right) + \frac{100}{Q}\left(\frac{76}{100}\right)\left(\frac{\text{ACR}_i}{\text{PQ}_i}\right)\right]$$

**Written (Paper) & Combined Grade:**

$$G_{\text{Written}} = \frac{\text{Marks Scored}}{\text{Total Marks}} \times 100$$

$$G_{\text{Final}} = G_{\text{MCQ}}\left(\frac{R_{\text{MCQ}}}{100}\right) + G_{\text{Written}}\left(\frac{R_{\text{Written}}}{100}\right)$$

---

## Features

- Separate **MCQ (Computer)** and **Written (Paper)** tabs
- Supports **CA-style (76%)**, **Static 5-option (60%)**, and **Partial** retake weights
- Custom **MCQ / Written ratio** (auto-balances to 100%)
- Live calculation with mistake-count warnings
- Breakdown view showing each calculation step

---

## Usage

1. Open https://weroxin.github.io/SABIS-Periodic-AMS-Exam-Grade-Approximator/ in a browser
2. In the **MCQ (Computer)** tab, enter **Total Questions (Q)**, **Initial Mistakes (M)**, **Fixed CA-Style (W)**, and **Fixed Static (S)**
3. Add **Partial Questions** (`PQ`, `BCR`, `ACR`) if needed (do not include these in `W`, but make sure they are counted in `M`)
4. Switch to the **Written (Paper)** tab and enter **Total Paper Marks** and **Marks Scored**
5. Set the **MCQ / Written weight ratio** (or pick a preset like `60/40` or `100% MCQ Only`) to get your combined grade

---

## License

This project uses **[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)**:  

- Others can **fork or share** the repository  
- **Cannot sell or reuse the formula**  
- **Cannot modify the formula**  
- Must provide **credit** to the original author

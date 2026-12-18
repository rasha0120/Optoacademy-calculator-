# 👁️ Optometry Clinical Calculators · Part 1

A free, single-page web app with the everyday calculations optometrists and optometry students use, built by **Optoacademy**.

Open it on a phone or computer, type your values, and see the result with the **working shown step by step**, so you can check it against your own device. There is no server, no sign-up and no database: everything is calculated in your browser, and **nothing you type is stored or sent anywhere**.

---

## 📸 Screenshots

| Phone | Desktop |
|---|---|
| ![IOL power on a phone](images/iol-phone.png) | ![Spherical equivalent on desktop](images/spherical-equivalent-desktop.png) |

---

## 🚀 Calculators

| Tab | What it does |
|---|---|
| **Spherical equivalent** | SE of a prescription, plus the same prescription transposed to the opposite cylinder form |
| **Astigmatism** | Power-vector components M, J0, J45 and blur strength B, with with-the-rule / against-the-rule / oblique type |
| **Corneal power** | Power from radius of curvature; mean K and corneal cylinder from K1 and K2 |
| **IOL (SRK)** | IOL power by SRK and SRK II, with a warning outside the 22–24.5 mm axial-length range |
| **IOP / CCT** | Intraocular pressure corrected for central corneal thickness |
| **MOPP** | Mean ocular perfusion pressure from blood pressure and IOP |
| **Visual acuity** | Convert between Snellen (6/x and 20/x), decimal and logMAR |

Also included:

- Results update as you type, with the formula and your values filled in
- Plain-language messages for empty, non-numeric or out-of-range values
- Arabic-Indic digits and the Arabic decimal mark are accepted
- A **±** button for negative values on phone keypads
- **Copy result** button that copies the inputs and results as text for a note or message
- Conventions you can change under *Settings*: keratometric index, IOP correction factor, reference corneal thickness
- Works on phones from 360 px wide

---

## 🧮 Formulas

| Calculation | Formula |
|---|---|
| Spherical equivalent | `SE = Sphere + Cylinder ÷ 2` |
| Transposition | `Sphere′ = S + C`, `Cylinder′ = −C`, `Axis′ = axis ± 90°` |
| Power vectors | `M = SE`, `J0 = −(C÷2)·cos(2·axis)`, `J45 = −(C÷2)·sin(2·axis)`, `B = √(M² + J0² + J45²)` |
| Corneal power | `K = (n − 1) ÷ r`, default `n = 1.3375`, so `K = 337.5 ÷ r(mm)` |
| Mean K / cylinder | `(K1 + K2) ÷ 2`, cylinder = `abs(K2 − K1)` |
| SRK | `P = A − 2.5·L − 0.9·K` |
| SRK II | `A₁ = A + adjustment` (L < 20: +3, 20–21: +2, 21–22: +1, 22–24.5: 0, > 24.5: −0.5), then `P = A₁ − 2.5·L − 0.9·K` |
| Corrected IOP | `IOP − (CCT − 545) ÷ 10 × f`, default `f = 0.5 mmHg per 10 µm` |
| MAP and MOPP | `MAP = DBP + (SBP − DBP) ÷ 3`, `MOPP = ⅔·MAP − IOP` |
| Visual acuity | `logMAR = log10(D ÷ N)`, `decimal = N ÷ D` |

### Worked examples (checked against the page)

| Input | Result |
|---|---|
| Sphere −2.00, cylinder −1.00 | SE −2.50 D |
| Radius 7.80 mm | 43.27 D |
| A 118.4, axial length 23.5 mm, K 43.5 D | 20.50 D (SRK and SRK II) |
| IOP 20, CCT 600 µm | 17.25 mmHg |
| SBP 130, DBP 80, IOP 18 | MAP 96.67, MOPP 46.44 mmHg |
| 6/12 | logMAR 0.30, decimal 0.50, 20/40 |

---

## ⚠️ Limits you should know

- **Educational and decision-support tool.** It does not replace clinical judgment or the output of your biometer, keratometer or other device. Verify every value before acting on it.
- **SRK is a regression formula** and is least reliable in very short or very long eyes. For those, use SRK/T, Hoffer Q, Haigis or Barrett, which are **not** included here.
- **IOP correction for corneal thickness has no universally accepted formula.** Published factors differ (roughly 0.2–0.7 mmHg per 10 µm), so the result is an estimate.
- **MOPP:** low perfusion pressure is an associated risk factor in the literature. The page does not give a threshold for action.
- Counting fingers, hand motion and light perception have no Snellen fraction, so the visual acuity tab does not convert them.

---

## 🖥️ Run it

**On your computer:** download this folder and double-click `index.html`. It opens in your browser. An internet connection is only needed for the Google Fonts (Cairo, Playfair Display, IBM Plex Mono); the page still works without it, using default fonts.

---

## 🌐 Publish it with GitHub Pages (free)

1. Create a new repository on GitHub and upload `index.html`, `README.md` and the `images/` folder.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`. Use that link in posts.

---

## 📂 Structure

```
optometry-calculators/
├── index.html      # the whole app: markup, styles, calculators, logo and badge
├── README.md
└── images/
    ├── iol-phone.png
    └── spherical-equivalent-desktop.png
```

---

## 📬 Contact

**Optometrist: Rasha Hassan** · Optoacademy · Optomastery Academy

- Facebook: https://www.facebook.com/share/1FFgnuEC9p/
- Instagram: https://www.instagram.com/rashamakhlouf2026
- LinkedIn: https://tinyurl.com/RashaLinkedIn
- Optomastery: https://tinyurl.com/Optomastery
- E-mail: optoacadmy@gmail.com

---

## 📜 License

No license has been chosen yet, so by default all rights are reserved. If you want others to reuse the code, add a `LICENSE` file (for example MIT) and update this section.

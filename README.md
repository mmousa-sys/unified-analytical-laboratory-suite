## 🛠️ Development

Compress the embedded apps with Node.js:

```sh
node tools/compress-apps.mjs Lab_Technician_Suite_Offline.html
```

The top-bar language selector sends `{ type: "uals:setLang", lang }` to the active embedded app with `postMessage`. Apps may also expose `setLang(lang)` or `setLanguage(lang)`, or provide a `#langSelect` control for the suite to update.

The 3D guide supports Arabic and English; selecting German uses its English interface. HPLC retains its existing language behavior.

The essential-oil GC-MS resources include the supplied SOP v4.0 at `gcms-essential-oil-sop-v4.html` and its editable oven/KRI simulator at `gcms-method-simulator.html`. Both pages provide Arabic, English, and German guidance; the published SOP text remains in English.

The site also includes the supplied measurement uncertainty calculator v12.0.0 and Chemistry Lab Technician Assistant versions 12.1.0 and 12.2.0 as standalone HTML tools. They are linked from the multilingual home-page toolkit and available from the `suite.html` application navigation. The two assistant versions are kept separate.

The online `suite.html` and portable `Lab_Technician_Suite_Offline.html` now follow the supplied 20 November 2026 UALS edition. It embeds all eight modules, including the uncertainty calculator and both Chemistry Lab Technician Assistant versions. The offline ZIP retains the related presentation PDFs and overview video alongside the updated HTML application.

## Entry point, mobile layout, and scientific scope

The GitHub Pages root (`index.html`) redirects to `suite.html`, preserving the selected language and URL fragment. The online and offline suite shells must stay in sync. Their application frame and loading overlay use the measured top-bar height so wrapped navigation does not clip the tool viewport on mobile. Keep viewport metadata zoomable; do not add `maximum-scale=1` or `user-scalable=no`.

The suite's About and references area and each tool's in-app documentation are the source of truth for citations, method versions, and limitations. The 3D GC-MS guide teaches the older SOP v3 (May 2026); its linked DOI is for the updated SOP v4.0. That distinction is stated on the guide so users do not mistake its v3 example settings for the current v4 method. These browser tools are educational and bench-support resources, not a substitute for local verification, validation, accredited procedures, or instrument-specific safety controls.

The embedded HPLC tool reports screening calculations, not a validation decision. Its example is based on Abualhasan et al., *International Journal of Analytical Chemistry* (2026), [DOI 10.1155/ianc/6287324](https://doi.org/10.1155/ianc/6287324). Some linearity points are reconstructed to reproduce the paper's reported equations and R² values rather than using its raw observations. Its fixed example limits must be checked against the approved method protocol. The retention-time ANOVA has no within-cell replication, so its F tests are exploratory and rely on an additivity assumption. Missing or invalid required inputs produce an incomplete result, and a passing report alone does not establish method validation.

## Measurement-uncertainty reference

The uncertainty calculator includes the supplied EURACHEM/CITAC QUAM:2012.P1 reference and an in-app reference library for the four-step process, distribution conversions, reporting rules, cause-and-effect analysis, and Appendix A examples. Worked example A7 (lead in water by double isotope-dilution ICP-MS) is available with a loadable simplified budget. The complete PDF is `QUAM2012_P1.pdf` and is also retained in the offline ZIP package.

The uncertainty calculator also includes a loadable normal-phase HPLC aromatic-hydrocarbon example based on Tomić et al. (2012), “Estimating measurement uncertainty in high-performance liquid chromatography methods.” It shows preparation, calibration, and repeatability components, with abbreviations and the result `(22.43 ± 0.60) g/100 g, k = 2` for mono-aromatics. The supplied PDF is `Estimating_measurement_uncertainty_in_high-performance_liquid_chromatography_methods.pdf`.

The uncertainty page now includes practical standard-solution and gravimetric-volume calibration examples, a VAM terminology guide, and direct links to the supplied VAM uncertainty introduction and EURAMET cg-19 volume-calibration guide. A dedicated `download.html` page provides the ZIP, standalone HTML, and source-download options.

The calculator's step-by-step results show each Welch–Satterthwaite denominator term, the numerator and sum, and a worked numeric illustration for `u_c = 1.266 × 10⁻³` and `ν_eff = 21.6`. The t-based coverage-factor option supports 68%, 95%, and 99% two-sided coverage and conservatively uses the next lower tabulated degrees of freedom. Fixed `k` values are identified as not being adjusted by the confidence selector.

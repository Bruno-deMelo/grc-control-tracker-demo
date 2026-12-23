# GRC & Compliance Control Testing Tracker (ISO 27001 / SOC 2 Readiness)

A zero-dependency, single-file interactive GRC dashboard built with pure HTML5, CSS3, and Vanilla JavaScript. Designed to track control testing readiness, visualize residual risk, and simulate remediation scenarios completely offline.

🔗 **[Live Interactive Demo (GitHub Pages)](https://bruno-demelo.github.io/grc-control-tracker-demo/)**

---

### 🎯 Key Capabilities
* **Custom Vanilla SVG Analytics:** Pure SVG horizontal stacked bar chart (domain compliance breakdown) and interactive 4×4 Residual Risk Matrix (Likelihood × Impact) with dynamic hover tooltips—zero external charting libraries.
* **Multi-Dimensional Cross-Filtering & Severity Totals:** Clicking any domain pill, SVG bar segment, or risk matrix cell—or combining the **Severity**, **Status**, and **Search** controls—dynamically filters the Control Testing Register and updates real-time severity counts (`Critical`, `High`, `Medium`, `Low`).
* **What-If Remediation Simulator:** One-click scenario toggle previews projected readiness scores and residual risk reduction if all `High` and `Critical` failed controls are remediated.
* **Offline State Persistence (`localStorage`):** Inline status dropdowns (`Passed`, `In Remediation`, `Failed`, `Not Tested`) and auditor evidence notes persist automatically in the browser without requiring a backend database.
* **Executive Audit Handoff Export:** Generates a formatted plain-text executive summary (Readiness %, Open High/Critical Findings, Estimated Remediation Hours) directly to the clipboard.

---

### 🛠️ Technical Architecture & Security Design
* **Zero External Dependencies:** 100% self-contained single `index.html` file. Eliminates supply-chain risk from third-party CDNs and allows secure air-gapped execution on corporate workstations.
* **Configurable Data Layer:** All domain categories, framework badges, and control objectives are decoupled inside a top-level `DASHBOARD_CONFIG` object for rapid adaptation to ISO 27001, SOC 2, LGPD, or internal audit checklists.

---

### 🚀 Quick Start
1. Clone this repository or download `index.html`.
2. Double-click `index.html` to open it in any modern web browser—no build tools, package managers, or local servers required.

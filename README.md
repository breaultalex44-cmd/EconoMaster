# EconoMaster 🚀

**EconoMaster (v5.5)** is an interactive web-based sovereign economic, trade, and defense engine. Explore, analyze, and simulate macroeconomic concepts, monetary levers, dynamic international trade agreements, national defense outlays, multilateral associations, and strategic sovereign policies—with a primary focus on Canada's role in the global economy[cite: 3].

🔗 **Live Website:** <https://breaultalex44-cmd.github.io/EconoMaster/>

---

## 📌 Engine Capabilities & Core Features

- **Executive Dashboard & Cabinet Advisory Board:** Tracks 8 core macroeconomic KPIs—Real GDP ($ CAD), CPI Inflation, Unemployment, BoC Rate & Bond Spread, Debt-to-GDP/Surplus, CAD/USD Exchange Rate, Trade Balance, and Voter Approval—paired with a 3-panel Canadian Sovereign Cabinet Advisory Board covering fiscal levers, FTAs, and DND deterrence[cite: 3].
- **Dynamic Financial Spreadsheet & Account Balance Engine:** A dedicated ledger tracking quarterly earnings (revenue), total spending, quarterly budget deficits, structural deficits, accrued structural interest, and net account balance (starting at **$1,000.0B**), displaying rolling annual summaries and up to 16 quarters of history[cite: 3]:
  - **Budget Deficit:** Tracks quarterly spending increases against baselines over the course of a year[cite: 3].
  - **Structural Deficit (2-Year Rule):** Any specific funding or defense spending item that increases and is not reduced after **2 full years (8 quarters)** permanently shifts into the Structural Deficit[cite: 3]. Operating surpluses gradually pay down existing structural deficits[cite: 3].
  - **Compounding Structural Interest:** Unpaid structural deficits accrue **15% interest per quarter** as a base rate, with an additional **+7% added to the quarterly interest rate every 2 years (8 quarters)** (capped at 60% per quarter)[cite: 3].
- **Dynamic Sovereign Policy & Monetary Engine:** Fine-tune baseline tax and monetary controls (PIT, CIT, GST/HST, carbon pricing, Bank of Canada overnight rate, reserve ratio, capital gains inclusion) alongside **10 configurable sovereign metrics**—including property tax assessment base, federal infrastructure multiplier, clean energy investment tax credit, resource royalty surcharge, wealth tax, bank transactions levy, import tariff surcharge base, labor union bargaining power index, federal R&D innovation rebate, and FDI capital incentive rate[cite: 3].
- **Public Services & Appropriations:** Manage quarterly federal funding across 9 public service pillars (healthcare, education, research & AI grants, policing, transport, environment, housing, veterans affairs, and childcare)[cite: 3].
- **15 Canadian Key Industries, Dynamic FTAs & AI Negotiator:** Live modeling of 15 sectors (Oil/Gas/Mining, Automotive/Heavy Mfg, Tech/AI/Software, Real Estate/Construction, Agriculture/Food, Banking/Finance, Aerospace/Defense, Forestry, Pharma/Biotech, Clean Energy, Telecom, Tourism, Fisheries, Shipping/Rail/Logistics, and Chemicals/Plastics) with custom tariffs, export taxes, subsidies, and price benchmarks[cite: 3]. Includes **11 bilateral/regional FTAs** with diplomatic "Request to Sign" ratification rolls and an **AI-powered live negotiation engine**[cite: 3].
- **UN & Multilateral Associations (10 Bodies):** Manage membership funding and alignment across bodies such as the UN Core Budget, UN Climate Adaptation Fund, WHO, NATO, WEF, Commonwealth, WTO, Arctic Council, IEA, and Global AI & Cyber Security Coalition[cite: 3].
- **Department of National Defence (DND) Matrix:** Adjust personnel quotas, reserves, cyber warfare, aerospace, naval/Arctic patrols, and NORAD radar infrastructure, direct domestic production of guided interceptors and hypersonic/cruise munitions, run Joint Staff readiness audits, and toggle **Non-Proliferation Treaty (NPT)** compliance[cite: 3].
- **Classified Sovereign Nuclear Program Console & Canvas Sequence:** Multi-stage nuclear deterrent program featuring a 6-quarter feasibility analysis, a $1.5B/quarter cabinet funding decision sheet, 12-quarter warhead fabrication, a stockpile UI (**3× Tactical W80-4**, **2× Thermonuclear B83**, and **1× Doomsday Salted Cobalt-60**) with warhead dismantlement options, and a 10-second interactive HTML5 Canvas launch/detonation sequence (complete with screen shake, shrapnel, glass-crack effects, mushroom cloud, and emergency abort controls) that triggers severe economic and diplomatic fallout upon detonation[cite: 3].
- **Fail Conditions & Game Over Mechanics:**
  - **Political Collapse:** Remaining at **0% voter approval for 4 consecutive quarters** triggers legislative deadlock, dissolution of parliament, and a Game Over screen[cite: 3].
  - **Sovereign Bankruptcy:** Allowing the net account balance to plummet to **-$5,000.0B** or the structural deficit to reach **$2,500.0B** triggers an immediate forced bankruptcy restart[cite: 3].
- **Controlled Remembering & Portable Thumb Tab System:** Automatic state persistence via `localStorage` (`econmaster_save_v55`) on quarter advances, alongside the **"I want to cut the line"** button in the footer that unlocks JSON save file export, import, and forced memory reset[cite: 3].
- **Live Visual Analytics, PWA Support & Press Ledger:** Integrated Chart.js visualizations tracking GDP growth, CPI inflation, bond yields, and debt-to-GDP ratios, paired with a real-time financial and geopolitical event ledger, animated loading screen, and mobile-ready PWA metadata (`manifest.json`)[cite: 3].

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, Modern JavaScript (ES6+), HTML5 Canvas, Chart.js, FontAwesome 6, Google Fonts (`Inter`)[cite: 3]
- **Styling:** Tailwind CSS (via CDN)[cite: 3]
- **Persistence:** Browser `localStorage` (`econmaster_save_v55`) & Portable JSON Save/Load[cite: 3]
- **Architecture:** Portable Single-File Progressive Web Application (`index.html` + `manifest.json`)[cite: 3]
- **Deployment:** GitHub Pages

---

## 🚀 Getting Started

To run EconoMaster locally on your machine, follow these steps:

### Prerequisites

You only need a modern web browser (Chrome, Firefox, Edge, Safari) and Git installed.

### Installation & Launch

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/breaultalex44-cmd/EconoMaster.git](https://github.com/breaultalex44-cmd/EconoMaster.git)

```

2. **Navigate to the project directory:**
```bash
cd EconoMaster

```


3. **Open the project:**
Simply double-click `index.html` in your web browser, or launch a quick local server using Python:
```bash
python -m http.server 8000

```


Then navigate to `http://localhost:8000` in your browser.

---

## 📁 Repository Structure

```text
EconoMaster/
├── index.html          # Complete Single-File EconoMaster Engine v5.5 (HTML, CSS & JS)
├── manifest.json       # PWA Manifest Configuration
├── README.md           # Project Documentation
└── LICENSE             # MIT License

```

---

## 🤝 Contributing

Contributions, feature suggestions, and balance tweaks are welcome!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## ✉️ Contact & Links

* **Author:** [breaultalex44-cmd](https://github.com/breaultalex44-cmd)
* **Project Link:** [https://github.com/breaultalex44-cmd/EconoMaster](https://github.com/breaultalex44-cmd/EconoMaster)
* **Live Demo:** [https://breaultalex44-cmd.github.io/EconoMaster/](https://breaultalex44-cmd.github.io/EconoMaster/)

```

```

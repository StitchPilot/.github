
# StitchPilot
> Open hardware sewing controllers and tools — reviving robust vintage machines and enhancing modern ones.

StitchPilot is a community‑driven initiative to modernize sewing with open hardware and open‑source firmware. We design smart pedals, control hubs, and sensor interfaces that retrofit existing machines—especially durable domestic/vintage models whose stock motors or pedals feel too “brutal”—for a smoother, safer, and more customizable experience.

---

## 🚀 Flagship projects

- SASHI — open hardware pedal/controller (permissive copyleft)  
  • Hardware: CERN‑OHL‑W v2.0 • Firmware: MIT OR Apache‑2.0 • Docs: CC BY 4.0  
  • Goal: broad adoption, easy integration, natural ergonomic “feel”.  
  Repo: https://github.com/StitchPilot/sashi

- HAKANA — strong‑copyleft variant (reciprocity for pro/industrial use)  
  • Hardware: CERN‑OHL‑S v2.0 • Firmware: MIT OR Apache‑2.0 • Docs: CC BY 4.0  
  Repo: https://github.com/StitchPilot/hakana

Org meta and templates (shared docs, issue/PR templates, CI examples):  
https://github.com/StitchPilot/meta

---

## 🧭 Vision & Principles

- Open by default: schematics, PCB layouts, firmware, and docs to learn, reuse, and contribute.
- Safety first: proper HV/LV isolation practices, EMI filtering, protections, and clear documentation.
- User experience: fine‑tunable profiles and curves, soft transitions, real‑time logs.
- Longevity and circularity: revive durable domestic/vintage machines whose stock motors or pedals feel harsh; prefer repairable designs and standard parts.
- Reproducibility: BOMs, KiCad sources, minimal toolchains, and deterministic builds where possible.

---

## 📦 Licensing (summary)

- Hardware (SASHI): CERN‑OHL‑W‑2.0  
- Hardware (HAKANA): CERN‑OHL‑S‑2.0  
- Firmware (all): MIT OR Apache‑2.0  
- Docs/Images: CC BY 4.0

SPDX (recommended headers):
- Firmware: SPDX-License-Identifier: MIT OR Apache-2.0
- Hardware SASHI: SPDX-License-Identifier: CERN-OHL-W-2.0
- Hardware HAKANA: SPDX-License-Identifier: CERN-OHL-S-2.0
- Docs: SPDX-License-Identifier: CC-BY-4.0

Trademarks: “StitchPilot” and product names/logos may be protected; trademark rights are separate from open licenses.

---

## 🧰 What we build

- Hardware: open pedal/driver boards, sensor add‑ons, KiCad schematics, BOMs.
- Firmware: low‑latency control loops for RP2040/ESP32C6, USB/UART protocol.
- Tools: scripts, test harnesses, simple bridges/GUI.
- Docs: specs, assembly guides, safety notes, design reviews.

---

## 🧵 Vintage Revival Initiative

- Goals: make older domestic machines pleasant and safe to use with modern soft‑control.  
- What we provide: retrofit guides, safety checklists, curve presets, and reference wiring for common domestic universal‑motor setups (EU 230 V).  
- Features we target: soft‑start, low‑RPM torque stability, configurable curves, calibrated min/max, optional brake/ramp‑down.  
- Compatibility: begin with simple pedal‑driven domestic machines; contributions welcome for additional models/mechanisms.  
- Safety: enforce mains isolation, correct fusing and EMI filtering, proper strain relief, and enclosure integrity.

---

## ❓ Why it matters

- Ergonomics: soft‑start and smooth response enable controlled low‑speed stitching—no sudden “kick.”
- Longevity: keep robust domestic/vintage machines out of landfills; document repairs and safe retrofits.
- Sustainability: prioritize off‑the‑shelf components, reusability, and clear build/repair guides.

---

## ⏩ Getting started

- Choose a project (SASHI or HAKANA) and follow its README.
- Recommended stack: VS Code + PlatformIO; Git over SSH.

Quick clone:
```bash
git clone git@github.com:StitchPilot/sashi.git
git clone git@github.com:StitchPilot/hakana.git
```

Hardware prototyping: see each repo’s /hardware and /docs folders (KiCad, wiring, assembly and test guides).

---

## 🤝 Contributing

We welcome issues, PRs, and design reviews.

- Start by reading the project README and opening an issue to discuss your idea.
- Keep PRs small, focused, and tested. Include notes on safety where relevant.
- Useful files per repo: CONTRIBUTING.md, CODE_OF_CONDUCT.md, SECURITY.md, CODEOWNERS.
- Attribution: add yourself to NOTICE/AUTHORS; keep SPDX headers intact.

Good first contributions:
- Advanced PID or custom control curves
- BLE/Wi‑Fi bridges and web UI
- EMC pre‑compliance and noise reduction
- Test coverage and CI improvements
- OSHWA registration prep
- Vintage Revival: reference wiring, curve tuning, safety photos/checklists

---

## 🛡️ Safety & compliance

- Projects may interface with mains power (AC) and moving parts. Never work live; follow local regulations; use protections (fuse, MOV/varistor, EMI filter).
- Vintage machines may lack modern protections; verify insulation, wiring condition, and earthing before any retrofit.
- Designs are provided “as‑is.” You are responsible for integration and compliance (e.g., EMC/LVD/RED, RoHS, WEEE as applicable).
- We document best practices and encourage community design reviews.

---

## 🗺️ Roadmap (high level)

- Q4 2025: validate prototypes; curate curve presets; publish Vintage Revival reference wiring (EU 230 V domestic machines) and assembly docs.
- Q1 2026: OSHWA (if relevant), end‑user guides, maker kits, long‑run reliability tests.
- Ongoing: ergonomics, safety states, EMI/noise, multi‑platform support (RP2040/ESP32).

Track details via issues, milestones, and project boards in each repo.

---

## 🧑‍⚖️ Governance & process

- Discussion and decisions happen openly in Issues/Discussions.
- RFCs: open an issue with label rfc and a concise proposal (motivation, alternatives, risks).
- Maintainers: listed in CODEOWNERS per repo. Reviews required for changes affecting safety or interfaces.
- Security: report privately via the Security tab of the affected repo.

---

## 🎨 Branding

- Use the name “StitchPilot” and project names in accordance with trademark guidelines.
- If you create derivatives, clearly indicate modifications and do not imply endorsement.

---

## 🙏 Credits

- Maintainer: Nicolas Grondin  
- Community and open‑source contributors  
- AI co‑assistance: see docs/AI_Contribution.md (“AI‑CoStitched” ethos)
![Static Badge](https://img.shields.io/badge/AI--Assisted-Fully-brightgreen)

# CLAUDE.md — Remit-X-Matrix Architecture & RCM Guardrails

## 1. Project Stack & Directory Architecture
- **Stack:** Vue 3 (Composition API) + TypeScript + Plain Obsidian CSS + Vite.
- **Live Deployment:** `remit-x-matrix-one.vercel.app`
- **Core Modules:**
  - `src/utils/ediParserCore.ts` — Pure TypeScript algorithmic EDI 835 parser & reconciliation engine (zero UI dependencies).
  - `src/assets/carcDictionary.json` — Master lookup database for HIPAA CARC/RARC reason codes.
  - `src/App.vue` — Obsidian dark-mode workstation UI and reactive ledger renderer.

## 2. Security & HIPAA Compliance Rules (Non-Negotiable)
- **100% Client-Side Transient Memory:** All EDI 835 parsing must run strictly in browser memory inside `ediParserCore.ts`.
- **Zero PHI Persistence:** Never add backend API calls, third-party analytics, or `localStorage`/`sessionStorage` caching for claim payloads. Clicking Reset must clear all reactive state immediately.

## 3. ASC X12 835 (5010 & 008060) Parsing Rules
- **Dynamic Delimiter Detection:** Auto-detect `*`, `|`, or `^` element delimiters without manual user configuration.
- **Dual-Version Support:** Parse 9-element `5010` CLP segments and 11-element `008060` segments (including trailing EVV metadata).
- **Multi-Claim Loop Isolation:** Each `CLP` segment must instantiate an isolated claim report object in `ediParserCore.ts` so multi-claim batches never overwrite prior claim state.
- **Negative Adjustment Preservation:** Sanitize numeric strings using `/[^0-9.-]/g` so negative values (such as `CO-225` late-payment interest additions) calculate accurately.

## 4. Universal Real-Time Reconciliation Guard
- **Penny-Accurate Audit Loop:** Every parsed claim must verify `Billed (CLP03) = Paid (CLP04) + Patient Responsibility (CLP05) + Non-PR Adjustments`.
- **Discrepancy Alert:** Any variance exceeding `$0.01` must trigger the high-visibility **Red Conformance Discrepancy Banner** in `App.vue`.

## 5. Smart Billing Directive Rules
Map adjustment group codes in `App.vue` to three explicit operational triage lanes:
- **`PI` (Payer Initiated Reduction):** Red alert — block patient billing and route to Prior-Authorization Appeal lane.
- **`PR` (Patient Responsibility):** Blue alert — verify fiscal liability and authorize itemized patient balance statements.
- **`CO` (Contractual Obligation):** Amber alert — block balance-billing per fee schedule and instruct contractual write-off.

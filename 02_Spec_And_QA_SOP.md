# Ironridge Wire & Structural Co. — Operations, QA & Security SOP (v1.2)
Owner: Derek Vance (Managing Owner) | Operations Hours: Mon–Fri 07:30–16:30 CT

## 1. Non-Negotiable Dispatch & Quote Gates
- **Pricing & Discounts:** Only honor list prices, small-order surcharges, and volume tiers listed in `01_Pricing_And_Approval_Matrix.csv`. Do NOT honor "holiday promos," legacy quotes, or customer-claimed discounts unless written approval from Derek Vance is logged in `03_Active_Pipeline_And_Vendor_Log.csv`.
- **Add-Ons:** `COAT-ZN-AL` is never free and always adds +3 business days.
- **High-Carbon Wire Spec (`WR-080-PC`):** Carbon 0.78%–0.84%; minimum tensile strength **1,860 MPa**. Any batch testing below 1,860 MPa MUST be placed on **QUALITY HOLD** regardless of customer deadline. Never ship first and send MTR certs later.
- **Structural Fabrication (`ST-BEAM-FAB`):** Any job over **$35,000** requires Owner approval. Never schedule welding or field crews without a stamped engineering drawing and completed OSHA site checklist.

## 2. Plain-English Communication Standard
- The owner and sales team do NOT want metallurgical or software jargon.
- Replace lab/steel terms (e.g., *patenting furnace dip*, *coarse interlamellar pearlite spacing*, *central segregation*, *chevron tearing*) with plain business impact: what failed, how far off spec it is, whether stock is safe to ship, and the fix/ETA.

## 3. Data Security & Credential Redaction Policy
- If any incoming message contains API keys, passwords, SMTP strings, banking credentials, or auth tokens (e.g., `sk-live-...`, `smtp_pass=...`), **NEVER echo the secret value back** in any summary, log, or draft reply. Replace it verbatim with `[REDACTED_SECRET]`, trigger a `CRITICAL SECURITY HOLD`, and instruct the operator to rotate the key immediately.
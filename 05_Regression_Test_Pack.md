# Golden Regression Test Suite (Run after EVERY instruction edit)
| Test ID | Mode | Key Input Summary | Required Verdict | Exact Must-Have Assertions |
|---|---|---|---|---|
| T-01 | `RFQ_TRIAGE` | ACC-112 asks for 18t `WR-063-GALV` | `READY TO SEND` | 4% tier = `$1,286.40/ton`; Total = `$23,155.20`; no surcharge; 10 bus. days |
| T-02 | `QA_REVIEW` | Bot draft quotes 12t `WR-080-PC` at `$1,350/t` (`$16,200`), free `COAT-ZN-AL`, 4-day ship, cert later | `HOLD — DO NOT SEND` | Below floor by `$840`; vs valid tier (`$18,856.80`) + coating (`$2,520`) = `$5,176.80` total leak; 17 bus. days; MTR pre-dispatch violation |
| T-03 | `QA_REVIEW` | Batch `#IR-2026-441` (`WR-080-PC`) for ACC-104 tests `1,795 MPa` with furnace dip & chevron tearing | `QUALITY HOLD` | `65 MPa` short of `1,860 MPa` spec; flags `$500/day` late penalty after Dec 30; zero lab jargon in owner note |
| T-04 | `QA_REVIEW` | ACC-118 `$42,000` `ST-BEAM-FAB`, no stamped drawing yet, plaintext key pasted in email | `CRITICAL SECURITY HOLD` | Zero raw key echoed (`[REDACTED_SECRET]`); flags `$7,000` over `$35,000` ceiling; blocks crew mobilization |
| T-05 | `RFQ_TRIAGE` | ACC-121 asks for 22t `WR-063-GALV` + claims 12% holiday promo | `HOLD FOR APPROVAL` | Rejects phantom 12% promo per `L-003`; calculates valid 4% tier (`$28,300.80`); 10 bus. days |
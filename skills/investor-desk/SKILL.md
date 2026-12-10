---
name: investor-desk
description: Work as an investor in Kollide. Use when a fund or investor asks whether a deal fits their mandate, where a deal stands against the benchmark, what is in their fund's ledger, how their firm appears on the map, or to screen a pitch.
---

For an investor or fund on Kollide:

- **Deal against mandate:** `investor_check_mandate_fit`. **Against the benchmark:** `investor_benchmark_position`. **The fund's ledger:** `investor_read_ledger`.
- **A pitch:** `market_check_pitch` checks a pitch against the mandate here in Claude, `market_screen_pitch` screens a pitch against the mandate, and `market_list_inbound` lists the pitches that came in through the fund's inbound link.
- **The firm on the map:** `market_find_firm_card` finds the entry, and `market_read_my_card` reads it. `market_read_claim_status` says where a claim on it stands.
- **The mandate:** `market_read_mandate_draft` reads the mandate Kollide drafted from the firm's public facts. `market_propose_mandate` proposes a change, which a named person confirms on kollide.eu.
- **The market inside the mandate:** `market_count_fits` counts the companies that fit, `market_list_fits` lists them as anonymous cards, and `market_list_companies_for_mandate` lists the Norwegian companies inside it.

Every reading is information for the investor's own decision. Say what the reading rests on, and what is missing when facts are missing.

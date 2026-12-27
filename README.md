# B2B Contact-Data Growth Ideas + Executed Micro-Tool (Question 1 Deliverable)

Prepared by **Aditi Verma** (`B.Tech CSE '27`, UPES Dehradun | [github.com/AditiVerma-code](https://github.com/AditiVerma-code))

---

## Part A: 5 Ranked Growth Ideas for a B2B Contact-Data Tool (e.g., AeroLeads)

Ranked by **conversion intent x speed to ship with AI agents x compounding acquisition**:

1. **Interactive "Seat-Tax vs. Credit-Pool" Calculator + MCP Prompt Generator (High Intent Bottom-Funnel Tool)**
   - **Why #1:** Buyers comparing B2B contact tools hate per-seat pricing (`$49-$119/user/month`) when 5-15 SDRs share prospect lists. Turning `"Pay for contacts, not seats"` into a live interactive ROI calculator paired with a copyable Claude/Cursor MCP prospecting prompt turns high-intent comparison searchers (`/compare/aeroleads-vs-apollo`, `/tools`) directly into free-trial signups (`10 free credits`).
   - **Status:** **Executed below** in `index.html`.

2. **Programmatic "Claude / Cursor MCP GTM Recipes" Library (AI-Search & Developer Distribution)**
   - **Why #2:** AeroLeads already supports an MCP server for Claude, ChatGPT, and Cursor (`aeroleads.com/mcp-server`). Publishing 50 verticalized copy-paste MCP playbooks (e.g., `"Find Seed SaaS Founders in Bangalore"`, `"Count Series A RevOps Leaders Before Spending Credits"`) captures ChatGPT/Perplexity/Claude search referrals and community GitHub/Reddit shares.

3. **Zero-Friction Comparison Migration Audits (`CSV / Extension Export Checkers`)**
   - **Why #3:** Offer a lightweight upload-or-paste sample check where teams paste 10 sample LinkedIn URLs or domains (`without credit card`) to benchmark email/phone match rates and export CRM-ready formatting before switching from seat-locked tools.

4. **Free Micro-Tool Lead Magnets with Context-Aware Sign-Up Triggers (`/tools` Expansion)**
   - **Why #4:** Expand lightweight tools (Email Permutator, Cold-Email Spam/Deliverability Linter, ICP TAM Estimator) where the user gets immediate value in 1 click and sees `"Enrich these 25 matching titles live with 10 free credits"`.

5. **Outreach-Triggered Integration Tutorials for Niche GTM Stacks (HubSpot / Zoho / Freshsales)**
   - **Why #5:** Short step-by-step templates + webhook automation snippets targeting regional SMB/agency teams in India and US SMBs who find Salesforce stacks oversized.

---

## Part B: Exact Prompts Used with AI Coding Tools to Build Idea #1

Below is the exact iterative prompt chain used to design, build, and audit `index.html`:

### Prompt 1 — Research Positioning & Wedge Selection
> "Inspect AeroLeads' public product pages (`/tools`, `/mcp-server`, `/pricing`, `/compare/aeroleads-vs-apollo`) and identify the highest-leverage positioning wedge that turns passive visitors into free-credit signups without fabricating marketing metrics."

*Observed insight extracted:* AeroLeads differentiates on shared flat monthly credits without per-seat lock-in (`$49/mo` base vs `$49-$119/user/mo`, `1 credit` per contact email + `5 extra` when phone included, `10 free credits` to test) AND offers an MCP server (`Claude`, `ChatGPT`, `Cursor`) that counts matching profiles before spending credits.

### Prompt 2 — Build Single-File Interactive Free Micro-Tool (`index.html`)
> "Using vanilla HTML, CSS, and JavaScript in a single portable file (`index.html`), build a responsive interactive calculator titled `B2B "Seat-Tax" vs. Credit-Based Contact Data Calculator` that:
> 1) Takes sliders for Team Seats (`1-25`), Saved Contacts/Month (`500-20,000`), Direct Phone % (`0-100%`), Competitor Per-Seat Cost (`$49-$119`), plus Target Persona and Segment/Location inputs.
> 2) Computes exact credit load (`contacts + round(contacts * phonePct) * 5`), annual per-seat spend, illustrative flat credit-pool cost, break-even team size, and effective cost per contact.
> 3) Dynamically generates a cost-gated Claude / Cursor MCP prospecting prompt that runs a 0-credit preview count and stops for confirmation before saving contacts.
> 4) Includes working `Copy MCP Prompt` and `Download Breakdown CSV` buttons plus an explicit methodology disclaimer with no unverified metrics."

### Prompt 3 — Adversarial Bug & Truthfulness Review
> "Audit the generated `index.html` script for: (a) edge cases when sliders are at 1 seat or 100% phone lookup rate (ensure negative savings render cleanly rather than false positive savings), (b) accessible ARIA labels, (c) zero fabricated conversion guarantees or external tracking scripts, and verify JavaScript syntax cleanly."

# Leela Sai Venkat Vamupalli

**Data Analyst | HR Operations & HRIS | Applied AI**  
[LinkedIn](https://www.linkedin.com/in/sai-venkat-data-analyst-ai) · Hyderabad, India · Open to international remote, relocation and contract roles

I use SQL, Python and business intelligence to reconcile operational data, explain bottlenecks and build evidence-first workflows. My background spans HR analytics at Trigent Software and business reporting at AppSpace Innovation. **MBA in HR and Finance.** I am developing practical entry-level GenAI implementation skills.

## Three flagship projects

### 01 · [PeopleOps Sentinel](https://github.com/Leelasaivenkat/peopleops-sentinel) — HR operations and HRIS

**Can payroll reviewers detect exceptions before approval, without losing the audit trail?**

**[Try the live guest walkthrough →](https://leelasaivenkat.github.io/peopleops-sentinel/guest-demo.html)** · [Source and installation](https://github.com/Leelasaivenkat/peopleops-sentinel)

[![PeopleOps Sentinel computed reconciliation overview](assets/peopleops-preview.png)](https://leelasaivenkat.github.io/peopleops-sentinel/guest-demo.html)

A runnable five-file reconciliation and maker-checker workflow. A fictional population of 5,000 produces 122 controlled exceptions. Inspect a ₹65,000 payroll line for a former employee, propose a reviewed correction, obtain separate simulated reviewer approval, and export evidence with the originals preserved. **28 Python tests** passed. The public guest walkthrough was verified: proposal retains 122 flags; independent approval closes one and records the change.

Python · FastAPI · SQLite · Excel/CSV · effective-dated HR records · data quality · audit control

### 02 · [Pulse360](https://github.com/Leelasaivenkat/pulse360-business-intelligence) — data and business analytics

**Why did bookings and revenue fall even as visits grew 42.9%?**

**[Open the live dashboard →](https://leelasaivenkat.github.io/pulse360-business-intelligence/)** · [Source and native Power BI project](https://github.com/Leelasaivenkat/pulse360-business-intelligence/tree/main/powerbi)

[![Pulse360 computed executive summary](assets/pulse360-preview.png)](https://leelasaivenkat.github.io/pulse360-business-intelligence/)

A reproducible booking funnel from 139,776 synthetic events. SQL and an independent Python reducer agree across 576 analytical cells; acceptance declines from 84.4% to 58.3%, making it the key bottleneck. Explore five dashboard pages, capacity sensitivity and CSV export. **23 Python tests and 2,500 filtered dashboard rendering combinations** passed. Native Power BI project includes five report pages, 65 DAX measures and embedded data. Microsoft authoring and model metadata validation passed; Windows Power BI Desktop refresh and PBIX save remain unverified.

SQL · Python · star schema · Power Query · DAX · cohort analysis · capacity scenario

### 03 · [ResolveIQ](https://github.com/Leelasaivenkat/resolveiq-ai-agent) — applied AI

**Can a multilingual support agent recommend a next step without inventing payment evidence?**

**[Try the live guest evidence desk →](https://leelasaivenkat.github.io/resolveiq-ai-agent/guest-demo.html)** · [Source and evaluation](https://github.com/Leelasaivenkat/resolveiq-ai-agent)

[![ResolveIQ computed comparison of successful and pending payment evidence](assets/resolveiq-preview.svg)](https://leelasaivenkat.github.io/resolveiq-ai-agent/guest-demo.html)

Investigate a mixed Telugu/English payment complaint, verify customer-scoped order and transaction records, cite the relevant policy, and request human review. Changing a fictional second payment from successful to pending withdraws the duplicate conclusion and clears stale approval. The deterministic offline workflow achieved **294/299 (98.33%) correct decisions on a fixed synthetic benchmark**, zero unsupported structured claim checks, and 62 passing Python tests. Two real local Qwen2.5 model evaluation runs showed limited intent/language accuracy; the evidence gate preserved all 24 expected decisions. The guest demo is a fixed simulation, not a live LLM.

Python · FastAPI · read-only tool calls · policy grounding · structured evidence · workflow evaluation · human review

## Additional projects

- [Workforce Movement and Retention](https://github.com/Leelasaivenkat/people-analytics) — workforce movement, turnover and analytic dashboards.
- [Margin Atlas](https://github.com/Leelasaivenkat/sales-insights) — retail sales, returns and contribution margin.
- [PolicyCrash](https://github.com/Leelasaivenkat/policycrash) — matched policy scenario testing and counterfactual repairs.
- [Policy Desk](https://github.com/Leelasaivenkat/grounded-policy-assistant) — offline policy retrieval with citations and abstention.

## Technical focus

SQL · Python · Excel · Power BI · Tableau · HRIS/ATS · data validation · requirements and UAT · applied AI fundamentals

The projects are newly developed **AI-assisted portfolio demonstrations using fictional records**, not historical employer projects or evidence of commercial outcomes. Each repository includes reproducible instructions, tests, limitations and an interview guide. The previews above are computed from the underlying data. No real payroll, payment or customer system is connected.

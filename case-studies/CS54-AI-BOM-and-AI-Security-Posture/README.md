# CS54: AI-BOM and AI Security Posture: a Product Case Study

*Pankhuri Mishra · Product manager · Design case study backed by a working lab I built (Nov 2026). Targets marked **illustrative** are design values, not results.*

## The problem

Companies have added AI to many applications: support chatbots over internal documents, coding agents, natural-language queries over business data, and model files from public hubs. Their SBOM and AppSec tools see the Python packages but not the AI: which model, which prompt, where untrusted data comes in, where the output goes, and what an agent is allowed to do. So the security team cannot answer four questions: **what AI do we have, which uses are dangerous, how do we know a fix worked, and would we notice abuse at runtime?**

Why now: CISA and G7 partners published minimum elements for an SBOM for AI (2026), OWASP refreshed its LLM Top 10, AI tooling itself has been attacked through package registries, and agents can now write code and data.

## Who it is for

| Persona | Job to be done | What success looks like |
| --- | --- | --- |
| **AppSec team** | "Show me every AI use, rank it with everything else I own, prove fixes are real." | One risk queue and SLA for AI findings and CVEs; closure on evidence |
| **Developers** | "Tell me in my pull request what is wrong and how to fix it." | One PR comment, a fix pattern, a ticket that closes itself |
| **Leadership** | "Are we using AI safely, and can we prove it to auditors and customers?" | A posture view by business unit and an evidence pack on demand |

## The product

1. **Inventory:** a standard CycloneDX AI-BOM per application, from code: models, prompts, data sources, sinks, tools, keys and guardrails.
2. **Prove:** an attack test for each weakness, so risk is shown, not argued.
3. **Prioritise:** one 0 to 100 score for AI findings and library CVEs, built on standard signals (CVSS, EPSS, CISA KEV, exposure), plus reachability, deployment evidence and what the AI is allowed to do. The score maps to remediation deadlines.
4. **Fix:** a playbook and a ticket per fix, in the developer's workflow.
5. **Verify:** a finding closes only when the attack test, an independent runner and a rescan all agree.
6. **Control:** a gateway whose model allow-list is generated from the AI-BOM, plus a monitor that alerts on abuse.

North-star metric: **share of AI-using applications with a current AI-BOM and no Critical or High AI finding past its deadline.**

## Key decisions

| Decision | Why |
| --- | --- |
| Inventory and PR feedback first; runtime gateway second | Scanning needs no app changes; the gateway needs the inventory to build its allow-list |
| Import other tools' AI-BOMs rather than replace them | Customers will not swap scanners for AI; staying vendor-neutral fits an ASPM view |
| Close only on three-way evidence | A rescan alone misses fixes that hide the pattern but keep the risk |
| One score and queue with CVEs, not a separate AI list | Separate lists get ignored; one queue fits the existing AppSec process |
| Explainable score from standard signals | Developers and auditors push back on scores they cannot explain |
| Scanner runs in the customer's CI; prompts not stored by default | Source code and prompts stay with the customer |

## How it fits an ASPM platform

AI components become new **asset types** (model, prompt, agent tool, MCP server) in the same graph as repositories, packages, images and deployments. Findings from every tool are de-duplicated by fingerprint and grouped into **one issue per fix**. A finding in code inherits exposure from where it is deployed. Connectors start with standard formats (SARIF, CycloneDX, OpenVEX) before native integrations. The headline metric for the AppSec lead is **raw findings collapsed into fixes**.

## MVP and adoption

- **MVP (illustrative 26 weeks):** discovery with two design partners → private beta (inventory, model supply-chain gate, PR comment) → beta (one risk queue with ticketing, playbooks, evidence-based closure, shadow-AI detection) → release with SSO, roles, audit log and self-hosted option.
- **Product requirements beyond the lab:** nightly scans across thousands of repositories, PR feedback in minutes, a gateway that adds little latency, multi-tenancy, role-based access and an audit log.
- **Adoption:** willing pilot teams first, security champions per team, onboarding in waves gated on noise, prerequisites agreed by leadership up front, developer-first communication, and a weekly tuning loop from dismissed comments.

## The proof: a working lab

I built the core loop end to end against four deliberately vulnerable sample apps (a document chatbot, a code-review agent, a text-to-SQL assistant and an ML classifier), mapped to the OWASP LLM Top 10 and MITRE ATLAS:

| Result (scripted model) | Value |
| --- | --- |
| Planted weaknesses found by the AI-BOM scan alone | 10 of 12 (attack tests caught the other 2) |
| AI-BOMs passing CycloneDX schema validation | 5 of 5 |
| Findings closed with three-way evidence | 13 of 13 |
| Critical findings | 4 → 0 |
| Abuse scenarios caught by the runtime monitor | 8 of 8, false alarms 0.9% |

These results come from a scripted stand-in model that always obeys the attacker, so they show what the code allows. Measuring how often real models fall for each attack is the next step. AI coding assistance helped me build it; I can walk through every design choice.

## What I would do next

1. Run the attack tests on real local models and publish the rates.
2. Validate the personas, pricing and noise-reduction target with AppSec practitioners.
3. Add supplier AI-BOM intake and edge-model inventory for manufacturing customers.

*Standards used: CycloneDX 1.6, OWASP Top 10 for LLM and Agentic Applications, MITRE ATLAS, NIST AI RMF, CISA and G7 minimum elements for an SBOM for AI.*

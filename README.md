# Hi, I'm Samy 👋

I build AI-powered tools for support, complaints and risk teams, based on what I learned running EU/UK complaints at Block.

**How I build:** I write the spec and the rules, build with AI (Lovable, Claude) and test until it holds up. AI drafts, a person decides. The controls that matter sit in the database, not just on the screen. Over 2,700 automated tests across six public apps.

## 🧾 What I've built

| Project | What it does | See it |
|---|---|---|
| **[Redress](https://github.com/SamyBosvy/redress-complaints-manager)** | Complaints handled on time: EU and UK deadlines, and a second person checks every final reply | [Live demo](https://redress.samybosvy.com) · [2-min video](https://www.loom.com/share/10f394b91f4a49b78354ff370107bfb6) |
| **[KYC Desk](https://github.com/SamyBosvy/kyc-desk-eu)** | Merchant checks and transaction monitoring, EN/FR | [Live demo](https://kycdesk.samybosvy.com) · [5-min video](https://www.loom.com/share/91de0b3e4ca94cb88d75284183594a30) |
| **[Floodmark](https://github.com/SamyBosvy/floodmark)** | How much a payments firm loses if a merchant collapses, and what to do | [Live demo](https://floodmark.samybosvy.com) · [1-min video](https://github.com/SamyBosvy/floodmark/blob/main/public/floodmark-demo.mp4) |
| **[Vitals](https://github.com/SamyBosvy/vitals)** | Which customers need a call today, and why | [Live demo](https://vitals.samybosvy.com/demo/today) · [4-min video](https://www.loom.com/share/19a3df8e54e74a529558b1e9c4f861f2) |
| **[Northwind MCP server](https://github.com/SamyBosvy/northwind-mcp-server)** | Lets Claude look up complaints, deadlines and risk alerts, and draft replies. It can't send or change anything | [3-min video](https://www.loom.com/share/cc45c54de5004f90a9eebf49fc5d6c81) |
| **[Support desk](https://github.com/SamyBosvy/jira-support-desk)** | Jira Service Management desk with a [Zendesk AI agent, triage and copilot](https://github.com/SamyBosvy/jira-support-desk/blob/main/zendesk-ai/README.md) | [4-min video](https://www.loom.com/share/efe43e99766047f5a5f98fccb617a0f5) |
| **[Mercury](https://mercury.samybosvy.com)** | An AI chatbot tested in the open, faults included | [Talk to him](https://mercury.samybosvy.com) · [Test results](https://mercury.samybosvy.com/tested) |

The first six run on one fictional fintech, **Northwind Payments**. All data is synthetic, and the live demos need no sign-up.

## 🔍 Start here: the chatbot that passed every test, then failed

My chatbot passed 18 of 18 single-message tests. In longer conversations it told people that facts they had given it, including a guest's nut allergy, were never confirmed or were its own invention. Every automatic check still passed. After the fix, the same conversations went from 65 to 75 good replies out of 75.

**[Read how it was found, fixed and retested](https://github.com/SamyBosvy/ai-chatbot-long-conversation-test)**, including what the test can't prove.

## 🧰 Stack

TypeScript · React · PostgreSQL / Supabase · Lovable · Claude API and MCP (Python SDK) · Zendesk AI · Intercom Fin · Salesforce Agentforce · Jira Service Management

**Learning now:** SQL ([my first queries](https://github.com/SamyBosvy/redress-complaints-manager/blob/main/sql/queries/basics.sql) on Redress data) · APIs and webhooks for technical support · AML/KYC and the French AML framework

## 🎓 Certified

Intercom Fin (55/55) · Zendesk AI Practitioner · [Salesforce Agentblazer Champion 2026](https://www.salesforce.com/trailblazer/samybosvy) · Anthropic: Build an MCP server · Basel Institute: Suspicious Transaction Reports

<details>
<summary><b>All certificates and courses</b></summary>

- **Support and AI:** Intercom Certified, *Designing and implementing a conversational framework for support teams* (Fin, 55/55) · Zendesk AI Practitioner · Elements of AI (University of Helsinki) · Anthropic (Claude Academy): AI Fluency, Claude Code in Action, Tool use with the Messages API, Build an MCP server
- **Customer success:** Gainsight CS Skills (Durable Growth Playbook) · Gainsight Digital Customer Success
- **Tools, risk and compliance:** Basel Institute on Governance, *Operational Analysis of Suspicious Transaction Reports* and *Open-source Intelligence (OSINT)* · Atlassian Jira, Jira Service Management and Confluence learning paths · GDPR (LinkedIn Learning) · [Salesforce Trailhead](https://www.salesforce.com/trailblazer/samybosvy): Agentblazer Champion 2026 (built a customer service agent in Agentforce that identifies the guest, answers and books), CRM basics, Service Cloud and Agentforce Service (hands-on: service console, case processes, escalation rules, entitlements)

</details>

## 📂 More detail

<details>
<summary><b>The Northwind Payments tools, in full</b></summary>

- **[Northwind Payments Support Desk](https://github.com/SamyBosvy/jira-support-desk)**: the customer support desk, built in Jira Service Management. Four request types (enquiries, technical issues, payment disputes, complaints) with tailored intake forms, SLA timers per type, escalation queues and an automated acknowledgement, tested end to end with 12 tickets. Plus a **[Zendesk AI layer](https://github.com/SamyBosvy/jira-support-desk/blob/main/zendesk-ai/README.md)**: a customer-facing AI agent with complaint escalation, AI triage routing chargebacks to specialists, and an agent copilot following a written procedure ([4-minute video walkthrough](https://www.loom.com/share/efe43e99766047f5a5f98fccb617a0f5)).
- **[Redress](https://redress.samybosvy.com)**: complaints management for EU and UK payment and e-money institutions, built on my work as EU/UK Complaints Manager at Block. PSD2 and FCA deadline clocks per customer country (15 business days, 35 with a holding response), final responses that name the right ombudsman, four-eyes QA, an append-only audit log and complaints MI, all enforced in the database. An AI triage copilot flags likely complaints and quotes why, but complaints and vulnerable customers always go to a person. Over 1,500 automated tests. [Live demo, one-click roles](https://redress.samybosvy.com) · [Case study](https://redress.samybosvy.com/case-study) · [Code](https://github.com/SamyBosvy/redress-complaints-manager)
- **[KYC Desk](https://kycdesk.samybosvy.com/about)**: merchant onboarding (KYB) and transaction monitoring for an EU payments firm, in English and French. UBO calculation through ownership layers, sanctions/PEP/adverse-media screening, automatic EDD triggers, a weighted risk rating and a decision memo; six monitoring rules with explained alert priority and a rules lab (backtest, shadow run, second-person approval). Four-eyes approval, final-state locks and an append-only audit log are enforced in the database; AI drafts must cite numbered evidence and never decide. 168 automated tests. [Live demo, no sign-in](https://kycdesk.samybosvy.com) · [5-minute video](https://www.loom.com/share/91de0b3e4ca94cb88d75284183594a30) · [Code](https://github.com/SamyBosvy/kyc-desk-eu)
- **[Vitals](https://vitals.samybosvy.com/about)**: customer success for a merchant portfolio. An explained 0–100 health score (payment volume trend, product adoption, support and complaints, engagement, billing and chargebacks), a ranked "Top 5 to act on today", renewal and churn-risk alerts with playbooks, expansion candidates, a renewal forecast and a value review per account. 147 automated tests. [Live demo, no sign-in](https://vitals.samybosvy.com/demo/today) · [4-minute video](https://www.loom.com/share/19a3df8e54e74a529558b1e9c4f861f2) · [Code](https://github.com/SamyBosvy/vitals)
- **[Floodmark](https://floodmark.samybosvy.com/about)**: a merchant-risk desk for a payments company. Exposure and uncovered loss per merchant, an insolvency drill, a reserve and limit calculator, credit reviews with a committee memo, Visa and Mastercard dispute programmes with reason-code stages, card-testing simulations, and account closures with MATCH reporting. Two-person approvals, a 7-day data-freshness rule and an append-only audit log are enforced on the server and in the database; AI drafts text only, and every figure it cites is checked against its source. In English and French. 319 automated tests. [Live demo, no sign-in](https://floodmark.samybosvy.com) · [1-minute video](https://github.com/SamyBosvy/floodmark/blob/main/public/floodmark-demo.mp4) · [Code](https://github.com/SamyBosvy/floodmark)
- **[Northwind MCP server](https://github.com/SamyBosvy/northwind-mcp-server)**: connects Claude to Northwind's support and risk data through the Model Context Protocol, written in Python with the official MCP SDK. Six tools: search complaints, check a complaint's PSD2 deadline, check merchant health, list transaction-monitoring alerts, draft a final response and propose an escalation. No tool can send, change or delete anything: drafts come back marked for human approval, and every call is logged. Runs in the Claude desktop app and online behind an API key. [3-minute video](https://www.loom.com/share/cc45c54de5004f90a9eebf49fc5d6c81) · [Code](https://github.com/SamyBosvy/northwind-mcp-server)

</details>

<details>
<summary><b>Mercury: how he was tested</b></summary>

**[Mercury](https://mercury.samybosvy.com)** is an AI chatbot with a character, and the testing that shows whether he behaves. 42 single messages and four 15-turn conversations, automatic checks on every reply, a second AI scoring him for character, and a case file for each of the 11 faults found, with cause, fix and retest. Anyone can talk to him (5 free messages a day, no sign-up), take the one-minute tour and read every result. [Talk to him](https://mercury.samybosvy.com) · [How he was tested](https://mercury.samybosvy.com/tested) · [How he works](https://mercury.samybosvy.com/how)

</details>

<details>
<summary><b>Personal projects: Bloom, Tempo, Ascent and Ares</b></summary>

- **[Bloom](https://personal-stillness.lovable.app)**: mindfulness and mental-health app, privacy-first, in private beta with friends.
- **[Tempo](https://github.com/SamyBosvy/tempo)**: deep work and meeting prep from Google Calendar. 209 automated tests.
- **[Ascent](https://github.com/SamyBosvy/ascent)**: skill tracker with spaced-repetition flashcards. 368 automated tests.
- **[Ares](https://github.com/SamyBosvy/ares-whatsapp-assistant)**: my personal AI assistant on WhatsApp, set up with OpenClaw (open source) and Claude. The write-up covers model choice, access control, cost limits and what broke.

<details>
<summary><b>Bloom</b>: how it works, with screenshots</summary>

A mindfulness and mental-health app for adults, built privacy-first and now in private beta with friends.

- **Practise:** guided meditations played from the creators' official YouTube channels with credit, breathing and grounding exercises, a sleep wind-down and a 4-week Foundations path.
- **Reflect:** mood check-ins with a mood calendar, Echo (a short daily written reflection), Small Steps planning and a Thought check tool.
- **Privacy and safety:** everything users write is encrypted on their phone before it's saved, so I can't read it, and the database rejects it if it isn't. No AI and no scanning of what users write. Also a private safety plan, crisis helplines for the user's country, an optional app lock, and a privacy dashboard showing exactly what's stored. Accessibility settings cover text size, reduced motion, contrast and a dyslexia-friendly font.

<p>
  <img src="docs/screenshots/bloom/home.jpg" width="250" alt="Bloom: Home with today's small step and a suggested practice" />
  <img src="docs/screenshots/bloom/practice.jpg" width="250" alt="Bloom: a guided practice with creator credit" />
  <img src="docs/screenshots/bloom/echo.jpg" width="250" alt="Bloom: Echo daily reflection with prompt styles" />
</p>

</details>

<details>
<summary><b>Tempo</b>: how it works, with screenshots</summary>

A deep-work and meeting-prep app. I use it to protect focus time around my calendar.

- **Today:** reads a connected Google Calendar (read-only), finds the clear windows between meetings, highlights the best one and warns about back-to-back blocks.
- **Focus and Prime:** a full-screen focus timer with interruption logging (self vs external) and a park-a-thought list; before a flagged stressful meeting, a short guided breathing session with eyes-closed mode, tones and haptics.
- **Also:** insights on when you work best (hour heatmap, weekly review, meeting-load trend), reminders that arrive even when the app is closed, and JSON/CSV export. Calendar event titles are never stored. Installs on a phone like a native app.

<p>
  <img src="docs/screenshots/tempo/today.jpg" width="250" alt="Tempo: Today with the day ribbon and best focus window" />
  <img src="docs/screenshots/tempo/focus.jpg" width="250" alt="Tempo: running focus timer with interruption logging" />
  <img src="docs/screenshots/tempo/settings.jpg" width="250" alt="Tempo: grouped Settings menu with live summaries" />
</p>

</details>

<details>
<summary><b>Ascent</b>: how it works, with screenshots</summary>

A learning tracker where each skill is a climb. I use it to run my own learning plan.

- **Routes:** each skill or project gets a target date, milestones and logged study time. Progress moves it from camp to camp, and you confirm the summit yourself.
- **Review:** Anki-style spaced-repetition flashcards (Again, Hard, Good, Easy), with undo, review-ahead and a cram mode that leaves the schedule untouched.
- **Also:** notes, habit check-ins with push reminders, insights on study hours and recall, and offline use with automatic sync. Installs on a phone like a native app.

<p>
  <img src="docs/screenshots/ascent/route.jpg" width="250" alt="Ascent: a route at Camp 3 with time and milestones" />
  <img src="docs/screenshots/ascent/review.jpg" width="250" alt="Ascent: flashcard review with Again, Hard, Good and Easy" />
  <img src="docs/screenshots/ascent/summit.jpg" width="250" alt="Ascent: route reaching the summit, asking to mark it summited" />
</p>

</details>

</details>

📫 [Samy Bosvy on LinkedIn](https://www.linkedin.com/in/samy-bosvy/)

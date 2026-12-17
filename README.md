# Documents collection

Selected technical documents by **Alex Fotios Basagiannis**: systems architect and developer, former cybersecurity researcher at the
European Commission's Joint Research Centre, freelancing since 2011.

These documents show how I plan, design and explain AI systems, from local-first vision AI to agents that drive legacy enterprise
software through its user interface. Each one opens directly in the GitHub viewer, and each can also be downloaded as a PDF.

## At a glance

| Document | Type | Pages | Date |
|---|---|---|---|
| [SAP GUI Agent - Proof of Concept 1 Proposal](SAP_GUI_Agent_PoC1_Proposal_sanitized.pdf) | Technical proposal and architecture (sanitized client document) | 9 | December 2026 |
| [AegisAI Cam Sentinel - Executive Summary](AegisAI_Cam_Sentinel_Executive_Summary.pdf) | Product executive summary with architecture and first pilot results | 5 | December 2026 |
| [AI Detectors and the Rejection of AI-Flagged Content](AI_Detectors_Trend_and_Rejection_Research.pdf) | Research summary with 16 referenced sources | 3 | December 2026 |

---

## 1. SAP GUI Agent - Proof of Concept 1 Proposal

[Open the PDF](SAP_GUI_Agent_PoC1_Proposal_sanitized.pdf)

**What it is:** a proposal I wrote for a client who automates SAP workflows. Their workflows were hand-written scripts, each taking
weeks to build and breaking whenever a popup appeared or a screen looked slightly different. The proposal replaces them with an AI
agent that learns a workflow from a single recorded user session and then runs it on its own, through the screen only (mouse and
keyboard, no SAP GUI scripting and no APIs).

**What the proof of concept covers** (one week, the purchase order workflow in a sandbox SAP system):

- **Record once:** a background recorder captures every click and keystroke, the screen element under the cursor and small image
  crops, and turns them into a versioned, human-reviewed workflow definition. No video is needed.
- **Replay through the screen:** a LangGraph state graph runs the workflow for every record of a batch, finding each field with a
  ladder of methods from the cheapest to the most capable: hotkeys, Windows UI Automation, OCR, template matching and a local
  UI-element detector. It all runs on CPU, with no cloud model.
- **Transaction guard around every SAP commit:** the agent checks before saving that the document does not exist yet and that the
  screen matches the record, then confirms afterwards, read-only in SAP, that it exists exactly once. If SAP and the workflow ever
  disagree, all SAP writes stop and a person reconciles.
- **Human review:** a local review console lists parked records with the reason, the step trail and before/after screenshots.
- **Unattended runs:** checkpoints after every step, so a crash resumes where it stopped, plus a full audit trail, a run report and
  failure emails.
- **Requirements made explicit:** a list of assumed prerequisites for the stakeholders to confirm or correct, a day-by-day timeline,
  acceptance criteria and the risks to watch.
- **The road ahead:** what the second proof of concept and the MVP would add (a local vision model trained on the client's own screens,
  then a Claude fallback for the rare hard cases), with an estimate of the Claude API running costs.

**Status:** a proposal and design. The proof of concept has not been built yet.

**Note:** this is a sanitized copy. Client names, the client's internal figures and all commercial terms have been removed.

---

## 2. AegisAI Cam Sentinel - Executive Summary

[Open the PDF](AegisAI_Cam_Sentinel_Executive_Summary.pdf)

**What it is:** the executive summary of my Windows desktop product that watches IP cameras and video files, recognises real
incidents (intrusion, theft, fire, assault, a person down and more), records the evidence and alerts the owner, with a short
explanation of what was seen.

**What it covers:**

- **A tiered, local-first pipeline:** cheap local layers (motion analysis and a YOLOX detector on ONNX Runtime) handle what they are
  sure about. Only uncertain moments go to Claude: first to a small, cheap model, then to a stronger judge that double-checks before
  any alert.
- **Built to run unattended:** a Windows service with a watchdog, cost metering with spend caps and a one-click AI pause, encrypted
  secrets, and owner feedback treated as data, never as instructions.
- **Measured, not assumed:** an evaluation harness on the labelled UCF-Crime data set, with a locked hold-out that tuning never sees.
- **First pilot results:** 17 of 19 test videos judged correctly, with no false alarms on normal footage, a 2.5 s median judge latency
  and about USD 2.10 per hour of incident-heavy footage.
- **Training and next stage:** LoRA fine-tuning of a local Qwen3-VL model, retrieval of labelled reference clips for the Claude judge,
  and hard cases distilled back into the local model.
- **Screens of the app**, from its automated test mode.

**Status:** version 0.9, in pre-release testing. The tiers marked "next stage" in the document are designed but not built yet. The
source code is in a private repository.

---

## 3. AI Detectors and the Rejection of AI-Flagged Content

[Open the PDF](AI_Detectors_Trend_and_Rejection_Research.pdf)

**What it is:** a short research summary of 2025-2026 evidence on two trends: the growing use of AI detection tools, and audiences
rejecting content that is flagged as AI-generated or reads as low-quality "AI slop".

**What it covers:**

- **Market and adoption:** the size and growth of the AI detector market, use in education, and detection built into platforms such
  as Substack and LinkedIn.
- **Audience backlash:** surveys and studies across social media, news, marketing and publishing (Sprout Social, the Reuters
  Institute, Canva with The Harris Poll, the University of British Columbia).
- **16 referenced sources** with links, for anyone who wants to check the original data and methods.

---

## About me

I have been working in software for more than 20 years. I was lead developer of ERCA, the root certification authority of the EU
Digital Tachograph, during six years as a cybersecurity researcher at the European Commission's Joint Research Centre. I have been
freelancing since 2011. My recent work centres on AI agents and local-first AI, built with Claude and open models.

- AegisAI, local-AI endpoint protection: [aegisai.fotios.org](https://aegisai.fotios.org)
- Claude MCP Workbench, an MCP server that audits GitHub repositories: [mcp.fotios.org](https://mcp.fotios.org) and
  [source code](https://github.com/fotiosb/Claude-MCP-Workbench)
- More projects: [github.com/fotiosb](https://github.com/fotiosb)

## A note on client documents

Documents prepared for clients are published here only in sanitized form, with names, internal figures and commercial terms removed.

---
title: TaxWizard AI — Legal
permalink: /
---

# TaxWizard AI

TaxWizard AI is an informational payroll-checking tool for professionals in Cyprus: it reads payslips, employment contracts, tax declarations and bank statements, and recomputes the figures so you can compare what was paid against what the rules require.

Documents are read on your iPhone first. Only a document the phone cannot make sense of on its own travels to our gateway in the EU, where an AI model reads it. **The AI reads documents; it never computes money.** Every figure in a report comes from our own deterministic calculation engine, which runs on the device.

Developer: **Uladzislau Dudarau** · [uladzislau.dudarau@gmail.com](mailto:uladzislau.dudarau@gmail.com)
Bundle identifier: `com.taxwizard.ai`

## How AI is used

We think you should know exactly what the AI does and does not do.

**What the AI is allowed to do**

- **Read** a document the phone could not read locally — recognising which figures are which and returning them as structured data.
- **Summarise** a finished report in plain language, from figures the engine has already computed.
- **Answer** your questions in the Wizard AI tab, using the documents you attach to that question.

**What the AI is never allowed to do**

- **Compute money.** It does not add, subtract or recalculate anything. The summary prompt forbids computing; every number you see is the engine's.
- **Decide the outcome.** Findings, differences and verdicts come from the deterministic engine, not from a model.

**Which models, and where**

- Document reading and report summaries use **Google Gemini 3.5 Flash Lite** on **Vertex AI in the EU**, escalating once to **Gemini 3.5 Flash** when a document proves hard to read.
- The Wizard AI tab uses **Gemini 3.5 Flash** on Vertex AI in the EU on the *Standard* setting, and an **OpenAI** model on the *Advanced* setting. OpenAI is served from a **global** endpoint that is **not inside the EU**. Note that OpenAI is also the automatic fallback on *Standard*: if the EU model cannot answer a turn, the request goes there rather than failing. Neither setting is a guarantee of EU-only processing — if a file must not leave the EU, do not attach it in the Wizard AI tab. Document reading in the Check tab is EU-only on both settings.

**AI can be wrong.** A model can misread a figure, miss a line, or state something confidently and incorrectly. Check the source documents before you act on a result. Differences up to €1 are treated as acceptable rounding.

## How your documents are handled

- **Local first.** PDFs with a text layer, photographs, CSV bank exports and .xlsx files are read on the device using Apple's own frameworks. A document read locally never leaves the phone.
- **Only the unclear ones travel.** When the phone cannot settle a document, it is sent to our EU gateway over a single route, read, and answered. Most such documents are sent as they are; spreadsheets, very large PDFs and long text-layer payslips are first converted on the phone into text or into downscaled page images, and only that is sent. The document's bytes are never written to disk on our side — they exist for the length of the request. So that a retry after a dropped connection is not charged twice, the gateway holds the **answer** in memory for up to 10 minutes.
- **The Wizard AI tab is different.** Files you attach there are sent whole and immediately — that is the point of the tab — and our gateway stores none of them. Where they are sent depends on your model setting: see "Which models, and where" above. On your iPhone, an in-flight question keeps its attachments on disk only until the answer arrives.
- **Your reports stay on your device.** Check history and Wizard AI threads live in the app's own storage on your iPhone, not on our servers.

The [Privacy Policy](https://phewcy-dev.github.io/TaxWizard_Legal/privacy/) sets all of this out in full, including the limited handling of employee names.

## Documents

- [Privacy Policy](https://phewcy-dev.github.io/TaxWizard_Legal/privacy/)
- [Terms of Use](https://phewcy-dev.github.io/TaxWizard_Legal/terms/)
- [Support & FAQ](https://phewcy-dev.github.io/TaxWizard_Legal/support/)

---

*Last updated: 31 August 2026*

*TaxWizard AI is an informational checking tool for professionals. It is not tax or legal advice, and the final judgement stays with you.*

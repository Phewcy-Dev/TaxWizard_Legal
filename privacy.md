---
title: Privacy Policy — TaxWizard AI
permalink: /privacy/
---

# Privacy Policy — TaxWizard AI

**Last updated: 31 August 2026**

This Privacy Policy explains how **TaxWizard AI** (the "App", bundle identifier `com.taxwizard.ai`) and its backend gateway (together, the "Service") handle information. The Service is operated by:

> **Uladzislau Dudarau** (sole developer, "we", "us")
> Contact: **uladzislau.dudarau@gmail.com**

TaxWizard AI is an informational checking tool for payroll professionals working with Cyprus payroll documents. It is not tax, legal, or accounting advice.

This policy describes the Service as it actually works today. Where the architecture makes a promise we cannot keep, we say so plainly rather than write a nicer sentence.

---

## 1. Summary — the short, honest version

- **Your documents are read on your phone first.** Every document you add to a check is processed on the device by Apple's own frameworks — PDF text extraction, on-device text recognition, a local spreadsheet reader, and a local CSV parser. Most documents never leave your phone at all.
- **A document the phone cannot make sense of travels — whole.** If the on-device read fails or comes back incomplete, that document is sent **as itself** (or, for size reasons, as its extracted text or as re-rendered pages) to our gateway in the European Union, where an AI model reads it. This is one specific route, used only for documents the phone could not settle. We do not send "anonymised fragments" — we send the file, because a fragment of a document the recogniser already failed on is not anonymous and is not readable either.
- **The Wizard AI tab is different, and deliberately so.** Files you attach to a Wizard AI question are sent to the EU **whole and immediately**, with no local-first attempt. That is the point of that tab. If you do not want a file to leave the device, do not attach it there.
- **Nothing about your documents is written to durable storage on our servers.** The document-reading route is stateless: the bytes exist for the duration of the request and are then discarded. No document content, no extracted figures, and no report is written to any database, object store, or backup on our side. The one bounded exception is a short-lived in-memory cache of the *answer*, described in section 2.4.
- **Your check history lives on your device, not on our servers.** Finished reports, the names used to label them, and your Wizard AI conversations are stored in the App's own storage on your iPhone. The Service holds no copy.
- **We never ask the AI for identity data, with one narrow, deliberate exception**: the employee's **name as printed** on a payslip or an employment contract, returned only in the reply to your phone, so the App can group documents by person and discard a document belonging to somebody else. Identification numbers, tax numbers, social insurance numbers, addresses, and IBANs are explicitly excluded from what the model is asked to extract.
- **The AI never computes money.** Every figure in a verdict comes from our own deterministic calculation engine, which runs on your device. The AI reads and describes; it does not calculate.
- **There are no third-party analytics, advertising, or tracking SDKs in the App.**
- **One caveat we will not hide:** Wizard AI requests can leave the EU. The optional **Advanced** tier sends them to OpenAI at a **global** endpoint by default, and the **Standard** tier falls back to that same endpoint if the EU model fails for a turn. This applies to the Wizard AI tab only — document reading in the Check tab is always EU. See section 5.3.

---

## 2. Information we process

### 2.1 Read on your device — the default path

When you add a document to a check, the App inspects the actual bytes and takes one of several fully local routes:

| Document | Local route | Any network? |
|---|---|---|
| PDF with a usable text layer | Apple PDFKit reads the text directly | No |
| Photo, or a PDF whose pages are images | Pages are rendered on the device and read by Apple's on-device text recognition | No |
| Bank export (CSV) | Parsed in full on the device | No |
| Spreadsheet (.xlsx) | Unpacked and read on the device with Apple's system compression framework | No |

All of these use Apple frameworks that run on the phone. No SDK, no third party, no network call.

The **money arithmetic** is also local: the reconciliation engine and the calculator run inside the App on your device. The **Calculator** tab does not call the network at all and works in airplane mode.

### 2.2 What travels to our EU gateway

A document leaves your device in exactly these situations:

1. **A document the phone could not settle.** If the local read returns nothing usable — an incomplete payslip, contract, or tax declaration, or a bank file whose columns could not be mapped — the App marks that single document as needing the gateway and sends it to our document-reading endpoint. Documents that were read locally are not sent.
2. **Anything you attach in the Wizard AI tab.** Those files are sent whole and immediately, together with your question and the text of the current conversation thread (our gateway keeps no conversation state, so the App resends the thread each turn).
3. **The optional AI summary of a finished report.** When you ask for the plain-language retelling of a report, the report's figures are sent so the model can restate them in words.

**What form the file takes.** For a document that must travel, the App prefers to send the file as it is, with its real file type. For size and format reasons it may instead send: a spreadsheet as its parsed rows in text form; a large text-layer payslip as its text lines; or a large PDF as its text layer, or as up to eight re-rendered JPEG pages. If neither can be produced, nothing is sent and the App tells you so on the document's card. Before any network call the App caps the payload (at most 8 parts and 14 MB for a check document; at most 10 files and 10 MB for a Wizard AI question).

**What else the request carries.** Every request is authenticated with the token your activation code produced. Our gateway therefore sees: an account identifier, that token, request timing, the declared document kind, file counts and sizes, and the chosen model tier.

### 2.3 The employee name — the one deliberate exception

Everything the AI is asked to extract is financial and structural. The single, deliberate exception is the **employee's name exactly as printed** on the document, and it applies in exactly three places, all of them in the reply sent back to your phone:

- **Payslips**, where one file may contain many people and many pay periods, and the name is what separates them;
- **Employment contracts**, so the App can attach a contract to the right person — and visibly **exclude** a contract belonging to somebody who is not in your bundle;
- **Wizard AI free-text answers**, which may naturally repeat names that appear in the files you sent.

The prompt that governs extraction states this exception explicitly and forbids the model from extracting any person's identification number, tax number, social insurance number, address, or IBAN. A returned name is accepted only if it is short, plain text, and not shaped like an identifier; anything identifier-shaped is dropped. Tax declarations and bank files carry no name field at all.

On our side, the name is **never written to any log, ledger, or database**. It exists only in the reply to your device and, for retry purposes only, in short-lived process memory (see 2.4 and section 6). On your device, the name is used to sort documents by person and to label a report in your own history; the name of an **excluded** document is shown on screen only and never enters a report, a history entry, or a PDF.

### 2.4 What our gateway retains

- **Nothing of your documents is persisted.** The document-reading route decodes the file into memory, passes it to the model, returns the answer, and keeps nothing. There is no store write anywhere in that path.
- **One short-lived cache in memory.** So that a retry after a dropped connection does not charge you twice or re-run the model, the gateway keeps the **answer** (not the file) in process memory, keyed to your account and the request, for **10 minutes by default**. Because a payslip or contract answer may contain an employee name, that name can sit in server RAM for up to that period. It is never written to disk, never sent to a database, and is lost when the instance restarts.
- **The money ledger is the only durable server record.** It is an append-only log of account grants and debits: an entry identifier, your account identifier, the amount, the reason, related identifiers, and timestamps. It contains **no document content, no names, and no payroll amounts**.
- **Logs are content-free by contract.** Our operational log lines record the processing stage, the outcome, the document kind your device declared, the model used, whether an escalation happened, the number of files, timings, token counts, and the model tier. They deliberately carry **no amounts, no names, no labels, no document bytes, and no text the model produced**. A validation failure logs the *length* of a filename, not the filename. A refusal logs a *count*, not the figures.

### 2.5 What stays on your device

Your device is the system of record for your work:

- **Finished reconciliation reports**, including the person's name used as the report's label, are stored in the App's own storage on your iPhone.
- **Wizard AI conversation threads** (your questions and the answers, not the attached file bytes) are stored locally.
- **A pending Wizard AI turn**, including the attached file bytes, is written to the App's storage while the request is in flight, so that an interrupted request can be retried once instead of being charged twice. It is deleted as soon as the answer arrives.
- **Your preferences** — language, theme, app icon, model tier — are stored locally.

The History screen reads only these local stores and makes no network call. Deleting an item deletes it from your device. Deleting it does **not** refund a spent check, and does not remove the corresponding entry from the money ledger, which is kept for billing integrity.

### 2.6 Account data

Access is granted by a one-time activation code, which the App exchanges for a signed access token stored in your device keychain. We store your account identifier, the code's use, your ledger, and a per-day counter of free outcomes. There is no password, no profile, no email address required inside the App.

### 2.7 Support and feedback

If you email us, we receive your email address and what you write. **Please do not attach real payroll documents to support email.** We use that correspondence only to answer you.

### 2.8 What we do not collect

- No advertising identifiers and no cross-app or cross-site tracking.
- No third-party analytics or crash-reporting SDKs.
- No contacts, location, health, or browsing data.
- No employee identification numbers, tax numbers, social insurance numbers, addresses, or bank account numbers — these are excluded from extraction by design.

---

## 3. How the AI works

This section is deliberately detailed, because the honest answer matters more than a short one.

### 3.1 Which models, and where they run

| Purpose | Model | Where it runs |
|---|---|---|
| Reading a document the phone could not settle | Google **Gemini 3.5 Flash Lite**, escalating once to **Gemini 3.5 Flash** when a document is refused as unreadable or the result looks implausibly short | Google **Vertex AI**, EU multi-region (`eu`) |
| Wizard AI — Standard tier | Google **Gemini 3.5 Flash**, falling back to the OpenAI model below if the EU call fails | Google **Vertex AI**, EU multi-region (`eu`) — or, on that fallback, OpenAI's global endpoint. See 5.3 |
| Wizard AI — Advanced tier | An **OpenAI** model, falling back to Gemini 3.5 Flash if OpenAI fails | **OpenAI's global endpoint — not the EU.** See 5.3 |
| Plain-language summary of a finished report | Google **Gemini 3.5 Flash Lite** | Google **Vertex AI**, EU multi-region (`eu`) |

Our own gateway runs on Google Cloud Run in the European Union. Document **reading** is Vertex-only for every tier; the Advanced tier's alternative provider is not enabled for document reading. The model tier you pick applies from your next request onward and never retroactively.

### 3.2 What the AI is allowed to do

- **Read.** Turn a document your phone could not decipher into structured values — amounts, dates, periods, document type — plus, for payslips and contracts, the employee's name as printed (section 2.3).
- **Normalise.** Map what it read onto the App's fixed data structures so the calculation engine can consume it.
- **Answer, in the Wizard AI tab.** Respond to your question about the files you attached.
- **Retell.** Write the plain-language summary of a report you have already computed.

### 3.3 What the AI is not allowed to do — it never computes money

**Every figure in a check verdict is produced by our own deterministic calculation engine, not by the AI.** The engine runs on your device. The AI's role stops at reading and describing. The summary prompt explicitly forbids the model from computing anything: it may only restate figures the engine has already produced, and the App labels the summary as written by AI.

The Calculator is entirely deterministic and involves no AI at all.

### 3.4 The AI can be wrong — and you must check

Reading a document with a language model is not exact. A model can misread a digit, confuse two columns, attach a figure to the wrong period, mistake one person's document for another's, or refuse a document it could have read. A Wizard AI answer is a generated text and can be wrong or incomplete even when it sounds confident.

Therefore:

- **A verdict is an automated opinion, not a certification.** Treat every figure as something to verify against the source document.
- **The final professional judgement is yours.** The App says this in the product, and this policy repeats it: TaxWizard AI is a checking tool for professionals and is not tax or legal advice.
- Small differences (up to €1) are reported as acceptable rounding rather than as errors.

### 3.5 Training

Content you send is processed to answer your request. Under the terms governing our use of Google Cloud and Vertex AI, submitted content is not used to train Google's models. For the Advanced tier, OpenAI's terms for API usage govern; we do not enable any training on submitted content. We do not build models of our own from your data and do not use your documents to improve any model.

---

## 4. Legal bases and roles (GDPR)

**Your account, activation, ledger, and operational logs.** Uladzislau Dudarau is the **data controller**. The legal bases are performance of a contract (Art. 6(1)(b) GDPR — providing the Service you asked for) and legitimate interests (Art. 6(1)(f) — securing the Service, preventing abuse, and keeping billing integrity).

**The content of documents you submit.** You, or the firm you work for, decide which documents to submit and why. You act as the **controller** of that content; we act as your **processor**, processing it transiently and only to deliver the reading or the answer you requested. You are responsible for having the right to submit a document — for example, under your engagement with a client or employer. The App states this at onboarding: submit only documents you are authorised to process. A data processing agreement is available on request.

Note that for most documents this question does not arise on our side at all, because the document is read entirely on your device and never reaches us.

---

## 5. Subprocessors and international transfers

### 5.1 The list

| Provider | Purpose | Location |
|---|---|---|
| Google Cloud Platform — Cloud Run | Hosting our gateway | European Union |
| Google Cloud Platform — Vertex AI | Reading documents, Wizard AI (Standard), report summaries | European Union (Vertex EU multi-region) |
| OpenAI, L.L.C. | Wizard AI — the Advanced tier's primary model, and the fallback for the Standard tier when the EU model fails | **Global endpoint (`api.openai.com`) — outside the EU.** See 5.3 |
| Apple Inc. | App distribution (App Store / TestFlight) and on-device system frameworks | Per Apple's own terms |

Apple's on-device frameworks used for reading documents (PDF, text recognition, image handling, compression, cryptography) run entirely on your iPhone and send nothing to Apple.

We use no other subprocessors, and no analytics or advertising providers.

### 5.2 EU processing for the default path

Our gateway and the Vertex AI region it calls are inside the European Union, and the permitted regions are fixed to an EU allowlist checked when the service starts, so a non-EU region cannot be configured by mistake.

### 5.3 The Advanced tier is not in the EU — please read this

The Wizard AI tab offers two model tiers, **Standard** and **Advanced**. Neither of them guarantees that a Wizard AI request stays inside the EU.

- **Advanced** sends your Wizard AI request to **OpenAI, L.L.C.** at its global endpoint (`api.openai.com`) **first**. That endpoint is outside the EU and your content may be processed in the United States or another third country.
- **Standard** is answered by the EU model whenever that model succeeds. If the EU call fails outright for a turn, the request — your question and the files you attached — **falls back to that same OpenAI global endpoint** rather than simply failing. This fallback is automatic and is not announced separately at the moment it happens; the answer is labelled with the model that actually produced it, so check that label if residency matters to you.

Transfers to OpenAI are made under the **Standard Contractual Clauses** in OpenAI's data processing addendum (GDPR Art. 46); a copy of the safeguards relied on is available on request from **uladzislau.dudarau@gmail.com**.

This is a deliberate, recorded decision for the current pilot period, and moving the OpenAI endpoint to its EU address is on our release checklist. **If you need a guarantee that a document never leaves the EU, do not attach it in the Wizard AI tab.** Document reading in the Check tab is never routed to OpenAI, on either tier — that path is EU-only.

---

## 6. Retention

| Data | Where | Retention |
|---|---|---|
| Documents read on the device | Your iPhone | Held in memory for the read; released as soon as the read finishes |
| Documents sent to the gateway | Our gateway, in memory | Only for the duration of the request; never written to disk, storage, or backups |
| The model's answer (which may contain an employee name) | Our gateway, in process memory only | Up to **10 minutes**, so a retry is free; never persisted; lost on restart |
| Reconciliation reports, report labels, PDFs | Your iPhone | Until you delete them |
| Wizard AI threads | Your iPhone | Until you delete them |
| A pending Wizard AI turn, including attached bytes | Your iPhone | Until the answer arrives, then deleted |
| Money ledger (grants, debits, free-outcome counters) | Our gateway | For the life of your account, for billing integrity; kept even after you delete local history |
| Operational logs (content-free) | Our gateway / Google Cloud | Up to 30 days, then deleted by our hosting provider's default log retention |
| Support email | Our mailbox | As long as needed to handle your request |

Because reports and threads live on your device, uninstalling the App deletes them, and we cannot recover them for you.

---

## 7. Your rights

Under the GDPR you have the right to access, rectify, erase, restrict, or receive a copy of your personal data, and to object to processing based on legitimate interests.

- **Data on your device** — reports, labels, threads, preferences — you can delete yourself in the App, or by deleting the App.
- **Data we hold** — your account, activation record, and ledger — can be accessed or erased on request: email **uladzislau.dudarau@gmail.com** from the address associated with your activation. We respond within 30 days.
- **Documents** are not retained by us, so there is nothing to retrieve or erase beyond the short-lived cache described in section 6, which expires by itself.

**Automated decision-making.** The Service produces an automated comparison between the figures your documents print and the figures the calculation engine computes. It is a checking aid for a professional, not a decision that produces legal effects for anyone: it grants nothing, refuses nothing, and files nothing. The judgement, and any action taken on it, remains yours. There is no profiling.

**Providing your data.** Submitting documents is entirely voluntary and is what the Service does for you; there is no statutory or contractual obligation to submit any particular document, and you may stop at any time.

You also have the right to lodge a complaint with a supervisory authority. In Cyprus this is the **Office of the Commissioner for Personal Data Protection** — dataprotection.gov.cy. You may also complain to the authority in your country of residence.

---

## 8. Security

- All connections use transport encryption (TLS).
- Every request to the gateway is authenticated with a signed access token issued for your activation code, stored in the device keychain, plus an application key. The service refuses to start in a managed deployment without those secrets configured.
- Requests are rate-limited per account, and your balance is checked before any AI call is made.
- Our gateway holds no document content, so there is no document store to breach.
- Logs are content-free by design: they cannot leak an amount, a name, a label, or a filename, because those values are never written to them.
- Secrets are kept out of source control.
- On the device, documents are read using Apple's own system frameworks; the CSV path in particular never touches the network by construction.

No system is perfectly secure. The design principle here is to give the most sensitive object — your document — the shortest possible life and the smallest possible travel.

---

## 9. Children

The Service is a professional tool and is not directed at children. We do not knowingly process the data of anyone under 16.

---

## 10. Changes to this policy

We will update this policy as the Service changes — for example, if the Advanced tier's endpoint moves into the EU, or if paid plans are introduced. Material changes will be announced in the App, and the "Last updated" date above will change. Continued use after a change means you accept the updated policy.

Related documents: [Terms of Use](https://phewcy-dev.github.io/TaxWizard_Legal/terms/) · [Support & FAQ](https://phewcy-dev.github.io/TaxWizard_Legal/support/)

---

## 11. Contact

**Uladzislau Dudarau**
Email: **uladzislau.dudarau@gmail.com**

*TaxWizard AI is an informational checking tool for professionals. It is not tax or legal advice, and the final judgement stays with you. Upload only documents you are authorised to process.*

© 2026 Uladzislau Dudarau. All rights reserved.

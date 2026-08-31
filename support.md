---
title: Support & FAQ — TaxWizard AI
permalink: /support/
---

# Support & FAQ — TaxWizard AI

**Last updated: 31 August 2026**

**TaxWizard AI** is an informational payroll-checking tool for professionals working with Cyprus payroll, developed by **Uladzislau Dudarau**. It reads payslips, employment contracts, tax declarations and bank statements, recomputes the payroll arithmetic with a deterministic calculation engine, and reports where the documents disagree with the recomputation.

It is a checking tool for professionals. **It is not tax or legal advice, and the final judgement stays with you.**

---

## Contact

- **Email:** [uladzislau.dudarau@gmail.com](mailto:uladzislau.dudarau@gmail.com)
- **Fastest route:** the **Feedback** section inside the App (Settings → Feedback → *Message the developer*). It pre-fills the app version and which check you were looking at — **never the payslip itself**.
- **Response target:** we aim to reply within **2 business days**.

> ⚠️ **Never attach a real payslip — or any real client document — to a support email.**
>
> Documents handled by the App are read on your device or, when the device cannot read them, processed transiently in the EU and never stored. **Email is the one route where a real document could end up permanently stored**, in your outbox and in our mailbox, outside every safeguard the App is built around. If we need to reproduce a problem, we will ask for the details the in-app Feedback button already collects, or send you a synthetic sample to test with.

---

## Frequently asked questions

### Documents and coverage

**Which documents can the App check?**

Four kinds:

- **Payslips** — one per month, per employee.
- **Employment contracts** — hire date, termination date, contracted pay.
- **Tax declarations** — monthly TD7, annual TD7, TD63A.
- **Transactions & statements** — the salary account export, as CSV or PDF.

A check needs **at least two kinds** of document, because a check is a reconciliation: it compares documents against each other and against the rules. One payslip on its own has nothing to be checked against.

Files can be PDFs, photographs, CSV exports or `.xlsx` spreadsheets.

**Which tax years are supported?**

- **Checking documents:** tax years **2023, 2024, 2025 and 2026**. In a check you never pick the year — it is settled from the documents themselves.
- **Wizard AI:** the same range, **2023–2026**.
- **The Calculator:** **2025 and 2026 only**. This is deliberate. The historic rulesets exist so you can check what was *already paid*; the Calculator is for planning current pay, so it stays on the two current years.

Payslips outside 2023–2026 are refused, and a refusal never costs you a WizPoint.

**What does a verdict mean?**

The verdict shows where the figures printed on your documents differ from the figures our deterministic calculation engine computes from the same inputs, and by how much. Differences of up to **€1** are noted as acceptable rounding.

It is an automated arithmetic opinion. It is **not tax or legal advice** and not a certification that a payroll is correct. You remain the professional making the call.

**What does UNVERIFIED mean on a line?**

It means the App could not honestly confirm *or* dispute that line — either it could not read the document confidently enough, or the documents simply do not say enough to decide. **UNVERIFIED lines are excluded from the verdict's claims.** They are shown rather than hidden, so you can see exactly what was left undecided and check it yourself.

An unverified or otherwise unresolved report is **free** — no WizPoint is spent on it.

---

### How the AI is used — and what it is not allowed to do

This section matters more than any other on this page, so it is spelled out in full.

**The short version:** AI reads documents. AI never calculates money.

**What actually happens to a document**

1. **Your phone reads it first.** Every document is opened on the device before anything else happens. A PDF with a real text layer is read directly. A photograph, or a PDF that is really a picture, is recognised by Apple's on-device text recognition. A CSV bank export is parsed on the phone outright, and an `.xlsx` is unzipped and read on the phone too. None of this involves AI, and none of it involves the network.
2. **If the phone succeeds, the document never leaves your device.** That is the ordinary case and the whole point of the design.
3. **If the phone cannot make sense of it, the document travels — whole.** A payslip, contract or tax declaration the local reader could not complete, or a bank file whose columns could not be mapped, is sent **as the whole file** to our own gateway in the European Union, where an AI model reads it. Not fragments, not crops — the file, because a fragment cannot be read reliably by anything that has already failed to read the page. Read the [Privacy Policy](https://phewcy-dev.github.io/TaxWizard_Legal/privacy/) for exactly what this means.

**Which AI model, and where it runs**

- Document reading uses **Google Gemini on Vertex AI**, in the **EU**. The everyday model is *Gemini 3.5 Flash Lite*; if it refuses a document as unreadable, the App escalates **once** to the stronger *Gemini 3.5 Flash* and tries again.
- The plain-language summary at the top of a finished report uses the same EU Gemini model.
- The **Wizard AI** tab uses *Gemini 3.5 Flash* in the EU by default. See the question on the AI model selector below for the one case where a different provider is used.

**What the AI is allowed to do**

- Read the text and figures off a document the phone could not read.
- Normalise what it read into the fields the App expects (which amount is gross, which line is a contribution, which period it belongs to).
- Retell a finished report in plain language. That summary is clearly marked as written by AI.
- Answer your questions in the Wizard AI tab.

**What the AI is not allowed to do**

- **It never computes money.** Every figure in a verdict — every recomputed tax line, every contribution, every difference — comes from our deterministic calculation engine, which runs **on your phone**, produces the same answer every time for the same inputs, and works in airplane mode. The AI does not add, subtract or decide anything financial.
- The summary prompt explicitly forbids the model from computing. If a figure appears in the summary, it came from the engine, not from the model.
- It never extracts identity data. Beyond the employee's printed name (see below), the App does not extract ID numbers, tax numbers, social insurance numbers, addresses or IBANs.

**AI output can be wrong.**

This is not a formality. A language model can misread a smudged figure, put a number in the wrong column, or refuse a document it should have handled. When it misreads, the engine faithfully recomputes from a wrong input and produces a confident, wrong verdict. **Always check a verdict against the document in front of you before acting on it.** The App shows you the figures it read precisely so you can do that, and it marks as UNVERIFIED anything it could not stand behind.

**Is the employee's name sent anywhere?**

Only in one narrow, deliberate case. When a payroll register or a contract is read in the cloud, the model returns the **employee's name exactly as printed**, and only for those two document kinds — because a file containing twenty employees has to be split back into twenty people, and a contract has to be matched to the right person (or excluded, if it belongs to nobody in your bundle). The name is returned to the phone that sent the file and nowhere else: it is never written to our logs or to any database, never part of any calculation, and — for a document excluded as belonging to nobody in your bundle — never carried into a report, a history entry or an exported PDF. It may sit briefly in the gateway's memory as part of the cached answer described above, and is gone when that cache expires. On your device the name is used to sort documents by person and to label a report in your own history, and it stays there. On your device it is used to sort and label, and it stays there. Tax declarations and bank files have no name field at all.

---

### Data, processing and deletion

**Where is my data processed?**

- **On your device**, for reading most documents and for **all** payroll arithmetic — the calculation engine and the Calculator run entirely on the phone.
- **In the European Union**, on our own gateway, for the documents your phone could not read, for the AI report summary, and for Wizard AI questions. These are processed **transiently**: the bytes exist for the length of the request, are passed to the model, and are then released. Nothing is written to disk, to storage or to backups. One bounded exception: so that a retry after a dropped connection does not charge you twice, the **answer** to a request — not the document — is held in the gateway's memory for up to 10 minutes. For payslips and contracts that answer can include the employee's name as printed. It is never written to disk and is lost when the server restarts.
- **One exception you should know about:** Wizard AI questions can be answered outside the EU. The **Advanced** setting sends them to a provider on a **global** endpoint first. The **Standard** setting uses the EU model, but if that call fails the question falls back to that same global provider rather than failing — so neither setting is a guarantee. If a file must not leave the EU, do not attach it in the Wizard AI tab. Document checking is unaffected: reading a document in the Check tab is served by the EU model on both settings. This is stated plainly in the [Privacy Policy](https://phewcy-dev.github.io/TaxWizard_Legal/privacy/).

**What is stored on your servers?**

Essentially: the money, and nothing else. We keep an append-only ledger of your account identifier, WizPoint grants and debits, and timestamps. It contains **no document content, no names and no amounts**. Our logs are content-free by design — they record stage, outcome, model, file counts and timings, never figures, names or any text the model produced from your document.

**Where is my check history?**

**On your device.** Finished reports and Wizard AI threads are stored locally on the phone, and the History screen makes no network call to display them. Our server holds no report content at all.

**How do I delete my data?**

- **Reports and threads:** delete them in the App's History screen. They are local, so deleting removes them.
- **Account and ledger:** email [uladzislau.dudarau@gmail.com](mailto:uladzislau.dudarau@gmail.com) from the address associated with your pilot invitation and ask for deletion. See the [Privacy Policy](https://phewcy-dev.github.io/TaxWizard_Legal/privacy/), section 7.
- **Note:** deleting anything **never refunds a spent WizPoint**. The App says so at each deletion prompt.

---

### Refusals, quota and pricing

**My document was refused. Why?**

Common reasons: the photograph is too unclear to read, the file is not one of the four supported kinds, the period falls outside 2023–2026, or the document simply does not contain enough information to decide anything. The card tells you which. A refused document **costs nothing, and the other documents in the batch carry on**.

If a document is refused because the network is unreachable or your WizPoints are exhausted, the App offers manual entry screens as a fallback so you are never fully blocked.

**How does the quota work?**

Access is by **activation code**, typed once, which gives this device its own account and its pilot allowance of **WizPoints**. The code works once. There are **no in-app purchases and no subscriptions** in the App today — pricing will be decided after the pilot, on real usage.

**1 WizPoint = one check = one employee for one checked period.** A bundle covering three employees costs three WizPoints, not one. A WizPoint is spent only when a report actually settles, and settlement is idempotent: if the network drops and the App retries, you are charged once, never twice.

**What is free?**

- **The Calculator** — always free, unlimited, and it works offline.
- **Unresolved reports** — if a check cannot reach a settled conclusion, it is not charged.
- **Refusals** — a document the App could not read costs nothing.
- **Adding more pages** to a document already being checked.
- **Retries** after a network failure.

Free-of-charge outcomes that still consume AI capacity may be metered against a daily limit to prevent abuse. If you reach such a limit, the App says *"Today's free outcomes are used up. Try again tomorrow."* Per-account rate limits apply at all times.

---

### The Wizard AI tab

**What is the Wizard AI tab?**

A free-text assistant for payroll questions, including questions about files you attach. It is a different tool from a check, with a different privacy profile, and the App says so on the screen.

**How is it different from a check?**

A check reads on your device first and sends only what the phone could not handle. **Wizard AI does not try locally first: the files you attach travel to the EU whole and immediately.** That is the tab's purpose — you are asking a model to look at something with you. Files are processed transiently and never stored on our side; the answer comes back only to the phone that asked.

Because the server keeps nothing between turns, your phone resends the conversation each time. Finished threads are stored **on your device**; attachments are not kept in that history.

**What are the limits?**

Up to **10 files** per question, **10 MB in total** across them.

**What does it cost?**

**One WizPoint per answered turn**, debited only after an answer is successfully produced. Two failure modes are explicitly free and say so on screen: an answer the App could not verify, and a request that ran past its time budget. A network retry is free too.

One thing to watch: **stopping a request that is already running still spends the WizPoint** — the work has been done. Waiting for the result is the better deal, and the App tells you so.

**What is the "AI model" setting / the "Difficulty" selector?**

One setting, shown in two places: Settings → Wizard AI → **AI model**, and a **Difficulty** picker under the Wizard AI composer. Two options:

- **Standard** — *"Fast model, processed in the EU."* The EU model answers whenever it can. If that call fails outright, the question falls back to the same global provider Advanced uses, so that your answer is not simply lost.
- **Advanced** — *"Stronger reasoning for complex requests."* Advanced routes Wizard AI questions to a provider on a **global** endpoint, not inside the EU, and falls back to the EU model if that provider fails.

Whichever setting you choose, the answer is labelled with the model that actually produced it. Document checking always stays with the EU model regardless of this setting.

The choice applies from your **next** request, never retroactively, and each answer is labelled with the model that actually produced it.

---

### The App itself

**Which languages does the App speak?**

The interface is available in **English and Russian** (Settings → Language), and follows your system language by default.

Greek is a language the App **reads** — Greek documents are handled, and Greek payroll vocabulary is understood — but the interface and the answers speak English and Russian.

**Does the check work offline?**

Partly, and deliberately so. The **Calculator** works fully offline. A **check** works offline for every document your phone can read on its own; if a document needs the EU gateway, that step needs a connection. Manual entry screens remain available as a fallback.

**Do I need an account or a password?**

No password and no profile. One activation code, typed once, is the whole account.

---

## Related documents

- [Privacy Policy](https://phewcy-dev.github.io/TaxWizard_Legal/privacy/)
- [Terms of Use](https://phewcy-dev.github.io/TaxWizard_Legal/terms/)

---

**Uladzislau Dudarau** · [uladzislau.dudarau@gmail.com](mailto:uladzislau.dudarau@gmail.com)

*TaxWizard AI — an informational checking tool for professionals. Not tax or legal advice. Upload only documents you are authorised to process.*

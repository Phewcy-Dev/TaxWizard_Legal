---
title: Terms of Use — TaxWizard AI
permalink: /terms/
---

# Terms of Use — TaxWizard AI

**Last updated: 31 August 2026**

These Terms of Use (the "Terms") are a legal agreement between you and:

> **Uladzislau Dudarau** (sole developer, "we", "us", the "Developer")
> Contact: **uladzislau.dudarau@gmail.com**

They govern your use of the **TaxWizard AI** iOS application (bundle identifier `com.taxwizard.ai`) and its backend service (together, the "Service"). By installing or using the App you accept these Terms. If you do not accept them, do not use the Service.

Related documents: [Privacy Policy](https://phewcy-dev.github.io/TaxWizard_Legal/privacy/) · [Support & FAQ](https://phewcy-dev.github.io/TaxWizard_Legal/support/)

---

## 1. What the Service is — and what it is not

TaxWizard AI reads Cyprus payroll documents — payslips, employment contracts, tax declarations (TD7 monthly, TD7 annual, TD63A) and bank transaction exports — reconciles them against one another, and recomputes the figures with our own deterministic calculation engine. It reports where the documents agree, where they differ, and by how much. The App also includes a free gross↔net calculator and an AI assistant tab ("Wizard AI") that answers questions about documents you send it.

**The Service is an informational checking tool for professionals. It is not tax advice, legal advice, or accounting advice.** In particular:

- The Service does **not** guarantee that any payslip, contract, declaration or statement is correct or compliant. A report is an automated arithmetic opinion, produced under the supported rules and from the data the Service managed to read out of your documents.
- The Service is **not** certified, approved, audited or endorsed by the Cyprus Tax Department, the Social Insurance Services, ICPAC, Apple, or any other authority or professional body.
- The Service does **not** replace your accountant, your payroll software, or your own professional judgement. You remain fully responsible for every decision, filing, payment, correction or communication you make.
- Some lines in a report may be marked **UNVERIFIED**. That marking means the Service declines to confirm or dispute the line — not that the line is correct. Treat it as an open question you must resolve yourself.
- Differences up to **€1** are reported as acceptable rounding and are not treated as findings.
- **Supported scope.** The reconciliation check and the Wizard AI tab support Cyprus tax years **2023, 2024, 2025 and 2026**. The free calculator deliberately covers **2025 and 2026 only** — the historic rulesets exist for checking what was already paid, not for forward calculation. Documents outside the supported years are refused. The interface is available in **English and Russian**; the Service also reads documents printed in Greek, but does not present its interface in Greek.
- A reconciliation check needs at least **two different kinds** of document, because it works by comparing sources against each other.

## 2. AI and its limits — read this section

Artificial intelligence is used in the Service, and it is important that you understand exactly where.

**What runs on your phone.** Every document you add is read on your device first. A PDF with a real text layer is read by Apple's PDFKit; a photograph or an image-only PDF is recognised by Apple's on-device Vision text recognition; a CSV bank export is parsed locally; an .xlsx workbook is unpacked locally. No document leaves your device at this stage.

**When a document leaves your device.** If the on-device read cannot make sense of a document, that document — **the whole file, not fragments of it** — is sent to our backend gateway to be read by AI. This is the only route in the App by which a document from the check flow travels. The Wizard AI tab works differently and is described below.

**Which AI, and where.** Documents sent for reading are processed by **Google Gemini 3.5 Flash Lite** on Google Cloud Vertex AI in the **EU multi-region**, escalating once to **Gemini 3.5 Flash** if the first attempt refuses or returns an implausibly short result. The AI-written report summary uses **Gemini 3.5 Flash Lite** in the same EU region, without that escalation. The Wizard AI tab uses **Gemini 3.5 Flash** on the Standard setting — see the note below on where a Wizard AI request may be processed.

**Where a Wizard AI request is processed — important.** The App offers two model settings, Standard and Advanced. On **Advanced**, a Wizard AI request is sent to **OpenAI, L.L.C.** at its global endpoint (`api.openai.com`) first. On **Standard**, the request is answered by the EU model, but if that call fails for a turn it falls back to that same OpenAI global endpoint rather than failing. That endpoint is outside the EU, and your content may be processed in the United States or another third country; the transfer is made under the Standard Contractual Clauses in OpenAI's data processing addendum, a copy of which is available on request.

**There is therefore no setting that guarantees EU-only processing of a Wizard AI request.** If you are not permitted to send material outside the EU, do not attach it in the Wizard AI tab. Document reading in the check flow is never routed to OpenAI on either setting — that path is EU-only. See the [Privacy Policy](https://phewcy-dev.github.io/TaxWizard_Legal/privacy/) for details.

**The Wizard AI tab sends whole files immediately.** Unlike the check flow, the Wizard AI tab does not attempt a local read. The files you attach (up to 10 files, up to 10 MB in total per question), your question, and the prior turns of that conversation are sent to the AI as they are, each time you ask. That is the purpose of the tab. Its free-text answers may repeat names, figures and other details taken from the documents you sent. Files are processed transiently and are never written to durable storage on our side. For a short period after a request (currently up to 10 minutes) the answer is held in the gateway's memory so that a retry of the same request replays free of charge; it is never written to disk or to a database, and it is lost when the instance restarts.

**What the AI is allowed to do.** Read documents and turn them into structured figures; identify what kind of document something is; attach a document to the person it names; write a plain-language retelling of a finished report; and answer your questions in the Wizard AI tab.

**What the AI is not allowed to do — the money is not computed by AI.** Every monetary figure in a reconciliation report and every figure in the calculator is produced by our **deterministic calculation engine**, which runs on your device. The AI does not compute tax, contributions, gross, or net. The report summary is explicitly marked as written by AI from figures the engine produced, and the summary prompt forbids the model from calculating anything. If a summary and the figures beneath it ever disagree, **the engine's figures govern**.

**AI can be wrong, and you must verify.** AI text recognition and extraction can misread a document: a digit, a date, a name, a column, or an entire page. A document may be read as the wrong kind, or refused as unreadable. The AI answers in the Wizard AI tab can be incomplete, outdated, or simply incorrect. Because the engine computes from what was read, a misread input produces a confident but wrong output. **You must check every figure and every conclusion against the source documents before you rely on it, file anything, pay anything, or advise anyone.** By using the Service you accept that this verification is your responsibility and not ours.

## 3. Eligibility and accounts

The Service is currently in an **invite-only pilot**. Access is granted by redeeming a one-time **activation code** issued by the Developer; the code works once and gives that device its own account and its pilot allowance. There is no anonymous or trial entry — the App cannot be used without an activation code.

You must be at least 18 years old and use the Service in a professional or personal-verification capacity. You may not share, resell, publish or transfer your activation code or your access token. We may suspend or revoke pilot access at any time, in particular for misuse, abuse of the free-outcome allowance, or breach of these Terms.

## 4. Your documents and your responsibilities

You may submit only documents that you have the **right to process** — your own payroll documents, or documents you handle within a professional engagement (for example, for a client or an employer). Where documents concern other people, you or your firm act as the data controller for their content; see the [Privacy Policy](https://phewcy-dev.github.io/TaxWizard_Legal/privacy/).

Note that employee **names** printed on payslips and employment contracts are read and returned so that the App can group documents by person and exclude a document belonging to someone else. Names are used for that purpose and are shown on your screen and in your device's local history; they are never written to our logs or to any database, and they take no part in any calculation. A name may remain briefly in the gateway's memory as part of the cached answer described in the Privacy Policy, and is lost when that cache expires. You are responsible for ensuring you have a lawful basis to submit documents containing other people's data.

You agree not to:

- upload documents you have no right to process, or content that is unlawful;
- attempt to probe, disrupt, overload, circumvent the quota system of, or reverse engineer the Service or its calculation engine;
- use automated means to access the Service outside the App;
- present the Service's output as an official audit, certification, filing, or professional advice;
- rely on the Service's output without the verification described in section 2.

## 5. Checks, quota, and what is free

- The unit of account is called a **WizPoint**. Pilot accounts receive a fixed grant (currently **100** WizPoints) on activation.
- **One WizPoint = one settled employee report** — that is, one employee for one checked period. A bundle covering three employees costs three WizPoints, not one.
- A WizPoint is debited **only when a report is settled**. Settlement is idempotent: if a response is lost and the App retries the same report, you are charged once, not twice.
- **Free of charge:** unresolved reports (where the Service cannot honestly settle the figures), documents the AI refused to read, adding further pages to a document already being checked, and recalculating an existing report. Free-but-AI-consuming outcomes may be metered against a daily cap to prevent abuse; if such a limit applies and is exhausted, the App says so and you can try again the next day. Per-account rate limits apply at all times.
- The **calculator is free and unlimited**, and works offline — it runs entirely on your device.
- In the **Wizard AI** tab, each answered question costs one WizPoint. An answer that could not be verified, or that missed its deadline, is **not charged**, and a failed network attempt can be retried for free. **Stopping a request that is already running still spends the WizPoint.**
- **Deletion never refunds.** Deleting a check, a report, or a Wizard AI conversation from your device does not return spent WizPoints.
- Quota rules may change between pilot waves. The rules that apply are the ones the Service enforces at the time of the check.
- The Service is **free of charge during the pilot**. There is no in-app purchase, subscription, or paywall in the current version. If paid features are introduced later, they will be offered through Apple's In-App Purchase system with their price and terms shown to you before purchase.

## 6. Availability

The Service is provided on a pilot basis and may be modified, interrupted, limited, or discontinued at any time, with or without notice. The calculator works offline. Reading documents that the device could not resolve, answering Wizard AI questions, and settling a report all require an internet connection and our backend; if the backend is unavailable, those functions are unavailable. Rate limits apply per account. We aim for, but do not warrant, uninterrupted availability.

Reconciliation reports and Wizard AI conversations are stored **on your device**, not on our servers. If you delete the App, reset the device, or lose it, that history is gone and we cannot restore it. Exporting or backing up anything you need to keep is your responsibility.

## 7. Intellectual property

The App, the backend, the calculation engine, the report and finding texts, the interface, and all associated branding are the property of the Developer or his licensors. You receive a personal, non-exclusive, non-transferable, revocable licence to use the App on Apple-branded devices that you own or control, as permitted by the App Store Terms of Service. Your own documents remain yours, and PDF reports you generate from your own checks are yours to use.

## 8. Disclaimer of warranties

To the maximum extent permitted by law, the Service is provided **"as is" and "as available"**, without warranties of any kind, express or implied, including merchantability, fitness for a particular purpose, accuracy, completeness, and non-infringement.

Without limiting the above, we do not warrant that reports, findings, summaries or Wizard AI answers are free of errors. AI extraction can misread a document; on-device text recognition can fail; the supported rules do not cover every payroll situation; and the supported tax years are limited. We do not warrant that the Service will detect any given error in your documents, nor that a report showing no findings means the underlying payroll is correct.

## 9. Limitation of liability

To the maximum extent permitted by law, the Developer shall not be liable for any indirect, incidental, special, consequential, or punitive damages, or for any loss of profits, data, business, clients, or goodwill, arising from or related to your use of the Service — including any decision made, or not made, on the basis of a report, a finding, an AI summary, a Wizard AI answer, or a calculator result, and including any penalty, interest, or correction cost arising from a filing you made.

To the extent liability cannot be excluded, the Developer's total aggregate liability is limited to the greater of (a) the amount you paid for the Service in the 12 months preceding the claim, or (b) €50. Nothing in these Terms excludes or limits liability that cannot be excluded or limited by law, including liability for death or personal injury caused by negligence, or for fraud.

## 10. Indemnity

You will indemnify and hold the Developer harmless from and against any claims, damages, liabilities, and reasonable costs arising out of your breach of these Terms, including the submission of documents you had no right to process, and including claims by any person whose data you submitted to the Service.

## 11. Termination

You may stop using the Service at any time, uninstall the App, and request deletion of the account data we hold (see the [Privacy Policy](https://phewcy-dev.github.io/TaxWizard_Legal/privacy/)). We may suspend or terminate your access for breach of these Terms or for misuse of the pilot. On termination your local history remains on your device until you delete the App. Sections 7 to 10 survive termination.

## 12. Changes to these Terms

We may update these Terms as the Service evolves. Material changes will be announced in the App and the "Last updated" date above will change. Continued use of the Service after a change means you accept the updated Terms.

## 13. Governing law

These Terms are governed by the laws of the **Republic of Cyprus**, without regard to conflict-of-law rules. Disputes are subject to the exclusive jurisdiction of the courts of the Republic of Cyprus, without prejudice to any mandatory consumer protections available to you under the law of your country of residence.

---

## 14. Apple App Store — required provisions

The following provisions apply because the App is distributed through the Apple App Store:

- **Parties.** These Terms are concluded between you and the Developer only — not with Apple Inc. ("Apple"). The Developer, not Apple, is solely responsible for the App and its content.
- **Licence scope.** The licence granted to you is limited to a non-transferable licence to use the App on any Apple-branded products that you own or control, as permitted by the Usage Rules set forth in the App Store Terms of Service, except that the App may be accessed and used by other accounts associated with you via Family Sharing or volume purchasing, where available.
- **Maintenance and support.** The Developer is solely responsible for any maintenance and support of the App. Apple has no obligation whatsoever to furnish any maintenance and support services with respect to the App.
- **Warranty.** The Developer is solely responsible for any product warranties, whether express or implied by law, to the extent not effectively disclaimed. In the event of any failure of the App to conform to any applicable warranty, you may notify Apple, and Apple will refund the purchase price of the App (if any) to you. To the maximum extent permitted by applicable law, Apple has no other warranty obligation whatsoever with respect to the App, and any other claims, losses, liabilities, damages, costs, or expenses attributable to any failure to conform to any warranty are the sole responsibility of the Developer.
- **Product claims.** The Developer, not Apple, is responsible for addressing any claims by you or any third party relating to the App or your possession and/or use of the App, including (i) product liability claims; (ii) any claim that the App fails to conform to any applicable legal or regulatory requirement; and (iii) claims arising under consumer protection, privacy, or similar legislation, including in connection with the App's use of AI features.
- **Intellectual property claims.** In the event of any third-party claim that the App or your possession and use of the App infringes that third party's intellectual property rights, the Developer, not Apple, will be solely responsible for the investigation, defence, settlement, and discharge of any such claim.
- **Legal compliance.** You represent and warrant that (i) you are not located in a country that is subject to a U.S. Government embargo, or that has been designated by the U.S. Government as a "terrorist supporting" country; and (ii) you are not listed on any U.S. Government list of prohibited or restricted parties.
- **Developer contact.** Questions, complaints, or claims regarding the App should be directed to: Uladzislau Dudarau, **uladzislau.dudarau@gmail.com**.
- **Third-party terms.** You must comply with applicable third-party terms of agreement when using the App — for example, your wireless data service agreement.
- **Third-party beneficiary.** Apple and Apple's subsidiaries are third-party beneficiaries of these Terms, and upon your acceptance of these Terms, Apple will have the right (and will be deemed to have accepted the right) to enforce these Terms against you as a third-party beneficiary thereof.

---

*TaxWizard AI is an informational checking tool for professionals. It is not tax, legal, or accounting advice. Every figure is produced by a deterministic calculation engine from data read with the help of AI — verify it against your source documents before you act on it.*

© 2026 Uladzislau Dudarau. All rights reserved.

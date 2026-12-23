---
title: What's New
description: New Workflow Docs features and improvements for advocates, clients, and template authors.
---

# What's New

Here are the latest Workflow Docs features and improvements.

## Version 1.6.8 — December 23, 2026

### Usage and e-signature reports

Staff with reporting access can see how many requests their organization sent,
which templates and enclosures advocates used, and how many requests clients
completed. The **Usage Activity** report shows email and text delivery separately
but counts a request sent both ways only once. You can filter the results by
date and export them to CSV or Excel.

### Optional signing receipts

You can include a short signing receipt with documents you download or save to
a case. Receipts are off by default. Either way, Workflow Docs keeps the full
signing record. Authorized staff can download it from **E-Signature Audit**.
Contact information, IP addresses, and device details stay off shared receipts.

- [Usage and E-Signature Reports](/docs/reports)
- [Signing records](/docs/multi-party-signature#signing-records)

## Version 1.6.7 — December 4, 2026

### Docassemble update

Workflow Docs updated its development environment to Docassemble 1.10.18.
This maintenance release did not change the steps for advocates or clients.

## Version 1.6.6 — December 3, 2026

### Collect signatures from the case workspace

Advocates can prepare a PDF or Word document, place signature and initial fields
for each person, and send individual invitations. Each person can review and
sign on their own schedule. Advocates can track delivery and completion in the
workspace and download the signed PDF when everyone has signed.

### Easier upload retries and clearer expired links

Clients can retry an upload without losing their files or notes. If a link has
expired or closed, the page replaces the old form with instructions in English
or Spanish and moves keyboard focus to the next action. We also fixed a problem
that could send advocates repeated emails about the same upload.

- [Request Client Documents](/docs/request-documents)

## Version 1.6.5 — November 23, 2026

### Start a new LegalServer workflow without resetting an earlier one

Administrators can point LegalServer to new launchers for document assembly,
bankruptcy, and pro bono cases. Each launch starts a separate session, so
opening another matter in the same browser leaves earlier signing and resume
links intact.

## Version 1.6.4 — November 19, 2026

### Work with Clio Manage or without a case management system

In addition to LegalServer, organizations can now use Clio Manage or work
without a connected case management system. Advocates can search for a Clio
matter or create and edit standalone cases in Workflow Docs.

### Signing previews load in the background

Workflow Docs now prepares the document preview in the background when a
client opens the signing screen.

## Version 1.6.3 — October 23, 2026

### More time to sign

New signing links now last 14 days by default. Emails and text messages explain
when the link expires and how to request a replacement. Existing links keep
their original expiration dates.

## Version 1.6.2 — September 25, 2026

### Replace a template without creating a duplicate

Template Manager now preserves spaces, punctuation, and accents in uploaded
filenames. Uploading an updated `Fee Agreement.docx` replaces the existing
template instead of creating a second file named `Fee_Agreement.docx`.

## Version 1.6.1 — September 15, 2026

### Open document requests from LegalServer

Advocates without administrator or developer privileges can now open the
correct matter’s document portal after signing in through a valid LegalServer
launch.

## Version 1.6.0 — September 13, 2026

### A shared checklist for each LegalServer matter

Advocates and clients can return to the same matter portal to see which
documents are still needed. Clients can add a note to each upload. Advocates
can mark any active request complete, even after asking for a corrected copy.

### Turn phone photos into one PDF

Clients can photograph a document one page at a time, rotate or reorder the
pages, and combine them into a single PDF before submitting it.

- [Upload a multi-page document with a phone](/docs/request-documents#upload-a-multi-page-document-with-a-phone)

### Language choices during in-person signing

Workflow Docs keeps the signer’s chosen language throughout in-person signing
and returns to the advocate’s language afterward. The review and signing screen
is now available in Spanish.

## Version 1.5.7 — September 7, 2026

### Faster setup for fillable PDFs

Workflow Docs can automatically map compatible AssemblyLine and ALWeaver PDF
field labels. Template authors can use an optional YAML sidecar to override or
extend those mappings, and advocates can review the detected mappings before
continuing.

- [PDF templates and field mappings](/docs/pdf-templates)
- [Assemble Documents workflow](/docs/assemble-documents)

### More control over template-tool links

Template Manager shortcuts now respect template-management privileges, and
organizations can hide the DOCX Template Builder shortcut when they do not want
it displayed. Direct access to these tools remains protected by authentication
and privilege checks.

- [Administrator Guide](/docs/admin-guide)
- [Template Author Guide](/docs/template-author-guide)

## Version 1.5.6 — August 27, 2026

### Clearer progress through workflows

Document assembly, document requests, and questionnaires now show clearer
progress sections, so advocates and clients can tell where they are and what
comes next.

- [Assemble Documents workflow](/docs/assemble-documents)
- [Request Client Documents workflow](/docs/request-documents)
- [Send Client a Questionnaire](/docs/send-questionnaire)

### More control over questionnaire results

Questionnaires can upload supporting documents to the LegalServer matter, send
them to the advocate by email when their combined size is at most 15 MB, or
provide a download link when they are larger. Advocates can also use selected
case information for AI-assisted suggested questions.

[Learn more about questionnaires](/docs/send-questionnaire)

### Cleaner optional text in templates

Template authors can use `fix_punctuation` with `ask` and `request` fields to
avoid awkward spacing or punctuation when optional answers are inserted into a
document.

- [Template variables and filters](/docs/template-variables)
- [The `| request` filter](/docs/request-filter)

## Version 1.5.5 — August 22, 2026

### Collect information in fillable PDF templates

Workflow Docs can now use fillable PDF templates that collect information from
clients and other requestees. PDF and DOCX templates can be used together in
the same workflow.

[Learn more about PDF templates](/docs/pdf-templates)

## Version 1.5.4 — August 18, 2026

### Better follow-up on document requests

When a document request is sent, Workflow Docs can record it in LegalServer.
When the request is complete, the advocate can receive an email notification.

[Learn more about requesting client documents](/docs/request-documents)

## Version 1.5.3 — August 6, 2026

### Clearer recovery when a document cannot be uploaded

If a completed document cannot be uploaded to LegalServer, the final screen
explains what happened and provides a download link so the document is not lost.

- [Assemble Documents workflow](/docs/assemble-documents)
- [Request Client Documents](/docs/request-documents)

## Version 1.5.0 — July 22, 2026

### More language and delivery choices

Organizations can offer clients more language options in their workflows, and
signing requests can be sent by SMS when that option is enabled.

- [Advocate Guide](/docs/advocate-guide)
- [Administrator Guide](/docs/admin-guide)

### More flexible document delivery

Advocates can download generated documents when needed, including printable
copies for workflows that do not use electronic signing.

[Learn more about assembling documents](/docs/assemble-documents)

## Version 1.4.5 — July 3, 2026

### Print-ready documents and follow-up actions

Templates can produce print-ready documents, and template authors can set up
useful follow-up actions—such as updating a case or adding a case note—when a
document is completed.

- [Assemble Documents workflow](/docs/assemble-documents)
- [Template Companion Actions](/docs/template-actions)

## Version 1.4.1 — June 27, 2026

### QR codes for helpful resources

Template authors can add a tailored list of community resources, including QR
codes that clients can scan from a printed document.

[Learn more about link enclosures](/docs/link-enclosures)

## Version 1.3.0 — April 23, 2026

### Collect information and signatures from multiple people

A single document workflow can now send each client, witness, or other
requestee a personal link to review documents, provide their information, and
sign. Workflow Docs tracks the requests and assembles the completed documents.

[Learn more about multi-party signing](/docs/multi-party-signature)

## Before Version 1.3.0 — 2025–early 2026

### Client document requests

Advocates can send clients a checklist of needed documents and collect uploads
through a secure link.

[Learn more about requesting client documents](/docs/request-documents)

### AI-assisted questionnaires

Advocates can send a questionnaire to a client, let the client answer in their
own language, and receive a synthesized summary with the completed workflow.

[Learn more about client questionnaires](/docs/send-questionnaire)

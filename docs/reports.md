# Usage and E-Signature Reports

Open [**Reports**](https://app.workflowdocs.com/wfd/reports) from the portal or Template Manager. On a dedicated server, use `/wfd/reports` on your own host.

Choose **Usage Activity** to see how often your organization uses a workflow, or **E-Signature Audit** to investigate a particular signature. Both tabs use **UTC** dates. Set the date range and filters before exporting to **CSV** or **Excel**.

If you don't see **Reports**, check your [organization access](/docs/admin-guide#3-managing-permissions). Users with `manage_templates` can report on organizations mapped to their email domain. Administrators and developers can report across organizations. Access to a client workspace alone does not grant organization-wide reporting access.

## Usage Activity

Filter by organization, user, department, or document type. Use **Activity Over Time** to spot changes, then check the breakdowns for the underlying counts.

### What counts as a request?

Suppose you ask one client for three documents in a single notice sent by email and SMS. If both channels succeed, the report shows **one request, three documents**. It counts the request once under **Email and SMS**, but includes it in both the email total and the SMS total. Don't add those totals to calculate requests.

- **Document requests** count successful notices per recipient. Unsent tasks and failed notices don't count. Resending a portal notice counts as a new request. An assembly signing notice without supporting documents counts as one request and zero documents.
- **Questionnaires** count at the first successful invitation, or when the recipient first confirms a copied link. Renewing the link or sending through a second channel doesn't add another questionnaire.
- **Delivery** reflects what succeeded, not what you selected. If only the text goes through, the request appears under **SMS only**. **Direct link** means a manually shared link (including **Show URL** in Assemble Documents). **Unknown / legacy** means the channel wasn't recorded. The breakdown excludes reminders, completion notices, and in-person signing.

### How is completion calculated?

The date range selects requests sent during that period. Their status reflects what has happened since, so a request sent in June and completed in July appears as complete in June's report.

Completion rate is **completed ÷ (completed + pending)**. Cancelled requests don't lower the rate. A portal request is complete when all remaining items have been accepted. If all items are cancelled, the request is cancelled. Average questionnaire completion time excludes copied links and requests whose send time was inferred at completion.

### Templates and enclosures

Workflow Docs counts prepared PDF and DOCX templates, not YAML sidecars or AI drafts. Keep the same filename when replacing a template to preserve its reporting history. Enclosures count when the confirmed selections first appear in the generated document, even if signing is still pending. Enclosures with the same title and link are grouped across templates within an organization.

Usage tracking starts when your server enables it. Workflow Docs doesn't reconstruct earlier sends from creation dates. Sessions without a LegalServer launch or portal case are excluded because they can't be attributed to an organization.

## E-Signature Audit

Open [**E-Signature Audit**](https://app.workflowdocs.com/wfd/reports?tab=signatures) and narrow the results by organization, signer, document title, advocate, delivery method, or source (**Portal** or **Interview**). Older requests may have only partial evidence.

For a single case, open the signing request in the **Client workspace** and expand **Audit trail** after someone signs. You can download the audit PDF or export the records as CSV or Excel. This also works for assembly requests linked to that workspace.

:::caution
The full audit PDF is private. It can include delivery addresses or phone numbers, IP addresses, device and server details, invitation and identity confirmation times, consent, signing times, and the source PDF's digital fingerprint. Treat it as sensitive case information. To give signers a summary instead, opt in to a [signing record](/docs/multi-party-signature#signing-records) before sending. Workflow Docs collects audit evidence either way.
:::

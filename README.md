# AI Accounts Payable Invoice Intake (n8n)

An n8n workflow that reads supplier invoices from Gmail, extracts the data with AI, checks it with code, and records it in Google Sheets for a person to review.

**Status:** in testing. Try it with sample invoices before you use it with real ones.

It never pays or approves an invoice. Every new row is saved as `Unpaid` and `Approved for Payment: No`.

## What it does

1. Finds unread emails with a Gmail label.
2. Reads PDF, scanned PDF, DOCX, XLSX, XLS, CSV, TXT, HTML, PNG and JPG files, or the email body.
3. Extracts vendor, invoice number, dates, currency, total, terms, payment method and line items.
4. Validates the result: arithmetic, dates, currency, payment terms and missing fields. It does not guess unclear values. It leaves them blank and flags them.
5. Detects duplicates by vendor and invoice number.
6. Writes to Google Sheets and reads the rows back to confirm them.
7. Emails the reviewer once about anything that needs attention.
8. Marks the email as read only after the writes are confirmed.

## Setup

1. Upload `invoice_tracker_template.xlsx` to Google Drive and open it as a Google Sheet.
2. In n8n, import `workflow.json`.
3. Open **Run Configuration** and set `spreadsheetId`, `reviewerEmail`, `gmailLabel` and `timezone`.
4. Connect your Gmail, Google Sheets and OpenAI credentials in the nodes that need them. Choose a model your OpenAI account can use.
5. Create the Gmail label and add it to a test email. You can attach `sample-invoice.pdf`, which has synthetic data.
6. Select **Run Manually** and execute. Publish the workflow when the result is correct.

The schedule runs on weekdays at 8:00 in the n8n instance time zone.

## Design decisions

- **AI extracts, code decides.** Validation and duplicate checks are plain JavaScript.
- **Safe to run again.** A processed document reuses its saved result, with no second AI call, row or alert.
- **Stops before writing if AI is unavailable.** Missing credits or a bad API key do not create empty rows.

## Limitations

- A PDF with several pages is split only when each page is clearly a separate invoice. Other multi-page PDFs go to manual review.
- A duplicate is the same vendor and invoice number, even if the amount is different. It goes to review.
- Password-protected files, macro files and old `.doc` files are not opened.

## Privacy

Invoice content is sent to OpenAI. Do not commit real invoices, sheet IDs, emails or credentials to a public repository.

## License

MIT. See [LICENSE](LICENSE).

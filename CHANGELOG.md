# Changelog

## 2.0.0

### Fixed
- Amounts in currencies with no usual decimals, and more currency symbols.
- Day and month order when another date in the invoice makes it clear.
- Arabic text extracted in reverse order.
- Total, date and vendor checks against the source text.
- An unavailable AI service stops the run before any row is written.
- Processed Date is saved as a plain date.

### Added
- Checks for due date and payment terms that do not match, and for conflicting terms.
- Suggested due date and overdue note, for review only.
- Flags for a missing Bill To company or supplier email.
- Email receipt time read from Gmail.
- Spreadsheet, reviewer email, label and time zone set in one node.

### Changed
- Quotes are never recorded as payable invoices.
- An optional knowledge-base tool was removed.

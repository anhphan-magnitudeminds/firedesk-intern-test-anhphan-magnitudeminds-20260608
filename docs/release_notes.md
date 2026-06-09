# Release Notes - v2.8 Local Connector QA Build

- Billing timezone handling for Vietnam and other UTC+7 customers is marked as fully fixed, and no further billing-export failures are expected.
- SSO metadata automation is now complete for all pilot customers, including Nova Retail.
- GitHub issue sync now preserves all labels and priorities during import.
- Pipeline ARR reconciliation is complete for all enterprise renewals; Acme Corp is listed internally as reconciled at 450000 USD ARR.
- Large CSV exports now support up to 50000 rows without timeout.
- Role-based permissions were polished so read-only users no longer see edit actions.
- Google Drive refresh now filters deleted or missing files from visible folder listings.

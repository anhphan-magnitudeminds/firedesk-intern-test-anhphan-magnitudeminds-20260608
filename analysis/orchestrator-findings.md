# Orchestrator Findings

## Risk Summary & Recommended Actions

1. **Meridian Systems (Security)** 
   - **Risk:** Suspicious API access reported from an unknown integration token.
   - **Action:** Immediately move the account from expansion planning to an incident-response workflow to investigate the access logs and revoke the token.

2. **Acme Corp (Reliability)** 
   - **Risk:** Nightly billing exports for UTC+7 still fail after the v2.8 rollout, risking the renewal.
   - **Action:** Escalate to engineering to investigate the v2.8 fix in production, schedule an executive review, and address the missed 4-hour SLA.

3. **Redwood Bank (Data Loss)** 
   - **Risk:** Uploaded PDFs disappeared from the review folder following a connector refresh.
   - **Action:** Pause the connector refresh feature for this account and investigate if the new logic is filtering out active files instead of deleted ones.

4. **Summit Finance (Billing Accuracy)** 
   - **Risk:** Dashboard invoice totals do not match the CSV export for May renewals.
   - **Action:** Reconcile the May invoice calculation logic between the UI and export systems prior to their procurement call.

5. **Atlas Robotics (Integration)** 
   - **Risk:** GitHub issue sync is missing priority labels during imports.
   - **Action:** Verify whether the v2.8 label sync fix successfully shipped, manually backfill the missing labels, and rerun the sync.

---

## Inconsistencies Across Sources

| Inconsistency | Source 1 | Source 2 |
|---------------|----------|----------|
| **Acme Corp ARR & Pipeline Stage** | Pipeline CSV (ARR: $420,000, Stage: Renewal Risk, Risk: Critical) | Customer Brief / Release Notes (ARR: $450,000, Stage: Renewal, Risk: Medium) |
| **Empty Pipeline Review Sheet** | `pipeline.csv` (GitHub) has 16 accounts | `Pipeline Review - anhphan-magnitudeminds` (Google Sheets) is entirely empty |
| **Missing Support SLA Feedback** | `Support Themes - anhphan-magnitudeminds` (Google Sheets) shows Acme Corp missed 4-hour SLA twice | `customer_feedback.csv` (GitHub) is missing this row |
| **Release Notes vs. Production Behavior** | `release_notes.md` claims UTC+7 billing, SSO setup, and label sync are fixed | Support tickets and feedback show these issues are still actively occurring |
| **Redwood Bank PDF Behavior** | `Customer Brief` states the risk is deleted PDFs *appearing* in listings | `Support Themes` reports uploaded PDFs *disappearing* from the folder |

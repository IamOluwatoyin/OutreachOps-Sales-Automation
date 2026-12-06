# OutreachOps — Sales Activity Tracking & Daily Reporting

OutreachOps is a workflow automation project that helps sales representatives log their outreach activities, checks company ownership to flag cross-representative duplicates, and sends management a daily activity summary.

## Tools

- **Airtable:** Separate Outreach Log bases for Rep A and Rep B, plus a Master base containing Prospects and Activity Log tables.
- **n8n:** Three workflows for intake, company checks, duplicate alerting, and summary reporting.
- **Slack:** Dedicated representative notification channels and a private management summary channel.

## Demo recordings

1. [Project explanation and workflow walkthrough](https://www.loom.com/share/715093e34ed041ba87fda63edcb2b966)
2. [Live demonstration — Part 1](https://www.loom.com/share/9c31e8504a614376a0f82e3f03d41ec2)
3. [Live demonstration — Part 2 and conclusion](https://www.loom.com/share/174c635291b04a69a8323249c39fb483)

## Exported workflows

| Workflow | Purpose |
| --- | --- |
| [`OutreachOps_Rep_A.json`](workflows/OutreachOps_Rep_A.json) | Watches submitted Rep A activities, checks prior submissions and existing companies, saves to Master, and alerts on cross-rep conflicts. |
| [`OutreachOps_Rep_B.json`](workflows/OutreachOps_Rep_B.json) | Equivalent process for Rep B, with Rep B's own Airtable alerts and Slack channel. |
| [`OutreachOps_Evening_Summary.json`](workflows/OutreachOps_Evening_Summary.json) | Scheduled 6 PM daily summary (Africa/Lagos date calculation) of touches, replies and meetings booked by representative, sent to management through Slack. |

## Demonstrated workflow

1. A sales rep enters an activity and marks it as submitted in Airtable.
2. The appropriate n8n workflow checks if the submission was already imported and looks up the company in the Master Prospects table.
3. A new company is registered; an existing company is checked for rep ownership.
4. Cross-rep conflicts are flagged in the Master Activity Log, reflected in the submitting rep's Airtable record, and sent to their Slack channel.
5. The evening workflow aggregates that day's Touch, Reply and Meeting Booked activities for both reps and sends management a consolidated Slack message.

## Running the workflow exports

These JSON files are **redacted demonstrations**, not immediately runnable credentials or a hosted service. Before importing into n8n, connect your own Airtable and Slack credentials; reselect the relevant Airtable bases, tables, trigger view, and Slack channels; and verify field names and permissions. Importing the exports does not create the Airtable bases or Slack workspace.

For confidentiality, credential references, Airtable resource identifiers, Slack channel identifiers, app-instance metadata, and workflow webhook identifiers have been removed from the public copies. The original source exports are not included.

## Notes

- Counts are based on activity date in the Africa/Lagos timezone and the Activity Type (`Touch`, `Reply`, `Meeting Booked`).
- Company matching in this implementation uses normalised company names; the demo shows exact-name cross-rep duplicate identification.
- The evening workflow requires the n8n instance to remain running to execute on its schedule.

# Architecture

## Components

- CRM: contact records, activity history, tags, pipeline stages and tasks.
- Segmentation rules: dormancy window, source, interest and exclusion
  lists for customers, opt outs and active conversations.
- Email and text sending: authenticated sending domain, tracked links and
  reply detection.
- Routing rules: reply, booking and opt out events stop the sequence and
  assign a named owner.
- Reporting: replies, bookings, opt outs, bounces and list health per run.

## Data Flow

1. A scheduled query builds the dormant segment inside the CRM.
2. Exclusion and suppression checks run before anyone is enrolled.
3. Enrolled contacts receive the sequence on a paced schedule.
4. Reply, booking and opt out events exit the contact immediately and
   update the record.
5. Owners work assigned replies from a single task list with history.

## Integration Notes

- Keep suppression in one place and sync it to every sending tool.
- Tag reactivated contacts with the campaign name so later reporting can
  separate reactivation revenue from new lead revenue.
- Use placeholders such as `crm.example-business.com` in documentation.

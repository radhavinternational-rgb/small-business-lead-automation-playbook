# Small business lead automation playbook

A practical implementation guide for teams that receive enquiries from website forms, WhatsApp, ads or inbound calls. Use it to agree on a sales process before buying or building a CRM or AI agent.

## Start with one reliable lead path

A useful first release captures the enquiry, records who is responsible and makes sure a failed notification never loses the lead.

```mermaid
flowchart LR
    A[Website / ad / inbound call] --> B[Validate input and consent]
    B --> C[Save lead in CRM]
    C --> D[Assign an owner]
    D --> E[Respond or schedule follow-up]
    E --> F[Qualified / quoted / closed]
    C --> G[Notification queue]
    G --> H[Retry failures without duplicate leads]
```

### Minimal CRM fields

| Field | Purpose |
|---|---|
| lead_id | Internal immutable identifier |
| source + source_event_id | Identify where the enquiry arrived and prevent duplicate imports |
| name | Optional until provided |
| contact method | Phone OR email; do not invent missing data |
| enquiry | What the customer actually needs |
| consent status | Record permission and preferred channel |
| owner + next action | Clear responsibility and follow-up |
| status | New, contacted, qualified, quoted, won or lost |

Keep the event ID separate from the contact record. Two enquiries from the same person can concern different products. A retry of one event should not create a second lead.

## WhatsApp and voice-agent launch checklist

1. Start with a narrow knowledge base containing approved services, actual prices, operating hours and escalation contacts. Never let the model invent a price or promise.
2. Confirm the customer has given appropriate permission for any follow-up; respect opt-outs.
3. Ask one question at a time. If a person declines to share their number, answer the enquiry and offer another contact method.
4. Save incoming leads before attempting outbound notifications. Retry failure with the same event ID.
5. Offer a human handoff when the question is unsupported, the customer requests a person or the bot cannot resolve the issue.
6. Test real language variations, interruptions, background noise and ambiguous dates. Simulate failures without contacting real customers.
7. Assign one person to review unresolved questions, incorrect answers and delivery failures each week.

Download the [agent acceptance-testing worksheet](agent-qa-checklist.csv) and record actual outcomes before launch.

## Measure what matters

| Metric | How to measure |
|---|---|
| Response time | First meaningful response timestamp minus enquiry timestamp |
| Lead acceptance rate | Leads with valid contact and a relevant request ÷ all incoming leads |
| Qualified-to-demo rate | Booked demos ÷ qualified leads |
| Notification delivery | Successful sends ÷ attempted sends |
| Missed handoffs | Unresolved requests needing humans, without a recorded handoff |

Report the measurement period and the sample size. Do not treat clicks, bot conversations or unverified enquiries as confirmed sales. A quick first reply is helpful; a correct answer and a reliable next step matter more.

## Example: an enquiry after business hours

A visitor asks about an installation on Sunday night. The agent answers from approved information, asks for a preferred contact method, saves the enquiry and tells the visitor when the team will reply. If WhatsApp delivery fails, the record remains available to the team. On the next working day, the assigned owner sees the enquiry and follows up through the agreed channel.

## Resources

- [PixelPro India](https://pixelproindia.in/) — digital marketing, website development and lead acquisition.
- [PixelPro AI](https://aipixelproindia.com/) — WhatsApp chatbot and AI voice-agent implementation.

These are planning templates, not a production integration, a substitute for privacy review or a promise of leads or sales. Copy the blank worksheet for your own internal acceptance testing; keep customer data and credentials out of public repositories.

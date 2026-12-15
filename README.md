# SchedulingKit

Provide a public SchedulingKit booking link and ask for available times in your timezone.
The owner chooses Customer booking or Workspace management independently in Settings > Integrations > AI assistants.
For admin tools, use OAuth in ChatGPT, Claude web, Perplexity or Mistral. Choose a workspace connection in Settings.
The LM Studio, OpenCode, Open WebUI and Mistral sample configurations in this archive are for public booking.
Other clients that support secure Bearer headers can use a scoped workspace API key
on the workspace-specific /mcp/booking/{team} URL copied from Settings. Never put keys in this package.
Never enter credentials in a chat. Disconnect in Settings > Profile > Security.
Customers finish booking in SchedulingKit. Authorized admins can confirm changes to free appointments.

## Actions and permissions

Authorized workspace users can create, reschedule and cancel bookings, change recurring visits, edit clients and availability, and update event types. Changes can notify attendees. Staff invitations send email. Owners can change staff roles and access. Activating workflows can send email or SMS. Checkout links require completion in SchedulingKit. The server does not collect payments or issue refunds.

[Setup and access](https://app.schedulingkit.com/assistant-guide.html) · [Support](https://schedulingkit.com/contact-us)

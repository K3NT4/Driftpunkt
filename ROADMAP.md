# Roadmap

Track what's in progress, what's planned, and what's shipped. Priorities may change as work progresses.

## In progress

Driftpunkt 2.0.6 closes out 2026. Thank you to everyone who tested an upgrade, reported an issue or shared how your team works. Happy New Year!

## Planned next

### 2027 priorities after 2.0.6

- **Manage “Next step” from the admin page.** Show the callout above Ticket settings by default. Give admins a setting to hide it for everyone or turn it back on.
- **Move tickets before removing a company.** Let admins and super admins transfer all of a company's tickets to another company under the same parent company before removing the original company.
- **Show all assigned technicians.** Make the names of the primary and supporting technicians available in the assigned-ticket list and ticket detail view, including when the list shows a count such as “+1”.
- **Match email replies by thread.** Link staff replies to the correct ticket even when the ticket number has been removed from the email.
- **Reply templates.** Ready-made replies that technicians and coordinators can insert, edit and send, with placeholders such as customer name and ticket number.
- **Major incidents and service status.** Link reports about the same disruption to one main ticket so staff can update and resolve them together. Show the disruption on the status page and in the customer portal.
- **Tickets linked to inventory.** Connect a ticket to a computer or other device and see each device's ticket history.

## Later

- **Compact text formatting tools.** Arrange the comment editor's formatting controls in fewer rows so there is more room to write.
- **Time tracking.** Log time on tickets, mark it as billable or not, and see time per company in monthly reports.
- **Recurring tickets.** Create routine tickets automatically on a schedule, such as a weekly backup check.
- **Integrations.** An API that can create tickets, and webhooks for monitoring tools and chat notifications.

## Ideas to explore

- **Remember queue filters.** Keep the selected filters and sort order when staff return to the queue from a ticket.
- **Notify supporting technicians.** Review existing assignment notifications and consider sending supporting technicians a direct ticket link when they are added.
- **Warn before sending an outdated reply.** Alert staff if a customer or colleague has replied since they opened the ticket, and keep their draft while they review the latest conversation.
- **Report customer satisfaction over time.** Use existing ticket feedback to show ratings, response counts and response rates by period, with a company filter.
- **Ask conditional questions in customer forms.** Show follow-up fields based on the request type or earlier answers, such as a printer name and error code for a printer issue.
- **Add approval steps for selected requests.** Let designated approvers approve or decline requests such as access changes or purchases before work proceeds.

## Recently released

### 2.0.6 – Reliable backups and safer upgrades · 26 December 2026

- The updater checks PHP, dependencies, permissions, free space and pending jobs. It flags web roots that need a manual check.
- Before replacing code, it checks staged files and verifies the new backup against the original files. The run log explains how to recover from failures.
- Job cleanup can remove old staging directories while preserving backups and pending work.
- Symfony 8.1 received patch updates and Twig moved to 3.32.1. No new database migrations.

### Earlier releases

- **2.0.5** – Security updates for dependencies, Apache file access and release packaging.
- **2.0.4** – Guides for technicians and ticket coordinators, and readable buttons in the coordinator queue.
- **2.0.3** – Seasonal themes and a choice of start page after sign-in.
- **2.0.2** – More control over the technician dashboard and menu counts.
- **2.0.1** – Custom addons for the homepage, customer portal and technician dashboard.

See [GitHub Releases](https://github.com/K3NT4/Driftpunkt/releases) for release notes and downloads.

## Suggestions

Missing something? [Suggest a feature or improvement](https://github.com/K3NT4/Driftpunkt/issues/new?template=feature-or-improvement.md).

# Frappe Helpdesk wiki

Notes and upgrade guides for people running or extending Helpdesk.
For product documentation see [docs.frappe.io/helpdesk](https://docs.frappe.io/helpdesk).

## Upgrade guides

- [Migrating customizations from HD Ticket Comment to Comment](https://github.com/frappe/helpdesk/wiki/Migrating-customizations-from-HD-Ticket-Comment-to-Comment) — ticket comments, activity and notifications moved to their core equivalents in [#3700](https://github.com/frappe/helpdesk/pull/3700). Read this if you have custom code against `HD Ticket Comment`, `HD Ticket Activity` or `HD Notification`.
- [Migrating customizations for ticket field permissions](https://github.com/frappe/helpdesk/wiki/Migrating-customizations-for-ticket-field-permissions) — `HD Ticket` fields moved to permission levels 7 and 8, and customers can change only a few fields after raising a ticket, in [#3544](https://github.com/frappe/helpdesk/pull/3544). Read this if you have custom code that reads or saves tickets as a customer, or reads `hide_from_customer`.
- [Migrating to the new customer portal](https://github.com/frappe/helpdesk/wiki/Migrating-to-the-new-customer-portal) — the customer portal and the customer knowledge base moved out of the agent portal into a Studio portal at `/help`, and articles got their own access level, in [#3846](https://github.com/frappe/helpdesk/pull/3846) and [#3847](https://github.com/frappe/helpdesk/pull/3847). Read this before you upgrade a self-hosted site, or if you have custom code against the knowledge base API or the old customer pages.
- [Migrating customizations for ticket source](https://github.com/frappe/helpdesk/wiki/Migrating-customizations-for-ticket-source): the `via_customer_portal` checkbox on `HD Ticket` became a `source` field (Email or Portal) in [#3919](https://github.com/frappe/helpdesk/pull/3919). Read this if you have scripts, SLA or assignment conditions, reports, Insights dashboards, integrations or custom apps that use Via Customer Portal.

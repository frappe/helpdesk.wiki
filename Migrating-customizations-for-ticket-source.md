As of [#3919](https://github.com/frappe/helpdesk/pull/3919), the `via_customer_portal` checkbox on `HD Ticket` is replaced by a **Source** field. This guide covers what the update changes for you and how to update anything that still uses the old field.

**You can skip most of this guide if** your site has no scripts, reports, Insights dashboards, integrations or custom apps that read "Via Customer Portal". Read [What changed](#what-changed), then run the [checks after you upgrade](#after-you-upgrade).

## What changed

| Before | Now |
|---|---|
| `via_customer_portal` (Check): 1 or 0 | `source` (Select): `Email` or `Portal` |
| `via_customer_portal = 1` | `source = "Portal"` |
| `via_customer_portal = 0` | `source = "Email"` |

- `source` is read-only, defaults to `Email` and is a standard filter in the agent list. Like the old field, it sits at permission level 8, so customers cannot read or filter on it.
- Tickets raised on the portal, through `helpdesk.helpdesk.doctype.hd_ticket.api.new` or by a customer through the API get `Portal`. Tickets raised by agents count as `Portal` too, the same as before.
- Tickets from email, and tickets inserted from code that does not set `source`, get `Email`.
- The old field is gone from the doctype. It is not kept as a mirror, so nothing updates it any more.

A Select can hold more than two channels. WhatsApp ([#3920](https://github.com/frappe/helpdesk/pull/3920)) is the next one, so write checks for one channel (`source == "Portal"`) rather than "not portal".

## What the update migrates for you

The patch `set_ticket_source` runs on `bench migrate`:

- **Tickets.** Every ticket gets a Source: `Portal` where `via_customer_portal` was 1, `Email` for the rest.
- **Saved views.** Agent views that filter or sort on Via Customer Portal now use Source.
- **SLA and Assignment Rule conditions** on `HD Ticket`:
  - Conditions made in the condition builder are rewritten, both the builder state and the python condition.
  - Python conditions that check the field on its own are rewritten:

    | Before | After |
    |---|---|
    | `doc.via_customer_portal` | `doc.source == 'Portal'` |
    | `not doc.via_customer_portal` | `doc.source == 'Email'` |
    | `via_customer_portal and doc.status == "Open"` | `source == 'Portal' and doc.status == "Open"` |
    | `not (doc.via_customer_portal and doc.priority == "High")` | `not (doc.source == 'Portal' and doc.priority == "High")` |

  - Python conditions that compare the field are **left as they are**, because a blind rewrite could change what they mean. Move these yourself (see [SLA and Assignment Rule conditions](#sla-and-assignment-rule-conditions)):
    - `doc.via_customer_portal == 1`, `!= 0`, `> 0`
    - `doc.via_customer_portal in (1,)`, `is True`
    - `doc.get("via_customer_portal")`, `doc["via_customer_portal"]`

Rules are rewritten without changing their modified time. Nothing else is migrated.

On sites that already have tickets, agent managers see a one-time **Fieldname changed** notice in the sidebar. Its dialog lists what still uses the old field, links to each one, and has a **Copy fix prompt** button for a coding agent. **Got it** hides it for every manager.

## What you need to update

A leftover never raises an error by itself. The old name just reads as empty, or as a stale value from the database (see [The old column](#the-old-column)), so rules stop matching and charts show the wrong numbers without any warning.

### Scripts

HD Form Scripts, Client Scripts and Server Scripts are not rewritten. In each one:

| Language | Before | After |
|---|---|---|
| Python | `doc.via_customer_portal` | `doc.source == "Portal"` |
| Python | `not doc.via_customer_portal` | `doc.source == "Email"` |
| Python | `doc.via_customer_portal = 1` | `doc.source = "Portal"` |
| JavaScript | `doc.via_customer_portal` | `doc.source === "Portal"` |
| JavaScript | `!doc.via_customer_portal` | `doc.source === "Email"` |
| Filters | `{"via_customer_portal": 1}` | `{"source": "Portal"}` |
| SQL | `via_customer_portal = 1` | `source = 'Portal'` |
| Jinja | `{% if doc.via_customer_portal %}` | `{% if doc.source == "Portal" %}` |

### SLA and Assignment Rule conditions

Open each rule the notice lists and rewrite the condition with the table above. If the rule uses the condition builder, pick **Source** in the builder and save. Saving the form regenerates the python condition from the builder.

### Notifications, Webhooks, Custom Fields and Property Setters

- **Notification** and **Webhook** conditions on `HD Ticket`: rewrite with the python column above. Also check the message and subject of each Notification, which are Jinja.
- **Custom Fields** on `HD Ticket`: rewrite `depends_on`, `mandatory_depends_on` and `read_only_depends_on`. These are JavaScript expressions: `eval:doc.via_customer_portal` becomes `eval:doc.source === "Portal"`.
- **Property Setters** on `HD Ticket` whose value names the old field, such as a `depends_on` override.

### Reports, dashboards and email templates

The notice checks the SQL of reports, but these are not checked:

- **Report Builder** reports on `HD Ticket` with a Via Customer Portal column, filter or group by. Open each, swap the column for Source and save.
- **Dashboard Charts** and **Number Cards** on `HD Ticket` that filter on the old field.
- **Email Templates** and **Print Formats** that read `doc.via_customer_portal`.
- **Auto Email Reports** built on the reports above.

### Insights dashboards

Insights reads the `tabHD Ticket` table directly, and that table still has the old column (see [The old column](#the-old-column)). So Insights queries keep running, but **every ticket created after the upgrade has 0 in `via_customer_portal`**. A chart of portal tickets drops to zero from the day you upgrade, with no error.

In each workbook query on HD Ticket:

1. Sync the tables of your site's data source, so the `source` column shows up.
2. Replace the **Via Customer Portal** column with **Source**:
   - a filter `Via Customer Portal = 1` becomes `Source = Portal`, and `= 0` becomes `Source = Email`
   - a group by or a chart dimension on Via Customer Portal becomes Source. The labels change from 1 and 0 to Portal and Email.
3. In native SQL queries, use the SQL row of the table in [Scripts](#scripts). A `case when via_customer_portal = 1 then 'Portal' else 'Email' end` becomes just `source`.

The **Tickets by channel** chart on the Helpdesk dashboard already groups by Source.

### Custom apps and integrations

Search your apps for `via_customer_portal`:

```bash
grep -rn via_customer_portal apps/ --include=*.py --include=*.js --include=*.ts --include=*.vue --include=*.html --include=*.json
```

- **Reads** (`doc.via_customer_portal`, `frappe.get_all(..., fields=[...])`, `frappe.db.get_value`): use `source`. Reads that go to the database still find the old column, so they return stale values instead of failing.
- **Filters** (`filters={"via_customer_portal": 1}`, REST `?filters=`): use `{"source": "Portal"}`.
- **Writes.** Code that inserted portal tickets with `via_customer_portal = 1` now gets an `Email` ticket. Helpdesk then treats it as an email ticket: it sends the acknowledgement email if that is on, and agent replies use the email reply format. Set `source` instead:

  ```python
  frappe.get_doc({
      "doctype": "HD Ticket",
      "subject": subject,
      "description": description,
      "source": "Portal",
  }).insert()
  ```

  Tickets raised through `hd_ticket.api.new` or as a customer get `Portal` without this.
- **`doc_events` hooks** that branch on the old field: use `doc.source`.
- **Frontends** (frappe-ui pages, portal pages) that show or filter on the field: use `source`.
- **External integrations** that call `/api/resource/HD Ticket` with the old field in `fields` or `filters`, or set it on insert: update them the same way.

## The old column

Frappe does not drop a column when its field is removed, so `via_customer_portal` stays in `tabHD Ticket`:

- It keeps its values for tickets created before the upgrade.
- Tickets created after the upgrade get its default, 0.

That is why leftovers read stale values instead of failing. Once everything uses Source, you can drop it and every other column that no longer has a field:

```bash
bench --site <site> trim-tables --dry-run   # lists what would go
bench --site <site> trim-tables
```

After that, anything still reading the old column fails with an error, which makes leftovers easy to find. `trim-tables` drops such columns from every doctype, not only HD Ticket, and takes a backup first unless you pass `--no-backup`.

## After you upgrade

1. Open the **Fieldname changed** notice from the sidebar, as an agent manager, and fix everything it lists. To get the same list from the command line:

   ```bash
   bench --site <site> execute helpdesk.api.banners.get_scripts_using_old_source_field
   ```

   It prints nothing when nothing is left.

2. Check the places the notice does not cover. Run these in `bench --site <site> mariadb`:

   ```sql
   -- Report Builder reports
   select name from `tabReport`
   where ref_doctype = 'HD Ticket' and json like '%via\_customer\_portal%';

   -- dashboard charts and number cards
   select name from `tabDashboard Chart`
   where document_type = 'HD Ticket' and filters_json like '%via\_customer\_portal%';
   select name from `tabNumber Card`
   where document_type = 'HD Ticket' and filters_json like '%via\_customer\_portal%';

   -- notification messages and subjects
   select name from `tabNotification`
   where document_type = 'HD Ticket'
     and (message like '%via\_customer\_portal%' or subject like '%via\_customer\_portal%');

   -- email templates and print formats
   select name from `tabEmail Template` where response like '%via\_customer\_portal%';
   select name from `tabPrint Format`
   where doc_type = 'HD Ticket' and html like '%via\_customer\_portal%';
   ```

3. Grep your custom apps (see [Custom apps and integrations](#custom-apps-and-integrations)).
4. Update your Insights queries (see [Insights dashboards](#insights-dashboards)).
5. Raise one ticket from the portal and one by email. Check that their Source is Portal and Email, and that your SLAs, assignment rules and notifications pick them up as before.

## Rolling back

The old column still has the values from before the upgrade, so the previous Helpdesk version reads them again. Tickets created after the upgrade have 0 there, so they show as email tickets after a rollback. To carry them back first:

```sql
update `tabHD Ticket` set via_customer_portal = (source = 'Portal');
```

Rules and views the patch rewrote keep the Source version, and the previous version cannot read it. Change them back by hand.

## Checklist

1. Fix everything the **Fieldname changed** notice lists: scripts, SLA and assignment conditions, notifications, webhooks, custom fields, property setters and report SQL.
2. Run the SQL checks in [After you upgrade](#after-you-upgrade) for reports, charts, number cards, notification messages, email templates and print formats.
3. Update Insights queries to Source.
4. Replace `via_customer_portal` in custom apps and integrations, and set `source = "Portal"` where code raises portal tickets.
5. Raise a test ticket from the portal and one by email.
6. Optionally, run `bench trim-tables` once nothing reads the old column.

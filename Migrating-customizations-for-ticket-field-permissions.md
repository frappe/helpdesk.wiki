As of [#3544](https://github.com/frappe/helpdesk/pull/3544), `HD Ticket` fields use permission levels, and customers can change only a few fields after they raise a ticket. This guide tells you what to check and what to change.

**You can skip most of this guide if** your site has no custom code or scripts that touch tickets, no custom roles on `HD Ticket`, and no custom fields that customers should not see. Read [Permission levels](#permission-levels), [What Visible to does not do](#what-visible-to-does-not-do) and [Editable after creation](#editable-after-creation), then run the [checks after you upgrade](#after-you-upgrade).

**You need the whole guide if** you have any of these:

- server code, Server Scripts or HD Form Scripts that create or save tickets
- API integrations, bots or webhooks that write to tickets
- custom roles with rules on `HD Ticket`
- custom fields on `HD Ticket`

For the model behind the change, see [Permission levels in Helpdesk](https://docs.frappe.io/helpdesk/customization/perm-levels-in-helpdesk).

## What happened to your data

No ticket values changed and nothing was deleted. The update changes who can read and write each field. It also changes some template rows and permission rules, as described below.

## Permission levels

| Level | Customers | Agents | Fields |
|---|---|---|---|
| 0 | Fill on create. After that, only close and give feedback, plus rows marked [Editable after creation](#editable-after-creation) | Edit everything except `description` | `subject`, `status`, `description`, `template`, `feedback`, `feedback_extra`, `feedback_rating`, and **every custom field unless you changed its level** |
| 7 | Read. Fill on create only if the Default template shows the field | Edit | `raised_by`, `contact`, `customer`, `priority`, `ticket_type`, `agent_group`, `sla`, `status_category`, `response_by`, `resolution_by`, `on_hold_since`, `first_response_time`, `first_responded_on`, `first_response_failed_by`, `resolution_date`, `resolution_time`, `resolution_failed_by` |
| 8 | No access | Edit | `key`, `summary`, `resolution_details`, `agreement_status`, `service_level_agreement_creation`, `opening_date`, `opening_time`, `avg_response_time`, `total_hold_time`, `user_resolution_time`, `raised_outside_working_hours`, `last_agent_response`, `last_customer_response`, `email_account`, `via_customer_portal`, `is_merged`, `merged_with`, `ticket_split_from` |

Levels 1 to 6 are left free for your own scheme.

Frappe enforces these levels on every read path: `frappe.client.get`, `get_list`, `/api/resource`, Report View and helpdesk's own APIs leave out fields the user cannot read. Script and query reports that run raw SQL do not.

**Known gap.** The responses of `frappe.client.set_value`, `frappe.client.save` and `frappe.client.insert` still return every field, level 8 included. That is a Frappe issue and is being fixed separately. Until then, do not treat level 8 as secret from a customer who can call those methods.

### Custom fields

A custom field starts at level 0. That means every customer who can read the ticket can read the field through the API, and can **set** it when they create a ticket through the API. This holds even when the template hides the field.

For each custom field, decide:

| The field is | Set its level to |
|---|---|
| For customers to read and fill | 0 |
| For customers to read, but set only by agents or code | 7 |
| Internal: notes, flags, links to internal records, anything used for routing or SLA | 8 |

Change the level in **Customize Form** for **HD Ticket**. Raising a level does not change stored values.

After you raise a field's level, a customer's own changes to it are refused or reset. Code that sets it during a customer request has to follow [Hooks](#hooks) and [Saving a ticket as a customer](#saving-a-ticket-as-a-customer).

## Who counts as an agent

Helpdesk skips the customer rules for agents. Here is how it decides:

1. `Administrator` is always an agent.
2. If the user has an `HD Agent` record, the record decides: active is an agent, **inactive is not**, whatever roles the user holds.
3. With no record, the `Agent` or `Agent Manager` role makes the user an agent.

Watch for these cases:

- **Deactivated agents** are treated as customers. Any script or API key that still runs as them gets the customer rules.
- **A System Manager without an agent record or agent role** is exempt from the rules only when *creating* tickets. That exemption exists so **Pull Emails** keeps each email's sender. When they save an existing ticket, the customer rules apply, so almost any change is refused.
- **Bots and integration users** that update tickets must be active agents. Otherwise their updates raise `PermissionError`, and tickets they create are marked as raised by them from the portal.

Scheduled jobs and email pulls run as `Administrator` and are not affected.

## Template rows

| Before | Now |
|---|---|
| `hide_from_customer` (Check) | `visible_to`: `"Everyone"` or `"Agents"` |
| (none) | `editable_after_creation` (Check, default 1) |

During the update, a patch did the following:

- It set `visible_to = "Agents"` where `hide_from_customer = 1`, and `"Everyone"` on every other row.
- It also set `"Agents"` on rows for fields customers must never see: `key`, the SLA fields that the system sets, and any field at level 8.
- It left the old `hide_from_customer` column in the database. Frappe does not drop removed columns.

Neither new field reaches the browser. The template API sends only the rows the user may see. If your frontend code filtered on `hide_from_customer`, delete that filter.

Templates can no longer be renamed, because every visibility lookup finds a template by name.

### What Visible to does not do

**Visible to** controls helpdesk's own pages only: the portal ticket page, the new-ticket form and the agent details tab. The field is still returned by `/api/resource`, `frappe.client.get` and reports.

To hide a field from customers everywhere, raise its level to 8 (see [Custom fields](#custom-fields)). **Visible to** can narrow what a level allows, never widen it.

When you set a row to **Agents** on a field that is still readable at its level, helpdesk shows a notice saying so. The template still saves.

### Rows that now fail validation

Saving a template raises an error if a row:

- is `subject` (`status` and `agreement_status` were already refused)
- is set to **Everyone** for `key`, a system-set SLA field, or any field at level 8

The migration patch fixes existing rows. You meet this error later, if you raise a field to level 8 in Customize Form while its template row still says **Everyone**. Set the row to **Agents** first.

### Editable after creation

This column decides which fields a customer may change after the ticket exists.

- It is **ticked on every existing row**, so nothing that worked before breaks. Review it: untick fields that drive routing, SLA or reporting, such as ticket type or product.
- It applies only to rows **visible to Everyone**, on fields the customer can **read**. It never opens a level 8 field.
- It is read from the **Default** template only. The column on other templates has no effect.

Changes through form scripts (`updateField`) and through the API follow the same rule.

## Creating a ticket as a customer

These rules apply when the session user is not an agent and not a System Manager.

- **`raised_by`** is set to the session user's address. `ignore_permissions=True` does not stop this. Code that raises a ticket on someone else's behalf, like a customer manager raising one for a colleague or an integration user, gets its own address. Run that code as an agent. Guest sessions are not overwritten.
- **`via_customer_portal`** is set to 1, for Guest too.
- **Level 7 and 8 fields** are reset to their defaults, unless the **Default** template shows the field to customers. `customer` is kept, because the portal's customer picker sends it.
- **`customer`** is checked against the contact. If it is not one of the contact's linked customers, the insert fails. This check now runs even when **Auto set customer from contact** is off.

**Templates other than Default.** The insert rules read the Default template, even for a ticket raised through `/tickets/new/<template>`. A level 7 field that appears only in another template is shown on that form but reset on insert. Add the field to the Default template too, or set it from code. The portal ticket page also lays out fields from the Default template, whatever the ticket's `template` is.

To keep values that your code sets, not the customer, insert with `ignore_permissions=True`:

```python
frappe.get_doc({
    "doctype": "HD Ticket",
    "subject": subject,
    "description": description,
    "priority": "High",
}).insert(ignore_permissions=True)
```

This skips Frappe's reset of level 7 and 8 fields. It does not change the `raised_by` and `via_customer_portal` rules.

## Saving a ticket as a customer

When a non-agent saves an existing ticket, helpdesk refuses every change except:

- `status` to `Closed`, which also updates `status_category`
- `feedback` and `feedback_extra`
- fields whose Default template row has **Editable after creation** ticked

Any other change raises `frappe.PermissionError`, which is HTTP 403, with one of two messages:

- "You do not have permission to change {fields}": the user has no write access at that level
- "You cannot change {fields} after the ticket is raised": the level is writable, but the template does not open the field

Before this update, level 0 changes were saved, and Frappe silently reverted level 7 and 8 changes.

Some details:

- **Saving back an unchanged ticket works**, including a whole-document save where the fields the customer cannot read come back blank.
- **`Resolved` is refused.** Only the literal status `Closed` is allowed. A custom status in the Resolved category is refused too.
- **Rate through `feedback`.** Set `feedback` (the link to an `HD Ticket Feedback Option`). `feedback_rating` is filled in from it. Setting `feedback_rating` directly is refused.
- **Customer replies still reopen the ticket.** The reply path does this on the server.
- **Closed or rated tickets are locked for every non-agent**, including tickets that agents created or that came in by email. Before, only tickets raised on the portal were locked.

### When your code decides the value

If your server code must change a ticket during a customer's request, load the ticket yourself and set the flags your change needs:

```python
ticket = frappe.get_doc("HD Ticket", name)
ticket.priority = "High"
ticket.flags.ignore_customer_edit_guard = True  # skips the helpdesk check
ticket.save(ignore_permissions=True)            # skips Frappe's level 7/8 reset
```

| You change | Set |
|---|---|
| A level 0 field (most custom fields) | `ignore_customer_edit_guard` |
| A level 7 or 8 field | `ignore_customer_edit_guard` and `ignore_permissions=True` |
| A closed or rated ticket | also `ignore_closed_ticket_guard` |

Be careful with these flags:

- The flags skip the checks for **every** field on that save. Set them only on a document your code loaded and changed, never on the document the customer sent.
- Setting them from a `validate` hook on the customer's own save has no effect. The check has already run by then.
- Do not rely on `flags.ignore_permlevel_for_fields` for updates. Helpdesk overwrites it.

For a single field that only the server owns, `ticket.db_set("fieldname", value)` also works. It skips validation and save hooks, so SLA, notifications and your own hooks do not run.

## Hooks

When a ticket is inserted, Frappe runs the steps in this order:

1. `before_insert`: helpdesk's own rules, then your `doc_events` hooks and **Before Insert** Server Scripts
2. Frappe resets level 7 and 8 fields the user cannot write
3. `before_validate`, `validate` and `before_save` (Server Script events **Before Validate** and **Before Save**)

When a ticket is saved, step 2 comes first: helpdesk's edit check, then Frappe's reset. Then step 3 runs.

The consequences:

- In a customer session, a level 7 or 8 value set in `before_insert` is reset. Level 0 values are kept.
- Values set in `before_validate`, `validate` or `before_save` are kept, and helpdesk's edit check never sees them. The check compares only what the request itself changed.

If a `before_insert` hook sets a level 7 or 8 field, move it to `validate`. Guard it, because `validate` runs on every save:

```python
def validate(doc, method=None):
    if not doc.is_new():
        return
    doc.agent_group = pick_team(doc)
```

This only matters for tickets created in a customer session without `ignore_permissions`. Tickets created by agents, by `Administrator` or by email pulls are not reset.

## The description

`description` is set once. After insert, nobody can change it, agents included. To add information, reply or comment.

This also fails when the description is blank. Watch for:

- code that inserts a ticket without a description and fills it in later: set it in the insert, or use `db_set`
- **Data Import** in update mode with a `description` column
- after-insert hooks that append to the description

Tickets raised by email are the exception. They are inserted blank, and helpdesk writes the first email into the description directly.

## API changes

| API | Change |
|---|---|
| `hd_ticket.api.get_one` | The `is_customer_portal` argument is gone, and Frappe ignores it if sent. The server checks the session user and HD Ticket permissions. The response no longer has `comments`, `calls`, `tags`, `fields` or `_comments`. `template` is `{"fields": [...]}` only. `contact` has only `name`, `email_id` and `image`; the fallback card has blank `phone` and `mobile_no`. Fields the user may not see are left out. |
| `hd_ticket.api.new` | Returns the new ticket without the fields that the caller cannot read or that the template hides from them. |
| `hd_ticket_template.api.get_one` | Rows carry `fieldname`, `required`, `placeholder`, `url_method`, plus `label`, `fieldtype`, `options`, `link_filters`, `depends_on`, `mandatory_depends_on` and `read_only_depends_on`. `hide_from_customer`, `idx` and the field `description` are gone. Rows come in template order. |
| `helpdesk.api.doc.get_filterable_fields` | Fields no longer carry `name`, and the result is no longer cached. |
| `HD Form Script` | Customers can no longer read the doctype. Their scripts arrive with the ticket and template `get_one` calls. |
| `HD Ticket.attachment`, `HD Ticket.content_type` | Removed. They were never set. The database columns stay. |

These helpers were removed. Copy them into your app if you import them:

- `hd_ticket.api`: `get_meta`, `get_customer_criteria`, `get_comments`, `get_tags`
- `hd_ticket_template.api`: `get_fields_meta`, `get_fields`

## Roles and permission levels

If your site has **no** Custom DocPerm rows for `HD Ticket`, Frappe uses the rules shipped with helpdesk, and there is nothing to do.

If it has **any**, Frappe ignores the shipped rules, and the patch `harden_hd_ticket_field_permissions` writes these rows instead:

- `System Manager`, `Agent` and `Agent Manager` get read and write at levels 7 and 8.
- Every other role that can read tickets at level 0 gets **read only** at level 7, except Guest.
- No other role gets level 8.
- If no rule exists for `HD Customer` or `HD Customer Manager`, the patch adds both, with read, write, create, email and print at level 0. If you removed customer access on purpose, remove these rules again.

The patch runs once, and it never removes or narrows a rule you already have.

What to do next:

- **Your own staff roles** (a support team, reviewers, a bot's role) need level 7 **write** and level 8 read and write in **Role Permission Manager**. Without them, level 8 fields show as empty, and their changes to level 7 fields are silently reverted. This does not apply if the users also hold `Agent`.
- **Roles you create later** get nothing at levels 7 and 8 automatically. Add the rules when you create the role.
- **Level 8 includes `key`**, the secret in feedback links, and `email_account`. Grant level 8 only to roles you trust with those. A partner or contractor role may be better off with level 7 only.

### If you already use level 7 or 8

If your own fields already sit at level 7 or 8, the patch gives new roles access to them. Move them to a level from 1 to 6 **before** you upgrade.

A Property Setter on `permlevel` for a standard ticket field overrides the new level. Check whether you still want it.

## Before you upgrade

Run these in `bench --site <site> mariadb`, or from **System Console** as SQL.

```sql
-- your fields already on level 7 or 8
select fieldname, permlevel from `tabCustom Field`
where dt = 'HD Ticket' and permlevel in (7, 8);

-- property setters that change levels or lock fields
select field_name, property, value from `tabProperty Setter`
where doc_type = 'HD Ticket' and property in ('permlevel', 'set_only_once', 'read_only');

-- custom fields customers can read and fill today
select fieldname, label from `tabCustom Field`
where dt = 'HD Ticket' and permlevel = 0
  and fieldtype not in ('Section Break', 'Column Break', 'Tab Break');

-- roles with their own ticket rules
select role, permlevel, `read`, `write`, `create`, if_owner from `tabCustom DocPerm`
where parent = 'HD Ticket' order by role, permlevel;

-- inactive agents: treated as customers
select name from `tabHD Agent` where is_active = 0;

-- System Managers who are not agents: customer rules apply when they save a ticket
select distinct r.parent from `tabHas Role` r
join `tabUser` u on u.name = r.parent and u.enabled = 1
where r.parenttype = 'User' and r.role = 'System Manager' and r.parent != 'Administrator'
  and not exists (select 1 from `tabHD Agent` a where a.name = r.parent)
  and not exists (
    select 1 from `tabHas Role` x
    where x.parenttype = 'User' and x.parent = r.parent and x.role in ('Agent', 'Agent Manager')
  );

-- Before Insert scripts that may set level 7 or 8 fields
select name from `tabServer Script`
where disabled = 0 and reference_doctype = 'HD Ticket' and doctype_event = 'Before Insert';

-- scripts that may save tickets or touch the description
select name, script_type from `tabServer Script`
where disabled = 0 and script like '%HD Ticket%'
  and (script like '%.save(%' or script like '%description%' or script like '%set_value%');

-- form scripts that use removed keys
select name from `tabHD Form Script`
where enabled = 1
  and (script like '%hide_from_customer%' or script like '%is_customer_portal%');
```

In your apps, grep for `hide_from_customer`, `is_customer_portal`, `get_fields_meta`, `get_customer_criteria`, `attachment`, `content_type`, and for `HD Ticket` inside `before_insert` hooks.

## After you upgrade

Test with real accounts, not `Administrator`, because `Administrator` skips every rule.

As a customer:

- Raise a ticket from each template. Check that the values you chose are kept, and that the routing your hooks do still happens.
- Reply, close, then rate the ticket from the closing email's link.
- Change a field that is not editable after creation, through a form script or `frappe.client.set_value`. You should get a 403.
- Read the ticket through `/api/resource/HD Ticket/<name>`. Check that no internal field is returned.

Then check the other users:

- **Each staff role:** open a ticket in the agent view. Check that level 8 fields are not blank, and that priority and team can be changed.
- **Each bot or integration user:** run one real update.
- **Error Log:** watch for new `PermissionError` and `CannotChangeConstantError` entries for a few days.

Agent managers see a one-time notice in the sidebar about this change. **Got it** dismisses it for everyone.

## Rolling back

Nothing was deleted, so you can go back to the previous helpdesk version:

- The old `hide_from_customer` column still holds its values, and the old code reads them again. Changes to **Visible to** or **Editable after creation** made after the upgrade are not copied back.
- The level 7 and 8 rules the patch added have no effect on the old version. You can leave them in place.

## Checklist

1. Run the checks in [Before you upgrade](#before-you-upgrade).
2. Move your own level 7 and 8 fields to levels 1 to 6.
3. Decide the level of each custom field. Raise internal ones to 8.
4. Make every user and bot that edits tickets an active agent.
5. Change `hide_from_customer` to `visible_to` in your code, and delete `is_customer_portal` from `get_one` calls.
6. Move `before_insert` hooks that set level 7 or 8 fields to `validate`, guarded by `is_new()`.
7. Add the flags to code that saves tickets during a customer's request.
8. Delete code that edits `description` after insert.
9. Copy the removed helpers into your app if you use them. Stop reading the removed `get_one` keys.
10. After the upgrade, add level 7 write and level 8 rules for your own staff roles.
11. Review **Editable after creation** and **Visible to** on the Default template.
12. Run the checks in [After you upgrade](#after-you-upgrade).

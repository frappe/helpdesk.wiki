As of [#3544](https://github.com/frappe/helpdesk/pull/3544), `HD Ticket` fields use permission levels, and customers can change only a few fields after they raise a ticket. If your custom code reads or writes tickets as a customer, or reads the ticket template, this guide tells you what to change.

Agent code does not change. Agents can still read and write every field.

## What happened to your data

Nothing was lost, and no ticket values changed. Only who can read and write each field changed.

## Permission levels

| Level | Who can read | Who can write | Fields |
|---|---|---|---|
| 0 | Everyone | Everyone | `subject`, `description`, `status`, feedback fields and custom fields |
| 7 | Customers and agents | Agents | `priority`, `ticket_type`, `agent_group`, `customer`, `contact`, `raised_by`, `status_category`, SLA dates and times |
| 8 | Agents | Agents | `resolution_details`, `agreement_status`, `merged_with`, `is_merged`, `ticket_split_from`, `email_account`, `via_customer_portal`, `key`, `summary`, response times |

For the full list, open **Customize Form** for **HD Ticket** and look at **Permission Level**.

A customer session never receives a field that it cannot read. `frappe.client.get`, `get_list` and the helpdesk ticket APIs leave these fields out.

## Template rows

| Before | Now |
|---|---|
| `hide_from_customer` (Check) | `visible_to`, `"Everyone"` or `"Agents"` |
| (none) | `editable_after_creation` (Check, default 1) |

A patch copied `hide_from_customer = 1` to `visible_to = "Agents"`.

Neither field reaches the browser. The template API sends only the rows that the user can see. If your frontend code filtered on `hide_from_customer`, delete that filter.

Templates can no longer be renamed.

## Saving a ticket as a customer

When a customer session saves a ticket, helpdesk refuses every change except these:

- `status` to `Closed`
- `feedback` and `feedback_extra`
- fields whose template row has **Editable after creation** ticked

Any other change raises `frappe.PermissionError`. Before, the change was saved.

If your server code must change a ticket during a customer request, set two flags:

```python
ticket = frappe.get_doc("HD Ticket", name)
ticket.priority = "High"
ticket.flags.ignore_customer_edit_guard = True
ticket.save(ignore_permissions=True)
```

- `ignore_permissions=True` stops Frappe from resetting level 7 and 8 fields.
- `ignore_customer_edit_guard` stops the helpdesk edit check.

Use these flags only when your code decides the value, not the customer.

To change a closed or rated ticket, also set `ticket.flags.ignore_closed_ticket_guard = True`.

## Creating a ticket as a customer

A customer can fill only the fields that the template shows to them. Helpdesk resets any other level 7 or 8 value to its default.

To keep other values set by your code, insert with `ignore_permissions=True`:

```python
frappe.get_doc({
    "doctype": "HD Ticket",
    "subject": subject,
    "description": description,
    "priority": "High",
}).insert(ignore_permissions=True)
```

## Hooks

Frappe resets fields after `before_insert` and before `validate`. In a customer session, a level 7 or 8 value that a `before_insert` hook sets is reset.

Set these values in `validate` or `before_save` instead. Values that those hooks set are kept.

## The description

`description` is set once. After insert, nobody can change it, agents included. To add information, reply or comment.

## API changes

| API | Change |
|---|---|
| `hd_ticket.api.get_one` | The `is_customer_portal` argument is gone, and Frappe ignores it. The server checks the session user. |
| `hd_ticket.api.new` | Returns only the fields that the user can read. |
| `hd_ticket_template.api.get_one` | Rows carry only `fieldname`, `required`, `placeholder`, `url_method` and field meta. |
| `HD Form Script` | Customers can no longer read it. Their scripts come with the ticket and template `get_one` calls. |
| `HD Ticket.attachment`, `HD Ticket.content_type` | Removed. They were not used. |

These helpers were removed. Copy them into your app if you import them:

- `hd_ticket.api`: `get_meta`, `get_customer_criteria`, `get_comments`, `get_tags`
- `hd_ticket_template.api`: `get_fields_meta`, `get_fields`

## Custom roles

The update gives level 7 read to every role that could already read tickets. It never gives level 8 to your own roles.

If you created a role for agents, add a level 8 rule for it in **Role Permission Manager**. Otherwise its users see agent-only fields as empty.

## Checklist

1. Grep your app for `hide_from_customer` and change it to `visible_to`.
2. Grep for `is_customer_portal` on `get_one` calls and delete it.
3. Find code that saves a ticket in a customer session. Add the flags above, or tick **Editable after creation** on the field.
4. Move `before_insert` hooks that set level 7 or 8 fields to `validate`.
5. Delete code that edits `description` after insert.
6. Grep for `attachment`, `content_type` and the removed helpers.
7. Add level 8 to your own agent roles.

> **Breaking change in v16.2.0: new customer portal and knowledge base.** The customer portal and the knowledge base move out of the agent portal to a new portal at `/help`, built with Frappe Studio. Each article now has its own access level.
>
> Pull requests: [#3846](https://github.com/frappe/helpdesk/pull/3846), [#3847](https://github.com/frappe/helpdesk/pull/3847). Backports: [#4055](https://github.com/frappe/helpdesk/pull/4055), [#4056](https://github.com/frappe/helpdesk/pull/4056), [#4057](https://github.com/frappe/helpdesk/pull/4057).

## What Changed

- Customers use the [customer portal](https://docs.frappe.io/helpdesk/customer-portal) at `/help`. The pages at `/helpdesk/my-tickets` and `/helpdesk/kb-public` are removed.
- Each article is **Public**, **Customers** or **Private**. See [Knowledge Base](https://docs.frappe.io/helpdesk/knowledge-base#choose-who-can-read-an-article).
- You can make the knowledge base public. Visitors can then read **Public** articles without logging in.
- A category can have subcategories, one level deep.
- Agents can pin up to 5 articles to the knowledge base home, and give an article a weight to move it up in its category.
- Customer managers can manage their organization in the portal, when you allow it. See [Customer Organizations](https://docs.frappe.io/helpdesk/customer-organizations).
- Customers can export their tickets.
- Settings has two new tabs, **Knowledge Base** and **Portal Settings**. **Prefer knowledge base** is now **Use knowledge base as customer home**, in **Portal Settings**.

## Who Is Affected

- **Sites on version 16**: yes, from v16.2.0. Studio ships with Frappe version 16, so you do not install another app.
- **Sites on version 15**: no. Version 15 has no Studio and keeps the old portal.
- **Custom code**: read [Changes for Developers](#changes-for-developers).

## After Upgrading

Frappe Cloud sites migrate automatically. On self-hosted sites, run `bench migrate`.

| Patch | What it does |
| --- | --- |
| `set_article_excerpts` | Saves a short summary of every article. |
| `hd_article_category_tree` | Sets up categories as a tree, for subcategories. |
| `grant_ticket_export_to_customers` | Gives **HD Customer** and **HD Customer Manager** the **Export** permission on **HD Ticket**. |
| `sync_customer_manager_roles` | Gives every customer manager both customer roles. |

After the migration:

- Every article has the access **Customers**. Customers read the same articles as before. Nothing is public.
- The knowledge base stays private until you turn on **Make knowledge base public**.
- The customer manager switches in **Portal Settings** are off.
- A customer who opens `/helpdesk` goes to `/help`, or to `/help/my-tickets` when **Use knowledge base as customer home** is off.

Old links redirect:

| Old address | New address |
| --- | --- |
| `/helpdesk/my-tickets` | `/help/my-tickets` |
| `/helpdesk/my-tickets/new` | `/help/my-tickets/new` |
| `/helpdesk/my-tickets/<ticket>` | `/help/my-tickets/<ticket>` |
| `/helpdesk/kb-public` | `/help` |
| `/helpdesk/kb-public/articles/<article>` | `/help/articles/<article>` |
| `/helpdesk/kb-public/<category>` | `/help/category/<category>` |

Ticket emails link to `/help/my-tickets/<ticket>`. Update your own email templates and notifications to that address.

Portal search needs the RediSearch module on the `redis_cache` server. Frappe Cloud has it. Without it, search shows no results.

## Other Changes in Behavior

- **Customer managers** cannot edit or delete the **HD Customer** record. They manage their organization from the portal. **Portal Settings** has two switches: **Allow customer managers to manage their organization** and **Allow customer managers to invite members**.
- **Rated tickets**: a customer cannot reply to a ticket after they rate it. A rating cannot be changed.
- **Apps screen**: only agents see the Helpdesk app.
- **Email recipients**: To, CC and BCC show only to agents.
- **Attachments**: a reply includes only files that the sender uploaded.
- **Ticket export**: to stop it, remove the **Export** permission on **HD Ticket** from the two customer roles in **Role Permission Manager**.
- **Brand**: saving the brand name or logo in **HD Settings** also sets them in **Website Settings**.
- **Form scripts**: **Apply to customer portal** scripts still run on the portal ticket pages. **Apply to knowledge base** runs a script on the knowledge base pages.

## Changes for Developers

| Before | Now |
| --- | --- |
| `knowledge_base.get_category_articles(category)` | `get_articles(category, limit, sort, include_subcategories, start)`. Returns `name`, `title`, `excerpt`, up to 100 rows. |
| `knowledge_base.get_category_title(category)` | Removed. `get_categories` and `get_article` return `category_name`. |
| `HD Article.set_feedback` through `run_doc_method` | `knowledge_base.vote_on_article(article, vote)`: `0` removes the vote, `1` helpful, `2` not helpful. |
| `get_article` returned `category_id`, `creation` and the author's email | Returns `category`, `visibility`, `views`, `title_slug`, `minutes`. `author` has only `name` and `image`. |
| `get_categories` returned `modified`, sorted by article count | Sorted by name. Returns only categories the reader can read. |

- **HD Article** and **HD Article Category** have permission hooks. Customers and visitors get only published articles they can read, through every API.
- New fields:
  - **HD Article**: `visibility`, `excerpt`, `pinned`, `pinned_order`, `weight`.
  - **HD Article Category**: `parent_article_category`, `is_group`, `pinned`, `pinned_order`.
  - **HD Ticket**: `entry_point`, `source_article`, `source_search`, `utm_source`.
  - **HD Settings**: `public_knowledge_base`, `allow_anonymous_article_voting`, `knowledge_base_home_page_for_guests`, `hide_raise_ticket_button`, `banner_image`, `banner_preset`, `allow_customer_managers_to_manage_organization`, `allow_customer_managers_to_invite`.
  - **HD Form Script**: `apply_to_knowledge_base`.
- The portal source is in `studio/helpdesk`. Shared code is in `shared/src` (`@helpdesk/shared`). The old customer pages in `desk/src` are removed, and changes to them do not carry over.
- `bench build --app helpdesk` builds the portal. To build only the portal, run `bench build-studio-app helpdesk --site <site>`.

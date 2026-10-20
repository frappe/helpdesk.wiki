> **Breaking change: new customer portal and knowledge base.** The customer portal and the customer knowledge base move out of the agent portal into a new portal at `/help`. Helpdesk builds the new portal with the Frappe Studio app. Each knowledge base article now has its own access level.
>
> Pull requests: [frappe/helpdesk#3846](https://github.com/frappe/helpdesk/pull/3846), [frappe/helpdesk#3847](https://github.com/frappe/helpdesk/pull/3847)

## What Changed

**Before**, customers used the ticket pages and the knowledge base pages inside the agent portal, at `/helpdesk/my-tickets` and `/helpdesk/kb-public`. Every published article was readable by every customer.

**Now**:

- Customers use the [customer portal](https://docs.frappe.io/helpdesk/customer-portal) at `/help`. The old pages are removed from the agent portal.
- Each article is **Public**, **Customers** or **Private**. See [Knowledge Base](https://docs.frappe.io/helpdesk/knowledge-base#choose-who-can-read-an-article).
- You can make the knowledge base public, so that visitors can read **Public** articles without logging in. See [Knowledge Base Settings](https://docs.frappe.io/helpdesk/knowledge-base-settings).
- Customer managers can manage their organization in the portal, when you allow it. See [Customer Organizations](https://docs.frappe.io/helpdesk/customer-organizations).
- Customers can export their tickets from the portal.
- Settings has two new tabs, **Knowledge Base** and **Portal Settings**. The **Prefer knowledge base** switch is now **Use knowledge base as home**, and it moved from **Settings → General** to **Portal Settings**.

## Who Is Affected

- **Existing sites**: yes. Read the sections below.
- **New sites**: nothing to do. `bench get-app helpdesk` also gets the Studio app, because Helpdesk lists it in `required_apps`.
- **Agents**: the Knowledge Base page gets access controls, and Settings gets the **Knowledge Base** and **Portal Settings** tabs. The ticket pages do not change.
- **Custom code**: read [Changes for Developers](#changes-for-developers) if you call the knowledge base API, call `run_doc_method` on **HD Article**, or changed the old customer pages.

## Before Upgrading

Self-hosted sites need the Studio app on the bench. `bench update` does not get an app that is new in `required_apps`, so get it once:

```bash
bench get-app studio
```

Without it, the migration stops with the message "Helpdesk now needs the Studio app for the customer portal. Run `bench get-app studio`, then migrate again."

On Frappe Cloud, add the Studio app to your bench group before you update.

Article search in the portal needs RediSearch on the Redis cache server. Frappe Cloud has it. On a self-hosted bench, make sure that the `redis_cache` server loads the RediSearch module.

## After Upgrading

Sites on Frappe Cloud migrate automatically. On self-hosted sites, run `bench migrate`.

The migration runs these patches:

| Patch | What it does |
| --- | --- |
| `add_studio_app` | Installs the Studio app on the site. |
| `point_portal_home_to_studio` | Moves the home page of the **HD Customer** and **HD Customer Manager** roles from `/helpdesk` to `/help`, or to `/help/my-tickets` when **Use knowledge base as home** is off. Only a home page that is exactly `/helpdesk` changes. **Default Portal Home** in the **Portal Settings** DocType stays `/helpdesk`, so agents still land on the agent portal. |
| `set_article_excerpts` | Saves a short summary of every article for search and the category pages. |
| `grant_ticket_export_to_customers` | Gives the **HD Customer** and **HD Customer Manager** roles the **Export** permission on **HD Ticket**, also when you changed their permissions in **Role Permission Manager**. |

After the migration:

- Every existing article has the access **Customers**. Logged-in customers can read the same articles as before. Nothing becomes public.
- The knowledge base stays private. Visitors who are not logged in cannot read any article until you turn on **Make knowledge base public** and set articles to **Public**.
- Your value of **Use knowledge base as home** stays.
- The customer manager switches in **Portal Settings** are off.
- Logged-in users see a **Raise a ticket** button at the top right of the knowledge base pages. To hide it, turn off **Show Raise a ticket button** in **Settings → Knowledge Base**.

Old links keep working:

| Old address | New address |
| --- | --- |
| `/helpdesk/my-tickets` | `/help/my-tickets` |
| `/helpdesk/my-tickets/new` | `/help/tickets/new` |
| `/helpdesk/my-tickets/<ticket>` | `/help/tickets/<ticket>` |
| `/helpdesk/kb-public` | `/help` |
| `/helpdesk/kb-public/articles/<article>` | `/help/articles/<article>` |
| `/helpdesk/kb-public/<category>` | `/help/category/<category>` |

Emails about portal tickets now link to `/help/tickets/<ticket>`. If an email template or a notification of yours links to `/helpdesk/my-tickets`, the redirect keeps it working. Change the link to `/help/tickets/<ticket>` when you can.

## Other Changes in Behavior

- **Customer managers** can no longer edit or delete the **HD Customer** record. They manage their organization from the portal. **Portal Settings** has a separate switch for invites, member management and the logo.
- **Rated tickets** are final for customers. A customer cannot reply to a ticket after they rate it, even if an agent reopens it. A rating cannot be changed.
- **Apps screen**: customers no longer see the Helpdesk app on the apps screen. They open the portal at `/help`.
- **Email recipients**: customers no longer see who else an email went to. To, CC and BCC show only to agents.
- **Attachments**: a reply can include only files that the sender uploaded.
- **Ticket export**: customers can export the tickets that they can see. To stop this, remove the **Export** permission on **HD Ticket** from the **HD Customer** and **HD Customer Manager** roles in **Role Permission Manager**.
- **Brand name and logo**: when you save the brand name or the brand logo in **HD Settings**, Helpdesk also writes them to **Website Settings** (`app_name`, `app_logo`) and to the `site_name` default. The login page, the desk and framework emails, such as the welcome email, then use your brand.
- **Form scripts**: scripts with **Apply to customer portal** still run on the ticket page and the new ticket form of the portal. The new flag **Apply to knowledge base** runs a script on the knowledge base pages. See [Knowledge Base Settings](https://docs.frappe.io/helpdesk/knowledge-base-settings#add-custom-buttons-and-links-with-a-form-script).

## Changes for Developers

Code that calls these methods through `/api/method` must change:

| Before | Now |
| --- | --- |
| `helpdesk.api.knowledge_base.get_category_articles(category)` | `get_articles(category=None, limit=None, sort="latest")`. `sort` is `latest` or `popular`. Returns `name`, `title` and `excerpt` only, up to 100 rows. |
| `helpdesk.api.knowledge_base.get_category_title(category)` | Removed. `get_categories` and `get_article` return `category_name`. |
| `HD Article.set_feedback` through `run_doc_method` | `helpdesk.api.knowledge_base.vote_on_article(article, vote)`. `0` takes back the vote, `1` is helpful, `2` is not helpful. Up to 5 votes an hour per article. Visitors can vote only when **Allow guests to vote on articles** is on. |
| `get_article(name)` returned `category_id`, `creation` and the author's email, also to visitors | Returns `category`, `visibility`, `views`, `title_slug` and `minutes`. It does not return `creation`, and `author` has only `name` and `image`. Accepts `<name>-<slug>`. Visitors get "Please sign in to read the knowledge base" unless the knowledge base is public, and then only **Public** articles. |
| `get_categories()` was sorted by article count and returned `modified` | Sorted by name. Returns `description`, `icon`, `pinned`, `pinned_order` and `article_count`, and no `modified`. Returns only categories with an article that the reader can read. |

`helpdesk.helpdesk.doctype.hd_ticket.api.get_one` also returns `customer_image`, the **Image** of the ticket's **Customer**.

Permission hooks:

- **HD Article**: a customer or a visitor who calls `/api/resource/HD Article` gets only the published articles that they can read.
- **HD Article Category**: a customer or a visitor can read a category only when it has an article that they can read. Agents can read every category. Create, write and delete follow role permissions.

New fields:

- **HD Article**: `visibility` (`Public`, `Customers` or `Private`), `excerpt`.
- **HD Article Category**: `pinned`, `pinned_order`.
- **HD Settings**: `public_knowledge_base`, `allow_anonymous_article_voting`, `hide_raise_ticket_button`, `banner_image`, `banner_preset`, `allow_customer_managers_to_invite`, `allow_customer_managers_to_manage_members`, `allow_customer_managers_to_edit_organization`.
- **HD Ticket**: `entry_point`, `source_article`, `source_search`. They record where a customer started when they raised a ticket in the portal, for example from an article or from a search. Agents see them in the **Origin** section of the ticket in Desk.
- **HD Form Script**: `apply_to_knowledge_base`.

Frontend:

- The portal source is in `studio/helpdesk`, as Studio pages and blocks. Code that the agent portal and the customer portal share is in `shared/src`, imported as `@helpdesk/shared`.
- The old customer pages in `desk/src` are removed, for example `TicketCustomer.vue` and `KnowledgeBaseCustomer.vue`. Changes that you made to those files do not carry over to the new portal.
- To rebuild the portal on a development bench, run `bench build-studio-app helpdesk --site <site>`.

# Revayah ERP developer guide

This workspace is a **development bench** for Revayah ERP, a customizable copy of ERPNext. Use this document as the local starting point. Official Frappe/ERPNext docs still apply to the underlying framework and business modules; this file covers how *this* server is laid out and the workflow developers actually use here.

## Existing documentation

There was no workspace-level developer handbook. These existing sources are the right references once you know the local setup:

| Source | What it covers |
| --- | --- |
| [Frappe Framework docs](https://docs.frappe.io/framework) | Bench, DocTypes, Python/JS APIs, hooks, REST |
| [Frappe tutorial](https://docs.frappe.io/framework/user/en/tutorial) | Create an app, DocType, and site |
| [Developer API](https://docs.frappe.io/framework/user/en/api) | `frappe.get_doc`, database, hooks, REST |
| [Bench cheatsheet](https://docs.frappe.io/framework/user/en/bench/resources/bench-commands-cheatsheet) | Day-to-day `bench` commands |
| [ERPNext docs](https://docs.frappe.io/erpnext/) | Accounting, stock, selling, buying, manufacturing |
| `frappe-bench/apps/frappe/README.md` | Framework overview |
| `frappe-bench/apps/revayahERP/README.md` | ERPNext overview for the copied product |
| Per-DocType `README.md` files under `apps/revayahERP/erpnext/**/doctype/` | Short notes on individual ERPNext records |

Read this file first, then use the official docs for API detail.

## What is installed

| Item | Value |
| --- | --- |
| Bench | `/var/lib/dev-erp/frappe-bench` |
| Site | `development.localhost` |
| Apps | Frappe `16.67.1`, Revayah ERP (ERPNext `16.64.0` copy, `version-16`) |
| Developer mode | On (`developer_mode: 1`) |
| Web | [http://127.0.0.1:8000](http://127.0.0.1:8000) |
| LAN / Tailscale | `http://192.168.1.225:8000` / `http://100.89.85.24:8000` |
| Login user | `Administrator` |
| Passwords | `/var/lib/dev-erp/data/credentials.env` (`ADMIN_PASSWORD`, `MARIADB_ROOT_PASSWORD`) |
| Database | MariaDB 11.8 on `127.0.0.1:3306` |
| Python / Node / Bench | 3.14 / 24 / 5.32.0 |

The setup wizard has **not** been completed yet (`setup_complete = 0`, no Company). Finish it on first login if you need Company, Item, Customer, and other business records.

This is a user-space install. `sudo` is not required for day-to-day development.

## Start and stop

Load the environment in every new shell:

```bash
source /var/lib/dev-erp/scripts/env.sh
```

Start MariaDB and the bench:

```bash
/var/lib/dev-erp/scripts/start.sh
```

Then open [http://127.0.0.1:8000](http://127.0.0.1:8000).

Stop the bench (MariaDB stays up):

```bash
/var/lib/dev-erp/scripts/stop.sh
```

Foreground mode, useful when watching logs:

```bash
source /var/lib/dev-erp/scripts/env.sh
/var/lib/dev-erp/scripts/start-mariadb.sh
cd /var/lib/dev-erp/frappe-bench
bench start
```

After a reboot, run `start.sh` again. Logs:

- Bench: `/var/lib/dev-erp/logs/bench-start.log`
- MariaDB: `/var/lib/dev-erp/logs/mariadb.err`
- Site: `/var/lib/dev-erp/frappe-bench/sites/development.localhost/logs/`

Health checks:

```bash
curl -sS http://127.0.0.1:8000/api/method/ping
curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/login
```

## Directory map

```
/var/lib/dev-erp/
├── README.md                 ← this guide
├── scripts/                  ← start, stop, env
├── data/credentials.env      ← local secrets (do not commit)
├── logs/
├── upstream/erpnext/         ← untouched ERPNext 16.64.0 snapshot
└── frappe-bench/
    ├── apps/
    │   ├── frappe/           ← framework source
    │   ├── revayahERP/       ← Revayah ERP product source (customize here)
    │   └── erpnext -> revayahERP
    ├── sites/
    │   ├── development.localhost/
    │   ├── common_site_config.json
    │   └── apps.txt
    ├── env/                  ← Python virtualenv
    └── Procfile              ← processes started by bench start
```

Edit Revayah ERP code under `frappe-bench/apps/revayahERP/`. `apps/erpnext` is a compatibility symlink so Bench, Python imports, and `/assets/erpnext` keep working. The Frappe app name remains `erpnext`. Site data, uploaded files, and `site_config.json` live under `frappe-bench/sites/development.localhost/`.

`bench start` runs Redis, the web server on port 8000, Socket.IO on 9000, a file watcher, the scheduler, and a background worker.

## How Revayah ERP is structured

Revayah ERP is the ERPNext application on **Frappe Framework**, copied into this bench for customization.

- A **DocType** is the model: fields, naming, permissions, and the database table (`tabItem` for Item).
- A **Document** is one record of that DocType.
- A DocType usually has:
  - `<doctype>.json` — schema
  - `<doctype>.py` — server controller
  - `<doctype>.js` — Desk form script
- `hooks.py` wires an app into Frappe: JS/CSS, document events, scheduled jobs, fixtures, overrides.

ERPNext modules on this bench: Accounts, CRM, Buying, Projects, Selling, Setup, Manufacturing, Stock, Support, Utilities, Assets, Portal, Maintenance, Regional, ERPNext Integrations, Quality Management, Communication, Telephony, Bulk Transaction, Subcontracting, EDI.

Useful source entry points:

- Item schema: `apps/revayahERP/erpnext/stock/doctype/item/item.json`
- Item controller: `apps/revayahERP/erpnext/stock/doctype/item/item.py`
- Item form script: `apps/revayahERP/erpnext/stock/doctype/item/item.js`
- Revayah ERP hooks: `apps/revayahERP/erpnext/hooks.py`
- Frappe hooks: `apps/frappe/frappe/hooks.py`
- Product notes: `apps/revayahERP/REVAYAH.md`

In Desk, the Awesomebar (search) is the fastest way to open DocType, Customize Form, Client Script, and Module Def.

## Recommended way to build something

Customize Revayah ERP in `apps/revayahERP/`. Keep `apps/frappe` as framework code, and keep `/var/lib/dev-erp/upstream/erpnext` as the untouched ERPNext snapshot.

A separate custom app is still useful for isolated add-ons:

```bash
source /var/lib/dev-erp/scripts/env.sh
cd /var/lib/dev-erp/frappe-bench

bench new-app my_custom_app
bench --site development.localhost install-app my_custom_app
bench --site development.localhost migrate
```

`bench new-app` asks for title, publisher, and license. The app lands in `apps/my_custom_app/`.

Typical layout:

```
apps/my_custom_app/
├── pyproject.toml
└── my_custom_app/
    ├── hooks.py
    ├── modules.txt
    ├── patches.txt
    ├── public/
    ├── templates/
    ├── www/
    └── my_custom_app/          ← default module
        └── doctype/
```

Developer mode is already enabled on this site. With it on, creating a DocType in Desk writes the JSON/PY/JS files into the app so they can be committed.

When creating a DocType for version control, leave **Custom?** unchecked. Custom DocTypes stay in the database only.

After schema or Python changes:

```bash
cd /var/lib/dev-erp/frappe-bench
bench --site development.localhost migrate
bench --site development.localhost clear-cache
```

The watcher rebuilds JS/CSS while `bench start` is running. After Python changes, the dev server usually reloads; if it does not, restart with `stop.sh` then `start.sh`.

## Customize Revayah ERP

Edit DocTypes, controllers, and form scripts directly in `apps/revayahERP/`. You can also use Desk tools:

1. **Custom Field / Customize Form** for extra fields on standard DocTypes.
2. **Client Script** for Desk form behavior.
3. **`doc_events` in `hooks.py`** for server logic on save, submit, cancel.
4. **Override DocType class** only when you must replace controller methods.
5. **Fixtures** to export Custom Fields, Property Setters, and similar records with the app.

Example `hooks.py` event:

```python
doc_events = {
    "Sales Order": {
        "validate": "my_custom_app.overrides.sales_order.validate",
    }
}
```

```python
# my_custom_app/overrides/sales_order.py
import frappe

def validate(doc, method=None):
    if not doc.delivery_date:
        frappe.throw("Delivery Date is required")
```

Example Desk script in the custom app, or as a Client Script in Desk:

```javascript
frappe.ui.form.on("Sales Order", {
    refresh(frm) {
        if (!frm.is_new()) {
            frm.add_custom_button("Ping", () => frappe.msgprint("ok"));
        }
    },
});
```

Server Scripts stored in the database are disabled by default. Prefer Python in the custom app. If you do need DB Server Scripts:

```bash
bench --site development.localhost set-config server_script_enabled true
```

## Python, console, and REST

Open a site-aware Python shell:

```bash
source /var/lib/dev-erp/scripts/env.sh
cd /var/lib/dev-erp/frappe-bench
bench --site development.localhost console
```

Common ORM calls:

```python
import frappe

item = frappe.get_doc("Item", "ITEM-CODE")
print(item.item_name)

open_orders = frappe.get_all(
    "Sales Order",
    filters={"status": "To Deliver and Bill"},
    fields=["name", "customer", "grand_total"],
    limit=20,
)

doc = frappe.get_doc({
    "doctype": "ToDo",
    "description": "Check custom app",
})
doc.insert()
frappe.db.commit()
```

Whitelist a method to expose it at `/api/method/...`:

```python
import frappe

@frappe.whitelist()
def ping_custom():
    return {"ok": True}
```

REST basics (see [REST API](https://docs.frappe.io/framework/user/en/api/rest)):

```bash
# login with a cookie jar; password is in credentials.env
source /var/lib/dev-erp/data/credentials.env
curl -sS -c /tmp/erp.cookies -H "Content-Type: application/json" \
  -d "{\"usr\":\"Administrator\",\"pwd\":\"$ADMIN_PASSWORD\"}" \
  http://127.0.0.1:8000/api/method/login

curl -sS -b /tmp/erp.cookies \
  "http://127.0.0.1:8000/api/resource/ToDo?fields=[\"name\",\"description\"]&limit_page_length=5"
```

For integrations, generate API keys on the User form and send `Authorization: token api_key:api_secret`.

## Everyday bench commands

Always `cd /var/lib/dev-erp/frappe-bench` and load `scripts/env.sh` first.

```bash
bench version
bench --site development.localhost list-apps
bench --site development.localhost migrate
bench --site development.localhost clear-cache
bench --site development.localhost console
bench --site development.localhost mariadb
bench --site development.localhost backup
bench --site development.localhost execute frappe.ping
bench build --app my_custom_app
bench --site development.localhost run-tests --app my_custom_app
```

SQL console:

```bash
bench --site development.localhost mariadb
```

DocType tables are named `tab` + DocType, for example `tabItem`, `tabSales Order`.

## First development loop

1. Start the bench and log in as `Administrator`.
2. Complete the setup wizard if you need a Company and master data.
3. Edit Revayah ERP in `apps/revayahERP/`, or create a custom app for an isolated add-on.
4. Add a DocType or Custom Field in Desk (developer mode writes files for standard/app DocTypes).
5. Put server logic in the controller or `doc_events`.
6. Put form logic in the DocType `.js` file or a Client Script.
7. Run `migrate` and `clear-cache`.
8. Exercise the form in Desk and, if needed, the REST endpoint.
9. Commit the Revayah ERP copy or custom app. Leave credentials, `sites/`, and `env/` out of git.

## Debugging

- Browser: Desk → reload, then check the Network tab for `/api/method/...` errors.
- Server traceback: `/var/lib/dev-erp/logs/bench-start.log` and the site `logs/` folder.
- `Error Log` in Desk stores many request failures.
- `bench --site development.localhost console` is the fastest way to reproduce ORM issues.
- If assets look stale: `bench build` and hard-refresh the browser.
- If the site is unreachable: confirm MariaDB socket `/var/lib/dev-erp/data/run/mysql.sock`, then `start.sh`.

## What to avoid

- Do not put secrets in app code or in this README. Use `data/credentials.env` and site config.
- Do not treat this bench as production. It uses the development server, live reload, and `developer_mode`.
- Do not edit Frappe framework core unless you are deliberately maintaining a framework fork.
- Do not edit `/var/lib/dev-erp/upstream/erpnext`; that tree is the original ERPNext snapshot.
- Keep GPL license and upstream copyright notices in the Revayah ERP copy.
- Do not use `frappe.db.sql` or `doc.db_set` unless the ORM cannot express the change; they skip validations.
- Version 16 changed some `get_list` / `get_all` aggregate syntax. Check the [Database API](https://docs.frappe.io/framework/user/en/api/database) before copying older snippets.

## Official links

- Framework: https://docs.frappe.io/framework
- DocTypes: https://docs.frappe.io/framework/user/en/basics/doctypes
- Create an app: https://docs.frappe.io/framework/user/en/tutorial/create-an-app
- Create a DocType: https://docs.frappe.io/framework/user/en/tutorial/create-a-doctype
- Document API: https://docs.frappe.io/framework/user/en/api/document
- Hooks: https://docs.frappe.io/framework/user/en/api/hooks
- Client Script: https://docs.frappe.io/framework/user/en/desk/scripting/client-script
- ERPNext: https://docs.frappe.io/erpnext/
- Forum: https://discuss.frappe.io

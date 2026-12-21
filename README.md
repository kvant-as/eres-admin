# eres-admin

Admin panel engine (`/admin`) for erespondentN and enPlans. An app describes its
models in `website/admin.py`; the engine provides lists with search and filters,
record forms, a dashboard with counters, a change log, a database export and a
file manager. Light and dark themes, mobile layout.

## Install

```
pip install -e ../eres-admin
```

Dependencies: Flask, Flask-Login, Flask-SQLAlchemy.

## Usage

```python
from eres_admin import AdminSite, Field as F

site = AdminSite(brand="EnPlans", db=db, code="enplans",
                 site_endpoint="views.begin_page",
                 login_endpoint="auth.login", logout_endpoint="auth.logout",
                 now=current_utc_time)

site.register(User, name="Users", group="Main",
              list_display=["id", "login", "email"], search=["login", "email"],
              fields=[F("email", "Email", type="email"),
                      F("organization_id", "Organization", type="fk-search", target=Organization)])

def init_admin(app):
    site.init_app(app)   # access: current_user.is_admin
```

- `site.register(model, …)` and `Field(...)`: list columns, search, filters,
  form fields; all options are documented in `site.py` and `fields.py`.
- `site.link(...)`, `site.dashboard(...)`, `site.files(...)`: menu links,
  dashboard, file manager for a folder on disk.
- Custom pages: the template extends `eres_admin/base.html`, the route passes
  `**site.nav_context()`.

## Change log and export

- Change log: table `public.eres_admin_log` (created automatically); each app
  sees its own entries by `code`. Changes cannot be rolled back.
- Database export (`/admin/_export/database.zip`): one CSV per table the
  database user can read. Passwords and tokens are not exported.

## License

Proprietary software, see [LICENSE](LICENSE).

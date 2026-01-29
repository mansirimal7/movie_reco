# Healthy Snacks Subscription — Full Flask Project

A polished, production-style starter for an e‑commerce subscription site with:
- Modern responsive UI (Bootstrap 5 + custom CSS)
- Products grid, product detail, cart, checkout
- Email/password auth (Flask-Login)
- Subscriptions (weekly/monthly) + account page
- Admin dashboard with basic analytics (top sellers, revenue by month) using Chart.js
- Simple recommender: "people also bought" based on co-purchase counts
- SQLite by default; easily switch to PostgreSQL

## Quickstart

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Set environment (optional; defaults work out of the box)
cp .env.example .env
# then edit .env to set SECRET_KEY (any random string)

# Initialize the database with sample products and a demo admin account
python scripts/seed_db.py

# Run the dev server
flask --app run.py --debug run
```

Open http://127.0.0.1:5000

### Demo Admin
- Email: admin@example.com
- Password: admin123

> Change these in `scripts/seed_db.py` before going live.

## Project Structure

```
healthy_snacks_subscription/
├─ app/
│  ├─ __init__.py         # App factory, DB, login
│  ├─ config.py           # Configuration (SQLite by default)
│  ├─ models.py           # SQLAlchemy models
│  ├─ auth.py             # Auth blueprint (login/register/logout)
│  ├─ shop.py             # Store routes (products, cart, checkout, subscribe)
│  ├─ admin.py            # Admin dashboard + analytics API
│  ├─ recommender.py      # Simple "people also bought"
│  ├─ static/
│  │  ├─ css/styles.css
│  │  └─ js/main.js
│  └─ templates/
│     ├─ base.html
│     ├─ index.html
│     ├─ product_list.html
│     ├─ product_detail.html
│     ├─ cart.html
│     ├─ checkout.html
│     ├─ order_success.html
│     ├─ subscribe.html
│     ├─ account.html
│     ├─ auth/login.html
│     ├─ auth/register.html
│     ├─ admin/dashboard.html
│     └─ partials/_flash.html
├─ data/seed_products.json
├─ scripts/seed_db.py
├─ requirements.txt
├─ .env.example
├─ run.py
└─ README.md
```

## Switching to PostgreSQL

Set `DATABASE_URL` in `.env`, e.g.
```
DATABASE_URL=postgresql+psycopg://user:password@localhost:5432/healthy_snacks
```
and install a Postgres driver (e.g. `psycopg[binary]`).

## Tests
Add your tests under `tests/`. A sample smoke test is included.

---

MIT License

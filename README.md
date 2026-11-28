# PrintPlannerBot

A Telegram bot for a small 3D printing shop: orders, filament stock, income and expenses, with
exports to Excel. The bot speaks Russian.

Status: unfinished prototype, not maintained. The data layer is complete; the bot has an inline-menu
interface (orders, materials, finances, payment link), and part of the actions behind it still lives
in the older command handlers, which are commented out in `src/core.py`.

## What is there

- **Data layer** (`data/db_manage.py`, SQLite): materials and stock updates, orders with the materials
  they use, order status, revenue per order, expenses by category, cleanup of unpaid and expired
  records. Exports to Excel: all materials, done or open orders, last month's data, expenses and
  revenue for a date range, expenses of one category. Every method is described in
  [`manuals/DATABASE_GUIDE.md`](manuals/DATABASE_GUIDE.md) (in Russian).
- **Bot** (`src/core.py`, aiogram 3): `/start`, `/menu` and inline menus; a new order is a step-by-step
  form (`src/root/fsm_order.py`) with the shop's price or a custom one.

## Run

Python 3.10+.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
printf 'BOT_TOKEN=%s\n' "<token from @BotFather>" > .env
python main.py
```

## License

MIT, see [`LICENSE`](LICENSE).

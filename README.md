# Roasting Station: One

## Purpose
Roasting Station: One is a Django-based web server for viewing, analyzing, reviewing, and discussing Artisan Scope coffee roasting logs. It was created for use at [Pumping Station: One](https://pumpingstationone.org).

## Features
- **Roast Logging**: Upload and parse Artisan `.alog` files to visualize BT/ET curves, phase metrics, and roast events.
- **Roast Comparison**: Select up to 6 roasts from the list view to compare their curves side-by-side.
- **Discussion**: Leave reviews and recommendations on individual roasts.
- **Statistics**: Aggregated stats for top beans, top operators, and average roast ratings.
- **Roaster Directory**: A directory of all operators (parsed from `.alog` files) with profile pages showing their roast history and stats.
- **Green Coffee Database**: Automated scrapers for Sweet Maria's and Theta Ridge to keep a local database of available green coffees.
- **Bean Linking**: Tools to automatically match roast logs to your green coffee database based on the bean name.
- **Open Graph**: Public roasts generate dynamic PNG chart previews for rich embeds on Discord, Slack, and Twitter.

## Setup

1. Copy `.env.example` to `.env`.
2. Set the relevant values. You can ignore the OIDC settings if you don't want to use it, but OIDC is the primary auth method.
3. Run `docker compose up --build -d`.
4. Profit, I guess?

## Scraping Green Coffee Data

The app includes management commands to sync green coffee data from external vendors.

```bash
# Sync all vendors
docker compose exec web python manage.py scrape_beans

# Sync only Sweet Maria's
docker compose exec web python manage.py scrape_sweetmarias

# Sync only Theta Ridge
docker compose exec web python manage.py scrape_thetaridge
```

The scrapers populate the `BeanInfo` model with:
- Product name, URL, and current price
- Origin, process, and cultivar
- Flavor keywords and roast recommendations

You can run these manually, or add them to a cron job / Celery beat to keep the database fresh.

## Linking Roasts to Beans

Once you have scraped green coffee data, you can link your existing roasts to specific beans in the database. The `link_beans` command attempts to match the `beans` string in each roast to a `BeanInfo` record.

```bash
# Preview matches without saving
docker compose exec web python manage.py link_beans --dry-run

# Save matches (only for roasts that aren't linked yet)
docker compose exec web python manage.py link_beans

# Re-match everything, overwriting existing links
docker compose exec web python manage.py link_beans --force
```

The matcher works in three steps:
1. **Exact match** on the bean name (case-insensitive)
2. **Partial match** if only one `BeanInfo` record contains the roast's bean string
3. **Reverse partial match** (longest-name-first) if the roast's bean string contains a `BeanInfo` name

Only `available=True` beans are considered for matching. Use `--dry-run` first to sanity-check the results before committing.

## Contributing

1. Open an issue. Try to be detailed. It's not that deep.

## Roast API

### Authentication

Most endpoints require token auth via `ROAST_API_TOKEN` (set in env). Send as:

```
Authorization: Bearer <token>
```

or

```
X-API-Token: <token>
```

### `POST /api/upload/`
Multipart upload of one or more `.alog` files.

| Field | Notes |
|---|---|
| `alog_files` or `file` | Repeatable. At least one required. |
| `is_public` | Optional. `1`/`true`/`yes` → public. Default private. |

Returns `{created: [...], failed: [...], count: n}`.

```bash
curl -X POST https://roast.pumpingstationone.org/api/upload/ \
  -H "Authorization: Bearer $ROAST_API_TOKEN" \
  -F "alog_files=@roast.alog" \
  -F "is_public=1"
```

### `GET /api/roasts/<alog_uuid>/`
Look up a roast by its Artisan alog UUID (32-char hex, e.g. `c44b9e1ee7e24cfda0bf2ea7cc2b0265`). 

**Note**: This endpoint issues a `302 Redirect` to the actual roast page (`/r/<uuid>/`). It does **not** require a token.

```bash
curl -L https://example.com/api/roasts/c44b9e1ee7e24cfda0bf2ea7cc2b0265/
```
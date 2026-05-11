# MOE Corporate Website Prototype — Directus Backend

This project uses Directus CMS as the headless backend for managing homepage content, news articles, categories, and static pages.

# Backend Setup

## 1. Create Environment File

Copy the example environment file:

```bash
cp .env.example .env

```

Update the environment variables if needed.

Example:

```env
KEY=replace-with-random-key
SECRET=replace-with-random-secret

ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=password

DB_CLIENT=pg
DB_HOST=database
DB_PORT=5432
DB_DATABASE=directus
DB_USER=directus
DB_PASSWORD=directus

PUBLIC_URL=http://localhost:8055

```

## 2. Start Directus CMS

Run the following command:

```bash
docker compose up

```

Directus CMS will be available at:

```txt
http://localhost:8055

```

# CMS Content Model

The CMS contains the following collections:

| Collection | Purpose                                                        |
| ---------- | -------------------------------------------------------------- |
| Homepage   | Singleton collection for homepage hero and latest news section |
| news       | News articles                                                  |
| categories | News categories                                                |
| pages      | Static pages such as About                                     |

## Homepage Fields

- hero_title
- hero_subtitle
- hero_image
- hero_cta_label
- hero_cta_url
- latest_news_title
- latest_news_count

## News Fields

- title
- slug
- category
- excerpt
- content
- published_at
- seo_title
- seo_description

## Categories Fields

- title
- slug
- description

## Pages Fields

- title
- slug
- blocks
- seo_title
- seo_description

# Directus CMS Setup Screenshots

## Collections Sidebar

```md
![Collections Sidebar](./docs/collections-sidebar.png)
```

---

## News Collection Schema

```md
![News Schema](./docs/news-collection.png)
```

---

## Sample CMS Records

```md
![Homepage](./docs/entry-homepage.png)
![News](./docs/entry-news.png)
![About Us](./docs/entry-aboutus.png)
```

---

# Notes

- Docker Compose is used for local CMS setup.
- PostgreSQL is used as the database.
- The backend provides content APIs consumed by the Next.js frontend.

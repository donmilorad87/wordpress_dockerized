# WordPress Dockerized

A ready-to-run local WordPress + WooCommerce environment with Docker Compose. It starts WordPress, MariaDB and phpMyAdmin, mounts `wp-content` from the repository so themes and plugins are versioned, and ships a WooCommerce sample product CSV for quick store setup.

## Features

- Three services on a private bridge network:
  - **wordpress** (`wordpress:latest`) on http://localhost:8080
  - **database** (`mariadb:latest`) on port 3306, 2 GB memory limit, data in the `db-data` volume
  - **phpmyadmin** (`phpmyadmin:latest`) on http://localhost:8081
- Database credentials read from `.env` (kept out of git)
- `wp-content` bind-mounted into the container, including:
  - WooCommerce and Akismet plugins
  - GeneratePress theme and a GeneratePress child theme with custom WooCommerce product styling
  - Default Twenty Twenty-Two/Three/Four themes
- `sample_products.csv` with WooCommerce sample products (simple and variable) to import

## Tech stack

- Docker Compose
- WordPress, PHP (official image)
- MariaDB
- phpMyAdmin
- WooCommerce, GeneratePress

## Getting started

Requires Docker with the Compose plugin.

```bash
cp .env.example .env
# set MYSQL_DATABASE, MYSQL_USER, MYSQL_PASSWORD and MYSQL_ROOT_PASSWORD in .env

docker compose up -d
```

Then:

1. Open http://localhost:8080 and finish the WordPress installer.
2. Activate WooCommerce and the GeneratePress Child theme.
3. Optional: import products in **Products → Import** using `sample_products.csv`.
4. phpMyAdmin is at http://localhost:8081 (server `database`).

Stop with `docker compose down` (add `-v` to also delete the database volume).

## Project structure

```
wordpress_dockerized/
├── docker-compose.yml     # wordpress, database, phpmyadmin
├── .env.example           # database variables
├── sample_products.csv    # WooCommerce sample products
└── wp-content/
    ├── plugins/           # woocommerce, akismet
    └── themes/            # generatepress, generatepress_child, twenty*
```

## License

PolyForm Noncommercial License 1.0.0. See [LICENSE](LICENSE).

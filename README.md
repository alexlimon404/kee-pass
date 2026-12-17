# KeePass Vault & Knowledge Base

Self-hosted credential vault and personal/team knowledge base built with **PHP 8.2+**, **Laravel 12**, and **Filament 5**.

## Features

- **Credential Vault (`Notes`, `Groups`, `Files`):** Organize credentials (`title`, `username`, `password`, `url`, `description`) into hierarchical groups with import support for KeePass exports (`File` actions, original export timestamps preserved).
- **Knowledge Base (`Articles`, `ArticleSections`, `ArticleComments`):** Structured documentation and notes alongside vault items inside a single Filament 5 admin interface.
- **User Scoping & Search:** Multi-user ownership isolation via `BelongsToUser` trait and indexed search across titles, usernames, and URLs via `HasSearch`.
- **Action-Driven Architecture:** Business workflows isolated into dedicated `App\Actions` classes, transactional DB helpers, and Filament resource abstractions (`BaseResource`).
- **Production Deployment:** Pull-based zero-friction `deploy.sh` script (`composer install --no-dev --optimize-autoloader`, migrations, cache/view optimization).

## Tech Stack

- **Backend:** PHP 8.2+, Laravel 12
- **Admin UI:** Filament 5 (Livewire)
- **Database:** SQLite / MySQL / PostgreSQL (Eloquent ORM)
- **Tooling:** Laravel Pint, PHPUnit 11, Vite

## Quick Start

```bash
git clone https://github.com/alexlimon404/kee-pass.git
cd kee-pass
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate
npm install && npm run build
php artisan serve
```

## Production Update

```bash
./deploy.sh
```

## License

MIT

# StandardsPress

A Laravel web app for an engineering standards organisation. Authors upload manuscripts, editors
route them to reviewers, and published papers appear in a searchable catalog and a REST API.

## Run it

Requirements: PHP 8.2+ (pdo_sqlite enabled), Composer, Node 18+.

    composer install
    copy .env.example .env
    php artisan key:generate
    php artisan migrate:fresh --seed
    npm install
    npm run build
    php artisan serve

Open http://127.0.0.1:8000. Run the tests with `php artisan test`.

Demo logins (password: `password`):

| Role | Email |
|---|---|
| Executive Committee Head | executive@example.com |
| Managing Editor | editor@example.com |
| Industry Expert Reviewer | reviewer@example.com |
| Author | author@example.com |
| Corporate Subscriber | subscriber@example.com |

## Requirements covered

1. **Roles and authorization:** five roles; Gates and Policies (`AppServiceProvider`, `PaperPolicy`, `ReviewPolicy`)
2. **Authentication:** Laravel Breeze (register, login, logout)
3. **Relationships:** many-to-many `Paper ⇄ Sector` (`paper_sector`); has-many-through `Committee → User → Paper`
4. **Seeding:** `DatabaseSeeder` creates over 1,000 records using factories
5. **Files:** PDF upload with type and size validation; protected download
6. **API:** Sanctum-protected `/api/v1/papers`, `/sectors`, `/committees` returning API Resources
7. **Tests:** unit and feature tests (`php artisan test`)
8. **Architecture:** separate web and API controllers, `routes/web.php`, `routes/api.php`, Blade views

## Workflow

Draft → Under Review → Approved → Published. Authors never see reviewer identities or
editorial notes (blind review).

## API

Create a token on the "API tokens" page, then:

    curl -H "Authorization: Bearer TOKEN" -H "Accept: application/json" http://127.0.0.1:8000/api/v1/papers
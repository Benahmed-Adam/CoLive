# CoLive

**CoLive** is a student flat-sharing web platform: owners list their properties, and students search for them, contact the host and book. It was built as a team for a SAÉ (a graded project) at the IUT de Reims, France.

## Features

- **Listings**: create, edit and delete listings, with photos, standard or custom amenities, and a location map.
- **Search**: filter by city, type, availability dates, price, floor area and amenities.
- **Bookings**: calendar of dates already taken, requests accepted or rejected by the host, cancellation.
- **Messaging**: contacts and conversations between users.
- **Real-time notifications**: messages, bookings, reviews and likes, through Mercure.
- **Reviews and favourites**: ratings on listings, a review page for each host, favourite listings in the profile.
- **Assistant**: help chatbot using the Mistral API.
- **Administration**: listing approval, listing and review removal.

## Tech stack

| Area | Technologies |
| :--- | :--- |
| **Back end** | PHP 8.3+, Symfony 7.3, Doctrine ORM, API Platform |
| **Front end** | Twig, Bootstrap 5, Stimulus, Turbo, Tom Select, Leaflet, Flatpickr |
| **Database** | MySQL 8 |
| **Real time** | Mercure |
| **Tests and code style** | Codeception, PHP-CS-Fixer |
| **Containers** | Docker, FrankenPHP |

## Project structure

```text
assets/             JavaScript and Stimulus controllers
config/             Symfony configuration
migrations/         Doctrine migrations
src/Controller/     Pages and actions
src/Entity/         Data model and API resources
src/EventListener/  Notification triggers
src/Factory/        Test data generation
src/DataFixtures/   Test data loading
templates/          Twig views
tests/              Codeception functional tests
```

---

## Installation

**Requirements**: PHP 8.3 or later, Composer, the Symfony CLI and MySQL 8.

1. **Clone the project**:
    ```bash
    git clone https://github.com/Benahmed-Adam/CoLive.git
    cd CoLive
    ```
2. **Install the PHP dependencies with Composer**:
    ```bash
    composer install
    ```
3. **Create your local environment file**:
    ```bash
    cp .env .env.local
    ```
4. **Configure the database connection**:
   In `.env.local`, set `DATABASE_URL` with your local credentials:
    ```env
    DATABASE_URL="mysql://USER:PASSWORD@127.0.0.1:3306/colive?serverVersion=8.0"
    ```
5. **Initialise the database**:
    ```bash
    php bin/console doctrine:database:create
    php bin/console doctrine:migrations:migrate --no-interaction
    ```
6. **Load the test data (fixtures)**:
   This creates listings, reviews and the default user accounts, including the admin.
    ```bash
    php bin/console doctrine:fixtures:load --no-interaction
    ```

You can run steps 5 and 6 again in one go with `composer db`. **Warning**: this command drops and recreates the database.

### Environment variables

Set these in `.env.local`:

| Variable | Purpose |
| :--- | :--- |
| `DATABASE_URL` | MySQL connection |
| `MISTRAL_API_KEY` | Mistral API key, required by the chatbot |
| `MERCURE_URL`, `MERCURE_PUBLIC_URL`, `MERCURE_JWT_SECRET` | Mercure hub, required by notifications |

The default Mercure values are placeholders: without Docker, you need to run a hub and set its address.

### With Docker

The Docker setup provides the application, MySQL and Mercure:
```bash
docker compose build
docker compose up --wait
docker compose exec php php bin/console doctrine:fixtures:load --no-interaction
```
The application is then available at https://localhost (you need to accept the local certificate). Migrations are applied at startup.

---

## Start the server

Use the local Symfony server to run the application:
```bash
composer start
```
The application is then available at http://localhost:8000.

## Test accounts

The fixtures let you log in straight away with these accounts:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Administrator** | `admin@colive.com` | `admin` |
| **Student** | `test@example.com` | `password` |

The moderation dashboard is available at [http://localhost:8000/admin/dashboard](http://localhost:8000/admin/dashboard).

---

## Tests

The project includes a **Codeception** functional test suite.

### Prepare the test database

```bash
php bin/console doctrine:database:create --env=test
php bin/console doctrine:schema:create --env=test
```

### Run the tests

```bash
php vendor/bin/codecept run
```

`composer test:codeception` recreates the test database and then runs the suite (on Linux or macOS), and `composer fix:cs` fixes the code style.

## API

API Platform exposes listings and reviews as read-only resources. Interactive documentation is available at `/api`.

## Team

- Adam Benahmed ([@Benahmed-Adam](https://github.com/Benahmed-Adam)): real-time notifications, amenities, search filters, personal data protection
- Hugo Alfredo
- Eliott Betry
- Nathan Buffet

## License

This project is released under the [MIT License](LICENSE).

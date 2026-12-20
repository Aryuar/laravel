# Nutrition & Fitness Tracker (Laravel)

A web application for tracking meals and workouts, built with **Laravel**, **PostgreSQL** and **Docker** as part of my Management Information Systems coursework at Istanbul University.

Users (customers) can log the foods they eat and the exercises they do, so the app can keep track of calories taken in and burned.

## What's in this repo

The project was built in two stages, kept in two folders:

| Folder | Stage | What it contains |
|---|---|---|
| `laravel/` | v1 – Data model (Nov 2025) | Relational database design: Eloquent models, migrations and relationships |
| `laravel/laravel/` | v2 – Application (Jan 2026) | Full CRUD web pages and a REST API on top of a simplified schema |

### v1 – Database design
- **Entities:** Customer, Meal, Food, Activity, Exercise
- **One-to-many:** a customer has many meals and many activities
- **Many-to-many with pivot data:**
  - `food_meal` – which foods are in a meal, with portion size (grams)
  - `activity_exercise` – which exercises make up a workout, with sets and reps
- Foods store **calories per 100 g**; exercises store a **MET value** for calorie-burn calculations

### v2 – CRUD application & API
- Resource controllers with create / read / update / delete for **customers, foods, meals, exercises and activities**
- Blade views for managing customers (list, detail, create, edit)
- REST API endpoint (`/api/customersapi`) returning customer data as JSON

## Tech stack
- **Backend:** PHP, Laravel (Eloquent ORM, migrations, resource controllers, Blade)
- **Database:** PostgreSQL 15
- **Infrastructure:** Docker & Docker Compose (PHP-FPM, Nginx, PostgreSQL)

## Running locally (v2)

Requirements: Docker and Docker Compose.

```bash
git clone https://github.com/Aryuar/laravel.git
cd laravel/laravel

# Start the containers (PHP, Nginx, PostgreSQL)
docker-compose up -d --build

# Install dependencies and set up the environment
docker-compose exec app composer install --working-dir=laravel
cp laravel/.env.example laravel/.env
```

In `laravel/.env`, set the database connection:

```env
DB_CONNECTION=pgsql
DB_HOST=db
DB_PORT=5432
DB_DATABASE=laravel
DB_USERNAME=user
DB_PASSWORD=password
```

Then:

```bash
docker-compose exec app php laravel/artisan key:generate
docker-compose exec app php laravel/artisan migrate
```

Open **http://localhost:2020/customers** in your browser.

## Acknowledgements
The Docker environment is based on the Laravel starter template provided in the course by the instructor.

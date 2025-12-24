BeyondChats Backend API (Laravel)
 Project Overview

This project is a Laravel-based REST API built as part of the BeyondChats technical assignment.
The API allows users to create and fetch articles stored in a MySQL database.

This backend focuses on:

Clean API structure

Database migrations

RESTful endpoints

Laravel best practices

🛠 Tech Stack

Backend Framework: Laravel 12

Language: PHP 8+

Database: MySQL

ORM: Eloquent

Server: Laravel Built-in Server / Apache (XAMPP)

 Project Structure
backend-laravel/
├── app/
│   ├── Http/Controllers/ArticleController.php
│   └── Models/Article.php
├── database/
│   └── migrations/
│       └── create_articles_table.php
├── routes/
│   └── web.php
├── .env
├── composer.json
└── README.md

🗄 Database Schema

Table: articles

Column	Type
id	bigint (auto increment)
title	string
content	text
created_at	timestamp
updated_at	timestamp
🔗 API Endpoints
 Get All Articles

GET

/articles


Response

[
  {
    "id": 1,
    "title": "Sample Article",
    "content": "Sample content",
    "created_at": "2025-12-23",
    "updated_at": "2025-12-23"
  }
]

 Create Article

POST

/articles


Request Body (JSON)

{
  "title": "My First Article",
  "content": "This is article content"
}


Response

{
  "id": 1,
  "title": "My First Article",
  "content": "This is article content",
  "created_at": "2025-12-23",
  "updated_at": "2025-12-23"
}

 How to Run Locally
1️ Clone Repository
git clone https://github.com/amanverma856/beyondchats-backend.git
cd backend-laravel

2️ Install Dependencies
composer install

3️ Setup Environment
cp .env.example .env
php artisan key:generate


Update .env:

DB_DATABASE=your_db_name
DB_USERNAME=root
DB_PASSWORD=

4️ Run Migrations
php artisan migrate

5️ Start Server
php artisan serve


Server will run at:

http://127.0.0.1:8000

 Testing API

You can test APIs using:

Postman

Browser (GET request)

curl

Example:

http://127.0.0.1:8000/articles

 Assignment Notes

This backend was created strictly for the BeyondChats assignment

Focus is on API functionality, not frontend

Database migrations and REST APIs implemented successfully

 Author

Aman Verma
B.Tech Graduate | Backend Developer
GitHub: https://github.com/amanverma856

 Status

✔ Backend Complete
✔ API Working
✔ Database Integrated
✔ Assignment Ready for Submission

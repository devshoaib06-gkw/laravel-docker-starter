# Laravel Docker Starter Kit

A production-ready Laravel starter kit fully containerized 
with Docker and Laradock. Clone and run any Laravel project 
in minutes.

![PHP](https://img.shields.io/badge/PHP-8.3-blue)
![Laravel](https://img.shields.io/badge/Laravel-12-red)
![MySQL](https://img.shields.io/badge/MySQL-8.0-orange)
![Docker](https://img.shields.io/badge/Docker-Laradock-blue)

## Tech Stack
- PHP 8.3
- Laravel 12
- MySQL 8.0
- Nginx
- Docker + Laradock

## Requirements
- Docker Desktop installed
- Git installed

## Getting Started in 5 Minutes

### 1. Clone the project
git clone https://github.com/devshoaib06-gkw/laravel-docker-starter.git
cd laravel-docker-starter

### 2. Clone Laradock
git clone https://github.com/Laradock/laradock.git

### 3. Configure Laradock
cd laradock
copy .env.example .env

### 4. Set these values in laradock/.env
PHP_VERSION=8.3
MYSQL_VERSION=8.0
APP_CODE_PATH_HOST=../

### 5. Configure Laravel
cd ..
copy .env.example .env

Set these values in .env:
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=root

### 6. Start containers
cd laradock
docker-compose up -d nginx mysql workspace

### 7. Install dependencies and run migrations
docker-compose exec workspace bash
cd /var/www
composer install
php artisan key:generate
php artisan migrate

### 8. Visit the app
http://localhost

## Services Included
| Service | URL |
|---|---|
| Laravel App | http://localhost |
| phpMyAdmin | http://localhost:8081 |
| MySQL | localhost:3306 |

## Running Multiple Projects
To run two projects simultaneously change the nginx port
in laradock/.env:
NGINX_HOST_HTTP_PORT=8080

## Key Learnings
- DB_HOST must be mysql not 127.0.0.1 inside Docker
- Containers communicate via service names not localhost
- Volumes persist MySQL data between container restarts

## Author
Shoaib Mohammad — Laravel Developer
https://github.com/devshoaib06-gkw

Laravel Docker Starter

Steps:
1. Copy your Laravel project files into this folder
2. Update .env DB_HOST=db
3. Run:
   docker-compose up -d --build
   docker-compose exec app composer install
   docker-compose exec app php artisan key:generate
   docker-compose exec app php artisan migrate
4. Open http://localhost:8000

## Clone
```
git clone https://github.com/HE-Arc/bouteille-a-la-mer.git
```

## Setup
```
composer install
npm install
cp .env.example .env
```
Then configure the `.env` file


## Start the web server
```
php artisan serve
```

## Start the socket server
```
php artisan websockets:serve
```

## Compile client javascript (app.js)
```
npm run dev
```


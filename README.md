# ERP-Lite Inventory & Order Management

A small full-stack project inspired by core ERP workflows: vendors, products, purchase orders, inventory counts, sales orders, and a low-stock dashboard.

## Try it locally

There is no hosted demo, because the app needs its PostgreSQL database, its Express API, and its React front end running together. With Docker and Node.js installed, the three steps under [How to run locally](#how-to-run-locally) bring up the seeded dashboard at http://localhost:5173, with the API at http://localhost:4000. No account, API key, or sign-up is required, and all seed data is fictional demo data.

## What this project demonstrates

- Product master data
- Vendor master data
- Purchase order creation and receiving
- Sales order creation and stock deduction
- Inventory counts and quantity adjustments
- Low-stock dashboard
- Basic inventory value calculation
- REST API design
- PostgreSQL relational data modelling
- React front-end consuming an Express API

## Tech stack

- PostgreSQL
- Express
- React
- Node.js
- Vite
- Docker Compose for the database

## Project structure

```txt
erp-lite/
  backend/
    db/schema.sql
    db/seed.sql
    src/
      db.js
      server.js
      routes/
  frontend/
    src/
      App.jsx
      main.jsx
      styles.css
  docker-compose.yml
```

## How to run locally

### 1. Start PostgreSQL

From the root folder:

```bash
docker compose up -d
```

### 2. Set up the backend

```bash
cd backend
npm install
cp .env.example .env   # optional locally; the defaults already match docker-compose.yml
npm run db:setup       # creates the tables and loads the fictional seed data; re-running it resets the demo data
npm run dev
```

On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp`.

The API runs at:

```txt
http://localhost:4000
```

### 3. Set up the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The app runs at:

```txt
http://localhost:5173
```

## Useful API endpoints

```txt
GET    /api/dashboard
GET    /api/products
POST   /api/products
GET    /api/vendors
POST   /api/vendors
GET    /api/purchase-orders
POST   /api/purchase-orders
GET    /api/sales-orders
POST   /api/sales-orders
GET    /api/inventory-counts
POST   /api/inventory-counts
```
Example requests for every endpoint are in [`backend/API_EXAMPLES.md`](backend/API_EXAMPLES.md).

## Screenshot

![ERP-Lite Dashboard](frontend/public/dashboard-screenshot.png)

## Licence

No licence file is included, so no licence to reuse this code is granted. It is published as a portfolio project for review.

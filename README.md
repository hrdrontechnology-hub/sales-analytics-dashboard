# Sales Analytics Dashboard

A full-stack sales analytics app to visualize revenue and deal performance by salesperson and month.

## Features
- View revenue and deals per salesperson per month
- Add new sales records
- Compare performance across team members
- All data saved to PostgreSQL

## Tech Stack
- **Frontend:** React + Vite
- **Backend:** Node.js + Express
- **Database:** PostgreSQL

## Getting Started

### Prerequisites
- Node.js
- PostgreSQL

### Setup

1. **Create the database**
```bash
psql -U postgres -c "CREATE DATABASE portfolio;"
psql -U postgres -d portfolio -f database.sql
```

2. **Configure the backend**
```bash
cd backend
cp .env.example .env
# Edit .env and set your PostgreSQL password
```

3. **Install dependencies**
```bash
cd backend && npm install
cd ../frontend && npm install
```

4. **Start the app**

In one terminal:
```bash
cd backend && node server.js
```

In another terminal:
```bash
cd frontend && npm run dev
```

5. Open [http://localhost:5175](http://localhost:5175)

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/sales | Get all sales records |
| POST | /api/sales | Add a new sales record |
| DELETE | /api/sales/:id | Delete a sales record |

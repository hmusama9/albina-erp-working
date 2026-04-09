# Al-Binaa ERP System

A production-grade ERP system for Al-Binaa Construction Co., Riyadh, Saudi Arabia.

## System Overview

Al-Binaa Construction operates three divisions:
- **Building Blocks** - Concrete block manufacturing
- **Gypsum Designs** - Gypsum boards, plaster, ceiling products
- **Steel Frames** - Aluminum and steel frames (imported from China)

## Tech Stack

- **Web**: Next.js 14, TypeScript, Tailwind CSS
- **Mobile**: Expo SDK 51, React Native
- **Backend**: Node.js, Express, TypeScript
- **Database**: PostgreSQL 15 with Prisma ORM
- **Cache**: Redis 7
- **Real-time**: Socket.io

## Quick Start

### Prerequisites

- Node.js 18+
- Docker & Docker Compose
- npm 9+

### 1. Clone and Install

```bash
cd albinaa-erp
npm install
```

### 2. Setup Environment

```bash
cp .env.example .env
# Edit .env with your configuration
```

### 3. Start Infrastructure

```bash
docker-compose up -d postgres redis
```

### 4. Initialize Database

```bash
npm run db:generate --workspace=backend
npm run db:push --workspace=backend
npm run db:seed --workspace=backend
```

### 5. Start Development Servers

```bash
# Start all services
npm run dev

# Or individually:
npm run dev:backend  # http://localhost:4000
npm run dev:web      # http://localhost:3000
npm run dev:mobile   # Expo Go
```

## Login Credentials

| Role             | Email                  | Password     |
|------------------|------------------------|--------------|
| Owner            | owner@albinaa.com      | Owner@2026   |
| Finance Manager  | finance@albinaa.com    | Finance@2026 |
| Warehouse Manager| warehouse@albinaa.com  | Warehouse@2026 |
| HR Manager       | hr@albinaa.com         | HR@2026      |

## Features

### Dashboard
- Real-time KPI overview
- Division performance tracking
- Revenue trends
- Activity feed
- Alert management

### Inventory
- Product management across 3 divisions
- Stock movement tracking
- WAC (Weighted Average Cost) calculation
- Low stock alerts
- Stock valuation reports

### Purchases
- Purchase order management
- Supplier management
- Import shipment tracking (Steel Frames)
- Landed cost calculator for Chinese imports

### Sales
- Sales order processing
- Customer management
- Invoice generation
- Payment recording
- Receivables aging

### Finance
- Daily profit tracking
- P&L statements
- Balance sheet
- Cash flow
- VAT reporting
- Zakat provisions

### HR
- Employee management
- Attendance tracking
- Leave management
- Payroll processing

## API Documentation

API runs at `http://localhost:4000/api/v1`

### Authentication

```bash
POST /api/v1/auth/login
{
  "email": "owner@albinaa.com",
  "password": "Owner@2026"
}
```

### Dashboard

```bash
GET /api/v1/dashboard/overview
GET /api/v1/dashboard/division/:division
GET /api/v1/dashboard/alerts
```

### Inventory

```bash
GET  /api/v1/inventory/products
POST /api/v1/inventory/products
POST /api/v1/inventory/stock-movements
GET  /api/v1/inventory/stock-levels/low-stock
```

### Finance

```bash
GET /api/v1/finance/daily-profit
GET /api/v1/finance/pnl?from=&to=
GET /api/v1/finance/balance-sheet
GET /api/v1/finance/vat-summary
```

## Project Structure

```
albinaa-erp/
├── apps/
│   ├── web/          # Next.js 14 application
│   └── mobile/      # Expo React Native app
├── packages/
│   ├── types/        # Shared TypeScript types
│   ├── utils/       # Financial calculation functions
│   └── ui/          # Tamagui shared components
└── backend/
    └── src/
        ├── routes/     # Express route handlers
        ├── services/   # Business logic
        ├── middleware/ # Auth, RBAC, validation
        └── prisma/     # Database schema & seed
```

## Financial Calculations

### Weighted Average Cost (WAC)
```
newWAC = (existingQty × existingWAC + receivedQty × receivedCost)
         / (existingQty + receivedQty)
```

### Landed Cost (Steel Frames)
```
CIF (USD) = FOB + Freight + Insurance
CIF (SAR) = CIF (USD) × Exchange Rate
Customs Duty = CIF (SAR) × 5%
VAT on Import = (CIF + Duty) × 15%
Total Landed Cost = CIF + Duty + Port + Clearing + Transport
```

## Production Deployment

```bash
# Build images
docker-compose -f docker-compose.prod.yml build

# Deploy
docker-compose -f docker-compose.prod.yml up -d

# Run migrations
docker-compose -f docker-compose.prod.yml run --rm backend npx prisma migrate deploy
```

## License

Private - Al-Binaa Construction Co.

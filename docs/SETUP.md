# KSN EWS Setup Guide

## Prerequisites

- Node.js 18+ and npm
- PostgreSQL 14+
- Git

## Installation Steps

### 1. Clone and Install Dependencies

```bash
# Install root dependencies
npm install

# Install server dependencies
cd server
npm install

# Install client dependencies
cd ../client
npm install
```

### 2. Database Setup

```bash
# Create PostgreSQL database
createdb ksn_ews

# Or using psql:
psql -U postgres
CREATE DATABASE ksn_ews;
```

### 3. Environment Configuration

Create `server/.env` file:

```env
PORT=3001
NODE_ENV=development
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ksn_ews
DB_USER=postgres
DB_PASSWORD=postgres
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRES_IN=24h
MAX_FILE_SIZE=10485760
UPLOAD_DIR=./uploads
```

### 4. Initialize Database

```bash
cd server
npm run migrate
npm run seed
```

This will:
- Create database tables
- Create default admin user (admin@ksn.com / password123)
- Initialize default settings

### 5. Start Development Servers

From the root directory:

```bash
npm run dev
```

This starts:
- Backend server on http://localhost:3001
- Frontend dev server on http://localhost:3000

### 6. Access the Application

1. Open http://localhost:3000
2. Login with:
   - Email: `admin@ksn.com`
   - Password: `password123`

## Testing

### Run Tests

```bash
# All tests
npm test

# Server tests only
cd server && npm test

# Client tests only
cd client && npm test
```

### Test Coverage

```bash
cd server
npm test -- --coverage
```

## Production Build

### Build Frontend

```bash
cd client
npm run build
```

Output will be in `client/dist/`

### Start Production Server

```bash
cd server
NODE_ENV=production npm start
```

## Troubleshooting

### Database Connection Issues

- Verify PostgreSQL is running
- Check database credentials in `.env`
- Ensure database exists

### Port Already in Use

- Change `PORT` in `server/.env`
- Change port in `client/vite.config.js`

### File Upload Fails

- Check `UPLOAD_DIR` exists and is writable
- Verify file size limits
- Check file type is allowed

## Next Steps

1. Review `docs/DESIGN.md` for architecture details
2. Check `docs/API.md` for API documentation
3. Upload a test file (CRILC.xlsx) to see the system in action


# Database Setup Instructions

## PostgreSQL Installation

The application requires PostgreSQL database. You have two options:

### Option 1: Install PostgreSQL (Recommended)

1. **Download PostgreSQL:**
   - Go to: https://www.postgresql.org/download/windows/
   - Download the installer
   - Run the installer

2. **During installation:**
   - Remember the password you set for the `postgres` user
   - Keep default port: 5432
   - Complete the installation

3. **Create the database:**
   - Open pgAdmin (comes with PostgreSQL)
   - Or use command line: `createdb ksn_ews`
   - Or in psql: `CREATE DATABASE ksn_ews;`

4. **Update the .env file:**
   - Edit `server\.env`
   - Change `DB_PASSWORD=postgres` to your actual PostgreSQL password

### Option 2: Use SQLite (Simpler, for testing)

If you want to test without PostgreSQL, we can modify the code to use SQLite instead. Let me know if you prefer this option.

## After Database is Set Up

Run these commands to initialize the database:

```powershell
cd server
npm run migrate
npm run seed
```

This will:
- Create all database tables
- Create default admin user (admin@ksn.com / password123)
- Initialize default settings

## Current Status

✅ Node.js installed (v25.2.1)
✅ npm installed (v11.6.2)
✅ All dependencies installed
✅ .env file created
⏳ PostgreSQL needed (or we can use SQLite)


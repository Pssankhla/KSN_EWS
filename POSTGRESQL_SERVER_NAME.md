# PostgreSQL Server Name - How to Find It

## Common Server Names

When connecting to PostgreSQL, the server name depends on **where** you're connecting from:

### 1. For pgAdmin (GUI Tool)

When you open **pgAdmin**, the server name is usually:
- **"PostgreSQL 16"** (if you installed version 16)
- **"PostgreSQL 15"** (if you installed version 15)
- **"PostgreSQL 14"** (if you installed version 14)
- Or just **"PostgreSQL"**

**In pgAdmin:**
1. Look in the left sidebar
2. You should see "Servers" → expand it
3. You'll see a server listed (might need to enter password to connect)

### 2. For Our Application (in .env file)

In the `server\.env` file, use:
- **Server/Host:** `localhost` (or `127.0.0.1`)
- **Port:** `5432` (default PostgreSQL port)
- **Database Name:** `ksn_ews` (we'll create this)
- **User:** `postgres` (default admin user)
- **Password:** The password you set during PostgreSQL installation

### 3. For Command Line (psql)

Use:
- **Host:** `localhost`
- **Port:** `5432`
- **Database:** `postgres` (default database)
- **User:** `postgres`

## How to Check if PostgreSQL is Installed

### Method 1: Check Services
1. Press `Windows Key + R`
2. Type: `services.msc`
3. Press Enter
4. Look for services starting with "postgresql"

### Method 2: Check Program Files
PostgreSQL is usually installed in:
- `C:\Program Files\PostgreSQL\`
- Look for folders like `PostgreSQL\16\` or `PostgreSQL\15\`

### Method 3: Check Start Menu
1. Click Start Menu
2. Search for "PostgreSQL" or "pgAdmin"
3. You should see:
   - **pgAdmin 4** (GUI tool)
   - **SQL Shell (psql)** (command line)

## If PostgreSQL is NOT Installed

You need to install it first:

1. **Download:** https://www.postgresql.org/download/windows/
2. **Install:** Run the installer
3. **Remember:** The password you set for the `postgres` user
4. **Default Port:** 5432 (keep this)

## Connecting in pgAdmin

1. **Open pgAdmin 4** (from Start Menu)
2. **Left Sidebar:** Look for "Servers"
3. **Right-click "Servers"** → **Create** → **Server**
4. **General Tab:**
   - Name: `PostgreSQL` (or any name you like)
5. **Connection Tab:**
   - Host: `localhost`
   - Port: `5432`
   - Maintenance database: `postgres`
   - Username: `postgres`
   - Password: (the password you set during installation)
6. **Click "Save"**

## For Our Application

The `server\.env` file should have:
```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ksn_ews
DB_USER=postgres
DB_PASSWORD=your_postgres_password_here
```

**Important:** Replace `your_postgres_password_here` with the actual password you set when installing PostgreSQL!

## Still Can't Find It?

**Option 1:** PostgreSQL might not be installed yet
- Install it from: https://www.postgresql.org/download/windows/

**Option 2:** PostgreSQL is installed but service isn't running
- Open Services (services.msc)
- Find "postgresql" service
- Right-click → Start

**Option 3:** Check if it's running on a different port
- Default is 5432
- Check `C:\Program Files\PostgreSQL\[version]\data\postgresql.conf` for the port

Let me know what you find, and I'll help you connect! 🚀


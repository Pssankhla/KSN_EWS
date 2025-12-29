# How to Start the KSN EWS Application

## Prerequisites Check

Before starting, ensure you have:

1. **Node.js 18+** installed
   - Download from: https://nodejs.org/
   - Verify installation: `node --version` and `npm --version`

2. **PostgreSQL 14+** installed and running
   - Download from: https://www.postgresql.org/download/
   - Verify installation: `psql --version`

## Step-by-Step Setup

### 1. Install Node.js (if not installed)

**Windows:**
- Download the LTS version from https://nodejs.org/
- Run the installer
- Restart your terminal/PowerShell

**Verify:**
```bash
node --version  # Should show v18.x.x or higher
npm --version   # Should show 9.x.x or higher
```

### 2. Install Dependencies

Open PowerShell in the project directory and run:

```bash
# Install root dependencies
npm install

# Install server dependencies
cd server
npm install

# Install client dependencies
cd ../client
npm install
cd ..
```

### 3. Set Up PostgreSQL Database

**Option A: Using psql command line:**
```bash
# Create database
createdb ksn_ews

# Or using psql:
psql -U postgres
CREATE DATABASE ksn_ews;
\q
```

**Option B: Using pgAdmin (GUI):**
- Open pgAdmin
- Right-click "Databases" → Create → Database
- Name: `ksn_ews`
- Click Save

### 4. Configure Environment Variables

Create `server/.env` file with the following content:

```env
PORT=3001
NODE_ENV=development
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ksn_ews
DB_USER=postgres
DB_PASSWORD=your_postgres_password
JWT_SECRET=your-super-secret-jwt-key-change-in-production-min-32-chars
JWT_EXPIRES_IN=24h
MAX_FILE_SIZE=10485760
UPLOAD_DIR=./uploads
ALLOWED_MIME_TYPES=application/vnd.openxmlformats-officedocument.spreadsheetml.sheet,text/csv,application/csv
BCRYPT_ROUNDS=10
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
LOG_LEVEL=info
LOG_FILE=./logs/app.log
```

**Important:** Replace `your_postgres_password` with your actual PostgreSQL password.

### 5. Initialize Database

```bash
cd server
npm run migrate
npm run seed
```

This will:
- Create all database tables
- Create default admin user (admin@ksn.com / password123)
- Initialize default settings

### 6. Start the Application

From the root directory:

```bash
npm run dev
```

This starts both:
- **Backend server** on http://localhost:3001
- **Frontend dev server** on http://localhost:3000

### 7. Access the Application

1. Open your web browser
2. Navigate to: **http://localhost:3000**
3. Login with:
   - **Email:** `admin@ksn.com`
   - **Password:** `password123`

## Troubleshooting

### Node.js not found
- Install Node.js from https://nodejs.org/
- Restart your terminal after installation
- Verify with `node --version`

### PostgreSQL connection error
- Ensure PostgreSQL service is running
- Check credentials in `server/.env`
- Verify database `ksn_ews` exists
- Test connection: `psql -U postgres -d ksn_ews`

### Port already in use
- Change `PORT=3001` in `server/.env` to another port (e.g., 3002)
- Update `client/vite.config.js` proxy target accordingly

### Module not found errors
- Run `npm install` in root, server, and client directories
- Delete `node_modules` and `package-lock.json`, then reinstall

## Application URLs

Once started:
- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:3001
- **Health Check:** http://localhost:3001/health

## Next Steps After Starting

1. **Upload a file:**
   - Go to "Uploads" page
   - Click "New Upload"
   - Upload `CRILC.xlsx` or any Excel/CSV file

2. **Process the file:**
   - Follow the wizard to map columns
   - Preview the data
   - Confirm to run evaluation

3. **View results:**
   - Check Dashboard for alerts and trends
   - Go to Evaluations for detailed results
   - Export reports from Reports page

4. **Configure settings:**
   - Adjust thresholds in Settings page
   - Save changes

## Stopping the Application

Press `Ctrl + C` in the terminal to stop both servers.


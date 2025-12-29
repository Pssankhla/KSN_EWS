# 🚀 How to Start the Application - Final Steps

## ✅ What's Already Done

1. ✅ Node.js installed (v25.2.1)
2. ✅ All dependencies installed
3. ✅ Configuration file created (`server\.env`)

## 📋 What You Need to Do Now

### Step 1: Install PostgreSQL (if not already installed)

**Download and Install:**
1. Go to: https://www.postgresql.org/download/windows/
2. Click "Download the installer"
3. Run the installer
4. **Important:** Remember the password you set for the `postgres` user
5. Keep default port: 5432
6. Complete installation

### Step 2: Create the Database

**Option A: Using pgAdmin (GUI - Easier)**
1. Open **pgAdmin** (comes with PostgreSQL)
2. Connect to PostgreSQL server (use the password you set)
3. Right-click on "Databases" → Create → Database
4. Name: `ksn_ews`
5. Click "Save"

**Option B: Using Command Line**
1. Open PowerShell
2. Navigate to PostgreSQL bin folder (usually `C:\Program Files\PostgreSQL\16\bin`)
3. Run: `.\createdb.exe -U postgres ksn_ews`
4. Enter your PostgreSQL password when prompted

### Step 3: Update Configuration

Edit `server\.env` file and change:
```
DB_PASSWORD=postgres
```
to your actual PostgreSQL password.

### Step 4: Initialize Database

Run these commands:

```powershell
cd server
npm run migrate
npm run seed
```

This creates all tables and a default admin user.

### Step 5: Start the Application

From the root folder:

```powershell
npm run dev
```

### Step 6: Access the Application

1. Open your browser
2. Go to: **http://localhost:3000**
3. Login with:
   - Email: `admin@ksn.com`
   - Password: `password123`

## 🎉 You're Done!

The application should now be running!

## 🆘 Troubleshooting

**"Cannot connect to database"**
- Make sure PostgreSQL service is running
- Check password in `server\.env`
- Verify database `ksn_ews` exists

**"Port already in use"**
- Change port in `server\.env` (PORT=3002)
- Or stop other applications using ports 3000/3001

**Need help?** Let me know what error you see!


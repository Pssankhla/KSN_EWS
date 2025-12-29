# 🚀 Final Steps to Start the Application

## ✅ PostgreSQL is Running!

Now let's complete the setup and start the application.

## Step 1: Create the Database

You need to create a database named `ksn_ews`. Choose one method:

### Method A: Using pgAdmin (Easiest)

1. **Open pgAdmin 4**
2. **Connect to your PostgreSQL server** (localhost, port 5432, user postgres)
3. **Right-click on "Databases"** (in left sidebar)
4. **Click "Create" → "Database"**
5. **Database name:** `ksn_ews`
6. **Click "Save"**

### Method B: Using Command Line

Open PowerShell and run:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -U postgres -c "CREATE DATABASE ksn_ews;"
```

Enter your PostgreSQL password when prompted.

## Step 2: Update Configuration File

Edit `server\.env` file and update the password:

1. **Open:** `server\.env` in a text editor
2. **Find this line:**
   ```
   DB_PASSWORD=postgres
   ```
3. **Change it to your actual PostgreSQL password:**
   ```
   DB_PASSWORD=your_actual_password_here
   ```
4. **Save the file**

## Step 3: Initialize Database Tables

Run these commands to create all tables and set up default data:

```powershell
cd server
npm run migrate
npm run seed
cd ..
```

This will:
- Create all database tables
- Create default admin user (admin@ksn.com / password123)
- Initialize default settings

## Step 4: Start the Application

From the root folder, run:

```powershell
npm run dev
```

This starts:
- **Backend server** on http://localhost:3001
- **Frontend server** on http://localhost:3000

## Step 5: Access the Application

1. **Open your web browser**
2. **Go to:** http://localhost:3000
3. **Login with:**
   - Email: `admin@ksn.com`
   - Password: `password123`

## 🎉 You're Done!

The application should now be running!

## 🆘 Troubleshooting

**"Cannot connect to database"**
- Check password in `server\.env` is correct
- Verify database `ksn_ews` exists
- Make sure PostgreSQL service is running

**"Port already in use"**
- Another application is using port 3000 or 3001
- Stop other applications or change ports in config

**"Module not found"**
- Run `npm install` in root, server, and client folders

Let me know if you need help with any step! 🚀


# How to Start the Servers

## The Problem
"localhost refused to connect" means the servers aren't running.

## Solution: Start the Application

### Step 1: Open PowerShell in the Project Folder

Make sure you're in: `C:\Users\Yuvaan\Desktop\KSN_EWS`

### Step 2: Start the Application

Run this command:

```powershell
npm run dev
```

This will start both:
- Backend server (port 3001)
- Frontend server (port 3000)

### Step 3: Wait for Startup

You should see output like:
```
[0] Server running on port 3001
[1] VITE v5.x.x  ready in xxx ms
[1] ➜  Local:   http://localhost:3000/
```

### Step 4: Open Browser

Once you see the "ready" messages, open:
**http://localhost:3000**

## If You See Errors

**Database connection error:**
- Check PostgreSQL is running
- Verify password in `server\.env`

**Port already in use:**
- Stop other applications using ports 3000/3001
- Or change ports in config files

**Module not found:**
- Run: `npm install` in root, server, and client folders

## Keep the Terminal Open

**Important:** Don't close the terminal while using the app. The servers run in that window.

To stop: Press `Ctrl + C`


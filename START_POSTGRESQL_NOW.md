# 🚀 Start PostgreSQL - Step by Step

## The Problem
PostgreSQL is installed but **not running as a service**. That's why you get connection timeout.

## Solution: Start PostgreSQL Service

### Step 1: Open Services Manager

1. **Press `Windows Key + R`** (or right-click Start button → Run)
2. **Type:** `services.msc`
3. **Press Enter**

### Step 2: Find PostgreSQL Service

In the Services window, look for:
- **"postgresql-x64-18"** 
- **"PostgreSQL 18"**
- **"postgresql-x64-18 - Server"**
- Or any service with "postgres" in the name

**Can't find it?** Scroll through the list or:
- Click on any service name
- Press `P` to jump to services starting with "P"
- Look for PostgreSQL

### Step 3: Start the Service

1. **Right-click** on the PostgreSQL service
2. **Click "Start"**
3. Wait 10-15 seconds for it to start
4. The status should change to **"Running"**

### Step 4: Set to Auto-Start (Optional but Recommended)

1. **Right-click** the PostgreSQL service again
2. **Click "Properties"**
3. **Startup type:** Change to **"Automatic"**
4. Click **OK**

This way, PostgreSQL will start automatically when you boot your computer.

### Step 5: Test Connection in pgAdmin

1. Go back to **pgAdmin**
2. Try connecting again with:
   - **Host:** `localhost`
   - **Port:** `5432`
   - **Username:** `postgres`
   - **Password:** (your password)

It should connect now! ✅

---

## Alternative: If Service Doesn't Exist

If you can't find the PostgreSQL service, PostgreSQL might not be installed as a service. You can:

1. **Reinstall PostgreSQL** and make sure to check "Install as Windows Service" during installation
2. **Or** manually register it as a service (more complex)

---

## Quick Check: Is It Running Now?

After starting, verify it's running:

1. In Services, check the **Status** column - should say "Running"
2. Or in PowerShell, run:
   ```powershell
   Get-Service | Where-Object {$_.DisplayName -like "*PostgreSQL*"}
   ```

---

## Still Having Issues?

**If the service won't start:**
- Check the error message in Services (double-click the service → check "Log On" tab)
- Make sure you have administrator rights
- Try restarting your computer

**If you can't find the service:**
- PostgreSQL might not be fully installed
- Try reinstalling PostgreSQL from: https://www.postgresql.org/download/windows/

Let me know what happens when you try to start it! 🎯


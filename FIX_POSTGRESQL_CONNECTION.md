# Fix PostgreSQL Connection Timeout

## The Problem
Connection timeout means PostgreSQL service is **not running**.

## Solution: Start PostgreSQL Service

### Method 1: Using Services (Easiest)

1. **Press `Windows Key + R`**
2. **Type:** `services.msc`
3. **Press Enter**
4. **Find PostgreSQL service** (look for names like):
   - `postgresql-x64-18`
   - `PostgreSQL 18`
   - `postgresql-x64-18 - Server`
5. **Right-click** on it
6. **Click "Start"**
7. **Wait a few seconds** for it to start
8. **Try connecting in pgAdmin again**

### Method 2: Using PowerShell (Run as Administrator)

Open PowerShell **as Administrator** and run:

```powershell
# Find the service name
Get-Service | Where-Object {$_.DisplayName -like "*PostgreSQL*"}

# Start it (replace with actual service name)
Start-Service postgresql-x64-18
```

### Method 3: Using Command Prompt (Run as Administrator)

1. **Press `Windows Key`**
2. **Type:** `cmd`
3. **Right-click "Command Prompt"** → **Run as administrator**
4. **Run:**
   ```
   net start postgresql-x64-18
   ```

## Verify It's Running

After starting, check if it's running:

```powershell
Get-Service | Where-Object {$_.DisplayName -like "*PostgreSQL*"}
```

Status should show **"Running"** (not "Stopped").

## Set to Start Automatically

To prevent this in the future, set it to start automatically:

1. Open **Services** (`services.msc`)
2. Find PostgreSQL service
3. **Right-click** → **Properties**
4. **Startup type:** Change to **"Automatic"**
5. Click **OK**

## Still Having Issues?

### Check if PostgreSQL is installed correctly:
- Go to: `C:\Program Files\PostgreSQL\18\`
- If this folder doesn't exist, PostgreSQL might not be installed properly

### Check the port:
- Default port is **5432**
- Make sure nothing else is using this port

### Check firewall:
- Windows Firewall might be blocking it
- Try temporarily disabling firewall to test

## After Starting the Service

Once the service is running:
1. **Try pgAdmin connection again**
2. Use: `localhost`, port `5432`, user `postgres`
3. Enter your password
4. Should connect successfully!

Let me know if you need help finding or starting the service! 🚀


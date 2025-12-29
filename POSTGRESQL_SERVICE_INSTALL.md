# PostgreSQL Service Installation Guide

## Where to Find "Install as Service" Option

The option to install PostgreSQL as a Windows service is usually found in these places during installation:

### During Installation Wizard:

1. **"Select Components"** page:
   - Look for "Command Line Tools" or "Server" component
   - Make sure "Server" is checked

2. **"Data Directory"** page:
   - This comes after selecting components
   - The service option might be here

3. **"Service Configuration"** page (THIS IS THE KEY ONE):
   - **Service Name:** Usually `postgresql-x64-18` or `PostgreSQL 18`
   - **Account:** Choose "NT AUTHORITY\NetworkService" (recommended)
   - **Port:** 5432 (default)
   - **Advanced Options:** Make sure service is enabled

4. **"Advanced Options"** or **"Ready to Install"** page:
   - Sometimes there's a checkbox: "Install as Windows Service"
   - Or "Register as Windows Service"

### If You Don't See the Option:

The installer might have **skipped** the service configuration page. This can happen if:
- You chose "Portable" installation
- You unchecked "Server" component
- The installer detected an existing installation

## Solution: Manual Service Setup After Installation

If you've already installed PostgreSQL but without the service, you can create it manually:

### Method 1: Using pg_ctl (Easiest)

1. **Open PowerShell as Administrator:**
   - Right-click Start button
   - Click "Windows PowerShell (Admin)" or "Terminal (Admin)"

2. **Find your PostgreSQL data directory:**
   - Usually: `C:\Program Files\PostgreSQL\18\data`
   - Or check: `C:\Users\[YourUsername]\AppData\Local\PostgreSQL\`

3. **Register as service:**
   ```powershell
   cd "C:\Program Files\PostgreSQL\18\bin"
   .\pg_ctl.exe register -N "postgresql-x64-18" -D "C:\Program Files\PostgreSQL\18\data"
   ```

4. **Start the service:**
   ```powershell
   Start-Service postgresql-x64-18
   ```

### Method 2: Using Command Prompt (Alternative)

1. **Open Command Prompt as Administrator**

2. **Run:**
   ```
   cd "C:\Program Files\PostgreSQL\18\bin"
   pg_ctl.exe register -N "postgresql-x64-18" -D "C:\Program Files\PostgreSQL\18\data"
   ```

3. **Start it:**
   ```
   net start postgresql-x64-18
   ```

## During Reinstallation - Step by Step

If you're reinstalling, follow these steps carefully:

1. **Download PostgreSQL 18** from: https://www.postgresql.org/download/windows/

2. **Run the installer**

3. **On "Select Components" page:**
   - ✅ Check "PostgreSQL Server"
   - ✅ Check "Command Line Tools"
   - ✅ Check "pgAdmin 4" (optional but helpful)

4. **On "Data Directory" page:**
   - Keep default: `C:\Program Files\PostgreSQL\18\data`
   - Or choose your preferred location

5. **On "Service Configuration" page (IMPORTANT):**
   - **Service Name:** `postgresql-x64-18` (or keep default)
   - **Account:** Choose "NT AUTHORITY\NetworkService"
   - **Port:** `5432`
   - **Locale:** Keep default
   - **Make sure the service is enabled/checked!**

6. **On "Password" page:**
   - Set a password for `postgres` user
   - **Remember this password!**

7. **Complete installation**

## Verify Service After Installation

After installation, check if service exists:

```powershell
Get-Service | Where-Object {$_.DisplayName -like "*PostgreSQL*"}
```

You should see a service with status "Running" or "Stopped".

## Quick Check: Is Data Directory Initialized?

If PostgreSQL was installed but not as a service, the data directory might not be initialized. Check:

```powershell
Test-Path "C:\Program Files\PostgreSQL\18\data"
```

If this returns `False`, you need to initialize the database first.

## Need Help?

Let me know:
1. Have you already installed PostgreSQL?
2. Can you see the "Service Configuration" page during installation?
3. What version of PostgreSQL are you installing?

I can guide you through the exact steps! 🚀


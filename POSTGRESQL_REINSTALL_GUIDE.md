# PostgreSQL Reinstallation - Finding Service Option

## 🔍 Where the "Service" Option Appears

During PostgreSQL installation, the service option appears on the **"Service Configuration"** page. Here's what to look for:

### Installation Steps (What You'll See):

1. **Welcome Screen** → Click "Next"

2. **Installation Directory** → Keep default, click "Next"

3. **Select Components** → Make sure these are checked:
   - ✅ **PostgreSQL Server** (MUST BE CHECKED)
   - ✅ Command Line Tools
   - ✅ pgAdmin 4
   - Click "Next"

4. **Data Directory** → Keep default: `C:\Program Files\PostgreSQL\18\data`
   - Click "Next"

5. **🔑 SERVICE CONFIGURATION PAGE** (THIS IS WHERE IT IS!)
   - **Service Name:** `postgresql-x64-18` (or similar)
   - **Account:** Choose **"NT AUTHORITY\NetworkService"**
   - **Port:** `5432`
   - **Locale:** Keep default
   - **⚠️ IMPORTANT:** There should be a checkbox or option that says:
     - "Register as Windows Service" OR
     - "Install as Windows Service" OR
     - The service name field itself indicates it will be a service
   - Click "Next"

6. **Password** → Set password for `postgres` user
   - **Remember this password!**
   - Click "Next"

7. **Port** → `5432` (should already be set)
   - Click "Next"

8. **Advanced Options** → Keep defaults
   - Click "Next"

9. **Ready to Install** → Click "Next"

10. **Installing** → Wait for completion

11. **Completing** → Click "Finish"

## 🎯 Key Point: The Service Configuration Page

The **"Service Configuration"** page is where you configure the Windows service. If you see:
- A field for "Service Name"
- Options for "Account" (NetworkService, Local System, etc.)
- Port configuration

**This means it WILL be installed as a service!** You don't need a separate checkbox - the presence of this page means it's creating a service.

## ❓ If You Don't See "Service Configuration" Page

If the installer **skips** the Service Configuration page, it might be because:

1. **You unchecked "PostgreSQL Server"** on the Components page
   - **Fix:** Reinstall and make sure "PostgreSQL Server" is checked

2. **Portable installation mode**
   - **Fix:** Choose "Full installation" or "Server installation"

3. **Existing installation detected**
   - **Fix:** Uninstall completely first, then reinstall

## 🔧 Alternative: Create Service After Installation

If you've already installed without the service option, you can create it manually:

### Step 1: Initialize Data Directory (if needed)

```powershell
# Open PowerShell as Administrator
cd "C:\Program Files\PostgreSQL\18\bin"
.\initdb.exe -D "C:\Program Files\PostgreSQL\18\data" -U postgres -A password -E UTF8 --locale=English_United States.1252
```

### Step 2: Register as Service

```powershell
.\pg_ctl.exe register -N "postgresql-x64-18" -D "C:\Program Files\PostgreSQL\18\data"
```

### Step 3: Start Service

```powershell
Start-Service postgresql-x64-18
```

## ✅ After Installation - Verify Service

Check if service was created:

```powershell
Get-Service | Where-Object {$_.DisplayName -like "*PostgreSQL*"}
```

You should see a service listed!

## 📝 Quick Checklist During Installation

- [ ] "PostgreSQL Server" component is checked
- [ ] You see a "Service Configuration" page
- [ ] Service Name field is visible
- [ ] Account is set to "NetworkService" or "Local System"
- [ ] Port is set to 5432
- [ ] You set a password for postgres user

## 🆘 Still Having Issues?

**Tell me:**
1. What installer are you using? (EnterpriseDB installer, Stack Builder, etc.)
2. Do you see the "Service Configuration" page?
3. What components are you selecting?

I can provide more specific guidance! 🚀


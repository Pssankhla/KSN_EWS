# How to Install Node.js (Simple Guide)

## Step 1: Download Node.js

1. **Open your web browser**
2. **Go to:** https://nodejs.org/
3. **Click the big green button** that says "LTS" (Long Term Support)
   - This is the recommended version
   - It will download a file like `node-v20.x.x-x64.msi`

## Step 2: Install Node.js

1. **Find the downloaded file** (usually in your Downloads folder)
2. **Double-click** the `.msi` file to start installation
3. **Click "Next"** through the installation wizard
   - Accept the license agreement
   - Keep the default installation path
   - Make sure "Add to PATH" is checked (it should be by default)
4. **Click "Install"**
5. **Wait for installation to complete**
6. **Click "Finish"**

## Step 3: Restart Your Terminal

**IMPORTANT:** After installing Node.js, you MUST:
1. **Close this PowerShell/terminal window**
2. **Open a NEW PowerShell window**
3. **Navigate back to the project folder:**
   ```powershell
   cd C:\Users\Yuvaan\Desktop\KSN_EWS
   ```

## Step 4: Verify Installation

In the NEW terminal window, type:
```powershell
node --version
```

You should see something like: `v20.x.x`

Then type:
```powershell
npm --version
```

You should see something like: `10.x.x`

## What to Do Next

Once Node.js is installed and verified, come back and I'll help you:
1. Install all the project dependencies
2. Set up the database
3. Start the application

---

**Need Help?**
- If you see any errors, let me know what they say
- Make sure you restarted your terminal after installation
- The installation usually takes 2-3 minutes


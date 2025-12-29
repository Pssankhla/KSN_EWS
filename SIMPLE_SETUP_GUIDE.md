# 🚀 Simple Setup Guide - Step by Step

## What You Need First

Before we can start the application, you need to install **Node.js**. This is like installing a program on your computer.

---

## 📥 STEP 1: Install Node.js (5 minutes)

### Option A: Easy Way (Recommended)

1. **Open your web browser** (Chrome, Edge, Firefox, etc.)

2. **Copy and paste this link:**
   ```
   https://nodejs.org/
   ```

3. **You'll see a page with two big buttons:**
   - Click the **LEFT button** that says **"LTS"** (it's usually green)
   - This stands for "Long Term Support" - it's the stable version

4. **The download will start automatically**
   - Look for a file named something like: `node-v20.x.x-x64.msi`
   - It will be in your **Downloads** folder

5. **Install Node.js:**
   - Go to your **Downloads** folder
   - **Double-click** the `.msi` file you just downloaded
   - Click **"Next"** → **"Next"** → **"Install"**
   - Wait for it to finish (about 2-3 minutes)
   - Click **"Finish"**

6. **IMPORTANT - Restart Your Terminal:**
   - **Close this PowerShell window completely**
   - **Open a NEW PowerShell window**
   - Type: `cd C:\Users\Yuvaan\Desktop\KSN_EWS`
   - Press Enter

7. **Verify it worked:**
   - Type: `node --version`
   - You should see: `v20.x.x` or similar
   - Type: `npm --version`
   - You should see: `10.x.x` or similar

---

## 📦 STEP 2: Install Project Dependencies

Once Node.js is installed, come back here and I'll help you run these commands:

```powershell
# Install all the code libraries needed
npm install
cd server
npm install
cd ../client
npm install
cd ..
```

---

## 🗄️ STEP 3: Set Up Database

You'll also need **PostgreSQL** (a database program). 

**Do you have PostgreSQL installed?**
- If YES: Great! We'll configure it next.
- If NO: We can install it or use a simpler option.

---

## ⚙️ STEP 4: Configure Settings

I'll help you create a configuration file with your database password.

---

## 🎬 STEP 5: Start the Application

Finally, we'll start everything with one command:
```powershell
npm run dev
```

Then open: **http://localhost:3000** in your browser!

---

## 🆘 Need Help?

**If you get stuck:**
1. Tell me which step you're on
2. Copy and paste any error messages you see
3. I'll help you fix it!

**Common Issues:**
- "node is not recognized" → You need to restart your terminal after installing Node.js
- "npm is not recognized" → Same as above - restart terminal
- Installation takes time → This is normal, be patient!

---

## ✅ Quick Checklist

- [ ] Node.js downloaded from nodejs.org
- [ ] Node.js installed (double-clicked the .msi file)
- [ ] Terminal/PowerShell restarted
- [ ] Verified with `node --version` (shows a version number)
- [ ] Verified with `npm --version` (shows a version number)

Once all checked, let me know and I'll help with the next steps! 🎉


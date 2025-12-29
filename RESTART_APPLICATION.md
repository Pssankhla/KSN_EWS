# 🔄 How to Restart the Application

## Step-by-Step Instructions

### Step 1: Stop the Current Application

1. **Find the PowerShell/terminal window** where the application is running
2. **Click on that window** to make it active
3. **Press `Ctrl + C`** (hold Ctrl and press C)
   - This stops both the backend and frontend servers
   - You should see the process stop

### Step 2: Navigate to Project Folder

Make sure you're in the correct folder. In PowerShell, type:

```powershell
cd C:\Users\Yuvaan\Desktop\KSN_EWS
```

Press Enter.

### Step 3: Start the Application

Run this command:

```powershell
npm run dev
```

Press Enter.

### Step 4: Wait for Startup

You should see output like:

```
[0] Server running on port 3001
[0] Database connection established successfully.
[1] VITE v5.x.x  ready in xxx ms
[1] ➜  Local:   http://localhost:3000/
```

**Wait until you see both servers ready!**

### Step 5: Open Browser

Once you see the "ready" messages:

1. **Open your web browser** (Chrome, Edge, Firefox, etc.)
2. **Go to:** http://localhost:3000
3. **Login with:**
   - Email: `admin@ksn.com`
   - Password: `password123`

## ✅ Quick Checklist

- [ ] Stopped the application (Ctrl + C)
- [ ] Navigated to project folder
- [ ] Ran `npm run dev`
- [ ] Saw both servers start successfully
- [ ] Opened http://localhost:3000 in browser

## 🆘 Troubleshooting

**"Port already in use" error:**
- Another process is using ports 3000 or 3001
- Close other applications or restart your computer

**"Cannot find module" error:**
- Run: `npm install` in the root folder
- Then try again

**Servers won't start:**
- Check if PostgreSQL is running
- Verify `server\.env` file has correct database password

## 📝 Important Notes

- **Keep the terminal window open** while using the application
- The servers run in that window
- To stop: Press `Ctrl + C` again
- Don't close the terminal while the app is running

---

**That's it! The application should now be running.** 🚀


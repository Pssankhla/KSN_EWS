# Quick Start Guide

## 🚀 Get Started in 5 Minutes

### Step 1: Install Dependencies

```bash
npm install
cd server && npm install
cd ../client && npm install
```

### Step 2: Set Up Database

```bash
# Create PostgreSQL database
createdb ksn_ews
```

### Step 3: Configure Environment

Create `server/.env`:

```env
PORT=3001
NODE_ENV=development
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ksn_ews
DB_USER=postgres
DB_PASSWORD=postgres
JWT_SECRET=change-this-in-production
JWT_EXPIRES_IN=24h
```

### Step 4: Initialize Database

```bash
cd server
npm run migrate
npm run seed
```

### Step 5: Start the Application

From the root directory:

```bash
npm run dev
```

### Step 6: Access the Application

1. Open http://localhost:3000
2. Login with:
   - **Email**: `admin@ksn.com`
   - **Password**: `password123`

### Step 7: Upload Your First File

1. Click "New Upload" in the Uploads page
2. Drag and drop `CRILC.xlsx` (or any Excel/CSV file)
3. Follow the wizard to:
   - Select sheets
   - Map columns
   - Preview data
   - Confirm and run evaluation

### Step 8: View Results

1. Go to Dashboard to see alerts and trends
2. Go to Evaluations to view detailed results
3. Export reports from the Reports page

## 🎯 Key Features

- ✅ **File Upload**: Excel (.xlsx) and CSV support
- ✅ **Column Mapping**: Intelligent column detection
- ✅ **CRILC Evaluation**: Days in default calculation
- ✅ **Financial Analysis**: Ratio calculations and alerts
- ✅ **Dashboard**: Visual charts and alerts
- ✅ **Export**: Excel and CSV export
- ✅ **Settings**: Configurable thresholds

## 📚 Documentation

- [Setup Guide](docs/SETUP.md) - Detailed installation
- [Design Document](docs/DESIGN.md) - Architecture and design
- [API Documentation](docs/API.md) - API endpoints
- [Testing Guide](docs/TESTING.md) - Testing instructions

## 🐛 Troubleshooting

**Database connection fails?**
- Check PostgreSQL is running
- Verify credentials in `.env`

**Port already in use?**
- Change `PORT` in `server/.env`
- Change port in `client/vite.config.js`

**File upload fails?**
- Check file size (max 10MB)
- Verify file type (.xlsx or .csv)

## 🎨 Brand Colors

- **Fuchsia**: #E91E63 (Primary)
- **Turmeric**: #FFC107 (Secondary)
- **Black**: #212121 (Text)

## 📝 Next Steps

1. Upload your CRILC.xlsx file
2. Configure thresholds in Settings
3. Explore the dashboard
4. Export reports

Happy evaluating! 🎉


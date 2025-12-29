# KSN Early Warning System - Design Document

## Version 1.0.0

### Overview

The KSN Early Warning System (EWS) is a web application designed to evaluate loan-related risks through automated analysis of CRILC data and financial statements. The system provides intuitive dashboards, configurable thresholds, and comprehensive reporting capabilities.

---

## Architecture

### Technology Stack

- **Frontend**: React 18 + Vite + Tailwind CSS
- **Backend**: Node.js + Express.js
- **Database**: PostgreSQL with Sequelize ORM
- **Authentication**: JWT with role-based access control
- **File Processing**: xlsx (Excel), papaparse (CSV)
- **Charts**: Recharts
- **Export**: ExcelJS

### System Architecture

```
┌─────────────┐
│   React     │
│  Frontend   │
└──────┬──────┘
       │ HTTP/REST
┌──────▼──────┐
│   Express   │
│   Backend   │
└──────┬──────┘
       │
┌──────▼──────┐
│ PostgreSQL  │
│  Database   │
└─────────────┘
```

---

## Data Model

### Core Entities

1. **User**: Authentication and authorization
   - Roles: Admin, Analyst, Viewer
   - JWT-based authentication

2. **Bank**: Financial institutions being evaluated
   - Name, code, status

3. **Upload**: File upload records
   - File metadata, status, column mappings
   - Links to user who uploaded

4. **CRILCEvent**: Default movement events
   - Event dates, movement type
   - Calculated days in default
   - Alert status

5. **FinancialStatement**: Financial data
   - Balance sheet and income statement items
   - Reconciliation flags

6. **Ratio**: Calculated financial ratios
   - Current, Quick, Debt-to-Equity
   - Profitability ratios (Margin, ROA, ROE)

7. **Alert**: Generated alerts
   - Severity, category, message
   - Links to entity (CRILC or Financial)

8. **Setting**: Configurable thresholds
   - Key-value pairs with types
   - Categorized by domain

9. **AuditLog**: Audit trail
   - User actions, timestamps
   - IP addresses, user agents

---

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user

### Uploads
- `POST /api/uploads` - Upload file
- `GET /api/uploads` - List uploads
- `GET /api/uploads/:id` - Get upload details
- `GET /api/uploads/:id/preview` - Preview parsed data
- `POST /api/uploads/:id/map` - Save column mappings

### Evaluations
- `POST /api/evaluations/run` - Run evaluation
- `GET /api/evaluations/:id/results` - Get evaluation results

### Dashboard
- `GET /api/dashboard/summary` - Dashboard summary
- `GET /api/dashboard/crilc-summary` - CRILC statistics

### Reports
- `GET /api/reports/export/excel` - Export to Excel
- `GET /api/reports/export/csv` - Export to CSV

### Settings
- `GET /api/settings` - Get all settings
- `PUT /api/settings` - Update settings
- `POST /api/settings/init` - Initialize default settings

---

## Business Logic

### CRILC Evaluation

1. **Date Normalization**
   - Detect Excel serial numbers (e.g., 45736)
   - Convert to ISO date format (YYYY-MM-DD)

2. **Event Pairing**
   - Match "Moved to Default" with subsequent "Out of Default"
   - Calculate days difference

3. **Alert Generation**
   - If days in default > threshold → High severity alert
   - Otherwise → OK status

4. **Summary Statistics**
   - Count defaults per bank in 2025
   - Calculate average days in default

### Financial Evaluation

1. **Balance Sheet Reconciliation**
   - Verify: Assets = Liabilities + Equity
   - Flag if discrepancy > 0.01

2. **Income Statement Reconciliation**
   - Verify: Revenue - COGS = Gross Profit
   - Flag if discrepancy

3. **Ratio Calculation**
   - Current Ratio = Current Assets / Current Liabilities
   - Quick Ratio = (Cash + AR) / Current Liabilities
   - Debt-to-Equity = Total Liabilities / Equity
   - Net Profit Margin = Net Income / Revenue
   - ROA = Net Income / Total Assets
   - ROE = Net Income / Equity

4. **Alert Generation**
   - Compare ratios against thresholds
   - Generate alerts with appropriate severity

---

## Security

### OWASP Top 10: 2025 Compliance

1. **A01: Broken Access Control**
   - JWT-based authentication
   - Role-based authorization middleware
   - Resource ownership checks

2. **A02: Cryptographic Failures**
   - Bcrypt password hashing (10 rounds)
   - JWT secrets in environment variables
   - HTTPS recommended for production

3. **A03: Injection**
   - Sequelize ORM with parameterized queries
   - Input validation with express-validator
   - Joi schema validation

4. **A04: Insecure Design**
   - RBAC implementation
   - Audit logging
   - Secure file upload handling

5. **A05: Security Misconfiguration**
   - Helmet.js for security headers
   - Environment-based configuration
   - Error message sanitization

6. **A06: Vulnerable Components**
   - Regular dependency updates
   - npm audit checks

7. **A07: Authentication Failures**
   - Secure password requirements
   - Token expiration
   - Account lockout (future enhancement)

8. **A08: Software and Data Integrity**
   - File type validation
   - MIME type checks
   - Size limits

9. **A09: Logging and Monitoring Failures**
   - Winston structured logging
   - Audit trail
   - Error tracking

10. **A10: Server-Side Request Forgery**
    - No external requests from server
    - File processing in isolated environment

---

## UI/UX Design

### Brand Colors
- **Fuchsia**: #E91E63 (primary actions, alerts)
- **Turmeric**: #FFC107 (secondary actions, highlights)
- **Black**: #212121 (text, headers)

### Accessibility
- High contrast text
- Keyboard navigation support
- ARIA labels on interactive elements
- Focus indicators

### Components
- Responsive sidebar navigation
- Modal wizards for multi-step processes
- Toast notifications for feedback
- Data tables with sorting/filtering
- Chart visualizations

---

## Testing Strategy

### Unit Tests
- Service functions (evaluators)
- Utility functions (date normalization, parsing)
- Model validations

### Integration Tests
- API endpoints
- Database operations
- File upload workflow

### Test Coverage Target
- Core modules: > 80%
- Overall: > 70%

---

## Deployment

### Environment Variables

**Backend (.env)**
```
PORT=3001
NODE_ENV=production
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ksn_ews
DB_USER=postgres
DB_PASSWORD=<secure>
JWT_SECRET=<secure-random>
```

**Frontend**
- Build with `npm run build`
- Serve static files via nginx or CDN

### Database Migration
```bash
cd server
npm run migrate
npm run seed
```

---

## Future Enhancements

1. Real-time notifications
2. Advanced filtering and search
3. Custom alert rules
4. Multi-tenant support
5. API rate limiting per user
6. Data export scheduling
7. Email reports
8. Mobile responsive improvements

---

## Change Log

### v1.0.0 (Initial Release)
- Core file upload and parsing
- CRILC evaluation with alerts
- Financial statement evaluation
- Dashboard with charts
- Export to Excel/CSV
- Settings management
- Authentication and authorization

---

## Contact

For questions or issues, please refer to the project repository.


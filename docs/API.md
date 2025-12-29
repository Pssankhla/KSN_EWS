# KSN EWS API Documentation

## Base URL
```
http://localhost:3001/api
```

## Authentication

Most endpoints require authentication via JWT token in the Authorization header:
```
Authorization: Bearer <token>
```

---

## Endpoints

### Authentication

#### Register
```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securepassword",
  "firstName": "John",
  "lastName": "Doe",
  "role": "Analyst" // Optional: Admin, Analyst, Viewer
}
```

#### Login
```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securepassword"
}

Response:
{
  "token": "jwt-token",
  "user": { ... }
}
```

#### Get Current User
```http
GET /auth/me
Authorization: Bearer <token>
```

---

### Uploads

#### Upload File
```http
POST /uploads
Authorization: Bearer <token>
Content-Type: multipart/form-data

file: <file>

Response:
{
  "id": "uuid",
  "fileName": "data.xlsx",
  "fileType": "xlsx",
  "sheetNames": ["CRILC", "Sheet2"],
  "status": "Uploaded"
}
```

#### List Uploads
```http
GET /uploads?limit=50&offset=0
Authorization: Bearer <token>
```

#### Get Upload Details
```http
GET /uploads/:id
Authorization: Bearer <token>
```

#### Preview Upload Data
```http
GET /uploads/:id/preview
Authorization: Bearer <token>
```

#### Save Column Mappings
```http
POST /uploads/:id/map
Authorization: Bearer <token>
Content-Type: application/json

{
  "selectedSheets": ["CRILC"],
  "columnMappings": {
    "CRILC": {
      "Name of the Bank": "bank_name",
      "Date": "date",
      "Movement of Default": "movement"
    }
  }
}
```

---

### Evaluations

#### Run Evaluation
```http
POST /evaluations/run
Authorization: Bearer <token>
Content-Type: application/json

{
  "uploadId": "uuid"
}

Response:
{
  "uploadId": "uuid",
  "status": "Evaluated",
  "results": {
    "crilc": { ... },
    "financial": { ... }
  }
}
```

#### Get Evaluation Results
```http
GET /evaluations/:id/results
Authorization: Bearer <token>

Response:
{
  "crilcEvents": [ ... ],
  "financialStatements": [ ... ],
  "alerts": [ ... ]
}
```

---

### Dashboard

#### Get Dashboard Summary
```http
GET /dashboard/summary
Authorization: Bearer <token>

Response:
{
  "trend": [
    { "month": "2025-01", "approved": 100, "rejected": 20 }
  ],
  "approvedWithAlerts": {
    "count": 5,
    "items": [ ... ]
  },
  "pendingWithAlerts": {
    "count": 3,
    "items": [ ... ]
  },
  "statistics": {
    "totalAlerts": 10,
    "alertsBySeverity": [ ... ],
    "alertsByBank": [ ... ]
  }
}
```

#### Get CRILC Summary
```http
GET /dashboard/crilc-summary?year=2025
Authorization: Bearer <token>
```

---

### Reports

#### Export to Excel
```http
GET /reports/export/excel?uploadId=uuid&type=crilc
Authorization: Bearer <token>

Response: Excel file (binary)
```

#### Export to CSV
```http
GET /reports/export/csv?uploadId=uuid&type=financial
Authorization: Bearer <token>

Response: CSV file (text/csv)
```

---

### Settings

#### Get Settings
```http
GET /settings
Authorization: Bearer <token>

Response:
{
  "CRILC": [
    { "key": "daysInDefaultThreshold", "value": 5, "type": "number" }
  ],
  "Financial": [ ... ]
}
```

#### Update Settings
```http
PUT /settings
Authorization: Bearer <token>
Content-Type: application/json

{
  "settings": [
    {
      "key": "daysInDefaultThreshold",
      "value": 7,
      "type": "number",
      "category": "CRILC"
    }
  ]
}
```

#### Initialize Default Settings
```http
POST /settings/init
Authorization: Bearer <token>
```

---

## Error Responses

All errors follow this format:
```json
{
  "error": "Error message",
  "details": "Additional details (development only)"
}
```

### Status Codes
- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `409` - Conflict
- `500` - Internal Server Error

---

## Rate Limiting

- 100 requests per 15 minutes per IP
- Applied to all `/api/` routes

---

## File Upload Limits

- Maximum file size: 10MB
- Allowed types: `.xlsx`, `.csv`
- MIME types validated


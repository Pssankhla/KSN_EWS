# KSN Early Warning System (EWS)

A secure, user-friendly Early Warning System web application for loan-related risk evaluation.

## Features

- **File Ingestion**: Upload Excel (.xlsx) and CSV files with intelligent column mapping
- **Automated Evaluations**: CRILC and Financial statement analysis with configurable thresholds
- **Dashboard**: Interactive charts and alerts visualization
- **Export Capabilities**: Export reports to Excel or CSV
- **Security**: OWASP Top 10: 2025 compliant with role-based access control

## Tech Stack

- **Frontend**: React + Vite + Tailwind CSS
- **Backend**: Node.js + Express
- **Database**: PostgreSQL
- **Authentication**: JWT with RBAC

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- PostgreSQL 14+

### Installation

1. Clone the repository
2. Install root dependencies: `npm install`
3. Install server dependencies: `cd server && npm install`
4. Install client dependencies: `cd client && npm install`
5. Set up environment variables (see `.env.example`)
6. Run database migrations: `cd server && npm run migrate`
7. Start development servers: `npm run dev`

## Project Structure

```
KSN_EWS/
├── client/          # React frontend
├── server/          # Express backend
├── docs/            # Design documents
└── tests/           # Integration tests
```

## Development

- `npm run dev` - Start both frontend and backend in development mode
- `npm test` - Run all tests
- `npm run lint` - Lint code

## License

MIT


# Project Structure

This document explains the organization of the TLC Survey codebase.

## Directory Layout

```
/
├── .github/workflows/    # GitHub Actions CI/CD
├── functions/            # Cloudflare Pages Functions (API endpoints)
│   ├── api/              # API endpoint handlers
│   │   ├── submit.js     # Form submission handler
│   │   ├── dashboard.js  # Dashboard statistics
│   │   ├── admin.js      # Admin panel endpoints
│   │   ├── sanitize.js   # Data sanitization
│   │   └── backup.js     # Backup operations
│   ├── utils/            # Utility functions
│   │   ├── auth.js       # Authentication utilities
│   │   ├── sanitization.js  # Content sanitization
│   │   └── environment.js   # Environment detection
│   └── __tests__/        # Function tests
├── migrations/           # D1 database migrations
│   ├── 0001_init.sql    # Initial schema
│   └── ...               # Schema evolution
├── public/               # Static assets
│   ├── _headers          # Cloudflare headers
│   └── _redirects       # URL redirects
├── scripts/              # Deployment and utility scripts
│   ├── backup.sh/ps1     # Backup scripts
│   ├── restore.sh/ps1    # Restore scripts
│   └── setup-sandbox.sh/ps1  # Sandbox setup
├── src/                  # React application
│   ├── components/       # React components
│   │   ├── SurveyForm.jsx      # Main survey form
│   │   ├── AdminPage.jsx      # Admin panel
│   │   ├── DashboardPage.jsx  # Dashboard UI
│   │   └── ...                # Other components
│   ├── services/         # API clients
│   │   ├── api.js        # Main API client
│   │   ├── auth.js       # Authentication service
│   │   └── dashboard.js  # Dashboard service
│   ├── styles/           # Global styles
│   │   └── globals.css   # Tailwind and custom styles
│   ├── utils/            # Client-side utilities
│   │   ├── branching.js  # Survey branching logic
│   │   ├── cookies.js    # Cookie management
│   │   └── storage.js    # Local storage
│   └── main.jsx          # Application entry point
├── package.json          # Dependencies and scripts
├── vite.config.js        # Vite configuration
├── tailwind.config.js    # Tailwind CSS configuration
└── wrangler.toml         # Cloudflare configuration
```

## Key Files

### API Endpoints (`functions/api/`)

- **`submit.js`**: Handles form submissions, rate limiting, and data validation
- **`dashboard.js`**: Provides aggregated statistics and reports
- **`admin.js`**: Admin panel endpoints for managing submissions
- **`sanitize.js`**: Data sanitization and approval workflow
- **`backup.js`**: Automated backup operations

### React Components (`src/components/`)

- **`SurveyForm.jsx`**: Main multi-step survey form
- **`AdminPage.jsx`**: Admin panel interface
- **`DashboardPage.jsx`**: Public dashboard for viewing statistics
- **`*Survey.jsx`**: Individual survey type components (HardwareSurvey, BugSurvey, etc.)

### Configuration Files

- **`wrangler.toml`**: Cloudflare Pages configuration (D1 databases, KV namespaces, environment variables)
- **`vite.config.js`**: Vite build configuration
- **`tailwind.config.js`**: Tailwind CSS theme and design tokens
- **`package.json`**: Node.js dependencies and npm scripts

### Database Migrations (`migrations/`)

Migration files define the database schema evolution:
- `0001_init.sql`: Initial table structure
- `0002_*.sql`: Schema changes over time

## Code Organization Principles

1. **Separation of Concerns**: API logic in `functions/`, UI in `src/components/`
2. **Shared Utilities**: Common utilities in `functions/utils/` and `src/utils/`
3. **Test Co-location**: Tests live next to the code they test (`__tests__/` folders)
4. **Configuration as Code**: All infrastructure config in `wrangler.toml`

## Where to Find Things

- **Adding a new API endpoint**: `functions/api/`
- **Adding a new React component**: `src/components/`
- **Changing database schema**: `migrations/`
- **Updating styles**: `src/styles/globals.css` or `tailwind.config.js`
- **Adding tests**: Create `__tests__/` folder next to the file being tested
- **Deployment scripts**: `scripts/`

## Import Paths

The project uses relative imports. Common patterns:

```javascript
// In components
import { api } from '../services/api'
import { Footer } from './Footer'

// In functions
import { createMockEnv } from '../__tests__/test-utils.js'
import { sanitizeContent } from '../utils/sanitization.js'
```

## Next Steps

- Read the [Architecture Overview](./Architecture-Overview.md)
- Check out the [Database Schema](./Database-Schema.md)
- Review the [Testing Guide](./Testing-Guide.md)


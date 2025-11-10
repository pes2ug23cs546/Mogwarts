# Helping Hands Software

Retail store shift management system allowing management staff to enroll for working shifts during busy periods.

## Project Structure

```
MogwartsAlumni/
├── backend/          # Node.js/Express API
├── frontend/         # React.js application
├── Reference/        # Project documentation (SRS, SAD, Test Plans)
├── JIRA_STORIES.md   # All Jira stories organized by sprint
└── TASK_BREAKDOWN.md # Complete task breakdown with tools
```

## Tech Stack

### Backend
- **Node.js** with **Express.js**
- **MySQL** database with **Sequelize** ORM
- **JWT** for authentication
- **Winston** for logging
- **bcrypt** for password hashing

### Frontend
- **React.js**
- **React Router** for routing
- **Axios** for API calls
- **Chart.js** for reports

## Prerequisites

- Node.js (v14 or higher)
- MySQL (v8.0 or higher)
- npm or yarn

## Setup Instructions

### 1. Database Setup

Create a MySQL database:

```sql
CREATE DATABASE helping_hands;
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create .env file from .env.example
cp .env.example .env

# Edit .env with your database credentials
# DB_NAME=helping_hands
# DB_USER=root
# DB_PASSWORD=your_password

# Initialize database (creates tables and default admin)
npm run init-db

# Start development server
npm run dev
```

Backend will run on `http://localhost:5000`

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies (already done if using create-react-app)
npm install

# Start development server
npm start
```

Frontend will run on `http://localhost:3000`

## Default Admin Account

After running `npm run init-db`:
- **Username:** admin
- **Password:** Admin@123 (or set ADMIN_PASSWORD in .env)

## CI/CD Pipeline

Our project uses **GitHub Actions** for continuous integration and deployment.

### Pipeline Stages

The CI/CD pipeline consists of **5 stages** that run on every push and pull request:

#### 1. Build Stage
- **Purpose:** Install dependencies and verify build
- **Actions:**
  - Frontend: `npm ci` (install dependencies)
  - Backend: `npm ci` (install dependencies)
- **Failure:** Pipeline stops if dependencies cannot be installed

#### 2. Test Stage
- **Purpose:** Run all test suites
- **Actions:**
  - Frontend: `npm test -- --watchAll=false --coverage`
  - Backend: `npm run test:coverage`
- **Test Types:**
  - Unit tests (`tests/unit/`)
  - Integration tests (`tests/integration/`)
  - System tests (`tests/system/`)
- **Failure:** Pipeline continues but reports test failures

#### 3. Coverage Stage
- **Purpose:** Measure code coverage and enforce threshold
- **Actions:**
  - Generate coverage reports (HTML, text, lcov)
  - Check coverage threshold: **≥75%**
  - Upload coverage reports as artifacts
- **Threshold:** 75% line coverage required
- **Failure:** Pipeline fails if coverage is below 75%

#### 4. Lint Stage
- **Purpose:** Static code analysis and quality checks
- **Actions:**
  - Frontend: `npm run lint` (ESLint)
  - Backend: `npm run lint` (ESLint or equivalent)
  - Generate lint reports
  - Upload lint reports as artifacts
- **Quality Gate:** No critical linting errors
- **Failure:** Pipeline continues but reports linting issues

#### 5. Security Scan Stage
- **Purpose:** Detect vulnerabilities in dependencies
- **Actions:**
  - Frontend: `npm audit --audit-level=high`
  - Backend: `npm audit --audit-level=high`
  - Generate security reports (JSON)
  - Upload security reports as artifacts
- **Failure:** Pipeline continues but reports vulnerabilities

#### 6. Deployment Stage (Main Branch Only)
- **Purpose:** Create deployment artifact
- **Actions:**
  - Downloads all artifacts (coverage, lint, security reports)
  - Packages source code + reports + documentation
  - Creates `.zip` deployment package
  - Uploads deployment artifact
- **Artifact Contents:**
  - ✅ Source code (backend/src, frontend/src)
  - ✅ Coverage reports (HTML)
  - ✅ Lint reports
  - ✅ Security reports
  - ✅ README and documentation
  - ✅ Dependency manifests (package.json)

### Pipeline Configuration

**Location:** `.github/workflows/ci-cd.yml`

**Triggers:**
- Push to any branch
- Pull requests to `main` branch

**Artifacts:**
- Coverage reports: Available for 30 days
- Lint reports: Available for 30 days
- Security reports: Available for 30 days
- Deployment package: Available for 30 days

### Running Pipeline Locally

You can run the same checks locally before pushing:

```bash
# Backend
cd backend

# Install dependencies
npm ci

# Run tests with coverage
npm run test:coverage

# Check coverage (should be ≥75%)
# View coverage/coverage-summary.json

# Run linting
npm run lint

# Security audit
npm audit --audit-level=high

# Frontend
cd frontend

# Install dependencies
npm ci

# Run tests
npm test -- --watchAll=false --coverage

# Run linting
npm run lint

# Security audit
npm audit --audit-level=high
```

### Quality Gates

| Stage | Threshold | Action on Failure |
|-------|-----------|-------------------|
| Build | Must succeed | Pipeline stops |
| Test | All tests pass | Pipeline continues, reports failures |
| Coverage | ≥75% line coverage | Pipeline fails |
| Lint | No critical errors | Pipeline continues, reports issues |
| Security | No high severity vulnerabilities | Pipeline continues, reports vulnerabilities |

### Viewing Pipeline Results

1. **GitHub Actions Tab:**
   - Go to your repository on GitHub
   - Click "Actions" tab
   - View latest workflow runs
   - Click on a run to see detailed logs

2. **Coverage Reports:**
   - Download `backend-coverage-*` artifact
   - Extract and open `coverage/lcov-report/index.html` in browser

3. **Deployment Artifact:**
   - Download `deployment-package-*` artifact
   - Extract to view complete package with all reports

### Pipeline Status Badge

Add this to your README to show pipeline status:

```markdown
![CI/CD Pipeline](https://github.com/YOUR_USERNAME/YOUR_REPO/workflows/CI/CD%20Pipeline/badge.svg)
```

## Role-Based Registration

### Manager Registration
- Anyone can register as a **Manager** (default role)
- Managers can enroll in shifts and view their schedules

### Admin/Scheduler Registration
- **Store Admin** and **Scheduler** roles require a special registration password
- Default admin registration password: `AdminSecret2024!`
- Set `ADMIN_REGISTRATION_PASSWORD` in `.env` to change it
- **Note:** Store Admin and Scheduler have the same permissions (both can manage shifts, approve enrollments, etc.)

When registering as Admin/Scheduler, you'll be prompted for the admin registration password.

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new manager
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get current user profile (requires auth)

### Health Check
- `GET /health` - Server health status

## Environment Variables

See `backend/.env.example` for all required environment variables.

Key variables:
- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`
- `JWT_SECRET` - Secret key for JWT tokens
- `ADMIN_REGISTRATION_PASSWORD` - Password required to register as Admin/Scheduler (default: `AdminSecret2024!`)
- `ADMIN_PASSWORD` - Password for default admin account created by init-db (default: `Admin@123`)
- `HR_API_BASE_URL`, `HR_API_KEY` - HR system integration
- `SMS_API_KEY` - SMS notification service (optional)
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_SECURE` - Email configuration (for real email sending)
- `EMAIL_FROM` - Email address to send from (default: `noreply@helpinghands.com`)

### Email Notifications Setup

The system sends email notifications when:
- Manager's enrollment is approved ✅
- Manager's enrollment is rejected ❌
- Shift assignments are overridden

**For Development (Logging Only):**
- No configuration needed - emails are logged to console/backend logs
- Check backend logs to see email notifications

**For Production (Real Emails):**

**Option 1: EmailJS (Easiest - Recommended)**
1. Sign up at https://www.emailjs.com (free tier available)
2. Create an email service (Gmail, Outlook, etc.)
3. Create an email template
4. Get your Service ID, Template ID, and Public Key
5. Add to your `.env` file:
```env
EMAILJS_SERVICE_ID=your_service_id
EMAILJS_TEMPLATE_ID=your_template_id
EMAILJS_PUBLIC_KEY=your_public_key
EMAIL_FROM=noreply@helpinghands.com
```

**Option 2: SMTP (Gmail, SendGrid, etc.)**
Add to your `.env` file:
```env
# Gmail Example
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
EMAIL_FROM=noreply@helpinghands.com

# Or use other SMTP providers (SendGrid, Mailgun, etc.)
```

**Note:** EmailJS is easier to set up and doesn't require SMTP credentials. The system will try EmailJS first, then SMTP, then fall back to logging.

## Development

### Backend
```bash
cd backend
npm run dev  # Starts with nodemon (auto-reload)
```

### Frontend
```bash
cd frontend
npm start  # Starts React dev server
```

## Testing

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test
```

## Project Status

### Completed ✅
- Project structure setup
- Database models (User, Shift, Enrollment, Attendance, AuditLog, Feedback)
- Authentication system (Registration, Login)
- Middleware (Auth, RBAC, Audit Logging)
- Services (Notification, HR Integration)
- Conflict checking utility

### In Progress 🔄
- Shift enrollment features
- Admin dashboard
- Notification system integration
- Real-time roster

### To Do 📋
- Attendance tracking
- Reporting features
- Performance optimization
- WCAG accessibility
- Security hardening

## Team

Team 8:
- Shreyas Sreenivas
- Shashwath Solanki
- Shaunak A. Rai
- Shivam Anand

## Documentation

- **SRS:** `Reference/SE_SRS_team8.docx`
- **SAD:** `Reference/SE_SAD_team8.docx`
- **Test Plan:** `Reference/SE_Test_Plan_Team8.docx`
- **Jira Stories:** `JIRA_STORIES.md`
- **Task Breakdown:** `TASK_BREAKDOWN.md`

## License

ISC

# Mogwarts

# Developer Guide

This guide provides comprehensive information for developers working on this project.

## Table of Contents

- [Prerequisites and System Requirements](#prerequisites-and-system-requirements)
- [Local Development Setup](#local-development-setup)
- [Project Architecture](#project-architecture)
- [Coding Standards and Style Guide](#coding-standards-and-style-guide)
- [Testing Strategy](#testing-strategy)
- [Debugging Tips](#debugging-tips)
- [Deployment Process](#deployment-process)
- [Troubleshooting Common Issues](#troubleshooting-common-issues)

---

## Prerequisites and System Requirements

### Required Software

- **Node.js**: v18.0.0 or higher
  - Check version: `node --version`
  - Download: https://nodejs.org/

- **npm**: v9.0.0 or higher (comes with Node.js)
  - Check version: `npm --version`

- **Git**: v2.30.0 or higher
  - Check version: `git --version`
  - Download: https://git-scm.com/

### Optional Tools

- **Docker**: v20.10.0 or higher (for containerized development)
  - Check version: `docker --version`
  - Download: https://www.docker.com/

- **VS Code**: Recommended IDE with suggested extensions:
  - ESLint
  - Prettier
  - GitLens
  - Docker (if using containers)

### System Requirements

- **Operating System**: Linux, macOS, or Windows with WSL2
- **RAM**: Minimum 8GB, recommended 16GB
- **Disk Space**: At least 2GB free space
- **Network**: Stable internet connection for dependency installation

### Environment Setup

Ensure the following are configured:

```bash
# Check if Node.js is installed
node --version

# Check if npm is installed
npm --version

# Check if Git is installed
git --version
```

---

## Local Development Setup

### Step 1: Clone the Repository

```bash
# Clone via HTTPS
git clone https://github.com/your-org/your-repo.git

# Or via SSH (recommended for contributors)
git clone git@github.com:your-org/your-repo.git

# Navigate to project directory
cd your-repo
```

### Step 2: Install Dependencies

```bash
# Install all project dependencies
npm install

# Or using yarn
yarn install

# Or using pnpm
pnpm install
```

### Step 3: Configure Environment Variables

Create a `.env` file in the project root:

```bash
# Copy the example environment file
cp .env.example .env
```

Edit `.env` with your local configuration:

```env
# Application
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=your_db_name
DB_USER=your_db_user
DB_PASSWORD=your_db_password

# API Keys (for local development)
API_KEY=your_development_api_key
SECRET_KEY=your_secret_key_here

# External Services
REDIS_URL=redis://localhost:6379
```

### Step 4: Database Setup

```bash
# Start database (if using Docker)
docker-compose up -d postgres

# Run migrations
npm run db:migrate

# Seed the database with test data
npm run db:seed
```

### Step 5: Start Development Server

```bash
# Start the development server
npm run dev

# Server should now be running at http://localhost:3000
```

### Step 6: Verify Installation

```bash
# Run health check
curl http://localhost:3000/health

# Expected response:
# {"status": "ok", "timestamp": "2026-02-13T..."}
```

### Docker-Based Development (Alternative)

If you prefer using Docker for development:

```bash
# Build and start all services
docker-compose up --build

# Run in detached mode
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

---

## Project Architecture

### Directory Structure

```
.
├── src/                    # Source code
│   ├── api/               # API routes and controllers
│   │   ├── controllers/   # Route handlers
│   │   ├── middleware/    # Express middleware
│   │   └── routes/        # Route definitions
│   ├── config/            # Configuration files
│   │   ├── database.js    # Database configuration
│   │   ├── app.js         # Application configuration
│   │   └── constants.js   # Application constants
│   ├── models/            # Data models
│   │   ├── User.js        # User model
│   │   └── index.js       # Model exports
│   ├── services/          # Business logic layer
│   │   ├── userService.js # User-related business logic
│   │   └── authService.js # Authentication logic
│   ├── utils/             # Utility functions
│   │   ├── logger.js      # Logging utility
│   │   ├── validators.js  # Input validation
│   │   └── helpers.js     # Generic helper functions
│   ├── db/                # Database related files
│   │   ├── migrations/    # Database migrations
│   │   └── seeds/         # Database seed files
│   └── index.js           # Application entry point
├── tests/                 # Test files
│   ├── unit/              # Unit tests
│   ├── integration/       # Integration tests
│   ├── e2e/               # End-to-end tests
│   └── fixtures/          # Test data and fixtures
├── docs/                  # Documentation
│   ├── DEVELOPMENT.md     # This file
│   ├── API.md             # API documentation
│   └── ARCHITECTURE.md    # Architecture details
├── scripts/               # Utility scripts
│   ├── setup.sh           # Setup script
│   └── deploy.sh          # Deployment script
├── public/                # Static files
├── .env.example           # Example environment variables
├── .gitignore             # Git ignore rules
├── package.json           # Project dependencies
├── docker-compose.yml     # Docker composition
├── Dockerfile             # Docker image definition
└── README.md              # Project overview
```

### Key Components

#### `src/index.js`
Application entry point. Initializes the server, connects to database, and starts listening for requests.

```javascript
// Example structure
const app = require('./config/app');
const { PORT } = require('./config/constants');
const logger = require('./utils/logger');

app.listen(PORT, () => {
  logger.info(`Server running on port ${PORT}`);
});
```

#### `src/api/routes/`
Defines all application routes. Each resource typically has its own route file.

```javascript
// Example: src/api/routes/userRoutes.js
const express = require('express');
const router = express.Router();
const userController = require('../controllers/userController');
const auth = require('../middleware/auth');

router.get('/', auth, userController.getAllUsers);
router.get('/:id', auth, userController.getUserById);
router.post('/', userController.createUser);
router.put('/:id', auth, userController.updateUser);
router.delete('/:id', auth, userController.deleteUser);

module.exports = router;
```

#### `src/api/controllers/`
Contains request handlers that process incoming requests and return responses.

```javascript
// Example: src/api/controllers/userController.js
const userService = require('../../services/userService');
const logger = require('../../utils/logger');

exports.getAllUsers = async (req, res, next) => {
  try {
    const users = await userService.findAll();
    res.json({ data: users });
  } catch (error) {
    logger.error('Error fetching users:', error);
    next(error);
  }
};
```

#### `src/services/`
Business logic layer. Controllers call services, services contain the core application logic.

```javascript
// Example: src/services/userService.js
const User = require('../models/User');
const bcrypt = require('bcrypt');

class UserService {
  async findAll() {
    return await User.findAll();
  }

  async findById(id) {
    const user = await User.findByPk(id);
    if (!user) {
      throw new Error('User not found');
    }
    return user;
  }

  async create(userData) {
    const hashedPassword = await bcrypt.hash(userData.password, 10);
    return await User.create({
      ...userData,
      password: hashedPassword
    });
  }
}

module.exports = new UserService();
```

#### `src/models/`
Data models representing database entities.

```javascript
// Example: src/models/User.js
const { Model, DataTypes } = require('sequelize');
const sequelize = require('../config/database');

class User extends Model {}

User.init({
  id: {
    type: DataTypes.UUID,
    defaultValue: DataTypes.UUIDV4,
    primaryKey: true
  },
  email: {
    type: DataTypes.STRING,
    allowNull: false,
    unique: true,
    validate: {
      isEmail: true
    }
  },
  username: {
    type: DataTypes.STRING,
    allowNull: false,
    unique: true
  },
  password: {
    type: DataTypes.STRING,
    allowNull: false
  }
}, {
  sequelize,
  modelName: 'User',
  tableName: 'users',
  timestamps: true
});

module.exports = User;
```

### Data Flow

```
Request → Routes → Middleware → Controller → Service → Model → Database
                                                              ↓
Response ← Routes ← Middleware ← Controller ← Service ← Model
```

### Design Patterns

- **MVC Pattern**: Separation of concerns between Models, Views (API responses), and Controllers
- **Service Layer**: Business logic separated from request handling
- **Repository Pattern**: Data access abstraction through models
- **Middleware Pattern**: Request/response processing pipeline
- **Dependency Injection**: Services injected into controllers for testability

---

## Coding Standards and Style Guide

### General Principles

1. **Write Clean, Readable Code**: Code is read more often than written
2. **SOLID Principles**: Follow Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion
3. **DRY (Don't Repeat Yourself)**: Avoid code duplication
4. **KISS (Keep It Simple, Stupid)**: Prefer simple solutions over complex ones
5. **YAGNI (You Aren't Gonna Need It)**: Don't add functionality until needed

### JavaScript/Node.js Style Guide

#### Naming Conventions

```javascript
// Constants: UPPER_SNAKE_CASE
const MAX_RETRY_ATTEMPTS = 3;
const API_BASE_URL = 'https://api.example.com';

// Variables and functions: camelCase
const userName = 'john_doe';
function getUserById(id) { }

// Classes: PascalCase
class UserService { }
class HttpClient { }

// Private properties/methods: prefix with underscore
class Example {
  _privateMethod() { }
  publicMethod() { }
}

// File names: kebab-case
// user-service.js
// api-client.js
// database-config.js
```

#### Code Formatting

Use Prettier for automatic formatting. Configuration in `.prettierrc`:

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false
}
```

#### ESLint Configuration

Use ESLint for code quality. Configuration in `.eslintrc.js`:

```javascript
module.exports = {
  env: {
    node: true,
    es2021: true,
  },
  extends: ['eslint:recommended', 'prettier'],
  rules: {
    'no-console': 'warn',
    'no-unused-vars': 'error',
    'prefer-const': 'error',
    'no-var': 'error',
  },
};
```

#### Function Structure

```javascript
// Good: Small, focused functions
function calculateTotalPrice(items) {
  return items.reduce((total, item) => total + item.price, 0);
}

// Good: Use async/await over callbacks
async function fetchUserData(userId) {
  try {
    const user = await User.findById(userId);
    return user;
  } catch (error) {
    logger.error('Error fetching user:', error);
    throw error;
  }
}

// Good: Destructuring for cleaner code
function createUser({ email, username, password }) {
  // Function body
}

// Good: Default parameters
function paginate(items, page = 1, pageSize = 10) {
  const start = (page - 1) * pageSize;
  return items.slice(start, start + pageSize);
}
```

#### Error Handling

```javascript
// Always use try-catch for async operations
async function handleRequest(req, res, next) {
  try {
    const result = await someAsyncOperation();
    res.json(result);
  } catch (error) {
    // Let error middleware handle it
    next(error);
  }
}

// Custom error classes
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = 'ValidationError';
    this.statusCode = 400;
  }
}

// Usage
if (!email) {
  throw new ValidationError('Email is required');
}
```

#### Comments and Documentation

```javascript
/**
 * Retrieves a user by their unique identifier
 * @param {string} userId - The unique user identifier
 * @returns {Promise<User>} The user object
 * @throws {NotFoundError} When user doesn't exist
 */
async function getUserById(userId) {
  const user = await User.findByPk(userId);
  if (!user) {
    throw new NotFoundError('User not found');
  }
  return user;
}

// Use comments for complex logic
function calculateDiscount(price, userTier) {
  // Premium users get 20% discount
  // Gold users get 15% discount
  // Standard users get 10% discount
  const discountRates = {
    premium: 0.20,
    gold: 0.15,
    standard: 0.10,
  };

  return price * (1 - discountRates[userTier]);
}
```

#### Avoid Common Pitfalls

```javascript
// Bad: Callback hell
getData(function(a) {
  getMoreData(a, function(b) {
    getEvenMoreData(b, function(c) {
      // ...
    });
  });
});

// Good: Use async/await
async function processData() {
  const a = await getData();
  const b = await getMoreData(a);
  const c = await getEvenMoreData(b);
  return c;
}

// Bad: Not handling promises
doSomethingAsync(); // Unhandled promise

// Good: Always handle promises
doSomethingAsync().catch(error => logger.error(error));

// Bad: Modifying parameters
function addItem(items, item) {
  items.push(item); // Mutates original array
  return items;
}

// Good: Return new values
function addItem(items, item) {
  return [...items, item];
}
```

### Git Commit Messages

Follow conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

Examples:

```
feat(auth): add JWT authentication

Implemented JWT-based authentication with refresh tokens.
Added middleware for protected routes.

Closes #123
```

```
fix(api): resolve null pointer in user controller

Fixed bug where getUserById would crash when user not found.
Now properly returns 404 status.

Fixes #456
```

---

## Testing Strategy

### Testing Pyramid

```
       /\
      /  \     E2E Tests (few)
     /____\
    /      \   Integration Tests (some)
   /________\
  /          \ Unit Tests (many)
 /____________\
```

### Unit Tests

Test individual functions and methods in isolation.

**Location**: `tests/unit/`

**Framework**: Jest

**Example**:

```javascript
// tests/unit/services/userService.test.js
const userService = require('../../../src/services/userService');
const User = require('../../../src/models/User');

// Mock the User model
jest.mock('../../../src/models/User');

describe('UserService', () => {
  describe('findById', () => {
    it('should return user when found', async () => {
      // Arrange
      const mockUser = {
        id: '123',
        email: 'test@example.com',
        username: 'testuser'
      };
      User.findByPk.mockResolvedValue(mockUser);

      // Act
      const result = await userService.findById('123');

      // Assert
      expect(result).toEqual(mockUser);
      expect(User.findByPk).toHaveBeenCalledWith('123');
    });

    it('should throw error when user not found', async () => {
      // Arrange
      User.findByPk.mockResolvedValue(null);

      // Act & Assert
      await expect(userService.findById('999'))
        .rejects
        .toThrow('User not found');
    });
  });

  describe('create', () => {
    it('should hash password before creating user', async () => {
      // Arrange
      const userData = {
        email: 'new@example.com',
        username: 'newuser',
        password: 'plaintext'
      };
      User.create.mockResolvedValue({ ...userData, id: '456' });

      // Act
      const result = await userService.create(userData);

      // Assert
      expect(User.create).toHaveBeenCalled();
      const createdData = User.create.mock.calls[0][0];
      expect(createdData.password).not.toBe('plaintext');
    });
  });
});
```

**Running Unit Tests**:

```bash
# Run all unit tests
npm run test:unit

# Run with coverage
npm run test:unit -- --coverage

# Run specific test file
npm run test:unit -- userService.test.js

# Watch mode for development
npm run test:unit -- --watch
```

### Integration Tests

Test how different parts of the application work together.

**Location**: `tests/integration/`

**Example**:

```javascript
// tests/integration/api/users.test.js
const request = require('supertest');
const app = require('../../../src/config/app');
const { setupTestDatabase, teardownTestDatabase } = require('../../helpers/db');

describe('User API', () => {
  beforeAll(async () => {
    await setupTestDatabase();
  });

  afterAll(async () => {
    await teardownTestDatabase();
  });

  describe('POST /api/users', () => {
    it('should create a new user', async () => {
      // Arrange
      const newUser = {
        email: 'test@example.com',
        username: 'testuser',
        password: 'SecurePass123!'
      };

      // Act
      const response = await request(app)
        .post('/api/users')
        .send(newUser)
        .expect(201);

      // Assert
      expect(response.body).toHaveProperty('id');
      expect(response.body.email).toBe(newUser.email);
      expect(response.body).not.toHaveProperty('password');
    });

    it('should return 400 for invalid email', async () => {
      // Arrange
      const invalidUser = {
        email: 'not-an-email',
        username: 'testuser',
        password: 'SecurePass123!'
      };

      // Act
      const response = await request(app)
        .post('/api/users')
        .send(invalidUser)
        .expect(400);

      // Assert
      expect(response.body).toHaveProperty('error');
    });
  });

  describe('GET /api/users/:id', () => {
    it('should return user by id', async () => {
      // Arrange
      const user = await createTestUser();

      // Act
      const response = await request(app)
        .get(`/api/users/${user.id}`)
        .set('Authorization', `Bearer ${user.token}`)
        .expect(200);

      // Assert
      expect(response.body.id).toBe(user.id);
      expect(response.body.email).toBe(user.email);
    });

    it('should return 404 for non-existent user', async () => {
      const response = await request(app)
        .get('/api/users/non-existent-id')
        .set('Authorization', `Bearer ${validToken}`)
        .expect(404);
    });
  });
});
```

**Running Integration Tests**:

```bash
# Run all integration tests
npm run test:integration

# Run with specific environment
NODE_ENV=test npm run test:integration
```

### End-to-End (E2E) Tests

Test complete user workflows through the application.

**Location**: `tests/e2e/`

**Framework**: Playwright or Cypress

**Example with Playwright**:

```javascript
// tests/e2e/user-registration.spec.js
const { test, expect } = require('@playwright/test');

test.describe('User Registration Flow', () => {
  test('should allow new user to register and login', async ({ page }) => {
    // Navigate to registration page
    await page.goto('http://localhost:3000/register');

    // Fill registration form
    await page.fill('input[name="email"]', 'newuser@example.com');
    await page.fill('input[name="username"]', 'newuser');
    await page.fill('input[name="password"]', 'SecurePass123!');
    await page.fill('input[name="confirmPassword"]', 'SecurePass123!');

    // Submit form
    await page.click('button[type="submit"]');

    // Should redirect to dashboard
    await expect(page).toHaveURL('http://localhost:3000/dashboard');

    // Should see welcome message
    await expect(page.locator('h1')).toContainText('Welcome, newuser');
  });

  test('should show validation errors for invalid input', async ({ page }) => {
    await page.goto('http://localhost:3000/register');

    // Submit empty form
    await page.click('button[type="submit"]');

    // Should show validation errors
    await expect(page.locator('.error-message')).toContainText('Email is required');
  });
});
```

**Running E2E Tests**:

```bash
# Run all e2e tests
npm run test:e2e

# Run in headed mode (see browser)
npm run test:e2e -- --headed

# Run specific test file
npm run test:e2e -- user-registration.spec.js
```

### Test Coverage

Maintain high test coverage:

```bash
# Generate coverage report
npm run test:coverage

# View HTML coverage report
open coverage/index.html
```

**Coverage Goals**:
- Unit tests: > 80%
- Integration tests: > 70%
- Overall: > 75%

### Test Helpers and Utilities

```javascript
// tests/helpers/db.js
const { sequelize } = require('../../src/config/database');

async function setupTestDatabase() {
  await sequelize.sync({ force: true });
}

async function teardownTestDatabase() {
  await sequelize.close();
}

async function createTestUser(overrides = {}) {
  const User = require('../../src/models/User');
  return await User.create({
    email: 'test@example.com',
    username: 'testuser',
    password: 'hashedpassword',
    ...overrides
  });
}

module.exports = {
  setupTestDatabase,
  teardownTestDatabase,
  createTestUser
};
```

### Continuous Integration

Tests run automatically on every push via GitHub Actions:

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run test:coverage
      - uses: codecov/codecov-action@v2
```

---

## Debugging Tips

### Development Tools

#### VS Code Debugger

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Server",
      "program": "${workspaceFolder}/src/index.js",
      "restart": true,
      "console": "integratedTerminal",
      "env": {
        "NODE_ENV": "development"
      }
    },
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Tests",
      "program": "${workspaceFolder}/node_modules/.bin/jest",
      "args": ["--runInBand"],
      "console": "integratedTerminal"
    }
  ]
}
```

#### Node.js Inspector

```bash
# Start with inspector
node --inspect src/index.js

# Start with inspector and break on first line
node --inspect-brk src/index.js

# Then open chrome://inspect in Chrome
```

### Logging Best Practices

Use structured logging with appropriate levels:

```javascript
// src/utils/logger.js
const winston = require('winston');

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' })
  ]
});

if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple()
  }));
}

module.exports = logger;
```

**Usage**:

```javascript
const logger = require('./utils/logger');

// Different log levels
logger.error('Critical error occurred', { error, userId });
logger.warn('Deprecated API called', { endpoint });
logger.info('User logged in', { userId, ip });
logger.debug('Processing request', { requestId, data });
```

### Common Debugging Scenarios

#### Database Connection Issues

```javascript
// Add connection event handlers
sequelize.authenticate()
  .then(() => logger.info('Database connected'))
  .catch(err => {
    logger.error('Database connection failed:', err);
    process.exit(1);
  });

// Enable query logging
const sequelize = new Sequelize(database, username, password, {
  logging: (msg) => logger.debug(msg)
});
```

#### API Request Debugging

```javascript
// Log all incoming requests
app.use((req, res, next) => {
  logger.debug('Incoming request', {
    method: req.method,
    url: req.url,
    body: req.body,
    headers: req.headers
  });
  next();
});

// Log all responses
app.use((req, res, next) => {
  const originalSend = res.send;
  res.send = function(data) {
    logger.debug('Outgoing response', {
      statusCode: res.statusCode,
      body: data
    });
    originalSend.call(this, data);
  };
  next();
});
```

#### Memory Leaks

```bash
# Run with memory profiling
node --inspect --expose-gc src/index.js

# Take heap snapshot
kill -USR2 <process_id>

# Use clinic.js for performance profiling
npx clinic doctor -- node src/index.js
```

#### Performance Profiling

```javascript
// Measure execution time
console.time('operation');
await expensiveOperation();
console.timeEnd('operation');

// Use performance hooks
const { performance } = require('perf_hooks');

const start = performance.now();
await operation();
const end = performance.now();
logger.info(`Operation took ${end - start}ms`);
```

### Debug Environment Variables

```env
# .env.development
DEBUG=app:*
LOG_LEVEL=debug
NODE_ENV=development
SEQUELIZE_LOGGING=true
```

### Tools and Commands

```bash
# Monitor application logs in real-time
tail -f logs/combined.log

# Search logs for errors
grep "error" logs/combined.log

# Monitor process resources
top -p $(pgrep -f "node")

# Check for memory leaks
node --trace-warnings --trace-deprecation src/index.js

# Enable source maps for better stack traces
node --enable-source-maps src/index.js
```

---

## Deployment Process

### Pre-Deployment Checklist

- [ ] All tests passing (`npm test`)
- [ ] Code reviewed and approved
- [ ] Version bumped in `package.json`
- [ ] `CHANGELOG.md` updated
- [ ] Environment variables configured
- [ ] Database migrations ready
- [ ] Security audit passed (`npm audit`)
- [ ] Performance tested
- [ ] Rollback plan prepared

### Environment Configuration

#### Staging Environment

```env
NODE_ENV=staging
PORT=3000
DB_HOST=staging-db.example.com
DB_SSL=true
LOG_LEVEL=info
```

#### Production Environment

```env
NODE_ENV=production
PORT=3000
DB_HOST=prod-db.example.com
DB_SSL=true
LOG_LEVEL=warn
RATE_LIMIT_ENABLED=true
```

### Deployment Steps

#### Manual Deployment

```bash
# 1. Pull latest changes
git pull origin master

# 2. Install dependencies
npm ci --production

# 3. Run database migrations
npm run db:migrate

# 4. Build application (if needed)
npm run build

# 5. Restart application
pm2 restart app

# 6. Verify deployment
curl https://api.example.com/health
```

#### Using PM2

```bash
# Install PM2 globally
npm install -g pm2

# Start application
pm2 start src/index.js --name app

# Save process list
pm2 save

# Setup startup script
pm2 startup

# Monitor
pm2 monit

# View logs
pm2 logs app

# Restart
pm2 restart app

# Stop
pm2 stop app
```

**PM2 Ecosystem File** (`ecosystem.config.js`):

```javascript
module.exports = {
  apps: [{
    name: 'app',
    script: './src/index.js',
    instances: 'max',
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    },
    error_file: './logs/pm2-error.log',
    out_file: './logs/pm2-out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    max_memory_restart: '1G'
  }]
};
```

Deploy with ecosystem:

```bash
pm2 start ecosystem.config.js --env production
```

#### Docker Deployment

**Build and push image**:

```bash
# Build image
docker build -t your-app:latest .

# Tag for registry
docker tag your-app:latest registry.example.com/your-app:latest

# Push to registry
docker push registry.example.com/your-app:latest
```

**Deploy on server**:

```bash
# Pull latest image
docker pull registry.example.com/your-app:latest

# Stop and remove old container
docker stop app
docker rm app

# Run new container
docker run -d \
  --name app \
  --env-file .env.production \
  -p 3000:3000 \
  --restart unless-stopped \
  registry.example.com/your-app:latest

# Check logs
docker logs -f app
```

#### CI/CD with GitHub Actions

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [master]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build Docker image
        run: docker build -t ${{ secrets.REGISTRY }}/app:${{ github.sha }} .

      - name: Push to registry
        run: |
          echo ${{ secrets.REGISTRY_PASSWORD }} | docker login -u ${{ secrets.REGISTRY_USER }} --password-stdin
          docker push ${{ secrets.REGISTRY }}/app:${{ github.sha }}

      - name: Deploy to server
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.DEPLOY_KEY }}
          script: |
            docker pull ${{ secrets.REGISTRY }}/app:${{ github.sha }}
            docker stop app || true
            docker rm app || true
            docker run -d --name app --env-file .env -p 3000:3000 ${{ secrets.REGISTRY }}/app:${{ github.sha }}
```

### Database Migrations

```bash
# Create new migration
npx sequelize-cli migration:generate --name add-user-roles

# Run migrations
npm run db:migrate

# Rollback last migration
npm run db:migrate:undo

# Check migration status
npx sequelize-cli db:migrate:status
```

### Health Checks

Implement health check endpoint:

```javascript
// src/api/routes/health.js
router.get('/health', async (req, res) => {
  try {
    // Check database connection
    await sequelize.authenticate();

    // Check Redis connection
    await redisClient.ping();

    res.json({
      status: 'ok',
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
      version: process.env.APP_VERSION
    });
  } catch (error) {
    res.status(503).json({
      status: 'error',
      error: error.message
    });
  }
});
```

### Monitoring

```bash
# Monitor server metrics
pm2 monit

# View application logs
pm2 logs

# Monitor with external tools
# - New Relic
# - Datadog
# - Prometheus + Grafana
```

### Rollback Procedure

```bash
# 1. Identify previous stable version
git log --oneline

# 2. Checkout previous version
git checkout <previous-commit-hash>

# 3. Deploy previous version
npm ci --production
pm2 restart app

# 4. Rollback database if needed
npm run db:migrate:undo

# 5. Verify rollback
curl https://api.example.com/health
```

---

## Troubleshooting Common Issues

### Installation Issues

#### Problem: `npm install` fails

**Symptoms**:
```
npm ERR! code EACCES
npm ERR! syscall access
```

**Solutions**:

```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install

# If permission issues on Linux/Mac
sudo chown -R $(whoami) ~/.npm
```

#### Problem: Node version mismatch

**Symptoms**:
```
error Unsupported engine
```

**Solutions**:

```bash
# Check required version in package.json
cat package.json | grep engines

# Install correct Node version with nvm
nvm install 18
nvm use 18

# Verify version
node --version
```

### Database Issues

#### Problem: Cannot connect to database

**Symptoms**:
```
Error: connect ECONNREFUSED 127.0.0.1:5432
```

**Solutions**:

```bash
# Check if database is running
docker ps | grep postgres
# or
sudo systemctl status postgresql

# Start database
docker-compose up -d postgres
# or
sudo systemctl start postgresql

# Verify connection
psql -h localhost -U your_user -d your_database

# Check .env file has correct credentials
cat .env | grep DB_
```

#### Problem: Migration fails

**Symptoms**:
```
Error: Validation error: <field> cannot be null
```

**Solutions**:

```bash
# Check migration file for errors
cat src/db/migrations/<migration-file>

# Rollback and try again
npm run db:migrate:undo
npm run db:migrate

# If all else fails, reset database (DEVELOPMENT ONLY!)
npm run db:reset
```

### Runtime Issues

#### Problem: Port already in use

**Symptoms**:
```
Error: listen EADDRINUSE: address already in use :::3000
```

**Solutions**:

```bash
# Find process using port
lsof -i :3000
# or
netstat -tulpn | grep 3000

# Kill the process
kill -9 <PID>

# Or use different port
PORT=3001 npm run dev
```

#### Problem: Out of memory

**Symptoms**:
```
FATAL ERROR: Ineffective mark-compacts near heap limit
```

**Solutions**:

```bash
# Increase Node memory limit
node --max-old-space-size=4096 src/index.js

# Or in package.json
"scripts": {
  "start": "node --max-old-space-size=4096 src/index.js"
}

# Check for memory leaks
node --inspect src/index.js
# Open chrome://inspect
```

#### Problem: Module not found

**Symptoms**:
```
Error: Cannot find module './some-module'
```

**Solutions**:

```bash
# Verify file exists
ls -la src/path/to/module

# Check import path
# Relative paths should start with ./ or ../
# Example: require('./utils/logger') not require('utils/logger')

# Reinstall dependencies
rm -rf node_modules
npm install
```

### API Issues

#### Problem: 404 Not Found

**Check**:

```bash
# Verify route is registered
grep -r "router.get" src/api/routes/

# Check middleware order
# Ensure routes are registered before error handler

# Test with curl
curl -v http://localhost:3000/api/endpoint
```

#### Problem: CORS errors

**Symptoms**:
```
Access to fetch has been blocked by CORS policy
```

**Solutions**:

```javascript
// Install cors middleware
npm install cors

// Add to app
const cors = require('cors');
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS.split(','),
  credentials: true
}));
```

#### Problem: Request timeout

**Check**:

```bash
# Increase timeout in client
# axios.defaults.timeout = 30000;

# Check for long-running queries
# Enable query logging

# Add request timeout middleware
const timeout = require('connect-timeout');
app.use(timeout('30s'));
```

### Authentication Issues

#### Problem: JWT token invalid

**Solutions**:

```javascript
// Verify token secret matches
console.log('JWT_SECRET:', process.env.JWT_SECRET);

// Check token expiration
const decoded = jwt.decode(token);
console.log('Token expires:', new Date(decoded.exp * 1000));

// Ensure consistent signing algorithm
jwt.sign(payload, secret, { algorithm: 'HS256' });
```

### Testing Issues

#### Problem: Tests failing intermittently

**Solutions**:

```javascript
// Increase timeout for async tests
jest.setTimeout(10000);

// Ensure proper cleanup
afterEach(async () => {
  await cleanupDatabase();
});

// Use specific test isolation
describe.only('specific test', () => {
  // Only run this test
});
```

#### Problem: Mock not working

**Solutions**:

```javascript
// Clear mocks between tests
beforeEach(() => {
  jest.clearAllMocks();
});

// Verify mock was called
expect(mockFunction).toHaveBeenCalled();
expect(mockFunction).toHaveBeenCalledWith(expectedArg);

// Reset all mocks
jest.resetAllMocks();
```

### Docker Issues

#### Problem: Container exits immediately

**Solutions**:

```bash
# Check logs
docker logs <container-name>

# Run interactively to debug
docker run -it <image-name> /bin/sh

# Check if command is correct in Dockerfile
cat Dockerfile | grep CMD
```

#### Problem: Changes not reflected

**Solutions**:

```bash
# Rebuild without cache
docker build --no-cache -t app .

# Remove old images
docker system prune -a

# Verify correct image is running
docker images | grep app
```

### Getting Help

If you encounter issues not covered here:

1. **Check logs**: `tail -f logs/combined.log`
2. **Search existing issues**: GitHub Issues
3. **Ask the team**: Slack #dev-help channel
4. **Create detailed bug report**:
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment details
   - Error logs
   - Screenshots if applicable

### Useful Commands Reference

```bash
# View all running processes
ps aux | grep node

# Check disk space
df -h

# Check memory usage
free -m

# View recent logs
tail -n 100 logs/error.log

# Find large files
find . -type f -size +100M

# Count lines of code
find src -name "*.js" | xargs wc -l

# List all npm scripts
npm run

# Check for outdated packages
npm outdated

# Update packages
npm update

# Audit for vulnerabilities
npm audit
npm audit fix
```

---

## Additional Resources

### Documentation

- [Node.js Documentation](https://nodejs.org/docs/)
- [Express.js Guide](https://expressjs.com/en/guide/routing.html)
- [Sequelize Documentation](https://sequelize.org/docs/v6/)
- [Jest Documentation](https://jestjs.io/docs/getting-started)

### Team Contacts

- **Tech Lead**: tech-lead@example.com
- **DevOps**: devops@example.com
- **Slack**: #engineering

### Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on:
- Code review process
- Pull request template
- Release process
- Code of conduct

---

**Last Updated**: 2026-02-13
**Maintained By**: Engineering Team

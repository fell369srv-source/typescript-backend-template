# TypeScript Backend Template

<div align="center">
  <img src="https://img.shields.io/badge/TypeScript-5.0+-blue?style=for-the-badge" alt="TypeScript">
  <img src="https://img.shields.io/badge/Express-5.0+-green?style=for-the-badge" alt="Express">
  <img src="https://img.shields.io/badge/Prisma-5.0+-orange?style=for-the-badge" alt="Prisma">
  <br>
  <a href="#features">Features</a> •
  <a href="#stack">Stack</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#testing">Testing</a>
</div>

---

## 🎯 What is this?

**Production-grade TypeScript backend** template with Express 5, Prisma ORM, and comprehensive testing setup.

## ✨ Features

- ✅ **Express 5** with TypeScript
- ✅ **Prisma ORM** with PostgreSQL
- ✅ **Comprehensive testing** (Vitest, Supertest)
- ✅ **CI/CD ready** with GitHub Actions
- ✅ **Docker support** for easy deployment
- ✅ **Strict TypeScript** configuration

## 🛠️ Tech Stack

| Layer | Technology | Version |
|-------|------------|---------|
| Runtime | Node.js | 18+ |
| Language | TypeScript | 5.0+ |
| Framework | Express | 5.0+ |
| ORM | Prisma | 5.0+ |
| Database | PostgreSQL | 15+ |
| Testing | Vitest | 1.0+ |
| HTTP Testing | Supertest | 6.0+ |

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/fell369srv-source/typescript-backend-template
cd typescript-backend-template

# Install dependencies
npm install

# Setup database
npx prisma generate
npx prisma migrate dev

# Run development server
npm run dev

# Run tests
npm test
```

## 📁 Project Structure

```
typescript-backend-template/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── src/
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── middleware/
│   └── index.ts
├── tests/
│   ├── unit/
│   └── integration/
├── .github/
│   └── workflows/
├── Dockerfile
├── docker-compose.yml
├── package.json
└── tsconfig.json
```

## 🧪 Testing

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Run specific test file
npm test tests/unit/user.test.ts
```

### Test Coverage Requirements

| File Type | Minimum Coverage |
|-----------|------------------|
| Functions | 90% |
| Branches | 85% |
| Lines | 90% |
| Statements | 90% |

## 🐳 Docker

```bash
# Build image
docker build -t typescript-backend .

# Run container
docker run -p 3000:3000 typescript-backend

# Or use docker-compose
docker-compose up -d
```

## 📊 Example API Response

```json
{
  "success": true,
  "data": {
    "users": [
      {
        "id": "uuid",
        "name": "John Doe",
        "email": "john@example.com",
        "createdAt": "2024-01-01T00:00:00Z"
      }
    ]
  },
  "meta": {
    "total": 1,
    "page": 1,
    "limit": 10
  }
}
```

---

<div align="center">
  <strong>Built by Felipe Bianchi</strong> •
  <a href="https://github.com/fell369srv-source">GitHub</a> •
  <a href="mailto:felipecesarbianchi@gmail.com">Email</a>
</div>

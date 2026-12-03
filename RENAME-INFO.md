# Timeout Test Data App - Renamed from Veracode Probot App

## Overview
This is a **copy and renamed version** of `veracode-github-app` configured as `timeouttestdata`.

## Purpose
- Internal test application for timeout scenarios
- Ready to push to your own GitHub repository
- Fully independent from the original `veracode-github-app`

## Changes Made

### Files Updated
1. **package.json**
   - `name`: Changed from `"veracode-probot-app"` → `"timeouttestdata"`
   - `description`: Updated to `"Timeout Test Data - Veracode Github app in probot framework"`

2. **app.yml**
   - `name`: Changed from `"Veracode Probot App"` → `"Timeout Test Data App"`

3. **README.md**
   - Updated title and all references from `veracode-probot-app` → `timeouttestdata`

## Setup Instructions

### 1. Install Dependencies
```bash
cd /Users/pavithraravilla/Documents/SASTPATCHAGENTBENCHMARK/autofix-benchmark/test_cases/timeouttestdata
npm install
```

### 2. Create GitHub App
You have two options:

**Option A: Create New GitHub App Manifest**
```bash
npm run setup
```
Then follow the GitHub flow to create a new GitHub App.

**Option B: Use Docker**
```bash
docker build -t timeouttestdata .
docker run -dp 127.0.0.1:3000:3000 timeouttestdata
```

### 3. Push to Your Repository
```bash
# Initialize git (if needed)
git init

# Add remote
git remote add origin https://github.com/YOUR_USERNAME/timeouttestdata.git

# Push
git add .
git commit -m "Initial commit: Timeout Test Data app"
git push -u origin main
```

### 4. Configure Environment Variables
Create `.env` file with:
```
APP_ID=your-app-id
PRIVATE_KEY=your-private-key
WEBHOOK_SECRET=your-webhook-secret
GITHUB_CLIENT_ID=your-client-id
GITHUB_CLIENT_SECRET=your-client-secret
```

## Directory Structure
```
timeouttestdata/
├── src/                          # Source code
├── test/                         # Test files
├── app.yml                       # GitHub App manifest (renamed)
├── package.json                  # NPM config (renamed)
├── README.md                     # Documentation (renamed)
├── Dockerfile                    # Docker setup
├── docker-compose.yml            # Compose for external services
├── .gitlab-ci.yml               # CI/CD pipeline
└── RENAME-INFO.md               # This file
```

## External Services (via docker-compose.yml)
When you run the full docker-compose stack, it includes:
- **PostgreSQL** (5432): GitHub integration data
- **MongoDB** (27017): Application data
- **LocalStack** (4566): AWS S3 and SQS emulation
- **Kafka** (9092): Event streaming

## Running Locally with All Services
```bash
# Start all services
docker-compose up -d

# Start the app
npm start

# Access at http://localhost:3000
```

## Notes
- This is an **independent copy** - changes don't affect `veracode-github-app`
- All app-specific references have been updated to `timeouttestdata`
- Ready for your internal testing and timeout scenario validation
- Can be pushed to GitHub with no conflicts

## Next Steps
1. ✅ App copied and renamed
2. ⬜ Create GitHub App on GitHub portal
3. ⬜ Configure environment variables
4. ⬜ Push to your GitHub repository
5. ⬜ Test locally with Docker

---
Created: 2026-12-01

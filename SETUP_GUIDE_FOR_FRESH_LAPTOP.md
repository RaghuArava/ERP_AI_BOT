# Real Estate AI Chatbot - Complete Setup Guide for Fresh Laptop

**For absolute beginners starting from scratch with no packages installed**

---

## 📋 Table of Contents
1. [Prerequisites Installation](#prerequisites-installation)
2. [Clone Repository](#clone-repository)
3. [Database Setup (PostgreSQL + Docker)](#database-setup)
4. [Backend Setup (Python/FastAPI)](#backend-setup)
5. [Frontend Setup (Node.js/Next.js)](#frontend-setup)
6. [Configuration](#configuration)
7. [Running the Complete System](#running-the-complete-system)
8. [Testing](#testing)
9. [Troubleshooting](#troubleshooting)

---

## Prerequisites Installation

### Step 1: Install Git
**What it is:** Version control system to clone the repository

1. Go to: https://git-scm.com/download/win
2. Download the latest version for Windows
3. Run the installer and click **Next** through all screens
4. Use default settings (important: select "Use Git Bash from Windows Command Prompt")
5. Click **Install**

**Verify installation:**
```powershell
git --version
```

---

### Step 2: Install Python 3.11
**What it is:** Programming language needed for the backend API

1. Go to: https://www.python.org/downloads/
2. Download Python 3.11.x (NOT 3.14, NOT 3.12 - must be 3.11 due to psycopg compatibility)
3. Run the installer
4. **IMPORTANT:** Check the box "Add Python 3.11 to PATH"
5. Click **Install Now**

**Verify installation:**
```powershell
python --version
```
Should show: `Python 3.11.x`

---

### Step 3: Install Node.js (for Frontend)
**What it is:** JavaScript runtime needed to run the Next.js frontend

1. Go to: https://nodejs.org/ 
2. Download **LTS version** (Long Term Support)
3. Run the installer
4. Click **Next** through all screens, accept defaults
5. Click **Finish**

**Verify installation:**
```powershell
node --version
npm --version
```

---

### Step 4: Install Docker Desktop
**What it is:** Container platform for running PostgreSQL database

1. Go to: https://www.docker.com/products/docker-desktop
2. Click **Download for Windows**
3. Run the installer (Docker Desktop Installer.exe)
4. Check "Install required Windows components for WSL 2"
5. Click **Ok** and let it restart your computer
6. After restart, Docker Desktop will start automatically
7. Wait for Docker to finish initialization (look for whale icon in system tray)

**Verify installation:**
```powershell
docker --version
```

---

### Step 5: Install Visual Studio Code (Optional but Recommended)
**What it is:** Code editor to view/edit code

1. Go to: https://code.visualstudio.com/
2. Download for Windows
3. Run installer and click through defaults
4. Click **Finish**

---

## Clone Repository

1. Open **PowerShell** (search "PowerShell" in Windows)
2. Create a folder for the project:
```powershell
mkdir C:\projects
cd C:\projects
```

3. Clone the repository:
```powershell
git clone <REPOSITORY_URL>
cd usss
```

You should now see this folder structure:
```
usss/
├── app/
│   ├── backend/
│   ├── frontend/
│   └── data/
├── README.md
└── ARCHITECTURE.md
```

---

## Database Setup

### Step 1: Create Docker Network (Optional but Recommended)
```powershell
docker network create real-estate-network
```

### Step 2: Start PostgreSQL Container
This creates a database container on **port 5433** (not 5432, because Windows PostgreSQL might use it):

```powershell
docker run -d `
  --name realestate_db `
  --network real-estate-network `
  -e POSTGRES_USER=postgres `
  -e POSTGRES_PASSWORD=postgres `
  -e POSTGRES_DB=real_estate `
  -p 5433:5432 `
  -v realestate_pgdata:/var/lib/postgresql/data `
  pgvector/pgvector:pg16
```

**What this does:**
- `-d` = Run in background
- `--name realestate_db` = Container name
- `-e POSTGRES_USER=postgres` = Database username
- `-e POSTGRES_PASSWORD=postgres` = Database password
- `-p 5433:5432` = Port mapping (Windows:Docker)
- `pgvector/pgvector:pg16` = PostgreSQL 16 with vector support for AI embeddings

**Wait 5 seconds for the container to start:**
```powershell
Start-Sleep 5
```

### Step 3: Copy SQL Files to Container
```powershell
# Create /sql directory in container
docker exec realestate_db mkdir -p /sql

# Copy schema file
docker cp "C:\projects\usss\app\data\init\01_schema.sql" realestate_db:/sql/01_schema.sql

# Copy data file
docker cp "C:\projects\usss\app\data\init\02_load.sql" realestate_db:/sql/02_load.sql
```

### Step 4: Copy CSV Data Files to Container
```powershell
# Create /csv directory
docker exec realestate_db mkdir -p /csv

# Copy all CSV files
Get-ChildItem "C:\projects\usss\app\data\csv" | ForEach-Object { 
    docker cp $_.FullName "realestate_db:/csv/$($_.Name)" 
}
```

### Step 5: Load Schema and Data
```powershell
# Load database schema (creates tables)
docker exec realestate_db psql -U postgres -d real_estate -f /sql/01_schema.sql

# Load sample data (populates tables with 500 properties, 2000 tenants, etc.)
docker exec realestate_db psql -U postgres -d real_estate -f /sql/02_load.sql
```

### Step 6: Verify Database
```powershell
docker exec realestate_db psql -U postgres -d real_estate -c "SELECT count(*) as property_count FROM properties;"
```

**Expected output:**
```
 property_count 
----------------
            500
(1 row)
```

---

## Backend Setup

### Step 1: Navigate to Backend Directory
```powershell
cd "C:\projects\usss\app\backend"
```

### Step 2: Create Python Virtual Environment
**What it is:** Isolated Python environment for this project only

```powershell
py -3.11 -m venv .venv
```

### Step 3: Activate Virtual Environment
```powershell
.\.venv\Scripts\Activate.ps1
```

**You should see `(.venv)` prefix in your terminal now**

### Step 4: Install Python Dependencies
```powershell
pip install --upgrade pip
pip install -r requirements.txt
```

This installs:
- FastAPI (web framework)
- SQLAlchemy (database ORM)
- psycopg (PostgreSQL driver)
- langchain (LLM framework)
- fastembed (embedding model)
- And many others...

**This takes 2-3 minutes. Be patient!**

---

## Frontend Setup

### Step 1: Navigate to Frontend Directory
```powershell
cd "C:\projects\usss\app\frontend"
```

### Step 2: Install Node Dependencies
```powershell
npm install
```

**This takes 1-2 minutes and downloads ~500MB of packages**

---

## Configuration

### Step 1: Get NVIDIA NIM API Key
This is the AI LLM that powers the chatbot.

1. Go to: https://build.nvidia.com/
2. Sign up or login
3. Look for "meta/llama-3.3-70b-instruct" model
4. Get your API key (it's a long string starting with `nvapi-`)

### Step 2: Create .env File
Navigate to the backend directory and create `.env` file with your settings:

```powershell
cd "C:\projects\usss\app"
```

Create file `.env` with this content:
```env
# LLM Configuration (AI Model)
LLM_BASE_URL=https://integrate.api.nvidia.com/v1
LLM_API_KEY=nvapi-YOUR_API_KEY_HERE
LLM_CHAT_MODEL=meta/llama-3.3-70b-instruct

# Embedding Model
EMBED_MODEL=BAAI/bge-small-en-v1.5

# Database Configuration
DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5433/real_estate
DATABASE_URL_READONLY=postgresql+psycopg://chatbot_ro:readonly@localhost:5433/real_estate
```

**Replace `YOUR_API_KEY_HERE` with your actual NVIDIA NIM API key**

---

## Running the Complete System

### Terminal 1: Start Backend (FastAPI)
```powershell
cd "C:\projects\usss\app\backend"
.\.venv\Scripts\Activate.ps1
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

**Expected output:**
```
INFO:     Started server process [PID]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

### Terminal 2: Start Frontend (Next.js)
```powershell
cd "C:\projects\usss\app\frontend"
npm run dev
```

**Expected output:**
```
✓ Ready in 1543ms
- Local: http://localhost:3001
```

### Terminal 3: Monitor Docker (Optional)
```powershell
docker logs -f realestate_db
```

---

## Testing

### Step 1: Open the Chatbot
1. Open your browser
2. Go to: **http://localhost:3001**
3. You should see the **Real Estate Assistant** UI

### Step 2: Test with Sample Questions

Try these questions:

**Query 1: Data Query**
```
"Which tenants have overdue payments?"
```
Expected: Backend queries database, returns list of tenants with overdue payments

**Query 2: Property Recommendation**
```
"Recommend 2 bedroom properties in Austin under 2000"
```
Expected: AI recommends matching properties

**Query 3: Policy Lookup**
```
"What is the late payment policy?"
```
Expected: AI reads knowledge base and returns policy

**Query 4: Analytics**
```
"Show leases expiring in the next 60 days"
```
Expected: Database query returns expiring leases

---

## File Structure Reference

After setup, your folder should look like:
```
C:\projects\usss\
├── app/
│   ├── backend/
│   │   ├── .venv/                    (Created by you)
│   │   ├── app/
│   │   │   ├── agents/               (LLM orchestration)
│   │   │   ├── api/                  (API endpoints)
│   │   │   ├── core/                 (Config, DB)
│   │   │   └── services/             (RAG, embeddings)
│   │   ├── main.py                   (FastAPI entry point)
│   │   ├── requirements.txt
│   │   └── eval.py
│   ├── frontend/
│   │   ├── node_modules/             (Created by npm install)
│   │   ├── app/                      (Next.js pages)
│   │   ├── components/               (React components)
│   │   ├── lib/                      (Utilities)
│   │   ├── package.json
│   │   └── next.config.mjs
│   ├── data/
│   │   ├── init/
│   │   │   ├── 01_schema.sql
│   │   │   └── 02_load.sql
│   │   └── csv/
│   │       ├── properties.csv
│   │       ├── tenants.csv
│   │       ├── payments.csv
│   │       └── ... (other CSV files)
│   └── docker-compose.yml
├── README.md
└── ARCHITECTURE.md
```

---

## System Architecture

```
┌─────────────────────────────────────┐
│    Your Browser (Localhost:3001)    │
│      ↓                              │
│  ┌──────────────────────────────┐   │
│  │   Next.js Frontend           │   │
│  │ (React + TypeScript)         │   │
│  └──────────────────┬───────────┘   │
└─────────────────────┼────────────────┘
                      ↓
         ┌────────────────────────┐
         │  FastAPI Backend       │
         │  (Python + LLM)        │
         │  Port: 8000            │
         ├────────────────────────┤
         │ • Process queries      │
         │ • Call LLM (NVIDIA NIM)│
         │ • Generate SQL         │
         │ • RAG (search KB)      │
         └────────┬───────────────┘
                  ↓
    ┌─────────────────────────────┐
    │  PostgreSQL Database        │
    │  (Docker Container)         │
    │  Port: 5433 → 5432          │
    ├─────────────────────────────┤
    │ • 9 Tables (properties,     │
    │   tenants, payments, etc.)  │
    │ • 500+ properties           │
    │ • pgvector (AI embeddings)  │
    └─────────────────────────────┘
```

---

## Troubleshooting

### Problem: "Port 5432 already in use"
**Solution:** Use port 5433 instead (already configured in .env)

### Problem: "No module named uvicorn"
**Solution:** Make sure virtual environment is activated (see `.venv` prefix)
```powershell
.\.venv\Scripts\Activate.ps1
```

### Problem: "psycopg-binary==3.2.3 requires Python >=3.8.0,<3.12"
**Solution:** Make sure you're using Python 3.11, not 3.14
```powershell
python --version  # Should show Python 3.11.x
```

### Problem: "cannot send request to localhost:8000"
**Solution:** Backend is not running. Start it in a separate terminal:
```powershell
cd C:\projects\usss\app\backend
.\.venv\Scripts\Activate.ps1
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

### Problem: "NVIDIA NIM API error"
**Solution:** Check your API key in `.env` file - it should start with `nvapi-`

### Problem: "Database connection failed"
**Solution:** Check if Docker container is running:
```powershell
docker ps
# Look for "realestate_db" in the list
```

If not running:
```powershell
docker start realestate_db
```

### Problem: "Cannot find module 'next'"
**Solution:** Run npm install in frontend directory:
```powershell
cd C:\projects\usss\app\frontend
npm install
```

---

## Stopping Everything

### Stop Backend:
Press **Ctrl+C** in the backend terminal

### Stop Frontend:
Press **Ctrl+C** in the frontend terminal

### Stop Database:
```powershell
docker stop realestate_db
```

### Restart Everything:
```powershell
# Terminal 1: Backend
cd C:\projects\usss\app\backend
.\.venv\Scripts\Activate.ps1
python -m uvicorn main:app --host 127.0.0.1 --port 8000

# Terminal 2: Frontend (after backend starts)
cd C:\projects\usss\app\frontend
npm run dev

# Database should auto-start with docker
docker start realestate_db
```

---

## Next Steps

1. ✅ Complete setup
2. ✅ Test chatbot with sample questions
3. 📚 Explore the codebase (see README.md and ARCHITECTURE.md)
4. 🔧 Customize the prompts in `app/backend/app/agents/`
5. 📊 Add your own data to CSV files and reload
6. 🚀 Deploy to production

---

## Quick Reference Commands

```powershell
# Activate Python virtual environment
cd C:\projects\usss\app\backend
.\.venv\Scripts\Activate.ps1

# Start backend
python -m uvicorn main:app --host 127.0.0.1 --port 8000

# Start frontend (different terminal)
cd C:\projects\usss\app\frontend
npm run dev

# Check Docker database
docker exec realestate_db psql -U postgres -d real_estate -c "SELECT count(*) FROM properties;"

# View database logs
docker logs realestate_db

# Stop everything
# Ctrl+C in both terminals, then:
docker stop realestate_db
```

---

## Support

If you get stuck:
1. Check the **Troubleshooting** section above
2. Read the error message carefully - it usually tells you what's wrong
3. Check terminal 2 (frontend) for JavaScript errors
4. Check the backend terminal logs for Python errors

Good luck! 🚀


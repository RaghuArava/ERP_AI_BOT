# Quick Start Guide - Running the Chatbot Locally

**For next time you restart your laptop**

---

## ⚡ Quick Start (5 minutes)

### Terminal 1: Start Database
```powershell
docker start realestate_db
```

**Wait 5 seconds for container to start:**
```powershell
Start-Sleep 5
```

**Verify it's running:**
```powershell
docker ps
# You should see "realestate_db" in the list
```

---

### Terminal 2: Start Backend
```powershell
cd "C:\Users\Raghu Likhitha\usss\app\backend"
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

✅ Backend running!

---

### Terminal 3: Start Frontend
```powershell
cd "C:\Users\Raghu Likhitha\usss\app\frontend"
npm run dev
```

**Expected output:**
```
✓ Ready in 1543ms
- Local: http://localhost:3001
```

✅ Frontend running!

---

### Terminal 4 (Optional): View Logs
```powershell
docker logs -f realestate_db
```

---

## 🌐 Open in Browser

Go to: **http://localhost:3001**

You should see the **Real Estate Assistant** chatbot! 🎉

---

## 💬 Test It

Try asking:
- "Which tenants have overdue payments?"
- "Show me 2 bedroom properties in Austin under 2000"
- "What is the late payment policy?"

---

## ⛔ Stopping Everything

### Stop Backend:
Press **Ctrl+C** in Terminal 2 (backend)

### Stop Frontend:
Press **Ctrl+C** in Terminal 3 (frontend)

### Stop Database:
```powershell
docker stop realestate_db
```

---

## 🔄 Complete Restart from Scratch

If something breaks or database won't connect:

### 1. Stop everything
```powershell
# Terminal 1: Stop backend (Ctrl+C)
# Terminal 2: Stop frontend (Ctrl+C)
# Terminal 3:
docker stop realestate_db
```

### 2. Remove old container (if corrupted)
```powershell
docker rm realestate_db
```

### 3. Create fresh database
```powershell
docker run -d --name realestate_db `
  -e POSTGRES_USER=postgres `
  -e POSTGRES_PASSWORD=postgres `
  -e POSTGRES_DB=real_estate `
  -p 5433:5432 `
  -v realestate_pgdata:/var/lib/postgresql/data `
  pgvector/pgvector:pg16
```

### 4. Wait and load schema
```powershell
Start-Sleep 5
docker exec realestate_db mkdir -p /sql
docker cp "C:\Users\Raghu Likhitha\usss\app\data\init\01_schema.sql" realestate_db:/sql/01_schema.sql
docker cp "C:\Users\Raghu Likhitha\usss\app\data\init\02_load.sql" realestate_db:/sql/02_load.sql
```

### 5. Load data
```powershell
docker exec realestate_db mkdir -p /csv
Get-ChildItem "C:\Users\Raghu Likhitha\usss\app\data\csv" | ForEach-Object { 
    docker cp $_.FullName "realestate_db:/csv/$($_.Name)" 
}
docker exec realestate_db psql -U postgres -d real_estate -f /sql/01_schema.sql
docker exec realestate_db psql -U postgres -d real_estate -f /sql/02_load.sql
```

### 6. Start backend
```powershell
cd "C:\Users\Raghu Likhitha\usss\app\backend"
.\.venv\Scripts\Activate.ps1
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

### 7. Start frontend (new terminal)
```powershell
cd "C:\Users\Raghu Likhitha\usss\app\frontend"
npm run dev
```

---

## 🆘 Troubleshooting

### "docker: command not found"
- Docker Desktop is not running
- **Solution:** Open Docker Desktop from Start menu

### "Port 5433 already in use"
- Database still running from before
- **Solution:** `docker stop realestate_db`

### "Backend can't connect to database"
- Database is not running
- **Solution:** Check `docker ps` and restart with `docker start realestate_db`

### "npm: command not found"
- Node.js not installed
- **Solution:** Reinstall from https://nodejs.org

### "frontend connection failed"
- Backend not running
- **Solution:** Make sure Terminal 2 shows "Application startup complete"

### "NVIDIA API error"
- Check `.env` file has correct API key
- **Solution:** Verify `LLM_API_KEY` is set correctly

---

## 📋 Folder Locations

```
Backend:     C:\Users\Raghu Likhitha\usss\app\backend
Frontend:    C:\Users\Raghu Likhitha\usss\app\frontend
Database:    Docker container (realestate_db)
Config:      C:\Users\Raghu Likhitha\usss\app\.env
```

---

## 🔐 Passwords Reference

**Database:**
- Username: `postgres`
- Password: `postgres`
- Read-only user: `chatbot_ro` / `readonly`
- Port: `5433`
- Database name: `real_estate`

**API Keys (in .env):**
- NVIDIA NIM: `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`

---

## 📊 Verify Everything is Working

```powershell
# Check database
docker exec realestate_db psql -U postgres -d real_estate -c "SELECT count(*) FROM properties;"
# Should show: 500

# Check backend is responding
Invoke-WebRequest http://127.0.0.1:8000/health

# Check frontend is loading
Invoke-WebRequest http://localhost:3001
```

---

## ✅ System Status Checklist

Before using the chatbot, verify:

- [ ] Docker Desktop is running
- [ ] `docker ps` shows `realestate_db` running
- [ ] Backend terminal shows "Application startup complete"
- [ ] Frontend terminal shows "Ready in XXXms"
- [ ] Browser shows chatbot UI at http://localhost:3001
- [ ] Can type in message box
- [ ] Send button works (not disabled)

---

## 🚀 Quick Reference Commands

```powershell
# Start database
docker start realestate_db

# Check database status
docker ps | grep realestate_db

# View database logs
docker logs realestate_db

# Stop database
docker stop realestate_db

# Database shell (if needed)
docker exec -it realestate_db psql -U postgres -d real_estate

# Activate Python venv
cd C:\Users\Raghu Likhitha\usss\app\backend
.\.venv\Scripts\Activate.ps1

# Deactivate Python venv
deactivate

# Check Python version
python --version

# Check Node version
node --version

# Check npm version
npm --version

# Check Docker version
docker --version
```

---

## 📱 Frontend Features

Once running at http://localhost:3001, you can:

- ✅ Type natural language questions
- ✅ Click suggested questions (4 pre-built examples)
- ✅ See AI-generated answers
- ✅ View SQL queries executed
- ✅ See database results
- ✅ Toggle dark/light theme
- ✅ Copy answers

---

## 🎯 Sample Questions to Test

```
"Which tenants have overdue payments?"
→ Queries database, returns tenants with late payments

"Show me properties with 2 bedrooms in Austin under 2000/month"
→ Uses AI to find matching properties

"What is the late payment policy?"
→ Searches knowledge base

"Show leases expiring in the next 60 days"
→ Queries database for expiring leases
```

---

## 📞 Emergency Restart Script

If everything breaks, run this PowerShell script:

```powershell
# Save as: restart_all.ps1
# Run with: .\restart_all.ps1

Write-Host "Stopping all services..."
docker stop realestate_db
Start-Sleep 3

Write-Host "Starting database..."
docker start realestate_db
Start-Sleep 5

Write-Host "Starting backend..."
cd "C:\Users\Raghu Likhitha\usss\app\backend"
.\.venv\Scripts\Activate.ps1
Start-Process powershell -ArgumentList "cd 'C:\Users\Raghu Likhitha\usss\app\backend'; python -m uvicorn main:app --host 127.0.0.1 --port 8000"

Start-Sleep 3

Write-Host "Starting frontend..."
cd "C:\Users\Raghu Likhitha\usss\app\frontend"
Start-Process powershell -ArgumentList "cd 'C:\Users\Raghu Likhitha\usss\app\frontend'; npm run dev"

Write-Host "All services started!"
Write-Host "Open browser to: http://localhost:3001"
```

---

## 📝 Log Files Location

If you need to debug:

```
Backend logs:         Terminal 2 (shows real-time)
Frontend logs:        Terminal 3 (shows real-time)
Database logs:        docker logs realestate_db
Backend errors:       Check terminal 2 for Python tracebacks
Frontend errors:      Browser console (F12)
```

---

## 🔍 Health Check Commands

```powershell
# Is database running?
docker ps | grep realestate_db

# Is backend responding?
curl http://127.0.0.1:8000/health

# Is frontend loading?
curl http://localhost:3001

# How many properties in DB?
docker exec realestate_db psql -U postgres -d real_estate -c "SELECT count(*) FROM properties;"

# Is API key set?
cat C:\Users\Raghu Likhitha\usss\app\.env | findstr NVIDIA
```

---

## 💾 Backup Your Data

If making changes to data:

```powershell
# Backup database
docker exec realestate_db pg_dump -U postgres -d real_estate > backup_$(Get-Date -Format 'yyyyMMdd_HHmmss').sql

# Restore from backup
docker exec -i realestate_db psql -U postgres -d real_estate < backup_20240610_120000.sql
```

---

That's it! Just follow the **Quick Start** section above each time. ⚡


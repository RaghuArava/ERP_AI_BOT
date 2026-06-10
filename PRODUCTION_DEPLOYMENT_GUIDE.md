# Real Estate AI Chatbot - Production Deployment Guide

**For absolute beginners deploying to production**

---

## 📋 Table of Contents
1. [Deployment Options](#deployment-options)
2. [Option 1: AWS (Recommended)](#option-1-aws-recommended)
3. [Option 2: Heroku (Easiest)](#option-2-heroku-easiest)
4. [Option 3: DigitalOcean (Affordable)](#option-3-digitalocean-affordable)
5. [Option 4: Microsoft Azure](#option-4-microsoft-azure)
6. [Security Checklist](#security-checklist)
7. [Monitoring & Logging](#monitoring--logging)
8. [Backup & Disaster Recovery](#backup--disaster-recovery)
9. [Scaling](#scaling)
10. [Troubleshooting](#troubleshooting)

---

## Deployment Options

| Option | Cost | Difficulty | Speed | Best For |
|--------|------|-----------|-------|----------|
| **Heroku** | $7-50/month | ⭐ Easiest | 5 min | Quick MVP, learning |
| **DigitalOcean** | $5-40/month | ⭐⭐ Easy | 10 min | Small to medium apps |
| **AWS** | $10-100+/month | ⭐⭐⭐ Medium | 30 min | Scalable enterprise |
| **Azure** | $10-100+/month | ⭐⭐⭐ Medium | 30 min | Microsoft stack |
| **Google Cloud** | $10-100+/month | ⭐⭐⭐ Medium | 30 min | Google ecosystem |

**⭐ RECOMMENDATION FOR BEGINNERS: Start with Heroku** (fastest, easiest, free tier available)

---

## Option 1: AWS (Recommended for Production)

AWS is the most popular and scalable. Perfect for production with lots of traffic.

### Prerequisites
- AWS account (create at https://aws.amazon.com)
- GitHub repository with your code
- Credit card for billing

### Step 1: Create AWS Elastic Beanstalk Environment

**What is Elastic Beanstalk?** It's a service that automatically manages servers, scaling, and updates for you.

1. Go to AWS Console: https://console.aws.amazon.com
2. Search for "Elastic Beanstalk"
3. Click **Create application**
4. Fill in:
   - **Application name:** `real-estate-ai`
   - **Environment tier:** Web server
   - **Platform:** Python 3.11
   - **Code upload:** Upload your code or connect GitHub

### Step 2: Configure Environment Variables

In AWS Elastic Beanstalk console:

1. Go to **Configuration** → **Environment properties**
2. Add these environment variables:

```
LLM_BASE_URL=https://integrate.api.nvidia.com/v1
LLM_API_KEY=your_nvidia_api_key_here
LLM_CHAT_MODEL=meta/llama-3.3-70b-instruct
EMBED_MODEL=BAAI/bge-small-en-v1.5
DATABASE_URL=postgresql+psycopg://username:password@your-rds-endpoint:5432/real_estate
DATABASE_URL_READONLY=postgresql+psycopg://chatbot_ro:readonly@your-rds-endpoint:5432/real_estate
```

### Step 3: Set Up AWS RDS (Managed Database)

**What is RDS?** It's a managed PostgreSQL database in the cloud (no Docker needed)

1. Go to **RDS** → **Create database**
2. Select **PostgreSQL** version 16
3. Fill in:
   - **DB instance identifier:** `real-estate-db`
   - **Master username:** `postgres`
   - **Password:** Create a strong password (save it!)
   - **DB instance class:** `db.t3.micro` (free tier eligible)
   - **Storage:** 20 GB
   - **Public accessibility:** Yes (we'll restrict with security groups)

4. Click **Create database** (takes 5-10 minutes)

5. Once created, copy the **Endpoint** (looks like: `real-estate-db.xxxxx.us-east-1.rds.amazonaws.com`)

### Step 4: Load Schema and Data to RDS

Connect from your local machine:

```powershell
# Install PostgreSQL client tools if needed
# Then connect to the remote database:
psql -h real-estate-db.xxxxx.us-east-1.rds.amazonaws.com `
     -U postgres `
     -d real_estate `
     -f "C:\projects\usss\app\data\init\01_schema.sql"

psql -h real-estate-db.xxxxx.us-east-1.rds.amazonaws.com `
     -U postgres `
     -d real_estate `
     -f "C:\projects\usss\app\data\init\02_load.sql"
```

**You'll be prompted for password** - use the one you created in RDS setup.

### Step 5: Deploy Backend to Elastic Beanstalk

**Option A: Using Git (Recommended)**

```powershell
cd C:\projects\usss

# Initialize Elastic Beanstalk
eb init -p "Python 3.11 running on 64bit Amazon Linux 2" real-estate-ai --region us-east-1

# Create environment (this deploys your code)
eb create real-estate-prod

# Check status
eb status

# View logs
eb logs

# Deploy updates (whenever you push to main branch)
eb deploy
```

**Option B: Upload ZIP from console**

1. Go to Elastic Beanstalk console
2. Click **Upload and deploy**
3. ZIP your code and upload
4. Click **Deploy**

### Step 6: Set Up Frontend on AWS S3 + CloudFront

**What is S3?** Storage for static files (your Next.js frontend)
**What is CloudFront?** CDN that serves your files from locations near your users (faster)

1. Build your frontend:
```powershell
cd C:\projects\usss\app\frontend
npm run build
```

2. Go to **S3** → **Create bucket**
   - Bucket name: `real-estate-ai-frontend-prod`
   - Uncheck "Block public access"
   - Click Create

3. Upload the `out/` folder contents to S3

4. Enable **Static website hosting**:
   - Go to bucket → **Properties**
   - Scroll to **Static website hosting**
   - Click **Edit**
   - Select **Enable**
   - Index document: `index.html`
   - Error document: `404.html`

5. Set bucket policy to public (so people can access it):
   - **Permissions** → **Bucket policy**
   - Add this policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::real-estate-ai-frontend-prod/*"
    }
  ]
}
```

6. Create CloudFront distribution:
   - Go to **CloudFront** → **Create distribution**
   - Origin: Your S3 bucket
   - Create certificate for your domain (if you have one)
   - Click Create

7. Get your CloudFront URL: `https://d111111abcdef8.cloudfront.net`

### Step 7: Update CORS in Backend

Edit `app/backend/app/api/endpoints.py`:

```python
allow_origins=[
    "http://localhost:3000",
    "http://localhost:3001",
    "https://d111111abcdef8.cloudfront.net",  # Your CloudFront URL
    "https://yourdomain.com"  # Your custom domain (if you have one)
]
```

Redeploy:
```powershell
eb deploy
```

### Step 8: Set Up Domain (Optional)

1. Buy domain from: https://www.namecheap.com or https://www.godaddy.com
2. Add DNS records pointing to CloudFront distribution
3. Request SSL certificate from AWS Certificate Manager
4. Attach to CloudFront and Elastic Beanstalk

**Result:** Your app is now at `https://yourdomain.com` 🎉

---

## Option 2: Heroku (Easiest - Recommended for Beginners)

Heroku is the simplest way to deploy. Perfect for learning and small applications.

### Prerequisites
- Heroku account (free at https://www.heroku.com)
- Heroku CLI installed

### Step 1: Install Heroku CLI

1. Go to: https://devcenter.heroku.com/articles/heroku-cli
2. Download and install for Windows
3. Verify:
```powershell
heroku --version
```

### Step 2: Create Heroku App

```powershell
cd C:\projects\usss

heroku login
heroku create real-estate-ai
```

### Step 3: Add Heroku PostgreSQL Add-on

```powershell
heroku addons:create heroku-postgresql:mini --app real-estate-ai
```

**What this does:** Creates a PostgreSQL database in Heroku (costs money, but small tier is cheap)

### Step 4: Create Procfile

In your project root, create file `Procfile` with:

```
web: cd app/backend && gunicorn main:app
worker: echo "Started background worker"
```

**What is Procfile?** Tells Heroku how to start your app

### Step 5: Create runtime.txt

In project root, create `runtime.txt`:

```
python-3.11.9
```

### Step 6: Configure Environment Variables

```powershell
heroku config:set LLM_BASE_URL=https://integrate.api.nvidia.com/v1 --app real-estate-ai
heroku config:set LLM_API_KEY=your_nvidia_key_here --app real-estate-ai
heroku config:set LLM_CHAT_MODEL=meta/llama-3.3-70b-instruct --app real-estate-ai
heroku config:set EMBED_MODEL=BAAI/bge-small-en-v1.5 --app real-estate-ai

# Database URL is automatically set as DATABASE_URL
# Heroku automatically sets it from the PostgreSQL add-on
```

Verify:
```powershell
heroku config --app real-estate-ai
```

### Step 7: Load Database Schema

```powershell
heroku run psql -f app/data/init/01_schema.sql --app real-estate-ai
heroku run psql -f app/data/init/02_load.sql --app real-estate-ai
```

### Step 8: Deploy Backend

```powershell
git push heroku main
```

This automatically builds and deploys your backend. Check status:

```powershell
heroku logs --tail --app real-estate-ai
```

Your backend is now live at: `https://real-estate-ai.herokuapp.com`

### Step 9: Deploy Frontend

Deploy frontend to **Vercel** (same company that makes Next.js, perfect for it):

1. Go to: https://vercel.com
2. Click **Import Project**
3. Connect your GitHub repository
4. Select project root: `/app/frontend`
5. Add environment variables:
   - `NEXT_PUBLIC_API_URL=https://real-estate-ai.herokuapp.com`
6. Click **Deploy**

Your frontend is now live at: `https://real-estate-ai.vercel.app`

### Step 10: Update Backend CORS

Edit `app/backend/app/api/endpoints.py`:

```python
allow_origins=[
    "http://localhost:3000",
    "http://localhost:3001",
    "https://real-estate-ai.vercel.app"
]
```

Redeploy:
```powershell
git push heroku main
```

---

## Option 3: DigitalOcean (Affordable)

DigitalOcean is cheaper than AWS and still very reliable. Good balance of cost and features.

### Prerequisites
- DigitalOcean account (https://www.digitalocean.com, $5/month starting)
- Droplet (virtual server)

### Step 1: Create Droplet

1. Go to DigitalOcean console
2. Click **Create** → **Droplet**
3. Choose:
   - **Image:** Ubuntu 22.04 LTS
   - **Size:** $5/month (1GB RAM, 1 CPU)
   - **Region:** Closest to your users
   - **Authentication:** SSH key (recommended)
   - **Hostname:** `real-estate-api`

4. Click **Create Droplet**

### Step 2: SSH into Your Droplet

```powershell
ssh root@your_droplet_ip
```

### Step 3: Install Dependencies

```bash
# Update system
apt update && apt upgrade -y

# Install Python, pip, PostgreSQL client
apt install -y python3.11 python3.11-venv python3-pip postgresql-client docker.io

# Install Node.js (for frontend if needed)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
apt install -y nodejs

# Install Docker Compose
curl -L "https://github.com/docker/compose/releases/download/v2.20.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```

### Step 4: Clone Your Repository

```bash
cd /root
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

### Step 5: Set Up PostgreSQL in Docker

```bash
cd app
docker-compose up -d
```

**Make sure your `docker-compose.yml` is configured for port 5432 (external, not 5433)**

### Step 6: Load Database

```bash
docker exec realestate_db psql -U postgres -d real_estate -f /sql/01_schema.sql
docker exec realestate_db psql -U postgres -d real_estate -f /sql/02_load.sql
```

### Step 7: Set Up Backend

```bash
cd app/backend

# Create virtual environment
python3.11 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create .env file
cat > .env << EOF
LLM_BASE_URL=https://integrate.api.nvidia.com/v1
LLM_API_KEY=your_nvidia_key
LLM_CHAT_MODEL=meta/llama-3.3-70b-instruct
EMBED_MODEL=BAAI/bge-small-en-v1.5
DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/real_estate
DATABASE_URL_READONLY=postgresql+psycopg://chatbot_ro:readonly@localhost:5432/real_estate
EOF
```

### Step 8: Use systemd to Start Backend

Create `/etc/systemd/system/real-estate-backend.service`:

```bash
sudo tee /etc/systemd/system/real-estate-backend.service > /dev/null << EOF
[Unit]
Description=Real Estate AI Backend
After=network.target

[Service]
Type=notify
User=root
WorkingDirectory=/root/your-repo/app/backend
ExecStart=/root/your-repo/app/backend/.venv/bin/python -m uvicorn main:app --host 0.0.0.0 --port 8000
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable real-estate-backend
sudo systemctl start real-estate-backend
```

Check status:
```bash
sudo systemctl status real-estate-backend
```

### Step 9: Set Up Nginx (Reverse Proxy)

```bash
sudo apt install -y nginx

# Create Nginx config
sudo tee /etc/nginx/sites-available/real-estate >> /dev/null << EOF
server {
    listen 80;
    server_name your_droplet_ip;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
    }
}
EOF

# Enable site
sudo ln -s /etc/nginx/sites-available/real-estate /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

Your backend is now at: `http://your_droplet_ip` (port 80)

### Step 10: Deploy Frontend

```bash
cd /root/your-repo/app/frontend

npm install
npm run build

# Serve with Nginx
sudo tee /etc/nginx/sites-available/real-estate-frontend >> /dev/null << EOF
server {
    listen 3001;
    server_name your_droplet_ip;

    root /root/your-repo/app/frontend/out;
    try_files \$uri \$uri/ /index.html;
}
EOF

sudo ln -s /etc/nginx/sites-available/real-estate-frontend /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

Frontend is now at: `http://your_droplet_ip:3001`

### Step 11: Set Up SSL (HTTPS)

```bash
# Install Certbot
sudo apt install -y certbot python3-certbot-nginx

# Get free SSL certificate
sudo certbot certonly --nginx -d your_domain.com

# Configure Nginx to use SSL
sudo certbot --nginx -d your_domain.com
```

Your app is now at: `https://your_domain.com` 🔒

---

## Option 4: Microsoft Azure

### Prerequisites
- Azure account (free trial available at https://azure.microsoft.com/free)
- Azure CLI installed

### Quick Deploy (5 steps)

```powershell
# 1. Login
az login

# 2. Create resource group
az group create --name real-estate-rg --location eastus

# 3. Create App Service (for backend)
az appservice plan create --name real-estate-plan --resource-group real-estate-rg --sku B1 --is-linux
az webapp create --resource-group real-estate-rg --plan real-estate-plan --name real-estate-api --runtime "PYTHON|3.11"

# 4. Create PostgreSQL (database)
az postgres server create --resource-group real-estate-rg --name real-estate-db --admin-user postgres --admin-password YourPassword123 --sku-name B_Gen5_1 --storage-size 51200

# 5. Deploy code
az webapp deployment source config-zip --resource-group real-estate-rg --name real-estate-api --src your_code.zip
```

Your backend is at: `https://real-estate-api.azurewebsites.net`

---

## Security Checklist

Before going to production:

- [ ] **Environment Variables**: Never commit `.env` file with secrets
- [ ] **API Keys**: Rotate API keys periodically
- [ ] **Database**: Use strong passwords (minimum 16 characters)
- [ ] **HTTPS**: Enable SSL/TLS certificates on all endpoints
- [ ] **CORS**: Restrict to your domain only, not `*`
- [ ] **Rate Limiting**: Add rate limiting to API endpoints
- [ ] **Input Validation**: Validate all user inputs
- [ ] **SQL Injection**: Use parameterized queries (SQLAlchemy does this)
- [ ] **Backups**: Set up automatic database backups
- [ ] **Monitoring**: Set up error tracking (Sentry, New Relic)
- [ ] **Firewall**: Restrict database access to your servers only
- [ ] **Logs**: Don't log sensitive information (passwords, API keys)

Example CORS fix:

```python
# app/backend/app/api/endpoints.py
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://yourdomain.com",
        "https://www.yourdomain.com"
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## Monitoring & Logging

### Set Up Error Tracking with Sentry

1. Create account at: https://sentry.io
2. Create project (Python)
3. Get your Sentry DSN (looks like: `https://xxx@xxx.ingest.sentry.io/123456`)
4. Install in backend:

```powershell
pip install sentry-sdk
```

5. Add to `main.py`:

```python
import sentry_sdk

sentry_sdk.init(
    dsn="your_sentry_dsn",
    traces_sample_rate=1.0
)
```

Now all errors are automatically reported to Sentry dashboard!

### Set Up Logging

Add to `main.py`:

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

logger = logging.getLogger(__name__)

@app.middleware("http")
async def log_requests(request, call_next):
    logger.info(f"Request: {request.method} {request.url.path}")
    response = await call_next(request)
    logger.info(f"Response: {response.status_code}")
    return response
```

---

## Backup & Disaster Recovery

### AWS RDS Automatic Backups (Built-in)
- Go to RDS console
- Select your database
- **Backups** tab shows automatic backups
- Set **Backup retention period** to 30 days
- Enable **Multi-AZ** for high availability

### Manual Backup

```powershell
# Backup database
pg_dump -h your_database_host -U postgres -d real_estate > backup.sql

# Restore from backup
psql -h your_database_host -U postgres -d real_estate < backup.sql
```

### Database Replication (for high availability)

```powershell
# Create standby replica (AWS RDS)
aws rds create-db-instance-read-replica `
  --db-instance-identifier real-estate-db-replica `
  --source-db-instance-identifier real-estate-db
```

---

## Scaling

### Horizontal Scaling (Add More Servers)

**AWS Elastic Beanstalk:**
```powershell
eb scale 3  # Run on 3 servers instead of 1
```

**Heroku:**
```powershell
heroku ps:scale web=2  # 2 web dynos
```

### Vertical Scaling (Bigger Server)

**AWS:**
- RDS: Change instance class (larger CPU/RAM)
- Elastic Beanstalk: Change instance type

**Heroku:**
```powershell
heroku dyno:type:change web=standard-1x
```

### Database Scaling

- Add read replicas for high read traffic
- Use connection pooling (PgBouncer)
- Implement caching (Redis)

---

## Troubleshooting

### "Database connection refused"
- Check security groups allow your server IP
- Verify DATABASE_URL is correct
- Check database is running: `docker ps`

### "CORS error when frontend calls backend"
- Add frontend URL to `allow_origins`
- Check frontend and backend are on same domain (or use CORS header)

### "Out of memory"
- Upgrade to larger server tier
- Reduce batch sizes for data processing
- Implement caching

### "Slow queries"
- Add database indexes
- Use EXPLAIN ANALYZE to find slow queries
- Consider caching frequent queries

### "API timeouts"
- Increase timeout in frontend (axios, fetch)
- Optimize database queries
- Scale horizontally (add more servers)

### "High costs"
- Downgrade to smaller server
- Use free tier while learning
- Implement caching to reduce API calls

---

## Cost Comparison (Monthly)

| Component | AWS | Heroku | DigitalOcean | Azure |
|-----------|-----|--------|--------------|-------|
| Compute | $10-30 | $7-50 | $5-15 | $10-30 |
| Database | $15-50 | $9-50 | $12-50 | $15-50 |
| CDN | $0.085/GB | Included | $0.20/GB | Included |
| **Total** | **$25-80** | **$16-100** | **$17-65** | **$25-80** |

**Cheapest:** DigitalOcean
**Easiest:** Heroku (worth extra cost)
**Most Scalable:** AWS

---

## Deployment Checklist

Before deploying to production:

- [ ] Test all features locally
- [ ] Run test suite: `pytest`
- [ ] Update version number in `package.json` and code
- [ ] Create `.env` file with production secrets
- [ ] Test in staging environment first
- [ ] Set up database backups
- [ ] Set up monitoring/logging
- [ ] Set up SSL certificate
- [ ] Test from production domain
- [ ] Document deployment steps
- [ ] Create runbook for common issues
- [ ] Brief team on how to rollback

---

## Useful Commands Reference

### Heroku Commands
```powershell
heroku login                           # Login to Heroku
heroku create app_name                 # Create new app
heroku logs --tail                     # View live logs
heroku config                          # View environment variables
heroku config:set KEY=value            # Set environment variable
heroku restart                         # Restart app
heroku ps                              # View running processes
heroku ps:scale web=2                  # Scale to 2 processes
git push heroku main                   # Deploy
```

### AWS Commands
```powershell
eb init                                # Initialize Elastic Beanstalk
eb create                              # Create environment
eb deploy                              # Deploy code
eb logs                                # View logs
eb ssh                                 # SSH into server
eb scale 3                             # Scale to 3 instances
```

### DigitalOcean Commands
```bash
ssh root@your_ip                       # SSH into droplet
systemctl status service_name          # Check service status
systemctl restart service_name         # Restart service
docker ps                              # View running containers
docker logs container_name             # View container logs
```

---

## Next Steps After Deployment

1. ✅ Set up monitoring (Sentry, New Relic)
2. ✅ Configure backups and disaster recovery
3. ✅ Set up CI/CD pipeline (GitHub Actions)
4. ✅ Monitor costs
5. ✅ Plan for scaling
6. ✅ Document deployment process
7. ✅ Set up team access and permissions
8. ✅ Plan for updates and maintenance windows

---

## CI/CD Automation (Optional but Recommended)

Automatically deploy when you push to GitHub:

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v2
      
      - name: Deploy to Heroku
        run: |
          git remote add heroku https://git.heroku.com/${{ secrets.HEROKU_APP_NAME }}.git
          git push heroku main
        env:
          HEROKU_API_KEY: ${{ secrets.HEROKU_API_KEY }}
```

---

## Support & Resources

- AWS Docs: https://docs.aws.amazon.com
- Heroku Docs: https://devcenter.heroku.com
- DigitalOcean Docs: https://docs.digitalocean.com
- Azure Docs: https://docs.microsoft.com/azure
- FastAPI Deployment: https://fastapi.tiangolo.com/deployment
- Next.js Deployment: https://nextjs.org/docs/deployment

---

Good luck with your production deployment! 🚀


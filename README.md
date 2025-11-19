# Postal Email Server Deployment

## What This Does
- Deploys Postal email server to Contabo via Coolify
- Uses port 2525 instead of 25 (avoids ISP blocking)
- Provides web UI at port 5000

## Deployment Steps

### 1. Push to GitHub
```bash
cd ~/postal-deploy
git init
git add .
git commit -m "Initial Postal setup"
gh repo create postal-email --public --source=. --push
```

### 2. Deploy via Coolify UI
1. Go to https://coolify.reliatrack.org
2. Select "Contabo" server
3. Add new resource → Docker Compose
4. Point to your GitHub repo
5. Deploy!

### 3. Access Web UI
- URL: http://157.173.126.133:5000
- Or: http://mail.reliabotix.com:5000 (after DNS)

### 4. Initial Setup
1. Access web UI
2. Create admin account
3. Create organization
4. Create mail server
5. Get SMTP credentials

## DNS Records Needed

Add these to your domain:

```
A Record:
mail.reliabotix.com → 157.173.126.133

MX Record:
reliabotix.com → mail.reliabotix.com (Priority: 10)

TXT Record (SPF):
reliabotix.com → v=spf1 ip4:157.173.126.133 ~all

TXT Record (DMARC):
_dmarc.reliabotix.com → v=DMARC1; p=none;
```

## Using Alternative SMTP Port

Since we use port 2525 instead of 25:
- Configure your apps to use: mail.reliabotix.com:2525
- This bypasses ISP port 25 blocking
- Still fully functional for sending/receiving

## Security Notes

**CHANGE THESE PASSWORDS** in docker-compose.yml:
- MYSQL_ROOT_PASSWORD
- MYSQL_PASSWORD
- RABBITMQ_DEFAULT_PASS

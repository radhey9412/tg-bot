# VPS Deployment Guide

Complete guide to deploy the Telegram bot on a VPS.

## Prerequisites
- VPS with Docker and Docker Compose installed
- SSH access to VPS
- Domain or VPS IP address
- Telegram Bot Token

## Step 1: Connect to VPS

```bash
ssh root@your_vps_ip
```

## Step 2: Install Docker and Docker Compose

```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Verify installation
docker --version
docker-compose --version
```

## Step 3: Clone Repository

```bash
# Install Git if needed
sudo apt-get update
sudo apt-get install -y git

# Clone repo
git clone https://github.com/radhey9412/tg-bot.git
cd tg-bot
```

## Step 4: Configure Environment

```bash
# Copy environment template
cp .env.example .env

# Edit with your values
nano .env
```

Update with:
- BOT_TOKEN: Your Telegram bot token
- ADMIN_USERNAME: ashish
- DB_PASSWORD: Strong password

Also update docker-compose.yml with the same password.

## Step 5: Deploy

```bash
# Build and start containers
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f bot
```

## Step 6: Verify Deployment

```bash
# Check if bot is running
docker ps

# Check database connection
docker-compose logs db

# Check bot logs
docker-compose logs bot
```

## Step 7: SSL Certificate (Optional but Recommended)

```bash
# Install Certbot
sudo apt-get install -y certbot python3-certbot-nginx

# Get certificate
sudo certbot certonly --standalone -d your_domain.com
```

## Maintenance

### View Logs
```bash
docker-compose logs -f bot
```

### Restart Bot
```bash
docker-compose restart bot
```

### Update Bot Code
```bash
git pull origin main
docker-compose up --build -d
```

### Backup Database
```bash
docker-compose exec db pg_dump -U postgres tg_bot_db > backup.sql
```

### Restore Database
```bash
cat backup.sql | docker-compose exec -T db psql -U postgres tg_bot_db
```

### Stop All Services
```bash
docker-compose down
```

## Troubleshooting

### High Memory Usage
```bash
# Check container stats
docker stats

# Restart container
docker-compose restart bot
```

### Database Connection Failed
```bash
# Check database logs
docker-compose logs db

# Verify credentials
docker-compose exec db psql -U postgres -d tg_bot_db
```

### Bot Not Responding
```bash
# Check bot logs
docker-compose logs -f bot

# Restart bot
docker-compose restart bot

# Rebuild if needed
docker-compose up --build -d
```

### Disk Space Issues
```bash
# Check disk usage
df -h

# Clean up Docker
docker system prune -a

# Remove old uploads
find uploads/ -mtime +30 -delete
```

## Monitoring Setup

### Setup Log Rotation
Create `/etc/docker/daemon.json`:
```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

### Monitor with Healthcheck
Already included in docker-compose.yml

### View Real-time Stats
```bash
docker stats
```

## Backup Strategy

### Daily Backup
```bash
# Create backup script: backup.sh
#!/bin/bash
BACKUP_DIR="/backups"
mkdir -p $BACKUP_DIR
DATE=$(date +%Y%m%d_%H%M%S)

docker-compose exec -T db pg_dump -U postgres tg_bot_db > $BACKUP_DIR/tg_bot_$DATE.sql
tar -czf $BACKUP_DIR/uploads_$DATE.tar.gz uploads/

# Keep last 7 days
find $BACKUP_DIR -mtime +7 -delete
```

### Schedule with Cron
```bash
# Edit crontab
crontab -e

# Add line for daily backup at 2 AM
0 2 * * * /path/to/backup.sh
```

## Security Tips

1. **Change default passwords** - Update docker-compose.yml
2. **Use strong credentials** - Use 32+ character passwords
3. **Firewall rules** - Only expose necessary ports
4. **Regular updates** - Keep Docker and dependencies updated
5. **Monitor logs** - Regularly check container logs
6. **Backup frequently** - Daily backups recommended

## Performance Optimization

### Database Optimization
```bash
# Connect to database
docker-compose exec db psql -U postgres tg_bot_db

# Add indexes for common queries
CREATE INDEX idx_created_at ON messages(created_at);
```

### Resource Limits
Update docker-compose.yml:
```yaml
services:
  bot:
    mem_limit: 512m
    cpus: 1.0
  db:
    mem_limit: 1g
    cpus: 1.0
```

## Support

For deployment issues:
1. Check logs: `docker-compose logs -f`
2. Verify configuration
3. Check system resources
4. Review security groups/firewall

---

**Happy Deploying! 🚀**

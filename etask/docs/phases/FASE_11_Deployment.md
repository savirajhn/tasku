# FASE 11: Deployment

**Estimasi: 2-3 hari**  
**Status: Pending**

## Tujuan
Melakukan deployment aplikasi E-Task ke production environment, konfigurasi server, setup monitoring, dan memastikan aplikasi berjalan dengan stabil di environment production.

## Deployment Strategy

### 11.1 Server Setup & Requirements

#### Minimum Server Requirements:
```bash
# Server Specifications
- CPU: 2 cores minimum (4 cores recommended)
- RAM: 4GB minimum (8GB recommended)
- Storage: 50GB SSD minimum
- OS: Ubuntu 20.04 LTS or CentOS 8
- Web Server: Nginx with PHP-FPM
- Database: MySQL 8.0 or MariaDB 10.5
- PHP: 8.1 or higher
```

#### Server Setup Script:
```bash
#!/bin/bash
# server-setup.sh

# Update system
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install -y nginx mysql-server php8.1-fpm php8.1-mysql php8.1-cli php8.1-curl \
    php8.1-gd php8.1-mbstring php8.1-xml php8.1-zip php8.1-bcmath php8.1-intl \
    redis-server supervisor git curl unzip

# Install Composer
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer

# Install Node.js and npm
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Setup firewall
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw --force enable

# Configure MySQL
sudo mysql_secure_installation

echo "Server setup completed!"
```

### 11.2 Environment Configuration

#### Production Environment File:
```bash
# .env.production
APP_NAME="E-Task System"
APP_ENV=production
APP_KEY=base64:your-generated-key-here
APP_DEBUG=false
APP_URL=https://yourdomain.com

LOG_CHANNEL=daily
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=warning

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=etask_production
DB_USERNAME=etask_user
DB_PASSWORD=secure_password_here

BROADCAST_DRIVER=redis
CACHE_DRIVER=redis
FILESYSTEM_DISK=local
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis
SESSION_LIFETIME=120

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your-app-password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=noreply@yourdomain.com
MAIL_FROM_NAME="${APP_NAME}"

# Pusher for real-time features
PUSHER_APP_ID=your-app-id
PUSHER_APP_KEY=your-app-key
PUSHER_APP_SECRET=your-app-secret
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME=https
PUSHER_APP_CLUSTER=your-cluster

# File storage
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_DEFAULT_REGION=ap-southeast-1
AWS_BUCKET=your-bucket-name
AWS_USE_PATH_STYLE_ENDPOINT=false

# Error tracking
SENTRY_LARAVEL_DSN=your-sentry-dsn

# Performance monitoring
NEW_RELIC_LICENSE_KEY=your-new-relic-key
```

### 11.3 Database Configuration

#### Production Database Setup:
```sql
-- Create production database and user
CREATE DATABASE etask_production CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'etask_user'@'localhost' IDENTIFIED BY 'secure_password_here';
GRANT ALL PRIVILEGES ON etask_production.* TO 'etask_user'@'localhost';
FLUSH PRIVILEGES;

-- Optimize MySQL for production
SET GLOBAL innodb_buffer_pool_size = 2G;
SET GLOBAL max_connections = 200;
SET GLOBAL query_cache_size = 64M;
SET GLOBAL query_cache_type = 1;
```

#### Database Backup Script:
```bash
#!/bin/bash
# backup-database.sh

BACKUP_DIR="/var/backups/etask"
DATE=$(date +%Y%m%d_%H%M%S)
DB_NAME="etask_production"
DB_USER="etask_user"
DB_PASS="secure_password_here"

# Create backup directory if it doesn't exist
mkdir -p $BACKUP_DIR

# Create database backup
mysqldump -u$DB_USER -p$DB_PASS $DB_NAME > $BACKUP_DIR/etask_backup_$DATE.sql

# Compress backup
gzip $BACKUP_DIR/etask_backup_$DATE.sql

# Remove backups older than 30 days
find $BACKUP_DIR -name "*.gz" -mtime +30 -delete

echo "Database backup completed: etask_backup_$DATE.sql.gz"
```

### 11.4 Web Server Configuration

#### Nginx Configuration:
```nginx
# /etc/nginx/sites-available/etask
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com www.yourdomain.com;
    root /var/www/etask/public;

    index index.php index.html index.htm;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Content-Security-Policy "default-src 'self' http: https: data: blob: 'unsafe-inline'" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied expired no-cache no-store private must-revalidate auth;
    gzip_types text/plain text/css text/xml text/javascript application/x-javascript application/xml+rss;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_hide_header X-Powered-By;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # Limit file upload size
    client_max_body_size 100M;
}
```

#### PHP-FPM Configuration:
```ini
; /etc/php/8.1/fpm/pool.d/etask.conf
[etask]
user = www-data
group = www-data
listen = /var/run/php/php8.1-fpm-etask.sock
listen.owner = www-data
listen.group = www-data
pm = dynamic
pm.max_children = 20
pm.start_servers = 5
pm.min_spare_servers = 5
pm.max_spare_servers = 10
pm.process_idle_timeout = 10s
pm.max_requests = 1000
php_admin_value[error_log] = /var/log/php/etask-error.log
php_admin_flag[log_errors] = on
php_value[session.save_handler] = files
php_value[session.save_path] = /var/lib/php/sessions
php_value[soap.wsdl_cache_dir] = /var/lib/php/wsdlcache
```

### 11.5 SSL Certificate Setup

#### Let's Encrypt Setup:
```bash
#!/bin/bash
# setup-ssl.sh

# Install Certbot
sudo apt install snapd
sudo snap install core; sudo snap refresh core
sudo snap install --classic certbot

# Create symlink
sudo ln -s /snap/bin/certbot /usr/bin/certbot

# Get SSL certificate
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com

# Setup auto-renewal
echo "0 12 * * * /usr/bin/certbot renew --quiet" | sudo crontab -
```

### 11.6 Deployment Script

#### Automated Deployment Script:
```bash
#!/bin/bash
# deploy.sh

APP_DIR="/var/www/etask"
REPO_URL="https://github.com/yourusername/etask.git"
BRANCH="main"

echo "Starting deployment..."

# Create application directory
sudo mkdir -p $APP_DIR
sudo chown -R $USER:www-data $APP_DIR

# Clone or update repository
if [ -d "$APP_DIR/.git" ]; then
    echo "Updating repository..."
    cd $APP_DIR
    git fetch origin
    git reset --hard origin/$BRANCH
else
    echo "Cloning repository..."
    git clone -b $BRANCH $REPO_URL $APP_DIR
    cd $APP_DIR
fi

# Install PHP dependencies
echo "Installing PHP dependencies..."
composer install --no-dev --optimize-autoloader

# Install Node.js dependencies and build assets
echo "Building frontend assets..."
npm ci
npm run production

# Set up environment
echo "Setting up environment..."
cp .env.production .env
php artisan key:generate --force

# Set permissions
echo "Setting file permissions..."
sudo chown -R www-data:www-data $APP_DIR/storage $APP_DIR/bootstrap/cache
sudo chmod -R 775 $APP_DIR/storage $APP_DIR/bootstrap/cache

# Database migration and optimization
echo "Running database migrations..."
php artisan migrate --force
php artisan db:seed --force

# Clear and cache configurations
echo "Optimizing application..."
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan event:cache

# Queue and cache optimization
php artisan queue:restart
php artisan cache:clear

# Restart services
echo "Restarting services..."
sudo service php8.1-fpm restart
sudo service nginx restart
sudo service supervisor restart

echo "Deployment completed successfully!"
```

### 11.7 Process Management

#### Supervisor Configuration:
```ini
; /etc/supervisor/conf.d/etask-worker.conf
[program:etask-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/etask/artisan queue:work redis --sleep=3 --tries=3
autostart=true
autorestart=true
user=www-data
numprocs=4
redirect_stderr=true
stdout_logfile=/var/www/etask/storage/logs/worker.log
stopwaitsecs=3600

[program:etask-schedule]
process_name=%(program_name)s
command=/bin/bash -c 'while [ true ]; do (php /var/www/etask/artisan schedule:run --verbose --no-interaction &); sleep 60; done'
autostart=true
autorestart=true
user=www-data
redirect_stderr=true
stdout_logfile=/var/www/etask/storage/logs/schedule.log
```

### 11.8 Monitoring Setup

#### System Monitoring Script:
```bash
#!/bin/bash
# monitor.sh

LOG_FILE="/var/log/etask-monitor.log"
APP_DIR="/var/www/etask"

# Function to log with timestamp
log_message() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" >> $LOG_FILE
}

# Check if application is responding
check_app_health() {
    response=$(curl -s -o /dev/null -w "%{http_code}" https://yourdomain.com/health)
    if [ $response != "200" ]; then
        log_message "ERROR: Application health check failed (HTTP $response)"
        # Send alert email
        echo "E-Task application is not responding" | mail -s "E-Task Alert" admin@yourdomain.com
    else
        log_message "INFO: Application health check passed"
    fi
}

# Check database connectivity
check_database() {
    cd $APP_DIR
    result=$(php artisan tinker --execute="DB::connection()->getPdo(); echo 'OK';" 2>&1)
    if [[ $result != *"OK"* ]]; then
        log_message "ERROR: Database connectivity check failed"
        echo "E-Task database connection failed" | mail -s "E-Task DB Alert" admin@yourdomain.com
    else
        log_message "INFO: Database connectivity check passed"
    fi
}

# Check disk space
check_disk_space() {
    usage=$(df / | awk 'NR==2 {print $5}' | sed 's/%//')
    if [ $usage -gt 85 ]; then
        log_message "WARNING: Disk usage is at ${usage}%"
        echo "E-Task server disk usage is at ${usage}%" | mail -s "E-Task Disk Alert" admin@yourdomain.com
    fi
}

# Check memory usage
check_memory() {
    memory_usage=$(free | awk 'NR==2{printf "%.2f", $3*100/$2}')
    if (( $(echo "$memory_usage > 85" | bc -l) )); then
        log_message "WARNING: Memory usage is at ${memory_usage}%"
    fi
}

# Run all checks
log_message "Starting health checks"
check_app_health
check_database
check_disk_space
check_memory
log_message "Health checks completed"
```

#### Health Check Endpoint:
```php
<?php
// routes/web.php - Add health check route

Route::get('/health', function () {
    $checks = [
        'database' => false,
        'cache' => false,
        'storage' => false,
        'queue' => false
    ];
    
    try {
        // Database check
        DB::connection()->getPdo();
        $checks['database'] = true;
        
        // Cache check
        Cache::put('health_check', true, 60);
        $checks['cache'] = Cache::get('health_check', false);
        
        // Storage check
        $checks['storage'] = Storage::exists('app');
        
        // Queue check (check if jobs are being processed)
        $checks['queue'] = true; // Simplified check
        
    } catch (Exception $e) {
        Log::error('Health check failed: ' . $e->getMessage());
    }
    
    $allHealthy = !in_array(false, $checks);
    
    return response()->json([
        'status' => $allHealthy ? 'healthy' : 'unhealthy',
        'checks' => $checks,
        'timestamp' => now()->toISOString()
    ], $allHealthy ? 200 : 503);
});
```

### 11.9 Backup & Recovery

#### Complete Backup Script:
```bash
#!/bin/bash
# complete-backup.sh

BACKUP_DIR="/var/backups/etask"
DATE=$(date +%Y%m%d_%H%M%S)
APP_DIR="/var/www/etask"

# Create backup directory
mkdir -p $BACKUP_DIR/$DATE

# Database backup
echo "Backing up database..."
mysqldump -u etask_user -p'secure_password_here' etask_production > $BACKUP_DIR/$DATE/database.sql

# Application files backup (excluding node_modules and vendor)
echo "Backing up application files..."
tar --exclude='node_modules' --exclude='vendor' --exclude='storage/logs' \
    -czf $BACKUP_DIR/$DATE/application.tar.gz -C $APP_DIR .

# Storage files backup
echo "Backing up storage files..."
tar -czf $BACKUP_DIR/$DATE/storage.tar.gz -C $APP_DIR/storage .

# Environment file backup
echo "Backing up environment configuration..."
cp $APP_DIR/.env $BACKUP_DIR/$DATE/

# Create backup manifest
echo "Creating backup manifest..."
cat > $BACKUP_DIR/$DATE/manifest.txt << EOF
Backup Date: $DATE
Application Directory: $APP_DIR
Database: etask_production
Files Included:
- database.sql
- application.tar.gz
- storage.tar.gz
- .env

Backup Size:
$(du -sh $BACKUP_DIR/$DATE)
EOF

# Compress entire backup
tar -czf $BACKUP_DIR/etask_backup_$DATE.tar.gz -C $BACKUP_DIR $DATE
rm -rf $BACKUP_DIR/$DATE

# Upload to cloud storage (optional)
# aws s3 cp $BACKUP_DIR/etask_backup_$DATE.tar.gz s3://your-backup-bucket/

# Cleanup old backups (keep last 7 days)
find $BACKUP_DIR -name "*.tar.gz" -mtime +7 -delete

echo "Complete backup finished: etask_backup_$DATE.tar.gz"
```

### 11.10 Maintenance & Updates

#### Update Script:
```bash
#!/bin/bash
# update.sh

APP_DIR="/var/www/etask"
BACKUP_DIR="/var/backups/etask"

echo "Starting application update..."

# Create backup before update
echo "Creating backup..."
./complete-backup.sh

# Put application in maintenance mode
cd $APP_DIR
php artisan down --message="System is being updated. Please wait..." --retry=60

# Update code
echo "Updating application code..."
git pull origin main

# Update dependencies
echo "Updating dependencies..."
composer install --no-dev --optimize-autoloader
npm ci
npm run production

# Run migrations
echo "Running database migrations..."
php artisan migrate --force

# Clear caches
echo "Clearing caches..."
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan cache:clear

# Restart queue workers
echo "Restarting queue workers..."
php artisan queue:restart

# Bring application back up
php artisan up

echo "Application update completed!"
```

## Checklist Completion

### Server Setup:
- [ ] Server provisioning dan OS setup
- [ ] Web server (Nginx) configuration
- [ ] PHP-FPM configuration
- [ ] Database server setup
- [ ] Redis server setup
- [ ] SSL certificate installation

### Application Deployment:
- [ ] Code repository setup
- [ ] Environment configuration
- [ ] Database migration
- [ ] Asset compilation
- [ ] File permissions setup
- [ ] Service configuration

### Security & Performance:
- [ ] Firewall configuration
- [ ] Security headers setup
- [ ] Gzip compression
- [ ] SSL/TLS configuration
- [ ] Cache optimization
- [ ] Database optimization

### Monitoring & Maintenance:
- [ ] Health check endpoint
- [ ] System monitoring setup
- [ ] Log rotation configuration
- [ ] Backup automation
- [ ] Update procedures
- [ ] Error tracking setup

### Documentation:
- [ ] Deployment documentation
- [ ] Server maintenance guide
- [ ] Troubleshooting guide
- [ ] Recovery procedures
- [ ] Update procedures

## Post-Deployment Tasks

### Immediate Tasks:
1. Verify all application features work correctly
2. Test user registration and login
3. Test task creation and assignment
4. Verify email notifications
5. Test file upload functionality
6. Check performance metrics
7. Verify SSL certificate
8. Test backup and recovery procedures

### Ongoing Maintenance:
1. Monitor system performance
2. Review error logs daily
3. Update security patches
4. Monitor disk space usage
5. Review backup integrity
6. Update application dependencies
7. Monitor user feedback

## Notes
- Configure monitoring alerts untuk immediate notification
- Setup automated backup verification
- Implement blue-green deployment untuk zero-downtime updates
- Consider load balancer untuk high availability
- Document semua credentials dan procedures dengan aman

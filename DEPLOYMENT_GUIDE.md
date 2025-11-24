# TransMovil Deployment Guide

This guide covers deploying TransMovil to production environments.

## Table of Contents

- [Pre-Deployment Checklist](#pre-deployment-checklist)
- [Build Process](#build-process)
- [Deployment Options](#deployment-options)
- [HTTPS/TLS Configuration](#httpstls-configuration)
- [CORS Configuration](#cors-configuration)
- [Environment-Specific Setup](#environment-specific-setup)
- [Monitoring and Logging](#monitoring-and-logging)
- [Rollback Procedures](#rollback-procedures)

## Pre-Deployment Checklist

### Security

- [ ] Generate strong JWT_SECRET and SESSION_SECRET
- [ ] Configure FORCE_HTTPS=true
- [ ] Set up SSL/TLS certificates
- [ ] Configure CORS with production domains only
- [ ] Enable rate limiting
- [ ] Review and update all API keys
- [ ] Ensure all secrets are in secure vault (not in code)
- [ ] Enable database SSL connections
- [ ] Configure firewall rules

### Configuration

- [ ] Set NODE_ENV=production
- [ ] Configure production database URL
- [ ] Set up production API keys (Stripe, Mapbox, etc.)
- [ ] Configure email service (SendGrid, AWS SES)
- [ ] Set up file storage (AWS S3, Cloudinary)
- [ ] Configure WebSocket settings
- [ ] Set appropriate rate limits
- [ ] Configure logging level

### Database

- [ ] Run database migrations
- [ ] Seed initial data (fare configs, admin user)
- [ ] Set up automated backups
- [ ] Configure connection pooling
- [ ] Test database connection
- [ ] Verify indexes are created

### Testing

- [ ] Run all tests locally
- [ ] Test production build locally
- [ ] Verify all external service integrations
- [ ] Test payment processing
- [ ] Test email sending
- [ ] Test file uploads
- [ ] Verify WebSocket connections

## Build Process

### Backend Build

```bash
cd backend

# Option 1: Using build script (recommended)
npm run build:prod

# Option 2: Manual build
npm run prisma:generate
npm run typecheck
npm run build
```

**Build output:** `backend/dist/`

### Frontend Build

```bash
cd frontend

# Option 1: Using build script (recommended)
npm run build:prod

# Option 2: Manual build
npm run typecheck
npm run build
```

**Build output:** `frontend/dist/`

### Build Artifacts

**Backend:**
- Compiled JavaScript files
- Source maps
- Prisma Client
- package.json

**Frontend:**
- Optimized HTML, CSS, JS
- Chunked vendor files
- Source maps
- Assets (images, fonts)

## Deployment Options

### Option 1: Traditional VPS (DigitalOcean, AWS EC2, etc.)

#### Backend Deployment

1. **Provision Server:**
```bash
# Ubuntu 22.04 LTS recommended
# Minimum: 2GB RAM, 2 vCPU, 20GB storage
```

2. **Install Dependencies:**
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js 18+
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Install PostgreSQL 14+
sudo apt install -y postgresql postgresql-contrib

# Install PM2 (process manager)
sudo npm install -g pm2
```

3. **Deploy Application:**
```bash
# Create app directory
sudo mkdir -p /var/www/transmovil-backend
cd /var/www/transmovil-backend

# Upload build files
# (Use scp, rsync, or git)

# Install production dependencies
npm install --production

# Set up environment
cp .env.production.example .env.production
# Edit .env.production with actual values

# Run migrations
npm run prisma:migrate:deploy

# Seed database
npm run prisma:seed

# Start with PM2
pm2 start dist/index.js --name transmovil-backend
pm2 save
pm2 startup
```

4. **Configure Nginx:**
```nginx
# /etc/nginx/sites-available/transmovil-backend
server {
    listen 80;
    server_name api.transmovil.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # WebSocket support
    location /ws {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/transmovil-backend /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

#### Frontend Deployment

1. **Upload Build:**
```bash
# Create directory
sudo mkdir -p /var/www/transmovil-frontend
cd /var/www/transmovil-frontend

# Upload dist/ contents
# (Use scp, rsync, or git)
```

2. **Configure Nginx:**
```nginx
# /etc/nginx/sites-available/transmovil-frontend
server {
    listen 80;
    server_name transmovil.com www.transmovil.com;
    root /var/www/transmovil-frontend;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # SPA routing
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/transmovil-frontend /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Option 2: Platform as a Service (Heroku, Railway, Render)

#### Heroku Deployment

**Backend:**
```bash
# Install Heroku CLI
# https://devcenter.heroku.com/articles/heroku-cli

# Login
heroku login

# Create app
heroku create transmovil-backend

# Add PostgreSQL
heroku addons:create heroku-postgresql:mini

# Set environment variables
heroku config:set NODE_ENV=production
heroku config:set JWT_SECRET=your-secret
# ... set all other variables

# Deploy
git push heroku main

# Run migrations
heroku run npm run prisma:migrate:deploy

# Seed database
heroku run npm run prisma:seed
```

**Frontend:**
```bash
# Create app
heroku create transmovil-frontend

# Set buildpack
heroku buildpacks:set heroku/nodejs

# Add static buildpack
heroku buildpacks:add https://github.com/heroku/heroku-buildpack-static

# Create static.json
echo '{"root": "dist/"}' > static.json

# Deploy
git push heroku main
```

### Option 3: Containerized (Docker)

#### Backend Dockerfile

```dockerfile
# backend/Dockerfile
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
COPY prisma ./prisma/

# Install dependencies
RUN npm ci

# Copy source
COPY . .

# Generate Prisma Client
RUN npx prisma generate

# Build
RUN npm run build

# Production image
FROM node:18-alpine

WORKDIR /app

# Copy built files
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/prisma ./prisma

# Expose port
EXPOSE 3000

# Start
CMD ["node", "dist/index.js"]
```

#### Frontend Dockerfile

```dockerfile
# frontend/Dockerfile
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source
COPY . .

# Build
RUN npm run build

# Production image with nginx
FROM nginx:alpine

# Copy built files
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

#### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:14-alpine
    environment:
      POSTGRES_DB: transmovil
      POSTGRES_USER: transmovil
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  backend:
    build: ./backend
    environment:
      DATABASE_URL: postgresql://transmovil:${DB_PASSWORD}@postgres:5432/transmovil
      NODE_ENV: production
      JWT_SECRET: ${JWT_SECRET}
      # ... other env vars
    ports:
      - "3000:3000"
    depends_on:
      - postgres

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend

volumes:
  postgres_data:
```

### Option 4: Serverless (Vercel, Netlify)

**Frontend on Vercel:**
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd frontend
vercel --prod
```

**Backend on Railway/Render:**
- Connect GitHub repository
- Configure build command: `npm run build`
- Configure start command: `npm start`
- Add environment variables
- Deploy

## HTTPS/TLS Configuration

### Using Let's Encrypt (Free)

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d transmovil.com -d www.transmovil.com -d api.transmovil.com

# Auto-renewal
sudo certbot renew --dry-run
```

### Using CloudFlare (Free)

1. Add domain to CloudFlare
2. Update nameservers
3. Enable "Full (strict)" SSL/TLS mode
4. Enable "Always Use HTTPS"
5. Configure origin certificates

### Manual Certificate

```nginx
server {
    listen 443 ssl http2;
    server_name transmovil.com;

    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;
    
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    # ... rest of config
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name transmovil.com;
    return 301 https://$server_name$request_uri;
}
```

## CORS Configuration

### Backend CORS Setup

```typescript
// src/middleware/cors.ts
import cors from 'cors';

const allowedOrigins = process.env.ALLOWED_ORIGINS?.split(',') || [];

export const corsMiddleware = cors({
  origin: (origin, callback) => {
    // Allow requests with no origin (mobile apps, Postman)
    if (!origin) return callback(null, true);
    
    if (allowedOrigins.includes(origin)) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization'],
});
```

### Environment Configuration

```env
# Production
ALLOWED_ORIGINS=https://transmovil.com,https://www.transmovil.com,https://api.transmovil.com

# Development
ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000
```

## Environment-Specific Setup

### Development

```env
NODE_ENV=development
DATABASE_URL=postgresql://localhost:5432/transmovil
FRONTEND_URL=http://localhost:5173
FORCE_HTTPS=false
LOG_LEVEL=debug
```

### Staging

```env
NODE_ENV=staging
DATABASE_URL=postgresql://staging-db:5432/transmovil_staging
FRONTEND_URL=https://staging.transmovil.com
FORCE_HTTPS=true
LOG_LEVEL=info
```

### Production

```env
NODE_ENV=production
DATABASE_URL=postgresql://prod-db:5432/transmovil_prod?sslmode=require
FRONTEND_URL=https://transmovil.com
FORCE_HTTPS=true
LOG_LEVEL=warn
```

## Monitoring and Logging

### Application Monitoring

**Sentry (Error Tracking):**
```typescript
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 1.0,
});
```

**New Relic (APM):**
```bash
npm install newrelic
```

```javascript
// newrelic.js
exports.config = {
  app_name: ['TransMovil Backend'],
  license_key: process.env.NEW_RELIC_LICENSE_KEY,
  logging: {
    level: 'info'
  }
};
```

### Log Management

**Winston Logger:**
```typescript
import winston from 'winston';

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
  ],
});

if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple(),
  }));
}
```

### Health Checks

```typescript
// src/routes/health.ts
app.get('/health', async (req, res) => {
  try {
    // Check database
    await prisma.$queryRaw`SELECT 1`;
    
    res.json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
      environment: process.env.NODE_ENV,
    });
  } catch (error) {
    res.status(503).json({
      status: 'unhealthy',
      error: error.message,
    });
  }
});
```

## Rollback Procedures

### Quick Rollback

**PM2:**
```bash
# List deployments
pm2 list

# Rollback to previous version
pm2 reload transmovil-backend --update-env

# Or restart with previous code
cd /var/www/transmovil-backend-backup
pm2 restart transmovil-backend
```

**Heroku:**
```bash
# View releases
heroku releases

# Rollback to previous release
heroku rollback v123
```

**Docker:**
```bash
# Rollback to previous image
docker-compose down
docker-compose up -d --force-recreate
```

### Database Rollback

```bash
# Rollback last migration
npx prisma migrate resolve --rolled-back <migration_name>

# Restore from backup
psql -U user -d transmovil_prod < backup.sql
```

## Post-Deployment

### Verification Checklist

- [ ] Application is accessible via HTTPS
- [ ] All pages load correctly
- [ ] User registration works
- [ ] Login works
- [ ] Payment processing works
- [ ] File uploads work
- [ ] Email sending works
- [ ] WebSocket connections work
- [ ] Database queries are fast
- [ ] No console errors
- [ ] Monitoring is active
- [ ] Backups are running

### Performance Optimization

1. **Enable Gzip compression**
2. **Configure CDN** (CloudFlare, AWS CloudFront)
3. **Optimize images** (WebP format, lazy loading)
4. **Enable HTTP/2**
5. **Configure caching headers**
6. **Minify assets**
7. **Use connection pooling**
8. **Add database indexes**

## Support

For deployment issues:
- Check application logs
- Review error monitoring (Sentry)
- Check server resources
- Verify environment variables
- Test external service connections
- Contact DevOps team

## Additional Resources

- [Node.js Production Best Practices](https://nodejs.org/en/docs/guides/nodejs-docker-webapp/)
- [Nginx Configuration](https://nginx.org/en/docs/)
- [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
- [PM2 Documentation](https://pm2.keymetrics.io/docs/)
- [Docker Documentation](https://docs.docker.com/)

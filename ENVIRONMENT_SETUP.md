# TransMovil Environment Setup Guide

This guide explains how to configure environment variables for development and production environments.

## Table of Contents

- [Quick Start (Development)](#quick-start-development)
- [Environment Files Overview](#environment-files-overview)
- [Backend Configuration](#backend-configuration)
- [Frontend Configuration](#frontend-configuration)
- [External Services Setup](#external-services-setup)
- [Production Deployment](#production-deployment)
- [Security Best Practices](#security-best-practices)

## Quick Start (Development)

### 1. Backend Setup

```bash
cd backend
cp .env.example .env
# Edit .env with your local configuration
```

Minimum required variables for local development:
```env
DATABASE_URL=postgresql://postgres:password@localhost:5432/transmovil
JWT_SECRET=dev-secret-key-change-in-production-f8a9c7e2d1b4
NODE_ENV=development
PORT=3000
FRONTEND_URL=http://localhost:5173
```

### 2. Frontend Setup

```bash
cd frontend
cp .env.example .env
# Edit .env with your local configuration
```

Minimum required variables:
```env
VITE_API_URL=http://localhost:3000
VITE_WS_URL=ws://localhost:3000
```

## Environment Files Overview

### Backend Files

- `.env.example` - Template with all available variables (committed to git)
- `.env` - Development environment (NOT committed to git)
- `.env.production.example` - Production template (committed to git)
- `.env.production` - Production values (NOT committed to git)
- `.env.test` - Test environment (committed to git)

### Frontend Files

- `.env.example` - Template with all available variables (committed to git)
- `.env` - Development environment (NOT committed to git)
- `.env.production.example` - Production template (committed to git)
- `.env.production` - Production values (NOT committed to git)

## Backend Configuration

### Database Configuration

**Development:**
```env
DATABASE_URL=postgresql://postgres:password@localhost:5432/transmovil
```

**Production:**
```env
DATABASE_URL=postgresql://user:password@production-host:5432/transmovil_prod
```

Use managed database services in production:
- AWS RDS
- Google Cloud SQL
- Azure Database for PostgreSQL
- DigitalOcean Managed Databases

### JWT Authentication

**Generate secure secrets:**
```bash
# For JWT_SECRET
openssl rand -base64 64

# For SESSION_SECRET
openssl rand -base64 64
```

**Configuration:**
```env
JWT_SECRET=your-generated-secret-here
JWT_EXPIRATION=24h
SESSION_SECRET=your-session-secret-here
```

### Geolocation Services

Choose **ONE** service:

#### Option 1: Mapbox (Recommended)

1. Sign up at https://account.mapbox.com/
2. Create an access token
3. Configure:

```env
GEO_SERVICE=mapbox
MAPBOX_API_KEY=pk.your_mapbox_token
```

#### Option 2: Google Maps

1. Create project at https://console.cloud.google.com/
2. Enable Maps JavaScript API, Geocoding API, Distance Matrix API
3. Create API key
4. Configure:

```env
GEO_SERVICE=google
GOOGLE_MAPS_API_KEY=your_google_maps_key
```

### Payment Gateway

Choose **ONE** gateway:

#### Option 1: Stripe (Recommended)

1. Sign up at https://dashboard.stripe.com/
2. Get API keys from Developers > API keys
3. Configure webhook endpoint
4. Configure:

```env
PAYMENT_GATEWAY=stripe
STRIPE_SECRET_KEY=sk_test_... (development) or sk_live_... (production)
STRIPE_PUBLISHABLE_KEY=pk_test_... (development) or pk_live_... (production)
STRIPE_WEBHOOK_SECRET=whsec_...
```

#### Option 2: MercadoPago

1. Sign up at https://www.mercadopago.com/
2. Get credentials from Developers > Credentials
3. Configure:

```env
PAYMENT_GATEWAY=mercadopago
MERCADOPAGO_ACCESS_TOKEN=APP_USR-...
MERCADOPAGO_PUBLIC_KEY=APP_USR-...
```

### File Storage

Choose **ONE** service:

#### Option 1: AWS S3

1. Create AWS account
2. Create S3 bucket
3. Create IAM user with S3 permissions
4. Configure:

```env
STORAGE_SERVICE=s3
AWS_S3_BUCKET=your-bucket-name
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=your-secret-key
```

#### Option 2: Cloudinary (Recommended for Development)

1. Sign up at https://cloudinary.com/
2. Get credentials from Dashboard
3. Configure:

```env
STORAGE_SERVICE=cloudinary
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

### Email Configuration

#### Development: Use Ethereal Email (Free Test SMTP)

1. Visit https://ethereal.email/
2. Create account
3. Use provided SMTP credentials

```env
SMTP_HOST=smtp.ethereal.email
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-ethereal-user
SMTP_PASS=your-ethereal-pass
```

#### Production: Use SendGrid, AWS SES, or similar

**SendGrid:**
```env
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_SECURE=true
SMTP_USER=apikey
SMTP_PASS=SG.your_sendgrid_api_key
```

**AWS SES:**
```env
SMTP_HOST=email-smtp.us-east-1.amazonaws.com
SMTP_PORT=587
SMTP_SECURE=true
SMTP_USER=your-ses-smtp-user
SMTP_PASS=your-ses-smtp-password
```

## Frontend Configuration

### API Configuration

**Development:**
```env
VITE_API_URL=http://localhost:3000
VITE_WS_URL=ws://localhost:3000
```

**Production:**
```env
VITE_API_URL=https://api.transmovil.com
VITE_WS_URL=wss://api.transmovil.com
```

### Map Service

Must match backend configuration:

```env
VITE_MAP_SERVICE=mapbox
VITE_MAPBOX_TOKEN=pk.your_public_token
```

or

```env
VITE_MAP_SERVICE=google
VITE_GOOGLE_MAPS_KEY=your_google_maps_key
```

### Payment Gateway

Must match backend configuration:

```env
VITE_PAYMENT_GATEWAY=stripe
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_... or pk_live_...
```

## External Services Setup

### Required Services

1. **Database**: PostgreSQL 14+
2. **Geolocation**: Mapbox OR Google Maps
3. **Payment**: Stripe OR MercadoPago
4. **Storage**: AWS S3 OR Cloudinary
5. **Email**: SendGrid, AWS SES, or similar

### Optional Services

- **Monitoring**: Sentry, New Relic
- **Analytics**: Google Analytics
- **CDN**: CloudFlare, AWS CloudFront

## Production Deployment

### Pre-Deployment Checklist

- [ ] Generate strong JWT_SECRET and SESSION_SECRET
- [ ] Use production database with backups enabled
- [ ] Configure production API keys for all services
- [ ] Set FORCE_HTTPS=true
- [ ] Set NODE_ENV=production
- [ ] Configure CORS with production domains only
- [ ] Set up SSL/TLS certificates
- [ ] Configure rate limiting appropriately
- [ ] Set up monitoring and logging
- [ ] Test all external service integrations

### Environment Variables Setup

1. **Copy production templates:**
```bash
# Backend
cp backend/.env.production.example backend/.env.production

# Frontend
cp frontend/.env.production.example frontend/.env.production
```

2. **Fill in production values** (NEVER commit these files)

3. **Deploy with environment variables:**

Most platforms support environment variables:
- **Heroku**: Use Config Vars
- **AWS**: Use Parameter Store or Secrets Manager
- **Vercel**: Use Environment Variables in dashboard
- **DigitalOcean**: Use App Platform environment variables
- **Docker**: Use .env files or docker-compose environment

### SSL/TLS Configuration

**Production MUST use HTTPS:**

1. Obtain SSL certificate:
   - Let's Encrypt (free)
   - CloudFlare (free)
   - AWS Certificate Manager (free)
   - Commercial CA

2. Configure backend:
```env
FORCE_HTTPS=true
```

3. Update frontend URLs:
```env
VITE_API_URL=https://api.transmovil.com
VITE_WS_URL=wss://api.transmovil.com
```

## Security Best Practices

### Secrets Management

1. **NEVER commit .env files** (except .example files)
2. **Use strong random secrets** (minimum 32 characters)
3. **Rotate secrets regularly** (every 90 days)
4. **Use different secrets** for each environment
5. **Store production secrets** in secure vault (AWS Secrets Manager, HashiCorp Vault)

### Access Control

1. **Limit API key permissions** to minimum required
2. **Use separate keys** for development and production
3. **Enable IP whitelisting** where possible
4. **Monitor API usage** for anomalies
5. **Revoke compromised keys** immediately

### Database Security

1. **Use strong passwords** (minimum 16 characters)
2. **Enable SSL/TLS** for database connections
3. **Restrict network access** (firewall rules)
4. **Regular backups** (automated daily)
5. **Encrypt sensitive data** at rest

### CORS Configuration

**Development:**
```env
ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000
```

**Production:**
```env
ALLOWED_ORIGINS=https://transmovil.com,https://www.transmovil.com
```

## Troubleshooting

### Common Issues

**Database connection fails:**
- Check DATABASE_URL format
- Verify database is running
- Check firewall rules
- Verify credentials

**External API errors:**
- Verify API keys are correct
- Check API key permissions
- Verify rate limits not exceeded
- Check service status pages

**CORS errors:**
- Verify ALLOWED_ORIGINS includes frontend URL
- Check protocol (http vs https)
- Verify port numbers

**WebSocket connection fails:**
- Check WS_PORT matches server
- Verify firewall allows WebSocket
- Check for proxy/load balancer configuration

## Support

For issues or questions:
- Check documentation
- Review error logs
- Contact development team
- Create support ticket

## Additional Resources

- [Prisma Documentation](https://www.prisma.io/docs)
- [Stripe Documentation](https://stripe.com/docs)
- [Mapbox Documentation](https://docs.mapbox.com/)
- [AWS S3 Documentation](https://docs.aws.amazon.com/s3/)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

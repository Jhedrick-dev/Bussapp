# TransMovil - Deployment & Verification Guide

## Overview
This document provides step-by-step instructions for deploying the TransMovil platform and verifying all integrations are working correctly.

---

## Pre-Deployment Checklist

### 1. Environment Setup
- [ ] Node.js 18+ installed
- [ ] PostgreSQL 14+ installed and running
- [ ] npm or yarn package manager installed
- [ ] Git repository cloned

### 2. External Service Accounts
- [ ] Stripe account created (https://dashboard.stripe.com)
- [ ] Mapbox account created (https://account.mapbox.com)
- [ ] Cloudinary account created (https://cloudinary.com)
- [ ] SMTP email service configured

### 3. API Keys Obtained
- [ ] Stripe Secret Key
- [ ] Stripe Publishable Key
- [ ] Stripe Webhook Secret
- [ ] Mapbox API Key
- [ ] Cloudinary credentials
- [ ] SMTP credentials

---

## Backend Deployment

### Step 1: Install Dependencies
```bash
cd backend
npm install
```

### Step 2: Configure Environment Variables
Create `.env` file in backend directory:

```bash
# Copy from example
cp .env.example .env

# Edit with your actual values
nano .env
```

**Required Variables:**
```env
DATABASE_URL=postgresql://user:password@localhost:5432/transmovil
JWT_SECRET=your-generated-secret-key
STRIPE_SECRET_KEY=sk_live_...
STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
MAPBOX_API_KEY=pk.eyJ1...
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=noreply@transmovil.com
SMTP_PASS=your-password
NODE_ENV=production
PORT=3000
FRONTEND_URL=https://yourdomain.com
```

### Step 3: Database Setup
```bash
# Generate Prisma client
npm run prisma:generate

# Run migrations
npm run prisma:migrate:deploy

# Seed initial data (optional)
npm run prisma:seed
```

### Step 4: Build Application
```bash
npm run build
```

### Step 5: Start Server
```bash
# Production mode
npm start

# Or with PM2 for process management
pm2 start dist/index.js --name transmovil-backend
```

### Step 6: Verify Backend is Running
```bash
# Health check
curl http://localhost:3000/health

# Expected response:
# {"status":"ok","message":"TransMovil API is running"}
```

---

## Frontend Deployment

### Step 1: Install Dependencies
```bash
cd frontend
npm install
```

### Step 2: Configure Environment Variables
Create `.env` file in frontend directory:

```bash
VITE_API_URL=https://api.yourdomain.com
VITE_WS_URL=wss://api.yourdomain.com
VITE_STRIPE_PUBLISHABLE_KEY=pk_live_...
VITE_MAPBOX_API_KEY=pk.eyJ1...
```

### Step 3: Build Application
```bash
npm run build
```

### Step 4: Deploy Static Files
```bash
# Copy dist folder to your web server
# Example for nginx:
cp -r dist/* /var/www/transmovil/

# Or deploy to Vercel/Netlify
vercel deploy --prod
# or
netlify deploy --prod
```

---

## External Service Configuration

### 1. Stripe Webhook Setup

**Step 1:** Go to Stripe Dashboard → Developers → Webhooks

**Step 2:** Add endpoint:
```
URL: https://api.yourdomain.com/api/payments/webhook
Events to send:
  - payment_intent.succeeded
  - payment_intent.payment_failed
  - payment_intent.canceled
```

**Step 3:** Copy webhook signing secret to `.env`:
```env
STRIPE_WEBHOOK_SECRET=whsec_...
```

**Step 4:** Test webhook:
```bash
# Install Stripe CLI
stripe listen --forward-to localhost:3000/api/payments/webhook

# Trigger test event
stripe trigger payment_intent.succeeded
```

### 2. Mapbox Configuration

**Step 1:** Go to Mapbox Account → Tokens

**Step 2:** Create new token with scopes:
- `styles:read`
- `fonts:read`
- `datasets:read`
- `geocoding:read`
- `directions:read`

**Step 3:** Add token to `.env`:
```env
MAPBOX_API_KEY=pk.eyJ1...
```

**Step 4:** Test geocoding:
```bash
curl -X POST http://localhost:3000/api/geolocation/geocode \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"address": "123 Main St, New York, NY"}'
```

### 3. Cloudinary Configuration

**Step 1:** Go to Cloudinary Dashboard → Settings

**Step 2:** Copy credentials:
```env
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=123456789012345
CLOUDINARY_API_SECRET=abcdefghijklmnopqrstuvwxyz
```

**Step 3:** Configure upload presets (optional)

### 4. Email Service Configuration

**Step 1:** Configure SMTP settings:
```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=noreply@transmovil.com
SMTP_PASS=your-app-password
```

**Step 2:** Test email sending:
```bash
# Send test email through API
curl -X POST http://localhost:3000/api/auth/forgot-password \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com"}'
```

---

## Verification Tests

### 1. User Journey Verification

#### Test 1: User Registration
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "testuser@example.com",
    "password": "Test123456",
    "name": "Test User",
    "phone": "+1234567890"
  }'

# Expected: 201 Created with user object and token
```

#### Test 2: User Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "testuser@example.com",
    "password": "Test123456"
  }'

# Expected: 200 OK with token
# Save token for subsequent requests
TOKEN="your_token_here"
```

#### Test 3: Search Services
```bash
curl -X POST http://localhost:3000/api/bookings/search \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "originAddress": "123 Main St, New York, NY",
    "destinationAddress": "456 Park Ave, New York, NY",
    "date": "2024-12-31T10:00:00Z",
    "time": "10:00",
    "vehicleType": "SEDAN"
  }'

# Expected: 200 OK with available drivers and fare estimate
```

#### Test 4: Create Booking
```bash
curl -X POST http://localhost:3000/api/bookings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "originAddress": "123 Main St, New York, NY",
    "originLat": 40.7128,
    "originLng": -74.0060,
    "destinationAddress": "456 Park Ave, New York, NY",
    "destLat": 40.7589,
    "destLng": -73.9851,
    "date": "2024-12-31T10:00:00Z",
    "time": "10:00",
    "vehicleType": "SEDAN",
    "distance": 5.2,
    "estimatedTime": 15
  }'

# Expected: 201 Created with booking object
# Save booking ID
BOOKING_ID="your_booking_id"
```

#### Test 5: Create Payment Intent
```bash
curl -X POST http://localhost:3000/api/payments/create-intent \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "bookingId": "'$BOOKING_ID'",
    "amount": 25.50
  }'

# Expected: 200 OK with clientSecret
```

### 2. Driver Journey Verification

#### Test 1: Driver Registration
```bash
curl -X POST http://localhost:3000/api/auth/register-driver \
  -H "Content-Type: application/json" \
  -d '{
    "email": "driver@example.com",
    "password": "Driver123456",
    "name": "Test Driver",
    "phone": "+1987654321",
    "licenseNumber": "DL123456789",
    "vehicleType": "SEDAN",
    "vehicleBrand": "Toyota",
    "vehicleModel": "Camry",
    "vehicleYear": 2022,
    "vehiclePlateNumber": "ABC123",
    "vehicleColor": "Blue",
    "vehicleCapacity": 4,
    "insuranceNumber": "INS123456"
  }'

# Expected: 201 Created with driver and vehicle objects
# Save driver ID
DRIVER_ID="your_driver_id"
```

#### Test 2: Driver Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "driver@example.com",
    "password": "Driver123456"
  }'

# Expected: 200 OK with token
DRIVER_TOKEN="your_driver_token"
```

#### Test 3: View Driver Profile
```bash
curl -X GET http://localhost:3000/api/drivers/profile \
  -H "Authorization: Bearer $DRIVER_TOKEN"

# Expected: 200 OK with driver profile
```

### 3. Admin Workflow Verification

#### Test 1: Admin Login
```bash
# First create admin user in database or use seed data
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@transmovil.com",
    "password": "Admin123456"
  }'

# Expected: 200 OK with token
ADMIN_TOKEN="your_admin_token"
```

#### Test 2: View Verification Queue
```bash
curl -X GET http://localhost:3000/api/admin/drivers/verification-queue \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# Expected: 200 OK with list of pending drivers
```

#### Test 3: Approve Driver
```bash
curl -X POST http://localhost:3000/api/admin/drivers/$DRIVER_ID/verify \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"approved": true}'

# Expected: 200 OK with updated driver status
```

#### Test 4: View System Stats
```bash
curl -X GET http://localhost:3000/api/admin/stats \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# Expected: 200 OK with system statistics
```

### 4. WebSocket Real-Time Features Verification

#### Test 1: WebSocket Connection
```javascript
// In browser console or Node.js script
const ws = new WebSocket('ws://localhost:3000?token=' + TOKEN);

ws.onopen = () => {
  console.log('✅ WebSocket connected');
};

ws.onmessage = (event) => {
  console.log('📨 Message received:', JSON.parse(event.data));
};

ws.onerror = (error) => {
  console.error('❌ WebSocket error:', error);
};

// Expected: Connection established, welcome message received
```

#### Test 2: Join Booking Room
```javascript
ws.send(JSON.stringify({
  type: 'join_room',
  bookingId: BOOKING_ID
}));

// Expected: room_joined confirmation message
```

#### Test 3: Location Update
```bash
# Driver sends location update
curl -X POST http://localhost:3000/api/bookings/$BOOKING_ID/location \
  -H "Authorization: Bearer $DRIVER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "latitude": 40.7300,
    "longitude": -74.0000
  }'

# Expected: User receives location update via WebSocket
```

### 5. Security Verification

#### Test 1: Unauthorized Access
```bash
curl -X GET http://localhost:3000/api/bookings/history

# Expected: 401 Unauthorized
```

#### Test 2: Invalid Token
```bash
curl -X GET http://localhost:3000/api/bookings/history \
  -H "Authorization: Bearer invalid_token"

# Expected: 401 Unauthorized
```

#### Test 3: Role-Based Access Control
```bash
# User trying to access admin endpoint
curl -X GET http://localhost:3000/api/admin/stats \
  -H "Authorization: Bearer $TOKEN"

# Expected: 403 Forbidden
```

#### Test 4: Rate Limiting
```bash
# Send 150 requests rapidly
for i in {1..150}; do
  curl -X GET http://localhost:3000/health
done

# Expected: Some requests return 429 Too Many Requests
```

---

## Performance Verification

### 1. Database Connection
```bash
# Check database connectivity
psql $DATABASE_URL -c "SELECT 1 as health;"

# Expected: Returns 1
```

### 2. Response Time Testing
```bash
# Install Apache Bench
apt-get install apache2-utils

# Test API endpoint
ab -n 1000 -c 10 http://localhost:3000/health

# Expected: Average response time < 100ms
```

### 3. WebSocket Load Testing
```bash
# Install wscat
npm install -g wscat

# Test multiple connections
for i in {1..50}; do
  wscat -c "ws://localhost:3000?token=$TOKEN" &
done

# Expected: All connections established successfully
```

---

## Monitoring Setup

### 1. Application Logs
```bash
# View logs with PM2
pm2 logs transmovil-backend

# Or with systemd
journalctl -u transmovil-backend -f
```

### 2. Database Monitoring
```sql
-- Check active connections
SELECT count(*) FROM pg_stat_activity;

-- Check slow queries
SELECT query, mean_exec_time 
FROM pg_stat_statements 
ORDER BY mean_exec_time DESC 
LIMIT 10;
```

### 3. WebSocket Monitoring
```bash
# Check active WebSocket connections
curl http://localhost:3000/api/admin/websocket/stats \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# Expected: Returns active rooms and connection counts
```

---

## Troubleshooting

### Issue: Database Connection Failed
**Solution:**
```bash
# Check PostgreSQL is running
systemctl status postgresql

# Test connection
psql $DATABASE_URL -c "SELECT 1;"

# Check DATABASE_URL format
echo $DATABASE_URL
```

### Issue: Stripe Webhook Not Working
**Solution:**
```bash
# Check webhook endpoint is accessible
curl https://api.yourdomain.com/api/payments/webhook

# Verify webhook secret in Stripe dashboard
# Check server logs for webhook errors
pm2 logs transmovil-backend | grep webhook
```

### Issue: Mapbox Geocoding Failed
**Solution:**
```bash
# Verify API key
echo $MAPBOX_API_KEY

# Test API key directly
curl "https://api.mapbox.com/geocoding/v5/mapbox.places/test.json?access_token=$MAPBOX_API_KEY"

# Check rate limits in Mapbox dashboard
```

### Issue: WebSocket Connection Refused
**Solution:**
```bash
# Check WebSocket port is open
netstat -tulpn | grep 3000

# Verify firewall rules
ufw status

# Check nginx WebSocket proxy configuration (if using nginx)
nginx -t
```

---

## Production Deployment Checklist

### Security
- [ ] HTTPS enabled with valid SSL certificate
- [ ] Environment variables secured (not in version control)
- [ ] Database credentials rotated
- [ ] API keys restricted to production domains
- [ ] CORS configured for production frontend URL
- [ ] Rate limiting enabled
- [ ] Security headers configured
- [ ] SQL injection prevention active
- [ ] XSS protection enabled

### Performance
- [ ] Database indexes created
- [ ] Caching configured (Redis recommended)
- [ ] CDN configured for static assets
- [ ] Gzip compression enabled
- [ ] Database connection pooling configured
- [ ] PM2 cluster mode enabled

### Monitoring
- [ ] Application logging configured
- [ ] Error tracking setup (Sentry recommended)
- [ ] Performance monitoring setup (New Relic/DataDog)
- [ ] Uptime monitoring configured
- [ ] Database monitoring enabled
- [ ] Alert notifications configured

### Backup
- [ ] Database backup scheduled (daily recommended)
- [ ] File storage backup configured
- [ ] Backup restoration tested
- [ ] Disaster recovery plan documented

---

## Post-Deployment Verification

### Day 1 Checks
- [ ] All API endpoints responding
- [ ] WebSocket connections working
- [ ] Payment processing functional
- [ ] Email notifications sending
- [ ] User registration working
- [ ] Driver registration working
- [ ] Admin panel accessible

### Week 1 Checks
- [ ] No critical errors in logs
- [ ] Performance metrics acceptable
- [ ] Database queries optimized
- [ ] External service integrations stable
- [ ] User feedback collected
- [ ] Bug reports addressed

### Month 1 Checks
- [ ] System stability verified
- [ ] Scaling requirements assessed
- [ ] Cost optimization reviewed
- [ ] Security audit completed
- [ ] Performance optimization implemented
- [ ] User satisfaction measured

---

## Support Contacts

**Technical Issues:**
- Backend: backend-team@transmovil.com
- Frontend: frontend-team@transmovil.com
- DevOps: devops@transmovil.com

**External Services:**
- Stripe Support: https://support.stripe.com
- Mapbox Support: https://support.mapbox.com
- Cloudinary Support: https://support.cloudinary.com

---

## Conclusion

This deployment and verification guide ensures that all components of the TransMovil platform are properly configured, integrated, and tested. Follow each step carefully and verify all tests pass before considering the deployment complete.

For ongoing maintenance and updates, refer to the INTEGRATION_GUIDE.md for detailed information about each system component.

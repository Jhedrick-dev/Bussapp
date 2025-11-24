# PostgreSQL Setup Guide for TransMovil

## Option 1: Install PostgreSQL Locally (Recommended for Development)

### Step 1: Download PostgreSQL

1. Go to: https://www.postgresql.org/download/windows/
2. Click "Download the installer"
3. Download the latest version (PostgreSQL 16 or 15)
4. Run the installer

### Step 2: Installation Settings

During installation, use these settings:
- **Port**: 5432 (default)
- **Password**: Choose a password (remember it!)
- **Locale**: Default
- **Components**: Install all (PostgreSQL Server, pgAdmin, Command Line Tools)

### Step 3: After Installation

1. Open **pgAdmin 4** (installed with PostgreSQL)
2. Connect to your local server (localhost)
3. Enter the password you set during installation

### Step 4: Create Database

In pgAdmin or using psql command:

```sql
CREATE DATABASE transmovil;
```

Or using command line:
```bash
psql -U postgres
CREATE DATABASE transmovil;
\q
```

### Step 5: Update Backend .env File

Update your `backend/.env` file with your PostgreSQL credentials:

```env
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/transmovil
```

Replace `YOUR_PASSWORD` with the password you set during installation.

### Step 6: Run Database Migrations

```bash
cd backend
npm run prisma:migrate:deploy
```

---

## Option 2: Use Docker (Alternative)

If you have Docker installed:

### Step 1: Create docker-compose.yml

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15
    container_name: transmovil-db
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: transmovil
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### Step 2: Start PostgreSQL

```bash
docker-compose up -d
```

### Step 3: Update .env

```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/transmovil
```

### Step 4: Run Migrations

```bash
cd backend
npm run prisma:migrate:deploy
```

---

## Option 3: Use Online PostgreSQL (Quick Test)

### Free PostgreSQL Hosting Services:

1. **Supabase** (Recommended)
   - Go to: https://supabase.com
   - Create free account
   - Create new project
   - Get connection string from Settings → Database
   - Update DATABASE_URL in .env

2. **ElephantSQL**
   - Go to: https://www.elephantsql.com
   - Create free account (20MB free)
   - Create new instance
   - Copy connection URL
   - Update DATABASE_URL in .env

3. **Neon**
   - Go to: https://neon.tech
   - Create free account
   - Create project
   - Copy connection string
   - Update DATABASE_URL in .env

---

## Verify Database Connection

After setting up PostgreSQL, test the connection:

```bash
cd backend
npm run prisma:generate
npm run prisma:migrate:deploy
```

If successful, you should see:
```
✅ Database migrations applied successfully
```

---

## Common Issues

### Issue: "Can't reach database server"
**Solution**: Make sure PostgreSQL service is running
- Windows: Check Services → PostgreSQL
- Or restart: `net start postgresql-x64-15`

### Issue: "Authentication failed"
**Solution**: Check your password in DATABASE_URL matches PostgreSQL password

### Issue: "Database does not exist"
**Solution**: Create the database first:
```sql
CREATE DATABASE transmovil;
```

---

## Next Steps After Setup

1. ✅ PostgreSQL installed and running
2. ✅ Database created
3. ✅ DATABASE_URL configured in .env
4. ✅ Migrations applied

Then restart your backend server:
```bash
cd backend
npm run dev
```

You should see:
```
🚀 TransMovil backend running on port 3000
```

Without database connection errors!

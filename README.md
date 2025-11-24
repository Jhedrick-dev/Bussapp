# TransMovil

Plataforma web integral para la gestión de servicios de transporte particular y escolar.

## Estructura del Proyecto

```
transmovil/
├── backend/          # Node.js + Express + Prisma API
├── frontend/         # React + Vite + TailwindCSS
└── README.md
```

## Requisitos Previos

- Node.js 18+ 
- PostgreSQL 14+
- npm o yarn

## Configuración Inicial

### Backend

```bash
cd backend
npm install
cp .env.example .env
# Editar .env con tus credenciales
npm run prisma:generate
npm run prisma:migrate
npm run dev
```

El backend estará disponible en `http://localhost:3000`

### Frontend

```bash
cd frontend
npm install
cp .env.example .env
# Editar .env con tus credenciales
npm run dev
```

El frontend estará disponible en `http://localhost:5173`

## Stack Tecnológico

### Backend
- Node.js + Express
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT Authentication
- WebSocket (ws)

### Frontend
- React 18
- Vite
- TailwindCSS
- React Router
- Lucide Icons
- Axios

### Servicios Externos
- Mapbox/Google Maps (Geolocalización)
- Stripe/MercadoPago (Pagos)
- AWS S3/Cloudinary (Almacenamiento)

## Scripts Disponibles

### Backend
- `npm run dev` - Inicia el servidor en modo desarrollo
- `npm run build` - Compila TypeScript a JavaScript
- `npm start` - Inicia el servidor en producción
- `npm run prisma:generate` - Genera el cliente de Prisma
- `npm run prisma:migrate` - Ejecuta migraciones de base de datos
- `npm run prisma:studio` - Abre Prisma Studio

### Frontend
- `npm run dev` - Inicia el servidor de desarrollo
- `npm run build` - Construye la aplicación para producción
- `npm run preview` - Previsualiza la build de producción

## Documentación

- [Requisitos](/.kiro/specs/transmovil/requirements.md)
- [Diseño](/.kiro/specs/transmovil/design.md)
- [Plan de Implementación](/.kiro/specs/transmovil/tasks.md)

## Licencia

ISC

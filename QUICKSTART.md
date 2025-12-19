# Quick Start Guide - PNW Enterprises

## 1. Installation (< 2 minutes)

### Prerequisites
- Node.js 18+
- Python 3.10+
- Git

### Setup
```bash
# Clone or extract the project
cd PNW_Enterprises_Complete

# Install dependencies
npm install

# Copy environment file
cp .env.example .env.local

# Install Python dependencies (if using backend)
pip install -r requirements.txt
```

## 2. Development Environment (< 5 minutes)

### Start Development Server
```bash
npm run dev
# Visit: http://localhost:5173
```

### Run Tests
```bash
npm run test
```

### Build for Production
```bash
npm run build
npm run preview
```

## 3. Configuration

Edit `.env.local`:
```env
VITE_API_URL=http://localhost:3000
VITE_ADMOB_CLIENT_ID=your-client-id
VITE_ENV=development
```

## 4. Deploy to Production

### Option A: Vercel (Recommended - < 3 minutes)
```bash
npm install -g vercel
vercel deploy
```

### Option B: AWS Amplify
```bash
amplify init
amplify publish
```

### Option C: Docker
```bash
docker build -t pnw-enterprises .
docker run -p 3000:3000 pnw-enterprises
```

## 5. Key URLs

- **Development**: http://localhost:5173
- **API Documentation**: /api/docs
- **Admin Dashboard**: /admin
- **User Dashboard**: /dashboard

## 6. Troubleshooting

**Port 5173 already in use?**
```bash
npm run dev -- --port 3000
```

**Dependencies not installing?**
```bash
rm -rf node_modules package-lock.json
npm install
```

**Build failing?**
```bash
npm run clean
npm install
npm run build
```

## 7. Next Steps

1. Review `docs/architecture/` for system design
2. Check `docs/api/` for API endpoints
3. Deploy using your preferred hosting
4. Monitor with analytics dashboard
5. Collect user feedback & iterate

---

**Support**: See PROJECT_MANIFEST.json for full details
**Status**: Production-ready MVP v1.0.0

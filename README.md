# URL Shortener - Local Demo

![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-12+-blue.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5.2-blue.svg)
![React](https://img.shields.io/badge/React-18-blue.svg)

A fully functional URL shortening application with real-time analytics, user authentication, and an admin dashboard. This is a **working local demo** that you can run on your machine.

> 💡 **Production deployment in progress**: See the [main repository](https://github.com/Travis-Code/url-shortener) for active development and deployment work.

## ✨ Features

- 🔗 **URL Shortening** - Create short, shareable links
- 📊 **Real-time Analytics** - Track clicks with detailed metrics
- 🔐 **User Authentication** - Secure JWT-based auth system
- 👨‍💼 **Admin Dashboard** - System-wide monitoring and management
- 🌍 **Geolocation Tracking** - Track clicks by country and city
- 🖥️ **Device Analytics** - Browser, OS, and device type tracking
- ⏰ **Link Expiration** - Optional expiration dates for URLs
- 🎨 **Modern UI** - Responsive design with Tailwind CSS

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- PostgreSQL 12+
- npm

### Installation

**1. Clone the repository:**
```bash
git clone <your-repo-url>
cd url-shortener-prototype
```

**2. Set up the database:**
```bash
createdb url_shortener
```

**3. Install dependencies:**
```bash
# Backend
cd server
npm install

# Frontend (in a new terminal)
cd client
npm install
```

**4. Configure environment variables:**

Create `server/.env`:
```env
PORT=5001
DATABASE_URL=postgresql://yourusername@localhost:5432/url_shortener
JWT_SECRET=your_super_secret_key_at_least_32_characters_long
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
BASE_URL=http://localhost:5001
```

Generate a secure JWT secret:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

**5. Seed the database (optional):**
```bash
cd server
npm run seed
```

This creates an admin user:
- Email: `admin@example.com`
- Password: `password123`

**6. Start the application:**
```bash
# Terminal 1 - Backend
cd server
npm run dev

# Terminal 2 - Frontend
cd client
npm run dev
```

**7. Access the application:**
- Frontend: http://localhost:3000
- Backend API: http://localhost:5001
- Health check: http://localhost:5001/api/health

## 📖 Usage

### Creating Short URLs

1. Sign up or log in at http://localhost:3000
2. Navigate to the Dashboard
3. Paste a long URL
4. Add optional title, description, and expiration date
5. Click "Shorten URL"
6. Share your short link!

### Viewing Analytics

- Click on any URL in your dashboard to see detailed analytics
- View total clicks, geographic data, browser/OS breakdown, and device types
- Recent clicks table shows IP, location, browser, and timestamp

### Admin Dashboard

Access at http://localhost:3000/admin (requires admin user):
- System-wide statistics
- User management (view, ban/unban)
- URL management (view, delete any URL)
- Advanced analytics with filtering

## 🏗️ Tech Stack

**Backend:**
- Node.js + Express
- TypeScript
- PostgreSQL with pg driver
- JWT authentication with bcryptjs
- geoip-lite for geolocation
- ua-parser-js for user agent parsing
- helmet for security headers
- express-rate-limit for brute force protection

**Frontend:**
- React 18 with TypeScript
- React Router v6 for navigation
- Tailwind CSS for styling
- Axios for HTTP requests
- Vite for fast development

**Testing:**
- Jest + Supertest for integration tests
- Custom smoke tests for sanity checking

## 📁 Project Structure

```
url-shortener-prototype/
├── server/              # Backend API
│   ├── src/
│   │   ├── db/         # Database setup and migrations
│   │   ├── routes/     # API endpoints
│   │   ├── middleware/ # Auth and admin middleware
│   │   ├── scripts/    # Seed and cleanup utilities
│   │   └── test/       # Integration tests
│   └── package.json
├── client/             # Frontend React app
│   ├── src/
│   │   ├── api/       # API client
│   │   ├── pages/     # Route components
│   │   ├── components/# Reusable components
│   │   └── utils/     # Auth context
│   └── package.json
└── README.md
```

## 🧪 Testing

**Run integration tests:**
```bash
cd server
npm test
```

Tests cover:
- User signup and login
- URL creation and retrieval
- Short code redirection
- Click tracking
- Analytics endpoints

**Run smoke tests:**
```bash
npm run smoke:all
```

## 📝 API Endpoints

### Authentication
- `POST /api/auth/signup` - Create new account
- `POST /api/auth/login` - Login

### URLs
- `POST /api/urls/create` - Create short URL (auth required)
- `GET /api/urls` - Get user's URLs (auth required)
- `GET /api/urls/:id/analytics` - Get URL analytics (auth required)
- `DELETE /api/urls/:id` - Delete URL (auth required)
- `GET /:shortCode` - Redirect to original URL

### Admin
- `GET /api/admin/stats` - System statistics (admin only)
- `GET /api/admin/users` - List all users (admin only)
- `GET /api/admin/urls` - List all URLs (admin only)
- `GET /api/admin/clicks` - All click analytics (admin only)
- `DELETE /api/admin/urls/:id` - Delete any URL (admin only)
- `POST /api/admin/users/:id/ban` - Ban/unban user (admin only)

### Health Check
- `GET /api/health` - API health status

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcryptjs
- Rate limiting (5 attempts per 15 minutes)
- HTTP security headers via helmet
- XSS protection with input sanitization
- Protected API routes
- Role-based access control (admin middleware)

## 🛠️ Development Scripts

**Backend:**
```bash
npm run dev      # Start development server with hot reload
npm run build    # Compile TypeScript
npm start        # Run compiled server
npm test         # Run integration tests
npm run seed     # Seed demo data
npm run cleanup  # Remove expired URLs
```

**Frontend:**
```bash
npm run dev     # Start Vite dev server
npm run build   # Build for production
npm run preview # Preview production build
```

## 🎯 Future Enhancements

- [ ] Email verification
- [ ] Password reset functionality
- [ ] Custom domain support
- [ ] QR code generation
- [ ] Bulk URL import
- [ ] API rate limiting per user
- [ ] WebSocket real-time updates
- [ ] CSV/PDF analytics export
- [ ] Social media share buttons

## 📄 License

MIT

## 👤 Author

Your Name

## 🔗 Links

- **Production Development**: [url-shortener (main repo)](https://github.com/Travis-Code/url-shortener)
- **Portfolio**: [Your Portfolio URL]
- **LinkedIn**: [Your LinkedIn]

---

**Note:** This is a local demonstration version. The production version with live deployment is under active development in the main repository.

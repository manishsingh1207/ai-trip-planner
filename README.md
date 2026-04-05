# 🌍 AI Trip Planner

An intelligent, AI-powered travel planning and booking application built with modern web technologies. Plan your perfect trip with personalized itineraries, interactive maps, and smart recommendations powered by artificial intelligence.

![Next.js](https://img.shields.io/badge/Next.js-16+-000000?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-19+-61DAFB?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5+-3178C6?style=for-the-badge&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4+-06B6D4?style=for-the-badge&logo=tailwindcss)

---

## ✨ Features

- **🤖 AI-Powered Trip Planning** - Intelligent itinerary generation based on preferences
- **📍 Interactive Maps** - Explore destinations with Mapbox integration
- **🏨 Location Discovery** - Search for attractions, restaurants, and hotels via Google Places API
- **👤 User Authentication** - Secure login and account management with Clerk
- **💾 Real-Time Data Management** - Dynamic content updates with Convex
- **🛡️ Security & Rate Limiting** - API protection with Arcjet
- **🎨 Modern UI** - Responsive design with Tailwind CSS and React components
- **⚡ High Performance** - Optimized with Next.js and TypeScript
- **📱 Mobile Friendly** - Fully responsive across all devices

---

## 🛠️ Tech Stack

### Frontend
- **Next.js 16+** - React framework for production
- **React 19+** - UI library
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework

### Backend & Services
- **Convex** - Real-time backend platform
- **Clerk** - Authentication and user management
- **Mapbox** - Interactive mapping and location services
- **Google Places API** - Location search and place details
- **Arcjet** - API security and rate limiting

### Development Tools
- **ESLint** - Code quality
- **Next.js App Router** - Modern routing
- **npm** - Package manager

---

## 📋 Prerequisites

Before you begin, make sure you have:

- **Node.js** (v18 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** - Comes with Node.js
- **Git** - [Download](https://git-scm.com/)
- GitHub account - [Sign up](https://github.com)

### API Keys & Services (Required)
- Clerk account for authentication - [Sign up](https://clerk.com)
- Convex account for backend - [Sign up](https://convex.dev)
- Mapbox API key - [Get key](https://mapbox.com)
- Google Places API key - [Get key](https://cloud.google.com/maps-platform)
- Arcjet API key - [Sign up](https://arcjet.com)

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ai-trip-planner.git
cd ai-trip-planner
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Environment Variables

Create a `.env.local` file in the root directory and add your API keys:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

# Convex Backend
NEXT_PUBLIC_CONVEX_URL=your_convex_url
CONVEX_DEPLOYMENT=your_convex_deployment

# Mapbox
NEXT_PUBLIC_MAPBOX_TOKEN=your_mapbox_token

# Google Places API
NEXT_PUBLIC_GOOGLE_PLACES_API_KEY=your_google_places_key

# Arcjet Security
ARCJET_KEY=your_arcjet_key

# App Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 4. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

### 5. Build for Production

```bash
npm run build
npm start
```

---

## 📂 Project Structure

```
ai-trip-planner/
├── app/                        # App router pages
│   ├── globals.css             # Global styles
│   ├── layout.tsx              # Root layout
│   └── page.tsx                # Home page
├── public/                     # Static assets
├── AGENTS.md                   # Agent configurations
├── CLAUDE.md                   # Claude-specific docs
├── eslint.config.mjs           # ESLint configuration
├── next-env.d.ts               # Next.js TypeScript declarations
├── next.config.ts              # Next.js configuration
├── package.json                # Project dependencies
├── postcss.config.mjs          # PostCSS configuration
├── README.md                   # This file
└── tsconfig.json               # TypeScript configuration
```

---

## 🔧 Configuration

### Convex Setup

1. Initialize Convex in your project:
```bash
npx convex dev
```

2. Follow the prompts to link your Convex project

3. Add schema and functions as needed

### Clerk Setup

1. Create a Clerk application at [dashboard.clerk.com](https://dashboard.clerk.com)
2. Add your API keys to `.env.local`
3. Wrap your app with `<ClerkProvider>` in `layout.tsx`

### Mapbox Configuration

1. Get your access token from Mapbox dashboard
2. Add to `.env.local` as `NEXT_PUBLIC_MAPBOX_TOKEN`
3. Use in components via `mapboxgl.accessToken`

### Google Places API

1. Enable Google Places API in Google Cloud Console
2. Create an API key with Places API enabled
3. Add to `.env.local` as `NEXT_PUBLIC_GOOGLE_PLACES_API_KEY`

---

## 📦 Available Scripts

```bash
# Development
npm run dev          # Start development server at http://localhost:3000

# Build & Production
npm run build        # Build for production
npm start            # Start production server

# Code Quality
npm run lint         # Run ESLint

# Convex
npx convex dev       # Start Convex development
npx convex deploy    # Deploy to Convex production
```

---

## 🌐 Deployment

### Deploy on Vercel (Recommended)

1. Push your code to GitHub
2. Go to [Vercel.com](https://vercel.com)
3. Click "New Project" and select your repository
4. Add environment variables in Vercel dashboard
5. Deploy with one click!

**Vercel deployment includes:**
- Automatic builds from git commits
- Preview deployments for PRs
- Edge Functions support
- Automatic HTTPS

### Deploy on Other Platforms

**Netlify:**
```bash
npm run build
# Deploy the .next folder to Netlify
```

**Docker (Self-Hosted):**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm ci
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

---

## 📚 Learning Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Convex Documentation](https://docs.convex.dev)
- [Clerk Documentation](https://clerk.com/docs)
- [Mapbox Documentation](https://docs.mapbox.com)
- [Google Places API](https://developers.google.com/maps/documentation/places)

---

## 🤝 Contributing

Contributions are welcome! Here's how to contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 💬 Support

Have questions or need help? 

- Open an [Issue](https://github.com/YOUR_USERNAME/ai-trip-planner/issues)
- Check out [Discussions](https://github.com/YOUR_USERNAME/ai-trip-planner/discussions)
- Contact via email: support@aitripplanner.com

---

## 🙏 Acknowledgments

- Built with [Next.js](https://nextjs.org)
- Maps powered by [Mapbox](https://mapbox.com)
- Places data from [Google Places API](https://developers.google.com/maps/documentation/places)
- Authentication by [Clerk](https://clerk.com)
- Backend from [Convex](https://convex.dev)
- Security by [Arcjet](https://arcjet.com)

---

## 📊 Project Status

🚀 **Currently in Development** - Features being added and improved

---

**Made with ❤️ by the AI Trip Planner Team**

Visit our live demo: [Coming Soon] 🌍✈️

# Awais Dev - Enterprise-Level MERN Stack Portfolio

A complete, production-ready, ultra-premium developer portfolio website designed for Muhammad Awais, Senior MERN Stack Developer. Styled to meet Vercel, Apple, and Linear aesthetics.

---

## 🚀 Key Architectural Advantages

### 1. Zero-Localhost Dynamic Ingress ("sabsa important local host 3000 nahi rakhna")
To comply with standard hosting containers and reverse proxies, **no local loopback addresses (`localhost:3000`) are hardcoded in client network requests**. All communications to the Express backend utilize relative router pathways (`/api/*`). This makes the application deployable on any dynamic port behind an Nginx layer or Cloud Run without breaking CORS or fetch contexts!

### 2. Dual-Engine DB Fail-Safe Persistence
The system incorporates an intelligent DB helper. If a `MONGODB_URI` environment string is absent or unreachable, the system automatically falls back to a highly reliable local JSON flat-file database (`db.json`) on the server. This allows the application to run out-of-the-box in development and pre-compile environments without throwing runtime DB connection crashes!

### 3. Native Security Guards
Rather than relying on heavy native node dependencies which trigger compilation errors in container environments, our server is protected by custom-designed security layers:
- **Anti-Sniff & Clickjack Headers**: Forces secure frame structures and strictly blocks cross-domain visual injection.
- **Sliding-Window Rate Limiter**: Limits visitor traffic to 100 API queries per minute to protect endpoints from overload.
- **Encrypted Token Signatures**: Verifies administrator authentication using Node's cryptographic hash algorithms.

### 4. Advanced Secure CV Viewer
A custom resume viewer (`src/components/ResumeViewer.tsx`) has been crafted to prevent content theft. It implements:
- Disabling the standard right-click context menu.
- Blocking keyboard shortcuts for page-saving or printing (`Ctrl+S`, `Ctrl+P`, `Ctrl+U`).
- CSS Media styles that hide the resume entirely if a physical print dialog is initiated.
- Custom dynamic floating watermarks ("Awais Dev") rendered on the background layer.
- Automatic viewing logs tracking.

---

## 🛠️ Installation Guide

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Local Setup
1. Clone the project or extract the ZIP bundle.
2. Install the pre-configured project dependencies:
   ```bash
   npm install
   ```
3. Copy the environment template:
   ```bash
   cp .env.example .env
   ```
4. Start the full-stack development environment:
   ```bash
   npm run dev
   ```
The Vite development server and Express API endpoints will be served jointly at `http://localhost:3000`.

---

## 📦 Deployment Guide

### Option A: Server + Frontend Joint Deployment (Recommended for Render)
Deploy the full-stack app as a single service on Render:
1. Create a new **Web Service** on Render and connect your GitHub repository.
2. Select the **Node** runtime.
3. Set the following Build and Start commands:
   - **Build Command**: `npm run build`
   - **Start Command**: `npm run start`
4. Declare your environment secrets in the Render dashboard:
   - `ADMIN_USERNAME`: Customizable admin name.
   - `ADMIN_PASSWORD`: Customizable security password.
   - `JWT_SECRET`: Random encryption seed.
   - `SMTP_USER` / `SMTP_PASS` / `SMTP_HOST` / `SMTP_PORT`: (Optional) NodeMailer credentials for email dispatch on Contact form submission.

### Option B: Split Server + Frontend Deployment (Vercel + Render)
If you prefer hosting the React frontend on Vercel and the Express API on Render:
1. Push the repository to GitHub.
2. **Frontend on Vercel**:
   - Connect the repo to Vercel.
   - Set the build output directory to `dist`.
   - Vercel automatically deploys the single-page application.
3. **Backend on Render**:
   - Set the environment variable `NODE_ENV=production`.
   - The Express API server handles all `/api/*` CRUD actions.

---

## 🗂️ Professional Folder Structure

```
├── .env.example             # Documented secret keys template
├── db.json                  # Fallback local database file (Generated on run)
├── index.html               # Vite index template
├── metadata.json            # Application name and metadata descriptors
├── package.json             # Build commands and full dependencies list
├── server.ts                # Express server + API endpoints + Vite middleware
├── src
│   ├── App.tsx              # Application core routes, layouts, and cursor glow
│   ├── data.ts              # Default fallback skills, services, projects
│   ├── index.css            # Global CSS with Inter & JetBrains google fonts
│   ├── main.tsx             # React rendering mount
│   ├── types.ts             # TypeScript interface definitions
│   └── components           # Fully modular presentation widgets
│       ├── About.tsx        # Story, milestones, and achievements
│       ├── AdminDashboard.tsx# Secure login and administrative panels
│       ├── Blog.tsx         # Searchable journals and live discussions
│       ├── Certificates.tsx # Responsive credentials and zoom view lightbox
│       ├── Contact.tsx      # Contact form and validation
│       ├── Footer.tsx       # Copyright information and legal links
│       ├── Hero.tsx         # Typing greetings, statistics, CTAs
│       ├── Navbar.tsx       # Responsive dropdown nav links
│       ├── NotFound.tsx     # Tech-styled 404 handler
│       ├── PrivacyPolicy.tsx# Legal privacy terms
│       ├── Projects.tsx     # Project grid, galleries, and zip downloaders
│       ├── ResumeViewer.tsx # Watermarked secure resume viewer
│       └── Testimonials.tsx # Client feedback slider
```

---

## 🔐 Credentials Default Values
To log in immediately to the administrator panel, access `http://localhost:3000/admin` and use:
- **Username**: `awais`
- **Password**: `awais123`

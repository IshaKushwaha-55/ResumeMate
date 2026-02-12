# 🎯 Resumate - AI-Powered Resume Builder

<div align="center">

![Resumate Logo](https://img.shields.io/badge/Resumate-Resume%20Builder-blue?style=for-the-badge)

**Create professional resumes in minutes with AI assistance**

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js->=16.0.0-brightgreen?style=flat-square&logo=node.js)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19.1.1-blue?style=flat-square&logo=react)](https://react.dev/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-orange?style=flat-square&logo=mysql)](https://www.mysql.com/)

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [API](#-api-documentation) • [Contributing](#-contributing)

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [API Documentation](#-api-documentation)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🚀 About

**Resumate** is a modern, AI-powered resume builder that helps job seekers create professional, ATS-friendly resumes with ease. Built with a focus on user experience, accessibility, and design, Resumate offers multiple templates, real-time preview, AI assistance, and seamless export options.

### Why Resumate?

- ✨ **AI-Powered Suggestions**: Get smart recommendations for content improvement
- 🎨 **Multiple Templates**: Choose from Professional, Creative, and Minimal designs
- 📱 **Responsive Design**: Works seamlessly across all devices
- 🔒 **Secure Authentication**: JWT-based authentication with OTP verification
- 📊 **Analytics Dashboard**: Track your resume views and downloads
- 💾 **Offline Support**: Progressive Web App with offline capabilities
- 🎯 **ATS-Friendly**: Generate resumes optimized for Applicant Tracking Systems

---

## ✨ Features

### Core Features

- **🔐 User Authentication**
  - Sign up with email verification
  - Secure login with JWT tokens
  - Password reset via OTP
  - Rate limiting for security

- **📝 Resume Builder**
  - Intuitive step-by-step form
  - Real-time preview
  - Auto-save functionality
  - Multiple sections: Personal Info, Experience, Education, Skills, Projects, Achievements

- **🤖 AI Assistant**
  - Content suggestions
  - Grammar and style improvements
  - Keyword optimization
  - Industry-specific recommendations

- **🎨 Template Selection**
  - Professional Template
  - Creative Template
  - Minimal Template
  - Custom styling options

- **💾 Export Options**
  - PDF download
  - PNG image export
  - High-quality rendering
  - Print-friendly formats

- **📊 Dashboard**
  - Resume management
  - Analytics and insights
  - Profile settings
  - Version history

### Additional Features

- 🌙 Dark/Light theme toggle
- 📱 Progressive Web App (PWA)
- 🌐 Offline functionality
- 🔔 Real-time notifications
- 🎯 SEO optimized
- ♿ Accessibility compliant

---

## 🛠️ Tech Stack

### Frontend

| Technology | Description |
|------------|-------------|
| **React 19** | UI library for building interactive interfaces |
| **Vite** | Fast build tool and development server |
| **React Router DOM** | Client-side routing |
| **Framer Motion** | Animation library |
| **HTML2Canvas** | Screenshot generation |
| **jsPDF** | PDF generation |
| **React Icons** | Icon library |

### Backend

| Technology | Description |
|------------|-------------|
| **Node.js** | JavaScript runtime |
| **Express.js** | Web application framework |
| **MySQL** | Relational database |
| **JWT** | Authentication tokens |
| **bcryptjs** | Password hashing |
| **Nodemailer** | Email service |
| **Multer** | File upload handling |
| **PDFKit** | Server-side PDF generation |

### Security & Middleware

- **Helmet** - Security headers
- **CORS** - Cross-origin resource sharing
- **Express Rate Limit** - API rate limiting
- **Express Validator** - Input validation
- **Cookie Parser** - Cookie handling

---

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16.0.0 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** - Package manager
- **MySQL** (v8.0 or higher) - [Download](https://www.mysql.com/downloads/)
- **Git** - Version control

---

## 🔧 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/resumate.git
cd resumate
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env with your configuration
# (See Environment Variables section below)

# Start the backend server
npm run dev
```

The backend server will run on `http://localhost:5000`

### 3. Frontend Setup

```bash
# Navigate to frontend directory (from root)
cd Frontend

# Install dependencies
npm install

# Start the development server
npm run dev
```

The frontend will run on `http://localhost:5173`

### 4. Database Setup

```bash
# Login to MySQL
mysql -u root -p

# Create database
CREATE DATABASE resume_maker;

# The application will automatically create tables on first run
```

---

## 🔐 Environment Variables

### Backend (.env)

Create a `.env` file in the `backend` directory:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=resume_maker
DB_PORT=3306

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key_here
JWT_EXPIRE=7d
JWT_COOKIE_EXPIRE=7

# Email Configuration (Nodemailer)
EMAIL_SERVICE=gmail
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_specific_password
EMAIL_FROM=Resumate <noreply@resumate.com>

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:5173

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

### Frontend (.env.local)

Create a `.env.local` file in the `Frontend` directory:

```env
# API Configuration
VITE_API_URL=http://localhost:5000/api

# Gemini AI API Key (for AI Assistant)
VITE_GEMINI_API_KEY=your_gemini_api_key_here

# App Configuration
VITE_APP_NAME=Resumate
VITE_APP_VERSION=1.0.0
```

---

## 🚀 Usage

### Creating a Resume

1. **Sign Up/Login**
   - Create an account or login with existing credentials
   - Verify your email via OTP

2. **Access Resume Builder**
   - Click "Create New Resume" from the dashboard
   - Or navigate to the builder from the homepage

3. **Fill in Your Information**
   - **Personal Info**: Name, contact details, professional summary
   - **Experience**: Add your work history with descriptions
   - **Education**: Include your academic background
   - **Skills**: List your technical and soft skills
   - **Projects**: Showcase your projects and achievements

4. **Use AI Assistant** (Optional)
   - Get content suggestions for each section
   - Improve grammar and style
   - Optimize for ATS keywords

5. **Choose a Template**
   - Preview different template styles
   - Select the one that fits your needs

6. **Export Your Resume**
   - Download as PDF
   - Save as PNG image
   - Print directly

### Managing Resumes

- View all your resumes in the **Dashboard**
- Edit existing resumes
- Duplicate resumes for different positions
- Track resume analytics
- Delete old versions

---

## 📁 Project Structure

```
Resumate/
├── backend/                    # Backend API
│   ├── config/
│   │   └── db.js              # Database configuration
│   ├── controllers/           # Route controllers
│   │   ├── authController.js  # Authentication logic
│   │   └── resumeController.js # Resume CRUD operations
│   ├── middleware/            # Custom middleware
│   │   └── authMiddleware.js  # JWT verification
│   ├── models/                # Database models
│   │   ├── User.js            # User model
│   │   └── Resume.js          # Resume model
│   ├── routes/                # API routes
│   │   ├── authRoutes.js      # Auth endpoints
│   │   └── resumeRoutes.js    # Resume endpoints
│   ├── utils/                 # Utility functions
│   │   └── sendEmail.js       # Email service
│   ├── .env                   # Environment variables
│   ├── package.json           # Backend dependencies
│   └── server.js              # Entry point
│
├── Frontend/                   # React frontend
│   ├── public/                # Static assets
│   │   ├── icons/             # PWA icons
│   │   ├── manifest.json      # PWA manifest
│   │   ├── service-worker.js  # Service worker
│   │   └── offline.html       # Offline page
│   ├── src/
│   │   ├── assets/            # Images, fonts, etc.
│   │   ├── components/        # Reusable components
│   │   │   ├── Navbar.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── Features.jsx
│   │   │   └── ...
│   │   ├── context/           # React Context
│   │   │   ├── AuthContext.jsx
│   │   │   └── ThemeContext.jsx
│   │   ├── pages/             # Page components
│   │   │   ├── HomePage.jsx
│   │   │   ├── auth/          # Authentication pages
│   │   │   ├── builder/       # Resume builder
│   │   │   └── dashboard/     # User dashboard
│   │   ├── utils/             # Utility functions
│   │   │   ├── api.js         # API service
│   │   │   ├── geminiAI.js    # AI integration
│   │   │   └── ...
│   │   ├── App.jsx            # Main app component
│   │   ├── main.jsx           # Entry point
│   │   └── index.css          # Global styles
│   ├── .env.local             # Frontend environment variables
│   ├── package.json           # Frontend dependencies
│   └── vite.config.js         # Vite configuration
│
└── README.md                   # This file
```

---

## 📡 API Documentation

### Authentication Endpoints

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

#### Verify OTP
```http
POST /api/auth/verify-otp
Content-Type: application/json

{
  "email": "john@example.com",
  "otp": "123456"
}
```

#### Forgot Password
```http
POST /api/auth/forgot-password
Content-Type: application/json

{
  "email": "john@example.com"
}
```

#### Reset Password
```http
POST /api/auth/reset-password
Content-Type: application/json

{
  "email": "john@example.com",
  "otp": "123456",
  "newPassword": "NewSecurePass123"
}
```

#### Logout
```http
POST /api/auth/logout
Authorization: Bearer {token}
```

### Resume Endpoints

#### Create Resume
```http
POST /api/resumes
Authorization: Bearer {token}
Content-Type: application/json

{
  "data": {
    "personalInfo": { ... },
    "experience": [ ... ],
    "education": [ ... ],
    "skills": [ ... ],
    "projects": [ ... ]
  },
  "template": "professional"
}
```

#### Get All Resumes
```http
GET /api/resumes
Authorization: Bearer {token}
```

#### Get Resume by ID
```http
GET /api/resumes/:id
Authorization: Bearer {token}
```

#### Update Resume
```http
PUT /api/resumes/:id
Authorization: Bearer {token}
Content-Type: application/json

{
  "data": { ... },
  "template": "creative"
}
```

#### Delete Resume
```http
DELETE /api/resumes/:id
Authorization: Bearer {token}
```

#### Export Resume as PDF
```http
GET /api/resumes/:id/export/pdf
Authorization: Bearer {token}
```

---

## 🎨 Screenshots

### Homepage
![Homepage](https://via.placeholder.com/800x450.png?text=Homepage+Screenshot)

### Resume Builder
![Resume Builder](https://via.placeholder.com/800x450.png?text=Resume+Builder+Screenshot)

### Dashboard
![Dashboard](https://via.placeholder.com/800x450.png?text=Dashboard+Screenshot)

### Templates
![Templates](https://via.placeholder.com/800x450.png?text=Templates+Screenshot)

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

### How to Contribute

1. **Fork the Project**
   ```bash
   git clone https://github.com/yourusername/resumate.git
   ```

2. **Create your Feature Branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```

3. **Commit your Changes**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```

4. **Push to the Branch**
   ```bash
   git push origin feature/AmazingFeature
   ```

5. **Open a Pull Request**

### Coding Standards

- Follow ESLint configuration
- Write meaningful commit messages
- Add comments for complex logic
- Update documentation as needed
- Write tests for new features

### Reporting Bugs

If you find a bug, please create an issue with:
- Clear title and description
- Steps to reproduce
- Expected vs actual behavior
- Screenshots (if applicable)
- Environment details

---

## 🧪 Testing

```bash
# Run backend tests
cd backend
npm test

# Run frontend tests
cd Frontend
npm test

# Run all tests
npm run test:all
```

---

## 📈 Roadmap

- [x] Core resume builder functionality
- [x] User authentication system
- [x] Multiple templates
- [x] PDF export
- [x] AI assistance integration
- [ ] More template options
- [ ] Resume sharing functionality
- [ ] Collaborative editing
- [ ] Mobile app (React Native)
- [ ] LinkedIn import
- [ ] Cover letter builder
- [ ] Interview preparation tools
- [ ] Job application tracker

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 💬 Contact

**Project Maintainer**: Resume Maker Team

- 📧 Email: support@resumate.com
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/resumate/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/yourusername/resumate/discussions)

---

## 🙏 Acknowledgments

- [React](https://react.dev/) - UI Library
- [Express](https://expressjs.com/) - Backend Framework
- [MySQL](https://www.mysql.com/) - Database
- [Vite](https://vitejs.dev/) - Build Tool
- [Framer Motion](https://www.framer.com/motion/) - Animations
- [React Icons](https://react-icons.github.io/react-icons/) - Icons
- [Google Gemini AI](https://ai.google.dev/) - AI Integration

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=yourusername/resumate&type=Date)](https://star-history.com/#yourusername/resumate&Date)

---

<div align="center">

**[⬆ Back to Top](#-resumate---ai-powered-resume-builder)**

Made with ❤️ by the Resumate Team

</div>

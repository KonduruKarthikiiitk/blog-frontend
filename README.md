# Blog Frontend

A modern React frontend for a blog platform featuring AI-powered content generation using Google's Gemini API, built with Material-UI and Tailwind CSS.

## 🚀 Project Overview

This is the frontend application for a full-stack blog platform that allows users to create, edit, and manage blog posts with the help of AI. The frontend is built with React and communicates with a separate backend API.

### ✨ Features

- **User Authentication**: Secure login/register system with JWT tokens
- **Blog Management**: Create, edit, delete, and view blog posts
- **AI Integration**: Generate titles, content, and improve posts using Gemini AI
- **Rich Text Editor**: Create formatted blog posts with HTML support
- **Responsive Design**: Modern UI that works on all devices
- **Real-time Updates**: Live content updates and notifications
- **User Profiles**: Personal user dashboards and statistics

### 🛠️ Tech Stack

**Frontend:**

- React 18
- Material-UI (MUI) v5
- Redux Toolkit for state management
- React Router v6 for navigation
- Axios for API calls
- Tailwind CSS for styling
- React Quill for rich text editing
- React Hook Form for form management
- Framer Motion for animations
- React Helmet Async for SEO
- React Query for data fetching

**AI Integration:**

- Google Gemini AI API (@google/generative-ai)
- Content generation and improvement

**Development Tools:**

- CRACO for Create React App customization
- PostCSS and Autoprefixer
- Hot reloading with React Hot Toast

**Deployment:**

- **Frontend**: Vercel (Static Site)
- **Backend**: Separate repository - [Backend Repository](https://github.com/KonduruKarthikiiitk/blogs-backend)
- **Database**: MongoDB Atlas

## 📁 Project Structure

### Frontend Repository (This Repository)

```
blog-frontend/
├── public/                # Static assets
│   ├── index.html
│   └── manifest.json
├── src/
│   ├── components/        # Reusable UI components
│   │   ├── auth/         # Authentication components
│   │   └── layout/       # Layout components
│   ├── contexts/         # React contexts
│   ├── pages/            # Page components
│   ├── services/         # API services
│   ├── store/            # Redux store
│   │   └── slices/       # Redux slices
│   ├── App.js            # Main App component
│   ├── index.js          # Entry point
│   └── index.css         # Global styles
├── build/                # Production build
├── craco.config.js       # CRACO configuration
├── tailwind.config.js    # Tailwind CSS config
├── postcss.config.js     # PostCSS config
├── vercel.json          # Vercel deployment config
└── package.json         # Dependencies and scripts
```

### Backend Repository

**Repository**: [https://github.com/KonduruKarthikiiitk/blogs-backend](https://github.com/KonduruKarthikiiitk/blogs-backend)

```
blogs-backend/
├── models/               # MongoDB models
├── routes/               # API routes
├── middleware/           # Custom middleware
├── server.js             # Main server file
├── render.yaml           # Backend deployment config
└── package.json          # Backend dependencies
```

## 🚀 Quick Start

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Backend API running (see Backend Repository)
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/KonduruKarthikiiitk/blog-frontend.git
cd blog-frontend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Setup

Create a `.env` file in the root directory:

```bash
# Frontend Environment Variables
REACT_APP_API_URL=http://localhost:5000
REACT_APP_GEMINI_API_KEY=your_gemini_api_key_here
```

**Note**: Make sure your backend API is running on the specified URL. See the [Backend Repository](https://github.com/KonduruKarthikiiitk/blogs-backend) for backend setup instructions.

### 4. Start Development Server

```bash
npm start
```

The frontend will run on http://localhost:3000

### 5. Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000/api (if running locally)
- **Production API**: https://blogs-backend-ktdg.onrender.com/api

## 🌐 Deployment

### Deploy to Vercel

#### Frontend Deployment

1. **Connect Repository to Vercel**:

   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Click **"New Project"**
   - Connect your GitHub repository
   - Select the `blog-frontend` repository

2. **Set Environment Variables** in Vercel Dashboard:

   - `REACT_APP_API_URL=https://blogs-backend-ktdg.onrender.com`
   - `REACT_APP_GEMINI_API_KEY=your_gemini_api_key`

3. **Deploy**:
   - Vercel will automatically detect it's a React app
   - The build command will be `npm run build`
   - The output directory will be `build`

#### Backend Deployment

1. **Deploy Backend**:

   - Go to [Backend Repository](https://github.com/KonduruKarthikiiitk/blogs-backend)
   - Follow the deployment instructions in the backend README

2. **Set Environment Variables** in Render Dashboard:
   - `NODE_ENV=production`
   - `JWT_SECRET=your_production_jwt_secret`
   - `MONGODB_URI=your_mongodb_atlas_uri`
   - `GEMINI_API_KEY=your_gemini_api_key`
   - `FRONTEND_URL=https://your-frontend-domain.vercel.app`

### Database Setup

1. **Create MongoDB Atlas Account**
2. **Create a new cluster**
3. **Create database user**
4. **Whitelist IP addresses** (0.0.0.0/0 for all IPs)
5. **Get connection string** and add to `MONGODB_URI`

## 📚 API Endpoints

**Base URL**: `https://blogs-backend-ktdg.onrender.com`

### Authentication

- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user profile

### Posts

- `GET /api/posts` - Get all posts
- `GET /api/posts/:id` - Get single post
- `POST /api/posts` - Create new post
- `PUT /api/posts/:id` - Update post
- `DELETE /api/posts/:id` - Delete post

### Users

- `GET /api/users/:id` - Get user profile
- `PUT /api/users/:id` - Update user profile
- `GET /api/users/stats/overview` - Get user statistics

### Health Check

- `GET /api/health` - API health status
- `GET /api/test` - Simple test endpoint

## 🎨 Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in development mode using CRACO.
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

### `npm run build`

Builds the app for production to the `build` folder.
The build is optimized and minified for the best performance.

### `npm run serve`

Serves the production build locally using the `serve` package.
Useful for testing the production build before deployment.

### `npm test`

Launches the test runner in interactive watch mode.

## 🤖 AI Features

The platform integrates with Google's Gemini AI to provide:

- **Title Generation**: AI suggests engaging titles for your content
- **Content Creation**: Generate full blog posts from topics and keywords
- **Content Improvement**: Enhance existing content for better readability
- **Content Outline**: Create structured outlines for your posts

## 🛡️ Security Features

- JWT-based authentication
- Password hashing with bcrypt
- CORS protection
- Rate limiting
- Input validation
- Helmet security headers

## 📱 Responsive Design

The platform is fully responsive and works on:

- Desktop computers
- Tablets
- Mobile phones
- All modern browsers

## 🛠️ Development Tools & Configuration

### CRACO Configuration

This project uses CRACO (Create React App Configuration Override) to customize the default Create React App configuration:

- **Tailwind CSS**: Integrated with PostCSS for utility-first styling
- **Custom Build Process**: Optimized build configuration
- **Development Server**: Enhanced development experience

### Tailwind CSS Setup

The project is configured with Tailwind CSS for utility-first styling:

- **Configuration**: `tailwind.config.js` for custom theme and plugins
- **PostCSS**: `postcss.config.js` for CSS processing
- **Integration**: Works seamlessly with Material-UI components

### Vercel Configuration

Deployment is configured via `vercel.json`:

- **Build Settings**: Optimized for React applications
- **Environment Variables**: Configured for production deployment
- **Routing**: SPA routing configuration

## 🚀 Performance Optimizations

- **Code Splitting**: Automatic code splitting with React Router
- **Lazy Loading**: Components loaded on demand
- **Bundle Optimization**: Minified and optimized production builds
- **Image Optimization**: Optimized asset loading
- **SEO**: Built-in SEO components and meta tag management

## 🔧 Development Workflow

1. **Local Development**: `npm start` for development server
2. **Testing**: `npm test` for running tests
3. **Building**: `npm run build` for production build
4. **Preview**: `npm run serve` for local production preview
5. **Deployment**: Automatic deployment via Vercel

## 📝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

**Happy Blogging! 🎉**

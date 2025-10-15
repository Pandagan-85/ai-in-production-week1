# AI in Production - Ed Donner Course

This repository contains my work and projects from the **AI in Production** (Week 1) course by Ed Donner.

## About the Course

[Generative and Agentic AI in Production](https://www.udemy.com/course/generative-and-agentic-ai-in-production/) is a comprehensive course that teaches how to build and deploy AI-powered applications in real-world scenarios. The course covers practical implementation strategies, best practices, and hands-on projects.

### Course Information

- **Instructor**: [Edward Donner](https://edwarddonner.com/)
- **Course**: [Generative and Agentic AI in Production (Udemy)](https://www.udemy.com/course/generative-and-agentic-ai-in-production/)
- **Focus**: Building production-ready AI applications
- **Format**: Weekly modules with hands-on projects

## 🚀 Current Project: Business Idea Generator SaaS

An AI-powered SaaS application that generates innovative business ideas using OpenAI's GPT models. The app features user authentication, subscription management, and real-time AI streaming responses.

### Features

- ✅ Real-time AI idea generation with streaming responses
- ✅ User authentication with Clerk
- ✅ Subscription management and billing
- ✅ Modern, responsive UI with Tailwind CSS
- ✅ Backend API with FastAPI
- ✅ Deployed on Vercel

## Progress

### Week 1: Building a Production SaaS

**Current Status**: Day 3 Complete - Authentication & Subscriptions Implemented

#### Completed

**Day 1: Instant Gratification - Production Deployment**
- ✅ Part 1: Setup FastAPI and deploy to Vercel in minutes
- ✅ Part 2: Integrate OpenAI API with environment variables

**Day 2: Full-Stack SaaS Application**
- ✅ Create Next.js project with TypeScript and Tailwind CSS
- ✅ Build FastAPI backend with streaming responses
- ✅ Implement Server-Sent Events (SSE) for real-time AI streaming
- ✅ Add React Markdown rendering with proper styling
- ✅ Professional UI with gradient backgrounds and glassmorphism

**Day 3: User Authentication & Subscriptions**
- ✅ Part 1: Clerk authentication with multiple providers (Google, GitHub, Email)
- ✅ JWT token verification on backend
- ✅ Protected routes and landing page
- ✅ Part 2: Subscription management with Clerk Billing
- ✅ Pricing table and payment processing
- ✅ User profile management

#### Key Features Implemented

- Real-time AI idea generation with streaming
- Multi-provider authentication (Google, GitHub, Email, Apple)
- Subscription-based access control
- JWT-secured API endpoints
- Modern, responsive UI with dark mode support
- Professional landing page with CTAs
- User dashboard with profile management

## Technologies & Tools

### Frontend
- **Next.js** - React framework with Pages Router
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework
- **Clerk** - Authentication and user management
- **React Markdown** - Rendering AI-generated content

### Backend
- **FastAPI** - Modern Python web framework
- **OpenAI API** - GPT-4 models (gpt-5-nano) for idea generation
- **Server-Sent Events (SSE)** - Real-time streaming responses
- **fastapi-clerk-auth** - JWT verification and authentication

### Authentication & Payments
- **Clerk** - User authentication and management
- **Clerk Billing** - Subscription management and payment processing
- **JWT** - Secure token-based authentication

### Deployment & Infrastructure
- **Vercel** - Full-stack hosting (frontend + serverless Python functions)
- **Environment Variables** - Secure API key management

## About Me

I'm currently learning how to build production-ready AI applications through this course. Feel free to explore the code and reach out if you have questions or suggestions!

## Resources

- [Generative and Agentic AI in Production - Udemy Course](https://www.udemy.com/course/generative-and-agentic-ai-in-production/)
- [Edward Donner's Website](https://edwarddonner.com/)

## Project Structure

```
saas/
├── pages/              # Next.js pages
│   ├── index.tsx      # Landing page
│   ├── product.tsx    # Protected product page
│   └── api/           # API routes
├── api/               # FastAPI backend
├── week1/             # Course materials and notes
└── styles/            # Global styles
```

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.9+
- OpenAI API key
- Clerk account

### Installation

1. Clone the repository
```bash
git clone <your-repo-url>
cd saas
```

2. Install frontend dependencies
```bash
npm install
```

3. Install backend dependencies
```bash
pip install -r requirements.txt
```

4. Set up environment variables (see course materials for details)

5. Run the development server
```bash
npm run dev
```

---

_This is a learning repository - work in progress!_

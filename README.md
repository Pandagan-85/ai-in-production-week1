# AI in Production - Ed Donner Course

This repository contains my work and projects from the **AI in Production** (Week 1) course by Ed Donner.

## About the Course

[Generative and Agentic AI in Production](https://www.udemy.com/course/generative-and-agentic-ai-in-production/) is a comprehensive course that teaches how to build and deploy AI-powered applications in real-world scenarios. The course covers practical implementation strategies, best practices, and hands-on projects.

### Course Information

- **Instructor**: [Edward Donner](https://edwarddonner.com/)
- **Course**: [Generative and Agentic AI in Production (Udemy)](https://www.udemy.com/course/generative-and-agentic-ai-in-production/)
- **Focus**: Building production-ready AI applications
- **Format**: Weekly modules with hands-on projects

## 🚀 Current Project: Healthcare Consultation Assistant

An AI-powered healthcare application that helps doctors generate professional patient summaries, action items, and patient-friendly emails from their consultation notes. Built with enterprise-grade authentication and real-time AI streaming.

### Features

- ✅ AI-generated patient visit summaries
- ✅ Automated next steps for doctors
- ✅ Patient-friendly email drafts
- ✅ Structured consultation forms with date picker
- ✅ Real-time streaming responses
- ✅ User authentication with Clerk (Google, GitHub, Email)
- ✅ Subscription management and billing
- ✅ Modern, responsive UI with Tailwind CSS
- ✅ JWT-secured backend API with FastAPI
- ✅ Containerized with Docker for consistent deployments
- ✅ Deployed on AWS App Runner (Ireland region)

### Screenshots

<div align="center">

**Step 1: Consultation Form**
![Consultation Form](screenshots/healthcare_day_4/step_1_form.png)

**Step 2: AI-Generated Summary & Next Steps**
![Summary and Next Steps](screenshots/healthcare_day_4/step_2_summary_next_step_for_doctor.png)

**Step 3: Patient Email Draft**
![Patient Email Draft](screenshots/healthcare_day_4/step_3_draft_email.png)

</div>

## Progress

### Week 1: Building a Production SaaS

**Current Status**: Day 5 Complete - Docker & AWS Deployment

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

**Day 4: Healthcare Consultation Assistant**
- ✅ Transform app into healthcare consultation tool
- ✅ Structured form with patient name, visit date, and consultation notes
- ✅ AI-generated visit summaries for medical records
- ✅ Automated action items for doctors
- ✅ Patient-friendly email drafts
- ✅ Professional healthcare UI/UX design

**Day 5: Docker Containerization & AWS Deployment**
- ✅ Containerize full-stack application with Docker
- ✅ Convert Next.js to static export for single-container architecture
- ✅ Create multi-stage Dockerfile (Node.js build + Python runtime)
- ✅ Set up AWS account with IAM users and budget alerts
- ✅ Deploy to AWS App Runner with auto-scaling
- ✅ Configure Amazon ECR (Elastic Container Registry)
- ✅ Implement health checks and CloudWatch monitoring
- ✅ Production deployment with HTTPS and custom domains support

#### Key Features Implemented

- Healthcare consultation note processing with AI
- Structured patient visit forms with date picker
- AI-generated medical summaries and action items
- Patient communication drafts in friendly language
- Real-time streaming responses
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
- **React Datepicker** - Date selection for consultation forms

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
- **Docker** - Containerization for consistent deployments across environments
- **AWS App Runner** - Serverless container hosting with auto-scaling
- **Amazon ECR** - Container registry for Docker images
- **AWS CloudWatch** - Application monitoring and logging
- **AWS IAM** - Identity and access management
- **Vercel** - Alternative deployment (frontend + serverless Python functions)
- **Environment Variables** - Secure API key management

## About Me

I'm currently learning how to build production-ready AI applications through this course. Feel free to explore the code and reach out if you have questions or suggestions!

## Resources

- [Generative and Agentic AI in Production - Udemy Course](https://www.udemy.com/course/generative-and-agentic-ai-in-production/)
- [Edward Donner's Website](https://edwarddonner.com/)

## Deployment Options

This project supports two deployment architectures, each with its own advantages:

### 🚀 AWS App Runner (Current - Production-Ready)

**Architecture:**
- Single Docker container serving both frontend (static Next.js export) and backend (FastAPI)
- Deployed on AWS App Runner in **Europe (Ireland) - eu-west-1**
- Auto-scaling from 0.25 vCPU / 0.5 GB RAM
- HTTPS enabled by default with AWS-managed certificates

**Why Ireland for Italian users?**
- ✅ **Best for learning/testing**: Most stable AWS region in Europe with extensive documentation
- ✅ **Cost-effective**: Slightly lower costs than Paris/Frankfurt
- ✅ **Feature-complete**: All AWS services available first in Ireland
- ✅ **Good latency**: ~40-60ms from Italy (imperceptible difference for web apps)
- ✅ **Community support**: Largest AWS community in Europe

**For production Italian apps**: Consider **Europe (Paris) - eu-west-3**
- 📍 Closest to Italy (~700km vs 1,800km)
- ⚡ Better latency (~25-35ms from Italy)
- 🇪🇺 Data stays in continental EU
- 💰 Slightly higher costs (+5-10%)

**Costs**: ~$5-7/month for minimal configuration (can pause when not in use)

**Pros:**
- Full control over infrastructure
- Professional containerized deployment
- Easy to migrate to other cloud providers
- Production-grade monitoring with CloudWatch
- Suitable for enterprise environments

**Cons:**
- More complex initial setup
- Manual deployments (or requires CI/CD setup)
- Ongoing AWS costs

---

### ⚡ Vercel (Alternative - Serverless)

**Architecture:**
- Next.js frontend on Vercel Edge Network
- FastAPI backend as Vercel Serverless Functions
- Automatic deployments from Git

**Pros:**
- Zero-config deployment
- Automatic HTTPS and CDN
- Git-based workflow
- Free hobby tier
- Global edge network

**Cons:**
- Vendor lock-in
- Limited backend execution time (10s on free tier)
- Less control over infrastructure

---

## Project Structure

```
saas/
├── pages/              # Next.js pages (static export for AWS)
│   ├── index.tsx      # Landing page
│   ├── product.tsx    # Protected product page
│   └── _app.tsx       # App wrapper with Clerk provider
├── api/               # FastAPI backend
│   ├── index.py       # Vercel-compatible API
│   └── server.py      # AWS/Docker server (serves static files + API)
├── week1/             # Course materials and notes
├── screenshots/       # Application screenshots
├── styles/            # Global styles
├── Dockerfile         # Multi-stage Docker build
├── .dockerignore      # Docker build exclusions
├── requirements.txt   # Python dependencies
├── package.json       # Node.js dependencies
└── next.config.ts     # Next.js configuration (static export enabled)
```

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.9+
- Docker Desktop (for containerized deployment)
- OpenAI API key
- Clerk account
- AWS account (for AWS deployment)

### Local Development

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

4. Set up environment variables
Create a `.env.local` file with:
```bash
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CLERK_JWKS_URL=https://...
OPENAI_API_KEY=sk-proj-...
```

5. Run with Docker (recommended)
```bash
# Build the image
docker build \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="your_key" \
  -t consultation-app .

# Run the container
docker run -p 8000:8000 --env-file .env.local consultation-app
```

6. Or run development servers separately
```bash
# Frontend
npm run dev

# Backend (in another terminal)
cd api && uvicorn index:app --reload
```

### AWS Deployment

1. Install AWS CLI and configure credentials
```bash
aws configure
```

2. Create ECR repository and push image
```bash
# Authenticate Docker with ECR
aws ecr get-login-password --region eu-west-1 | \
  docker login --username AWS --password-stdin <account-id>.dkr.ecr.eu-west-1.amazonaws.com

# Build for production
docker build --platform linux/amd64 \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="your_key" \
  -t consultation-app .

# Tag and push
docker tag consultation-app:latest <account-id>.dkr.ecr.eu-west-1.amazonaws.com/consultation-app:latest
docker push <account-id>.dkr.ecr.eu-west-1.amazonaws.com/consultation-app:latest
```

3. Create App Runner service via AWS Console
   - Select ECR image
   - Configure environment variables
   - Set port to 8000
   - Enable health check at `/health`

See [week1/day5.md](week1/day5.md) for detailed deployment instructions.

---

_This is a learning repository - work in progress!_

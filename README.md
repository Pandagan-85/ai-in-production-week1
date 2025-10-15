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
- ✅ Deployed on Vercel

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

**Day 4: Healthcare Consultation Assistant**
- ✅ Transform app into healthcare consultation tool
- ✅ Structured form with patient name, visit date, and consultation notes
- ✅ AI-generated visit summaries for medical records
- ✅ Automated action items for doctors
- ✅ Patient-friendly email drafts
- ✅ Professional healthcare UI/UX design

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

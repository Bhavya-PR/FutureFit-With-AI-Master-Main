# FutureFit AI

An AI-powered career coaching platform built with Next.js 15.

## Features
- AI Career Dashboard with industry insights
- Interview Preparation with AI-generated quizzes
- Smart Resume Builder with ATS scoring
- AI Cover Letter Generator
- User Onboarding with industry selection

## Tech Stack
- **Framework**: Next.js 15
- **Auth**: Clerk
- **Database**: PostgreSQL + Prisma ORM
- **AI**: Google Gemini
- **Background Jobs**: Inngest
- **UI**: Radix UI + Tailwind CSS

## Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL database
- Clerk account
- Google AI API key

### Installation

```bash
# Clone the repository
git clone https://github.com/Bhavya-PR/FutureFit-With-AI.git

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local

# Run database migrations
npx prisma migrate dev

# Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Environment Variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
| `CLERK_SECRET_KEY` | Clerk secret key |
| `GEMINI_API_KEY` | Google Gemini API key |
| `INNGEST_EVENT_KEY` | Inngest event key |
| `INNGEST_SIGNING_KEY` | Inngest signing key |

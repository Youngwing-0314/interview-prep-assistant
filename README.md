# AI Interview Prep Assistant

A tool that helps me prepare for technical interviews: log LeetCode practice, and use AI to find weak topics, recommend the next problem, and ask mock-interview follow-up questions.

## Features
- Practice log: problem name, topic, difficulty, time spent, where I got stuck
- AI analysis: find weak topics and generate a report
- Next-problem recommendations + progress charts
- Mock interviews: AI asks follow-up questions about my solution

## Tech stack
- **Backend: FastAPI (Python)**: Python has the best AI/ML libraries, and FastAPI is lighter than Django while still giving automatic API docs and request validation.
- **Database: PostgreSQL**: the data is relational (users → attempts → problems → topics) and I need queries like "accuracy per topic". SQLite is a single local file and doesn't suit a hosted, multi-user app.
- **Frontend: React**: the most widely used frontend library, with good charting libraries for progress charts.
- **Auth: Supabase**: handles sign-up, login, and password security so I don't write security-critical code myself; free tier.
- **CI: GitHub Actions**: built into GitHub where the code already lives, and free for public repos.
- **Deployment: Render (backend) + Vercel (frontend)**: free tiers and automatic deploys from GitHub, with much less setup than AWS.

## Milestones (~12 weeks, 2-week sprints)
1. Foundations: tech stack, design doc, project skeleton
2. Data & backend: CRUD, database tables, unit tests
3. AI integration: mistake analysis, weak-topic report
4. Recommendations and progress charts
5. Mock interviews: AI follow-up questions
6. Launch: deployment, README, demo video

## Development workflow
- Tasks are tracked on Tracker under epic TRACKER-89
- Branch names: TRACKER-<number>-short-description
- Every change goes through a PR and is merged after mentor review

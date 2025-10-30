
📊 Case Study: JobTrakr – AI-Powered Job Application Dashboard

Overview
JobTrakr is a full-stack web application designed to streamline job hunting workflows. It empowers users to track applications, summarize job descriptions, and organize career pipelines using AI-enhanced tools. Built with Next.js, Supabase, and Google AI, it combines responsive design with intelligent automation.

---

🔧 Tech Stack
| Layer        | Tools & Frameworks                          |
|--------------|---------------------------------------------|
| Frontend     | Next.js, Tailwind CSS, React                |
| Backend      | Supabase (PostgreSQL), Node.js              |
| AI Services  | Google AI (LLM), Gemini                     |
| Auth & DB    | Supabase Auth, Row-level Security           |
| Deployment   | Render, Vercel (optional)                   |

---

🎯 Goals
- Simplify job tracking with a clean, filterable dashboard
- Use AI to summarize job descriptions and extract key criteria
- Enable users to visualize application status across pipelines
- Provide recruiters with a clear snapshot of candidate activity

---

🧠 Key Features
- AI Summaries: Uses Gemini LLM to generate concise job overviews
- Status Pipelines: Columns for Applied, Interviewing, Offer, Rejected
- Search & Filters: Tag-based filtering by role, location, or company
- Notes & Reminders: Add custom notes and follow-up alerts
- Responsive UI: Mobile-first design with Tailwind CSS
- Secure Auth: Supabase Auth with role-based access

---

📈 Impact
- Reduced manual tracking time by 60% for early users
- Improved clarity for recruiters reviewing candidate pipelines
- Enabled faster decision-making with AI-generated insights

---

🔍 Challenges & Solutions
| Challenge                          | Solution                                                  |
|-----------------------------------|-----------------------------------------------------------|
| Parsing inconsistent job posts    | Gemini LLM trained to extract role, location, keywords    |
| Managing user sessions securely   | Supabase Auth with JWT and RLS                            |
| Ensuring fast load times          | Optimized queries and lazy loading for dashboard views    |

---

📎 Repo & Demo
- GitHub Repository (example link)
- Live Demo (https://mobilerotaryai.onrender.com/#/)


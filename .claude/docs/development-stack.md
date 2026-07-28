# Development Stack & Architecture

> Template — replace every placeholder below with your project's actual choices.
> Claude reads this to understand what it is building on. Keep it accurate and short.

**Project Overview:** _One or two sentences: what this product is and who it is for._

## Core Tech Stack

### **Frontend**
* **Framework:** _e.g. Next.js 16 (App Router, React 19)_
* **UI/UX:** _e.g. shadcn/ui + Tailwind CSS_

### **Backend**
* **Language:** _e.g. Python 3.13 / Node.js 22_
* **Framework:** _e.g. FastAPI / Express / Next.js API routes_
* **Package Manager:** _e.g. uv / pnpm_
* **Authentication:** _e.g. Better Auth, Clerk, custom JWT_
* **Database Toolkit:** _e.g. SQLAlchemy (Async) + Pydantic v2 / Prisma / Drizzle_

### **Infrastructure**
* **Database:** _e.g. PostgreSQL (Supabase / Neon / RDS)_
* **Real-time:** _e.g. Supabase Realtime, WebSockets, or N/A_
* **Storage:** _e.g. Supabase Storage, S3, or N/A_

---

## Containerization & Workflow
* **Environment:** _how dependencies and runtime versions are managed_
* **Docker:** _which services are containerized, and how_
* **Hosting:** _e.g. Vercel (frontend) and Railway (backend)_

---

## Non-Negotiables

_List the constraints Claude must never violate — e.g. "all DB access goes through the
repository layer", "no secrets in client components", "every endpoint needs an auth check"._

# Technical Test – Community Feature with Vercel Deployment

**Estimated Time:** 4–5 hours  
**Database:** MongoDB  
**Skills:** Full-Stack Development, MongoDB, Basic Moderation, Deployment

---

## Project Overview

Add a **community discussion system** to the existing project with **basic moderation features** and deploy the application to **Vercel**.

**Live App:** https://tradex.pumapulse.org/  
**GitHub Repository:** _(provided separately)_

The focus of this task is **working functionality, clean structure, and successful deployment**, not advanced features.

---

## Backend (≈ 90 minutes)

### 1. Database
- Connect to MongoDB
- Install and configure **mongoose**

### 2. Models

#### Discussion
- `title` (required)
- `content` (required)
- `category` (required: `Strategy`, `Risk Management`, `Education`, `News`)
- `userId`
- `userName`
- `likes` (default: `0`)
- `views` (default: `0`)
- `isBanned` (default: `false`)
- `createdAt`

#### Reply
- `discussionId`
- `userId`
- `userName`
- `content` (required)
- `createdAt`

---

### 3. API Endpoints

#### User
- `GET /api/discussions` — list all active (not banned) discussions
- `GET /api/discussions/:id` — get a single discussion with replies
- `POST /api/discussions` — create a discussion (**auth required**)
- `POST /api/discussions/:id/replies` — add a reply (**auth required**)

#### Admin
- `POST /api/admin/discussions/:id/ban` — ban a discussion
- `POST /api/admin/discussions/:id/unban` — unban a discussion

---

## Frontend (≈ 90 minutes)

### 1. Community Page (`/community`)
- Display discussions:
  - title
  - content preview
  - author
  - category
  - likes
  - views
  - created time
- Search discussions by title
- Filter discussions by category
- Create discussion modal (POST to API)

---

### 2. Discussion Detail Page (`/discussion/:id`)
- Display full discussion content
- Display replies
- Add reply form

---

## Admin Panel (≈ 60 minutes)

### Moderation Page (`/admin/moderation`)
- List all discussions (active + banned)
- Show discussion status: **Active / Banned**
- Ban / Unban buttons
- Protect route using `user.role === 'admin'`

---

## Deployment (≈ 30–45 minutes)

- Deploy frontend (and backend if applicable) to **Vercel**
- Provide **live link** in README or SOLUTION.md
- Include **environment variable setup instructions**
- Ensure deployed app works:
  - login
  - create discussion
  - view discussions & replies
  - admin ban/unban

---

## Simplified Requirements

### Must Build
- MongoDB connection
- 2 Mongoose models
- 6 API endpoints
- Community page
- Create discussion
- Discussion detail page
- Admin moderation panel
- Ban / Unban functionality
- Vercel deployment

### Skip
- Report system
- User banning
- Keyword detection
- Likes functionality
- Rich text editor
- Pagination
- Real-time updates

---

## Deliverables

### Backend
- Models
- Controllers
- Middleware
- Routes
- `index.js`

### Frontend
- `Community` page
- `DiscussionDetail` page
- `AdminModeration` page
- API utilities

### Documentation
- `SOLUTION.md` including:
  - setup instructions
  - testing steps
  - admin account setup
  - Vercel live link
  - time spent

---

## Testing

### User
- View discussions
- Create discussion
- View discussion detail
- Add replies
- Search and filter discussions

### Admin
- Manually set `role = 'admin'`
- Ban / Unban discussions
- Verify hidden / visible behavior

### Deployment
- Live Vercel app accessible
- All features working in production

---

## Evaluation Criteria

- **Backend (35%)** — MongoDB setup, schemas, API design, validation
- **Frontend (35%)** — data display, forms, replies, clean UI
- **Admin Features (15%)** — moderation panel, route protection
- **Deployment (15%)** — working live app, environment setup, documentation

---

## Submission

- GitHub repository
- Include `SOLUTION.md`

---

**Good luck! Focus on functionality, deployment, and simplicity.**

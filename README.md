# HackathonHQ

A full-stack platform for running hackathons: events, teams, project submissions and judging, with a community space for participants.

Used at a university hackathon with about 10 teams and 50 participants.

## Features

- Event creation and management, with sponsors and announcements
- Team creation and event registration
- Project submissions, judge feedback, winners and leaderboard
- Community posts, direct messages and notifications
- Organizer and judge roles, user reports and account moderation

## Tech stack

- **Frontend:** Next.js, React, Tailwind CSS
- **Backend:** Django, Django REST Framework, JWT authentication, SQLite
- **Testing:** Selenium end-to-end script

## Run locally

**Backend**

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

**Frontend**

```bash
cd frontend
npm install
echo "NEXT_PUBLIC_API_URL=http://127.0.0.1:8000/api/" > .env.local
npm run dev
```

The app runs at `http://localhost:3000`.

**Roles** (register the user first, then from `backend`):

```bash
python manage.py make_organizer <username>
python manage.py make_judge <username>
```

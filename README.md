# PomoTrack

PomoTrack is a productivity web app for planning your week and tracking time spent on anything and everything. Track timed and untimed focus sessions against the plans made for that week. 

**Live site:** https://pomotracker-two.vercel.app

**Status:** in progress. The login page is live. Accounts, the database, and additional functionality are next. 

## Built with

Next.js, React and TypeScript, deployed on Vercel. 

PostgreSQL is planned.

## Planned database tables

Each task and session belongs to one user. 

| `task` | `session` |
|---|---|
| id | id |
| user | user | 
| name | task | 
| planned day | start time|
| estimated pomodoros | end time |
| done | type (focus or break) |

## Run it locally

1. `npm install`
2. `npm run dev` 
3. Open http://localhost:3000


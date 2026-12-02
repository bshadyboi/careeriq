# CareerIQ

Personal job search and application tracker. Live site: https://careeriq-amber.vercel.app

## Run locally

Use Node.js 22 and `npx vercel dev` from this directory to run the frontend and `/api/jobs` endpoint together.

## Data sources

Jobicy, selected Greenhouse and Lever employer boards. Optional server-side environment variables: `ADZUNA_APP_ID`, `ADZUNA_APP_KEY`, `USAJOBS_KEY`, `USAJOBS_EMAIL`. Keep credentials in Vercel environment variables, never in Git.

Application history, resume and saved jobs currently live in browser local storage. Cloud accounts and email synchronization are not configured.

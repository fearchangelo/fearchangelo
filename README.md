# Hi, I'm Felipe 👋

Software engineer in Vancouver, BC, with 15+ years building and running systems across AWS, Azure and on-premises environments. These days most of my time goes into product engineering and applied AI.

## What I'm building

### 🧩 Pixel Epidemy: [play it live](https://d2aakn1vwas6fx.cloudfront.net)

A flood-fill puzzle game from 2011, rebuilt in TypeScript, with **real-time multiplayer races** and a **Daily Puzzle with a global leaderboard**.

- Up to 4 players race on the same board and watch each other's boards update live. Anyone with the link can spectate.
- The server replays every play with the same rules code the browser runs, so a score can't be faked.
- Fully serverless on AWS (CDK): API Gateway WebSockets, Lambda, DynamoDB single-table with TTL, S3 + CloudFront. It costs close to nothing when idle.

### 🏛️ Practical Philosophy Network: [app.practicalphilosophy.club](https://app.practicalphilosophy.club)

A community app for the Practical Philosophy meetup groups, a mix of group chat and Meetup-style events. It's live on the web and [Google Play](https://play.google.com/store/apps/details?id=club.practicalphilosophy.app), with iOS in review, and covers 84 groups in 35 countries.

- Meetings with RSVPs, waitlists and check-in; per-group chat; weekly topics; push notifications; admin analytics; 7 languages.
- TypeScript end to end: React + Vite, Capacitor for mobile, Lambda + API Gateway + Cognito + DynamoDB + EventBridge Scheduler, all in AWS CDK, with Playwright end-to-end tests.

## Toolbox

TypeScript · Node.js · React · AWS (CDK, Lambda, API Gateway, DynamoDB, Cognito, CloudFront) · Azure · Python · LLM apps and agents

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/farchangelo/)

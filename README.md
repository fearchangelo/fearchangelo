# Hi, I'm Felipe 👋

Software engineer in Vancouver, BC, with 15+ years building and running systems across AWS, Azure and on-premises environments. These days most of my time goes into product engineering and applied AI.

## What I'm building

### 🏛️ Practical Philosophy Network: [app.practicalphilosophy.club](https://app.practicalphilosophy.club) · [code](https://github.com/fearchangelo/arc-philosophy)

A community app for the Practical Philosophy meetup groups, a mix of group chat and Meetup-style events. It's live on the web and [Google Play](https://play.google.com/store/apps/details?id=club.practicalphilosophy.app), with iOS in review, and covers 84 groups in 35 countries.

- Meetings with RSVPs, waitlists and check-in; per-group chat; weekly topics; push notifications; admin analytics; 7 languages.
- TypeScript end to end: React + Vite, Capacitor for mobile, Lambda + API Gateway + Cognito + DynamoDB + EventBridge Scheduler, all in AWS CDK, with Playwright end-to-end tests.

### 🃏 MTG Draft Advisor: [try it live](https://d2aubwsgt42jh4.cloudfront.net) · [code](https://github.com/fearchangelo/mtg-draft-advisor)

Contextual pick advice for Magic: The Gathering drafts. Instead of a fixed pick order, it scores each card against your picks so far, the colors your neighbours are leaving open and what your deck still needs.

- Built from 33,878 drafts and 180,708 games of 17lands public data, and evaluated on held-out drafts: it matches strong players' picks 47.5% of the time, against 41.0% for the consensus pick order.
- Claude (on Amazon Bedrock) explains each suggestion in plain words, from the advisor's own numbers.
- Practice against seven bots, then play your deck in an 8-player tournament run by the Forge rules engine on Lambda, with turn-by-turn replays.
- Serverless on AWS (CDK): CloudFront + S3, API Gateway, Node and Java 21 Lambdas, DynamoDB, Bedrock, with per-visitor and site-wide caps on spend.

### 🧩 Pixel Epidemy: [play it live](https://d2aakn1vwas6fx.cloudfront.net) · [code](https://github.com/fearchangelo/pixel-epidemy)

A flood-fill puzzle game from 2011, rebuilt in TypeScript, with **real-time multiplayer races** and a **Daily Puzzle with a global leaderboard**.

- Up to 4 players race on the same board and watch each other's boards update live. Anyone with the link can spectate.
- The server replays every play with the same rules code the browser runs, so a score can't be faked.
- Fully serverless on AWS (CDK): API Gateway WebSockets, Lambda, DynamoDB single-table with TTL, S3 + CloudFront. It costs close to nothing when idle.

## Toolbox

TypeScript · Node.js · React · Java · AWS (CDK, Lambda, API Gateway, DynamoDB, Cognito, CloudFront, Bedrock) · Azure · Python · LLM apps and agents

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/farchangelo/)

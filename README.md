<img src="assets/header.svg" alt="Cyber showcase. Security mini games for a live event." width="100%">

Interactive security games for our booth at the Southwestern Ontario Cyber Talent Showcase (SWOCTS) in May 2025. The aim was to make topics like password security and hidden data fun for people without a technical background.

## What visitors could try

| Activity | What it teaches |
| :-- | :-- |
| Password challenge | How long a password would take to crack |
| "Who am I?" | How much a username reveals across websites |
| Photo metadata | What a photo says about where and how it was taken |
| Hidden messages | How text can be hidden inside an image |
| Quizzes | Common attacks and hashing |

## Built with

Next.js, React, TypeScript and Tailwind CSS. The tools run on a separate [FastAPI backend](https://github.com/Jaideep0/cyber-demo-backend).

## Run it

```bash
git clone https://github.com/Jaideep0/cyber-security-event.git
cd cyber-security-event
npm install --legacy-peer-deps
```

Create a file called `.env.local` that points to the backend:

```text
NEXT_PUBLIC_BACKEND_BASE_URL=http://localhost:8000
```

Then start it and open http://localhost:3000:

```bash
npm run dev
```

The quizzes work without the backend. The other tools need it running.

## Who built it

A team of three. [See everyone who contributed.](https://github.com/Jaideep0/cyber-security-event/graphs/contributors) The first version of the interface was generated with [v0](https://v0.dev), and the team built the tools and games on top of it.

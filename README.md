# ReX

A regex tester with a built-in AI tutor. Type a pattern and a test string to see matches highlighted live, inspect capture groups, and ask an LLM to explain what the pattern does in plain English.

**Live:** [rex-gilt.vercel.app](https://rex-gilt.vercel.app)

## Features

- Live matching as you type, with `g`, `i` and `m` flags
- Match highlighting in the test string, click a match to select it
- Capture group listing per match
- Inline error messages for invalid patterns
- Warning for very large inputs where highlighting may be slow
- One-click copy of the pattern
- AI chat panel that explains the current pattern and answers follow-up questions (Groq, `llama-3.3-70b-versatile`)

## Stack

- Next.js 15 (Pages Router), React 19, TypeScript
- Tailwind CSS v4
- Groq Chat Completions API via a Next.js API route (`/api/chat`)

## Run locally

```bash
npm install
echo "GROQ_API_KEY=your_key" > .env.local
npm run dev     # http://localhost:3000
```

The regex tester works without an API key. Only the AI panel needs `GROQ_API_KEY`.

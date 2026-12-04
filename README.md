<a href="https://chat.vercel.ai/">
  <img alt="Next.js 14 and App Router-ready AI chatbot." src="app/(chat)/opengraph-image.png">
  <h1 align="center">Chat SDK</h1>
</a>

<p align="center">
    Chat SDK is a free, open-source template built with Next.js and the AI SDK that helps you quickly build powerful chatbot applications.
</p>

<p align="center">
  <a href="https://chat-sdk.dev"><strong>Read Docs</strong></a> ·
  <a href="#features"><strong>Features</strong></a> ·
  <a href="#model-providers"><strong>Model Providers</strong></a> ·
  <a href="#deploy-your-own"><strong>Deploy Your Own</strong></a> ·
  <a href="#running-locally"><strong>Running locally</strong></a>
</p>
<br/>

## Features

- [Next.js](https://nextjs.org) App Router
  - Advanced routing for seamless navigation and performance
  - React Server Components (RSCs) and Server Actions for server-side rendering and increased performance
- [AI SDK](https://ai-sdk.dev/docs/introduction)
  - Unified API for generating text, structured objects, and tool calls with LLMs
  - Hooks for building dynamic chat and generative user interfaces
  - Supports xAI (default), OpenAI, Fireworks, and other model providers
- [shadcn/ui](https://ui.shadcn.com)
  - Styling with [Tailwind CSS](https://tailwindcss.com)
  - Component primitives from [Radix UI](https://radix-ui.com) for accessibility and flexibility
- Data Persistence
  - [Neon Serverless Postgres](https://vercel.com/marketplace/neon) for saving chat history and user data
  - [Vercel Blob](https://vercel.com/storage/blob) for efficient file storage
- [Auth.js](https://authjs.dev)
  - Simple and secure authentication

## Model Providers

This template uses the [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) to access multiple AI models through a unified interface. The default configuration includes [xAI](https://x.ai) models (`grok-2-vision-1212`, `grok-3-mini`) routed through the gateway.

### AI Gateway Authentication

**For Vercel deployments**: Authentication is handled automatically via OIDC tokens.

**For non-Vercel deployments**: You need to provide an AI Gateway API key by setting the `AI_GATEWAY_API_KEY` environment variable in your `.env.local` file.

With the [AI SDK](https://ai-sdk.dev/docs/introduction), you can also switch to direct LLM providers like [OpenAI](https://openai.com), [Anthropic](https://anthropic.com), [Cohere](https://cohere.com/), and [many more](https://ai-sdk.dev/providers/ai-sdk-providers) with just a few lines of code.

## Deploy Your Own

You can deploy your own version of the Next.js AI Chatbot to Vercel with one click:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/templates/next.js/nextjs-ai-chatbot)

## Running locally

### Prerequisites

- [Node.js](https://nodejs.org) 20.9 or later, except 21 (Next.js 16 needs 20.9+, and a dependency, `glob` 13, supports only 20 and 22+)
- pnpm 9, the version pinned by `packageManager` in [package.json](package.json): `npm install -g pnpm@9.12.3` (works on any Node.js version; Node.js 25 and later no longer include Corepack)
- A PostgreSQL 13 or later database: a local server, a Docker container or a hosted one such as [Neon](https://vercel.com/marketplace/neon). `pnpm db:migrate` creates the tables but not the database itself, so create it first (for example `createdb chatbot`)

### Environment variables

You will need to use the environment variables [defined in `.env.example`](.env.example) to run Next.js AI Chatbot, in a `.env.local` file in the repository root. `pnpm db:migrate` reads only `.env.local`, so a `.env` file alone makes it fail with `POSTGRES_URL is not defined`.

> Note: You should not commit your `.env.local` file or it will expose secrets that will allow others to control access to your various AI and authentication provider accounts.

If the project is set up on Vercel, it's recommended you use [Vercel Environment Variables](https://vercel.com/docs/projects/environment-variables) and pull them into `.env.local`:

1. Install Vercel CLI: `npm i -g vercel`
2. Link local instance with Vercel and GitHub accounts (creates `.vercel` directory): `vercel link`
3. Download your environment variables: `vercel env pull`

Without Vercel, copy the example file and fill it in yourself:

```bash
[ -f .env.local ] || cp .env.example .env.local # keeps an existing .env.local
chmod 600 .env.local # keep secrets readable only by you
```

Set `AUTH_SECRET` (generate one with `openssl rand -base64 32`) and `POSTGRES_URL` (for example `postgres://<user>:<password>@localhost:5432/chatbot`, with your own role and password). Those two are enough for the app to start and create a guest session. Delete the lines you don't fill in. The others turn on more features:

| Variable | Needed for |
| --- | --- |
| `AI_GATEWAY_API_KEY` | Model responses when not deployed on Vercel |
| `BLOB_READ_WRITE_TOKEN` | File uploads |
| `REDIS_URL` | Resumable streams, which are not wired up yet: the `resumableStream` call in `app/(chat)/api/chat/route.ts` is commented out |
| `BRAIN_ENGINE_URL`, `BRAIN_ENGINE_API_KEY` | The `searchFlights` tool, served by [brain-engine](brain-engine/) |

### Install and run

```bash
pnpm install
pnpm db:migrate # Setup database or apply latest database changes
pnpm dev
```

Your app template should now be running on [localhost:3000](http://localhost:3000).

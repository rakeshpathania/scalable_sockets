# Scalable Sockets

A real-time chat backend built to scale horizontally. Any number of Socket.io servers can run side by side: messages are fanned out to every instance through Redis Pub/Sub, then written to PostgreSQL through a Kafka pipeline so the database never sits in the hot path.

## Architecture

```
Client (Next.js) ──► Socket.io server (any instance)
                          │  publish
                          ▼
                    Redis Pub/Sub  ──► every instance emits to its connected clients
                          │
                          ▼
                    Kafka producer ──► Kafka consumer ──► PostgreSQL (Prisma)
```

- **Socket.io** handles client connections on each server instance.
- **Redis Pub/Sub** (ioredis) broadcasts each message to all instances, so users connected to different servers still see each other's messages.
- **Kafka** (kafkajs) buffers writes. A consumer persists messages to PostgreSQL with Prisma, and pauses for 60 seconds and resumes if the database write fails, so messages aren't lost under load.
- **Next.js 14** client app in a Turborepo monorepo with shared TypeScript and ESLint config.

## Tech stack

TypeScript · Node.js · Socket.io · Redis (ioredis) · Kafka (kafkajs) · PostgreSQL · Prisma · Next.js · Turborepo

## Project structure

```
apps/
  server/   Socket.io + Redis + Kafka service (TypeScript)
  web/      Next.js client
  docs/     Next.js docs app
packages/
  ui/                 shared React components
  eslint-config/      shared lint rules
  typescript-config/  shared tsconfig
```

## Running locally

1. Install dependencies: `yarn install`
2. Set `DATABASE_URL` for PostgreSQL and run `npx prisma migrate dev` in `apps/server`.
3. Add your Redis and Kafka connection details in `apps/server/src/services/socket.ts` and `kafka.ts` (or move them to environment variables).
4. Start everything: `yarn dev`

The server listens on `PORT` (default 8000).

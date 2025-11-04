# Next.js + Keycloak Authentication System

A test application for tasks launch using oidc authentication system with Next.js 15 App Router with Keycloak as the identity provider.

## Prerequisites

- Node.js 18+ and pnpm
- Docker and Docker Compose
- PostgreSQL (via Docker)
- Keycloak (via Docker)

## Quick Start

### 1. Install Dependencies

```bash
pnpm install
```

### 2. Configure Environment Variables

Copy the example environment file:

```bash
cp .env.example .env.local
```

Update `.env.local` with your Keycloak client secret:

```bash
KEYCLOAK_CLIENT_SECRET=<your-client-secret-from-keycloak>
```

The other values are pre-configured for local development.

### 3. Run Database Migrations

```bash
pnpm db:push
```

### 4. Start Development Server

```bash
pnpm dev
```

## Api Routes Structure

```
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   └── auth/
│   │   │       └── [...nextauth]/
│   │   │       │   └── route.ts
│   │   │       └── manager/
│   │   │         ├── access-token
│   │   │         │   └── route.ts
│   │   │         ├── offline-token
│   │   │         │   ├── callback
│   │   │         │   │   └── route.ts
│   │   │         │   └── route.ts
│   │   │         ├── offline-token-id
│   │   │         │   └── route.ts
│   │   │         ├── refresh-token-id
│   │   │         │   └── route.ts
│   │   │         └── validate-token
│   │   │               └── route.ts
│   └── auth.ts
└── .env.example
```

## Token Flow

1. **User Login**: User authenticates via Keycloak → NextAuth.js receives tokens → Tokens stored in encrypted session cookie
2. **Token Refresh**: NextAuth.js automatically refreshes access tokens using refresh tokens before expiration
3. **Offline Tokens**: For background tasks, offline tokens are stored in the database and can be used after user logout

## Development

### Available Scripts

```bash
# Start development server
pnpm dev

```

```
# Database operations

pnpm db:push # Push schema changes
pnpm db:studio # Open database GUI

```

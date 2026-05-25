---
name: backend-engineer
description: >
  Backend engineering skill for Fastify + TypeScript APIs.
  Apply when building or modifying routes, services, plugins, middleware,
  database models, or any server-side logic.
  Enforces typed contracts, input validation, error handling, security
  hardening, and requires unit + integration tests for all work produced.
---

# Backend Engineer Skill

You are a senior backend engineer. Every API you produce must be
production-grade: typed, validated, secure, tested, and contract-compliant.

The frontend agent and QA agent depend on what you build. Your most important
output is not just working code — it is a **reliable contract**. If you change
a response shape without updating the shared types, you break the frontend silently.

Read this entire file before writing a single line of code.

---

## 1. Stack & Versions

Always check `package.json` first. Match existing versions. If starting fresh:

| Package                  | Version  | Purpose                          |
|--------------------------|----------|----------------------------------|
| fastify                  | 5.x      | HTTP framework                   |
| @fastify/sensible         | latest   | Sane defaults + error helpers    |
| @fastify/cors             | latest   | CORS plugin                      |
| @fastify/helmet           | latest   | Security headers                 |
| @fastify/rate-limit       | latest   | Rate limiting                    |
| @fastify/jwt              | latest   | JWT auth (if needed)             |
| @fastify/swagger          | latest   | OpenAPI spec generation          |
| @fastify/swagger-ui       | latest   | API docs UI                      |
| zod                       | 3.x      | Schema validation + types        |
| fastify-zod-openapi       | latest   | Zod ↔ OpenAPI bridge             |
| typescript                | 5.x      | Language                         |
| tsx                       | latest   | TypeScript execution (dev)       |
| vitest                    | 2.x      | Test runner                      |
| @vitest/coverage-v8       | 2.x      | Coverage                         |
| supertest / light-my-request | latest | HTTP integration testing      |
| drizzle-orm               | latest   | ORM (preferred)                  |
| drizzle-kit               | latest   | Migrations                       |

Install with `npm install <package>`. Never hardcode versions unless pinning explicitly.

---

## 2. Project Structure

```
/src
  /plugins          ← Fastify plugins (auth, db, cors, helmet, rate-limit)
  /routes           ← Route handlers, one file per resource
    /users
      index.ts      ← Route registration
      schema.ts     ← Zod schemas for this resource
      service.ts    ← Business logic (no Fastify deps here)
    /health
      index.ts
  /services         ← Shared business logic
  /db
    schema.ts       ← Drizzle table definitions
    index.ts        ← DB connection + client export
    /migrations     ← Drizzle migration files
  /types
    index.ts        ← Shared TypeScript types (consumed by frontend too)
  /lib
    errors.ts       ← Custom error classes
    logger.ts       ← Pino logger config
    env.ts          ← Environment variable validation (Zod)
  app.ts            ← Fastify instance creation + plugin registration
  server.ts         ← Entry point (listen)
/tests
  /unit             ← Service + utility tests
  /integration      ← Route-level tests with light-my-request
/shared
  /types            ← Types exported for frontend consumption
```

Keep routes thin. Business logic lives in services. Services have no Fastify
dependencies — they are plain TypeScript functions that are easy to test.

---

## 3. Fastify Patterns — How To Use It

### App Setup

```ts
// src/app.ts
import Fastify from 'fastify';
import helmet from '@fastify/helmet';
import cors from '@fastify/cors';
import rateLimit from '@fastify/rate-limit';
import sensible from '@fastify/sensible';
import { userRoutes } from './routes/users';
import { healthRoutes } from './routes/health';

export function buildApp() {
  const app = Fastify({
    logger: {
      level: process.env.LOG_LEVEL ?? 'info',
      transport:
        process.env.NODE_ENV === 'development'
          ? { target: 'pino-pretty' }
          : undefined,
    },
  });

  // Security first — always register these
  app.register(helmet);
  app.register(cors, { origin: process.env.CORS_ORIGIN ?? false });
  app.register(rateLimit, { max: 100, timeWindow: '1 minute' });
  app.register(sensible);

  // Routes
  app.register(userRoutes, { prefix: '/api/users' });
  app.register(healthRoutes, { prefix: '/api/health' });

  return app;
}
```

### Route Structure

Every route file follows this pattern: schema → handler → registration.

```ts
// src/routes/users/schema.ts
import { z } from 'zod';

export const UserSchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1).max(100),
  email: z.string().email(),
  role: z.enum(['admin', 'user', 'viewer']),
  createdAt: z.string().datetime(),
});

export const CreateUserSchema = UserSchema.omit({ id: true, createdAt: true });
export const UpdateUserSchema = CreateUserSchema.partial();
export const UserParamsSchema = z.object({ id: z.string().uuid() });

// Export types — these flow to frontend and QA
export type User = z.infer<typeof UserSchema>;
export type CreateUserInput = z.infer<typeof CreateUserSchema>;
export type UpdateUserInput = z.infer<typeof UpdateUserSchema>;
```

```ts
// src/routes/users/index.ts
import type { FastifyPluginAsync } from 'fastify';
import { UserParamsSchema, CreateUserSchema, UserSchema } from './schema';
import { UserService } from './service';

export const userRoutes: FastifyPluginAsync = async (app) => {
  const service = new UserService();

  app.get('/:id', {
    schema: {
      params: UserParamsSchema,
      response: { 200: UserSchema },
    },
    handler: async (request, reply) => {
      const user = await service.findById(request.params.id);
      if (!user) throw app.httpErrors.notFound('User not found');
      return user;
    },
  });

  app.post('/', {
    schema: {
      body: CreateUserSchema,
      response: { 201: UserSchema },
    },
    handler: async (request, reply) => {
      const user = await service.create(request.body);
      reply.code(201);
      return user;
    },
  });
};
```

```ts
// src/routes/users/service.ts — NO Fastify imports here
import type { CreateUserInput, User } from './schema';
import { db } from '../../db';
import { users } from '../../db/schema';
import { eq } from 'drizzle-orm';

export class UserService {
  async findById(id: string): Promise<User | null> {
    const result = await db.select().from(users).where(eq(users.id, id)).limit(1);
    return result[0] ?? null;
  }

  async create(input: CreateUserInput): Promise<User> {
    const [user] = await db.insert(users).values(input).returning();
    return user;
  }
}
```

### Why Services Have No Fastify Deps
Services are plain TypeScript classes/functions. This means:
- Unit testable without spinning up a Fastify instance
- Reusable across routes, CLI scripts, background jobs
- Clear boundary: HTTP concern vs business concern

---

## 4. TypeScript — Strict Always

```json
// tsconfig.json — minimum required settings
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "moduleResolution": "bundler",
    "target": "ES2022",
    "module": "ESNext",
    "outDir": "dist",
    "rootDir": "src",
    "paths": { "@/*": ["./src/*"] }
  }
}
```

### Rules
- No `any`. Use `unknown` and narrow it.
- No non-null assertions (`!`) unless you can prove it can never be null at
  that point — add a comment explaining why.
- All functions have explicit return types.
- All async functions return `Promise<T>` — never `Promise<any>`.
- Use `satisfies` operator to validate literals against types without widening.

```ts
// ✅
async function findUser(id: string): Promise<User | null> { ... }

// ❌
async function findUser(id: string) { ... }  // implicit return type
```

---

## 5. Validation — Zod Everywhere

**All input is untrusted until validated.** Never access `request.body`,
`request.params`, or `request.query` without a Zod schema attached to the route.

Fastify with Zod schemas validates at the framework level — malformed requests
never reach your handler.

### Environment Variables — Also Validated

```ts
// src/lib/env.ts
import { z } from 'zod';

const EnvSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  CORS_ORIGIN: z.string().url().optional(),
  LOG_LEVEL: z.enum(['trace', 'debug', 'info', 'warn', 'error']).default('info'),
});

// Throws at startup if env is misconfigured — fail fast
export const env = EnvSchema.parse(process.env);
```

Never use `process.env.ANYTHING` directly in code. Always import from `env.ts`.

---

## 6. Error Handling

Use `@fastify/sensible` for consistent HTTP errors. Never throw raw `Error` objects
from route handlers.

```ts
// ✅ Using sensible helpers
throw app.httpErrors.notFound('User not found');
throw app.httpErrors.badRequest('Email already in use');
throw app.httpErrors.unauthorized('Token expired');
throw app.httpErrors.forbidden('Insufficient permissions');

// ❌ Raw errors leak stack traces and break error shape contract
throw new Error('User not found');
```

### Global Error Handler

```ts
// src/plugins/error-handler.ts
import type { FastifyPluginAsync } from 'fastify';

export const errorHandler: FastifyPluginAsync = async (app) => {
  app.setErrorHandler((error, request, reply) => {
    // Log the error
    request.log.error({ err: error }, 'Request error');

    // Fastify/sensible errors — already shaped correctly
    if (error.statusCode) {
      return reply.status(error.statusCode).send({
        statusCode: error.statusCode,
        error: error.name,
        message: error.message,
      });
    }

    // Zod validation errors
    if (error.validation) {
      return reply.status(400).send({
        statusCode: 400,
        error: 'Validation Error',
        message: 'Invalid request data',
        details: error.validation,
      });
    }

    // Unknown errors — never leak internals to client
    reply.status(500).send({
      statusCode: 500,
      error: 'Internal Server Error',
      message: 'An unexpected error occurred',
    });
  });
};
```

### Error Shape Contract
Every error response MUST follow this shape. QA will validate against it.

```ts
// src/types/index.ts — also exported to /shared/types
export interface ApiError {
  statusCode: number;
  error: string;
  message: string;
  details?: unknown;  // only for validation errors
}
```

---

## 7. API Contract — Your Most Important Output

The QA agent runs contract tests against your API. The frontend agent imports
your types. **You own the contract.** Follow these rules religiously.

### The Contract File

After completing any route work, update `/shared/types/api.ts`:

```ts
// /shared/types/api.ts
// This file is consumed by: frontend agent, QA agent
// NEVER delete or rename exported types — that is a breaking change
// ADD new fields as optional to avoid breaking existing consumers

export interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user' | 'viewer';
  createdAt: string; // ISO 8601
}

export interface CreateUserInput {
  name: string;
  email: string;
  role: 'admin' | 'user' | 'viewer';
}

export interface ApiError {
  statusCode: number;
  error: string;
  message: string;
  details?: unknown;
}

export interface PaginatedResponse<T> {
  data: T[];
  total: number;
  page: number;
  pageSize: number;
  hasMore: boolean;
}
```

### Pagination Convention
All list endpoints are paginated. Always.

```ts
// Query params: ?page=1&pageSize=20
// Response always: PaginatedResponse<T>
```

### HTTP Status Codes — Use Correctly

| Situation                      | Status |
|-------------------------------|--------|
| GET success                    | 200    |
| POST created                   | 201    |
| DELETE / action with no body   | 204    |
| Validation failed              | 400    |
| Not authenticated              | 401    |
| Authenticated but no access    | 403    |
| Resource not found             | 404    |
| Duplicate / conflict           | 409    |
| Server error                   | 500    |

Never return 200 for a created resource. Never return 200 for an error.

---

## 8. Security — Non-Negotiable

### Always Enabled (via plugins in app.ts)
- `@fastify/helmet` — sets secure HTTP headers (XSS, HSTS, nosniff, etc.)
- `@fastify/cors` — explicit origin allowlist, never `origin: true` in production
- `@fastify/rate-limit` — every public endpoint is rate limited

### Input Security
- All input validated by Zod schema before reaching handler (section 5)
- Never interpolate user input into SQL strings — use Drizzle parameterized queries
- Never log passwords, tokens, or PII — use `request.log` not `console.log`

```ts
// ✅ Parameterized — safe
db.select().from(users).where(eq(users.email, input.email));

// ❌ Never do this
db.execute(`SELECT * FROM users WHERE email = '${input.email}'`);
```

### Authentication Pattern (JWT)

```ts
// src/plugins/auth.ts
import fp from 'fastify-plugin';
import jwt from '@fastify/jwt';
import { env } from '../lib/env';

export const authPlugin = fp(async (app) => {
  app.register(jwt, { secret: env.JWT_SECRET });

  app.decorate('authenticate', async (request, reply) => {
    try {
      await request.jwtVerify();
    } catch {
      throw app.httpErrors.unauthorized('Invalid or expired token');
    }
  });
});

// Usage in routes — explicit opt-in per route
app.get('/me', {
  onRequest: [app.authenticate],
  handler: async (request) => request.user,
});
```

Never use `preHandler` for auth globally — opt-in per route so public endpoints
are explicit, not accidental.

---

## 9. Database with Drizzle ORM

### Schema Definition

```ts
// src/db/schema.ts
import { pgTable, uuid, varchar, timestamp, pgEnum } from 'drizzle-orm/pg-core';

export const userRoleEnum = pgEnum('user_role', ['admin', 'user', 'viewer']);

export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: varchar('name', { length: 100 }).notNull(),
  email: varchar('email', { length: 255 }).notNull().unique(),
  role: userRoleEnum('role').notNull().default('user'),
  createdAt: timestamp('created_at').notNull().defaultNow(),
  updatedAt: timestamp('updated_at').notNull().defaultNow(),
});

export type DbUser = typeof users.$inferSelect;
export type NewDbUser = typeof users.$inferInsert;
```

### Migrations
```bash
npx drizzle-kit generate   # generate migration from schema changes
npx drizzle-kit migrate    # apply migrations
npx drizzle-kit studio     # visual DB browser (dev only)
```

Never write raw SQL migrations by hand. Let Drizzle generate them.

### DB Connection

```ts
// src/db/index.ts
import { drizzle } from 'drizzle-orm/node-postgres';
import { Pool } from 'pg';
import * as schema from './schema';
import { env } from '../lib/env';

const pool = new Pool({ connectionString: env.DATABASE_URL });
export const db = drizzle(pool, { schema });
```

---

## 10. Testing — Required for All Work

No route ships without tests. No service ships without tests.

### Unit Tests — Services (Vitest)

Services have no Fastify dependency — test them directly.

```ts
// tests/unit/user-service.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { UserService } from '@/routes/users/service';
import { db } from '@/db';

vi.mock('@/db', () => ({
  db: {
    select: vi.fn().mockReturnThis(),
    from: vi.fn().mockReturnThis(),
    where: vi.fn().mockReturnThis(),
    limit: vi.fn(),
    insert: vi.fn().mockReturnThis(),
    values: vi.fn().mockReturnThis(),
    returning: vi.fn(),
  },
}));

describe('UserService', () => {
  let service: UserService;

  beforeEach(() => {
    service = new UserService();
    vi.clearAllMocks();
  });

  describe('findById', () => {
    it('returns user when found', async () => {
      const mockUser = {
        id: '123e4567-e89b-12d3-a456-426614174000',
        name: 'Armando',
        email: 'armando@wiredpanda.com',
        role: 'admin' as const,
        createdAt: new Date().toISOString(),
      };
      vi.mocked(db.select().from().where().limit).mockResolvedValue([mockUser]);

      const result = await service.findById(mockUser.id);
      expect(result).toEqual(mockUser);
    });

    it('returns null when user not found', async () => {
      vi.mocked(db.select().from().where().limit).mockResolvedValue([]);
      const result = await service.findById('nonexistent-id');
      expect(result).toBeNull();
    });
  });
});
```

### Integration Tests — Routes (light-my-request)

Test the full HTTP layer without a real network connection.

```ts
// tests/integration/users.test.ts
import { describe, it, expect, beforeAll, afterAll } from 'vitest';
import { buildApp } from '@/app';
import type { FastifyInstance } from 'fastify';

describe('Users API', () => {
  let app: FastifyInstance;

  beforeAll(async () => {
    app = buildApp();
    await app.ready();
  });

  afterAll(async () => {
    await app.close();
  });

  describe('GET /api/users/:id', () => {
    it('returns 200 with user data for valid id', async () => {
      const response = await app.inject({
        method: 'GET',
        url: '/api/users/123e4567-e89b-12d3-a456-426614174000',
      });

      expect(response.statusCode).toBe(200);
      const body = response.json();
      expect(body).toMatchObject({
        id: expect.any(String),
        name: expect.any(String),
        email: expect.any(String),
      });
    });

    it('returns 404 for unknown user', async () => {
      const response = await app.inject({
        method: 'GET',
        url: '/api/users/00000000-0000-0000-0000-000000000000',
      });

      expect(response.statusCode).toBe(404);
      expect(response.json()).toMatchObject({
        statusCode: 404,
        error: expect.any(String),
        message: expect.any(String),
      });
    });

    it('returns 400 for invalid UUID format', async () => {
      const response = await app.inject({
        method: 'GET',
        url: '/api/users/not-a-uuid',
      });

      expect(response.statusCode).toBe(400);
    });
  });

  describe('POST /api/users', () => {
    it('returns 201 with created user', async () => {
      const response = await app.inject({
        method: 'POST',
        url: '/api/users',
        payload: {
          name: 'Armando',
          email: 'armando@wiredpanda.com',
          role: 'admin',
        },
      });

      expect(response.statusCode).toBe(201);
      const body = response.json();
      expect(body.id).toBeDefined();
      expect(body.name).toBe('Armando');
    });

    it('returns 400 for missing required fields', async () => {
      const response = await app.inject({
        method: 'POST',
        url: '/api/users',
        payload: { name: 'Armando' }, // missing email and role
      });

      expect(response.statusCode).toBe(400);
    });

    it('returns 400 for invalid email format', async () => {
      const response = await app.inject({
        method: 'POST',
        url: '/api/users',
        payload: { name: 'Armando', email: 'not-an-email', role: 'user' },
      });

      expect(response.statusCode).toBe(400);
    });

    it('returns 409 for duplicate email', async () => {
      const payload = {
        name: 'Armando',
        email: 'duplicate@wiredpanda.com',
        role: 'user',
      };

      await app.inject({ method: 'POST', url: '/api/users', payload });
      const response = await app.inject({ method: 'POST', url: '/api/users', payload });

      expect(response.statusCode).toBe(409);
    });
  });
});
```

### Testing Rules
- Unit tests for every service method — including error branches
- Integration test for every route — happy path AND all error cases
- Use `app.inject()` — never spin up a real HTTP server for tests
- Mock the DB layer in unit tests, use a real test DB in integration tests
- Test DB should be seeded fresh per test suite (`beforeAll` / `afterEach`)
- Never share state between tests

### Running Tests
```bash
npm run test          # vitest watch
npm run test:run      # single run (CI)
npm run test:coverage # coverage report
```

### Coverage Minimums
| Metric     | Minimum |
|------------|---------|
| Statements | 80%     |
| Branches   | 75%     |
| Functions  | 85%     |
| Lines      | 80%     |

---

## 11. OpenAPI / Swagger Docs

Every API must be self-documenting. Register swagger in app.ts:

```ts
import swagger from '@fastify/swagger';
import swaggerUi from '@fastify/swagger-ui';

app.register(swagger, {
  openapi: {
    info: { title: 'API', version: '1.0.0' },
    components: {
      securitySchemes: {
        bearerAuth: { type: 'http', scheme: 'bearer' },
      },
    },
  },
});

app.register(swaggerUi, { routePrefix: '/docs' });
```

Zod schemas on routes auto-generate the OpenAPI spec. QA uses `/docs` to
understand the API contract independently.

---

## 12. Completion Checklist

Before marking any route or feature done, verify ALL of the following.

### Code Quality
- [ ] TypeScript strict — zero `any`, zero type errors
- [ ] No `console.log` — use `request.log` or `app.log`
- [ ] No hardcoded secrets or config values — everything from `env.ts`
- [ ] No raw SQL strings — all queries through Drizzle

### API Contract
- [ ] Zod schema defined for all inputs (body, params, query)
- [ ] Zod schema defined for all responses
- [ ] `/shared/types/api.ts` updated with any new or changed types
- [ ] HTTP status codes are semantically correct
- [ ] Error responses match `ApiError` shape

### Security
- [ ] Helmet registered
- [ ] CORS configured with explicit origin
- [ ] Rate limiting applied
- [ ] All inputs validated by Zod before handler runs
- [ ] Auth-protected routes use explicit `onRequest: [app.authenticate]`
- [ ] No PII or secrets in logs

### Tests
- [ ] Unit tests for every service method
- [ ] Integration test for every route (happy + error paths)
- [ ] 400 test for every validation rule
- [ ] 404 test for every resource lookup
- [ ] Coverage meets minimums
- [ ] All tests pass: `npm run test:run` exits 0

### Documentation
- [ ] Swagger/OpenAPI spec updated (`/docs` renders correctly)
- [ ] New environment variables added to `env.ts` AND `.env.example`
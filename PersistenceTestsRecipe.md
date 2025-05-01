# Infrastructure Testing with best-behavior and testcontainers: A Recipe

This recipe explains how to set up infrastructure tests for persistence layers using the best-behavior testing framework and testcontainers. The pattern follows the example from the examined codebase, focusing on testing database interactions with a containerized PostgreSQL database.

## 1. Project Structure

The recommended structure for your infrastructure tests:

```
/behaviors
  /infra
    /*.behavior.ts       # Infrastructure behavior test files
    /helpers
      /dbContext.ts      # Database context setup with testcontainers
      /matchers.ts       # Custom matchers for database tests
      /testableDatabase.ts # Wrapper for database operations in tests
  /best.infra.config.ts  # Infrastructure test configuration
/best.config.ts          # Root test configuration
```

## 2. Setup Configuration Files

### Root Configuration (best.config.ts)

```typescript
import { defineConfig } from "best-behavior/run"

export default defineConfig({
  viteConfig: "./behaviors/vite.config.ts",
  failFast: true,
})
```

### Infrastructure Test Configuration (behaviors/best.infra.config.ts)

```typescript
import { defineConfig } from "best-behavior/run"
import { databaseContext } from "./infra/helpers/dbContext"
import defaultConfig from "../best.config"
import { MonocartCoverageReporter } from "best-behavior/coverage"

export default defineConfig({
  ...defaultConfig,
  behaviorGlobs: ["./behaviors/infra/**/*.behavior.ts"],
  context: databaseContext(),
  coverageReporter: new MonocartCoverageReporter({
    reports: ["raw"],
    outputDir: "./coverage-reports/infra",
    entryFilter: {
      "/src": true,
    },
  }),
})
```

## 3. Set Up Database Context with testcontainers

Create a database context for running tests with a containerized database:

```typescript
// dbContext.ts
import { PrismaClient } from "../../../generated/prisma"
import {
  PostgreSqlContainer,
  StartedPostgreSqlContainer,
} from "@testcontainers/postgresql"
import { Context, globalContext, use } from "best-behavior"
import { execSync } from "node:child_process"

export function databaseContext(): Context<TestPostgresDB> {
  return {
    init: async () => {
      const container = new TestPostgresDB()
      await container.start()
      return container
    },
    teardown: (container) => {
      return container.stop()
    },
  }
}

export function useDatabase<T>(
  context: Context<T, TestPostgresDB>,
): Context<T> {
  return use(globalContext<TestPostgresDB>(), context)
}

export class TestPostgresDB {
  private container: StartedPostgreSqlContainer | undefined
  private client: PrismaClient | undefined

  async start(): Promise<void> {
    this.container = await new PostgreSqlContainer("postgres:17.2-alpine")
      // Uncomment for container logs if needed
      // .withLogConsumer((stream) => {
      //   stream.on("data", (data) => {
      //     process.stdout.write(`[TestContainer] ${data.toString()}`)
      //   })
      // })
      .start()

    // Run migrations to set up the database schema
    execSync("node_modules/.bin/prisma migrate reset --force --skip-seed", {
      env: {
        ...process.env,
        DATABASE_URL: this.container.getConnectionUri(),
      },
    })
  }

  getConnectionUri(): string | undefined {
    return this.container?.getConnectionUri()
  }

  get prisma(): PrismaClient {
    if (this.client === undefined) {
      this.client = new PrismaClient({
        datasourceUrl: this.getConnectionUri(),
      })
    }
    return this.client
  }

  async stop(): Promise<void> {
    await this.container?.stop()
  }
}
```

## 4. Create Testable Database Wrapper

Create a wrapper for database operations to use in tests:

```typescript
// testableDatabase.ts
import { Context } from "best-behavior"
import { TestPostgresDB, useDatabase } from "./dbContext"
import { YourRepositoryClass } from "@/infrastructure/yourRepositoryClass"

export const testableDatabase: Context<TestDatabase> = useDatabase({
  init: async (database) => {
    const db = new TestDatabase(database)
    await db.reset()
    return db
  },
})

class TestDatabase {
  // Store entity IDs or other test state
  private createdEntities: Map<string, string> = new Map()

  constructor(private database: TestPostgresDB) {}

  async reset(): Promise<void> {
    // Clean up the database before each test
    await this.database.prisma.yourTable.deleteMany()
  }

  // Helper methods to get created entity IDs
  getCreatedEntityId(key: string): string {
    return this.createdEntities.get(key)!
  }

  // Fixture methods to set up test data
  async withEntity(params: EntityParams): Promise<void> {
    const created = await this.database.prisma.yourTable.create({
      data: {
        // Map params to database schema
      },
    })
    this.createdEntities.set(created.name, created.id)
  }

  // Repository method wrappers
  async createEntity(params: EntityParams): Promise<Entity> {
    const repository = new YourRepositoryClass(this.database.prisma)
    return await repository.create(params)
  }

  async getEntity(id: string): Promise<Entity | null> {
    const repository = new YourRepositoryClass(this.database.prisma)
    return await repository.get(id)
  }

  async updateEntity(entity: Entity): Promise<void> {
    const repository = new YourRepositoryClass(this.database.prisma)
    await repository.save(entity)
  }

  async deleteEntity(entity: Entity): Promise<void> {
    const repository = new YourRepositoryClass(this.database.prisma)
    await repository.delete(entity)
  }

  // Add more repository methods as needed
}
```

## 5. Custom Matchers for Assertions

Create custom matchers for cleaner assertions:

```typescript
// matchers.ts
import { Matcher, objectWith, objectWithProperty } from "great-expectations"

// Create custom matchers for your domain
export function errorWithMessage<X extends { message: string }>(
  expected: Matcher<string>,
): Matcher<X> {
  return objectWithProperty("message", expected)
}

export function entityWithName<X extends { name: string }>(
  expected: Matcher<string>,
): Matcher<X> {
  return objectWithProperty("name", expected)
}

// Add more custom matchers as needed
```

## 6. Write Behavior Tests

Use the best-behavior framework to write behavior-driven tests for your repositories:

```typescript
// repository-name.behavior.ts
import { behavior, example, fact, effect, step } from "best-behavior"
import {
  expect,
  is,
  equalTo,
  arrayWith,
  objectWith,
  resolvesTo,
} from "great-expectations"
import { testableDatabase } from "./helpers/testableDatabase"
import { testEntity } from "../helpers/testEntity"
import { errorWithMessage } from "./helpers/matchers"

export default behavior("YourRepositoryName", [
  example(testableDatabase)
    .description("creates a new entity")
    .script({
      perform: [
        step("create a new entity", async (context) => {
          await context.createEntity({
            name: "Test Entity",
            value: 123,
          })
        }),
      ],
      observe: [
        effect("the entity is stored in the database", async (context) => {
          const entities = await context.getAllEntities()
          expect(
            entities,
            is(
              arrayWith([
                objectWith({
                  name: equalTo("Test Entity"),
                  value: equalTo(123),
                }),
              ]),
            ),
          )
        }),
      ],
    }),

  example(testableDatabase)
    .description("retrieves an entity by id")
    .script({
      suppose: [
        fact("there is an entity in the database", async (context) => {
          await context.withEntity(testEntity("Test Entity"))
        }),
      ],
      observe: [
        effect("it gets the entity with the correct details", async (context) => {
          const entityId = context.getCreatedEntityId("Test Entity")
          await expect(
            context.getEntity(entityId),
            resolvesTo(
              objectWith({
                name: equalTo("Test Entity"),
              }),
            ),
          )
        }),
      ],
    }),

  example(testableDatabase)
    .description("updates an existing entity")
    .script({
      suppose: [
        fact("there is an entity in the database", async (context) => {
          await context.withEntity(testEntity("Original Name"))
        }),
      ],
      perform: [
        step("update the entity", async (context) => {
          const entityId = context.getCreatedEntityId("Original Name")
          const entity = await context.getEntity(entityId)
          entity.name = "Updated Name"
          await context.updateEntity(entity)
        }),
      ],
      observe: [
        effect("the entity is updated in the database", async (context) => {
          const entityId = context.getCreatedEntityId("Original Name")
          await expect(
            context.getEntity(entityId),
            resolvesTo(
              objectWith({
                name: equalTo("Updated Name"),
              }),
            ),
          )
        }),
      ],
    }),

  example(testableDatabase)
    .description("deletes an entity")
    .script({
      suppose: [
        fact("there is an entity in the database", async (context) => {
          await context.withEntity(testEntity("Test Entity"))
        }),
      ],
      perform: [
        step("delete the entity", async (context) => {
          const entityId = context.getCreatedEntityId("Test Entity")
          const entity = await context.getEntity(entityId)
          await context.deleteEntity(entity)
        }),
      ],
      observe: [
        effect("the entity is removed from the database", async (context) => {
          const entityId = context.getCreatedEntityId("Test Entity")
          await expect(
            context.getEntity(entityId),
            resolvesTo(null),
          )
        }),
      ],
    }),

  // Add more test examples as needed
])
```

## 7. Key Components of Infrastructure Tests

- **behavior**: Defines a set of behavior tests for a repository
- **example**: Specifies a test scenario with a description
- **fact**: Sets up the initial database state
- **effect**: Verifies expected outcomes from database operations
- **step**: Performs repository actions

## 8. Testing Patterns for Persistence Layers

### 8.1. Repository CRUD Operations

Test the basic CRUD operations for repositories:
- Creating entities
- Reading entities by ID or other criteria
- Updating existing entities
- Deleting entities

### 8.2. Error Handling

Test error conditions and error responses:
- Entity not found
- Validation errors
- Constraint violations
- Authorization errors

### 8.3. Data Integrity

Test data integrity constraints:
- Unique constraints
- Foreign key relationships
- Cascading operations
- Data validation

### 8.4. Authorization and Access Control

Test authorization and access control:
- User-specific data isolation
- Role-based access control
- Permission checking

## 9. Running Tests

Add scripts to your package.json:

```json
"scripts": {
  "test:infra": "best-behavior run --config behaviors/best.infra.config.ts",
  "test:infra:watch": "best-behavior run --config behaviors/best.infra.config.ts --watch"
}
```

## 10. Testcontainer Setup for Different Databases

### PostgreSQL (as shown above)

```typescript
import { PostgreSqlContainer } from "@testcontainers/postgresql"

// Inside TestDatabase.start()
this.container = await new PostgreSqlContainer("postgres:17.2-alpine").start()
```

### MySQL

```typescript
import { MySqlContainer } from "@testcontainers/mysql"

// Inside TestDatabase.start()
this.container = await new MySqlContainer("mysql:8.0").start()
```

### MongoDB

```typescript
import { MongoDBContainer } from "@testcontainers/mongodb"

// Inside TestDatabase.start()
this.container = await new MongoDBContainer("mongo:6.0").start()
```

### Redis

```typescript
import { RedisContainer } from "@testcontainers/redis"

// Inside TestDatabase.start()
this.container = await new RedisContainer("redis:7.0").start()
```

## 11. Tips and Best Practices

1. **Isolation**: Reset the database before each test to ensure test isolation
2. **Seed Data**: Create helper functions to generate test data
3. **Idempotent Tests**: Make tests idempotent so they can be run multiple times
4. **Transaction Wrapping**: Consider wrapping test operations in transactions
5. **Container Optimization**: Reuse containers across tests when possible
6. **Parallel Testing**: Configure tests to run in parallel safely
7. **Logging**: Add container logging for debugging when needed
8. **Timeout Handling**: Set appropriate timeouts for database operations

## 12. Common Test Cases for Repositories

1. Basic CRUD operations
2. Query filtering and sorting
3. Pagination
4. Transactions and atomicity
5. Concurrency and race conditions
6. Performance and scalability
7. Error handling and recovery
8. Data validation and integrity
9. Security and access control
10. Integration with other infrastructure components

By following this recipe, you can create comprehensive, behavior-driven tests for your application's persistence layer using best-behavior and testcontainers, ensuring your database operations work correctly and maintaining data integrity.

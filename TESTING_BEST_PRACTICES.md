# NestJS Testing Best Practices Guide

A comprehensive guide to testing NestJS applications, based on patterns and practices observed in production-ready test suites. This document covers unit testing, integration testing, E2E testing, and specialized testing patterns for various NestJS components.

## Table of Contents

1. [Testing Stack and Configuration](#testing-stack-and-configuration)
2. [Project Structure and File Organization](#project-structure-and-file-organization)
3. [Unit Testing Fundamentals](#unit-testing-fundamentals)
4. [Testing Services](#testing-services)
5. [Testing Controllers](#testing-controllers)
6. [Testing Guards](#testing-guards)
7. [Testing Pipes](#testing-pipes)
8. [Testing Interceptors](#testing-interceptors)
9. [Database Testing Patterns](#database-testing-patterns)
10. [HTTP Client Testing](#http-client-testing)
11. [GraphQL Testing](#graphql-testing)
12. [CQRS Pattern Testing](#cqrs-pattern-testing)
13. [RxJS and Observable Testing](#rxjs-and-observable-testing)
14. [E2E Testing](#e2e-testing)
15. [Mocking Strategies](#mocking-strategies)
16. [Common Assertions and Patterns](#common-assertions-and-patterns)

---

## Testing Stack and Configuration

### Recommended Dependencies

```json
{
  "devDependencies": {
    "jest": "^29.4.3",
    "ts-jest": "^29.1.0",
    "@nestjs/testing": "^10.2.5",
    "supertest": "^6.3.3",
    "pactum": "^3.2.2",
    "@golevelup/ts-jest": "^0.3.3"
  }
}
```

| Package | Purpose |
|---------|---------|
| `@nestjs/testing` | NestJS test module creation and dependency injection |
| `@golevelup/ts-jest` | Type-safe mock creation with `createMock()` |
| `supertest` | HTTP assertion library for E2E testing |
| `pactum` | Declarative REST API testing |
| `jest` | Core test runner |
| `ts-jest` | TypeScript transpilation for tests |

### Jest Configuration

**Base Configuration (`jest.config.js`):**

```javascript
module.exports = {
  moduleFileExtensions: ['js', 'json', 'ts'],
  rootDir: '.',
  testEnvironment: 'node',
  testMatch: ['<rootDir>/src/**/*spec.ts'],
  transform: {
    '^.+\\.(t|j)s$': ['ts-jest', {
      tsconfig: '<rootDir>/tsconfig.app.json',
      ignoreCodes: ['TS151001'],
    }],
  },
  collectCoverage: true,
};
```

**E2E Configuration (`jest.e2e.js`):**

```javascript
const baseConfig = require('./jest.config');

module.exports = {
  ...baseConfig,
  rootDir: '..',
  testMatch: ['<rootDir>/test/**/*.e2e-spec.ts'],
  transformIgnorePatterns: ['node_modules/(?!axios)'],
};
```

---

## Project Structure and File Organization

### Recommended Structure

```
your-app/
├── src/
│   ├── app.controller.ts
│   ├── app.controller.spec.ts      # Unit tests alongside source
│   ├── app.service.ts
│   ├── app.service.spec.ts
│   └── cat/
│       ├── cat.controller.ts
│       ├── cat.controller.spec.ts
│       ├── cat.service.ts
│       ├── cat.service.spec.ts
│       ├── cat.guard.ts
│       ├── cat.guard.spec.ts
│       ├── cat.pipe.ts
│       ├── cat.pipe.spec.ts
│       ├── cat.interceptor.ts
│       └── cat.interceptor.spec.ts
└── test/
    ├── app.e2e-spec.ts             # E2E tests in separate directory
    └── jest.e2e.js
```

### Naming Conventions

- **Unit tests:** `*.spec.ts` (placed alongside source files)
- **E2E tests:** `*.e2e-spec.ts` (in `test/` directory)
- **Alternative E2E:** `*.pactum.e2e-spec.ts` (for Pactum-based tests)

---

## Unit Testing Fundamentals

### Basic Test Structure

Every unit test should follow this pattern using NestJS's `Test.createTestingModule()`:

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { CatService } from './cat.service';

describe('CatService', () => {
  let service: CatService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [CatService],
    }).compile();

    service = module.get<CatService>(CatService);
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });
});
```

### Best Practices

1. **Always test that the component is defined** - This catches DI configuration issues early
2. **Use `beforeEach`** - Create a fresh instance for each test to ensure isolation
3. **Group related tests with `describe`** - Organize tests by method or functionality
4. **Use meaningful test descriptions** - Describe the expected behavior, not the implementation

---

## Testing Services

### Simple Service Testing

For services without external dependencies:

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { CatService } from './cat.service';
import { BadRequestException } from '@nestjs/common';

describe('CatService', () => {
  let service: CatService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [CatService],
    }).compile();

    service = module.get<CatService>(CatService);
  });

  describe('getAll', () => {
    it('should return the array of cats', () => {
      const cats = service.getAll();
      expect(cats.length).toBe(3);
      expect(cats[0]).toEqual({
        id: 1,
        name: 'Ventus',
        breed: 'Russian Blue',
        age: 3,
      });
    });
  });

  describe('getById', () => {
    it('should return a found cat', () => {
      const cat = service.getById(2);
      expect(cat).toBeTruthy();
      expect(cat.name).toBe('Terra');
    });

    it('should throw an error for a bad id', () => {
      expect(() => service.getById(15874)).toThrowError(BadRequestException);
      expect(() => service.getById(15874)).toThrowError(
        'No cat found with id 15874.',
      );
    });
  });
});
```

### Key Patterns

- Test both success and error cases
- Validate return values match expected structure
- Test edge cases (invalid IDs, empty inputs, etc.)

---

## Testing Controllers

Controllers should be tested with mocked service dependencies:

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { CatController } from './cat.controller';
import { CatService } from './cat.service';
import { Cat } from './models/cats';

describe('CatController', () => {
  let controller: CatController;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      controllers: [CatController],
      providers: [
        {
          provide: CatService,
          useValue: {
            getAll: jest.fn().mockReturnValue([
              new Cat(1, 'Test Cat 1', 'Test Breed 1', 2),
              new Cat(2, 'Test Cat 2', 'Test Breed 2', 4),
            ]),
            getById: jest.fn().mockReturnValue(
              new Cat(1, 'Test Cat 1', 'Test Breed 1', 2)
            ),
            addCat: jest.fn().mockReturnValue(
              new Cat(3, 'Test Cat 3', 'Test Breed 3', 5)
            ),
            deleteCat: jest.fn().mockReturnValue(true),
            updateCat: jest.fn().mockImplementation((id, updateCat) => ({
              ...new Cat(id, 'Test Cat 1', 'Test Breed 1', 2),
              ...updateCat,
            })),
          },
        },
      ],
    }).compile();

    controller = module.get<CatController>(CatController);
  });

  describe('getAllCats', () => {
    it('should get the list of cats', () => {
      const cats = controller.getAllCats();
      expect(typeof cats).toBe('object');
      expect(cats[0].id).toBe(1);
      expect(cats.length).toBe(2);
    });
  });

  describe('updateCat', () => {
    it('should return cat when updated', () => {
      const updatedCat = controller.updateCat(1, {
        breed: 'Updated Breed',
        age: 4,
      });

      expect(updatedCat).toStrictEqual<Cat>({
        id: 1,
        name: 'Test Cat 1',
        breed: 'Updated Breed',
        age: 4,
      });
    });
  });
});
```

### Key Insight

> Controllers are typically thin layers that delegate to services. Focus tests on:
> - Correct service method invocation
> - Proper return value transformation
> - Parameter passing accuracy

---

## Testing Guards

Guards require mocking the `ExecutionContext`. Use `@golevelup/ts-jest` for type-safe mocks:

```typescript
import { createMock } from '@golevelup/ts-jest';
import { ExecutionContext } from '@nestjs/common';
import { CatGuard } from './cat.guard';

describe('CatGuard', () => {
  let guard: CatGuard;

  beforeEach(() => {
    guard = new CatGuard();
  });

  it('should be defined', () => {
    expect(guard).toBeDefined();
  });

  it('should return true with auth header', () => {
    const context = createMock<ExecutionContext>();

    context.switchToHttp().getRequest.mockReturnValue({
      headers: {
        authorization: 'auth',
      },
    });

    expect(guard.canActivate(context)).toBeTruthy();
  });

  it('should return false without auth header', () => {
    const context = createMock<ExecutionContext>();

    expect(guard.canActivate(context)).toBeFalsy();
    expect(context.switchToHttp).toBeCalledTimes(1);
  });
});
```

### Why `createMock` is Powerful

The `createMock<T>()` function from `@golevelup/ts-jest`:
- Automatically creates deeply nested mock objects
- Provides TypeScript type safety
- Allows method chaining in mocks (`context.switchToHttp().getRequest`)

---

## Testing Pipes

Pipes are straightforward to test since they're simple transform functions:

```typescript
import { BadRequestException } from '@nestjs/common';
import { CatPipe } from './cat.pipe';
import { CatDTO } from './dto/cats.dto';

describe('CatPipe', () => {
  let pipe: CatPipe;

  beforeEach(() => {
    pipe = new CatPipe();
  });

  describe('successful transformations', () => {
    it('should let valid cat DTO pass through', () => {
      const catDTO = { name: 'Test Name', breed: 'Test Breed', age: 4 };
      expect(pipe.transform(catDTO)).toEqual(catDTO);
    });
  });

  describe('validation errors', () => {
    it('should throw error for missing age', () => {
      const badAgeCat = { name: 'Test Name', breed: 'Test Breed' } as CatDTO;

      expect(() => pipe.transform(badAgeCat)).toThrowError(BadRequestException);
      expect(() => pipe.transform(badAgeCat)).toThrowError(
        'Incoming cat is not formatted correctly. Age must be a number.',
      );
    });

    it('should throw error for incorrect type', () => {
      const badCat = {
        name: 'Test',
        breed: 'Test',
        age: '5' as unknown as number
      };

      expect(() => pipe.transform(badCat)).toThrowError(BadRequestException);
    });
  });
});
```

### Testing Pattern

- Test valid input passes through unchanged
- Test each validation rule with invalid input
- Verify both error type and message

---

## Testing Interceptors

Interceptors work with RxJS Observables, requiring special handling:

```typescript
import { ExecutionContext } from '@nestjs/common';
import { of } from 'rxjs';
import { CatInterceptor } from './cat.interceptor';

const returnCat = { name: 'Test Cat 1', breed: 'Test Breed 1', age: 4, id: 1 };

// Mock the CallHandler
const next = {
  handle: () => of(returnCat),
};

describe('CatInterceptor', () => {
  let interceptor: CatInterceptor;

  beforeEach(() => {
    interceptor = new CatInterceptor();
  });

  it('should be defined', () => {
    expect(interceptor).toBeDefined();
  });

  describe('intercept', () => {
    // Use done() callback for async Observable testing
    it('should wrap data in data object', (done) => {
      interceptor.intercept({} as ExecutionContext, next).subscribe({
        next: (value) => {
          expect(value).toEqual({ data: returnCat });
        },
        error: (error) => {
          throw error;
        },
        complete: () => {
          done();
        },
      });
    });
  });
});
```

### Critical Pattern: The `done()` Callback

When testing Observables, always use Jest's `done()` callback to signal test completion. Without it, Jest may complete the test before the Observable emits.

---

## Database Testing Patterns

### TypeORM Repository Testing

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Cat } from './cat.entity';
import { CatService } from './cat.service';

const catArray = [
  new Cat('Test Cat 1', 'Test Breed 1', 4),
  new Cat('Test Cat 2', 'Test Breed 2', 3),
];
const oneCat = new Cat('Test Cat 1', 'Test Breed 1', 4);

describe('CatService', () => {
  let service: CatService;
  let repo: Repository<Cat>;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        CatService,
        {
          provide: getRepositoryToken(Cat),
          useValue: {
            find: jest.fn().mockResolvedValue(catArray),
            findOneOrFail: jest.fn().mockResolvedValue(oneCat),
            create: jest.fn().mockReturnValue(oneCat),
            save: jest.fn(),
            update: jest.fn().mockResolvedValue(true),
            delete: jest.fn().mockResolvedValue(true),
          },
        },
      ],
    }).compile();

    service = module.get<CatService>(CatService);
    repo = module.get<Repository<Cat>>(getRepositoryToken(Cat));
  });

  describe('getOne', () => {
    it('should get a single cat', () => {
      const repoSpy = jest.spyOn(repo, 'findOneOrFail');

      expect(service.getOne('a uuid')).resolves.toEqual(oneCat);
      expect(repoSpy).toBeCalledWith({ where: { id: 'a uuid' } });
    });
  });

  describe('deleteOne', () => {
    it('should return {deleted: true} on success', () => {
      expect(service.deleteOne('a uuid')).resolves.toEqual({ deleted: true });
    });

    it('should return error message on failure', () => {
      jest.spyOn(repo, 'delete')
        .mockRejectedValueOnce(new Error('Bad Delete Method.'));

      expect(service.deleteOne('bad uuid')).resolves.toEqual({
        deleted: false,
        message: 'Bad Delete Method.',
      });
    });
  });
});
```

### Prisma Testing

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { PrismaService } from '../prisma/prisma.service';
import { CatService } from './cat.service';

const catArray = [
  { name: 'Test Cat 1', breed: 'Test Breed 1', age: 4, ownerId: 'uuid' },
  { name: 'Test Cat 2', breed: 'Test Breed 2', age: 3, ownerId: 'uuid' },
];
const oneCat = catArray[0];

// Create a mock database object
const db = {
  cat: {
    findMany: jest.fn().mockResolvedValue(catArray),
    findUnique: jest.fn().mockResolvedValue(oneCat),
    findFirst: jest.fn().mockResolvedValue(oneCat),
    create: jest.fn().mockReturnValue(oneCat),
    update: jest.fn().mockResolvedValue(oneCat),
    delete: jest.fn().mockResolvedValue(oneCat),
  },
};

describe('CatService', () => {
  let service: CatService;
  let prisma: PrismaService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        CatService,
        {
          provide: PrismaService,
          useValue: db,
        },
      ],
    }).compile();

    service = module.get<CatService>(CatService);
    prisma = module.get<PrismaService>(PrismaService);
  });

  describe('getAll', () => {
    it('should return an array of cats', async () => {
      const cats = await service.getAll();
      expect(cats).toEqual(catArray);
    });
  });

  describe('deleteOne', () => {
    it('should handle deletion errors', () => {
      jest.spyOn(prisma.cat, 'delete')
        .mockRejectedValueOnce(new Error('Bad Delete Method.'));

      expect(service.deleteOne('bad uuid')).resolves.toEqual({
        deleted: false,
        message: 'Bad Delete Method.',
      });
    });
  });
});
```

### MongoDB/Mongoose Testing

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getModelToken } from '@nestjs/mongoose';
import { createMock } from '@golevelup/ts-jest';
import { Model, Query } from 'mongoose';
import { CatService } from './cat.service';
import { CatDoc } from './interfaces/cat-document.interface';

// Helper functions for creating test data
const mockCat = (
  name = 'Ventus',
  id = 'a uuid',
  age = 4,
  breed = 'Russian Blue',
) => ({ name, id, age, breed });

const mockCatDoc = (mock?: Partial<Cat>): Partial<CatDoc> => ({
  name: mock?.name || 'Ventus',
  _id: mock?.id || 'a uuid',
  age: mock?.age || 4,
  breed: mock?.breed || 'Russian Blue',
});

describe('CatService', () => {
  let service: CatService;
  let model: Model<CatDoc>;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        CatService,
        {
          provide: getModelToken('Cat'),
          useValue: {
            new: jest.fn().mockResolvedValue(mockCat()),
            constructor: jest.fn().mockResolvedValue(mockCat()),
            find: jest.fn(),
            findOne: jest.fn(),
            create: jest.fn(),
            remove: jest.fn(),
            exec: jest.fn(),
          },
        },
      ],
    }).compile();

    service = module.get<CatService>(CatService);
    model = module.get<Model<CatDoc>>(getModelToken('Cat'));
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  it('should return all cats', async () => {
    // Mock the Query chain (find().exec())
    jest.spyOn(model, 'find').mockReturnValue({
      exec: jest.fn().mockResolvedValueOnce(catDocArray),
    } as unknown as Query<CatDoc[], CatDoc>);

    const cats = await service.getAll();
    expect(cats).toEqual(catArray);
  });

  it('should getOne by id', async () => {
    jest.spyOn(model, 'findOne').mockReturnValueOnce(
      createMock<Query<CatDoc, CatDoc>>({
        exec: jest.fn().mockResolvedValueOnce(
          mockCatDoc({ name: 'Ventus', id: 'an id' })
        ),
      }),
    );

    const foundCat = await service.getOne('an id');
    expect(foundCat).toEqual(mockCat('Ventus', 'an id'));
  });
});
```

### Key Insight: Mocking Query Chains

Mongoose methods return Query objects with an `exec()` method. You must mock the entire chain:

```typescript
jest.spyOn(model, 'find').mockReturnValue({
  exec: jest.fn().mockResolvedValueOnce(results),
} as unknown as Query<CatDoc[], CatDoc>);
```

---

## HTTP Client Testing

For services that make HTTP calls using `@nestjs/axios`:

```typescript
import { HttpService } from '@nestjs/axios';
import { Test } from '@nestjs/testing';
import { AxiosResponse } from 'axios';
import { of } from 'rxjs';
import { CatsService } from './cats.service';
import { TCat } from './entities/cat.entity';

describe('CatsService', () => {
  let service: CatsService;
  let httpService: HttpService;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        CatsService,
        {
          provide: HttpService,
          useValue: {
            get: jest.fn(),
            post: jest.fn(),
            patch: jest.fn(),
            put: jest.fn(),
            delete: jest.fn(),
          },
        },
      ],
    }).compile();

    service = module.get(CatsService);
    httpService = module.get(HttpService);
  });

  it('should return all cats', () => {
    const data: TCat[] = [
      { name: 'cat #1', age: 10, breed: 'Russian', id: 1 },
      { name: 'cat #2', age: 5, breed: 'Russian', id: 2 },
    ];

    // Mock the HTTP response as an Observable
    jest.spyOn(httpService, 'get').mockReturnValue(
      of({
        data,
        headers: {},
        config: { url: 'http://localhost:3000/mockUrl' },
        status: 200,
        statusText: 'OK',
      } as AxiosResponse<TCat[]>),
    );

    service.findAll().subscribe((res) => {
      expect(res).toEqual(data);
    });
  });

  it('should create a new cat', () => {
    const newCat = { name: 'cat #1', age: 10, breed: 'Russian' };
    const response = { id: 5, ...newCat };

    jest.spyOn(httpService, 'post').mockImplementation(() =>
      of({
        data: response,
        headers: {},
        config: { url: 'http://localhost:3000/mockUrl' },
        status: 201,
        statusText: 'OK',
      } as AxiosResponse),
    );

    service.create(newCat).subscribe({
      next: (val) => {
        expect(val).toEqual(response);
      },
      complete: () => {
        // Test complete
      },
    });
  });
});
```

### Pattern: Mocking AxiosResponse

Always include all required AxiosResponse fields:
- `data`: The response body
- `status`: HTTP status code
- `statusText`: Status message
- `headers`: Response headers
- `config`: Request configuration

---

## GraphQL Testing

### Resolver Testing

```typescript
import { Test } from '@nestjs/testing';
import { CatResolver } from './cat.resolver';
import { CatService } from './cat.service';
import { Cat } from './models/cat-query.dto';

describe('CatResolver', () => {
  let resolver: CatResolver;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        CatResolver,
        {
          provide: CatService,
          // Using useFactory for flexible mock implementations
          useFactory: () => ({
            getCats: jest.fn<Cat[], []>(() => [
              { age: 3, name: 'Ventus', breed: 'Russian Blue', id: '1' },
            ]),
            getOneCat: jest.fn<Cat, [CatInput]>((id) => ({
              age: 3,
              name: 'Test Cat',
              breed: 'Test Breed',
              ...id,
            })),
            newCat: jest.fn<Cat, [CatInsert]>((cat) => ({
              id: '10',
              ...cat,
            })),
            deleteCat: jest.fn<Cat, [string]>().mockImplementation((catId) => ({
              id: catId,
              name: 'Ventus',
              breed: 'Russian Blue',
              age: 5,
            })),
          }),
        },
      ],
    }).compile();

    resolver = module.get(CatResolver);
  });

  describe('getCats', () => {
    it('should return cats array', () => {
      expect(resolver.getCats()).toEqual([
        { age: 3, name: 'Ventus', breed: 'Russian Blue', id: '1' },
      ]);
    });
  });

  describe('insertCat', () => {
    it('should create a new cat', () => {
      expect(
        resolver.insertCat({ name: 'Bad Cat', breed: 'Sphinx', age: 1390 }),
      ).toEqual({
        name: 'Bad Cat',
        breed: 'Sphinx',
        age: 1390,
        id: '10',
      });
    });
  });
});
```

---

## CQRS Pattern Testing

### Command Handler Testing

```typescript
import { EventBus } from '@nestjs/cqrs';
import { Test } from '@nestjs/testing';
import { SayHelloHandler } from './say-hello.handler';

describe('SayHelloCommandHandler', () => {
  let handler: SayHelloHandler;
  let eventBus: EventBus;

  beforeEach(async () => {
    const mod = await Test.createTestingModule({
      providers: [
        SayHelloHandler,
        {
          provide: EventBus,
          useValue: {
            publish: jest.fn(),
          },
        },
      ],
    }).compile();

    handler = mod.get(SayHelloHandler);
    eventBus = mod.get(EventBus);
  });

  describe('execute', () => {
    afterEach(() => {
      (eventBus.publish as jest.Mock).mockClear();
    });

    it('should return greeting with name', async () => {
      const response = await handler.execute({ name: 'Test' });

      expect(response).toBe('Hello Test!');
      expect(eventBus.publish).toBeCalledTimes(1);
    });

    it('should return default greeting for empty name', async () => {
      const response = await handler.execute({ name: '' });

      expect(response).toBe('Hello World!');
      expect(eventBus.publish).toBeCalledTimes(1);
    });
  });
});
```

### Key Pattern

- Mock the `EventBus` to verify events are published
- Clear mocks between tests with `afterEach`
- Test both the return value and side effects (event publishing)

---

## RxJS and Observable Testing

### Testing Retry Strategies

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { Observable, Observer } from 'rxjs';
import { retryWhen } from 'rxjs/operators';
import { RxjsService } from './rxjs.service';

// Create a test source that fails n times before succeeding
const createSource = (retryMax = 2): Observable<any> => {
  let retryCount = 0;
  return new Observable((observer: Observer<any>) => {
    if (retryCount < retryMax) {
      retryCount++;
      const thrownError = new Error('Error');
      (thrownError as any).status = 400;
      observer.error(thrownError);
    } else {
      observer.next(5);
      observer.complete();
    }
  });
};

describe('RxjsService', () => {
  let service: RxjsService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [RxjsService],
    }).compile();

    service = module.get<RxjsService>(RxjsService);
  });

  describe('genericRetryStrategy', () => {
    it('should retry and eventually succeed', (done) => {
      let finalVal = 0;
      const source = createSource(2);  // Fail twice, then succeed

      source.pipe(retryWhen(service.genericRetryStrategy())).subscribe({
        next: (val: any) => {
          finalVal = val;
        },
        error: (err: Error) => {
          throw err;
        },
        complete: () => {
          expect(finalVal).toBe(5);
          done();
        },
      });
    });

    it('should fail after max attempts', (done) => {
      const source = createSource(100);  // Always fail

      source.pipe(retryWhen(service.genericRetryStrategy())).subscribe({
        next: () => {
          throw new Error('Expected error');
        },
        error: (err) => {
          expect(err.message).toBe('Error');
          done();
        },
        complete: () => {
          throw new Error('Expected error but completed');
        },
      });
    });
  });
});
```

---

## E2E Testing

### Supertest Approach

```typescript
import { INestApplication } from '@nestjs/common';
import { Test, TestingModule } from '@nestjs/testing';
import * as request from 'supertest';
import { AppModule } from '../src/app.module';

describe('AppController (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it('/ (GET)', () => {
    return request(app.getHttpServer())
      .get('/')
      .expect(200)
      .expect('Hello World!');
  });

  describe('/cat GET', () => {
    it('should return array of cats', () => {
      return request(app.getHttpServer())
        .get('/cat')
        .set('authorization', 'auth')
        .expect(200)
        .expect({
          data: [
            { id: 1, name: 'Ventus', breed: 'Russian Blue', age: 3 },
            { id: 2, name: 'Terra', breed: 'Siberian', age: 6 },
          ],
        });
    });
  });

  describe('/cat/:id GET', () => {
    it('should return 400 for bad id', () => {
      return request(app.getHttpServer())
        .get('/cat/badId')
        .set('authorization', 'auth')
        .expect(400)
        .expect({
          statusCode: 400,
          error: 'Bad Request',
          message: 'Id parameter should be a number.',
        });
    });
  });

  describe('/cat/new POST', () => {
    it('should validate request body', () => {
      return request(app.getHttpServer())
        .post('/cat/new')
        .set('authorization', 'auth')
        .send({ name: 'Test Cat', breed: 'Test Breed' })  // Missing age
        .expect(400);
    });

    it('should create new cat', () => {
      return request(app.getHttpServer())
        .post('/cat/new')
        .set('authorization', 'auth')
        .send({ name: 'Test Cat', breed: 'Test Breed', age: 5 })
        .expect(201)
        .expect({
          data: { id: 4, name: 'Test Cat', breed: 'Test Breed', age: 5 },
        });
    });
  });
});
```

### Pactum Approach (Declarative)

```typescript
import { INestApplication } from '@nestjs/common';
import { Test, TestingModule } from '@nestjs/testing';
import * as pactum from 'pactum';
import { AppModule } from '../src/app.module';

describe('AppController (e2e) {Pactum}', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.listen(0);  // Random available port

    const url = await app.getUrl();
    pactum.request.setBaseUrl(url.replace('[::1]', 'localhost'));
  });

  afterAll(async () => {
    await app.close();
  });

  it('/ (GET)', () => {
    return pactum
      .spec()
      .get('/')
      .expectStatus(200)
      .expectBody('Hello World!');
  });

  describe('/cat GET', () => {
    it('should return array of cats', () => {
      return pactum
        .spec()
        .get('/cat')
        .withHeaders('authorization', 'auth')
        .expectStatus(200)
        .expectBody({
          data: [
            { id: 1, name: 'Ventus', breed: 'Russian Blue', age: 3 },
          ],
        });
    });
  });

  describe('/cat/new POST', () => {
    it('should create new cat', () => {
      return pactum
        .spec()
        .post('/cat/new')
        .withHeaders('authorization', 'auth')
        .withJson({ name: 'Test Cat', breed: 'Test Breed', age: 5 })
        .expectStatus(201)
        .expectBody({
          data: { id: 4, name: 'Test Cat', breed: 'Test Breed', age: 5 },
        });
    });
  });
});
```

### Supertest vs Pactum

| Feature | Supertest | Pactum |
|---------|-----------|--------|
| Syntax | Chainable methods | Declarative specs |
| Setup | Uses `app.getHttpServer()` | Requires `app.listen()` |
| JSON body | `.send()` | `.withJson()` |
| Headers | `.set()` | `.withHeaders()` |
| Learning curve | Lower | Slightly higher |

---

## Mocking Strategies

### 1. `useValue` - Direct Object Mock

Best for simple, static mocks:

```typescript
{
  provide: CatService,
  useValue: {
    getAll: jest.fn().mockReturnValue([...]),
    getById: jest.fn().mockReturnValue({...}),
  },
}
```

### 2. `useFactory` - Dynamic Mock Creation

Best for mocks that need logic or typed returns:

```typescript
{
  provide: CatService,
  useFactory: () => ({
    getCats: jest.fn<Cat[], []>(() => [...]),
    newCat: jest.fn<Cat, [CatInsert]>((cat) => ({ id: '10', ...cat })),
  }),
}
```

### 3. `createMock` from @golevelup/ts-jest

Best for complex interfaces like `ExecutionContext`:

```typescript
import { createMock } from '@golevelup/ts-jest';

const context = createMock<ExecutionContext>();
const repo = createMock<Repository<Cat>>();
```

### 4. `jest.spyOn` - Method-Level Mocking

Best for overriding specific methods while keeping others:

```typescript
const repoSpy = jest.spyOn(repo, 'findOneOrFail');
repoSpy.mockResolvedValue(oneCat);

// After test
expect(repoSpy).toBeCalledWith({ where: { id: 'uuid' } });
```

### 5. Token-Based Mocking

For database repositories and Mongoose models:

```typescript
// TypeORM
provide: getRepositoryToken(Cat)

// Mongoose
provide: getModelToken('Cat')
```

---

## Common Assertions and Patterns

### Basic Assertions

```typescript
// Existence
expect(service).toBeDefined();
expect(result).toBeTruthy();
expect(result).toBeFalsy();

// Equality
expect(result).toEqual(expected);           // Deep equality
expect(result).toStrictEqual<Cat>(expected); // Strict type checking
expect(result).toBe(expected);              // Reference equality

// Types
expect(typeof result).toBe('object');
expect(Array.isArray(result)).toBe(true);

// Arrays
expect(cats.length).toBe(3);
expect(cats).toContainEqual(newCat);
```

### Promise/Async Assertions

```typescript
// Resolves
expect(service.getOne('id')).resolves.toEqual(oneCat);

// Rejects
expect(service.getOne('bad-id')).rejects.toThrow(NotFoundException);

// Async/await
const result = await service.getAll();
expect(result).toEqual(catArray);
```

### Error Assertions

```typescript
// Synchronous errors
expect(() => service.getById(999)).toThrowError(BadRequestException);
expect(() => service.getById(999)).toThrowError('No cat found');

// Combined type and message check
expect(() => pipe.transform(badData)).toThrowError(BadRequestException);
expect(() => pipe.transform(badData)).toThrowError('Age must be a number');
```

### Mock Call Verification

```typescript
// Call count
expect(repo.find).toBeCalledTimes(1);
expect(eventBus.publish).toBeCalledTimes(1);

// Call arguments
expect(repo.findOneOrFail).toBeCalledWith({ where: { id: 'uuid' } });
expect(service.create).toBeCalledWith({ name: 'Test' });
```

---

## Quick Reference Cheat Sheet

### Test Setup Template

```typescript
import { Test, TestingModule } from '@nestjs/testing';

describe('MyService', () => {
  let service: MyService;
  let dependency: DependencyService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        MyService,
        {
          provide: DependencyService,
          useValue: {
            method: jest.fn().mockReturnValue(result),
          },
        },
      ],
    }).compile();

    service = module.get<MyService>(MyService);
    dependency = module.get<DependencyService>(DependencyService);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });
});
```

### E2E Test Template

```typescript
import { INestApplication } from '@nestjs/common';
import { Test, TestingModule } from '@nestjs/testing';
import * as request from 'supertest';
import { AppModule } from '../src/app.module';

describe('Controller (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it('/endpoint (GET)', () => {
    return request(app.getHttpServer())
      .get('/endpoint')
      .expect(200);
  });
});
```

---

## Summary

This guide covers the essential patterns for testing NestJS applications:

1. **Always use `Test.createTestingModule()`** for proper DI setup
2. **Mock dependencies** to isolate units under test
3. **Use appropriate mocking strategies** (`useValue`, `useFactory`, `createMock`)
4. **Handle async code properly** with `done()` callbacks or `resolves/rejects`
5. **Test both success and error paths**
6. **Use E2E tests** to verify the full request/response cycle
7. **Organize tests** alongside source files with clear naming conventions

Following these patterns will help you build a robust, maintainable test suite for your NestJS applications.

# 41. TypeScript Basics for Automation Testing & DevOps

*A practical, example-driven reference covering the TypeScript fundamentals that come up day-to-day in test automation (Playwright/Jest, type-safe Page Objects, generics for reusable test utilities) and DevOps scripting (Node.js `child_process`, `fs`/`path`, CLI tools, config parsing, concurrency) — plus a dedicated, frequently-asked interview Q&A section at the end. Every concept includes a minimal runnable example with input/output.*

---

# Part 1 — Core TypeScript Syntax & Types

## 1. Type Annotations & Basic Types

```typescript
let name: string = "Asha";
let age: number = 30;
let isActive: boolean = true;
let tags: string[] = ["smoke", "regression"];
let anyValue: any = "avoid this when possible"; // opts out of type checking entirely (Part 9 Q3)

console.log(`${name}, ${age}, ${isActive}, ${tags.join(", ")}`);
```
**Expected Output:** `Asha, 30, true, smoke, regression`

## 2. Type Inference

**Answer:** TypeScript infers a variable's type from its initial value if no annotation is given — you don't need to annotate everything explicitly, only where inference can't determine the right type on its own (function parameters, empty array/object literals, or when you deliberately want a wider type than the inferred one).
```typescript
let count = 5;        // inferred as number
// count = "five";     // Error: Type 'string' is not assignable to type 'number'
console.log(typeof count);
```
**Expected Output:** `number`

## 3. Union and Intersection Types

```typescript
type Status = "pending" | "success" | "failed"; // union — value must be ONE of these literals
type Loggable = { log(): void };
type Timestamped = { timestamp: number };
type LoggableEvent = Loggable & Timestamped;     // intersection — must satisfy BOTH shapes

function printStatus(status: Status): void {
    console.log(`Current status: ${status}`);
}
printStatus("success");
// printStatus("done"); // Error: Argument of type '"done"' is not assignable to parameter of type 'Status'
```
**Expected Output:** `Current status: success`

## 4. Type Aliases vs Interfaces

**Answer:** Both describe a shape. `interface` is preferred for object shapes that might be extended/implemented (supports declaration merging, and `extends`); `type` is more flexible — it can alias unions, primitives, and tuples that `interface` can't express (see Part 9 Q1 for the full comparison).
```typescript
interface User {
    id: number;
    name: string;
}
type ID = number | string; // a type alias for a union — interface can't do this

const user: User = { id: 1, name: "Asha" };
console.log(user);
```
**Expected Output:** `{ id: 1, name: 'Asha' }`

## 5. Enums

```typescript
enum HttpStatus {
    OK = 200,
    NotFound = 404,
    ServerError = 500,
}
function describeStatus(code: HttpStatus): string {
    return HttpStatus[code]; // reverse mapping — numeric enum -> its name
}
console.log(HttpStatus.OK);
console.log(describeStatus(HttpStatus.NotFound));
```
**Expected Output:**
```
200
NotFound
```

## 6. Functions — Optional and Default Parameters

```typescript
function buildUrl(path: string, baseUrl: string = "https://api.example.com", queryParam?: string): string {
    return queryParam ? `${baseUrl}${path}?${queryParam}` : `${baseUrl}${path}`;
}
console.log(buildUrl("/users"));
console.log(buildUrl("/users", "https://staging.example.com", "active=true"));
```
**Expected Output:**
```
https://api.example.com/users
https://staging.example.com/users?active=true
```

## 7. Arrow Functions and `this` Binding

**Answer:** Arrow functions don't have their own `this` — they inherit `this` from the enclosing scope, which fixes a classic bug where a regular `function` callback loses the intended `this` context (e.g. inside a class method passed as a callback).
```typescript
class TestRunner {
    private name = "Suite A";
    runWithRegularFunction() {
        setTimeout(function () {
            // 'this' here is NOT the TestRunner instance — it's undefined/global in strict mode
            console.log("Regular function this.name:", (this as any)?.name);
        }, 0);
    }
    runWithArrowFunction() {
        setTimeout(() => {
            console.log("Arrow function this.name:", this.name); // correctly refers to the TestRunner instance
        }, 0);
    }
}
new TestRunner().runWithArrowFunction();
```
**Expected Output:** `Arrow function this.name: Suite A`

---

# Part 2 — Data Structures

## 1. Arrays and Array Methods

```typescript
const statusCodes: number[] = [200, 404, 200, 500, 201];
const successCodes = statusCodes.filter(code => code >= 200 && code < 300);
const doubled = statusCodes.map(code => code * 2);
const total = statusCodes.reduce((sum, code) => sum + code, 0);

console.log(successCodes);
console.log(doubled);
console.log(total);
```
**Expected Output:**
```
[ 200, 200, 201 ]
[ 400, 808, 400, 1000, 402 ]
1505
```

## 2. Tuples — fixed-length, fixed-type arrays

```typescript
type NameAgePair = [string, number]; // exactly 2 elements: string then number
const person: NameAgePair = ["Asha", 30];
const [name, age] = person; // destructuring
console.log(`${name} is ${age}`);
```
**Expected Output:** `Asha is 30`

## 3. Objects and the `Record` Utility Type

```typescript
type Config = Record<string, string | number>; // a dict-like object with string keys
const config: Config = { env: "staging", retries: 3, timeout: 30 };
console.log(config.env);
console.log(Object.keys(config));
console.log(Object.entries(config));
```
**Expected Output:**
```
staging
[ 'env', 'retries', 'timeout' ]
[ [ 'env', 'staging' ], [ 'retries', 3 ], [ 'timeout', 30 ] ]
```

## 4. Map and Set

```typescript
const responseCache = new Map<string, number>();
responseCache.set("/users", 200);
responseCache.set("/orders", 404);
console.log(responseCache.get("/users"));
console.log(responseCache.has("/orders"));

const uniqueTags = new Set(["smoke", "api", "smoke", "ui"]);
console.log([...uniqueTags]);
```
**Expected Output:**
```
200
true
[ 'smoke', 'api', 'ui' ]
```

## 5. Destructuring and Spread

```typescript
const apiResponse = { status: 200, data: { id: 1, name: "Asha" }, headers: { "content-type": "json" } };
const { status, data: { name: userName } } = apiResponse; // nested destructuring + renaming
console.log(status, userName);

const baseConfig = { retries: 3, timeout: 30 };
const overriddenConfig = { ...baseConfig, timeout: 60 }; // spread + override
console.log(overriddenConfig);
```
**Expected Output:**
```
200 Asha
{ retries: 3, timeout: 60 }
```

---

# Part 3 — OOP Essentials (Classes, Generics, Access Modifiers)

## 1. Classes and Access Modifiers

```typescript
class BankAccount {
    private balance: number;           // only accessible within this class
    protected accountId: string;        // accessible within this class and subclasses
    public readonly owner: string;      // publicly accessible, but can't be reassigned after construction

    constructor(owner: string, initialBalance: number) {
        this.owner = owner;
        this.balance = initialBalance;
        this.accountId = "ACC-001";
    }
    deposit(amount: number): void {
        this.balance += amount;
    }
    getBalance(): number {
        return this.balance;
    }
}
const acc = new BankAccount("Asha", 100);
acc.deposit(50);
console.log(acc.getBalance());
// acc.balance;  // Error: Property 'balance' is private
```
**Expected Output:** `150`

## 2. Interfaces — `implements`

```typescript
interface ApiClient {
    get(path: string): Promise<unknown>;
    post(path: string, body: unknown): Promise<unknown>;
}
class HttpApiClient implements ApiClient {
    async get(path: string): Promise<unknown> {
        return { path, method: "GET" };
    }
    async post(path: string, body: unknown): Promise<unknown> {
        return { path, method: "POST", body };
    }
}
async function run() {
    const client: ApiClient = new HttpApiClient();
    console.log(await client.get("/users"));
}
run();
```
**Expected Output:** `{ path: '/users', method: 'GET' }`

## 3. Abstract Classes

```typescript
abstract class BasePage {
    constructor(protected url: string) {}
    abstract verifyLoaded(): boolean;   // must be implemented by every subclass
    navigate(): string {
        return `Navigating to ${this.url}`;
    }
}
class LoginPage extends BasePage {
    constructor() { super("/login"); }
    verifyLoaded(): boolean { return true; }
}
const page = new LoginPage();
console.log(page.navigate());
console.log(page.verifyLoaded());
```
**Expected Output:**
```
Navigating to /login
true
```

## 4. Generics — Classes and Functions

**Answer:** Generics let a class/function work with **any type while preserving type safety** — instead of using `any` (which loses all type checking) or writing a separate near-identical version per type. This is exactly the mechanism behind a reusable, type-safe test-data factory or API-response wrapper.
```typescript
class ApiResponse<T> {
    constructor(public status: number, public data: T) {}
    isSuccess(): boolean {
        return this.status >= 200 && this.status < 300;
    }
}
interface User { id: number; name: string; }

const userResponse = new ApiResponse<User>(200, { id: 1, name: "Asha" });
console.log(userResponse.data.name);  // TypeScript knows .data is a User — full autocomplete/type safety
console.log(userResponse.isSuccess());

function firstElement<T>(items: T[]): T | undefined {
    return items[0];
}
console.log(firstElement<number>([10, 20, 30]));
console.log(firstElement(["a", "b", "c"]));  // T inferred as string, no need to specify explicitly
```
**Expected Output:**
```
Asha
true
10
a
```

---

# Part 4 — Async Programming & Error Handling

## 1. Promises

```typescript
function delay(ms: number): Promise<string> {
    return new Promise((resolve) => {
        setTimeout(() => resolve(`Waited ${ms}ms`), ms);
    });
}
delay(100).then(result => console.log(result));
```
**Expected Output:** `Waited 100ms`

## 2. async / await

```typescript
async function fetchUser(id: number): Promise<{ id: number; name: string }> {
    await new Promise(resolve => setTimeout(resolve, 50)); // simulate network latency
    return { id, name: "Asha" };
}
async function main() {
    const user = await fetchUser(1);
    console.log(user);
}
main();
```
**Expected Output:** `{ id: 1, name: 'Asha' }`

## 3. `Promise.all`, `Promise.allSettled`, `Promise.race`

**Answer:** `Promise.all()` runs promises concurrently and resolves once **all** succeed — but rejects immediately if **any** one fails, discarding the other results. `Promise.allSettled()` waits for **all** to finish regardless of success/failure, giving you a status per promise — safer when you need every result even if some fail (e.g. checking health of several services, where one failing shouldn't hide the others' results). `Promise.race()` resolves/rejects as soon as the **first** promise settles (useful for implementing a timeout).
```typescript
async function checkService(name: string, shouldFail: boolean): Promise<string> {
    if (shouldFail) throw new Error(`${name} is down`);
    return `${name} is healthy`;
}

async function demo() {
    const settled = await Promise.allSettled([
        checkService("auth", false),
        checkService("payments", true),
        checkService("inventory", false),
    ]);
    settled.forEach(r => {
        if (r.status === "fulfilled") console.log("OK:", r.value);
        else console.log("FAILED:", r.reason.message);
    });
}
demo();
```
**Expected Output:**
```
OK: auth is healthy
FAILED: payments is down
OK: inventory is healthy
```

## 4. try/catch and Custom Error Classes

```typescript
class ElementNotFoundError extends Error {
    constructor(public locator: string) {
        super(`Element not found: ${locator}`);
        this.name = "ElementNotFoundError";
    }
}
function findElement(locator: string, available: string[]): string {
    if (!available.includes(locator)) throw new ElementNotFoundError(locator);
    return locator;
}
try {
    findElement("#submit-btn", ["#login-btn"]);
} catch (e) {
    if (e instanceof ElementNotFoundError) {
        console.log(`Caught: ${e.message}`);
    }
}
```
**Expected Output:** `Caught: Element not found: #submit-btn`

## 5. Error Handling in Async Code

```typescript
async function riskyOperation(): Promise<never> {
    throw new Error("Operation failed");
}
async function safeCall(): Promise<void> {
    try {
        await riskyOperation();
    } catch (e) {
        console.log("Caught async error:", (e as Error).message);
    } finally {
        console.log("Cleanup runs regardless");
    }
}
safeCall();
```
**Expected Output:**
```
Caught async error: Operation failed
Cleanup runs regardless
```

---

# Part 5 — Modules, npm & Project Setup

## 1. Import / Export

```typescript
// math-utils.ts
export function add(a: number, b: number): number { return a + b; }
export const PI = 3.14159;
export default function multiply(a: number, b: number): number { return a * b; }

// main.ts
import multiply, { add, PI } from "./math-utils";
console.log(add(2, 3), PI, multiply(2, 3));
```
**Expected Output:** `5 3.14159 6`

## 2. `package.json` and npm Scripts

```json
{
  "name": "test-automation-suite",
  "scripts": {
    "test": "playwright test",
    "test:smoke": "playwright test --grep @smoke",
    "build": "tsc",
    "lint": "eslint ."
  },
  "dependencies": { "playwright": "^1.48.0" },
  "devDependencies": { "typescript": "^5.6.0", "@types/node": "^20.0.0" }
}
```
```bash
npm install         # installs dependencies + devDependencies
npm run test:smoke   # runs the named script
```
`devDependencies` (TypeScript itself, type definitions, test tools) are needed only during development/CI, not in a shipped production build — `npm install --production` (or `npm ci --omit=dev`) skips them.

## 3. `tsconfig.json` Basics

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*.ts"]
}
```
`"strict": true` enables the full set of strict type-checking flags (including `strictNullChecks`, which is what makes `string | undefined` meaningfully different from `string` — see Part 9 Q3) — recommended for any real project, since disabling it silently allows a lot of unsafe patterns `any`/implicit-any would otherwise hide.

---

# Part 6 — TypeScript for Automation Testing

## 1. Playwright Test Structure (full depth in file 38)

```typescript
import { test, expect } from '@playwright/test';

test.describe('Login flow', () => {
    test('valid credentials redirect to dashboard', async ({ page }) => {
        await page.goto('/login');
        await page.getByLabel('Username').fill('testuser');
        await page.getByLabel('Password').fill('password123');
        await page.getByRole('button', { name: 'Log in' }).click();
        await expect(page).toHaveURL('/dashboard');
    });
});
```
See file 38 for the full Playwright-specific reference (locators, fixtures, network mocking, tracing, etc.).

## 2. Jest / Vitest Basics — `describe`, `it`, `expect`

```typescript
function calculateDiscount(price: number, percent: number): number {
    return price - (price * percent) / 100;
}

describe('calculateDiscount', () => {
    it('applies a 10% discount correctly', () => {
        expect(calculateDiscount(100, 10)).toBe(90);
    });
    it('returns the original price for a 0% discount', () => {
        expect(calculateDiscount(100, 0)).toBe(100);
    });
});
```
**Input:** running `jest` (or `vitest`) against the file above.
**Expected Output (summarized):**
```
PASS  calculateDiscount
  ✓ applies a 10% discount correctly
  ✓ returns the original price for a 0% discount
```

## 3. Type-Safe Page Object Model with Generics

```typescript
interface Page { locator(selector: string): { fill(value: string): Promise<void>; click(): Promise<void> }; }

abstract class BasePage<TFields extends Record<string, string>> {
    constructor(protected page: Page) {}
    async fillFields(fields: TFields): Promise<void> {
        for (const [selector, value] of Object.entries(fields)) {
            await this.page.locator(selector).fill(value);
        }
    }
}
class LoginPage extends BasePage<{ "#username": string; "#password": string }> {
    async submit(): Promise<void> {
        await this.page.locator("#submit").click();
    }
}
// Usage: loginPage.fillFields({ "#username": "testuser", "#password": "pass123" });
// TypeScript enforces exactly these two keys are required — a typo or missing field is a compile-time error.
```
This generic constraint pattern is what gives a large Playwright/Jest test suite compile-time safety around exactly which fields a given page's fill-in method requires, catching a typo'd selector or a missing required field before the test even runs.

## 4. Custom Types for Test Data and API Responses

```typescript
interface UserApiResponse {
    id: number;
    email: string;
    role: "admin" | "member" | "viewer";
}
async function getUser(id: number): Promise<UserApiResponse> {
    return { id, email: "test@example.com", role: "member" }; // stand-in for a real fetch/request call
}
async function verifyUserRole() {
    const user = await getUser(1);
    if (user.role !== "admin" && user.role !== "member" && user.role !== "viewer") {
        throw new Error("unexpected role"); // TypeScript already prevents this branch from being reachable
    }
    console.log(`User ${user.email} has role: ${user.role}`);
}
verifyUserRole();
```
**Expected Output:** `User test@example.com has role: member`
Typing the API response shape means a test asserting `user.role === "admni"` (a typo) is caught immediately by the compiler, not discovered only when the test runs and fails for a confusing reason.

## 5. Mocking with Jest

```typescript
// api-client.ts
export async function fetchOrderTotal(orderId: number): Promise<number> {
    // real implementation would call a live API
    throw new Error("not implemented in this stub");
}

// order.test.ts
import { fetchOrderTotal } from './api-client';
jest.mock('./api-client'); // replaces the real module with an auto-mocked version

const mockedFetch = fetchOrderTotal as jest.MockedFunction<typeof fetchOrderTotal>;
mockedFetch.mockResolvedValue(150);

test('order total mock returns expected value', async () => {
    const total = await fetchOrderTotal(42);
    expect(total).toBe(150);
    expect(mockedFetch).toHaveBeenCalledWith(42);
});
```
`jest.mock()` replaces the real dependency with a controllable fake (ties directly to API Testing guide file 18 Q18's stub/mock discussion) — letting a test assert on business logic without depending on a real, possibly slow/unavailable backend.

---

# Part 7 — TypeScript for DevOps (Node.js)

## 1. `child_process` — running shell commands (the Node.js equivalent of Python's `subprocess`)

```typescript
import { execSync, exec } from 'child_process';

const output = execSync('echo "Hello from child_process"').toString().trim();
console.log(output);

// Async, non-blocking version with a callback
exec('git --version', (error, stdout, stderr) => {
    if (error) {
        console.error(`Error: ${error.message}`);
        return;
    }
    console.log("Git version:", stdout.trim());
});
```
**Expected Output (example):**
```
Hello from child_process
Git version: git version 2.43.0
```
`execSync` blocks until the command finishes (fine for short setup scripts); prefer the async `exec`/`execFile`/`spawn` (or the `execa` library, Part 7 §8) for anything long-running so it doesn't block Node's single-threaded event loop.

## 2. `fs` and `fs/promises` — file operations

```typescript
import { promises as fs } from 'fs';

async function readWriteExample() {
    await fs.writeFile('output.txt', 'Test result: PASS\n');
    const content = await fs.readFile('output.txt', 'utf-8');
    console.log(content.trim());
    const exists = await fs.access('output.txt').then(() => true).catch(() => false);
    console.log(exists);
}
readWriteExample();
```
**Expected Output:**
```
Test result: PASS
true
```
The `fs/promises` API (`import { promises as fs }` or `import fs from 'fs/promises'`) is the modern async/await-friendly alternative to the older callback-based `fs` API — strongly preferred in new code.

## 3. `path` Module — cross-platform path handling

```typescript
import * as path from 'path';

const configPath = path.join('configs', 'staging', 'app.yaml'); // OS-appropriate separator
console.log(configPath);
console.log(path.extname(configPath));   // file extension
console.log(path.basename(configPath));  // filename only
console.log(path.dirname(configPath));   // containing directory
console.log(path.resolve(configPath));   // absolute path from the current working directory
```
**Expected Output (example, on macOS/Linux):**
```
configs/staging/app.yaml
.yaml
app.yaml
configs/staging
/Users/example/project/configs/staging/app.yaml
```

## 4. Environment Variables and `dotenv`

```typescript
// requires: npm install dotenv
import * as dotenv from 'dotenv';
dotenv.config(); // loads variables from a local .env file into process.env

const apiKey = process.env.API_KEY ?? "default-key";
const environment = process.env.NODE_ENV ?? "development";
console.log(`Running in ${environment} mode with key: ${apiKey}`);
```
**Expected Output (example, with no `.env` file present):** `Running in development mode with key: default-key`
Reading secrets via `process.env` (never hardcoding them) is the standard CI/CD pattern (ties to CI/CD guide file 21 Q10) — a CI pipeline injects real secrets as environment variables, and `dotenv` just mirrors that same mechanism locally via a `.env` file (which should always be `.gitignore`d, never committed).

## 5. Building a CLI Tool with `commander`

```typescript
// requires: npm install commander
import { Command } from 'commander';

const program = new Command();
program
    .requiredOption('--env <environment>', 'target environment')
    .option('--parallel <number>', 'number of parallel workers', '1')
    .option('--verbose', 'enable verbose output', false);

program.parse(['node', 'run-tests.js', '--env', 'staging', '--parallel', '4', '--verbose']);
const opts = program.opts();
console.log(`Running against ${opts.env} with ${opts.parallel} workers (verbose=${opts.verbose})`);
```
**Expected Output:** `Running against staging with 4 workers (verbose=true)`
Directly analogous to Python's `argparse` (file 40 Part 8 §5) — the standard pattern behind most custom Node-based DevOps/test-runner CLI scripts.

## 6. Reading JSON and YAML Config Files

```typescript
import { promises as fs } from 'fs';
import * as yaml from 'js-yaml'; // requires: npm install js-yaml

async function loadConfig() {
    const jsonConfig = JSON.parse(await fs.readFile('config.json', 'utf-8'));

    const yamlText = `
environment: staging
timeout: 30
browsers:
  - chromium
  - firefox
`;
    const yamlConfig = yaml.load(yamlText) as { environment: string; browsers: string[] };
    console.log(yamlConfig.environment, yamlConfig.browsers);
}
```
**Expected Output (for the YAML portion):** `staging [ 'chromium', 'firefox' ]`

## 7. Concurrency with `Promise.all` for Parallel DevOps Tasks

```typescript
import { promises as fs } from 'fs';

async function backupFile(name: string): Promise<string> {
    await fs.writeFile(`${name}.bak`, `backup of ${name}`);
    return `${name}.bak created`;
}
async function backupAll() {
    const files = ['config.yaml', 'secrets.env', 'app.log'];
    const results = await Promise.all(files.map(f => backupFile(f))); // run all backups concurrently
    console.log(results);
}
backupAll();
```
**Expected Output:** `[ 'config.yaml.bak created', 'secrets.env.bak created', 'app.log.bak created' ]`
Directly analogous to Python's `ThreadPoolExecutor` (file 40 Part 8 §7) — Node's single-threaded event loop still achieves real concurrency for I/O-bound tasks like this, since each `fs` operation yields control back to the event loop while waiting on disk I/O.

## 8. Common DevOps-Adjacent Libraries (brief orientation)

- **`axios`** — a more ergonomic HTTP client than the built-in `fetch`, widely used for scripting API calls (health checks, deployment webhooks).
- **`execa`** — a more robust, promise-based alternative to the built-in `child_process` (better error messages, cleaner async API).
- **`js-yaml`** — YAML parsing/serialization (used in §6 above).
- **`chalk`** — colored terminal output for more readable CLI tool logs.
- **`aws-sdk` / `@aws-sdk/client-*`** — AWS SDK for Node.js, the JS equivalent of Python's `boto3`.

---

# Part 8 — TypeScript Type System Deep Dive

## 1. Utility Types — `Partial`, `Pick`, `Omit`, `Readonly`, `Record`

```typescript
interface TestConfig {
    baseUrl: string;
    timeout: number;
    retries: number;
    headless: boolean;
}

type PartialConfig = Partial<TestConfig>;              // every field becomes optional
type UrlAndTimeout = Pick<TestConfig, "baseUrl" | "timeout">; // only these two fields
type WithoutHeadless = Omit<TestConfig, "headless">;    // every field except this one
type FrozenConfig = Readonly<TestConfig>;                // every field becomes readonly

function applyOverrides(base: TestConfig, overrides: PartialConfig): TestConfig {
    return { ...base, ...overrides };
}
const defaultConfig: TestConfig = { baseUrl: "https://staging.example.com", timeout: 30, retries: 3, headless: true };
console.log(applyOverrides(defaultConfig, { timeout: 60 }));
```
**Expected Output:** `{ baseUrl: 'https://staging.example.com', timeout: 60, retries: 3, headless: true }`

## 2. Type Guards and Narrowing

**Answer:** A type guard is a check that lets TypeScript **narrow** a broader type down to a more specific one within a conditional branch — after the check, the compiler knows more precisely what type you're working with.
```typescript
type ApiResult = { success: true; data: string } | { success: false; error: string };

function handleResult(result: ApiResult): void {
    if (result.success) {
        console.log("Data:", result.data);   // TypeScript knows result.data exists here (narrowed)
    } else {
        console.log("Error:", result.error); // TypeScript knows result.error exists here instead
    }
}
handleResult({ success: true, data: "user created" });
handleResult({ success: false, error: "validation failed" });
```
**Expected Output:**
```
Data: user created
Error: validation failed
```
This pattern (a shared `success`/discriminant field across a union) is called a **discriminated union** — one of TypeScript's most useful patterns for modeling API responses that can be one of several distinct shapes.

## 3. `unknown` vs `any` vs `never`

**Answer:** `any` disables type checking entirely — assigning `any` to anything, and calling anything on it, is allowed with zero compiler safety (a real risk — it silently defeats the whole point of using TypeScript). `unknown` is the type-safe alternative — it can hold any value too, but the compiler **forces you to narrow/check the type before doing anything with it**. `never` represents a value that can genuinely never occur (a function that always throws, or an exhaustively-checked union with no remaining case) — useful for compiler-enforced exhaustiveness checks.
```typescript
function processValue(value: unknown): string {
    if (typeof value === "string") {
        return value.toUpperCase(); // safe — narrowed to string
    }
    if (typeof value === "number") {
        return value.toFixed(2);     // safe — narrowed to number
    }
    return "unsupported type";
}
console.log(processValue("hello"));
console.log(processValue(3.14159));
```
**Expected Output:**
```
HELLO
3.14
```

## 4. `readonly` and Immutability

```typescript
interface Point { readonly x: number; readonly y: number; }
const p: Point = { x: 1, y: 2 };
// p.x = 5; // Error: Cannot assign to 'x' because it is a read-only property

const readonlyArr: readonly number[] = [1, 2, 3];
// readonlyArr.push(4); // Error: Property 'push' does not exist on type 'readonly number[]'
console.log(p, readonlyArr);
```
**Expected Output:** `{ x: 1, y: 2 } [ 1, 2, 3 ]`
Note this is **compile-time only** protection — `readonly` and `Readonly<T>` don't produce a runtime-frozen object the way `Object.freeze()` does (file 38 Q10 covers the runtime-enforced equivalent).

---

# Part 9 — Frequently Asked TypeScript Interview Questions

### Q1. What is the difference between `interface` and `type`?

**Answer:** Largely overlapping, with a few real differences: **`interface`** supports **declaration merging** (defining the same interface name twice merges the members — useful for extending third-party library types) and is extended via `extends`; a class can `implements` an interface directly. **`type`** can alias things an interface can't express at all — **unions**, **intersections**, **tuples**, and primitive/mapped types. Practical guidance: use `interface` for object shapes meant to be implemented/extended (especially public API surfaces), use `type` for unions, tuples, and utility-type compositions.
```typescript
interface Shape { area(): number; }
interface Shape { perimeter(): number; } // declaration merging — Shape now requires BOTH methods
// type Shape2 = { area(): number }; type Shape2 = { perimeter(): number }; // Error: Duplicate identifier
```

### Q2. What is the difference between `any` and `unknown`?

**Answer:** Covered with an example in Part 8 §3. In one line: `any` disables type safety; `unknown` preserves type safety by forcing a narrowing check before use. In new code, prefer `unknown` over `any` whenever you genuinely don't know a value's type upfront (e.g. a caught error, or `JSON.parse()`'s return value).

### Q3. What are Generics, and why use them instead of `any`?

**Answer:** Covered with an example in Part 3 §4. Generics preserve the **specific** type through a function/class (a `Stack<User>` always gives you back `User` objects with full type safety), while `any` throws away all type information (a "stack of any" gives no compiler help at all, and no protection against putting the wrong type of thing in).

### Q4. What is a discriminated union, and why is it useful?

**Answer:** Covered with an example in Part 8 §2. A union of object types sharing a common literal "discriminant" field (like `success: true | false`, or `kind: "circle" | "square"`), letting TypeScript automatically narrow to the exact matching shape inside an `if`/`switch` on that field — the standard, type-safe way to model "one of several possible shapes" data (API responses, Redux-style actions, AST nodes) without unsafe casting.

### Q5. What is Optional Chaining (`?.`) and Nullish Coalescing (`??`)?

**Answer:** `?.` short-circuits to `undefined` instead of throwing if a property access chain hits `null`/`undefined` partway through. `??` provides a fallback value **only** for `null`/`undefined` specifically (unlike `||`, which also falls back for other "falsy" values like `0` or `""`, which is often not what you actually want).
```typescript
const response: { data?: { user?: { name?: string } } } = { data: {} };
console.log(response.data?.user?.name ?? "Unknown");  // safely returns "Unknown", no crash

const retryCount = 0;
console.log(retryCount || 5);   // 5 — WRONG if 0 is a valid, meaningful value (|| treats 0 as falsy)
console.log(retryCount ?? 5);   // 0 — correct: only null/undefined trigger the fallback with ??
```
**Expected Output:**
```
Unknown
5
0
```

### Q6. Enums vs Union of String Literals — which should you prefer, and why?

**Answer:** A modern, common recommendation is to prefer **union literal types** (`type Status = "pending" | "success" | "failed"`) over `enum` in many cases: literal unions have **zero runtime footprint** (pure compile-time construct, erased entirely — an `enum` by contrast compiles to a real runtime object/lookup structure unless declared `const enum`), and they interoperate more naturally with plain string values from JSON/APIs without an explicit mapping step. `enum` still has legitimate uses — namespacing related numeric constants, or when you specifically want a runtime-inspectable/iterable value set (e.g. `Object.values(HttpStatus)`).

### Q7. Explain Structural Typing ("duck typing") in TypeScript.

**Answer:** TypeScript's type compatibility is **structural**, not nominal — two types are considered compatible if they have the same *shape* (same properties/methods), regardless of their declared name or where they came from. This differs from nominally-typed languages (Java/C#), where a type must be explicitly declared as implementing an interface to be considered compatible.
```typescript
interface HasName { name: string; }
function greet(entity: HasName): string { return `Hello, ${entity.name}`; }

const dog = { name: "Rex", breed: "Labrador" }; // never declared as implementing HasName
console.log(greet(dog)); // works fine — dog structurally satisfies HasName (has a .name: string)
```
**Expected Output:** `Hello, Rex`

### Q8. What's the difference between `Promise.all`, `Promise.allSettled`, and `Promise.race`?

**Answer:** Covered with an example in Part 4 §3. `Promise.all` — fails fast on the first rejection, discarding other results. `Promise.allSettled` — always waits for every promise, giving a per-promise fulfilled/rejected status. `Promise.race` — settles as soon as the *first* promise settles (fulfilled or rejected), commonly used to implement a timeout by racing a real operation against a `setTimeout`-based rejection.

### Q9. What is the difference between `readonly` and `const`?

**Answer:** `const` prevents **reassigning the variable binding itself** — but if the value is an object/array, its contents can still be mutated (`const arr = [1,2]; arr.push(3)` is legal). `readonly` (on a property or via `Readonly<T>`/`readonly T[]`) prevents **mutating that specific property/array**, independent of how the variable holding it was declared. They solve different problems and are often used together: `const config: Readonly<Config> = {...}` prevents both reassigning `config` and mutating any of its properties.

### Q10. What are Decorators in TypeScript, and where might you see them in a testing context?

**Answer:** Decorators are a (still-experimental/stabilizing, depending on TS version and `tsconfig` flags) syntax for attaching metadata/behavior to a class, method, or property via an `@` annotation, conceptually similar to Python decorators (file 40 Part 7 §1) or Java annotations. In a testing context, you'd most commonly encounter them in frameworks built around them rather than writing your own — e.g. some BDD/TDD frameworks and dependency-injection-based test frameworks use method decorators for test registration or setup/teardown hooks. Plain `@playwright/test`/Jest, by contrast, use plain functions (`test(...)`, `describe(...)`) rather than decorators — worth clarifying in an interview that decorator usage is framework-specific, not a universal TypeScript testing pattern.

### Q11. What is the difference between `interface` merging and a `type` alias for the same purpose — can you "reopen" a `type`?

**Answer:** No — unlike `interface` (Q1's declaration-merging example), a `type` alias is a single, sealed definition; attempting to declare the same `type` name twice is a compile error (`Duplicate identifier`), not a merge. This is one of the concrete, memorizable differences worth citing directly if asked "give me one thing `interface` can do that `type` can't."

### Q12. Why does TypeScript compile to JavaScript rather than run directly, and what does `tsc` actually do?

**Answer:** Browsers and Node.js only execute JavaScript — TypeScript is a superset that adds a type system purely for **development-time** checking; `tsc` (the TypeScript compiler) **type-checks** the code and then **erases all type annotations**, emitting plain JavaScript with no trace of the type system left at runtime (aside from `enum`, which is the one construct that does emit real runtime code, per Q6). This is why a runtime `console.log(typeof someValue)` can never reveal a TypeScript-only type like an interface — those types simply don't exist anymore once compiled; `unknown` vs `any` vs a custom `interface` are all indistinguishable at runtime, existing only to help catch bugs *before* the code ever runs.
# Async Patterns & Event Loop

## Event Loop em Profundidade

O event loop do Node.js (gerenciado pelo libuv) executa em **fases** com prioridades definidas:

```
   ┌───────────────────────────┐
┌─>│        timers              │  setTimeout, setInterval
│  └───────────┬───────────────┘
│  ┌───────────┴───────────────┐
│  │     pending callbacks     │  callbacks de I/O adiadas (erros de TCP, etc.)
│  └───────────┬───────────────┘
│  ┌───────────┴───────────────┐
│  │       idle, prepare       │  uso interno do Node
│  └───────────┬───────────────┘
│  ┌───────────┴───────────────┐
│  │          poll             │  I/O events (fs, net, etc.) — fase mais longa
│  └───────────┬───────────────┘
│  ┌───────────┴───────────────┐
│  │          check            │  setImmediate
│  └───────────┬───────────────┘
│  ┌───────────┴───────────────┐
│  │      close callbacks      │  socket.on('close'), etc.
│  └───────────┘───────────────┘
│              │
│  ENTRE CADA FASE: microtask queue
│  ├── process.nextTick (maior prioridade)
│  └── Promise callbacks
│              │
└──────────────┘
```

### Ordem de Execução — Regras

```typescript
// Demonstração da ordem de execução
console.log('1 - sync');

process.nextTick(() => console.log('2 - nextTick'));

Promise.resolve().then(() => console.log('3 - Promise microtask'));

queueMicrotask(() => console.log('4 - queueMicrotask'));

setTimeout(() => console.log('5 - setTimeout'), 0);

setImmediate(() => console.log('6 - setImmediate'));

// Saída:
// 1 - sync
// 2 - nextTick       ← nextTick SEMPRE antes de Promise
// 3 - Promise microtask
// 4 - queueMicrotask ← queueMicrotask = Promise microtask (mesma fila)
// 5 - setTimeout     ← timer (pode trocar com setImmediate no top-level)
// 6 - setImmediate   ← check phase
```

### Perigo: nextTick Starvation

```typescript
// ❌ nextTick recursivo impede I/O de rodar
function bad() {
  process.nextTick(bad); // microtask queue nunca esvazia
}

// ✅ setImmediate permite I/O entre iterações
function good() {
  setImmediate(good); // executa na fase check, após poll (I/O)
}
```

---

## Promise Patterns de Alta Performance

### Promise.allSettled vs Promise.all

```typescript
// Promise.all — falha rápido (uma rejeição cancela tudo)
// Use quando TODAS precisam ter sucesso
try {
  const [users, products, orders] = await Promise.all([
    fetchUsers(),
    fetchProducts(),
    fetchOrders(),
  ]);
} catch (error) {
  // Uma falha, não sabe quais tiveram sucesso
}

// Promise.allSettled — espera TODAS terminarem
// Use quando resultados parciais são úteis
const results = await Promise.allSettled([
  fetchUsers(),
  fetchProducts(),
  fetchOrders(),
]);

const successful = results.filter(r => r.status === 'fulfilled')
  .map(r => r.value);
const failed = results.filter(r => r.status === 'rejected')
  .map(r => r.reason);
```

### Promise.any — Primeira que resolve

```typescript
// Race entre múltiplas fontes (CDN, cache, DB)
// Resolve com a primeira que tiver sucesso
try {
  const data = await Promise.any([
    fetchFromCache(key),
    fetchFromPrimary(key),
    fetchFromReplica(key),
  ]);
} catch (error) {
  // AggregateError — todas falharam
  console.error('All sources failed:', error.errors);
}
```

### Promise.race com Timeout

```typescript
function withTimeout<T>(promise: Promise<T>, ms: number, message?: string): Promise<T> {
  const timeout = new Promise<never>((_, reject) => {
    const timer = setTimeout(() => {
      reject(new Error(message ?? `Operation timed out after ${ms}ms`));
    }, ms);
    // Não impede o process de sair se a promise resolver primeiro
    if (typeof timer === 'object' && 'unref' in timer) timer.unref();
  });

  return Promise.race([promise, timeout]);
}

// Uso
const data = await withTimeout(fetch(url), 5000, 'Fetch timed out');
```

---

## AbortController — Cancelamento Cooperativo

```typescript
// Padrão moderno para cancelamento (Node 16+)
const controller = new AbortController();
const { signal } = controller;

// Timeout automático (Node 18+)
const timeoutSignal = AbortSignal.timeout(5000);

// Combinar sinais (Node 20+)
const combined = AbortSignal.any([signal, timeoutSignal]);

// Fetch com cancelamento
try {
  const response = await fetch(url, { signal: combined });
  const data = await response.json();
} catch (error) {
  if (error instanceof Error && error.name === 'AbortError') {
    console.log('Request was cancelled');
  }
}

// Cancelar manualmente
controller.abort();
// ou com razão
controller.abort(new Error('User navigated away'));
```

### AbortController em Operações Customizadas

```typescript
async function processWithCancel(
  items: string[],
  signal: AbortSignal,
): Promise<string[]> {
  const results: string[] = [];

  for (const item of items) {
    // Checa cancelamento antes de cada operação cara
    signal.throwIfAborted();

    const result = await expensiveOperation(item);
    results.push(result);
  }

  return results;
}

// EventTarget pattern para cleanup
signal.addEventListener('abort', () => {
  // Libera recursos, fecha conexões
  connection.close();
}, { once: true });
```

---

## Async Generators & Iterators

Async iterators processam dados sob demanda, sem carregar tudo em memória:

```typescript
// Async generator para paginação sob demanda
async function* paginate<T>(
  fetcher: (page: number) => Promise<{ items: T[]; hasMore: boolean }>,
): AsyncGenerator<T> {
  let page = 1;
  let hasMore = true;

  while (hasMore) {
    const result = await fetcher(page);
    for (const item of result.items) {
      yield item;
    }
    hasMore = result.hasMore;
    page++;
  }
}

// Uso — processa milhões de registros sem carregar todos em memória
for await (const user of paginate(fetchUsersPage)) {
  await processUser(user);
}
```

### Async Iterator com Backpressure

```typescript
// Rate-limited async iterator
async function* rateLimited<T>(
  source: AsyncIterable<T>,
  intervalMs: number,
): AsyncGenerator<T> {
  let lastYield = 0;

  for await (const item of source) {
    const now = Date.now();
    const elapsed = now - lastYield;

    if (elapsed < intervalMs) {
      await new Promise(resolve => setTimeout(resolve, intervalMs - elapsed));
    }

    lastYield = Date.now();
    yield item;
  }
}

// Composição de iterators (pipe-like)
async function* filter<T>(
  source: AsyncIterable<T>,
  predicate: (item: T) => boolean | Promise<boolean>,
): AsyncGenerator<T> {
  for await (const item of source) {
    if (await predicate(item)) yield item;
  }
}

async function* map<T, R>(
  source: AsyncIterable<T>,
  fn: (item: T) => R | Promise<R>,
): AsyncGenerator<R> {
  for await (const item of source) {
    yield await fn(item);
  }
}

// Pipeline de transformação
const pipeline = rateLimited(
  filter(
    map(paginate(fetchUsers), enrichUser),
    user => user.isActive,
  ),
  100, // máx 10 por segundo
);

for await (const user of pipeline) {
  await saveToDatabase(user);
}
```

---

## Controle de Concorrência Avançado

### Semáforo Assíncrono

```typescript
class AsyncSemaphore {
  private permits: number;
  private waiting: Array<() => void> = [];

  constructor(permits: number) {
    this.permits = permits;
  }

  async acquire(): Promise<void> {
    if (this.permits > 0) {
      this.permits--;
      return;
    }

    return new Promise<void>((resolve) => {
      this.waiting.push(resolve);
    });
  }

  release(): void {
    const next = this.waiting.shift();
    if (next) {
      next();
    } else {
      this.permits++;
    }
  }

  // Convenience wrapper
  async run<T>(fn: () => Promise<T>): Promise<T> {
    await this.acquire();
    try {
      return await fn();
    } finally {
      this.release();
    }
  }

  get available(): number {
    return this.permits;
  }

  get queueLength(): number {
    return this.waiting.length;
  }
}

// Uso: máximo 5 requests ao banco simultâneos
const dbSemaphore = new AsyncSemaphore(5);

const results = await Promise.all(
  queries.map(q => dbSemaphore.run(() => db.query(q))),
);
```

### Retry com Exponential Backoff

```typescript
interface RetryOptions {
  maxRetries: number;
  baseDelay: number;
  maxDelay: number;
  jitter: boolean;
  signal?: AbortSignal;
  retryIf?: (error: unknown) => boolean;
}

async function withRetry<T>(
  fn: () => Promise<T>,
  options: RetryOptions = {
    maxRetries: 3,
    baseDelay: 1000,
    maxDelay: 30_000,
    jitter: true,
  },
): Promise<T> {
  let lastError: unknown;

  for (let attempt = 0; attempt <= options.maxRetries; attempt++) {
    options.signal?.throwIfAborted();

    try {
      return await fn();
    } catch (error) {
      lastError = error;

      if (options.retryIf && !options.retryIf(error)) throw error;
      if (attempt === options.maxRetries) break;

      let delay = Math.min(
        options.baseDelay * Math.pow(2, attempt),
        options.maxDelay,
      );

      if (options.jitter) {
        delay = delay * (0.5 + Math.random() * 0.5); // jitter de 50-100%
      }

      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }

  throw lastError;
}

// Uso
const data = await withRetry(
  () => fetch(url).then(r => {
    if (!r.ok) throw new Error(`HTTP ${r.status}`);
    return r.json();
  }),
  {
    maxRetries: 3,
    baseDelay: 1000,
    maxDelay: 10_000,
    jitter: true,
    retryIf: (err) => {
      // Só retry em erros transitórios
      if (err instanceof Error && err.message.includes('HTTP 4')) return false;
      return true;
    },
  },
);
```

---

## Debounce e Throttle Assíncronos

```typescript
// Debounce que retorna Promise (resolve com o último resultado)
function asyncDebounce<T extends (...args: any[]) => Promise<any>>(
  fn: T,
  ms: number,
): (...args: Parameters<T>) => Promise<ReturnType<T>> {
  let timer: ReturnType<typeof setTimeout> | null = null;
  let pendingResolve: ((value: any) => void) | null = null;
  let pendingReject: ((error: any) => void) | null = null;

  return (...args: Parameters<T>) => {
    return new Promise((resolve, reject) => {
      if (timer) clearTimeout(timer);

      pendingResolve = resolve;
      pendingReject = reject;

      timer = setTimeout(async () => {
        try {
          const result = await fn(...args);
          pendingResolve?.(result);
        } catch (err) {
          pendingReject?.(err);
        }
      }, ms);
    });
  };
}

// Throttle assíncrono — garante que fn não execute mais que 1x a cada ms
function asyncThrottle<T extends (...args: any[]) => Promise<any>>(
  fn: T,
  ms: number,
): (...args: Parameters<T>) => Promise<Awaited<ReturnType<T>> | undefined> {
  let lastCall = 0;
  let pending: Promise<any> | null = null;

  return async (...args: Parameters<T>) => {
    const now = Date.now();
    const elapsed = now - lastCall;

    if (elapsed < ms) {
      if (!pending) {
        pending = new Promise((resolve) => {
          setTimeout(async () => {
            lastCall = Date.now();
            pending = null;
            resolve(await fn(...args));
          }, ms - elapsed);
        });
      }
      return pending;
    }

    lastCall = now;
    return fn(...args);
  };
}
```

---

## Event Loop Monitoring

```typescript
// Detectar bloqueio do event loop
function monitorEventLoop(thresholdMs = 50, intervalMs = 100) {
  let lastCheck = performance.now();

  const timer = setInterval(() => {
    const now = performance.now();
    const delay = now - lastCheck - intervalMs;

    if (delay > thresholdMs) {
      console.warn(`Event loop blocked for ${delay.toFixed(1)}ms`);
    }

    lastCheck = now;
  }, intervalMs);

  timer.unref(); // não impede process de sair

  return () => clearInterval(timer);
}

// Node 16+ — perf_hooks monitorEventLoopUtilization
import { monitorEventLoopDelay, performance } from 'node:perf_hooks';

const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();

setInterval(() => {
  console.log({
    min: histogram.min / 1e6,       // ns → ms
    max: histogram.max / 1e6,
    mean: histogram.mean / 1e6,
    p99: histogram.percentile(99) / 1e6,
    stddev: histogram.stddev / 1e6,
  });
  histogram.reset();
}, 5000).unref();

// Event loop utilization (0 = idle, 1 = 100% busy)
import { eventLoopUtilization } from 'node:perf_hooks';

const elu1 = eventLoopUtilization();
setTimeout(() => {
  const elu2 = eventLoopUtilization(elu1);
  console.log(`ELU: ${(elu2.utilization * 100).toFixed(1)}%`);
}, 5000);
```

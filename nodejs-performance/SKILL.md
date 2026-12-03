---
name: nodejs-performance
description: >
  Guia completo para otimização de performance em JavaScript/Node.js. Use esta skill SEMPRE que o usuário mencionar: performance Node.js, Worker Threads, thread pool, cluster, processamento assíncrono, event loop, streams, backpressure, pipeline, funções construtoras, protótipos, hidden classes, V8, JIT, inline caching, monomorphic, memory leak, garbage collector, WeakRef, FinalizationRegistry, SharedArrayBuffer, Atomics, profiling, benchmarking, flame graph, --inspect, libuv, microtasks, Buffer, TypedArray, zero-copy, pool de conexões, batch processing, ou qualquer tarefa que envolva tornar código Node.js mais rápido, eficiente em memória ou escalável. Também ative para diagnóstico de lentidão, alto consumo de memória, bloqueio de event loop, ou decisões entre threads, processos e async I/O.
---

# Node.js Performance Optimization Skill

Guia de referência para escrever código Node.js de alta performance, cobrindo desde o modelo de execução do V8 até padrões avançados de concorrência e processamento de dados.

---

## Modelo de Execução — Fundamentos

Node.js roda JavaScript em uma **single thread** (main thread) com um **event loop** não-bloqueante, delegando I/O para o pool de threads do libuv (padrão: 4 threads, máximo: 1024 via `UV_THREADPOOL_SIZE`).

```
┌──────────────────────────────────────┐
│           Main Thread (V8)           │
│  ┌────────────────────────────────┐  │
│  │         Event Loop             │  │
│  │  timers → pending → idle/prep  │  │
│  │  → poll → check → close        │  │
│  └────────────────────────────────┘  │
│          │              │            │
│    Microtask Queue   Macrotask Queue │
│  (Promise, queueMicrotask)  (setTimeout, setImmediate) │
└──────────────────────────────────────┘
         │                    │
   ┌─────┴────┐        ┌─────┴─────┐
   │ libuv    │        │ Worker    │
   │ Thread   │        │ Threads   │
   │ Pool     │        │ (manual)  │
   └──────────┘        └───────────┘
```

### Regras de Ouro

1. **Nunca bloqueie o event loop** — operações síncronas > 1ms devem ser offloaded
2. **I/O é async por natureza** — file system, rede, DNS usam o pool do libuv
3. **CPU-bound precisa de threads** — Worker Threads ou child processes
4. **Microtasks executam antes da próxima fase** — `Promise.then`, `queueMicrotask`, `process.nextTick` (maior prioridade)

---

## Árvore de Decisão: Qual Estratégia Usar?

```
A tarefa é...
├── I/O-bound (HTTP, DB, file system)?
│   └── Use async/await + streams quando possível
│       └── Muitas operações concorrentes? → Promise.allSettled + controle de concorrência
│
├── CPU-bound (parsing, crypto, compressão, cálculo)?
│   ├── < 5ms por operação? → Pode ficar na main thread
│   ├── > 5ms, operação isolada? → Worker Threads (worker_threads)
│   └── > 5ms, alta vazão? → Pool de Workers (Piscina/Tinypool)
│
├── Dados grandes (arquivo, stream, ETL)?
│   └── Streams com pipeline() + Transform
│       └── Precisa de paralelismo? → Streams + Worker Threads
│
└── Escalar horizontalmente?
    └── cluster module ou PM2 (1 processo por core)
```

---

## Checklist Rápido de Performance

Antes de otimizar, **meça primeiro**. Otimização prematura é a raiz de todo mal.

### CPU e Event Loop
- [ ] Nenhuma operação síncrona pesada na main thread (JSON.parse de payloads grandes, regex complexa, loops > 10k iterações)
- [ ] `UV_THREADPOOL_SIZE` ajustado se houver muitas operações de file system ou DNS
- [ ] Worker Threads para computação pesada com pool reutilizável (Piscina)
- [ ] `setImmediate()` para quebrar loops longos e devolver controle ao event loop

### Memória
- [ ] Streams em vez de `readFileSync` / buffer completo em memória
- [ ] WeakRef / WeakMap para caches que não devem impedir GC
- [ ] Evitar closures que capturam contexto desnecessário
- [ ] Monitorar heap com `process.memoryUsage()` e `--max-old-space-size`

### I/O e Rede
- [ ] Pool de conexões para banco de dados (não abrir/fechar por request)
- [ ] HTTP keep-alive habilitado (padrão no Node 19+)
- [ ] Compressão gzip/brotli no response (ou offload para reverse proxy)
- [ ] `AbortController` para cancelar requests e evitar work desnecessário

### Dados e Serialização
- [ ] `Buffer.allocUnsafe()` quando o buffer será preenchido imediatamente
- [ ] Evitar conversões desnecessárias entre string e Buffer
- [ ] JSON streaming (jsonstream, stream-json) para payloads grandes
- [ ] `structuredClone()` em vez de `JSON.parse(JSON.stringify())` para deep clone

### V8 e Código
- [ ] Funções monomórficas (mesmo tipo de argumento sempre)
- [ ] Objetos com shape estável (mesmas propriedades, mesma ordem)
- [ ] Evitar `delete obj.prop` (deoptimiza hidden class) — use `obj.prop = undefined`
- [ ] Evitar `arguments` — use rest params (`...args`)
- [ ] Evitar `try/catch` em hot paths quando possível (ou isolar em função separada)
- [ ] Preferir `for...of` ou `for` clássico sobre `.forEach()` em hot loops

---

## Padrões Essenciais — Referência Rápida

### Controle de Concorrência (sem dependência externa)

```typescript
async function processWithConcurrency<T, R>(
  items: T[],
  fn: (item: T) => Promise<R>,
  concurrency: number,
): Promise<R[]> {
  const results: R[] = [];
  let index = 0;

  async function worker() {
    while (index < items.length) {
      const i = index++;
      results[i] = await fn(items[i]);
    }
  }

  await Promise.all(Array.from({ length: concurrency }, worker));
  return results;
}

// Uso: processar 1000 URLs com no máximo 10 em paralelo
const responses = await processWithConcurrency(urls, fetch, 10);
```

### Quebrar Loop Longo com setImmediate

```typescript
async function processLargeArray<T>(
  items: T[],
  fn: (item: T) => void,
  batchSize = 1000,
): Promise<void> {
  for (let i = 0; i < items.length; i += batchSize) {
    const batch = items.slice(i, i + batchSize);
    batch.forEach(fn);

    // Devolve controle ao event loop entre batches
    if (i + batchSize < items.length) {
      await new Promise<void>((resolve) => setImmediate(resolve));
    }
  }
}
```

### Pipeline de Streams Moderno

```typescript
import { pipeline } from 'node:stream/promises';
import { createReadStream, createWriteStream } from 'node:fs';
import { createGzip } from 'node:zlib';
import { Transform } from 'node:stream';

const toUpperCase = new Transform({
  transform(chunk, encoding, callback) {
    callback(null, chunk.toString().toUpperCase());
  },
});

await pipeline(
  createReadStream('input.txt'),
  toUpperCase,
  createGzip(),
  createWriteStream('output.txt.gz'),
);
```

### Worker Thread Rápido

```typescript
import { Worker, isMainThread, parentPort, workerData } from 'node:worker_threads';

if (isMainThread) {
  // Main thread — dispara o worker
  async function runInWorker<T>(data: unknown): Promise<T> {
    return new Promise((resolve, reject) => {
      const worker = new Worker(new URL(import.meta.url));
      worker.postMessage(data);
      worker.on('message', resolve);
      worker.on('error', reject);
    });
  }

  const result = await runInWorker({ numbers: [1, 2, 3, 4, 5] });
  console.log(result); // 15
} else {
  // Worker thread
  parentPort!.on('message', (data: { numbers: number[] }) => {
    const sum = data.numbers.reduce((a, b) => a + b, 0);
    parentPort!.postMessage(sum);
  });
}
```

### Pool de Conexões — Padrão Genérico

```typescript
class ConnectionPool<T> {
  private available: T[] = [];
  private waiting: Array<(conn: T) => void> = [];

  constructor(
    private factory: () => Promise<T>,
    private destroyer: (conn: T) => Promise<void>,
    private maxSize: number,
  ) {}

  private currentSize = 0;

  async acquire(): Promise<T> {
    if (this.available.length > 0) {
      return this.available.pop()!;
    }

    if (this.currentSize < this.maxSize) {
      this.currentSize++;
      return this.factory();
    }

    // Espera uma conexão ser liberada
    return new Promise<T>((resolve) => this.waiting.push(resolve));
  }

  release(conn: T): void {
    const waiter = this.waiting.shift();
    if (waiter) {
      waiter(conn);
    } else {
      this.available.push(conn);
    }
  }

  async drain(): Promise<void> {
    await Promise.all(this.available.map(this.destroyer));
    this.available = [];
    this.currentSize = 0;
  }
}
```

---

## Funções Construtoras e Protótipos — Performance

O V8 otimiza objetos criados com **shape previsível**. Funções construtoras e classes criam objetos com hidden classes estáveis, o que é fundamental para inline caching do V8.

```typescript
// ✅ BOM — shape previsível, todas as propriedades no construtor
class Point {
  x: number;
  y: number;

  constructor(x: number, y: number) {
    this.x = x;
    this.y = y;
  }

  distanceTo(other: Point): number {
    return Math.sqrt((this.x - other.x) ** 2 + (this.y - other.y) ** 2);
  }
}

// ✅ BOM — função construtora equivalente (mesma otimização do V8)
function PointFn(this: any, x: number, y: number) {
  this.x = x;
  this.y = y;
}
PointFn.prototype.distanceTo = function (other: { x: number; y: number }) {
  return Math.sqrt((this.x - other.x) ** 2 + (this.y - other.y) ** 2);
};

// ❌ RUIM — shape dinâmica, propriedades adicionadas condicionalmente
function createPoint(x: number, y?: number) {
  const obj: any = { x };
  if (y !== undefined) obj.y = y; // shape diferente dependendo do input
  return obj;
}
```

### Por que Shapes Importam

Cada shape (hidden class) distinta gera um caminho de acesso diferente no V8. Quando uma função recebe objetos com shapes diferentes, ela se torna **polimórfica** e perde otimizações de inline caching:

```typescript
// ❌ Polimórfico — o V8 vê shapes diferentes
function getX(point: any) { return point.x; }
getX({ x: 1, y: 2 });       // shape A
getX({ x: 1, y: 2, z: 3 }); // shape B — deoptimiza
getX({ a: 1, x: 2 });       // shape C — megamorphic, muito lento

// ✅ Monomórfico — sempre a mesma shape
const points = Array.from({ length: 1000 }, (_, i) => new Point(i, i * 2));
points.forEach(p => getX(p)); // sempre Point shape, inline cached
```

---

## Referências Especializadas

Para tópicos avançados, consulte os arquivos de referência:

| Tópico | Arquivo | Quando Usar |
|---|---|---|
| Worker Threads & Concorrência | `references/worker-threads.md` | Threads, SharedArrayBuffer, Atomics, Piscina, cluster |
| Async Patterns & Event Loop | `references/async-patterns.md` | Promises, microtasks, event loop, AbortController, async generators |
| Streams & Data Processing | `references/streams.md` | Readable, Writable, Transform, pipeline, backpressure, composição |
| Memória & Garbage Collector | `references/memory-gc.md` | Leaks, WeakRef, FinalizationRegistry, heap snapshots, Buffer, TypedArray |
| V8 Internals & Otimização | `references/v8-optimization.md` | Hidden classes, inline caching, JIT, deoptimização, flags do V8 |
| Profiling & Benchmarking | `references/profiling.md` | Flame graphs, --inspect, clinic.js, autocannon, node --prof |

---

## Anti-Padrões Comuns

| Anti-Padrão | Problema | Solução |
|---|---|---|
| `JSON.parse(JSON.stringify(obj))` para deep clone | Lento, perde tipos especiais | `structuredClone(obj)` (Node 17+) |
| `readFileSync` em runtime | Bloqueia event loop | `createReadStream` + pipeline |
| `new Buffer()` | Deprecated e inseguro | `Buffer.from()` ou `Buffer.alloc()` |
| `Array.concat` em loop | O(n²) por cópia | `Array.push(...items)` ou pré-alocar |
| `delete obj.prop` | Deoptimiza hidden class | `obj.prop = undefined` |
| `for...in` em arrays | Enumera prototype chain | `for...of` ou `for` clássico |
| `Promise.all` sem limit | Pode abrir milhares de conexões | Controle de concorrência com pool |
| Criar RegExp dentro de loop | Recompila a cada iteração | Declarar fora do loop como const |
| `process.nextTick` recursivo | Starva o event loop (I/O não roda) | `setImmediate` para yield |
| `.toString()` em Buffers grandes | Copia toda a memória | Stream ou `TextDecoder` incremental |

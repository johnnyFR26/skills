# Worker Threads & Concorrência

## Worker Threads — Fundamentos

Worker Threads rodam código JavaScript em threads separadas dentro do **mesmo processo**, compartilhando memória quando necessário. Diferente de `child_process.fork()`, não há custo de spawn de processo nem serialização via IPC — a comunicação usa `MessagePort` com transferência ou clone estruturado.

### Quando Usar

| Cenário | Mecanismo |
|---|---|
| CPU-bound isolado (hash, compressão, parsing) | Worker Thread único |
| CPU-bound com alta vazão | Pool de Workers (Piscina/Tinypool) |
| Escalar HTTP para múltiplos cores | `cluster` module ou PM2 |
| I/O paralelo (fetch, DB queries) | `Promise.all` / async concurrency |
| Background job pesado (ETL, ML inference) | Worker Thread + SharedArrayBuffer |

### Anatomia de um Worker

```typescript
// main.ts
import { Worker } from 'node:worker_threads';
import { cpus } from 'node:os';

interface WorkerResult {
  hash: string;
  duration: number;
}

function createHashWorker(data: string): Promise<WorkerResult> {
  return new Promise((resolve, reject) => {
    const worker = new Worker(new URL('./hash-worker.ts', import.meta.url));

    // Timeout para evitar workers pendurados
    const timeout = setTimeout(() => {
      worker.terminate();
      reject(new Error('Worker timeout'));
    }, 30_000);

    worker.on('message', (result: WorkerResult) => {
      clearTimeout(timeout);
      resolve(result);
    });

    worker.on('error', (err) => {
      clearTimeout(timeout);
      reject(err);
    });

    worker.on('exit', (code) => {
      if (code !== 0) {
        clearTimeout(timeout);
        reject(new Error(`Worker exited with code ${code}`));
      }
    });

    worker.postMessage(data);
  });
}

// hash-worker.ts
import { parentPort } from 'node:worker_threads';
import { createHash } from 'node:crypto';

parentPort!.on('message', (data: string) => {
  const start = performance.now();
  const hash = createHash('sha256').update(data).digest('hex');
  const duration = performance.now() - start;

  parentPort!.postMessage({ hash, duration });
});
```

---

## Pool de Workers com Piscina

Criar um Worker Thread por tarefa é caro (~5ms de overhead). Para alta vazão, use um **pool reutilizável**.

```bash
npm i piscina
```

```typescript
// pool.ts
import Piscina from 'piscina';
import { cpus } from 'node:os';

const pool = new Piscina({
  filename: new URL('./compute-worker.ts', import.meta.url).href,
  maxThreads: cpus().length,       // 1 thread por core
  minThreads: Math.ceil(cpus().length / 2), // pré-aquece metade
  idleTimeout: 30_000,             // mata threads ociosas após 30s
  maxQueue: 'auto',                // limita fila para evitar OOM
  concurrentTasksPerWorker: 1,     // 1 tarefa por thread (CPU-bound)
});

// Uso
const results = await Promise.all(
  items.map((item) => pool.run(item)),
);

// Métricas
console.log({
  completed: pool.completed,
  utilization: pool.utilization, // 0-1, fração de tempo que threads estão ocupadas
  waitTime: pool.waitTime,
  runTime: pool.runTime,
});

// Graceful shutdown
process.on('SIGTERM', async () => {
  await pool.destroy();
  process.exit(0);
});
```

```typescript
// compute-worker.ts — cada export default é uma tarefa
export default function processItem(item: { data: number[] }): number {
  // Computação pesada aqui — roda em thread separada
  return item.data.reduce((sum, n) => sum + fibonacci(n), 0);
}

function fibonacci(n: number): number {
  if (n <= 1) return n;
  let a = 0, b = 1;
  for (let i = 2; i <= n; i++) {
    [a, b] = [b, a + b];
  }
  return b;
}
```

### Piscina vs Tinypool

| Feature | Piscina | Tinypool |
|---|---|---|
| Maturidade | Maduro, usado pelo Vitest | Fork leve do Piscina |
| ESM nativo | Sim | Sim |
| Task cancellation | `AbortController` | `AbortController` |
| Métricas built-in | Sim (utilization, waitTime) | Básicas |
| Tamanho | ~15KB | ~8KB |
| Recomendação | Produção com métricas | Projetos leves/testes |

---

## SharedArrayBuffer & Atomics

Para dados numéricos grandes (matrizes, imagens, buffers de áudio), **SharedArrayBuffer** evita cópia entre threads.

```typescript
// main.ts
import { Worker } from 'node:worker_threads';

// Cria buffer compartilhado (1 milhão de int32 = 4MB)
const sharedBuffer = new SharedArrayBuffer(1_000_000 * Int32Array.BYTES_PER_ELEMENT);
const sharedArray = new Int32Array(sharedBuffer);

// Preenche os dados
for (let i = 0; i < sharedArray.length; i++) {
  sharedArray[i] = Math.random() * 1000 | 0;
}

// Distribui trabalho entre N workers
const NUM_WORKERS = 4;
const chunkSize = Math.ceil(sharedArray.length / NUM_WORKERS);

const promises = Array.from({ length: NUM_WORKERS }, (_, i) => {
  return new Promise<number>((resolve, reject) => {
    const worker = new Worker(new URL('./sum-worker.ts', import.meta.url));
    worker.postMessage({
      buffer: sharedBuffer,  // zero-copy — passa referência, não cópia
      start: i * chunkSize,
      end: Math.min((i + 1) * chunkSize, sharedArray.length),
    });
    worker.on('message', resolve);
    worker.on('error', reject);
  });
});

const partialSums = await Promise.all(promises);
const totalSum = partialSums.reduce((a, b) => a + b, 0);
```

```typescript
// sum-worker.ts
import { parentPort } from 'node:worker_threads';

parentPort!.on('message', ({ buffer, start, end }: {
  buffer: SharedArrayBuffer;
  start: number;
  end: number;
}) => {
  const view = new Int32Array(buffer);
  let sum = 0;
  for (let i = start; i < end; i++) {
    sum += view[i];
  }
  parentPort!.postMessage(sum);
});
```

### Atomics para Sincronização

```typescript
// Contador atômico compartilhado entre threads
const counterBuffer = new SharedArrayBuffer(Int32Array.BYTES_PER_ELEMENT);
const counter = new Int32Array(counterBuffer);

// Em qualquer thread — incremento thread-safe
Atomics.add(counter, 0, 1);

// Leitura thread-safe
const value = Atomics.load(counter, 0);

// Espera condicional (bloqueia a thread até o valor mudar)
// Útil para sincronização produtor/consumidor
Atomics.wait(counter, 0, expectedValue);     // bloqueia
Atomics.notify(counter, 0, 1);               // acorda 1 thread

// Compare-and-swap para operações atômicas complexas
const old = Atomics.compareExchange(counter, 0, expected, newValue);
if (old === expected) {
  // swap aconteceu
}
```

### Transferência vs Clone

```typescript
// CLONE — copia os dados (seguro, mas lento para dados grandes)
worker.postMessage({ data: largeBuffer });

// TRANSFERÊNCIA — move ownership (zero-copy, buffer fica inacessível no sender)
const buffer = new ArrayBuffer(1024 * 1024); // 1MB
worker.postMessage(buffer, [buffer]);
// buffer.byteLength === 0 após transferência

// SharedArrayBuffer — compartilha sem mover (ambas threads acessam)
const shared = new SharedArrayBuffer(1024 * 1024);
worker.postMessage({ buffer: shared }); // referência compartilhada
```

---

## MessageChannel para Comunicação Direta

```typescript
import { Worker, MessageChannel } from 'node:worker_threads';

// Canal dedicado entre dois workers
const { port1, port2 } = new MessageChannel();

const worker1 = new Worker(new URL('./worker1.ts', import.meta.url));
const worker2 = new Worker(new URL('./worker2.ts', import.meta.url));

// Transfere cada porta para um worker
worker1.postMessage({ port: port1 }, [port1]);
worker2.postMessage({ port: port2 }, [port2]);

// Agora worker1 e worker2 se comunicam diretamente, sem passar pela main thread
```

---

## Cluster Module — Escalar HTTP

Para escalar um servidor HTTP para múltiplos cores, `cluster` faz fork do processo:

```typescript
import cluster from 'node:cluster';
import { cpus } from 'node:os';
import { createServer } from 'node:http';

if (cluster.isPrimary) {
  const numCPUs = cpus().length;
  console.log(`Primary ${process.pid} starting ${numCPUs} workers`);

  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died (${signal || code}). Restarting...`);
    cluster.fork(); // auto-restart
  });

  // Graceful shutdown
  process.on('SIGTERM', () => {
    for (const id in cluster.workers) {
      cluster.workers[id]?.process.kill('SIGTERM');
    }
  });
} else {
  createServer((req, res) => {
    res.writeHead(200);
    res.end(`Worker ${process.pid}\n`);
  }).listen(3000);

  console.log(`Worker ${process.pid} started`);
}
```

### Cluster vs Worker Threads

| Aspecto | Cluster | Worker Threads |
|---|---|---|
| Isolamento | Processo separado (memória isolada) | Thread (mesmo processo, pode compartilhar memória) |
| Overhead de criação | Alto (~30ms) | Médio (~5ms) |
| Comunicação | IPC serializado | MessagePort / SharedArrayBuffer |
| Uso ideal | Escalar HTTP servers | CPU-bound paralelo |
| Crash isolation | Worker morre, outros continuam | Thread crash pode derrubar o processo |
| Socket sharing | Sim (round-robin automático) | Não (precisa passar via MessageChannel) |

---

## BroadcastChannel — Pub/Sub entre Threads

```typescript
// Node 18+ — comunicação broadcast entre todas as threads
import { BroadcastChannel } from 'node:worker_threads';

// Em qualquer thread
const channel = new BroadcastChannel('config-updates');

// Publicar
channel.postMessage({ key: 'rateLimit', value: 100 });

// Assinar (todas as threads recebem)
channel.onmessage = (event) => {
  console.log('Config updated:', event.data);
};

// Fechar quando não precisar mais
channel.close();
```

---

## Padrões de Produção

### Worker com Graceful Shutdown

```typescript
// worker.ts com cleanup adequado
import { parentPort } from 'node:worker_threads';

let isShuttingDown = false;

parentPort!.on('message', async (msg) => {
  if (msg === 'shutdown') {
    isShuttingDown = true;
    // Finaliza trabalho em andamento, fecha conexões
    await cleanup();
    parentPort!.postMessage('shutdown-complete');
    return;
  }

  if (isShuttingDown) return; // rejeita novas tarefas

  try {
    const result = await processTask(msg);
    parentPort!.postMessage({ success: true, result });
  } catch (error) {
    parentPort!.postMessage({
      success: false,
      error: error instanceof Error ? error.message : String(error),
    });
  }
});
```

### Padrão Producer-Consumer com SharedArrayBuffer

```typescript
// Ring buffer lock-free para comunicação de alta performance entre threads
class SharedRingBuffer {
  private buffer: Int32Array;
  private head: Int32Array; // posição de escrita (atômica)
  private tail: Int32Array; // posição de leitura (atômica)
  private capacity: number;

  constructor(capacity: number, sharedMeta?: SharedArrayBuffer, sharedData?: SharedArrayBuffer) {
    this.capacity = capacity;
    const metaBuffer = sharedMeta ?? new SharedArrayBuffer(2 * Int32Array.BYTES_PER_ELEMENT);
    const dataBuffer = sharedData ?? new SharedArrayBuffer(capacity * Int32Array.BYTES_PER_ELEMENT);
    this.head = new Int32Array(metaBuffer, 0, 1);
    this.tail = new Int32Array(metaBuffer, 4, 1);
    this.buffer = new Int32Array(dataBuffer);
  }

  enqueue(value: number): boolean {
    const head = Atomics.load(this.head, 0);
    const nextHead = (head + 1) % this.capacity;
    if (nextHead === Atomics.load(this.tail, 0)) return false; // cheio
    this.buffer[head] = value;
    Atomics.store(this.head, 0, nextHead);
    Atomics.notify(this.tail, 0); // acorda consumidor
    return true;
  }

  dequeue(): number | null {
    const tail = Atomics.load(this.tail, 0);
    if (tail === Atomics.load(this.head, 0)) return null; // vazio
    const value = this.buffer[tail];
    Atomics.store(this.tail, 0, (tail + 1) % this.capacity);
    return value;
  }
}
```

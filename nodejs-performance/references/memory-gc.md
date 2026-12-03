# Memória & Garbage Collector

## Modelo de Memória do V8

```
┌─────────────────────────────────────────────────┐
│                 V8 Heap                         │
│  ┌──────────┐  ┌──────────────────────────────┐ │
│  │  Young    │  │        Old Generation         │ │
│  │  Gen      │  │  ┌────────────┐ ┌──────────┐ │ │
│  │ ┌──────┐  │  │  │  Old Space  │ │ Large    │ │ │
│  │ │Semi- │  │  │  │ (objetos   │ │ Object   │ │ │
│  │ │space │  │  │  │ que sobre- │ │ Space    │ │ │
│  │ │(new) │  │  │  │ viveram    │ │ (> 1MB)  │ │ │
│  │ └──────┘  │  │  │ GC young)  │ └──────────┘ │ │
│  └──────────┘  │  └────────────┘               │ │
│                │  ┌────────────┐ ┌──────────┐  │ │
│                │  │  Code      │ │  Map     │  │ │
│                │  │  Space     │ │  Space   │  │ │
│                │  └────────────┘ └──────────┘  │ │
│                └──────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

### Ciclo de Vida

1. **Objetos novos** → Young Generation (semi-space) — GC rápido (~1ms Scavenge)
2. **Sobrevivem 2 Scavenges** → promovidos para Old Generation
3. **Old Generation cheia** → Mark-Sweep-Compact (~10-100ms, pode pausar)
4. **Objetos grandes (> ~524KB)** → Large Object Space direto

### Limites de Heap

```bash
# Padrão: ~1.7GB em 64-bit
# Aumentar para processamento pesado
node --max-old-space-size=4096 app.js  # 4GB
node --max-old-space-size=8192 app.js  # 8GB

# Verificar uso atual
node -e "console.log(v8.getHeapStatistics())"
```

---

## Monitoramento de Memória

### process.memoryUsage()

```typescript
function logMemory(label: string) {
  const usage = process.memoryUsage();
  console.log(label, {
    rss: `${(usage.rss / 1024 / 1024).toFixed(1)}MB`,           // Resident Set Size (total do processo)
    heapTotal: `${(usage.heapTotal / 1024 / 1024).toFixed(1)}MB`, // Heap alocado pelo V8
    heapUsed: `${(usage.heapUsed / 1024 / 1024).toFixed(1)}MB`,   // Heap efetivamente usado
    external: `${(usage.external / 1024 / 1024).toFixed(1)}MB`,   // C++ objects ligados a JS
    arrayBuffers: `${(usage.arrayBuffers / 1024 / 1024).toFixed(1)}MB`, // ArrayBuffer/SharedArrayBuffer
  });
}

// Monitoramento periódico
setInterval(() => logMemory('periodic'), 30_000).unref();
```

### Detectar Memory Leak

```typescript
class MemoryLeakDetector {
  private samples: number[] = [];
  private readonly maxSamples = 10;
  private readonly growthThreshold = 0.1; // 10% de crescimento por amostra

  check(): { leaking: boolean; trend: string } {
    const heapUsed = process.memoryUsage().heapUsed;
    this.samples.push(heapUsed);

    if (this.samples.length > this.maxSamples) {
      this.samples.shift();
    }

    if (this.samples.length < 3) {
      return { leaking: false, trend: 'insufficient data' };
    }

    // Verificar tendência de crescimento consistente
    let growthCount = 0;
    for (let i = 1; i < this.samples.length; i++) {
      const growth = (this.samples[i] - this.samples[i - 1]) / this.samples[i - 1];
      if (growth > this.growthThreshold) growthCount++;
    }

    const leaking = growthCount > this.samples.length * 0.7;
    const totalGrowth = (
      (this.samples[this.samples.length - 1] - this.samples[0]) /
      this.samples[0] * 100
    ).toFixed(1);

    return {
      leaking,
      trend: `${totalGrowth}% over ${this.samples.length} samples`,
    };
  }
}
```

---

## WeakRef & FinalizationRegistry (Node 14+)

### WeakRef — Referência Fraca

WeakRef mantém referência a um objeto **sem impedir que o GC o colete**.

```typescript
// Cache que não impede GC
class WeakCache<K, V extends object> {
  private cache = new Map<K, WeakRef<V>>();
  private registry: FinalizationRegistry<K>;

  constructor() {
    // Limpa a entrada do Map quando o objeto é coletado
    this.registry = new FinalizationRegistry((key: K) => {
      const ref = this.cache.get(key);
      // Só deleta se a ref realmente foi coletada (evita race condition)
      if (ref && ref.deref() === undefined) {
        this.cache.delete(key);
      }
    });
  }

  set(key: K, value: V): void {
    const existing = this.cache.get(key)?.deref();
    if (existing) {
      // Desregistra o antigo antes de registrar o novo
      this.registry.unregister(existing);
    }

    this.cache.set(key, new WeakRef(value));
    this.registry.register(value, key, value); // value como unregister token
  }

  get(key: K): V | undefined {
    const ref = this.cache.get(key);
    if (!ref) return undefined;

    const value = ref.deref();
    if (value === undefined) {
      // Objeto foi coletado pelo GC
      this.cache.delete(key);
      return undefined;
    }

    return value;
  }

  has(key: K): boolean {
    return this.get(key) !== undefined;
  }

  get size(): number {
    // Conta pode estar inflada se GC não rodou ainda
    return this.cache.size;
  }
}

// Uso: cache de resultados de DB que não impede GC sob pressão de memória
const queryCache = new WeakCache<string, Record<string, unknown>>();
queryCache.set('user:123', { id: 123, name: 'João' });

const cached = queryCache.get('user:123');
if (cached) {
  // hit — usa o cache
} else {
  // miss — busca no banco (GC pode ter coletado)
}
```

### WeakMap & WeakSet — Padrões Comuns

```typescript
// Metadados associados a objetos sem impedir GC
const metadata = new WeakMap<object, { createdAt: number; source: string }>();

function track(obj: object, source: string) {
  metadata.set(obj, { createdAt: Date.now(), source });
}

function getMetadata(obj: object) {
  return metadata.get(obj); // undefined se obj foi coletado
}

// Private data pattern
const _private = new WeakMap<object, { password: string }>();

class User {
  name: string;

  constructor(name: string, password: string) {
    this.name = name;
    _private.set(this, { password }); // não acessível de fora
  }

  verifyPassword(input: string): boolean {
    return _private.get(this)!.password === input;
  }
}
```

---

## Buffer & TypedArray — Performance

### Alocação Eficiente

```typescript
// Buffer.alloc(size) — inicializa com zeros (seguro, mais lento)
const safe = Buffer.alloc(1024);

// Buffer.allocUnsafe(size) — NÃO inicializa (pode ter dados antigos, mais rápido)
// Use APENAS quando for preencher imediatamente
const fast = Buffer.allocUnsafe(1024);
fast.fill(0); // ou preencher com dados

// Buffer.allocUnsafeSlow(size) — sem pool, para buffers grandes
// Buffers normais vêm de um pool de 8KB
const large = Buffer.allocUnsafeSlow(1024 * 1024); // 1MB fora do pool

// Buffer.from — mais eficiente para dados existentes
const fromString = Buffer.from('hello', 'utf-8');
const fromArray = Buffer.from([0x48, 0x65, 0x6c, 0x6c, 0x6f]);
```

### Evitar Cópias Desnecessárias

```typescript
// ❌ Copia dados em cada conversão
const str = buffer.toString('utf-8');
const newBuffer = Buffer.from(str, 'utf-8');

// ✅ Trabalhar diretamente com o buffer
// slice() retorna view do mesmo buffer (zero-copy)
const header = buffer.subarray(0, 4); // Node 17+: use subarray em vez de slice
const payload = buffer.subarray(4);

// ✅ Concatenar eficientemente
// ❌ concat em loop — O(n²)
let result = Buffer.alloc(0);
for (const chunk of chunks) {
  result = Buffer.concat([result, chunk]); // copia tudo a cada iteração
}

// ✅ Pré-alocar e copiar uma vez
const totalLength = chunks.reduce((sum, c) => sum + c.length, 0);
const result2 = Buffer.allocUnsafe(totalLength);
let offset = 0;
for (const chunk of chunks) {
  chunk.copy(result2, offset);
  offset += chunk.length;
}

// ✅ Ou simplesmente
const result3 = Buffer.concat(chunks); // já otimizado internamente
```

### TypedArray para Dados Numéricos

```typescript
// TypedArrays são mais rápidos que arrays normais para dados numéricos
// porque o V8 os armazena como memória contígua nativa

// Float64Array para cálculos de ponto flutuante
const coordinates = new Float64Array(1_000_000 * 2); // x,y pairs
for (let i = 0; i < coordinates.length; i += 2) {
  coordinates[i] = Math.random() * 100;     // x
  coordinates[i + 1] = Math.random() * 100; // y
}

// Int32Array para contadores/índices
const histogram = new Int32Array(256); // 256 bins
for (const byte of inputBuffer) {
  histogram[byte]++; // acesso direto por índice, sem boxing
}

// DataView para dados binários com endianness misto
const view = new DataView(buffer.buffer, buffer.byteOffset, buffer.byteLength);
const magic = view.getUint32(0, false);       // big-endian
const version = view.getUint16(4, true);       // little-endian
const timestamp = view.getBigInt64(6, true);   // 64-bit int
```

---

## Padrões de Memory Leak Comuns

### 1. Event Listeners Não Removidos

```typescript
// ❌ Listener acumula a cada request
class RequestHandler {
  handle(req: IncomingMessage) {
    process.on('SIGTERM', () => {
      req.destroy(); // closure captura req — req nunca é coletado
    });
  }
}

// ✅ Remover listener quando não for mais necessário
class RequestHandler {
  handle(req: IncomingMessage) {
    const cleanup = () => req.destroy();
    process.on('SIGTERM', cleanup);

    req.on('close', () => {
      process.removeListener('SIGTERM', cleanup);
    });
  }
}

// ✅ Ou usar AbortController
class RequestHandler {
  handle(req: IncomingMessage, signal: AbortSignal) {
    signal.addEventListener('abort', () => req.destroy(), { once: true });
  }
}
```

### 2. Closures que Capturam Contexto

```typescript
// ❌ Closure captura todo o escopo, incluindo largeData
function processData(largeData: Buffer) {
  const id = extractId(largeData);

  return function callback() {
    // Só usa id, mas largeData fica retido pela closure
    console.log(`Processing ${id}`);
  };
}

// ✅ Extrair só o necessário antes da closure
function processData(largeData: Buffer) {
  const id = extractId(largeData);
  // largeData não é referenciado na closure
  return createCallback(id);
}

function createCallback(id: string) {
  return function callback() {
    console.log(`Processing ${id}`);
  };
}
```

### 3. Cache Sem Limite

```typescript
// ❌ Map cresce indefinidamente
const cache = new Map<string, object>();
function getUser(id: string) {
  if (!cache.has(id)) {
    cache.set(id, fetchUser(id)); // nunca remove entradas antigas
  }
  return cache.get(id);
}

// ✅ LRU Cache com limite
class LRUCache<K, V> {
  private cache = new Map<K, V>();

  constructor(private maxSize: number) {}

  get(key: K): V | undefined {
    const value = this.cache.get(key);
    if (value !== undefined) {
      // Move para o final (mais recente)
      this.cache.delete(key);
      this.cache.set(key, value);
    }
    return value;
  }

  set(key: K, value: V): void {
    if (this.cache.has(key)) {
      this.cache.delete(key);
    } else if (this.cache.size >= this.maxSize) {
      // Remove o mais antigo (primeiro do Map)
      const oldest = this.cache.keys().next().value!;
      this.cache.delete(oldest);
    }
    this.cache.set(key, value);
  }

  get size(): number {
    return this.cache.size;
  }
}
```

### 4. Timers Não Limpos

```typescript
// ❌ setInterval persiste mesmo quando o objeto não é mais necessário
class Poller {
  private timer: NodeJS.Timeout;

  constructor() {
    this.timer = setInterval(() => this.poll(), 5000);
  }

  private poll() {
    // referência ao this mantém o Poller vivo
  }
}

// ✅ Cleanup explícito + unref para não bloquear exit
class Poller {
  private timer: NodeJS.Timeout;

  constructor() {
    this.timer = setInterval(() => this.poll(), 5000);
    this.timer.unref(); // não impede process.exit
  }

  destroy() {
    clearInterval(this.timer);
  }

  [Symbol.dispose]() {
    this.destroy();
  }
}

// Node 20+ — using para auto-cleanup
{
  using poller = new Poller();
  // ... usa o poller
} // poller.destroy() chamado automaticamente
```

---

## Heap Snapshot & Diagnóstico

### Capturar Heap Snapshot

```typescript
import v8 from 'node:v8';
import { writeFileSync } from 'node:fs';

// Snapshot programático
function takeHeapSnapshot(filename?: string) {
  const name = filename ?? `heap-${Date.now()}.heapsnapshot`;
  v8.writeHeapSnapshot(name);
  console.log(`Heap snapshot written to ${name}`);
  return name;
}

// Trigger via signal (produção)
process.on('SIGUSR2', () => {
  takeHeapSnapshot();
});

// Via endpoint HTTP
app.get('/debug/heap', (req, res) => {
  const filename = takeHeapSnapshot();
  res.json({ file: filename, memory: process.memoryUsage() });
});
```

### Analisar no Chrome DevTools

```bash
# 1. Capturar snapshot
node --inspect app.js
# ou
kill -USR2 <pid>

# 2. Abrir Chrome → chrome://inspect
# 3. Memory tab → Load → selecionar .heapsnapshot
# 4. Comparison view entre 2 snapshots mostra objetos que cresceram
```

### GC Manual (apenas para diagnóstico)

```bash
node --expose-gc app.js
```

```typescript
// Forçar GC para medir memória "real" (apenas em desenvolvimento)
declare const global: { gc?: () => void };

function measureMemory(): number {
  if (global.gc) global.gc(); // força coleta antes de medir
  return process.memoryUsage().heapUsed;
}

// Medir leak entre operações
const before = measureMemory();
await suspectOperation();
const after = measureMemory();
console.log(`Memory delta: ${((after - before) / 1024 / 1024).toFixed(2)}MB`);
```

---

## Explicit Resource Management (Node 20+)

```typescript
// Symbol.dispose e Symbol.asyncDispose para cleanup automático

class DatabaseConnection {
  async query(sql: string) { /* ... */ }

  [Symbol.asyncDispose]() {
    return this.close();
  }

  async close() {
    // libera conexão
  }
}

class FileHandle {
  [Symbol.dispose]() {
    this.closeSync();
  }
  closeSync() { /* ... */ }
}

// Uso com 'using' — cleanup automático no fim do bloco
{
  await using db = await getConnection();
  await db.query('SELECT 1');
} // db.close() chamado automaticamente

{
  using file = openFileSync('data.txt');
  // ... lê o arquivo
} // file.closeSync() chamado automaticamente
```

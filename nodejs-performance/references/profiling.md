# Profiling & Benchmarking

## Estratégia de Profiling

```
1. MEDIR  → identificar onde está o gargalo (CPU? memória? I/O? event loop?)
2. ISOLAR → reproduzir em benchmark controlado
3. OTIMIZAR → aplicar a mudança
4. VALIDAR → medir novamente, confirmar melhoria
```

**Regra de ouro: nunca otimize sem medir primeiro.**

---

## CPU Profiling

### V8 Profiler Built-in

```bash
# Gerar profile de CPU (V8 log)
node --prof app.js
# Processar o log gerado (isolate-*.log)
node --prof-process isolate-*.log > profile.txt
```

```
# Output mostra funções por tempo de CPU:
[JavaScript]:
   ticks  total  nonlib   name
   2500   45.2%  48.1%    processItem (app.js:42:3)
    800   14.5%  15.4%    parseJSON (lib/parser.js:12:5)
    ...

[C++]:
   ticks  total  nonlib   name
    500    9.1%          node::crypto::Hash::HashUpdate
```

### Chrome DevTools (Interativo)

```bash
# Iniciar com inspector
node --inspect app.js
# Ou com break no início
node --inspect-brk app.js
```

1. Abrir `chrome://inspect` no Chrome
2. Performance tab → Record → reproduzir o cenário → Stop
3. Flame chart mostra hierarquia de chamadas e tempo de CPU

### Programático — node:perf_hooks

```typescript
import { performance, PerformanceObserver } from 'node:perf_hooks';

// Marcar e medir spans
performance.mark('start-process');
await processData();
performance.mark('end-process');

performance.measure('process-duration', 'start-process', 'end-process');

// Observer para coletar métricas automaticamente
const obs = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(`${entry.name}: ${entry.duration.toFixed(2)}ms`);
  }
});
obs.observe({ entryTypes: ['measure', 'function'] });

// Wrapper para medir funções automaticamente
function timedFunction<T extends (...args: any[]) => any>(
  name: string,
  fn: T,
): T {
  return performance.timerify(fn) as unknown as T;
}

const measuredProcess = timedFunction('processItem', processItem);
```

### console.time (Simple)

```typescript
// Simples e efetivo para debug
console.time('db-query');
const results = await db.query('SELECT * FROM users');
console.timeEnd('db-query'); // db-query: 42.123ms

// Com labels para operações concorrentes
for (const id of userIds) {
  console.time(`user-${id}`);
  await processUser(id);
  console.timeEnd(`user-${id}`);
}
```

---

## Memory Profiling

### Heap Snapshots

```bash
# Via flag (gera snapshot quando OOM)
node --heap-prof app.js

# Via signal
kill -USR2 $(pidof node)
```

```typescript
import v8 from 'node:v8';

// Snapshot programático
v8.writeHeapSnapshot(); // gera Heap-{date}-{pid}-{seq}.heapsnapshot

// Comparação de snapshots (detectar leak)
// 1. Capturar snapshot baseline
v8.writeHeapSnapshot('baseline.heapsnapshot');

// 2. Executar operações suspeitas
await suspectOperation();

// 3. Forçar GC e capturar segundo snapshot
if (global.gc) global.gc();
v8.writeHeapSnapshot('after.heapsnapshot');

// 4. Carregar ambos no Chrome DevTools → Comparison view
```

### Heap Statistics

```typescript
import v8 from 'node:v8';

function getHeapInfo() {
  const stats = v8.getHeapStatistics();
  return {
    heapTotal: `${(stats.total_heap_size / 1024 / 1024).toFixed(1)}MB`,
    heapUsed: `${(stats.used_heap_size / 1024 / 1024).toFixed(1)}MB`,
    heapLimit: `${(stats.heap_size_limit / 1024 / 1024).toFixed(0)}MB`,
    external: `${(stats.external_memory / 1024 / 1024).toFixed(1)}MB`,
    malloced: `${(stats.malloced_memory / 1024 / 1024).toFixed(1)}MB`,
  };
}

// Heap spaces detalhados
const spaces = v8.getHeapSpaceStatistics();
for (const space of spaces) {
  console.log(
    `${space.space_name}: ${(space.space_used_size / 1024 / 1024).toFixed(1)}MB / ${(space.space_size / 1024 / 1024).toFixed(1)}MB`,
  );
}
// Saída:
// new_space: 1.0MB / 2.0MB
// old_space: 45.3MB / 52.0MB
// code_space: 2.1MB / 3.0MB
// large_object_space: 12.5MB / 12.6MB
```

---

## Flame Graphs

### Com clinic.js (Recomendado)

```bash
npm i -g clinic

# Flame graph de CPU
clinic flame -- node app.js
# → Abre browser com flame graph interativo

# Bubbleprof — visualiza async operations
clinic bubbleprof -- node app.js

# Doctor — diagnóstico geral (CPU, memory, event loop, handles)
clinic doctor -- node app.js
```

### Com 0x (Leve)

```bash
npm i -g 0x

# Gera flame graph automaticamente
0x app.js
# Ctrl+C para parar → abre flamegraph no browser

# Com servidor HTTP (perfil sob carga)
0x -- node server.js &
autocannon -c 100 -d 10 http://localhost:3000
kill -SIGINT $(pidof node)
```

### Perf (Linux) + FlameGraph

```bash
# Coletar profile com perf
perf record -F 99 -p $(pidof node) -g -- sleep 30

# Gerar flame graph
perf script | stackcollapse-perf.pl | flamegraph.pl > flame.svg
```

---

## Benchmarking HTTP

### Autocannon (Node-based)

```bash
npm i -g autocannon

# Benchmark básico: 10 conexões, 10 segundos
autocannon -c 10 -d 10 http://localhost:3000/api/users

# Benchmark pesado: 100 conexões, pipeline de 10 requests
autocannon -c 100 -p 10 -d 30 http://localhost:3000/api/users

# Com payload POST
autocannon -c 50 -d 10 -m POST \
  -H "Content-Type: application/json" \
  -b '{"name":"test"}' \
  http://localhost:3000/api/users
```

```typescript
// Autocannon programático
import autocannon from 'autocannon';

const result = await autocannon({
  url: 'http://localhost:3000/api/users',
  connections: 100,
  duration: 10,
  pipelining: 1,
});

console.log({
  requests: result.requests.average,     // req/s
  latency: result.latency.p99,           // p99 em ms
  throughput: result.throughput.average,  // bytes/s
  errors: result.errors,
  timeouts: result.timeouts,
});
```

### Comparação de Ferramentas

| Ferramenta | Linguagem | Uso Ideal |
|---|---|---|
| autocannon | Node.js | Benchmark HTTP, integração com CI |
| wrk | C | Benchmark HTTP de alta performance |
| k6 | Go | Load testing com scripts JS |
| artillery | Node.js | Cenários complexos, protocolos variados |

---

## Microbenchmarking

### Benchmark Correto com Warmup

```typescript
// ❌ Microbenchmark ingênuo — não considera JIT warmup
console.time('test');
for (let i = 0; i < 1000; i++) fn();
console.timeEnd('test');

// ✅ Benchmark adequado
function benchmark(
  name: string,
  fn: () => void,
  iterations = 1_000_000,
  warmup = 100_000,
) {
  // Warmup — deixa o JIT otimizar
  for (let i = 0; i < warmup; i++) fn();

  // GC antes de medir (se disponível)
  if (global.gc) global.gc();

  const times: number[] = [];
  const batches = 10;
  const batchSize = Math.floor(iterations / batches);

  for (let batch = 0; batch < batches; batch++) {
    const start = performance.now();
    for (let i = 0; i < batchSize; i++) fn();
    times.push(performance.now() - start);
  }

  times.sort((a, b) => a - b);
  const median = times[Math.floor(times.length / 2)];
  const mean = times.reduce((a, b) => a + b) / times.length;
  const opsPerSec = Math.round(batchSize / (median / 1000));

  console.log(`${name}:
  ops/sec: ${opsPerSec.toLocaleString()}
  median: ${median.toFixed(3)}ms per ${batchSize.toLocaleString()} ops
  mean:   ${mean.toFixed(3)}ms
  min:    ${times[0].toFixed(3)}ms
  max:    ${times[times.length - 1].toFixed(3)}ms`);
}
```

### tinybench (Lib de Benchmark Moderna)

```bash
npm i tinybench
```

```typescript
import { Bench } from 'tinybench';

const bench = new Bench({ warmupIterations: 1000, iterations: 10000 });

bench
  .add('Object.keys + for', () => {
    const keys = Object.keys(largeObj);
    for (let i = 0; i < keys.length; i++) {
      void largeObj[keys[i]];
    }
  })
  .add('for...in', () => {
    for (const key in largeObj) {
      void largeObj[key];
    }
  })
  .add('Object.entries + destructure', () => {
    for (const [key, value] of Object.entries(largeObj)) {
      void value;
    }
  });

await bench.run();
console.table(bench.table());
```

---

## Event Loop Diagnostics

### Detectar Event Loop Lag

```typescript
import { monitorEventLoopDelay } from 'node:perf_hooks';

// Histogram de alta resolução
const h = monitorEventLoopDelay({ resolution: 20 }); // 20ms buckets
h.enable();

// Expor via endpoint de métricas
app.get('/metrics/event-loop', (req, res) => {
  res.json({
    min: (h.min / 1e6).toFixed(2) + 'ms',
    max: (h.max / 1e6).toFixed(2) + 'ms',
    mean: (h.mean / 1e6).toFixed(2) + 'ms',
    stddev: (h.stddev / 1e6).toFixed(2) + 'ms',
    p50: (h.percentile(50) / 1e6).toFixed(2) + 'ms',
    p90: (h.percentile(90) / 1e6).toFixed(2) + 'ms',
    p99: (h.percentile(99) / 1e6).toFixed(2) + 'ms',
    exceeds50ms: h.exceeds / 1e6, // quantas vezes excedeu 50ms
  });
});
```

### Active Handles & Requests

```typescript
// Ver o que está mantendo o process vivo
function debugHandles() {
  const handles = (process as any)._getActiveHandles();
  const requests = (process as any)._getActiveRequests();

  console.log(`Active handles (${handles.length}):`);
  handles.forEach((h: any) => {
    console.log(`  ${h.constructor.name}`, h._idleTimeout ?? '');
  });

  console.log(`Active requests (${requests.length}):`);
  requests.forEach((r: any) => {
    console.log(`  ${r.constructor.name}`);
  });
}
```

---

## Diagnostic Reports (Node 12+)

```bash
# Gerar report diagnóstico
node --report-on-fatalerror --report-on-signal app.js

# Gerar manualmente
kill -USR2 $(pidof node)
# ou
node -e "process.report.writeReport()"
```

```typescript
// Programático
process.report.writeReport('diagnostic.json');

// Auto-gerar em crash ou signal
process.report.reportOnFatalError = true;
process.report.reportOnSignal = true;
process.report.reportOnUncaughtException = true;
process.report.signal = 'SIGUSR2';
process.report.directory = './reports';
```

O report inclui:
- Stack traces de todas as threads
- Heap statistics
- UV handles ativos
- System info (CPU, memória, OS)
- Environment variables
- Shared libraries carregadas

---

## Checklist de Performance em Produção

### Métricas para Monitorar

```typescript
// Exportar para Prometheus/DataDog/CloudWatch
const metrics = {
  // Event loop
  eventLoopLag: monitorEventLoopDelay({ resolution: 20 }),
  eventLoopUtilization: performance.eventLoopUtilization(),

  // Memória
  memory: process.memoryUsage(),
  heapStats: v8.getHeapStatistics(),

  // Process
  cpuUsage: process.cpuUsage(),
  uptime: process.uptime(),

  // Custom
  activeConnections: 0,
  requestsPerSecond: 0,
  errorRate: 0,
};
```

### Flags de Produção Recomendadas

```bash
# Ajustar heap baseado na RAM disponível (ex: container com 2GB)
node --max-old-space-size=1536 app.js

# Semi-space maior para apps com muitos objetos temporários
node --max-semi-space-size=64 app.js

# Habilitar diagnostic reports em crash
node --report-on-fatalerror app.js

# Ajustar thread pool para I/O intensivo
UV_THREADPOOL_SIZE=16 node app.js

# DNS resolution caching (Node 20+)
node --dns-result-order=ipv4first app.js
```

### Thresholds de Alerta

| Métrica | Warning | Critical |
|---|---|---|
| Event loop p99 | > 100ms | > 500ms |
| Heap used % | > 70% | > 85% |
| Event loop utilization | > 0.7 | > 0.9 |
| GC pause (major) | > 100ms | > 500ms |
| Active handles | > 10K | > 50K |

# Streams & Data Processing

## Conceitos Fundamentais

Streams processam dados em **chunks** em vez de carregar tudo em memória. Um arquivo de 10GB pode ser processado com 64KB de memória.

### Tipos de Stream

| Tipo | Classe | Descrição | Exemplo |
|---|---|---|---|
| Readable | `stream.Readable` | Fonte de dados | `fs.createReadStream`, `http.IncomingMessage` |
| Writable | `stream.Writable` | Destino de dados | `fs.createWriteStream`, `http.ServerResponse` |
| Transform | `stream.Transform` | Lê e escreve (modifica) | `zlib.createGzip`, custom parsers |
| Duplex | `stream.Duplex` | Lê e escreve (independentes) | `net.Socket`, `crypto.Cipher` |
| PassThrough | `stream.PassThrough` | Transform que não altera | Tee, logging, métricas |

---

## Pipeline — O Padrão Moderno

**Sempre use `pipeline()` em vez de `.pipe()`** — `pipeline` gerencia erros e cleanup automaticamente.

```typescript
import { pipeline } from 'node:stream/promises';
import { createReadStream, createWriteStream } from 'node:fs';
import { createGzip, createGunzip } from 'node:zlib';
import { Transform } from 'node:stream';

// Compressão de arquivo com tratamento de erros automático
await pipeline(
  createReadStream('data.json'),
  createGzip({ level: 6 }),
  createWriteStream('data.json.gz'),
);

// Pipeline com Transform customizado
const lineCounter = new Transform({
  objectMode: true,
  transform(chunk, encoding, callback) {
    const lines = chunk.toString().split('\n').filter(Boolean);
    for (const line of lines) {
      this.push(line); // emite cada linha como chunk separado
    }
    callback();
  },
});

// Pipeline com múltiplos transforms
await pipeline(
  createReadStream('access.log'),
  lineCounter,
  new Transform({
    objectMode: true,
    transform(line: string, encoding, callback) {
      if (line.includes('ERROR')) {
        this.push(line + '\n');
      }
      callback();
    },
  }),
  createWriteStream('errors.log'),
);
```

### Pipeline vs Pipe

```typescript
// ❌ .pipe() — erros não propagam, streams vazam em caso de erro
readStream
  .pipe(transform)
  .pipe(writeStream);
// Se transform der erro, readStream continua lendo e vaza memória

// ✅ pipeline() — erros propagam, cleanup automático
await pipeline(readStream, transform, writeStream);
// Se qualquer etapa falhar, todas são destruídas e recursos liberados
```

---

## Backpressure

Backpressure acontece quando o consumidor é mais lento que o produtor. Sem tratamento, dados acumulam em memória.

```typescript
import { Writable, Readable } from 'node:stream';

// O pipeline cuida do backpressure automaticamente.
// Mas se precisar de controle manual:

const readable = createReadStream('huge-file.csv');
const writable = new Writable({
  highWaterMark: 16 * 1024, // 16KB buffer
  write(chunk, encoding, callback) {
    // Simula processamento lento
    setTimeout(() => {
      processChunk(chunk);
      callback(); // sinaliza que está pronto para mais dados
    }, 100);
  },
});

// Pipeline gerencia o backpressure entre readable e writable
await pipeline(readable, writable);
```

### highWaterMark — Controle de Buffer

```typescript
// Readable: quantos bytes bufferizar antes de parar de ler da fonte
createReadStream('file.txt', {
  highWaterMark: 64 * 1024, // 64KB (padrão: 16KB para fs, 64KB para outros)
});

// Writable: quantos bytes aceitar antes de sinalizar backpressure
// write() retorna false quando o buffer está cheio
createWriteStream('output.txt', {
  highWaterMark: 1024 * 1024, // 1MB
});

// Object mode: highWaterMark conta objetos, não bytes
new Transform({
  objectMode: true,
  highWaterMark: 128, // 128 objetos (padrão: 16)
});
```

---

## Transform Streams Customizados

### Parser de CSV Streaming

```typescript
import { Transform, TransformCallback } from 'node:stream';

class CSVParser extends Transform {
  private buffer = '';
  private headers: string[] | null = null;

  constructor() {
    super({ objectMode: true, highWaterMark: 256 });
  }

  _transform(chunk: Buffer, encoding: string, callback: TransformCallback): void {
    this.buffer += chunk.toString();
    const lines = this.buffer.split('\n');
    this.buffer = lines.pop() ?? ''; // última linha pode estar incompleta

    for (const line of lines) {
      if (!line.trim()) continue;

      const values = this.parseLine(line);

      if (!this.headers) {
        this.headers = values;
        continue;
      }

      const record: Record<string, string> = {};
      this.headers.forEach((header, i) => {
        record[header.trim()] = values[i]?.trim() ?? '';
      });
      this.push(record);
    }

    callback();
  }

  _flush(callback: TransformCallback): void {
    // Processa última linha se houver
    if (this.buffer.trim() && this.headers) {
      const values = this.parseLine(this.buffer);
      const record: Record<string, string> = {};
      this.headers.forEach((header, i) => {
        record[header.trim()] = values[i]?.trim() ?? '';
      });
      this.push(record);
    }
    callback();
  }

  private parseLine(line: string): string[] {
    // Parsing simples — para CSV complexo use uma lib especializada
    const values: string[] = [];
    let current = '';
    let inQuotes = false;

    for (const char of line) {
      if (char === '"') {
        inQuotes = !inQuotes;
      } else if (char === ',' && !inQuotes) {
        values.push(current);
        current = '';
      } else {
        current += char;
      }
    }
    values.push(current);
    return values;
  }
}

// Uso: processar CSV de qualquer tamanho com memória constante
await pipeline(
  createReadStream('users.csv'),
  new CSVParser(),
  new Transform({
    objectMode: true,
    transform(record, encoding, callback) {
      // Processa cada registro
      callback(null, JSON.stringify(record) + '\n');
    },
  }),
  createWriteStream('users.jsonl'),
);
```

### Batch Transform — Agrupar em Lotes

```typescript
class BatchTransform<T> extends Transform {
  private batch: T[] = [];

  constructor(private batchSize: number) {
    super({ objectMode: true });
  }

  _transform(item: T, encoding: string, callback: TransformCallback): void {
    this.batch.push(item);

    if (this.batch.length >= this.batchSize) {
      this.push([...this.batch]);
      this.batch = [];
    }

    callback();
  }

  _flush(callback: TransformCallback): void {
    if (this.batch.length > 0) {
      this.push([...this.batch]);
    }
    callback();
  }
}

// Uso: inserir no banco em lotes de 100
await pipeline(
  createReadStream('data.csv'),
  new CSVParser(),
  new BatchTransform(100),
  new Writable({
    objectMode: true,
    async write(batch: Record<string, string>[], encoding, callback) {
      try {
        await db.insertMany(batch);
        callback();
      } catch (error) {
        callback(error as Error);
      }
    },
  }),
);
```

---

## Web Streams API (Node 18+)

A Web Streams API é a interface padrão do browser, disponível em Node.js:

```typescript
// ReadableStream nativo
const readable = new ReadableStream({
  start(controller) {
    controller.enqueue('chunk 1');
    controller.enqueue('chunk 2');
    controller.close();
  },
});

// TransformStream nativo
const uppercase = new TransformStream({
  transform(chunk, controller) {
    controller.enqueue(chunk.toUpperCase());
  },
});

// Composição com pipeThrough
const result = readable
  .pipeThrough(uppercase)
  .pipeThrough(new TextEncoderStream());

// Consumir com for await
const reader = result.getReader();
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  process.stdout.write(value);
}
```

### Converter entre Node Streams e Web Streams

```typescript
import { Readable, Writable } from 'node:stream';

// Node Readable → Web ReadableStream
const webReadable = Readable.toWeb(createReadStream('file.txt'));

// Web ReadableStream → Node Readable
const nodeReadable = Readable.fromWeb(webReadable);

// Node Writable → Web WritableStream
const webWritable = Writable.toWeb(createWriteStream('output.txt'));
```

---

## Readable.from — Criar Streams de Qualquer Fonte

```typescript
import { Readable } from 'node:stream';

// De array
const fromArray = Readable.from(['a', 'b', 'c']);

// De async generator — fonte de dados sob demanda
async function* generateData() {
  let page = 1;
  while (true) {
    const { items, hasMore } = await fetchPage(page++);
    for (const item of items) yield item;
    if (!hasMore) break;
  }
}

await pipeline(
  Readable.from(generateData()),
  new BatchTransform(50),
  new Writable({
    objectMode: true,
    write(batch, _, cb) { db.insertMany(batch).then(() => cb(), cb); },
  }),
);
```

---

## Padrões de Produção

### Tee — Dividir Stream em Dois Destinos

```typescript
import { PassThrough } from 'node:stream';

function tee(source: NodeJS.ReadableStream): [PassThrough, PassThrough] {
  const a = new PassThrough();
  const b = new PassThrough();

  source.on('data', (chunk) => {
    a.write(chunk);
    b.write(chunk);
  });
  source.on('end', () => {
    a.end();
    b.end();
  });
  source.on('error', (err) => {
    a.destroy(err);
    b.destroy(err);
  });

  return [a, b];
}

// Uso: salvar em arquivo E enviar via HTTP ao mesmo tempo
const [toFile, toHttp] = tee(createReadStream('report.pdf'));
await Promise.all([
  pipeline(toFile, createWriteStream('backup/report.pdf')),
  pipeline(toHttp, httpResponse),
]);
```

### Progress Stream

```typescript
class ProgressTransform extends Transform {
  private bytesProcessed = 0;

  constructor(
    private totalBytes: number,
    private onProgress: (percent: number, bytes: number) => void,
  ) {
    super();
  }

  _transform(chunk: Buffer, encoding: string, callback: TransformCallback): void {
    this.bytesProcessed += chunk.length;
    const percent = (this.bytesProcessed / this.totalBytes) * 100;
    this.onProgress(percent, this.bytesProcessed);
    callback(null, chunk);
  }
}

// Uso
const { size } = await fs.stat('large-file.zip');
await pipeline(
  createReadStream('large-file.zip'),
  new ProgressTransform(size, (pct) => {
    process.stdout.write(`\r${pct.toFixed(1)}%`);
  }),
  createWriteStream('copy.zip'),
);
```

### JSON Streaming para Payloads Grandes

```typescript
// Parsear JSON array gigante sem carregar em memória
// npm i stream-json
import { parser } from 'stream-json';
import { streamArray } from 'stream-json/streamers/StreamArray';

await pipeline(
  createReadStream('huge-array.json'), // [{"id":1,...}, {"id":2,...}, ...]
  parser(),
  streamArray(),
  new Writable({
    objectMode: true,
    write({ value }, encoding, callback) {
      // value é cada objeto do array, parseado individualmente
      processItem(value);
      callback();
    },
  }),
);

// Gerar JSON array streaming (sem manter tudo em memória)
import { Readable } from 'node:stream';

async function* jsonArrayGenerator(items: AsyncIterable<unknown>) {
  let first = true;
  yield '[';
  for await (const item of items) {
    if (!first) yield ',';
    yield JSON.stringify(item);
    first = false;
  }
  yield ']';
}

await pipeline(
  Readable.from(jsonArrayGenerator(fetchAllRecords())),
  createWriteStream('output.json'),
);
```

---

## HTTP Streaming

### Streaming de Response

```typescript
import { createServer } from 'node:http';
import { pipeline } from 'node:stream/promises';

createServer(async (req, res) => {
  res.writeHead(200, {
    'Content-Type': 'application/json',
    'Transfer-Encoding': 'chunked',
  });

  // Streama dados do banco diretamente para o response
  const cursor = db.collection('events').find().stream();

  await pipeline(
    cursor,
    new Transform({
      objectMode: true,
      transform(doc, _, cb) {
        cb(null, JSON.stringify(doc) + '\n');
      },
    }),
    res,
  );
}).listen(3000);
```

### Upload com Streaming (sem buffer em memória)

```typescript
import { pipeline } from 'node:stream/promises';
import { createWriteStream } from 'node:fs';

createServer(async (req, res) => {
  if (req.method === 'POST' && req.url === '/upload') {
    const filename = req.headers['x-filename'] ?? 'upload.bin';

    await pipeline(
      req,  // IncomingMessage é um Readable
      createWriteStream(`uploads/${filename}`),
    );

    res.writeHead(201).end('Upload complete');
  }
}).listen(3000);
```

---

## Métricas e Debug de Streams

```typescript
// Monitorar throughput de uma pipeline
class MetricsTransform extends Transform {
  private bytes = 0;
  private chunks = 0;
  private startTime = performance.now();

  _transform(chunk: Buffer, encoding: string, callback: TransformCallback): void {
    this.bytes += chunk.length;
    this.chunks++;
    callback(null, chunk);
  }

  _flush(callback: TransformCallback): void {
    const elapsed = (performance.now() - this.startTime) / 1000;
    const mbPerSec = (this.bytes / (1024 * 1024)) / elapsed;
    console.log({
      totalBytes: this.bytes,
      totalChunks: this.chunks,
      elapsedSeconds: elapsed.toFixed(2),
      throughputMBps: mbPerSec.toFixed(2),
      avgChunkSize: Math.round(this.bytes / this.chunks),
    });
    callback();
  }
}
```

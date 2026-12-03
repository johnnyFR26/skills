# V8 Internals & Otimização de Código

## Pipeline de Compilação do V8

```
Código JavaScript
       │
       ▼
  ┌──────────┐
  │  Parser   │  → AST (Abstract Syntax Tree)
  └────┬─────┘
       ▼
  ┌──────────┐
  │ Ignition  │  → Bytecode (interpretado, rápido para iniciar)
  │(Interpreter)│    Coleta feedback de tipos (Type Feedback)
  └────┬─────┘
       │  Função "quente" (executada muitas vezes)?
       ▼
  ┌──────────┐
  │ Maglev   │  → Código otimizado mid-tier (Node 20+)
  │ (Mid-tier)│    Otimizações baseadas em type feedback
  └────┬─────┘
       │  Função "muito quente"?
       ▼
  ┌──────────┐
  │TurboFan   │  → Código máquina altamente otimizado
  │(Optimizing)│    Inline caching, escape analysis, etc.
  └──────────┘
       │
       │  Tipo mudou? Shape diferente?
       ▼
  ┌──────────┐
  │ Deopt!   │  → Volta para Ignition bytecode
  │          │    Re-coleta feedback, pode re-otimizar
  └──────────┘
```

---

## Hidden Classes (Maps/Shapes)

Cada objeto JavaScript tem uma **hidden class** (chamada "Map" internamente no V8) que descreve sua estrutura: quais propriedades tem e em que offsets estão armazenadas.

### Transições de Hidden Class

```typescript
// Cada atribuição de propriedade gera uma TRANSIÇÃO de hidden class:

const obj = {};           // Map M0 (vazio)
obj.x = 1;               // Transição M0 → M1 (tem 'x' no offset 0)
obj.y = 2;               // Transição M1 → M2 (tem 'x' offset 0, 'y' offset 1)

// Objetos criados na mesma ordem compartilham a mesma cadeia de Maps:
const a = {}; a.x = 1; a.y = 2;  // M0 → M1 → M2
const b = {}; b.x = 3; b.y = 4;  // M0 → M1 → M2 (mesmo!)

// ❌ Ordem diferente = Maps diferentes = perde inline cache
const c = {}; c.y = 1; c.x = 2;  // M0 → M3 → M4 (diferente de M2!)
```

### Regras para Shapes Estáveis

```typescript
// ✅ REGRA 1: Inicializar todas as propriedades no construtor
class User {
  id: number;
  name: string;
  email: string;
  age: number;
  isActive: boolean;

  constructor(id: number, name: string, email: string, age: number) {
    this.id = id;
    this.name = name;
    this.email = email;
    this.age = age;
    this.isActive = true; // sempre definir, mesmo com valor padrão
  }
}

// ❌ Propriedade condicional cria shapes diferentes
class BadUser {
  constructor(data: any) {
    this.id = data.id;
    this.name = data.name;
    if (data.email) this.email = data.email;      // shape A (sem email)
    if (data.nickname) this.nickname = data.nickname; // shape B, C, D...
  }
}

// ✅ REGRA 2: Mesma ordem de propriedades
// Objetos literais devem ter propriedades na mesma ordem
const users = data.map(d => ({
  id: d.id,       // sempre primeiro
  name: d.name,   // sempre segundo
  email: d.email, // sempre terceiro
}));

// ✅ REGRA 3: Nunca usar 'delete' — deoptimiza a hidden class
// ❌
delete user.password;
// ✅
user.password = undefined;
// ✅ Ou melhor: criar novo objeto sem a propriedade
const { password, ...safeUser } = user;

// ✅ REGRA 4: Evitar adicionar propriedades depois da construção
// ❌
const config = {};
config.host = 'localhost'; // transição
config.port = 3000;        // transição
config.debug = true;       // transição

// ✅
const config = {
  host: 'localhost',
  port: 3000,
  debug: true,
}; // uma shape final
```

---

## Inline Caching (IC)

Inline caching é a otimização principal do V8 para acesso a propriedades. O V8 memoriza o caminho de acesso para uma shape específica.

### Estados de Inline Cache

```
Monomorphic  →  Polymorphic  →  Megamorphic
(1 shape)       (2-4 shapes)    (5+ shapes)
  RÁPIDO          OK              LENTO
```

```typescript
// ✅ Monomórfico — acesso mais rápido possível
function getName(user: User): string {
  return user.name; // sempre a mesma shape User → IC monomórfico
}

// Todos os objetos passados têm a mesma shape:
users.forEach(u => getName(u)); // inline cached, muito rápido

// ⚠️ Polimórfico — até 4 shapes, ainda razoável
function getX(point: any): number {
  return point.x; // V8 guarda lookup para 2-4 shapes
}
getX({ x: 1, y: 2 });           // shape A
getX({ x: 1, y: 2, z: 3 });     // shape B — polimórfico

// ❌ Megamórfico — 5+ shapes, lento (lookup genérico)
function getValue(obj: any): any {
  return obj.value; // muitas shapes diferentes → megamorphic
}
// Cada objeto diferente degrada o cache
```

### Funções Monomórficas — Melhores Práticas

```typescript
// ✅ Tipar argumentos para garantir monomorfismo
function sum(a: number, b: number): number {
  return a + b; // sempre number + number → otimizado
}

// ❌ Função polimórfica por tipos
function add(a: any, b: any) {
  return a + b; // number? string? → V8 não consegue otimizar
}

// ✅ Separar por tipo se necessário
function addNumbers(a: number, b: number): number { return a + b; }
function concatStrings(a: string, b: string): string { return a + b; }

// ✅ Arrays: manter tipo homogêneo
const numbers = [1, 2, 3, 4, 5];     // PACKED_SMI_ELEMENTS (otimizado)
const mixed = [1, 'two', 3, null];    // PACKED_ELEMENTS (genérico, lento)

// ❌ Holes em arrays destroem otimizações
const holey = [1, 2, , 4];            // HOLEY_SMI_ELEMENTS (precisa checar holes)
const arr = new Array(100);            // HOLEY_ELEMENTS (pior caso)

// ✅ Pré-alocar e preencher
const arr = Array.from({ length: 100 }, (_, i) => i);
```

---

## Otimização de Arrays no V8

O V8 tem diferentes representações internas para arrays dependendo do conteúdo:

```
PACKED_SMI_ELEMENTS       → Small integers (mais rápido)
  ↓ (adicionar float)
PACKED_DOUBLE_ELEMENTS    → Doubles
  ↓ (adicionar string/objeto)
PACKED_ELEMENTS           → Qualquer tipo
  ↓ (criar hole/gap)
HOLEY_SMI_ELEMENTS        → Integers com gaps
  ↓
HOLEY_DOUBLE_ELEMENTS     → Doubles com gaps
  ↓
HOLEY_ELEMENTS            → Mais genérico (mais lento)
```

**Transições são irreversíveis** — uma vez que o array "desce" de nível, não volta.

```typescript
// ✅ Manter arrays homogêneos
const ints = [1, 2, 3];           // PACKED_SMI
const floats = [1.1, 2.2, 3.3];  // PACKED_DOUBLE
const objs = [{}, {}, {}];         // PACKED_ELEMENTS

// ❌ Nunca misturar tipos em hot paths
const bad = [1, 2.5, 'three'];    // PACKED_ELEMENTS direto

// ❌ Evitar holes
const holes = [1, , 3];           // HOLEY_SMI → V8 precisa checar bounds toda vez
delete arr[1];                     // transforma em HOLEY

// ✅ Array.from em vez de new Array para pré-alocação
const good = Array.from({ length: 1000 }, () => 0); // PACKED_SMI
```

---

## Deoptimização — O que Evitar

```typescript
// ❌ 1. Mudar tipo de variável
let x = 42;        // V8 assume: x é SMI
x = 'hello';       // DEOPT! Tipo mudou, re-compila

// ❌ 2. arguments object
function bad() {
  const args = arguments;         // force materialization do arguments object
  return Array.prototype.slice.call(args);
}
// ✅
function good(...args: unknown[]) {  // rest params — otimizável
  return args;
}

// ❌ 3. eval e with
function withEval() {
  eval('x = 42');  // V8 não consegue otimizar nada neste escopo
}

// ❌ 4. for...in em objetos com prototype chain longa
for (const key in complexObj) {
  // enumera toda a cadeia de protótipos
}
// ✅
for (const key of Object.keys(complexObj)) {
  // só propriedades próprias
}

// ❌ 5. try/catch em hot loop (antes do V8 10.x era pior, agora aceitável)
// Mas isolar o try/catch em função separada ainda ajuda:
function riskyOperation(item: unknown) {
  try {
    return JSON.parse(item as string);
  } catch {
    return null;
  }
}

for (const item of items) {
  const parsed = riskyOperation(item); // try/catch isolado
}
```

---

## Flags do V8 para Diagnóstico

```bash
# Ver quais funções estão sendo otimizadas/deoptimizadas
node --trace-opt --trace-deopt app.js 2>&1 | grep -E "(optimized|deoptimized)"

# Ver inline caching (IC) misses
node --trace-ic app.js 2>&1 | head -100

# Ver hidden class transitions
node --trace-maps app.js 2>&1 | head -100

# Imprimir bytecode de uma função
node --print-bytecode --print-bytecode-filter="functionName" app.js

# Ver código otimizado gerado pelo TurboFan
node --print-opt-code --print-opt-code-filter="functionName" app.js

# Desabilitar otimizações (para benchmark de worst case)
node --no-opt app.js

# Forçar GC visível
node --expose-gc --trace-gc app.js
```

---

## Otimização de Loops

```typescript
// ✅ Cache de length em for
const arr = getHugeArray();
for (let i = 0, len = arr.length; i < len; i++) {
  // V8 geralmente otimiza arr.length, mas cache explícito é mais claro
}

// ✅ for clássico é o mais rápido para arrays indexados
for (let i = 0; i < arr.length; i++) {
  process(arr[i]);
}

// ✅ for...of é otimizado para iteráveis (Map, Set, generators)
for (const [key, value] of map) {
  process(key, value);
}

// ⚠️ .forEach() tem overhead de function call por elemento
arr.forEach(item => process(item)); // 10-30% mais lento que for em hot path

// ✅ Reduzir alocações dentro de loops
// ❌
for (const item of items) {
  const result = { ...item, processed: true }; // novo objeto por iteração
  results.push(result);
}
// ✅
for (const item of items) {
  item.processed = true; // mutar in-place se possível
  results.push(item);
}

// ✅ Quebrar em sub-funções para ajudar o JIT
// Funções menores são mais fáceis de otimizar pelo TurboFan
function processChunk(items: Item[], start: number, end: number) {
  for (let i = start; i < end; i++) {
    processItem(items[i]);
  }
}
```

---

## Comparação de Padrões de Criação de Objetos

```typescript
// Benchmark relativo de acesso a propriedades (do mais rápido ao mais lento):

// 1. Classe/Construtor — hidden class compartilhada, IC monomórfico
class PointClass { constructor(public x: number, public y: number) {} }

// 2. Object literal com mesma shape — equivalente a classe
const p = { x: 1, y: 2 };

// 3. Object.create(proto) — hidden class separada
const proto = { distanceTo() {} };
const p2 = Object.create(proto);
p2.x = 1; p2.y = 2;

// 4. Object.assign / spread — cria cópia, nova hidden class
const p3 = { ...source };

// 5. Map — hash table genérica, sem IC
const m = new Map([['x', 1], ['y', 2]]);

// RECOMENDAÇÃO:
// - Hot path com shape conhecida → classe ou literal com mesma shape
// - Dados dinâmicos (chaves variáveis) → Map
// - Metadados associados a objetos → WeakMap
```

---

## String Optimization

```typescript
// V8 tem representações internas diferentes para strings:

// ConsString — resultado de concatenação (lazy, O(1))
const a = 'hello';
const b = ' world';
const c = a + b; // ConsString internamente (não copia)

// SlicedString — substring (referência ao original)
const d = c.slice(0, 5); // SlicedString (zero-copy)

// ⚠️ SlicedString mantém a string original em memória
// Um slice de 5 chars de uma string de 1MB mantém 1MB

// Forçar cópia se a string original é grande:
const small = Buffer.from(huge.slice(0, 10)).toString();

// ✅ Template literals em vez de concatenação repetida
// ❌
let result = '';
for (const item of items) {
  result += item.name + ' - ' + item.value + '\n'; // muitas ConsStrings
}

// ✅ Array.join para concatenação de muitos itens
const result = items
  .map(item => `${item.name} - ${item.value}`)
  .join('\n');

// ✅ Ou Buffer para output grande
const parts: string[] = [];
for (const item of items) {
  parts.push(`${item.name} - ${item.value}`);
}
const result2 = parts.join('\n');
```

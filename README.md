# C++ — From Zero to "I Know What the Machine Is Doing"

> A single-file, in-depth C++ handbook: **basics → OOP → modern C++ → templates → the complete STL → concurrency → what happens under the hood → DSA → low-latency / HFT / quant engineering.**
> Written for one goal: *understand it once, never be confused again.*

**How to read this:** every concept has (1) a plain-English idea, (2) a tiny example with the output in a comment, (3) *why* it works that way, and (4) where it bites you. Diagrams are drawn in text/Mermaid, and a few come straight from the two reference books (credited below).

**Baseline:** examples compile with `g++ -std=c++20 -Wall -Wextra` (or newer). Features newer than C++11 are tagged `[C++14]`, `[C++17]`, `[C++20]`, `[C++23]`.

---

## Table of Contents

1. [Roadmap & mindset](#1-roadmap--mindset)
2. [How a C++ program is built (compile → link → run)](#2-how-a-c-program-is-built)
3. [Core language: types, variables, operators, control flow](#3-core-language)
4. [Functions](#4-functions)
5. [Memory model: stack, heap, static, alignment](#5-memory-model-under-the-hood)
6. [Pointers & references (the "never confused again" chapter)](#6-pointers--references)
7. [Arrays, C-strings, `std::string`, `string_view`](#7-arrays-and-strings)
8. [Classes & OOP (constructors, rule of 0/3/5, static, friend, const)](#8-classes--oop)
9. [Inheritance, virtual functions, vtables, casts, RTTI](#9-inheritance--polymorphism)
10. [Operator overloading, exceptions, RAII](#10-operator-overloading-exceptions-raii)
11. [Modern C++: value categories, move, forward, auto, lambdas](#11-modern-c)
12. [Smart pointers (with book diagrams)](#12-smart-pointers)
13. [Templates, concepts, `constexpr`, type traits](#13-templates--generic-programming)
14. [**The STL, completely**: containers, iterators, algorithms, utilities](#14-the-stl-completely)
15. [Concurrency & the C++ memory model](#15-concurrency--the-memory-model)
16. [Under the hood: assembly, ABI, cache, optimizer, UB](#16-under-the-hood)
17. [Data Structures & Algorithms with C++](#17-dsa-with-c)
18. [Becoming an elite C++ / HFT / Quant developer](#18-elite-c--hft--quant-engineering)
19. [Every keyword — what it does and *why*](#19-every-keyword--what-it-does-and-why)
20. [Pitfalls cheat-sheet, tooling, books & sources](#20-pitfalls-tooling-sources)

---

## 1. Roadmap & Mindset

```mermaid
flowchart LR
  A[Basics<br/>types, control flow] --> B[Functions<br/>& memory model]
  B --> C[Pointers<br/>& references]
  C --> D[Classes & OOP<br/>RAII]
  D --> E[Modern C++<br/>move, smart ptrs, lambdas]
  E --> F[Templates<br/>& concepts]
  F --> G[STL<br/>containers + algorithms]
  G --> H[Concurrency<br/>& atomics]
  H --> I[Under the hood<br/>cache, asm, UB]
  I --> J[HFT / Quant<br/>low latency]
```

**Five ideas that explain 80 % of C++:**

| # | Idea | One-line meaning |
|---|------|------------------|
| 1 | **Zero-cost abstraction** | You don't pay for what you don't use; what you use costs what hand-written code would. |
| 2 | **Value semantics** | `int b = a;` copies. Classes copy too, unless you say otherwise. Objects *are* their data (not a pointer to it, like Java). |
| 3 | **RAII** | Resource acquired in a constructor, released in the destructor. Scope exit = automatic cleanup. This is C++'s superpower. |
| 4 | **Undefined behaviour (UB)** | Break a rule and the standard promises *nothing*. The compiler assumes UB never happens and optimizes accordingly. |
| 5 | **Compile-time vs run-time** | Templates, `constexpr`, overload resolution run at compile time. Virtual calls, `new`, I/O run at run time. Know which phase you're in. |

**Credit / sources.** Content is cross-checked against *C++ Primer, 5th Ed.* (Lippman, Lajoie, Moo) and *Effective Modern C++* (Scott Meyers); figures marked 📖 are reproduced from those books for study. Standard details are cross-checked with [cppreference.com](https://en.cppreference.com). If you can, buy both books — they're the best.

---

## 2. How a C++ Program Is Built

### 2.1 The pipeline

```mermaid
flowchart LR
  S["main.cpp<br/>(source)"] -->|"1. preprocessor<br/>include, define"| P["main.ii<br/>(translation unit)"]
  P -->|"2. compiler<br/>parse, optimize"| A["main.s<br/>(assembly)"]
  A -->|"3. assembler"| O["main.o<br/>(object file)"]
  O -->|"4. linker<br/>+ other .o + libs"| E["a.out / .exe<br/>(executable)"]
  E -->|"5. loader OS"| R["running process"]
```

Try each stage yourself:

```bash
g++ -E main.cpp -o main.ii      # preprocess only: look at what #include really did
g++ -S -O2 main.cpp -o main.s   # emit assembly (read it! see section 16)
g++ -c main.cpp -o main.o       # compile+assemble, no link
g++ main.o util.o -o app        # link
```

| Stage | Input → Output | What it does | Typical error |
|-------|----------------|--------------|---------------|
| Preprocessor | `.cpp` → translation unit | Textual copy-paste: `#include`, `#define`, `#ifdef`. No C++ knowledge. | missing header file |
| Compiler | TU → assembly/object | Parses C++, checks types, instantiates templates, optimizes. **Each .cpp is compiled alone.** | syntax/type errors |
| Linker | objects → executable | Connects *"I call `foo()`"* in one `.o` to *"here is `foo()`"* in another. | `undefined reference to ...`, `multiple definition of ...` |
| Loader | executable → process | Maps code/data into memory, runs `main`. | missing shared library |

### 2.2 Translation units, declarations vs definitions (the ODR)

* A **declaration** says "this name exists": `int f(int);`  `extern int g;`  `class A;`
* A **definition** creates it: `int f(int x){return x;}`  `int g = 3;`
* **One Definition Rule (ODR):** each non-inline function/variable must be *defined exactly once* in the whole program (can be *declared* many times). Break it ⇒ linker error or silent UB.

That's why we split code:

```cpp
// util.h            (declarations — safe to include everywhere)
#pragma once                 // include guard: "paste me only once per TU"
int add(int a, int b);

// util.cpp          (the one definition)
#include "util.h"
int add(int a, int b) { return a + b; }

// main.cpp
#include <iostream>
#include "util.h"
int main() { std::cout << add(2, 3) << '\n'; }   // 5
```

* `#include <...>` searches system paths; `#include "..."` searches your project first.
* Include guard alternatives: `#ifndef X_H / #define X_H / #endif` (portable) or `#pragma once` (universal in practice).
* **`inline` functions/variables** are allowed to be defined in many TUs (the linker keeps one). Templates and `constexpr` functions are implicitly inline-ish — that's why template code lives in headers.
* **Internal linkage** (`static` at namespace scope, or anonymous `namespace {}`) = "private to this .cpp"; two files can each have their own `static int counter`.

### 2.3 What `main` is

```cpp
int main() { }                    // returning 0 is implicit in main only
int main(int argc, char* argv[])  // argc = count, argv[0] = program name
```

Return value → process exit code (`0` = success). Output buffers are flushed when `main` returns normally.

### 2.4 Streams & buffers (accurate version)

* `std::cout` is an object of type `std::ostream`; `std::cin` an `std::istream`. Both are *buffered*: text is collected in memory and written to the OS in bigger batches (a system call per character would be slow).
* `std::endl` = write `'\n'` **and flush**. `'\n'` = just newline. Prefer `'\n'`; use `std::flush` only when you truly need the data out now (prompts, logging before a crash).
* `std::cin` is *tied* to `cout` — reading from `cin` flushes `cout` first, so prompts show up.
* Competitive-programming speed-up (only when you don't mix C and C++ I/O):

```cpp
std::ios::sync_with_stdio(false);  // stop syncing with C stdio (faster)
std::cin.tie(nullptr);             // don't flush cout before every cin
```

* Mixing `cin >> x` then `getline(cin, s)`: `>>` leaves the newline in the buffer, so `getline` reads an empty line. Fix: `std::cin >> std::ws;` (skip whitespace) or `std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');`
* `std::print` / `std::println` `[C++23]` — type-safe `printf`-style: `std::println("x = {}", x);`  (`std::format` `[C++20]` gives you the string).

---

## 3. Core Language

### 3.1 Fundamental types (sizes are *minimums* / platform-dependent)

| Type | Typical size (x86-64 Linux/Win/mac) | Notes |
|------|----|-------|
| `bool` | 1 B | `true`/`false` |
| `char` | 1 B | exactly 1 byte by definition; signedness is implementation-defined |
| `short` / `int` | 2 B / 4 B | `int` ≥ 16 bits guaranteed |
| `long` | 4 B (Windows) / 8 B (Linux, mac) | classic portability trap |
| `long long` | 8 B | ≥ 64 bits |
| `float` / `double` | 4 B / 8 B | IEEE-754 on essentially all platforms |
| `long double` | 8–16 B | varies |
| pointer | 8 B on 64-bit | |
| `std::size_t` | 8 B | result of `sizeof`, unsigned |

For exact widths use `<cstdint>`: `int8_t, uint8_t, int32_t, uint64_t, ...`. In low-latency/finance code always use fixed-width types for wire formats.

```cpp
#include <iostream>
#include <climits>
int main() {
    std::cout << sizeof(int) << ' ' << INT_MAX << '\n';   // 4 2147483647
}
```

**Signed overflow is UB; unsigned overflow wraps (defined).** `INT_MAX + 1` may do anything; `UINT_MAX + 1 == 0`.

**Integer promotion / conversions trap:**

```cpp
int a = -1; unsigned b = 1;
if (a < b) { /* NOT taken! a is converted to unsigned: 4294967295 < 1 is false */ }
```

Rule: mixing signed and unsigned converts to unsigned. Avoid it (use `std::ssize()` `[C++20]` or cast deliberately). Compile with `-Wall -Wextra -Wconversion`.

### 3.2 Variables, initialization

```cpp
int a = 5;       // copy-init
int b(5);        // direct-init
int c{5};        // brace/list-init [C++11] — PREFER: forbids narrowing
int d{};         // value-init: zero
int e;           // UNINITIALIZED local: garbage (reading it = UB)
// int f{3.5};   // ERROR: narrowing double->int refused. int g = 3.5; silently truncates to 3.
```

*Why braces?* They are the one syntax that works everywhere and refuses lossy conversions. (Caveat: `std::vector<int> v{3, 5}` means two elements `3,5`, not "3 elements of 5".)

### 3.3 `const`, `constexpr`, `auto`, `decltype`

| Keyword | Meaning | Use it when |
|---------|---------|-------------|
| `const` | "I promise not to modify through this name" (compiler-enforced) | default for anything that shouldn't change |
| `constexpr` | "computable at compile time" (and implicitly `const` for variables) | constants, lookup tables, small pure functions |
| `consteval` `[C++20]` | function *must* run at compile time | forcing compile-time evaluation |
| `constinit` `[C++20]` | static variable initialized at compile time, but mutable | avoid static-init-order bugs |
| `auto` | compiler deduces the type from the initializer | long types, iterators, lambdas |
| `decltype(e)` | the exact declared type of expression `e` | return-type tricks, templates |

```cpp
const int n = 10;                  // runtime or compile-time, can't change
constexpr int sq(int x){ return x*x; }
constexpr int k = sq(12);          // 144 computed by the compiler
static_assert(k == 144);           // compile-time check, zero run-time cost

auto x = 3.0;        // double
auto s = "hi";       // const char*  (NOT std::string)
auto t = std::string("hi");
decltype(x) y = 1;   // y is double
```

`auto` drops top-level `const` and references (`auto y = ref;` copies). Use `const auto&` to bind without copying, `auto&&` for "forwarding reference" (see §11).

### 3.4 Operators — precedence you actually need

High → low: `::` · `a.b a->b a[i] f() a++ a--` · `++a --a !a ~a -a *a &a sizeof new delete (cast)` · `* / %` · `+ -` · `<< >>` · `< <= > >=` · `<=>` · `== !=` · `&` · `^` · `|` · `&&` · `||` · `?:` and assignment · `,`.

Gotchas:
* `a & b == c` parses as `a & (b == c)` — parenthesize bit ops.
* `*p++` means `*(p++)` (read, then advance).
* `&&` / `||` **short-circuit**: `if (p && p->ok())` is safe.
* Evaluation order of function arguments and of `i = i++ + 1` style code is unspecified/UB — never rely on it. (Since C++17: `a << b << c` and `a = b` etc. have defined order; function-argument order is still unspecified.)
* `/` on ints truncates toward zero; `%` has the sign of the left operand (`-7 % 3 == -1`).
* Pre- vs post-increment: `++i` returns the new value, `i++` makes a temporary copy of the old value. For iterators/class types prefer `++i`.
* Bit tricks: `x & (x-1)` clears lowest set bit; `x & -x` isolates it; `1u << k` (use unsigned to avoid shift-into-sign-bit trouble); `std::popcount`, `std::countl_zero`, `std::bit_width` in `<bit>` `[C++20]`.

### 3.5 Control flow

```cpp
if (x > 0) {...} else if (x == 0) {...} else {...}
if (auto it = m.find(k); it != m.end()) { use(it->second); }   // [C++17] init-statement; `it` scoped to the if

switch (c) {               // works on integral/enum only
  case 'a': f(); break;    // forgetting break => FALL-THROUGH (use [[fallthrough]]; if intended)
  default: g();
}

for (int i = 0; i < n; ++i) {...}
for (const auto& e : container) {...}      // range-for: any type with begin()/end()
while (cond) {...}
do { ... } while (cond);                   // body runs at least once
break;  continue;  return x;  goto label;  // goto exists; almost never use
```

Range-for pitfall: `for (auto x : v)` **copies** each element; use `const auto&` for big types, `auto&` to modify.

### 3.6 Namespaces, `using`, enums, structs

```cpp
namespace geo { struct Point { double x{}, y{}; }; double dist(Point, Point); }
geo::Point p{1, 2};
using std::vector;              // OK in .cpp files
// using namespace std;         // fine in small programs; NEVER in headers (pollutes everyone who includes you)
namespace fs = std::filesystem; // alias
```

```cpp
enum Color { Red, Green };          // old: leaks names, converts to int silently
enum class Level : uint8_t { Low, High };  // PREFER: scoped, no implicit int, chosen underlying type
Level l = Level::High;
auto n = static_cast<int>(l);       // explicit conversion; std::to_underlying(l) [C++23]
```

`struct` vs `class`: identical except default access (`struct`→public, `class`→private) and default inheritance mode. Convention: `struct` for plain data bundles, `class` when there are invariants.

### 3.7 Scope, lifetime, storage duration

| Storage duration | Examples | Lives | Where |
|------|---------|-------|-------|
| **Automatic** | locals, parameters | enter scope → leave scope | stack |
| **Static** | globals, `static` locals, class `static` members | program start/first use → program end | data/BSS segment |
| **Dynamic** | `new`, `malloc`, containers' buffers | `new` → `delete` | heap |
| **Thread** | `thread_local` | thread start → thread end | per-thread storage |

```cpp
int counter() { static int c = 0; return ++c; }   // initialized once (thread-safe since C++11), persists
counter(); counter();                             // 1, 2
```

**Scope ≠ lifetime.** A local's *name* is visible only in its block, and the object dies there. Returning a pointer/reference to a local is the classic dangling bug (see §6).

---

## 4. Functions

```cpp
int add(int a, int b) { return a + b; }          // pass by value: copies
void inc(int& x) { ++x; }                         // by reference: modifies caller's variable
void show(const std::string& s);                  // by const ref: no copy, no modify (default for big read-only params)
void sink(std::string s) { store(std::move(s)); } // by value + move: "I will keep my own copy"
auto sq = [](int x) { return x*x; };              // lambda (see §11)
```

**Parameter passing cheat-sheet**

| Parameter is… | Pass as | Why |
|---|---|---|
| small & cheap (int, double, pointer, `string_view`, `span`) | by value | copying 8 bytes beats pointer indirection |
| big, read-only | `const T&` | avoids a copy |
| big, will be modified for the caller | `T&` | out/in-out param |
| big, callee will *keep/consume* it | `T` by value then `std::move`, or `T&&` | allows caller to move or copy |
| optional reference | `T*` (nullable) or `std::optional<std::reference_wrapper<T>>` | references can't be null |

### 4.1 Overloading, default args, `inline`, `noexcept`, `[[nodiscard]]`

```cpp
void print(int);  void print(double);  void print(const char*);   // overloads differ in parameter types
// return type alone cannot distinguish overloads
void log(std::string msg, int level = 1);   // defaults only from the right: (a, b=1, c) is illegal
```

* Overload resolution order: exact match → promotion → conversion → user conversion. `print('a')` picks `int` (char promotes to int).
* `inline` = *linker permission* to have the definition in many TUs. Whether the compiler actually inlines the call is the optimizer's decision (loops, recursion etc. no longer reliably block it; the compiler inlines/refuses regardless of the keyword). `__attribute__((always_inline))` / `[[gnu::always_inline]]` and `__attribute__((noinline))` force it.
* `noexcept`: promises no exception escapes. Enables optimizations and lets `std::vector` *move* instead of *copy* elements on growth. A throw from a `noexcept` function calls `std::terminate`.
* `[[nodiscard]]`: warns if the caller ignores the return value (error codes, factories).
* Trailing return: `auto f(int x) -> double`. Deduced return: `auto f() { return 1; }` `[C++14]`.
* `static` function at namespace scope = internal linkage; `static` *member* function = no `this`.
* `friend` function: a non-member granted access to private members (friendship is **not** mutual and **not** inherited).
* Recursion: each call pushes a stack frame; unbounded recursion = stack overflow (SIGSEGV). Tail-call optimization is *allowed* but not guaranteed.

### 4.2 Function pointers, `std::function`, callables

```cpp
int twice(int x){ return 2*x; }
int (*fp)(int) = twice;          // read: fp is a pointer to function(int) returning int
fp(4);                           // 8
using Op = int(*)(int);          // alias makes it readable
std::function<int(int)> f = [](int x){ return x+1; };   // holds ANY callable; type-erased, may heap-allocate, slower
```

In hot code prefer templates (`template<class F> void run(F f)`) or lambdas passed by template — they inline; `std::function` can't be inlined easily.

---

## 5. Memory Model (Under the Hood)

### 5.1 Process layout

```
 high addresses ┌──────────────────────────┐
                │  command-line args, env  │
                ├──────────────────────────┤
                │  STACK  (grows ↓)        │  locals, params, return addresses; one per thread
                │           │              │
                │           ▼              │
                │        (free)            │
                │           ▲              │
                │           │              │
                │  HEAP   (grows ↑)        │  new / malloc; shared by all threads
                ├──────────────────────────┤
                │  BSS   (zero-initialized │  globals/statics without an initializer (0)
                │         static data)     │
                ├──────────────────────────┤
                │  DATA  (initialized      │  globals/statics with an initial value
                │         static data)     │
                ├──────────────────────────┤
                │  RODATA (string literals,│  read-only constants
                │          const globals)  │
                ├──────────────────────────┤
                │  TEXT  (machine code)    │  read + execute only
  low addresses └──────────────────────────┘
```

(Exact layout is OS/ABI-specific; the heap may also use `mmap` regions. The picture is the standard mental model.)

### 5.2 The stack, frame by frame

```cpp
void second() { int yours = 42; char c = 'd'; }
void first()  { int mine = 17; second(); }
int  main()   { first(); }
```

```
 call main ─► frame[main]
 call first ─► frame[main][first: mine=17, return addr → main]
 call second ─► frame[main][first][second: yours=42, c='d', return addr → first]   ← top (stack pointer)
 return ─► pop second (just moves the stack pointer; memory is not erased!)
```

* Allocation = `sp -= size` (one CPU instruction). Free = `sp += size`. That is why the stack is *so* fast and cache-friendly.
* Stack is small (commonly 1–8 MB per thread). Big arrays belong on the heap (`std::vector`).
* **Stack overflow** = too-deep recursion or giant locals → SIGSEGV.

### 5.3 The heap

`new` asks the allocator (e.g. glibc `malloc`) for a block; the allocator keeps bookkeeping, may take a lock, may call the OS. Cost: ~20–100+ ns and unpredictable → **why HFT code avoids heap allocation on the hot path**. Problems: **leaks** (forgot to free), **fragmentation** (free memory chopped in small unusable pieces), **cache misses** (blocks scattered).

| | Stack | Heap |
|---|---|---|
| allocate/free | automatic, ~1 instruction | manual or via RAII, tens–hundreds of ns |
| lifetime | scope | until freed |
| size | small, fixed | large, flexible |
| locality | excellent | depends |
| failure mode | stack overflow | `std::bad_alloc` / leak / fragmentation |

### 5.4 Object size, alignment, padding

Each type has an **alignment** (an address must be a multiple of it); the compiler inserts **padding** to maintain it.

```cpp
struct A { char c; int i; char d; };   // sizeof == 12 : c(1)+pad(3)+i(4)+d(1)+pad(3)
struct B { int i; char c; char d; };   // sizeof == 8  : i(4)+c(1)+d(1)+pad(2)
static_assert(sizeof(A) == 12 && sizeof(B) == 8);   // typical on x86-64
```

Rule of thumb: order members from largest to smallest. Query with `sizeof`, `alignof`; force with `alignas(64)` (cache-line alignment, used in HFT to avoid false sharing — §15). An **empty class has size ≥ 1** because two distinct objects must have distinct addresses.

### 5.5 Undefined behaviour — the compiler's "contract"

UB examples: out-of-bounds access, dereferencing null/dangling pointers, signed overflow, reading uninitialized variables, data races, modifying a `const` object or a string literal, violating strict aliasing, calling a pure virtual function in a constructor.
*Why it exists:* it lets the compiler skip checks and optimize aggressively. *Consequence:* a program with UB isn't "probably wrong at that line" — **the whole program is invalid**; it may work in debug and break in release. Tools: `-fsanitize=address,undefined`, `valgrind`, `-Wall -Wextra`.

Fault names you'll meet: **SIGSEGV** (access to memory you don't own or write to read-only memory), **SIGBUS** (misaligned/invalid physical access), **SIGABRT** (`abort()`, failed `assert`, `std::terminate`), **SIGFPE** (integer divide by zero).

---

## 6. Pointers & References

> **The single most useful mental model:** memory is a giant numbered array of bytes. A **variable** is a labelled box in it. A **pointer** is a box whose *content is the number (address) of another box*.

```cpp
int x = 10;
int* p = &x;       // p holds the ADDRESS of x      (&x : "address-of")
*p = 20;           // go to that address and write  (*p : "dereference")
std::cout << x;    // 20
```

```
  name   address    content
   x     0x1000      20   ◄───┐
   p     0x1008     0x1000 ───┘      sizeof(p) = 8 on 64-bit
```

The `*` in a declaration means "pointer to"; the `*` in an expression means "the thing pointed to". Same symbol, two jobs.

### 6.1 Reading declarations (right-to-left, spiral)

Read from the name outward; `*` = "pointer to", `[]` = "array of", `()` = "function returning".

| Declaration | Read as |
|---|---|
| `int* p` | p is a pointer to int |
| `int** pp` | pointer to pointer to int |
| `int a[5]` | array of 5 ints |
| `int* a[5]` | array of 5 pointers to int |
| `int (*pa)[5]` | pointer to an array of 5 ints |
| `int* f(int)` | function(int) returning pointer to int |
| `int (*fp)(int)` | pointer to function(int) returning int |

(`int* a, b;` declares **one** pointer `a` and one plain `int b`! Declare one variable per line.)

### 6.2 `const` with pointers (read right-to-left, again)

```cpp
const int* p1;        // pointer to const int  : can repoint p1, can't write *p1
int const* p1b;       // identical to above
int* const p2 = &x;   // const pointer to int  : can write *p2, can't repoint p2
const int* const p3 = &x;   // neither
```

Trick: **whatever is to the left of `const` is what's constant** (if nothing's to the left, it's the thing to the right). `const` after the `*` protects the pointer; before protects the pointee.

### 6.3 `nullptr`, null checks, dangling, wild

* `nullptr` `[C++11]` is the null pointer (type `std::nullptr_t`). Never use `NULL` or `0` for pointers (breaks overloads: `f(0)` calls `f(int)`, not `f(char*)`).
* **Wild pointer** — never initialized (`int* p;`): holds garbage. Always `int* p = nullptr;`.
* **Dangling pointer** — points to something already dead:

```cpp
int* bad() { int local = 5; return &local; }   // local dies at '}' → returned pointer dangles (UB to use)
int* q = new int(1); delete q;  // q now dangles; *q is UB.  Habit: q = nullptr; or better: don't use raw new
```

* Dereferencing `nullptr` is UB (usually a crash — but not guaranteed).
* **`void*`**: a pointer with no type; can't be dereferenced or incremented; must be `static_cast` back to the real type. C++ code rarely needs it (templates, `std::any`, C APIs).

### 6.4 Pointer arithmetic & arrays

`p + 1` moves by **`sizeof(*p)` bytes**, not 1 byte.

```cpp
int a[4] = {10, 20, 30, 40};
int* p = a;          // array name "decays" to &a[0]
*(p + 2);            // 30  == p[2] == a[2] == 2[a]  (a[i] is DEFINED as *(a + i))
p++;                 // now points to a[1] (address grows by 4)
long d = &a[3] - &a[0];   // 3 (pointer difference counts ELEMENTS)
```

Only pointers into the same array (or one-past-the-end) may be compared/subtracted/formed. **Array decay:** in most expressions and when passed to functions, an array turns into a pointer to its first element and the size is lost — `sizeof(arr)` inside a function taking `int arr[]` is `sizeof(int*)`!

```cpp
void f(int arr[]) { sizeof(arr);  /* 8: it's really int* */ }
void g(int (&arr)[4]) { sizeof(arr); /* 16: reference keeps the size */ }
template <size_t N> void h(int (&a)[N]) { /* N deduced */ }
```

`&a` has type `int(*)[4]` (pointer to the *whole array*): `&a + 1` jumps 16 bytes, `a + 1` jumps 4. Prefer `std::array`, `std::vector`, `std::span` `[C++20]`.

### 6.5 References

A reference is an **alias** (another name) for an existing object.

```cpp
int x = 1;
int& r = x;      // r IS x
r = 5;           // x == 5
int y = 9;
r = y;           // does NOT rebind! It assigns: x == 9
```

| | Pointer | Reference |
|---|---|---|
| can be null | yes | no (must bind to a valid object) |
| must be initialized | no | yes |
| can be reseated | yes | never |
| levels of indirection | many (`int***`) | one |
| syntax | `*p`, `p->m` | plain `r`, `r.m` |
| arrays/containers of them | yes | no (use `std::reference_wrapper`) |
| use for | optional / re-targetable / owning (smart) | parameters & return values that are never null |

Under the hood a reference is typically implemented as a pointer; but the language gives it *alias semantics*, and the compiler often eliminates it entirely.

`const T&` can bind to temporaries (`const std::string& s = "hi";` — the temporary's lifetime is extended). Non-const `T&` cannot (that would let you modify a temporary).

**Never return a reference/pointer to a local.** Returning references to members, static data or elements of a container that outlives the call is fine.

`->` is shorthand: `p->m` ≡ `(*p).m`.

### 6.6 Pointers to functions and members (briefly)

```cpp
struct S { int v; int get() const { return v; } };
int S::* pm = &S::v;           // pointer to data member
int (S::* pf)() const = &S::get;
S s{7}; (s.*pf)();  s.*pm;     // 7
```

Rarely needed; `std::function`, lambdas, `std::invoke` and `std::mem_fn` are friendlier.

### 6.7 `this`

Every non-static member function receives a hidden pointer `this` (type `T*`, or `const T*` in const member functions). `obj.f(3)` is compiled like `f(&obj, 3)`. Use: disambiguate names (`this->x = x`), return `*this` for chaining (`obj.setX(1).setY(2)`), pass self to others.

### 6.8 Raw pointer ownership rule (modern C++)

> **A raw pointer or reference means "I'm borrowing; someone else owns this."** Ownership is expressed with `std::unique_ptr` / `std::shared_ptr` / containers (§12). If you write `delete` yourself, ask why.

---

## 7. Arrays and Strings

### 7.1 Built-in arrays vs `std::array` vs `std::vector`

```cpp
int a[5] = {1,2,3};              // {1,2,3,0,0}; size fixed at compile time; no bounds check
std::array<int,5> b{1,2,3};      // same layout, but knows its size, copies by value, has .at(), .size(), iterators
std::vector<int> v{1,2,3};       // heap buffer, grows
```

`a[10]` on a 5-element array is **UB** (may read garbage, may crash, may corrupt neighbours — a *buffer overflow*, a classic security hole). `.at(i)` throws `std::out_of_range` instead.

2-D: `int g[3][4];` is 3 rows of 4 contiguous ints (row-major). For dynamic grids use one `std::vector<int>` of size `R*C` and index `i*C + j` (cache-friendly), not `vector<vector<int>>` (rows scattered).

### 7.2 C-strings

A C-string is a `char` array ending with `'\0'`. `"hi"` is `const char[3]` = `{'h','i','\0'}`.

```cpp
const char* s = "GfG";   // points into read-only memory
// s[0] = 'g';           // UB (crash). The literal is const.
s = "other";             // fine: only the pointer changes
char t[] = "GfG";        // t is a modifiable COPY of the literal
t[0] = 'g';              // OK
```

`strlen`, `strcpy`, `strcmp` in `<cstring>` rely on the `'\0'`; missing terminator ⇒ buffer overrun. Prefer `std::string`.

### 7.3 `std::string` (it manages memory for you)

```cpp
#include <string>
std::string s = "hello";
s += " world";                 // append
s.size();  s.length();         // 11 (same)
s[0];  s.at(0);  s.front();  s.back();
s.substr(6, 5);                // "world"   (pos, len)
s.find("lo");                  // 3 ; std::string::npos if not found
s.replace(0, 5, "HELLO");  s.insert(0, ">> ");  s.erase(0, 3);
s.push_back('!');  s.pop_back();
s.compare("abc");  s == "x";  s < t;          // lexicographic
std::to_string(42);  std::stoi("42");  std::stod("3.5");   // conversions (stoi throws on junk)
s.c_str();                     // const char* (null-terminated) for C APIs
s.starts_with("he");  s.ends_with("ld"); s.contains("or");  // [C++20] / contains [C++23]
```

Other members worth knowing: `empty, clear, capacity, reserve, shrink_to_fit, resize, assign, append, rfind, find_first_of, find_last_of, find_first_not_of, copy, swap, begin/end/rbegin/rend, data`.

**Small String Optimization (SSO):** short strings (≈15 chars on libstdc++, 22 on libc++) live *inside* the string object — no heap allocation. Longer ones allocate. Hence `std::string` of a short key is very cheap.

`std::stringstream` (`<sstream>`) treats a string as a stream:

```cpp
std::istringstream in("10 20 30");  int n, sum = 0;
while (in >> n) sum += n;             // 60 — also the easiest way to split on whitespace
std::ostringstream out; out << "x=" << 5 << ',' << 2.5;  out.str();   // "x=5,2.5"
```

`std::getline(std::cin, line)` reads a full line; `std::getline(in, tok, ',')` splits on a delimiter.

### 7.4 `std::string_view` `[C++17]` and `std::span` `[C++20]`

*Non-owning views*: a `(pointer, length)` pair. Passing `string_view` instead of `const std::string&` accepts literals, strings, substrings **without allocating or copying**.

```cpp
void greet(std::string_view name) { std::cout << "hi " << name << '\n'; }
greet("Ann");                      // no temporary std::string
std::string s = "abc def";
std::string_view w{s.data() + 4, 3};   // "def" (no copy)
```

**Danger:** the view doesn't own the data. `std::string_view v = std::string("tmp");` dangles at the semicolon. Also not guaranteed null-terminated (don't pass `.data()` to C functions blindly).
`std::span<T>` is the same idea for any contiguous range: `void f(std::span<const int> xs)` accepts arrays, `vector`, `std::array`.

---

## 8. Classes & OOP

A **class** is a blueprint; an **object** is an instance occupying memory. Defining a class allocates nothing; creating an object does. Data members are per-object; **member functions exist once** (shared code) and receive `this` to know which object to work on.

```cpp
class Account {
public:                                   // interface: what the world may use
    explicit Account(std::string owner, double bal = 0)   // constructor
        : owner_(std::move(owner)), balance_(bal) {}      // member-initializer list
    void deposit(double x) { balance_ += x; }
    double balance() const { return balance_; }           // const member: promises not to modify *this
private:                                  // implementation: hidden
    std::string owner_;
    double balance_;
};
```

* **Access:** `public` (everyone), `protected` (class + derived), `private` (class + friends). *Why hide data?* So you can enforce invariants (e.g. balance ≥ 0) in one place and change internals without breaking users — **encapsulation**.
* **Member-initializer list** runs *before* the body and initializes members directly (not "default-construct then assign"). Required for `const` members, reference members and members/bases without default constructors. Members initialize in **declaration order**, not the list order.
* **`const` member function:** `this` is `const T*`; callable on const objects. Mark every getter `const`. `mutable` members (caches, mutexes) may change inside const functions.
* **`explicit`** on single-argument constructors/conversion operators prevents silent implicit conversions (`Account a = 5;` would otherwise compile).
* In-class member-function definitions are implicitly `inline`.

### 8.1 The special member functions (compiler can write these for you)

| Function | Signature | Called when |
|---|---|---|
| Default ctor | `T()` | `T t;` |
| Destructor | `~T()` | object dies (scope end, `delete`) |
| Copy ctor | `T(const T&)` | `T b = a;`, pass/return by value |
| Copy assign | `T& operator=(const T&)` | `b = a;` (b already exists) |
| Move ctor `[C++11]` | `T(T&&) noexcept` | `T b = std::move(a);`, return of local/temporary |
| Move assign `[C++11]` | `T& operator=(T&&) noexcept` | `b = std::move(a);` |

`T b = a;` → **copy constructor** (new object). `b = a;` → **copy assignment** (existing object).

**Default-generation rules** (simplified):
* If you declare *no* constructor, you get a default constructor. If you declare *any* ctor, you don't (write `T() = default;`).
* Default copy/move do **member-wise** copy/move — a **shallow copy** for raw pointers (two objects point at one buffer → double `delete`).
* Declaring a destructor, copy ops, or move ops suppresses/complicates the others. This leads to the rules:

> **Rule of Zero** (best): hold resources in members that manage themselves (`std::string`, `std::vector`, `std::unique_ptr`). Write *none* of the six.
> **Rule of Five**: if you must manage a resource yourself, define/default/delete **all five**: destructor, copy ctor, copy assign, move ctor, move assign.
> (Rule of Three was the C++98 version: destructor, copy ctor, copy assign.)

```cpp
class Buffer {                              // Rule of Five: owning raw array (teaching example)
    std::size_t n_; int* p_;
public:
    explicit Buffer(std::size_t n) : n_(n), p_(new int[n]{}) {}
    ~Buffer() { delete[] p_; }
    Buffer(const Buffer& o) : n_(o.n_), p_(new int[o.n_]) { std::copy(o.p_, o.p_ + n_, p_); }  // DEEP copy
    Buffer& operator=(const Buffer& o) { Buffer tmp(o); swap(tmp); return *this; }              // copy-and-swap: safe, handles self-assign
    Buffer(Buffer&& o) noexcept : n_(o.n_), p_(std::exchange(o.p_, nullptr)) { o.n_ = 0; }       // STEAL
    Buffer& operator=(Buffer&& o) noexcept { Buffer tmp(std::move(o)); swap(tmp); return *this; }
    void swap(Buffer& o) noexcept { std::swap(n_, o.n_); std::swap(p_, o.p_); }
};
// Modern version: struct Buffer { std::vector<int> v; };  <- Rule of Zero, nothing to write.
```

**Shallow vs deep copy**

```
 shallow (default, raw ptr):     deep (your copy ctor):
  a.p ─┐                          a.p ──► [1,2,3]
       ├──► [1,2,3]               b.p ──► [1,2,3]   (separate block)
  b.p ─┘   ⚠ double delete
```

`=default` / `=delete`: `Widget(const Widget&) = delete;` makes a type non-copyable (e.g. `unique_ptr`, `std::mutex`, `std::thread`).

**Delegating & inheriting constructors** `[C++11]`: `Account() : Account("anon") {}`; `using Base::Base;`.

### 8.2 Construction / destruction order

* Construct: **base classes (declaration order) → members (declaration order) → constructor body.**
* Destroy: exact reverse. Locals die in reverse order of declaration.
* Temporaries die at the end of the full expression; a temporary bound to a `const&` lives as long as that reference.
* Global/static objects: constructed before `main` / on first use (function-local static), destroyed after `main`.
* **Order of dynamic initialization across different .cpp files is unspecified** ("static init order fiasco"). Fix: function-local statics (Meyers singleton) or `constinit`/`constexpr`.

### 8.3 Copy elision & RVO (compiler optimization; mandatory in some cases)

```cpp
Widget make() { return Widget{}; }      // [C++17] prvalue: NO copy/move happens, guaranteed
Widget w = make();                       // object is built directly in w's storage
Widget make2() { Widget x; ... return x; }   // NRVO: allowed (not guaranteed); otherwise implicit MOVE
```

Therefore **don't `return std::move(local);`** — it blocks NRVO and is slower. Just `return local;`.

### 8.4 `static` members

```cpp
class Id {
  static inline int next_ = 0;     // [C++17] one shared variable for the whole class (inline: define in-class)
  int id_ = next_++;
public:
  static int issued() { return next_; }   // no `this`; call as Id::issued()
};
```

`static` members belong to the class, not to any object; static member functions can't touch non-static members. (Unrelated meanings of `static`: local static variable = persists; namespace-scope static = internal linkage.)

### 8.5 `friend`, nested/local classes, `union`

* `friend class LinkedList;` / `friend void dump(const T&);` grant access to privates. Friendship isn't transitive, mutual or inherited. Typical use: `operator<<`.
* Nested class: `class Outer { class Node {...}; };` for implementation details.
* `union`: members share the same memory — only one is "active" (reading another is UB in C++). Prefer `std::variant`.
* **Bit-fields**, **aggregate initialization** (`struct P{int x,y;}; P p{1,2};`), **designated initializers** `P p{.x=1,.y=2}` `[C++20]`.

### 8.6 The four OOP pillars, honestly

| Pillar | What | C++ tool |
|---|---|---|
| Encapsulation | hide data behind an interface | `private`, classes |
| Abstraction | expose *what*, hide *how* | abstract classes, interfaces, templates |
| Inheritance | "is-a" reuse / specialization | `: public Base` |
| Polymorphism | one interface, many behaviours | `virtual` (run time), templates/overloads (compile time) |

**Prefer composition over inheritance** ("has-a" beats "is-a" unless you truly need substitutability).

---

## 9. Inheritance & Polymorphism

```cpp
class Shape {
public:
    virtual ~Shape() = default;                 // MUST be virtual in a polymorphic base
    virtual double area() const = 0;            // pure virtual → Shape is abstract (interface)
    void describe() const { std::cout << "area=" << area() << '\n'; }
};
class Circle final : public Shape {             // final: no one may derive from Circle
    double r_;
public:
    explicit Circle(double r) : r_(r) {}
    double area() const override { return 3.14159265 * r_ * r_; }   // override: compiler checks it really overrides
};
std::unique_ptr<Shape> s = std::make_unique<Circle>(2);
s->describe();        // area=12.5664  — calls Circle::area through the base interface
```

### 9.1 Inheritance modes

| Base member is… | `public` inheritance | `protected` | `private` |
|---|---|---|---|
| public | public | protected | private |
| protected | protected | protected | private |
| private | inaccessible | inaccessible | inaccessible |

Only **public** inheritance models "is-a" (substitutable). `private` inheritance means "implemented-in-terms-of" (prefer a member instead). The default for `class` is private, for `struct` public — always write the mode.

### 9.2 What `virtual` does — vtable & vptr (the under-the-hood picture)

If a class has ≥1 virtual function, the compiler creates **one vtable per class** (static array of function pointers) and adds a hidden **vptr** (pointer to that vtable) to **every object**, set during construction.

```
 Circle object (heap/stack)               vtable for Circle (read-only, one per class)
 ┌──────────────┐                         ┌────────────────────────────┐
 │ vptr ─────────────────────────────────►│ [0] &Circle::~Circle       │
 ├──────────────┤                         │ [1] &Circle::area          │
 │ double r_    │                         │ [..] (+ type_info for RTTI)│
 └──────────────┘                         └────────────────────────────┘
 s->area()  compiles to:   load vptr; load vtable[1]; indirect call      ("virtual dispatch")
```

Costs: +8 bytes per object, one extra pointer chase and an *indirect branch* (can't usually inline; can mispredict). Cost is small normally, **significant in tight loops/HFT** → use templates/CRTP (§13) or `final`/devirtualization when the type is known.

Rules & gotchas:
* **Virtual destructor** in any base used polymorphically: `delete basePtr;` with a non-virtual dtor is UB (derived part never destroyed).
* Always write **`override`** (typos in signature otherwise silently create a *new* function). **`final`** on a function stops further overriding.
* Overriding requires identical parameter list and cv-qualifier (return type may be covariant).
* Default arguments are bound **statically** (by the pointer's declared type), not dynamically — don't put defaults on virtuals.
* **Never call virtual functions in constructors/destructors** to reach derived code: during base construction the object *is* a base, so the base's version runs.
* **Object slicing:** `Shape s = Circle(1);` copies only the `Shape` part. Pass/hold polymorphic types by pointer/reference.
* Name hiding: a derived function with the same name hides *all* base overloads (use `using Base::f;`).
* **Pure virtual with body**: `virtual ~Base() = 0;` is legal and *must* be defined (destructors always run, base last).
* Abstract class: has ≥1 pure virtual; cannot be instantiated; may have data, constructors and non-virtual members.
* **Early vs late binding:** non-virtual call → resolved at compile time using the *static type*. Virtual call through ptr/ref → resolved at run time using the *dynamic type*.
* Compile-time polymorphism = overloading + templates + CRTP (no vtable, fully inlinable).

### 9.3 Upcasting / downcasting & the four C++ casts

* **Upcast** (Derived* → Base*) is implicit and always safe.
* **Downcast** (Base* → Derived*) needs a cast.

| Cast | Use | Safety |
|---|---|---|
| `static_cast<T>(e)` | well-defined conversions: numeric, upcast, downcast *when you know the type* | checked at compile time only |
| `dynamic_cast<T>(e)` | downcast in a polymorphic hierarchy; returns `nullptr` (pointer) or throws `std::bad_cast` (reference) if wrong | checked at run time via RTTI (cost) |
| `const_cast<T>(e)` | add/remove `const`/`volatile`; modifying a truly-const object is UB | dangerous |
| `reinterpret_cast<T>(e)` | reinterpret bits (pointer ↔ integer, unrelated pointers) | very dangerous; for low-level code |
| `(T)e` C-style | tries all the above silently | avoid |

```cpp
Shape* s = get();
if (auto* c = dynamic_cast<Circle*>(s)) c->radius();   // only if it really is a Circle
```

`typeid(*s).name()` / `typeid(a)==typeid(b)` give RTTI type info (needs polymorphic type). `-fno-rtti` removes it (some low-latency shops do).

### 9.4 Multiple & virtual inheritance (the diamond)

📖 *C++ Primer 5e, Fig 18.2 — a `Panda` inherits `Bear` and `Endangered`; the object contains each base subobject:*

![Panda object layout (C++ Primer, Fig. 18.2)](images/panda_object.png)

If two bases share a common base, a plain derived object holds **two** copies of it (ambiguity, wasted space). `virtual` inheritance makes them share **one**:

![Virtual inheritance Panda hierarchy (C++ Primer, Fig. 18.3)](images/virtual_inheritance.png)

```cpp
struct ZooAnimal { std::string name; };
struct Bear    : virtual ZooAnimal {};
struct Raccoon : virtual ZooAnimal {};
struct Panda   : Bear, Raccoon {};      // exactly one ZooAnimal; the *most derived* class constructs it
```

Cost: extra indirection (virtual-base pointer), more complex construction. Keep hierarchies shallow; prefer interfaces (pure abstract classes, no data) for multiple inheritance.

### 9.5 Object layout in a derived class

A derived object = **base subobject first, then derived members** (that's why a `Base*` can legally point at the front of a `Derived`). Single inheritance: same address; multiple inheritance: the second base's pointer is adjusted by an offset when you upcast.

---

## 10. Operator Overloading, Exceptions, RAII

### 10.1 Operator overloading

Give your types natural syntax. Rules: can't invent new operators, can't change precedence/arity; don't overload `&&`, `||`, `,` (lose short-circuit/order). Keep meanings unsurprising.

```cpp
struct Vec2 {
    double x{}, y{};
    Vec2& operator+=(const Vec2& o) { x += o.x; y += o.y; return *this; }  // member: modifies *this
    friend Vec2 operator+(Vec2 a, const Vec2& b) { return a += b; }          // non-member, via +=
    friend bool operator==(const Vec2&, const Vec2&) = default;              // [C++20] member-wise compare
    auto operator<=>(const Vec2&) const = default;                           // [C++20] gives <,>,<=,>=,!=
    double& operator[](std::size_t i) { return i ? y : x; }
    explicit operator bool() const { return x != 0 || y != 0; }
};
std::ostream& operator<<(std::ostream& os, const Vec2& v) { return os << '(' << v.x << ',' << v.y << ')'; }
```

* `operator()` makes **function objects** (functors): `struct Less{ bool operator()(int a,int b)const{return a<b;} };` — what the STL calls everywhere.
* Prefix `T& operator++()`; postfix `T operator++(int)` (dummy int).
* Assignment `=`, `[]`, `()`, `->` **must** be members.
* User-defined literals: `constexpr long long operator""_kb(unsigned long long v){return v*1024;}` → `4_kb`.

### 10.2 Exceptions

```cpp
double divide(double a, double b) {
    if (b == 0) throw std::invalid_argument("divide by zero");   // throw any type; use std::exception subclasses
    return a / b;
}
try { divide(1, 0); }
catch (const std::invalid_argument& e) { std::cerr << e.what(); }   // catch by const reference (avoids slicing/copy)
catch (const std::exception& e)         { ... }                      // base catches derived; order specific → general
catch (...)                             { throw; }                    // anything; `throw;` rethrows the same exception
```

**What happens at `throw` — stack unwinding:** control jumps up the call stack to the nearest matching `catch`; every fully-constructed local in the frames passed is **destroyed (destructors run)** on the way. This is why RAII makes exception-safe code easy.

Standard hierarchy: `std::exception` → `logic_error` (`invalid_argument`, `out_of_range`, `domain_error`, `length_error`), `runtime_error` (`range_error`, `overflow_error`, `underflow_error`), `bad_alloc`, `bad_cast`, `bad_optional_access`, …

Rules: never let exceptions escape destructors (they are implicitly `noexcept`; throwing during unwinding → `std::terminate`); mark non-throwing functions `noexcept`; throw only for exceptional conditions; **exception guarantees**: *basic* (no leaks, valid state), *strong* (commit-or-rollback), *nothrow*.
Cost: no-throw path is ~free (table-based); the *throw* path is slow (microseconds) — **HFT code usually forbids exceptions on the hot path** (`-fno-exceptions`) and uses error codes, `std::optional`, `std::expected` `[C++23]`.

### 10.3 RAII — the key idiom of C++

> *Tie a resource's lifetime to an object's lifetime.* Constructor acquires; destructor releases. Scope exit (normal return **or** exception) always runs the destructor.

```cpp
class File {
    std::FILE* f_;
public:
    explicit File(const char* path) : f_(std::fopen(path, "r")) { if (!f_) throw std::runtime_error("open"); }
    ~File() { std::fclose(f_); }
    File(const File&) = delete;  File& operator=(const File&) = delete;   // single owner
    // read(), etc.
};
{ File f("data.txt"); work(f); }   // closed automatically, even if work() throws
```

Standard RAII types: `std::unique_ptr`, `std::shared_ptr`, `std::vector`/`std::string` (memory), `std::lock_guard`/`std::scoped_lock`/`std::unique_lock` (mutexes), `std::fstream` (files), `std::jthread` (threads). Ad-hoc cleanup: write a small scope-guard or use `std::unique_ptr` with a custom deleter.

---

## 11. Modern C++

### 11.1 Value categories — lvalue vs rvalue (the key to move semantics)

* **lvalue** — has a name/identity, you can take its address: `x`, `*p`, `arr[i]`, `obj.member`.
* **rvalue** — a temporary / about-to-die value you can't take the address of: `42`, `a + b`, `f()` returning by value, `std::move(x)`.
  (Precisely: *prvalue* = pure temporary; *xvalue* = "expiring" object, e.g. `std::move(x)`; *glvalue* = lvalue or xvalue.)

Quick test: **"can I write `&expr`?"** yes → lvalue.

```cpp
int x = 5;        // x : lvalue,  5 : rvalue
int& a = x;       // lvalue reference binds to lvalues
int&& b = 5;      // rvalue reference binds to rvalues   (b ITSELF is an lvalue — it has a name!)
const int& c = 5; // const lvalue-ref binds to anything (that's why old code could take temporaries)
```

### 11.2 Move semantics

*Problem:* copying a big `vector`/`string` just to throw the original away is wasteful.
*Idea:* if the source is a temporary (or you promise you're done with it), **steal its guts** (pointer swap) instead of duplicating.

```cpp
std::vector<int> a(1'000'000);
std::vector<int> b = a;              // COPY: allocates 1M ints, copies them
std::vector<int> c = std::move(a);   // MOVE: copies 3 pointers; a is now valid-but-unspecified (empty in practice)
```

```
 before move:  a.ptr ──► [ ...1M ints... ]        after:  a.ptr = nullptr
                                                          c.ptr ──► [ ...1M ints... ]
```

* **`std::move(x)` does NOT move anything.** It is just `static_cast<T&&>(x)` — a *permission slip* saying "treat x as an rvalue". The actual stealing is done by the move constructor/assignment that then gets selected.
* After a move the source must be destructible and assignable; don't use its value.
* Moving a `const` object silently *copies* (can't steal from const). Moving primitives = copying.
* Make move operations `noexcept`, otherwise `std::vector` growth falls back to copying (to keep its strong guarantee).
* Return locals by value (`return v;`) — implicit move/NRVO does the right thing.

📖 Effective Modern C++ Items 23–25 cover this in depth (`std::move`/`std::forward`, universal references, use `std::move` on rvalue refs and `std::forward` on universal refs).

### 11.3 Perfect forwarding, forwarding references, reference collapsing

In a **deduced** context, `T&&` is not an rvalue reference — it's a **forwarding (universal) reference** that binds to *anything* and remembers whether it was an lvalue or rvalue:

```cpp
template <class T> void wrapper(T&& arg) {   // forwarding reference
    target(std::forward<T>(arg));            // pass on EXACTLY as received (lvalue stays lvalue, rvalue stays rvalue)
}
int i = 1;
wrapper(i);    // T = int&  → arg is int&   → target(int&)
wrapper(2);    // T = int   → arg is int&&  → target(int&&)
```

Why `std::forward`? Inside `wrapper`, `arg` has a name, so it's an lvalue; forwarding restores its original category. Used by `std::make_unique`, `emplace_back`, `std::thread`, `std::function`, …

**Reference collapsing** (what makes it work): `T& &`→`T&`, `T& &&`→`T&`, `T&& &`→`T&`, `T&& &&`→`T&&`. *Only an rvalue-ref of an rvalue-ref stays an rvalue-ref.*

Exact-type rule: `void f(std::vector<int>&&)` is **not** universal (not a deduced template parameter); `auto&&` and `template<class T> f(T&&)` are.

### 11.4 `auto`, `decltype`, deduction rules (Meyers Items 1–4)

* `auto x = expr;` follows template deduction rules: drops top-level `const` and references.
* `auto&& r = expr;` forwarding ref.
* `decltype(auto)` `[C++14]` keeps exact type incl. references (use for perfect-return wrappers).
* Beware proxies: `auto b = vec_of_bool[0];` yields `std::vector<bool>::reference`, not `bool`.
* **Structured bindings** `[C++17]`:

```cpp
std::map<std::string,int> m{{"a",1}};
for (const auto& [key, val] : m) std::cout << key << '=' << val << '\n';
auto [it, inserted] = m.insert({"b", 2});
```

* **CTAD** `[C++17]`: `std::pair p{1, 2.5};  std::vector v{1,2,3};` (template args deduced from constructors).

### 11.5 Lambdas

```cpp
int base = 10;
auto add = [base](int x) { return x + base; };      // capture base BY VALUE (copy)
auto inc = [&base]()     { ++base; };               // capture by reference
auto all = [=]  { return base; };                   // capture everything used, by value
auto ref = [&]  { base++; };                        // by reference  (careful: dangling if lambda outlives variables)
auto gen = [](auto a, auto b) { return a + b; };    // generic lambda [C++14]
auto mv  = [p = std::move(ptr)]() { ... };          // init-capture / move-capture [C++14]
std::sort(v.begin(), v.end(), [](int a, int b){ return a > b; });
```

Under the hood a lambda is an **unnamed class with `operator()`**; the capture list becomes its data members. `[](...)` with no captures converts to a plain function pointer. Lambdas are `const` by default; `mutable` allows modifying captured copies. `[this]` captures the object pointer; `[*this]` `[C++17]` copies the object. Each lambda has its own unique type — store with `auto` or `std::function`. `constexpr` lambdas `[C++17]`; template lambdas `[]<class T>(T x){}` `[C++20]`.

### 11.6 Other modern features you must know

| Feature | Version | In one line |
|---|---|---|
| `nullptr` | 11 | typed null pointer |
| range-based `for` | 11 | `for (auto& e : c)` |
| `enum class` | 11 | scoped, strongly-typed enum |
| `override`, `final` | 11 | compiler-checked virtual overriding |
| `=default`, `=delete` | 11 | control special members & forbid overloads |
| `static_assert` | 11 | compile-time assert |
| `constexpr` (expanded) | 11/14/17/20 | functions evaluated at compile time; `std::vector`/`string` in constexpr in 20 |
| `std::unique_ptr` etc. | 11 | ownership types (§12) |
| `std::thread`, atomics | 11 | concurrency (§15) |
| user literals, `using` aliases | 11 | `using Vec = std::vector<int>;` (alias templates too) |
| `std::make_unique`, generic lambdas, digit separators `1'000'000` | 14 | |
| `if constexpr`, fold expressions, structured bindings, `inline` variables, CTAD | 17 | |
| `std::optional`, `variant`, `any`, `string_view`, `filesystem`, parallel algorithms | 17 | |
| **Concepts**, **ranges**, **coroutines**, **modules**, `<=>`, `std::span`, `std::format`, `consteval`, `std::jthread`, `std::bit_cast`, designated init | **20** | |
| `std::expected`, `std::print`, `std::flat_map`, `std::mdspan`, `deducing this`, `std::generator`, `import std;` | 23 | |

```cpp
// optional / variant / any [C++17]
std::optional<int> parse(std::string_view s);        // maybe-an-int, no heap
if (auto v = parse("42")) use(*v);  v.value_or(0);
std::variant<int, std::string> var = "hi";            // type-safe union
std::visit([](auto&& x){ std::cout << x; }, var);     // pattern-match on active type
std::get<std::string>(var);                           // throws bad_variant_access if wrong
```

```cpp
// fold expression [C++17] + variadic template [C++11]
template <class... Ts> auto sum(Ts... xs) { return (xs + ...); }   // sum(1,2,3) == 6
```

---

## 12. Smart Pointers

Smart pointers are RAII wrappers around `new`/`delete`. **Default rule:** use `std::make_unique` / `std::make_shared`; avoid naked `new`/`delete`. (`std::auto_ptr` was removed in C++17 — never use it.)

### 12.1 `std::unique_ptr<T>` — sole ownership, zero overhead

```cpp
#include <memory>
auto p = std::make_unique<Widget>(1, 2);       // [C++14]
p->work();  (*p).work();  p.get();  if (p) {...}
auto q = std::move(p);                          // ownership moves; p is now null.  Copying is deleted.
p.reset();  p.release();                        // reset: delete now; release: give up ownership (returns raw ptr)
auto arr = std::make_unique<int[]>(10);         // array form: arr[3]
std::unique_ptr<FILE, decltype(&fclose)> f{fopen("x","r"), &fclose};   // custom deleter
```

* Same size as a raw pointer (with a stateless deleter) and same speed; this is your **default** smart pointer.
* Returning `unique_ptr` from a factory function is the idiom: `std::unique_ptr<Shape> make(...)`; it converts to `shared_ptr` if needed.
* Pass as: `T*`/`T&` to *use*; `std::unique_ptr<T>` by value to *transfer ownership*.

### 12.2 `std::shared_ptr<T>` — shared ownership by reference counting

```cpp
auto a = std::make_shared<Widget>();     // 1 allocation: object + control block together
auto b = a;                              // copy: use_count() == 2
b.reset();                               // use_count() == 1; last owner destroys the object
a.use_count();
```

📖 Effective Modern C++ Item 19 — a `shared_ptr` is **two pointers**: one to the object, one to a heap **control block** that holds the strong count, the weak count and (optionally) a custom deleter/allocator:

![shared_ptr and its control block (Effective Modern C++, Item 19)](images/shared_ptr_control_block.png)

* Size: 2 pointers; the counts are updated **atomically** (thread-safe counting, but *not* thread-safe access to the pointee). Atomic increments make copies much slower than raw pointers — pass `const std::shared_ptr<T>&` (or `T&`) when you don't need to share ownership.
* `make_shared` is preferred (one allocation, exception-safe). Don't make two `shared_ptr`s from the same raw pointer (two control blocks → double delete). To get a `shared_ptr` to `this`, derive from `std::enable_shared_from_this<T>`.
* Aliasing/casting: `std::static_pointer_cast`, `std::dynamic_pointer_cast`.
* **Reference cycles leak:** `A` holds `shared_ptr<B>`, `B` holds `shared_ptr<A>` → counts never hit 0.

### 12.3 `std::weak_ptr<T>` — non-owning observer of a `shared_ptr`

```cpp
std::weak_ptr<Node> parent;               // breaks cycles; doesn't keep the object alive
if (auto sp = parent.lock()) sp->hello(); // lock(): get a shared_ptr if object still alive, else null
parent.expired();
```

Use for caches, observers, parent back-pointers.

### 12.4 Which one?

```mermaid
flowchart TD
  Q{"Need to own<br/>a heap object?"} -->|No| R["Use value, T&amp; or T* (non-owning)"]
  Q -->|Yes| S{"More than one owner<br/>really needed?"}
  S -->|No — default| U[std::unique_ptr]
  S -->|Yes| H[std::shared_ptr]
  H --> W{"Back-pointer / cycle /<br/>cache?"}
  W -->|Yes| WP[std::weak_ptr]
```

Don't reach for `shared_ptr` just "to be safe": it hides ownership design, adds atomic overhead, and causes non-deterministic destruction. In HFT you'll often avoid heap allocation altogether (pre-allocated pools/arrays).

---

## 13. Templates & Generic Programming

A **template** is a recipe the compiler uses to *generate* real functions/classes (**instantiation**) for each set of type arguments — at compile time, with no run-time cost. One template, many specialized, fully optimized versions.

```cpp
template <typename T>                       // `typename` and `class` are interchangeable here
T max_of(T a, T b) { return a > b ? a : b; }

max_of(3, 7);          // compiler generates max_of<int>
max_of(2.5, 1.5);      // max_of<double>
max_of<long>(3, 7L);   // explicit
// max_of(3, 2.5);     // ERROR: T deduced as int AND double — conflict
```

Because the compiler needs the full definition to instantiate, **template definitions go in headers**. Errors appear at instantiation and can be long — **concepts** (below) fix that.

### 13.1 Class templates, non-type parameters, aliases

```cpp
template <typename T, std::size_t N>
class StaticStack {
    T data_[N]; std::size_t top_ = 0;
public:
    void push(const T& v) { data_[top_++] = v; }
    T pop() { return data_[--top_]; }
};
StaticStack<int, 64> s;          // N is a compile-time constant; the array lives on the stack
template <class T> using Vec = std::vector<T>;     // alias template
template <auto V> struct Const { static constexpr auto value = V; };   // auto non-type param [C++17]
```

Members of a class template are only instantiated if used (lazy). Dependent names need `typename` (`typename T::value_type x;`) and `template` (`obj.template get<0>()`) disambiguators.

### 13.2 Specialization

```cpp
template <class T> struct Printer { static void p(const T& v){ std::cout << v; } };      // primary
template <> struct Printer<bool>  { static void p(bool v){ std::cout << (v?"yes":"no"); } };   // full specialization
template <class T> struct Printer<T*> { static void p(T* v){ std::cout << "ptr"; } };    // partial (classes only)
```

Functions can't be partially specialized — use overloading, `if constexpr`, or concepts instead. This is how `std::vector<bool>` is a bit-packed special case (and why it surprises).

### 13.3 Variadic templates & `if constexpr`

```cpp
template <class T, class... Rest>          // parameter pack
void print(const T& first, const Rest&... rest) {
    std::cout << first << ' ';
    if constexpr (sizeof...(rest) > 0) print(rest...);   // [C++17] branch discarded at compile time
}
print(1, "two", 3.0);      // 1 two 3
```

`if constexpr` replaces many SFINAE tricks: the discarded branch isn't even type-checked for the chosen instantiation.

### 13.4 SFINAE → Concepts `[C++20]`

*SFINAE* ("substitution failure is not an error"): if substituting types into a template signature fails, that overload is silently dropped. It powers `std::enable_if`, but the syntax is ugly. **Concepts** name the requirements and give readable errors:

```cpp
template <typename T>
concept Number = std::integral<T> || std::floating_point<T>;

template <Number T> T twice(T x) { return x * 2; }          // constrained template
auto twice2(Number auto x) { return x * 2; }                // abbreviated syntax
template <class T> requires std::totally_ordered<T> T mx(T a, T b);   // requires-clause

template <class T>
concept HasSize = requires(const T& t) { { t.size() } -> std::convertible_to<std::size_t>; };
// twice("hi");   // clear error: constraints not satisfied (const char* is not a Number)
```

Standard concepts live in `<concepts>` (`same_as, integral, floating_point, convertible_to, derived_from, invocable, regular, copyable, movable, totally_ordered, …`) and `<iterator>`/`<ranges>` (`input_iterator, forward_range, random_access_range, …`).

### 13.5 Type traits (`<type_traits>`) — compile-time questions about types

```cpp
static_assert(std::is_integral_v<int>);
static_assert(std::is_same_v<std::remove_reference_t<int&>, int>);
std::decay_t<const int&>            // int          (what "by value" would deduce)
std::conditional_t<(sizeof(void*)==8), uint64_t, uint32_t>
std::is_trivially_copyable_v<T>     // can memcpy? (important for serialization, containers)
std::is_nothrow_move_constructible_v<T>
std::invoke_result_t<F, Args...>
```

Families: `is_*` (queries), `add_/remove_*` (transforms: `remove_const`, `add_pointer`, `remove_cv`…), `enable_if`, `conditional`, `common_type`, `underlying_type`. The `_v` suffix gives the value, `_t` the type (`[C++17]`/`[C++14]`).

### 13.6 `constexpr` — computation at compile time

```cpp
constexpr int fib(int n) { return n < 2 ? n : fib(n-1) + fib(n-2); }
constexpr int f10 = fib(10);                       // computed by the compiler = 55
constexpr std::array<int,5> squares = []{ std::array<int,5> a{}; for(int i=0;i<5;++i) a[i]=i*i; return a; }();
```

Use to build lookup tables, validate config (`static_assert`), avoid startup cost. `consteval` forces compile time; `constinit` guarantees static initialization.

### 13.7 CRTP — static polymorphism without virtual

```cpp
template <class Derived>
struct Shape { double area() const { return static_cast<const Derived&>(*this).area_impl(); } };
struct Square : Shape<Square> { double s; double area_impl() const { return s*s; } };
```

The base calls the derived at compile time → inlinable, no vtable, no vptr. Used in high-performance libraries (Eigen, many trading frameworks). With C++23 "deducing this" it gets simpler.

### 13.8 Other template tools

`std::tuple`, `std::pair`, `std::apply`, `std::index_sequence`, `std::invoke`, `std::function`, `std::bind` (prefer lambdas), policy-based design, type erasure (`std::function`, `std::any`, `std::move_only_function` `[C++23]`).

---

## 14. The STL, Completely

The Standard Template Library = **containers** (hold data) + **iterators** (a uniform way to walk them) + **algorithms** (work on iterator ranges) + **function objects/lambdas** (customize behaviour) + **allocators** (where memory comes from).

```mermaid
flowchart LR
  C["Containers<br/>vector, map, ..."] -- "begin()/end()" --> I[Iterators]
  I --> A["Algorithms<br/>sort, find, transform..."]
  F["Callables<br/>lambda, functor"] --> A
  AL[Allocators] --> C
```

The genius: **algorithms don't know containers; containers don't know algorithms; iterators glue them.** `std::sort` works on `vector`, `deque`, a plain array — anything with random-access iterators.

### 14.1 Iterators — "generalized pointers"

An iterator supports `*it` (access), `++it` (advance), `it == it2`. A range is **half-open `[begin, end)`**: `end()` points *one past* the last element and must never be dereferenced.

```cpp
std::vector<int> v{10,20,30};
for (auto it = v.begin(); it != v.end(); ++it) std::cout << *it;   // 102030
```

| Category | Extra ability | Examples |
|---|---|---|
| Input | read once, forward | `istream_iterator` |
| Output | write once, forward | `ostream_iterator`, `back_inserter` |
| Forward | multi-pass, forward | `forward_list`, `unordered_*` |
| Bidirectional | `--it` | `list`, `set`, `map` |
| Random-access | `it + n`, `it[n]`, `it1 - it2`, `<` | `vector`, `deque`, `array`, `string`, raw pointers |
| Contiguous `[C++17/20]` | elements adjacent in memory | `vector`, `array`, `string` |

Helpers (`<iterator>`): `std::begin/end/cbegin/cend/rbegin/rend`, `std::next(it, n)`, `std::prev(it, n)`, `std::advance(it, n)`, `std::distance(a, b)`, `std::size`, `std::empty`, `std::data`, `std::ssize` `[C++20]`.
`const_iterator` (`cbegin/cend`) can't modify elements. **Reverse iterators** (`rbegin/rend`) walk backward; `.base()` converts back to a forward iterator (it points one element *after* the one the reverse iterator refers to):

📖 *C++ Primer 5e, Fig 10.1 — `begin/cend` vs `rbegin/crend`:*

![begin/end and rbegin/rend (C++ Primer, Fig. 10.1)](images/reverse_iterators.png)

**Adaptors:** `std::back_inserter(c)` (push_back on assignment), `front_inserter`, `inserter(c, pos)`, `std::move_iterator`, `std::istream_iterator<T>`, `std::ostream_iterator<T>(cout, " ")`.

```cpp
std::copy(v.begin(), v.end(), std::ostream_iterator<int>(std::cout, " "));   // print
std::vector<int> out;  std::copy_if(v.begin(), v.end(), std::back_inserter(out), is_even);
```

**Iterator invalidation** — the #1 STL bug source: after some operations, existing iterators/pointers/references to elements become invalid (using them is UB).

| Container | insert | erase | notes |
|---|---|---|---|
| `vector` | invalidates **all** if reallocation (size > capacity); otherwise at/after insertion point | at/after erase point | `reserve()` up front prevents reallocation |
| `deque` | insert in the middle: all; at either end: iterators invalid but **references/pointers stay valid** | middle: all; ends: only erased | |
| `list`, `forward_list` | **none** | only the erased element | stable |
| `map/set/multi*` | **none** | only the erased element | stable |
| `unordered_*` | rehash invalidates **iterators** (not references/pointers to elements) | only erased | |

Idiom to erase while iterating: `it = c.erase(it);` (erase returns the next iterator).

### 14.2 Choosing a container

```mermaid
flowchart TD
  A{"Need key lookup?"} -->|No| B[Sequence]
  A -->|Yes| K{"Need ordering / range queries?"}
  K -->|Yes| M["std::map / set<br/>(red-black tree, O(log n))"]
  K -->|No| UM["std::unordered_map / set<br/>(hash table, O(1) avg)"]
  B --> D{"Fixed size known<br/>at compile time?"}
  D -->|Yes| AR[std::array]
  D -->|No| E{"Need insert/erase at<br/>FRONT too?"}
  E -->|No| V["std::vector  ← DEFAULT"]
  E -->|Yes| DQ[std::deque]
  V -.rarely.-> L["list / forward_list<br/>only for O(1) splice / stable iterators"]
```

**Default = `std::vector`.** Contiguous memory = cache-friendly = usually beats "theoretically better" structures (`list`) by a huge margin up to surprisingly large sizes.

### 14.3 Complexity cheat-sheet

| Container | Access `[i]` | Find | Insert/erase end | Insert/erase middle | Insert/erase front | Notes |
|---|---|---|---|---|---|---|
| `array` | O(1) | O(n) | – | – | – | fixed size |
| `vector` | O(1) | O(n) | amortized O(1) back | O(n) | O(n) | contiguous |
| `deque` | O(1) | O(n) | O(1) both ends | O(n) | O(1) | chunked blocks |
| `list` | – | O(n) | O(1) | O(1) *given iterator* | O(1) | doubly linked |
| `forward_list` | – | O(n) | – | O(1) after iterator | O(1) | singly linked |
| `set`/`map` | – | O(log n) | O(log n) | O(log n) | – | sorted |
| `unordered_*` | – | O(1) avg, O(n) worst | O(1) avg | – | – | hash |
| `priority_queue` | top O(1) | – | push/pop O(log n) | – | – | heap |

### 14.4 `std::vector` — the workhorse (every member, with meaning)

Layout: three pointers — `begin`, `end` (one past last element) and `cap` (end of allocated storage). `size()` = end − begin; `capacity()` = cap − begin.

📖 *C++ Primer 5e, Fig 13.2 — the same strategy as `vector` (`elements`, `first_free`, `cap`):*

![Vector-like memory strategy (C++ Primer, Fig. 13.2)](images/strvec_memory.png)

**Growth:** when `push_back` finds `size == capacity`, `vector` allocates a bigger block (typically ×2 on libstdc++/libc++, ×1.5 on MSVC), **moves** (if `noexcept`, else copies) every element across, destroys the old ones, frees the old block. Hence *amortized* O(1) `push_back`, and **all iterators/references invalidate** on reallocation.

```cpp
#include <vector>
std::vector<int> v;                       // empty
std::vector<int> a(5);                    // 5 zeros          (parentheses = count)
std::vector<int> b(5, 7);                 // {7,7,7,7,7}
std::vector<int> c{5, 7};                 // {5,7}            (braces = elements)
std::vector<int> d(b.begin(), b.end());   // range
std::vector<std::vector<int>> g(R, std::vector<int>(C, 0));   // R×C grid
```

| Group | Members | Notes |
|---|---|---|
| **Element access** | `operator[]`, `at(i)` (bounds-checked, throws), `front()`, `back()`, `data()` | `data()` gives raw `T*` |
| **Iterators** | `begin, end, cbegin, cend, rbegin, rend, crbegin, crend` | |
| **Capacity** | `size, empty, max_size, capacity, reserve(n), shrink_to_fit()` | `reserve` avoids reallocations (**use it!**); doesn't change size |
| **Modifiers** | `push_back, emplace_back, pop_back, insert, emplace, erase, clear, resize, assign, swap` | |
| **Assignment/ops** | `operator=`, `==, <=>` (lexicographic compare), `std::erase(v, x)`, `std::erase_if(v, pred)` `[C++20]` | |
| **Allocator** | `get_allocator` | |

```cpp
v.push_back(4);                 // copies/moves an existing object in
v.emplace_back(4);              // constructs the object IN PLACE from args (no temporary) — e.g. emplace_back("abc", 3) for a string
v.insert(v.begin() + 1, 99);    // O(n): shifts the tail
v.erase(v.begin());             // O(n)
v.erase(std::remove(v.begin(), v.end(), 5), v.end());   // erase–remove idiom: remove() only MOVES kept items forward, erase() truncates
std::erase(v, 5);               // [C++20] same thing
v.resize(10);  v.resize(3, -1); // grow (value-init / fill) or shrink
v.clear();                      // size=0, capacity unchanged
std::vector<int>().swap(v);     // or v.shrink_to_fit() — actually release memory
```

`std::vector<bool>` is a bit-packed *special* container (proxy references; not a real container of bool) — use `std::vector<char>`/`std::bitset`/`std::deque<bool>` instead when you need real bools.
2-D access pattern: loop `i` (row) outer, `j` (col) inner for cache-friendly row-major traversal.

### 14.5 `std::array<T,N>` `[C++11]`

Zero-overhead wrapper of `T[N]` (no heap, same layout). Members: `operator[]`, `at`, `front`, `back`, `data`, `begin/end…`, `size`, `empty`, `max_size`, `fill(v)`, `swap`, comparison operators. Supports aggregate init `std::array<int,3> a{1,2,3};`, structured bindings, `std::get<I>(a)`, `std::to_array` `[C++20]`.

### 14.6 `std::deque<T>`

Double-ended queue: a **vector of fixed-size chunks** + index map. O(1) `push_front/push_back/pop_front/pop_back`, O(1) random access (slightly slower than vector), not contiguous (no `data()`). Members like `vector` minus `capacity/reserve/data`, plus `push_front, emplace_front, pop_front, shrink_to_fit`. Backing store for `std::stack` and `std::queue`.

### 14.7 `std::list<T>` (doubly linked) and `std::forward_list<T>` (singly linked)

Each element is a separate heap node: `[prev | value | next]`. No random access; **no invalidation**; O(1) insert/erase anywhere given an iterator; **poor cache behaviour and a heap allocation per element** — rarely the right choice.

* `list` members: `front, back, begin…, empty, size, max_size, clear, insert, emplace, erase, push_back, emplace_back, pop_back, push_front, emplace_front, pop_front, resize, swap, assign`, plus list-only algorithms (member functions, because they relink nodes in O(1)/O(n) without copying): **`merge, splice, remove, remove_if, reverse, unique, sort`** (`std::sort` needs random access, so lists have their own `.sort()`).
* `forward_list`: same minus `size`, `back`, `push_back`, `pop_back`; uses `before_begin()`, `insert_after, emplace_after, erase_after, splice_after, emplace_front, push_front, pop_front, remove, remove_if, unique, reverse, sort, merge, resize`.

```cpp
std::list<int> a{1,3,5}, b{2,4};
a.merge(b);               // both must be sorted → a = 1 2 3 4 5, b empty (relinking, no copies)
a.splice(a.begin(), c);   // move all nodes of c to the front of a in O(1)
a.remove(3);  a.unique(); a.reverse(); a.sort();
```

---

### 14.8 Ordered associative containers: `set`, `map`, `multiset`, `multimap`

Implemented as a **balanced binary search tree (red-black tree)**. Keys are **sorted** (default `std::less<Key>`), unique in `set/map`, duplicates allowed in `multi*`. Iteration order = sorted order. All lookups/inserts/erases O(log n). Keys are `const` inside (you can't change a key in place — erase and re-insert).

```
        map<int,string>  (red-black tree)
              ┌── 20 ──┐
          ┌─ 10 ─┐   ┌─ 30 ─┐          in-order traversal → 10, 20, 30 …
```

```cpp
#include <map>
std::map<std::string, int> age{{"ann", 30}, {"bob", 25}};
age["cat"] = 41;               // operator[]: finds OR INSERTS a default (0) — so even READING age["zed"] inserts!
age.at("ann");                 // throws std::out_of_range if missing (no insert)
auto [it, ok] = age.insert({"dan", 19});   // ok=false if key existed (no overwrite)
age.insert_or_assign("dan", 20);           // [C++17] insert or overwrite
age.try_emplace("eve", 22);                // [C++17] constructs value only if key absent
age.emplace("fay", 33);
if (auto f = age.find("bob"); f != age.end()) std::cout << f->second;   // (key,value) is a std::pair<const K,V>
age.count("bob");  age.contains("bob");    // contains [C++20]
age.erase("bob");  age.erase(it);
age.lower_bound(k); // first element >= k
age.upper_bound(k); // first element >  k
age.equal_range(k); // {lower, upper}
```

**Full member list (map/set family):** `begin…crend, empty, size, max_size, clear, insert, insert_range` `[C++23]`, `emplace, emplace_hint, erase, swap, extract, merge` `[C++17]` (node handles let you move nodes between containers without copying and even change a key), `count, find, contains, equal_range, lower_bound, upper_bound, key_comp, value_comp`; `map` adds `at, operator[], insert_or_assign, try_emplace`.

* `std::set<T>`: just keys — sorted unique. Great for "ordered unique", predecessor/successor (`lower_bound`), range queries.
* `multimap` has no `operator[]`/`at`.
* **Custom ordering:** `std::set<Foo, Cmp>` with a comparator that is a **strict weak ordering** (irreflexive, transitive, equivalence is transitive) — `<` fine, `<=` is **UB**.
* **Transparent comparators** (`std::less<>`) allow heterogeneous lookup (`find(string_view)` on `set<string>`) without constructing a temporary key.
* Pre-C++23 there's no random access / `nth` element; for order statistics use a policy-based tree (GNU pb_ds) or a Fenwick tree.
* **`std::flat_map` / `flat_set` `[C++23]`**: sorted vector under the hood — faster iteration/lookup, slower insert.

### 14.9 Hash containers: `unordered_set`, `unordered_map` (+ `multi`)

A **hash table with separate chaining**: `hash(key) % bucket_count` selects a bucket (a linked list of nodes).

```
 buckets:  [0]─►(k4)─►(k9)
           [1]
           [2]─►(k2)
           [3]─►(k7)─►(k1)─►(k5)      load_factor = size / bucket_count ; rehash when > max_load_factor (1.0)
```

```cpp
std::unordered_map<std::string,int> freq;
for (auto& w : words) ++freq[w];       // word-count in one line
freq.reserve(1000);                     // avoid rehashing; rehash(n), bucket_count(), load_factor(), max_load_factor()
```

* Average O(1) find/insert/erase; **worst O(n)** (many collisions/adversarial keys). Iteration order is unspecified and changes after rehash.
* Same API as `map` minus the ordered ops (`lower_bound/upper_bound`), plus `bucket, bucket_size, bucket_count, load_factor, max_load_factor, rehash, reserve, hash_function, key_eq`.
* **Custom key type** needs `operator==` and a hash:

```cpp
struct P { int x, y; bool operator==(const P&) const = default; };
template<> struct std::hash<P> { size_t operator()(const P& p) const noexcept { return std::hash<int>{}(p.x) * 31 + std::hash<int>{}(p.y); } };
std::unordered_set<P> s;
```

* Cache behaviour: node-based chaining ⇒ pointer chasing. For performance-critical code, people use open-addressing tables (Abseil `flat_hash_map`, Boost `unordered_flat_map`, `robin_hood`) — typically 2–5× faster.
* `map` vs `unordered_map`: need sorted order / range / predecessor → `map`; pure lookup → `unordered_map`.

### 14.10 Container adaptors: `stack`, `queue`, `priority_queue` (+ `flat_*` adaptors in C++23)

They wrap another container (`deque` by default; `vector` for `priority_queue`) and expose a restricted interface. **No iterators.**

```cpp
std::stack<int> st;  st.push(1); st.top(); st.pop();            // LIFO ;  members: empty, size, top, push, emplace, pop, swap
std::queue<int> q;   q.push(1); q.front(); q.back(); q.pop();   // FIFO ;  members: empty, size, front, back, push, emplace, pop, swap
std::priority_queue<int> mx;                                    // MAX-heap: top() is the largest
std::priority_queue<int, std::vector<int>, std::greater<int>> mn;   // MIN-heap
mx.push(3); mx.top(); mx.pop();                                 // members: empty, size, top, push, emplace, pop, swap
```

`pop()` returns `void` (so exception safety works) — read `top()`/`front()` first. A `priority_queue` is a binary heap managed by `std::push_heap`/`pop_heap` on a vector: push/pop O(log n), top O(1), building from n items O(n). `priority_queue` has no decrease-key: push a new entry and skip stale ones (lazy deletion) — standard for Dijkstra.
`std::priority_queue<pair<int,int>>` compares lexicographically; for custom order pass a lambda type: `auto cmp=[](auto&a,auto&b){return a.w>b.w;}; std::priority_queue<E,std::vector<E>,decltype(cmp)> pq(cmp);`

### 14.11 `std::pair`, `std::tuple`, `std::bitset`, `std::span`, `std::mdspan`

```cpp
std::pair<int,std::string> p{1,"a"};  p.first; p.second;  std::make_pair(1,"a");   // ordered lexicographically
std::tuple<int,double,char> t{1,2.5,'c'};  std::get<1>(t);  std::tie(a,b,c) = t;  std::tuple_cat(t1,t2);
auto [a, b, c] = t;                                       // structured binding
std::bitset<8> bs("10110000");  bs.set(1); bs.reset(0); bs.flip(); bs.test(3); bs.count(); bs.any(); bs.none(); bs.all();
bs.to_ulong(); bs.to_string(); bs[2]; bs & other; bs << 2;     // compile-time size N; compact bit array
```

### 14.12 Strings in the STL

`std::string` = `basic_string<char>` (a container of `char`!): all algorithms work on it. Also `wstring`, `u8string`, `u16string`, `u32string`. See §7.3.

### 14.13 Which container is fastest in practice? (rules of thumb)

1. `vector` for almost everything (sorted `vector` + `lower_bound` often beats `set` for lookup-heavy data).
2. `reserve` when the size is known; avoid `vector<vector<T>>` for matrices.
3. `unordered_map` for key lookup if you don't need order; consider a flat/open-addressing hash map for hot paths.
4. `deque`/ring buffer for queues; `list` almost never.
5. Prefer `emplace_*` for expensive-to-construct types; prefer `try_emplace`/`insert_or_assign` for maps.
6. Store *small objects by value*, not pointers (locality).

---

## 14.14 STL Algorithms (`<algorithm>`, `<numeric>`) — the complete map

Pattern: `std::algo(begin, end, [extra args], [predicate/op])`. Pass **iterator pairs**, never containers (except ranges versions in `std::ranges::`). Predicates/comparators are usually lambdas. Mostly **non-modifying** or **in-place**; algorithms never change a container's *size* by themselves (they can't — they only see iterators); use `erase`/`back_inserter` for that.

### Non-modifying (searching & counting)

| Algorithm | What it does | Complexity |
|---|---|---|
| `all_of / any_of / none_of(b,e,pred)` | quantifiers | O(n) |
| `for_each(b,e,f)` / `for_each_n` | apply `f` to each | O(n) |
| `count(b,e,x)` / `count_if(b,e,pred)` | how many | O(n) |
| `find(b,e,x)` / `find_if` / `find_if_not` | first match → iterator or `e` | O(n) |
| `find_end` / `find_first_of` / `adjacent_find` | last subrange / any-of-set / equal neighbours | O(n·m) |
| `search(b,e,b2,e2)` / `search_n` | first occurrence of a subsequence / run of n | O(n·m) |
| `mismatch(b1,e1,b2)` | first differing position (pair of iterators) | O(n) |
| `equal(b1,e1,b2)` | same elements? | O(n) |
| `is_permutation` | same multiset of elements | O(n²) worst |
| `lexicographical_compare` | dictionary order | O(n) |
| `min_element / max_element / minmax_element` | iterator to extremum | O(n) |
| `std::min, std::max, std::minmax, std::clamp(x,lo,hi)` | on values | O(1) |

### Modifying (copying/transforming) — need destination space!

| Algorithm | What it does |
|---|---|
| `copy / copy_if / copy_n / copy_backward` | copy ranges (use `back_inserter` for empty destinations) |
| `move / move_backward` | move-assign ranges |
| `fill / fill_n` | set all to a value |
| `generate / generate_n` | fill by calling a generator `f()` |
| `transform(b,e,out,f)` / binary version | map: `out[i] = f(in[i])` |
| `replace / replace_if / replace_copy` | substitute values |
| `swap / swap_ranges / iter_swap` | |
| `reverse / reverse_copy` | |
| `rotate / rotate_copy` | `rotate(b, mid, e)` makes `mid` the new first element |
| `shift_left / shift_right` `[C++20]` | shift elements |
| `shuffle(b,e,rng)` | random permutation (use `std::mt19937`; `random_shuffle` was removed) |
| `sample(b,e,out,n,rng)` | random subset |
| `unique / unique_copy` | collapse **adjacent** duplicates (sort first to dedupe all) |
| `remove / remove_if / remove_copy` | shift kept elements forward, return new logical end → **erase–remove idiom** |

```cpp
std::vector<int> v{5,3,5,1,3};
std::sort(v.begin(), v.end());                                 // 1 3 3 5 5
v.erase(std::unique(v.begin(), v.end()), v.end());             // 1 3 5      (dedupe)
std::transform(v.begin(), v.end(), v.begin(), [](int x){ return x*x; });   // 1 9 25
```

### Partitioning

`is_partitioned`, `partition(b,e,pred)` (true-group first, unstable), `stable_partition` (keeps relative order), `partition_copy`, `partition_point` (binary search on a partitioned range).

### Sorting & related

| Algorithm | Notes |
|---|---|
| `sort(b,e[,cmp])` | **introsort**, O(n log n) worst-case guaranteed; random-access only; **not stable** |
| `stable_sort` | merge-sort-like, keeps equal elements' order, may use extra memory |
| `partial_sort(b,mid,e)` | smallest `mid-b` elements sorted: O(n log k) (top-k) |
| `partial_sort_copy` | same, into another range |
| `nth_element(b,nth,e)` | O(n) average **quick-select**: element at `nth` is in final sorted position, smaller before, larger after (median in O(n)) |
| `is_sorted / is_sorted_until` | |

### Binary search (range must be **sorted** by the same comparator)

| Algorithm | Returns |
|---|---|
| `lower_bound(b,e,x)` | first element **≥ x** |
| `upper_bound(b,e,x)` | first element **> x** |
| `equal_range(b,e,x)` | `{lower, upper}` |
| `binary_search(b,e,x)` | bool |
All O(log n) with random-access iterators. `upper-lower` = count of x. For `set/map` use the *member* versions (the free versions would be O(n) on bidirectional iterators).

### Set operations (on **sorted** ranges)
`merge`, `inplace_merge`, `includes`, `set_union`, `set_intersection`, `set_difference`, `set_symmetric_difference`.

### Heap operations
`make_heap`, `push_heap`, `pop_heap`, `sort_heap`, `is_heap`, `is_heap_until`. (After `push_back` call `push_heap`; before `pop_back` call `pop_heap` — this is what `priority_queue` does.)

### Permutations
`next_permutation(b,e)`, `prev_permutation`, `is_permutation` — enumerates all permutations in lexicographic order (sort first to start from the smallest):

```cpp
std::sort(a.begin(), a.end());
do { /* use a */ } while (std::next_permutation(a.begin(), a.end()));
```

### Numeric (`<numeric>`)

| Algorithm | Meaning | Example |
|---|---|---|
| `accumulate(b,e,init[,op])` | left fold | `accumulate(v.begin(),v.end(),0LL)` — **init type decides the accumulator type** (`0` vs `0.0` vs `0LL`!) |
| `reduce` `[C++17]` | like accumulate but may reorder/parallelize | |
| `transform_reduce` | map + reduce (dot product) | |
| `inner_product(a1,a2,b,init)` | dot product | |
| `partial_sum` / `inclusive_scan` / `exclusive_scan` | prefix sums (`b[i] = a[0]+…+a[i]`) | |
| `adjacent_difference` | `b[i] = a[i]-a[i-1]` | |
| `iota(b,e,start)` | fill with start, start+1, … | |
| `gcd(a,b)`, `lcm(a,b)` `[C++17]` | | |
| `midpoint`, `lerp` `[C++20]` | overflow-safe average, interpolation | |

### Execution policies `[C++17]`
`std::sort(std::execution::par, b, e);` (also `seq`, `par_unseq`, `unseq` `[C++20]`) — parallel versions of most algorithms (needs TBB with GCC/libstdc++).

### Ranges library `[C++20]` — algorithms on containers + lazy pipelines

```cpp
#include <ranges>
namespace rv = std::views;
std::vector<int> v{1,2,3,4,5,6};
auto r = v | rv::filter([](int x){ return x % 2 == 0; })     // lazy: nothing computed yet
           | rv::transform([](int x){ return x * x; });
for (int x : r) std::cout << x << ' ';                       // 4 16 36
std::ranges::sort(v);  std::ranges::find(v, 3);  std::ranges::max(v);   // take containers directly
```

Views: `filter, transform, take, drop, take_while, drop_while, reverse, keys, values, elements, split, join, iota, counted, common, all, zip, enumerate, chunk, slide, stride` (the last six in C++23). `std::ranges::to<std::vector>(r)` `[C++23]` materializes. Views are cheap to copy; they don't own elements; beware dangling when the underlying container dies.

---

## 14.15 Functional utilities (`<functional>`)

* **Function objects:** `std::plus, minus, multiplies, divides, modulus, negate`, comparisons `equal_to, not_equal_to, greater, less, greater_equal, less_equal`, logical `logical_and/or/not`, bitwise `bit_and/or/xor`, `std::identity`. Transparent versions `std::less<>`, `std::greater<>`.
* **`std::function<R(Args...)>`** — type-erased holder for any callable (may allocate; one indirect call). `std::move_only_function` `[C++23]`, `std::function_ref` `[C++26]`.
* **`std::bind`, `std::bind_front` `[C++20]`, `std::mem_fn`, `std::invoke`, `std::ref/cref` (`reference_wrapper`)**, `std::hash`, `std::not_fn`, `std::bind_back` `[C++23]`.
* **Rule:** prefer lambdas over `std::bind`.

## 14.16 Other must-know library pieces

| Header | Contents |
|---|---|
| `<utility>` | `pair, move, forward, swap, exchange, declval, as_const, in_place, integer_sequence, cmp_less` (safe signed/unsigned compare `[C++20]`), `to_underlying` |
| `<optional>`, `<variant>`, `<any>`, `<expected>` | vocabulary types (§11.6) |
| `<memory>` | smart pointers, `allocator`, `construct_at`, `destroy_at`, `uninitialized_*`, `align`, `pmr` (polymorphic memory resources: `monotonic_buffer_resource`, `unsynchronized_pool_resource` — arena allocation for low latency) |
| `<chrono>` | `steady_clock::now()` for timing (monotonic), `system_clock` wall time, `duration_cast<microseconds>`, calendar/time zones `[C++20]`, `high_resolution_clock` (often alias of steady) |
| `<random>` | engines (`mt19937`, `mt19937_64`, `minstd_rand`), distributions (`uniform_int_distribution`, `normal_distribution`, `bernoulli`, `poisson`, `exponential`…), seed with `std::random_device` |
| `<cmath>` | `sqrt, pow, exp, log, log2, sin/cos/tan, floor/ceil/round/trunc, fabs, hypot, fma, isnan, isinf, erf, tgamma, cbrt, nextafter` + C++17 special functions |
| `<limits>` | `numeric_limits<T>::max()/min()/lowest()/epsilon()/infinity()/quiet_NaN()` |
| `<cstdlib>/<cstring>/<cctype>` | `abs, rand` (avoid), `memcpy, memset, memcmp, strlen`, `isdigit, isalpha, toupper` |
| `<numbers>` `[C++20]` | `std::numbers::pi, e, sqrt2` |
| `<bit>` `[C++20]` | `popcount, countl_zero, countr_zero, bit_width, bit_ceil, bit_floor, rotl, rotr, bit_cast, endian` |
| `<format>`, `<print>` | `std::format("{:>8.3f}", x)` |
| `<filesystem>` | paths, directory iteration, file sizes |
| `<fstream>` | `ifstream/ofstream/fstream` (RAII file I/O) |
| `<regex>` | `regex_match/search/replace` (slow — avoid in hot code) |
| `<thread>,<mutex>,<atomic>,<future>,<condition_variable>,<semaphore>,<latch>,<barrier>,<stop_token>` | §15 |
| `<source_location>`, `<stacktrace>` | diagnostics |
| `<ranges>`, `<generator>` | §14.14 |

```cpp
// timing a block
auto t0 = std::chrono::steady_clock::now();
work();
auto ns = std::chrono::duration_cast<std::chrono::nanoseconds>(std::chrono::steady_clock::now() - t0).count();
```

### Floating-point truths (quant must-knows)
* `0.1 + 0.2 != 0.3` — binary floating point can't represent most decimals. Compare with a tolerance: `std::abs(a-b) <= eps * std::max({1.0, std::abs(a), std::abs(b)})`.
* `double` has 53 bits of mantissa (~15–16 decimal digits); `float` 24 bits (~7). Summation order changes results — use Kahan summation or `long double` for accuracy.
* `NaN != NaN`; any comparison with NaN is false; `-ffast-math` removes NaN/inf guarantees and allows re-association (faster, riskier).
* Money/prices in HFT are usually **integers** (ticks/fixed-point), not floats.

---

## 15. Concurrency & the Memory Model

### 15.1 Threads, data races, mutexes

A **data race** = two threads access the same memory, at least one writes, no synchronization ⇒ **UB**.

```cpp
#include <thread>
#include <mutex>
int counter = 0; std::mutex m;
void work() { for (int i = 0; i < 100000; ++i) { std::lock_guard<std::mutex> lk(m); ++counter; } }
int main() { std::thread a(work), b(work); a.join(); b.join();   // join: wait; forgetting join/detach => terminate
             std::cout << counter; }                             // 200000 (always, thanks to the lock)
```

| Tool | Purpose |
|---|---|
| `std::thread` / `std::jthread` `[C++20]` (auto-joins, supports `stop_token`) | run code concurrently |
| `std::mutex`, `recursive_mutex`, `timed_mutex`, `shared_mutex` (many readers / one writer) | mutual exclusion |
| `lock_guard`, `scoped_lock` (locks several mutexes deadlock-free), `unique_lock` (movable, unlockable), `shared_lock` | RAII lock handles |
| `std::condition_variable` | wait until a condition holds (always with a predicate to survive spurious wakeups) |
| `std::future / promise / packaged_task / std::async` | get a result from another thread |
| `std::call_once`, `std::once_flag` | one-time init |
| `std::latch`, `std::barrier`, `std::counting_semaphore` `[C++20]` | sync primitives |
| `thread_local` | per-thread variable |

**Deadlock** = threads wait on each other's locks. Avoid by locking in a fixed global order or `std::scoped_lock(m1, m2)`. Keep critical sections tiny. Never call unknown code while holding a lock.

### 15.2 Atomics & memory ordering

`std::atomic<T>` makes single operations indivisible and defines how other memory operations are ordered around them.

```cpp
std::atomic<int> hits{0};
hits.fetch_add(1);                // atomic ++, thread-safe
hits.load(); hits.store(5); hits.exchange(7); hits.compare_exchange_strong(expected, desired);   // CAS
```

**Why ordering exists:** CPUs and compilers reorder memory operations for speed. `memory_order` says how much reordering you allow:

| Order | Guarantee | Typical use |
|---|---|---|
| `seq_cst` (default) | one global total order of all seq_cst ops | when unsure |
| `acquire` (load) / `release` (store) | writes before a *release* store become visible to a thread whose *acquire* load sees that store | publish data + flag; locks; SPSC queues |
| `acq_rel` | both, on a read-modify-write | |
| `relaxed` | atomicity only, **no ordering** | counters/statistics |
| `consume` | (effectively promoted to acquire) | avoid |

```cpp
// publish/consume pattern
int data; std::atomic<bool> ready{false};
// thread A:   data = 42;  ready.store(true, std::memory_order_release);
// thread B:   while (!ready.load(std::memory_order_acquire)) {}   use(data);   // guaranteed to see 42
```

`volatile` in C++ is **not** for threads (it only stops the compiler from optimizing away accesses, e.g. memory-mapped hardware). Use `atomic`.

**Lock-free programming** (HFT staple): single-producer/single-consumer (SPSC) ring buffer with two atomic indices (head, tail) and acquire/release — no locks, no syscalls, ~tens of ns. Use `alignas(64)` to place `head` and `tail` on separate cache lines.

### 15.3 False sharing & cache coherence

CPU caches move data in **64-byte cache lines**. If two threads write different variables on the *same* line, the line ping-pongs between cores ("false sharing") and speed collapses.

```cpp
struct alignas(64) PaddedCounter { std::atomic<long> v{0}; };   // each counter owns a full cache line
// C++17: std::hardware_destructive_interference_size (<new>) gives the portable constant
```

### 15.4 Parallel algorithms, `std::async`, thread pools
Prefer tasks over raw threads (`std::async(std::launch::async, f)` or a pool); prefer parallel algorithms (`std::execution::par`) for data parallelism; use OpenMP/TBB for heavy numeric loops. In HFT, threads are typically **pinned to isolated cores** and spin-wait (busy poll) instead of blocking.

---

## 16. Under the Hood

### 16.1 From C++ to assembly — see it yourself

```cpp
int square(int x) { return x * x; }
```

`g++ -O2 -S` (x86-64) →

```asm
square(int):
    mov  eax, edi        ; argument arrives in register edi
    imul eax, edi        ; multiply
    ret                  ; result returned in eax
```

Use **Compiler Explorer (godbolt.org)** daily: paste code, see assembly, compare `-O0/-O2/-O3`, GCC vs Clang. Learn to read basic x86-64: registers (`rax, rbx, rcx, rdx, rsi, rdi, rsp, rbp, r8–r15`), `mov, lea, add, sub, imul, cmp, jmp/jcc, call, ret, push, pop`, SSE/AVX vector ops (`vaddps`, `vmovups`).

### 16.2 Calling convention (System V AMD64 ABI)
First integer/pointer args go in `rdi, rsi, rdx, rcx, r8, r9`; floating args in `xmm0–7`; return in `rax`/`xmm0`; the caller pushes the return address with `call`; callee uses its stack frame. `this` is passed as the hidden first argument. Windows x64 uses a different convention (`rcx, rdx, r8, r9`). **ABI** = binary-level contract (layout, name mangling, calling convention) — why libraries compiled by different compilers/standard-library versions can fail to link/run together.

### 16.3 Name mangling
C++ allows overloading, so the compiler encodes the signature in the symbol: `int add(int,int)` → `_Z3addii`. `extern "C"` disables mangling (for C interop / stable plugin APIs). Inspect with `nm -C file.o`, `c++filt _Z3addii`.

### 16.4 What the optimizer does (`-O2`/`-O3`)
Inlining · constant folding / propagation · dead-code elimination · loop unrolling · **auto-vectorization (SIMD)** · common-subexpression elimination · strength reduction (`x*2 → x<<1`) · devirtualization · tail-call optimization · copy elision · reordering (so **don't benchmark with unused results** — the compiler deletes the work; use `benchmark::DoNotOptimize`). `-O0` = debug; `-Og` debug-friendly; `-O3 -march=native` fastest but not portable; `-flto` link-time optimization; PGO (profile-guided optimization) makes branch layout fit real traffic.

**Strict aliasing:** the compiler assumes an `int*` and a `float*` don't point to the same object. Type-punning via `reinterpret_cast` violates this (UB) — use `std::memcpy` or `std::bit_cast` `[C++20]`, which compile to a single mov.

### 16.5 Cache, locality, branches — why Big-O isn't everything
Approximate latencies (modern x86): register ≈ 0.3 ns · **L1 ≈ 1 ns (32 KB)** · **L2 ≈ 3–4 ns** · **L3 ≈ 10–20 ns** · **RAM ≈ 60–100 ns** · branch mispredict ≈ 5 ns (15–20 cycles) · system call ≈ 100s ns–µs · context switch ≈ µs.
* **Spatial locality:** iterating a `vector` touches consecutive bytes; the prefetcher streams them. A `list` jumps around → a cache miss per node (~100× slower than a hit).
* **Structure of Arrays (SoA) vs Array of Structures (AoS):** if a loop only needs `price`, store prices contiguously (`std::vector<double> price; std::vector<int> qty;`) instead of `vector<Order>` — fewer cache lines touched, SIMD-friendly.
* **Branch prediction:** unpredictable `if`s stall the pipeline; sorted/regular data runs faster; use branchless code (`cmov`, arithmetic masks) on the hot path; `[[likely]]/[[unlikely]]` `[C++20]` or `__builtin_expect` hints layout.
* **Data-oriented design:** design around how data is accessed, not around real-world objects.
* **Virtual calls / `std::function` / `shared_ptr` refcounts / `new`** are the usual hidden costs; measure with `perf`, `valgrind --tool=callgrind`, VTune, Google Benchmark.

### 16.6 Common UB / bug catalogue and how the machine sees it

| Bug | What really happens | Detect with |
|---|---|---|
| Out-of-bounds read/write | reads neighbouring data or corrupts it; may "work" | ASan, `.at()`, `-D_GLIBCXX_ASSERTIONS` |
| Use-after-free / dangling | memory reused by someone else | ASan |
| Double free | allocator metadata corrupted → abort | ASan, valgrind |
| Memory leak | allocated block never freed | LeakSanitizer, valgrind |
| Uninitialized read | whatever bits were left on the stack | MSan, `-Wuninitialized`, valgrind |
| Signed overflow | compiler assumes it can't happen → loops "disappear" | UBSan `-fsanitize=undefined` |
| Data race | torn/stale values, nondeterminism | TSan `-fsanitize=thread` |
| Stack overflow | SIGSEGV when guard page is hit | reduce recursion/locals |
| ODR violation | two different definitions; linker picks one | `-Wodr`, LTO |
| Iterator invalidation | pointer into freed buffer | ASan, debug-mode STL (`-D_GLIBCXX_DEBUG`) |

---

## 17. DSA with C++

### 17.1 Complexity in one page

Big-O describes how run time/memory *grows* with input size `n`, ignoring constants.

| Class | Name | n = 10⁶ takes about | Example |
|---|---|---|---|
| O(1) | constant | 1 op | array index, hash lookup |
| O(log n) | logarithmic | 20 ops | binary search, `map` find |
| O(n) | linear | 10⁶ | scan, `accumulate` |
| O(n log n) | linearithmic | 2·10⁷ | `sort`, merge sort |
| O(n²) | quadratic | 10¹² ✗ | nested loops, bubble sort |
| O(2ⁿ), O(n!) | exponential/factorial | impossible beyond n≈25 / 11 | subsets, permutations |

Rule of thumb for contests/interviews: ~10⁸ simple operations per second → if n = 10⁵ you need ≤ O(n log n); n = 10³ allows O(n²); n ≤ 20 allows O(2ⁿ).
*Amortized* O(1): occasional expensive ops averaged out (vector `push_back`). Space complexity counts extra memory (recursion stack too).

### 17.2 STL-first problem-solving toolbox

| Need | Use |
|---|---|
| dynamic array | `vector` |
| frequency count | `unordered_map<K,int>` / `map` |
| membership / dedupe | `unordered_set` / `set` (+ `sort`+`unique`) |
| sorted order, floor/ceil queries | `set/map` + `lower_bound/upper_bound` |
| LIFO (parentheses, DFS, monotonic stack) | `stack` / `vector` |
| FIFO (BFS, sliding window) | `queue` / `deque` |
| min/max extraction (Dijkstra, top-k, merge k lists) | `priority_queue` |
| top-k smallest in O(n) | `nth_element` |
| prefix sums | `partial_sum`; manual `pre[i+1]=pre[i]+a[i]` |
| bit manipulation / subsets | `bitset`, `1<<k`, `__builtin_popcount` |
| next lexicographic arrangement | `next_permutation` |

### 17.3 Core patterns with short, correct code

**Binary search on sorted data / on the answer**

```cpp
int lo = 0, hi = n - 1;                       // classic: find x in sorted a[]
while (lo <= hi) { int mid = lo + (hi - lo) / 2;      // (lo+hi)/2 can overflow!
    if (a[mid] == x) return mid; (a[mid] < x ? lo = mid + 1 : hi = mid - 1); }
return -1;
// "binary search on answer": smallest X where ok(X) is true (monotone predicate)
long long L = 0, H = 1e18; while (L < H) { auto M = L + (H - L) / 2; ok(M) ? H = M : L = M + 1; }
```

**Two pointers / sliding window** (O(n)): longest substring without repeating chars

```cpp
int longest(const std::string& s) { std::array<int,256> last; last.fill(-1);
    int best = 0, l = 0;
    for (int r = 0; r < (int)s.size(); ++r) { l = std::max(l, last[(unsigned char)s[r]] + 1); last[(unsigned char)s[r]] = r; best = std::max(best, r - l + 1); }
    return best; }
```

**Hashing for pair-sum** (two-sum, O(n))

```cpp
std::unordered_map<int,int> seen;                 // value -> index
for (int i = 0; i < n; ++i) { if (auto it = seen.find(target - a[i]); it != seen.end()) return {it->second, i}; seen[a[i]] = i; }
```

**Monotonic stack** (next greater element, O(n))

```cpp
std::vector<int> nge(n, -1); std::stack<int> st;               // stack holds indices with decreasing values
for (int i = 0; i < n; ++i) { while (!st.empty() && a[st.top()] < a[i]) { nge[st.top()] = a[i]; st.pop(); } st.push(i); }
```

**Linked list** (reverse) — know pointer manipulation cold

```cpp
struct Node { int val; Node* next; };
Node* reverse(Node* head) { Node *prev = nullptr; while (head) { Node* nx = head->next; head->next = prev; prev = head; head = nx; } return prev; }
// Floyd cycle detection: slow=slow->next; fast=fast->next->next; if slow==fast → cycle.
```

**Binary tree** (recursion = implicit stack)

```cpp
struct T { int v; T *l = nullptr, *r = nullptr; };
int height(T* t) { return t ? 1 + std::max(height(t->l), height(t->r)) : 0; }
void inorder(T* t, std::vector<int>& out) { if (!t) return; inorder(t->l, out); out.push_back(t->v); inorder(t->r, out); }   // sorted for a BST
// level order: queue<T*>; push root; pop → push children.   BST insert/search: go left if smaller, right if larger.
```

Tree traversals: pre-order (root,L,R), in-order (L,root,R), post-order (L,R,root), level-order (BFS).

**Graphs** — adjacency list `std::vector<std::vector<int>> g(n);`

```cpp
// BFS: shortest path in an UNWEIGHTED graph, O(V+E)
std::vector<int> dist(n, -1); std::queue<int> q; dist[s] = 0; q.push(s);
while (!q.empty()) { int u = q.front(); q.pop(); for (int v : g[u]) if (dist[v] < 0) { dist[v] = dist[u] + 1; q.push(v); } }
// DFS: recursion or explicit stack; visited[] array. Uses: connected components, cycle detection, topological sort, bridges.
// Dijkstra: non-negative weights, O((V+E) log V)
using P = std::pair<long long,int>;  std::priority_queue<P, std::vector<P>, std::greater<P>> pq;
std::vector<long long> d(n, LLONG_MAX); d[s] = 0; pq.push({0, s});
while (!pq.empty()) { auto [du, u] = pq.top(); pq.pop(); if (du > d[u]) continue;       // skip stale entries
    for (auto [v, w] : adj[u]) if (d[u] + w < d[v]) { d[v] = d[u] + w; pq.push({d[v], v}); } }
```

Also know: Bellman-Ford (negative edges), Floyd–Warshall (all pairs O(V³)), Kruskal/Prim (MST), Union-Find (DSU), topological sort (Kahn), Tarjan SCC.

**Union-Find** (near O(1))

```cpp
struct DSU { std::vector<int> p; DSU(int n) : p(n) { std::iota(p.begin(), p.end(), 0); }
  int find(int x) { return p[x] == x ? x : p[x] = find(p[x]); }              // path compression
  bool unite(int a, int b) { a = find(a); b = find(b); if (a == b) return false; p[a] = b; return true; } };
```

**Dynamic programming** = recursion + remembering results. Steps: define state → recurrence → base case → order → (optimize space).

```cpp
// 0/1 knapsack, O(n·W) time, O(W) space
std::vector<int> dp(W + 1, 0);
for (int i = 0; i < n; ++i) for (int w = W; w >= wt[i]; --w) dp[w] = std::max(dp[w], dp[w - wt[i]] + val[i]);   // w descending: each item used once
// Longest common subsequence: dp[i][j] = a[i-1]==b[j-1] ? dp[i-1][j-1]+1 : max(dp[i-1][j], dp[i][j-1]);
```

**Backtracking** (try → recurse → undo): subsets, permutations, N-Queens.

```cpp
void subsets(int i, std::vector<int>& cur, const std::vector<int>& a, std::vector<std::vector<int>>& out) {
    if (i == (int)a.size()) { out.push_back(cur); return; }
    subsets(i + 1, cur, a, out);                    // skip a[i]
    cur.push_back(a[i]); subsets(i + 1, cur, a, out); cur.pop_back();   // take a[i], then UNDO
}
```

**Heap/top-k:** keep a min-heap of size k → O(n log k). **Fenwick tree / segment tree** for prefix-sum/range queries with updates in O(log n). **Trie** for prefix lookups. **KMP / Z / rolling hash** for string matching. **Sieve of Eratosthenes** for primes in O(n log log n). **Fast exponentiation** `pow_mod` in O(log e). **Sorting** know merge sort (stable, O(n log n), extra O(n)), quick sort (average n log n, worst n²; in-place), heap sort (in-place n log n), counting/radix sort (O(n+k)).

### 17.4 How to practise DSA (a plan that works)
1. Learn each structure by *implementing it once* from scratch (dynamic array, linked list, stack/queue, hash table, BST, heap, graph, DSU, trie).
2. Then solve problems **by pattern** (two-pointer, sliding window, binary search, BFS/DFS, DP, greedy, heap, intervals, backtracking, bit tricks) — ~15 problems per pattern on LeetCode/Codeforces/AtCoder/CSES.
3. Before coding: restate → example → brute force → optimize → complexity → edge cases (empty, size 1, duplicates, overflow, negatives).
4. Post-solve: re-implement from memory a week later. Read others' solutions.
Books: *Introduction to Algorithms* (CLRS), *Competitive Programmer's Handbook* (free), *Algorithms* (Sedgewick), *Elements of Programming Interviews*.

---

## 18. Elite C++ / HFT / Quant Engineering

### 18.1 What "low latency" really means

In HFT the goal is a **tiny, predictable tail latency** (p99/p99.9, not the average) from "market data packet arrives" to "order leaves". Budgets are microseconds to hundreds of nanoseconds. Anything with unpredictable cost on the **hot path** is banned.

**Hot path rules**

| Avoid on the hot path | Why | Do instead |
|---|---|---|
| `new`/`delete`/`malloc`, growing containers | lock + unpredictable time, page faults | pre-allocate at startup: object pools, arenas, `reserve()`, `std::pmr::monotonic_buffer_resource`, fixed-capacity arrays |
| exceptions | slow throw path, bigger code | error codes, `std::optional`, `std::expected` |
| virtual calls, `std::function` | indirect branch, no inlining | templates, CRTP, `final`, function pointers resolved once |
| mutexes / blocking syscalls | context switch, priority inversion | lock-free SPSC queues, busy-polling, per-thread data |
| `std::shared_ptr` copies | atomic refcount | ownership by unique_ptr/indices/references |
| `std::map`, `unordered_map` (node based) | pointer chasing, allocation | sorted vectors, flat hash maps, arrays indexed by id/price-level |
| I/O, logging with formatting | syscalls, locks | async logger: push raw binary to a ring buffer; format on another core |
| `std::string` building, `iostream` | allocation, locale | fixed char buffers, `std::to_chars`/`from_chars`, `string_view` |
| page faults, TLB misses | first-touch cost | pre-fault memory (`mlockall`, touch pages), huge pages |
| unpredictable branches | pipeline flush | branchless code, hot/cold split (`[[unlikely]]`), PGO |
| context switches / interrupts | µs jitter | CPU **pinning** (`taskset`/`pthread_setaffinity_np`), `isolcpus`, `nohz_full`, IRQ affinity, real-time priority |

### 18.2 Techniques worth learning (in order)

1. **Measure first.** `perf stat/record`, flame graphs, Google Benchmark, `rdtsc`/`steady_clock`, cache-miss counters. Optimize the measured bottleneck, nothing else.
2. **Cache-friendly data:** SoA, struct packing/ordering, `alignas(64)`, hot/cold field split, avoid false sharing, prefetch (`__builtin_prefetch`).
3. **Memory management:** pools/arenas, intrusive containers, placement `new`, custom allocators; know `mmap`, huge pages, NUMA (keep a thread's data on its own socket).
4. **Compile-time computation:** `constexpr`, templates, `if constexpr`, policy classes — move work out of run time.
5. **Lock-free structures:** SPSC ring buffer (acquire/release), MPSC, sequence locks, `std::atomic` with the weakest correct ordering. Verify with TSan and stress tests; most lock-free code you write the first time is wrong.
6. **SIMD:** auto-vectorization (`-O3 -march=native`, restrict, aligned data), intrinsics (`<immintrin.h>` AVX2/AVX-512), `std::experimental::simd`.
7. **Networking/kernel bypass:** UDP multicast market data, `epoll`, then DPDK / Solarflare ef_vi / Onload; PTP time sync; FPGA at the extreme end.
8. **Binary protocols:** FIX/FAST/ITCH/OUCH/SBE; parse with zero copies using `std::span`/pointer casts on packed structs (`static_assert(sizeof==…)`, `memcpy` for unaligned reads); endianness (`std::byteswap` `[C++23]`).
9. **Order book design:** price levels in a flat array/ring indexed by (price − base) or a sorted small vector; orders in an intrusive pool; best-bid/ask cached.
10. **Determinism & testing:** replayable event-sourced architecture (same input → same output), deterministic time source, unit tests + backtests + sanitizers.

### 18.3 A minimal SPSC lock-free ring buffer (the canonical example)

```cpp
template <class T, std::size_t N>             // N must be a power of two
class SpscQueue {
    static_assert((N & (N - 1)) == 0, "N must be a power of two");
    alignas(64) std::atomic<std::size_t> head_{0};   // consumer index (own cache line)
    alignas(64) std::atomic<std::size_t> tail_{0};   // producer index (own cache line)
    alignas(64) T buf_[N];
public:
    bool push(const T& v) {                                       // called by ONE producer thread only
        auto t = tail_.load(std::memory_order_relaxed);
        if (t - head_.load(std::memory_order_acquire) == N) return false;   // full
        buf_[t & (N - 1)] = v;                                      // mask instead of modulo
        tail_.store(t + 1, std::memory_order_release);              // publish the element
        return true; }
    bool pop(T& out) {                                            // called by ONE consumer thread only
        auto h = head_.load(std::memory_order_relaxed);
        if (h == tail_.load(std::memory_order_acquire)) return false;       // empty
        out = buf_[h & (N - 1)];
        head_.store(h + 1, std::memory_order_release);
        return true; }
};
```

Why it works: each index is written by exactly one thread; `release` on the store guarantees the slot is fully written before the other side sees the new index; `acquire` on the load guarantees the reader sees that data. No locks, no allocation, no syscall.

### 18.4 What quant developers also need

* **Numerics:** floating-point behaviour (§14.16), stable algorithms, `std::fma`, Kahan summation, avoiding catastrophic cancellation, random number generation (`mt19937_64`, `std::normal_distribution`; PCG/xoshiro for speed), reproducible seeds.
* **Linear algebra libraries:** **Eigen** (header-only, expression templates), Armadillo, BLAS/LAPACK/MKL; know row- vs column-major layouts.
* **Pricing & models:** Black–Scholes, binomial trees, Monte Carlo (variance reduction, antithetic variates), PDE finite-difference, Greeks (analytic, bump, AAD — *automatic adjoint differentiation* implemented with operator overloading/templates), curve building, calibration (Levenberg–Marquardt), time-series (Kalman filter), optimization (convex solvers).
* **Data handling:** columnar layouts, memory-mapped files, Apache Arrow/Parquet, tick-data compression.
* **Parallel compute:** OpenMP, TBB, `std::execution::par`, CUDA for GPU Monte Carlo.
* **Engineering practices:** CMake, unit tests (GoogleTest/Catch2), benchmarks (Google Benchmark), CI with sanitizers & static analysis (`clang-tidy`, `cppcheck`), code review, `-Wall -Wextra -Werror`.
* **Math foundation:** probability, statistics, linear algebra, stochastic calculus basics, optimization.

### 18.4b Roadmap (12 months, assuming ~1–2 h/day)

| Months | Focus | Proof of mastery |
|---|---|---|
| 1–2 | Basics → OOP → RAII → STL (this README §3–14) | implement `vector`, `unique_ptr`, a string class, small STL clones |
| 3 | Modern C++ (move, templates, lambdas, concepts) | write a generic `Matrix<T>`; a type-safe event dispatcher |
| 3–5 | DSA daily (patterns above) | 300+ problems; can derive any structure on a whiteboard |
| 5–6 | Concurrency + memory model | thread pool, SPSC queue, passes TSan |
| 6–8 | Under the hood: asm, cache, perf tools | beat `std::` baselines with measurements; explain every instruction in a hot loop |
| 8–10 | Low-latency project | order book + matching engine with <1 µs per update; replayable tests |
| 10–12 | Domain (HFT: networking, protocols / Quant: numerics, models) | market-data feed handler; Monte Carlo pricer with Greeks |

Read: *C++ Primer*, *Effective Modern C++*, *Effective C++* & *More Effective C++* (Meyers), *A Tour of C++* (Stroustrup), *C++ Concurrency in Action* (Williams), *The C++ Standard Library* (Josuttis), *C++ Templates: The Complete Guide* (Vandevoorde et al.), *Optimized C++* (Kurt Guntheroth), *Computer Systems: A Programmer's Perspective*, *What Every Programmer Should Know About Memory* (Drepper), Agner Fog's optimization manuals, CppCon talks (Chandler Carruth, Carl Cook "When a Microsecond Is an Eternity", Fedor Pikus, Herb Sutter), Jonathan Müller's blog, and the *C++ Core Guidelines*.

---

## 19. Every Keyword — What It Does and *Why*

| Keyword | What it does | Why it exists / when to use |
|---|---|---|
| `alignas` / `alignof` | set / query alignment | cache-line alignment, SIMD, avoiding false sharing |
| `asm` | inline assembly | rare; use intrinsics instead |
| `auto` | deduce type | less typing, avoids mismatched types |
| `bool`, `true`, `false` | boolean | |
| `break` / `continue` | leave loop/switch / next iteration | |
| `case`, `default`, `switch` | multi-way branch on integral/enum | jump table, faster than if-chains |
| `catch`, `try`, `throw` | exception handling | error propagation with automatic cleanup |
| `char`, `char8_t`, `char16_t`, `char32_t`, `wchar_t` | character types | text encodings (UTF-8/16/32) |
| `class` / `struct` / `union` / `enum` | define types | `class`: private by default; `struct`: public; `union`: shared storage; `enum class`: scoped constants |
| `co_await`, `co_yield`, `co_return` | coroutines `[C++20]` | suspendable functions: generators, async I/O |
| `concept`, `requires` | constrain templates `[C++20]` | readable errors, overloading by capability |
| `const` | read-only | compiler-enforced intent; lets optimizer & callers rely on it |
| `consteval`, `constexpr`, `constinit` | compile-time evaluation | move work to the compiler |
| `const_cast`, `static_cast`, `dynamic_cast`, `reinterpret_cast` | named casts | greppable, each with narrow power (§9.3) |
| `decltype` | type of an expression | exact types in generic code |
| `default` | `=default` ask compiler to generate; `default:` label | |
| `delete` | free `new` memory; `=delete` forbid a function | prevent copying, prevent bad overloads |
| `do`, `for`, `while` | loops | |
| `else`, `if` | branching (`if constexpr` compile-time) | |
| `explicit` | forbid implicit conversion | avoid surprising conversions |
| `export` / `import` / `module` | modules `[C++20]` | faster builds than `#include`, no macro leakage |
| `extern` | declared elsewhere; `extern "C"` = C linkage | share a variable/function across TUs; call C code |
| `final` | stop overriding/deriving | enables devirtualization; design intent |
| `friend` | grant access to privates | operators, tightly-coupled helper classes |
| `goto` | jump to label | basically never |
| `inline` | allow multiple identical definitions | header-defined functions/variables (ODR) |
| `mutable` | member modifiable in const object | caches, mutexes inside const functions |
| `namespace` | name scope | avoid name collisions |
| `new` | allocate + construct | dynamic lifetime; prefer `make_unique` |
| `noexcept` | promise not to throw (also an operator) | optimizations; move-if-noexcept |
| `nullptr` | null pointer literal | type-safe null |
| `operator` | define/overload operator | natural syntax for user types |
| `override` | this overrides a virtual | compile error on mismatch |
| `private`, `protected`, `public` | access control | encapsulation |
| `register` | removed in C++17 | historical hint; ignored |
| `return` | exit function with value | |
| `sizeof`, `sizeof...` | size in bytes / pack size | memory layout, generic code |
| `static` | (1) persistent local; (2) file-private (internal linkage); (3) class-wide member | three unrelated meanings — know which |
| `static_assert` | compile-time check | fail the build early |
| `template`, `typename` | generic code / dependent type | one definition → many types |
| `this` | pointer to current object | member functions' hidden parameter |
| `thread_local` | one variable per thread | avoid sharing/locking |
| `typedef`, `using` | type alias | `using` is clearer and supports templates |
| `typeid` | RTTI type info | run-time type identification |
| `virtual` | late-bound function / virtual base | run-time polymorphism / diamond fix |
| `void` | no value / untyped pointer | |
| `volatile` | every access is a real access | memory-mapped hardware only — **not** threading |
| `and, or, not, xor, bitand, bitor, compl…` | alternative operator spellings | legacy keyboards |

---

## 20. Pitfalls, Tooling, Sources

### 20.1 Top 25 pitfalls (memorize)

1. Uninitialized variables → always initialize (`{}`).
2. Returning reference/pointer to a local.
3. `delete` vs `delete[]` mismatch; double delete; use after delete → use smart pointers/containers.
4. Raw owning pointers and the Rule of Three/Five violations (shallow copy).
5. Non-virtual destructor in a polymorphic base.
6. Object slicing (passing derived by value to base).
7. Calling virtuals in constructors/destructors.
8. Iterator/reference invalidation after `push_back`/`insert`/`erase`/rehash.
9. `map[key]` silently inserts.
10. `for (auto x : big_objects)` copies; use `const auto&`.
11. `vector<bool>` isn't a normal container.
12. Signed/unsigned comparison; signed overflow UB; narrowing.
13. Using `string_view`/`span`/lambda `[&]` captures beyond the lifetime of what they refer to.
14. Dangling references to temporaries (e.g. a range-for over `f().get_vector()` where `f()` returns a temporary object whose member is iterated — the temporary dies before the loop body in C++20 and earlier).
15. `std::move` on const or on something you still use afterwards; `return std::move(local);`.
16. Forgetting `override`; default arguments on virtuals.
17. Data races; `volatile` as synchronization; double-checked locking without atomics.
18. `using namespace std;` in headers.
19. Mixing `new[]`/`delete`, `malloc`/`delete`.
20. Static initialization order across TUs.
21. Comparing floating-point with `==`.
22. `a[i]` unchecked; off-by-one; `size() - 1` on an empty `vector` (unsigned wrap-around → huge number).
23. Throwing from destructors.
24. Macros with side effects (`#define SQ(x) x*x`) → use `constexpr`/inline.
25. Benchmarking without optimization or letting the compiler delete the work.

### 20.2 Tooling checklist
* **Compilers:** GCC, Clang, MSVC. Flags: `-std=c++20 -O2 -g -Wall -Wextra -Wpedantic -Wshadow -Wconversion`; debug: `-O0 -g -fsanitize=address,undefined`; threads: `-fsanitize=thread`.
* **Build:** CMake + Ninja; dependency managers vcpkg/Conan.
* **Debug/profile:** `gdb`/`lldb`, `valgrind`, `perf`, flame graphs, Compiler Explorer, `objdump -d`, `nm`, `ldd`.
* **Quality:** `clang-format`, `clang-tidy`, `cppcheck`, unit tests (GoogleTest, Catch2), Google Benchmark.
* **Reference:** cppreference.com, ISO draft (eel.is/c++draft), C++ Core Guidelines, isocpp.org FAQ.

### 20.3 Sources used for this rewrite
* Lippman, Lajoie, Moo — *C++ Primer*, 5th ed. (Addison-Wesley, 2013): Figures 10.1, 13.2, 18.2, 18.3 reproduced for study.
* Scott Meyers — *Effective Modern C++* (O'Reilly, 2014): Item 19 control-block diagram reproduced for study.
* cppreference.com and the ISO C++ standard drafts for language/library details beyond C++14.
* The original README of this repository (concepts reorganized; several inaccuracies corrected — see changelog below).

### 20.4 Changelog from the previous README — corrections
* *Inlining:* loops, `static` locals and recursion do **not** categorically prevent inlining; the keyword is a linker/ODR permission and a hint.
* *Array out-of-bounds:* `arr[10]=9` is **undefined behaviour**, not a guaranteed segfault; same for reading.
* *String literal:* `char* s = "x"` is ill-formed in modern C++ (must be `const char*`); modifying a literal is UB.
* *References vs data structures:* linked lists/trees use pointers (or smart pointers/indices), not references — but that is because references can't be reseated or null.
* *Smart pointers:* `auto_ptr` is removed (C++17); `unique_ptr` is the default; `make_unique/make_shared` preferred.
* *`#include <bits/stdc++.h>`:* GCC-only, non-portable; include specific headers.
* *Near/far/huge pointers:* obsolete 16-bit DOS concepts; removed.
* *Stack/heap "thread-safety" claims and fragmentation text* tightened.
* *Copy elision:* mandatory for prvalues since C++17 (not just an optimization).
* *"Pure destructor", "dummy constructor":* clarified — a pure virtual destructor needs a body; "dummy constructor" isn't a standard term.
* Added: modern C++ (move, forwarding, lambdas, concepts, ranges), complete STL, concurrency/memory model, performance/under-the-hood, DSA patterns, HFT/quant roadmap.

---
**Happy coding — and measure everything.** ⭐ If this helped you, star the repo and share it.

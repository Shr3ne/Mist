# Mist

**Mist** is a dynamically typed programming language implemented in Rust, inspired by the idea of shaping iron with water.

This project is an implementation of the tree-walk interpreter and bytecode virtual machine concepts explored in Robert Nystrom's excellent book, *Crafting Interpreters*.

## 🚀 Features

Mist currently supports:

- **Data Types:** Numbers (`f64`), Booleans, Strings, and `nil`.
- **Arithmetic & Comparison:** `+`, `-`, `*`, `/`, `>`, `<`, `>=`, `<=`, `==`, `!=`.
- **Logical Negation:** `!`.
- **String Concatenation:** Implicit type coercion (e.g., `print "Version " + 1;` outputs `Version 1`).
- **Variables:** Dynamically typed variable declarations using `var`.
- **Control Flow:** `if`, `else`, and `while` statements.
- **Block Scoping:** Nested environments using `{ ... }`, with support for variable shadowing.
- **Comments:** Single-line comments using `//`.

## 📝 Roadmap

The project is being developed in phases, following the concepts introduced in *Crafting Interpreters*.

### Phase 1: Front-End

- [X]  Lexer / Scanner
- [X]  Parser (Recursive Descent)
- [X]  Abstract Syntax Tree (AST)

### Phase 2: Tree-Walk Interpreter

- [X]  Tree-Walking Evaluator
- [X]  Dynamic Runtime Values
- [X]  Global & Local Environments
- [X]  Block Scoping

### Phase 3: State & Control Flow

- [X]  Variable Declarations and Assignment
- [X]  Variable Shadowing
- [X]  Conditional Branching (`if` / `else`)
- [X]  Loops (`while`)

### Upcoming Features

- [ ]  Logical Operators (`and` / `or`)
- [ ]  Functions & Callables
- [ ]  Closures
- [ ]  Classes & Instances
- [ ]  Bytecode Virtual Machine

## 💻 Getting Started

### Prerequisites

Ensure you have [Rust](https://www.rust-lang.org/tools/install) and Cargo installed.

### Running Mist

Start the interactive REPL:

```bash
cargo run
```

Execute a Mist script:

```bash
cargo run script.mist
```

### Example

```javascript
var language = "Mist";
var version = 1;

if (version < 2) {
    print "Welcome to " + language + "!";
}

var counter = 1;

while (counter <= 3) {
    print "Loading step: " + counter;
    counter = counter + 1;
}
```

**Output:**

```text
Welcome to Mist!
Loading step: 1
Loading step: 2
Loading step: 3
```

## 📈 Development Log

### Phase 3: State & Control Flow — In Progress

Transitioned Mist from a basic expression evaluator into a stateful, Turing-complete language.

Implemented a variable environment system using nested Rust `HashMap`s to maintain program state. Introduced lexical scoping through environment chaining, allowing nested blocks and variable shadowing. Added conditional branching with `if` / `else` and implemented `while` loops to support iterative execution.

### Phase 2: Tree-Walk Interpreter — Completed

Built the execution backend, enabling the interpreter to traverse and evaluate the Abstract Syntax Tree node by node.

Introduced a `MistValue` enum to represent dynamically typed runtime values, alongside runtime error handling and type checking. Extended the `+` operator to support both numerical addition and string concatenation.

### Phase 1: Front-End — Completed

Built the lexical analysis and parsing pipeline.

Implemented a lexer that converts raw source code into tokens, with lookahead support for multi-character operators such as `<=` and `==`.

Developed a Recursive Descent Parser that consumes these tokens and constructs a hierarchical Abstract Syntax Tree (AST), while enforcing operator precedence and expression associativity.

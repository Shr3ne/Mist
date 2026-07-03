Mist

Mist is a dynamically typed programming language built in Rust, inspired by water shaping iron.

This project is a Rust implementation of the tree-walk interpreter and bytecode virtual machine designed in Robert Nystrom's excellent book, Crafting Interpreters.

🚀 Features Currently Supported

Data Types: Numbers (f64), Booleans, Strings, and nil.

Arithmetic & Logic: +, -, *, /, >, <, >=, <=, ==, !=, !

String Concatenation: Implicit coercion (e.g., print "Version " + 1; -> Version 1)

Variables: Dynamically typed declarations using var.

Control Flow: if / else conditional branching and while loops.

Block Scoping: { ... } syntax supporting nested local environments and variable shadowing.

Comments: Single-line // comments.

📝 Todo (In Progress)

$$x$$

 Lexer / Scanner

$$x$$

 Parser (Abstract Syntax Trees via Recursive Descent)

$$x$$

 Tree-Walking Evaluator

$$x$$

 Global & Local Environments (Block Scope)

$$x$$

 Control Flow (If/While)

$$$$

 Logical Operators (and / or)

$$$$

 Functions & Callables

$$$$

 Closures

$$$$

 Classes & Instances

$$$$

 Bytecode Virtual Machine (Phase 2)

💻 Running the Project

Ensure you have Rust and Cargo installed.

Start the interactive REPL:

cargo run



Run a Mist script file:

cargo run script.mist



Example Mist Script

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



📈 Progress Reports & Dev Log

Phase 3: State & Control Flow (Current)
Successfully transitioned from a pure calculator to a Turing-complete language. Implemented a Vars environment system utilizing nested Rust HashMaps to store program state. Added lexical scoping via environment chaining for { ... } blocks. Hooked up conditional branching (if/else) and native Rust loops to seamlessly handle Mist while loops.

Phase 2: The Tree-Walk Interpreter (Completed)
Built the execution back-end. The interpreter successfully walks the Abstract Syntax Tree node-by-node to evaluate mathematical equations. Implemented a MistValue enum to handle dynamic type checking and runtime error propagation at execution time. Upgraded the + operator to handle string concatenation.

Phase 1: The Front-End (Lexing & Parsing) (Completed)
Constructed the scanning and parsing pipeline. The Lexer successfully reads raw source code strings and chops them into precise tokens, utilizing lookahead for multi-character operators (<=, ==). The Recursive Descent Parser flawlessly consumes those tokens to build a hierarchical Abstract Syntax Tree (AST) that strictly enforces standard order of operations (PEMDAS).

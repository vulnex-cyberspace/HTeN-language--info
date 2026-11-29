# HTeN-language--info
H10 / HTEN Programming Language

Own Syntax. Own Runtime. Own Ecosystem.

<p align="center">
  <strong>An independent, strongly typed, general-purpose programming language.</strong>
</p>---

1. Introduction

HTEN (H10) is an independent programming language project designed to establish its own programming syntax, grammar, interpreter, compiler, runtime, virtual machine, standard libraries, package manager, and development environment.

Unlike projects that simply rename existing programming-language keywords, HTEN aims to establish an independent language identity with its own execution architecture.

The initial language engine is being developed using TypeScript.

TypeScript is the implementation technology, not the language in which HTEN developers are expected to write their programs.

HTEN source code uses the ".h10" extension.

Official Project Information

Property| Specification
Language| HTEN
Original identity| H10
Category| General-purpose programming language
Type system| Strongly typed design
Implementation| TypeScript
Source extension| ".h10"
Library extension| ".hlib"
Official IDE| HTEN Studio
Package manager| HPM
Compiler| Planned
Interpreter| Under development
Virtual machine| Future development
Native runtime| Long-term goal
Self-hosting| Long-term goal

Project status: Active language design and development.

---

2. Project Vision

HTEN is being designed around three fundamental pillars.

H10 Language

The programming language itself, including syntax, grammar, types, operators, functions and programming semantics.

H10 Runtime

The execution environment responsible for memory, variables, scopes, functions, exceptions and program execution.

HTEN Studio

The official development environment for writing, executing, managing and debugging HTEN programs.

Supporting ecosystem:

- HPM — HTEN Package Manager.
- HLIB — HTEN Library Ecosystem.
- H10 SDK — Developer tools and APIs.
- HTEN Documentation — Official technical reference.

---

3. Official Syntax

HTEN has its own syntax conventions.

The following examples represent the established language design.

3.1 Language Prefix

HTEN instructions use:

"ten."

Example:

ten.p{strg}="hello world"

Output:

hello world

The components are:

- "ten." — Language namespace.
- "p" — Output-related identifier.
- "{strg}" — Declared data type.
- "=" — Assignment.
- ""hello world"" — String value.

Typed declarations must follow the language grammar.

The interpreter must not silently accept an untyped declaration as an equivalent replacement.

3.2 Comments

HTEN uses "#" for comments.

# This is an HTEN comment

ten.p{strg}="Hello HTEN"

Comments are ignored during program execution.

3.3 Case Sensitivity

HTEN is case-sensitive.

The official examples use lowercase identifiers such as:

ten.p
ten.i
ten.type

The interpreter must follow the exact casing defined by the grammar.

3.4 Statement Termination

Statement termination must follow the official HTEN grammar.

Examples in this specification omit semicolons where the established syntax does not require them.

---

4. Variables

HTEN supports typed variables.

Basic declaration

ten.name{strg}="Anandhu"

ten.age{int}="21"

Multiple data types

A variable can declare multiple types.

ten.user_name{strg, int}=ten.p" Hten,123"

Expected combined output:

Hten123

Another example:

ten.user_name{strg, int, float}=ten.p"Hten, 123,1.5"

Declared types:

strg
int
float

The exact multi-value storage and mapping semantics remain subject to formal specification.

Type inspection

ten.type{ten.user_name}=ten.p

Expected type information:

type=strg, int

Variable architecture

Each variable should internally maintain:

Property| Description
Name| Variable identifier
Type| Declared type or types
Value| Stored value
Scope| Variable scope
Location| Source-code position

---

5. Input System

HTEN uses "ten.i" for input.

Basic input

ten.i="enter a number"

Expected interaction:

enter a number

Typed input

ten.num{int}=ten.i"enter a number"

Expected behavior:

1. Display the input prompt.
2. Receive user input.
3. Validate the input against "int".
4. Convert the value.
5. Store the converted value.
6. Report an error if conversion fails.

String input

ten.name{strg}=ten.i"enter your name"

Numeric input

ten.age{int}=ten.i"enter your age"

Input conversion must be implemented by the HTEN runtime.

---

6. Data Types

HTEN currently defines ten primary data types.

Data type| Description| Example
"strg"| String| ""hello""
"int"| Integer| "123"
"float"| Decimal number| "1.5"
"bloon"| Boolean| "true"
"complex-num"| Complex number| "1+3j"
"list"| Ordered mutable collection| "[1,2,3,4]"
"tuple"| Ordered collection| "[1,2,3,4]"
"set"| Unique-value collection| "[1,2,3,4]"
"dist"| Dictionary/key-value collection| Key-value pairs
"non"| Nothing/null value| "nothing"

6.1 String

ten.p{strg}="hey"

6.2 Integer

ten.p{int}="123"

6.3 Float

ten.p{float}="1.5"

6.4 Boolean

ten.p{bloon}="true"

The false literal spelling and accepted boolean representations require finalization.

6.5 Complex Number

ten.p{complex-num}="1+3j"

6.6 List

ten.list{
    ten.p[1,2,3,4]
}

6.7 Tuple

ten.tuple {
    ten.p[1,2,3,4]
}

6.8 Set

ten.set{
    ten.p[1,2,3,4]
}

6.9 Dictionary

ten.dist{
    ten.p[("name":"Hten"
           "time":"12")]
}

6.10 Nothing

ten.non=nothing

Collection delimiters, mutation behavior, duplicate handling and dictionary separators require complete grammar definitions before implementation.

---

7. Output and Expression Evaluation

HTEN supports typed output and processed-expression output.

7.1 Direct Typed Output

ten.p{strg}="hello world"

Output:

hello world

7.2 Expression Output

ten.num1{int}="10"
ten.num2{int}="20"

ten.p:{num1+num2}=*/

Output:

30

The "=*/" marker identifies the processed-expression output form.

The interpreter must distinguish between:

- Typed declarations.
- Direct output.
- Variable references.
- Expression evaluation.
- Input instructions.

These operations must not be treated as interchangeable syntax.

---

8. Operators

HTEN's initial arithmetic operator specification includes seven operators.

Operator| Operation
"+"| Addition
"-"| Subtraction
"*"| Multiplication
"/"| Division
"//"| Integer division
"%"| Modulus
"**"| Exponentiation

8.1 Addition

ten.num1{int}="10"
ten.num2{int}="20"

ten.p:{num1+num2}=*/

Output:

30

8.2 Subtraction

ten.num1{int}="10"
ten.num2{int}="20"

ten.p:{num1-num2}=*/

Output:

-10

8.3 Multiplication

ten.num1{int}="10"
ten.num2{int}="30"

ten.p:{num1*num2}=*/

Output:

300

8.4 Division

ten.num1{int}="10"
ten.num2{int}="30"

ten.p:{num1/num2}=*/

Output:

0.333333...

8.5 Integer Division

ten.p:{num1//num2}=*/

Output:

0

Integer division removes the fractional part according to the current specification.

8.6 Modulus

ten.p:{num1%num2}=*/

Output:

10

8.7 Power

ten.p:{num1**num2}=*/

Performs exponentiation.

---

9. Planned Language Features

The long-term language design includes:

Feature| Status
Basic syntax| Specification established
Comments| Specification established
Variables| Initial syntax established
Data types| Initial specification established
Input/output| Initial syntax established
Arithmetic| Initial syntax established
Comparison operators| Planned
Logical operators| Planned
Conditions| Planned
Loops| Planned
Functions| Planned
Recursion| Planned
Collections| Initial syntax proposed
String manipulation| Planned
Type conversion| Planned
Exception handling| Planned
File handling| Planned
Object-oriented programming| Planned
Modules| Planned
Async programming| Planned
Concurrency| Planned
Advanced system programming| Long-term goal

Only verified and tested functionality should be described as implemented.

---

10. Interpreter Architecture

The HTEN interpreter must be an independent execution engine.

Execution pipeline:

         H10 SOURCE CODE
              |
              v
        SOURCE MANAGER
              |
              v
            LEXER
              |
              v
            TOKENS
              |
              v
           PARSER
              |
              v
             AST
              |
              v
      SEMANTIC ANALYSIS
              |
              v
         TYPE CHECKER
              |
              v
          INTERPRETER
              |
              v
          EXECUTION
              |
              v
         H10 RUNTIME
              |
              v
        STANDARD LIBRARY
              |
              v
            OUTPUT

Lexer

Recognizes:

- Language prefixes.
- Identifiers.
- Type declarations.
- String literals.
- Numeric literals.
- Operators.
- Delimiters.
- Comments.
- Special output markers.

Parser

Converts tokens into structured syntax representations.

It validates the grammar and rejects unsupported syntax.

Abstract Syntax Tree

The AST represents HTEN programs in a structured format.

Example:

ten.p{strg}="hello world"

Illustrative AST:

Program
 └── TypedOutput
      ├── Type: strg
      └── Value:
           └── StringLiteral
                └── "hello world"

Semantic Analyzer

Checks:

- Variable declarations.
- Type compatibility.
- Valid expressions.
- Scope access.
- Function references.
- Module availability.

Type Checker

Validates typed assignments and expression operations.

Interpreter

Executes validated HTEN syntax through the runtime.

---

11. Compiler and Intermediate Representation

HTEN is intended to support both interpreted and compiled execution.

Proposed architecture:

           H10 SOURCE
                |
                v
              LEXER
                |
                v
              PARSER
                |
                v
               AST
                |
                v
        SEMANTIC ANALYSIS
                |
                v
           TYPE CHECKER
                |
                v
       INTERMEDIATE REPRESENTATION
                |
         +------+------+
         |             |
         v             v
     INTERPRETER    COMPILER
         |             |
         v             v
     EXECUTION     BYTECODE
                       |
                       v
                  H10 VIRTUAL
                    MACHINE

The initial implementation will prioritize interpretation.

The compiler, bytecode generator and virtual machine are future development objectives.

---

12. H10 Runtime

The runtime is independent of HTEN Studio.

Proposed components:

runtime/
│
├── engine.ts
├── executor.ts
├── variables.ts
├── memory.ts
├── scopes.ts
├── operators.ts
├── functions.ts
├── exceptions.ts
├── module-loader.ts
├── task-manager.ts
└── system-interface.ts

Runtime responsibilities:

- Program execution.
- Variable storage.
- Memory management.
- Scope management.
- Expression evaluation.
- Function execution.
- Exception handling.
- Module loading.
- Resource management.
- Execution cancellation.

Future runtime goals include bytecode execution, garbage collection, asynchronous tasks and native platform integration.

---

13. Addressing Programming-Language Limitations

One HTEN development objective is to explore alternative solutions to common limitations encountered in existing programming environments.

Common limitation| HTEN development objective
Slow interpreted execution| Bytecode VM and native compilation
Runtime type errors| Stronger type validation
High memory consumption| Efficient runtime memory architecture
Threading restrictions| Independent concurrency design
Dependency conflicts| HPM dependency management
Deployment complexity| Standalone runtime and executable packaging
Limited low-level access| Native runtime and system interfaces
Platform-specific behavior| Cross-platform execution architecture
Difficult library management| Standardized HLIB ecosystem

These are design objectives, not verified performance advantages.

Performance, memory usage and concurrency must be evaluated through benchmarks.

---

14. HTEN Standard Library

Proposed standard-library modules:

Module| Purpose
core| Core functionality
math| Mathematical operations
random| Random number generation
string| String processing
collections| Collection operations
filesystem| File handling
datetime| Date and time
json| JSON processing
regex| Pattern matching
statistics| Statistical operations
network| Networking
system| System interfaces
database| Database connectivity
graphics| Graphics operations
threading| Thread operations
asyncio| Asynchronous programming
cryptography| Cryptographic operations
logging| Logging
testing| Automated testing

Import proposal:

ten.imp/lib="math"

Each standard library should eventually provide:

- Defined APIs.
- Documentation.
- Type definitions.
- Error handling.
- Unit tests.
- Runtime integration.

---

15. HPM — HTEN Package Manager

HPM is the official package management system.

Proposed commands:

hpm install package
hpm uninstall package
hpm update
hpm list
hpm search package
hpm build
hpm run

HPM is intended to provide:

- Package installation.
- Package removal.
- Dependency management.
- Semantic versioning.
- Package metadata.
- Lockfiles.
- Local libraries.
- Package registry.
- Integrity verification.
- Dependency security checks.

Example project:

MyProject/
│
├── main.h10
├── hten.json
├── hpm.lock
├── packages/
└── assets/

Example "hten.json":

{
  "name": "myproject",
  "version": "1.0.0",
  "description": "My first HTEN project",
  "entry": "main.h10",
  "dependencies": {}
}

---

16. HTEN Studio

HTEN Studio is the official IDE.

Planned Features

- HTEN code editor.
- Syntax highlighting.
- Autocomplete.
- ".h10" file support.
- File explorer.
- Project management.
- Run and Stop controls.
- Integrated terminal.
- Output panel.
- Error console.
- Debugger.
- Formatter.
- Linter.
- Library browser.
- HPM integration.

Technology

- React.
- TypeScript.
- Monaco Editor.
- Web Workers.
- Browser storage where appropriate.

Visual Direction

- Dark charcoal background.
- Black editor panels.
- Purple, blue and green syntax highlighting.
- Minimal professional interface.
- Responsive desktop and Android layouts.

Development constraint: Existing HTEN Studio UI must be preserved during interpreter and grammar updates unless a separate UI redesign is explicitly approved.

---

17. Development Roadmap

Version| Development milestone
0.1| Lexer and tokenizer
0.2| Parser and AST
0.3| Variables and types
0.4| Input, output and operators
0.5| Conditions and loops
0.6| Functions
0.7| Collections
0.8| Standard libraries
0.9| Error handling and debugging
1.0| Initial stable language
1.1| HPM integration
1.2| HTEN Studio integration
2.0| Bytecode virtual machine
3.0| Native compilation
4.0| Self-hosting

Each milestone must be tested before the next milestone begins.

---

18. Mandatory Development Rules

All HTEN development must follow these principles.

1. Inspect the existing codebase before making changes.
2. Preserve existing working functionality.
3. Never unnecessarily recreate the project.
4. Preserve the established HTEN syntax.
5. Never redesign the existing IDE during language-engine updates.
6. Build a genuine lexer and parser.
7. Use an independent TypeScript interpreter.
8. Implement real type validation.
9. Never simulate program execution.
10. Never hardcode expected output.
11. Never use JavaScript "eval()" to execute HTEN source.
12. Never translate HTEN source into Python.
13. Add automated tests.
14. Fix regressions.
15. Update documentation.
16. Report completed and incomplete features honestly.

---

19. Current Language Decisions

Some details require additional formalization.

Topic| Current decision
Language prefix| "ten."
Direct output| "ten.p{type}=value"
Input| "ten.i"
Comments| "#"
String type| "strg"
Integer type| "int"
Float type| "float"
Boolean type| "bloon"
Complex type| "complex-num"
List type| "list"
Tuple type| "tuple"
Set type| "set"
Dictionary type| "dist"
Null type| "non"
Type inspection| "ten.type{variable}=ten.p"
Expression output| "=*/"
Arithmetic| "+ - * / // % **"
Multiple types| "{strg, int}"
Import| "ten.imp/lib="math""

Further specification is needed for:

- Multi-type value mapping.
- Boolean false literal.
- Collection grammar.
- Variable references.
- Reassignment.
- Scope rules.
- Type conversion.
- Function syntax.
- Conditional syntax.
- Loop syntax.
- Exception syntax.

These details must be finalized without silently replacing established syntax.

---

20. Interpreter Acceptance Tests

The following program is an important acceptance target.

ten.name{strg}="Anandhu"

ten.age{int}="21"

ten.p:{name}=*/

ten.p:{age}=*/

Expected output:

Anandhu
21

Additional required tests:

- Valid typed declarations.
- Invalid untyped declarations.
- Multiple-type declarations.
- Invalid type conversions.
- User input.
- Arithmetic.
- Expression evaluation.
- Comments.
- Case sensitivity.
- Invalid grammar.
- Correct error locations.

The acceptance test must only be marked passed after execution through the actual interpreter.

---

21. Contributing

HTEN welcomes developers interested in programming-language design and implementation.

Potential contribution areas:

- Language design.
- Lexer development.
- Parser development.
- Type systems.
- Runtime architecture.
- Compiler design.
- Virtual machines.
- Standard libraries.
- IDE development.
- Testing.
- Documentation.

Suggested contribution workflow:

1. Open an issue.
2. Discuss the proposed change.
3. Create a development branch.
4. Implement the feature.
5. Add tests.
6. Update documentation.
7. Submit a pull request.

Major syntax changes require language-design review.

---

22. Final Vision

HTEN aims to evolve into a complete programming-language ecosystem.

The long-term vision includes:

- Independent source interpreter.
- Standalone runtime.
- Bytecode virtual machine.
- Native compilation.
- Cross-platform execution.
- Standard library ecosystem.
- Public package registry.
- Professional IDE.
- Developer SDK.
- Self-hosted interpreter.

The ultimate goal is to make HTEN capable of executing HTEN programs independently of its original TypeScript implementation.

---

H10 — Own Syntax. Own Runtime. Own Ecosystem.

Project status: Under development.

Contributions and technical feedback are welcome.

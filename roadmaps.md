# Roadmaps

[← Back to the Sefism Library](README.md)

87 roadmaps. Every roadmap has a public page on [sefism.com/roadmaps](https://www.sefism.com/roadmaps/) with its first stages open and the rest listed. [Join Sefism](https://www.sefism.com/auth/signup/) to follow one: each roadmap is 3 credits, and you start with 15.

Every roadmap puts the concepts in a clear order, so you always know what to learn next and why it comes before the next thing. They are built for **AI-assisted learning**: you learn with AI, but it does not do the work for you.

- **Your language, framework or stack.** Pick Python or Java, React or Vue, Flutter or Swift, and the stages, resources and code change to match.
- **Stages in order.** Each stage lists the concepts it covers, a milestone that tells you when you are done, and a practical note from Tauseef.
- **AI study prompts that test you.** Paste a stage's prompt into any AI assistant and it quizzes you, from easy to hard, and explains only what you got wrong.
- **Picked resources, not a pile.** Each stage has at most a few: one to learn from (always with a free option), one to practise on, one to keep open as a reference.
- **Checklists and projects.** Doing stages come with concrete checklists, and every roadmap ends in real projects from the FYP library.
- **Your pace, your budget.** Set your hours per week and the plan turns into weeks. Choose free-only and paid picks are hidden. Follow up to 88 roadmaps at once and tick off stages as you go.

A real stage prompt:

> I am learning Git and the command line. Give me 8 short scenarios one at a time, such as "you committed to main by mistake" or "you want to see which files changed", from easy to hard. Wait for me to type the commands I would run, then tell me what would actually happen and correct only what I got wrong.

- [Foundations](#foundations) (10)
- [Languages](#languages) (12)
- [Build products](#build-products) (11)
- [Frameworks](#frameworks) (11)
- [Specialise](#specialise) (17)
- [Career](#career) (12)
- [Earn independently](#earn-independently) (6)
- [Life skills](#life-skills) (8)

## Foundations

_Start here if you are new or your basics are patchy._

### [Programming foundations](https://www.sefism.com/roadmaps/programming/)

For someone starting from zero, or self-taught with gaps, who wants to write code a team can trust. By the end you write, test and ship small programs in Python, JavaScript, Java, C++ or C#, use Git and the terminal daily, and can reason about memory, data structures and the cost of your code.

**Choose your language:** Python · JavaScript · Java · C++ · C#  
**Inside:** 6 stages · about 305 hours · 6 AI study prompts · 9 projects

<details><summary>The path (Python shown) and what you can do at the end</summary>

1. **Your first language**: Variables, types and input, Strings and f-strings, Conditionals and loops, Functions, parameters and scope, Reading tracebacks and debugging
2. **Command line and Git**: Navigating files in the shell, status, add, diff and commit, What to commit and .gitignore, Branches and merging, Merge conflicts
3. **How computers run your code**: Binary, bits and bytes, Text encodings: ASCII, Unicode and UTF-8, Integers and overflow, Floating point numbers, How a CPU runs a program
4. **Data structures and Big-O**: Big-O time complexity, Arrays and dynamic arrays, Linked lists, Stacks and queues, Hash maps and sets
5. **Object-oriented design and clean code**: Classes, objects and encapsulation, Composition, inheritance and interfaces, Naming and small functions, Separation of concerns, DRY, KISS and YAGNI
6. **Build and ship your first projects**: Scoping a small project, Virtual environments and pip, Files, JSON and pathlib, Calling a public API with requests, Configuration and secrets

**By the end you can:**

- Write and debug a program of a few hundred lines in your language without a tutorial open
- Use the terminal, Git and GitHub for commits, branches, pull requests and recovering from mistakes
- Choose a fitting data structure for a problem and state the Big-O of your solution
- Refactor messy code into small, well-named units with unit tests around the core logic
- Ship two documented, tested projects on GitHub that you can walk someone through line by line

</details>

### [DSA and problem solving](https://www.sefism.com/roadmaps/dsa/)

For developers and students who can write code but freeze when a problem has no obvious library call. By the end you reason about cost before coding, pick the right data structure, recognise common problem shapes, and work an unfamiliar problem to a correct, efficient solution under time pressure, which also carries you through coding rounds.

**Choose your language:** Python · Java · C++ · JavaScript  
**Inside:** 8 stages · about 300 hours · 8 AI study prompts · 4 projects

<details><summary>The path (Python shown) and what you can do at the end</summary>

1. **Complexity and Big-O**: What Big-O means and the common growth rates, Counting operations in loops, Best, worst and average case, Space complexity and the call stack, Amortised cost
2. **Arrays, hashing, linked lists, stacks and queues**: Arrays, dynamic arrays and strings, Singly and doubly linked lists, Stacks, queues and deques, Hash maps and sets, Prefix sums and frequency counts
3. **Recursion, sorting and searching**: Base case and the call stack, Recursion vs iteration, Merge sort and quicksort, Counting sort and when O(n log n) is not the limit, Binary search and its boundary variants
4. **Trees and heaps**: Binary trees and the four traversals, Root-to-leaf paths and tree DFS, Level order traversal and tree BFS, Binary search trees and their invariant, Balanced trees in concept
5. **Graphs**: Adjacency lists, matrices and grids, BFS and DFS, Connected components and union-find, Cycle detection and topological sort, Shortest paths with Dijkstra
6. **Coding patterns**: Two pointers, Sliding window, Fast and slow pointers, Merge intervals, Monotonic stack
7. **Dynamic programming**: From recursion to memoisation, Tabulation and space optimisation, One-dimensional DP and Kadane's algorithm, Grid paths and counting problems, 0/1 and unbounded knapsack
8. **Timed practice and coding-round habits**: A 45-minute problem routine, Thinking aloud, Testing by hand and edge cases, Mixed problem lists, Contests for time pressure

**By the end you can:**

- State the time and space complexity of your own code and spot the quadratic loop before it ships
- Implement lists, stacks, queues, hash maps, heaps, trees and graphs from scratch and explain their costs
- Name the pattern behind an unseen problem (sliding window, two pointers, BFS, backtracking, dynamic programming and more) and apply it
- Solve a medium problem in about 35 minutes, with a brute force first, an optimised version after, and edge cases tested

</details>

### [University to job-ready](https://www.sefism.com/roadmaps/job-ready/)

For university students whose degree covers the syllabus but not the job: what to do alongside your courses, from first year to final year. By the end you have finished projects on GitHub, a steady problem-solving habit, real experience and applications going out every week.

**Choose your degree stage:** First or second year · Third year · Final year or graduated  
**Inside:** 8 stages · about 545 hours · 7 AI study prompts · 9 projects

<details><summary>The path (First or second year shown) and what you can do at the end</summary>

1. **Learn beyond the syllabus**: One language, learnt properly, A weekly coding habit, Files, collections and errors, Functions, classes and objects, Debugging without copying answers
2. **Git and GitHub as your portfolio**: Commits and the staging area, Commits with clear messages, Keeping secrets and junk out of Git, Remotes: push, fetch and pull, Branches and pull requests
3. **Problem solving, a little every week**: Big-O for time and space, How to practise: a mistakes log and re-solving, Arrays, strings and hash maps, Stacks, queues and linked lists, Recursion
4. **Real projects, one per semester**: Scoping a project you can finish, Databases and APIs in a real app, Tests for the parts that matter, Code review with a friend, Deployment and a live link
5. **Pick a direction and go one level deeper**: Choosing web, mobile, AI or cloud, One framework, learnt properly, How the web works end to end, Indexes, transactions and choosing a database, Scaling basics
6. **Your resume, LinkedIn and network**: A one-page resume built on projects, Bullets with results and numbers, Keywords and automated screening, Getting feedback and editing, A complete LinkedIn profile
7. **Get experience before final year**: What counts as real experience, Hackathons and campus developer groups, Open source contributions, Programmes like Google Summer of Code, Freelance work for real clients
8. **Start the application habit early**: A weekly application rhythm, Tracking applications and following up, Referrals from alumni and connections, Online assessments, Coding rounds

**By the end you can:**

- Build, test and deploy a project in one language from an empty folder, without a tutorial open
- Show a GitHub profile with a profile README and at least three finished, documented projects
- Solve easy and medium problems by pattern and explain the approach and its Big-O out loud
- Point to real experience: an internship, merged open source pull requests, freelance or campus work
- Run a weekly application rhythm with a one-page resume, a complete LinkedIn and referrals

</details>

### [CS core subjects](https://www.sefism.com/roadmaps/cs-core/)

For computer science and software engineering students who want to understand the core subjects they are examined on, and for self-taught developers filling the same gaps. By the end you can explain how a program runs on real hardware, design with objects, reason about processes, networks and databases, and prove it with small systems projects instead of memorised answers.

**Inside:** 8 stages · about 216 hours · 8 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **How a computer runs a program**: Binary, hexadecimal and integers, Text encodings and floating point, From logic gates to a CPU, The fetch, decode, execute cycle, The memory hierarchy and caches
2. **Object-oriented programming and design**: Classes, objects and responsibilities, Encapsulation, Inheritance and when not to use it, Polymorphism, Abstraction, interfaces and abstract classes
3. **Operating systems**: What an operating system does, Processes, Threads and concurrency versus parallelism, CPU scheduling, Memory management and virtual memory
4. **Computer networks**: Layers: the OSI and TCP/IP models, IP addresses, subnets, routing and NAT, TCP and UDP, Ports and sockets, DNS
5. **Databases: theory and internals**: The relational model, Keys and constraints, Entity relationship modelling, Normalisation, Transactions and ACID
6. **Software engineering**: Software development life cycles, Requirements, UML diagrams that matter, Version control concepts, Testing levels
7. **Theory worth knowing**: Complexity and Big O, Logic and proofs, Sets, functions and relations, Graphs and trees, Counting and probability
8. **Tie it together with projects**: Learning a subject by building it, Project: a Unix shell, Project: an HTTP server from sockets, Project: a tiny database, Tracing one request end to end

**By the end you can:**

- Explain what happens from source code to a running process: compilation, memory layout, the CPU cycle and the operating system calls in between
- Design a small program with classes, interfaces and composition, and justify each choice with a named principle
- Trace a web request through DNS, TCP, TLS and HTTP, and a database write through a transaction, an index and a commit
- Build a shell, a socket server or a tiny database that shows your understanding in working code

</details>

### [SQL and databases](https://www.sefism.com/roadmaps/sql-databases/)

For students and early-career engineers who want to use a relational database properly, on PostgreSQL, MySQL or SQL Server. By the end you can query and change data confidently, design a sound schema, read a query plan and use SQL safely from application code.

**Choose your database:** PostgreSQL · MySQL · SQL Server  
**Inside:** 9 stages · about 114 hours · 9 AI study prompts · 4 projects

<details><summary>The path (PostgreSQL shown) and what you can do at the end</summary>

1. **Relational thinking and your setup**: Tables, rows and columns, Primary keys and foreign keys, The families of SQL statements, Installing PostgreSQL locally, Installing MySQL locally
2. **Querying one table**: SELECT, FROM, aliases and DISTINCT, Filtering rows with WHERE, NULL and three-valued logic, Sorting with ORDER BY, Limiting rows: LIMIT, TOP and OFFSET FETCH
3. **Joins and set operations**: Inner joins, LEFT, RIGHT and FULL outer joins, Self joins and cross joins, Join grain and row multiplication, UNION and UNION ALL
4. **Aggregation, subqueries and window functions**: Aggregates and GROUP BY, Filtering groups with HAVING, Conditional aggregation, Subqueries and EXISTS, Common table expressions
5. **Schema design**: Modelling entities and relationships, One-to-many and many-to-many, Choosing keys and generated ids, Data types for your database, Normalisation to third normal form
6. **Changing data safely**: INSERT and getting the new id back, UPDATE and DELETE without accidents, Upserts: insert or update, Transactions, ACID and isolation levels
7. **Indexes and query plans**: How B-tree indexes work, and what they cost, Reading EXPLAIN and execution plans, Full scans versus index lookups, Composite indexes and column order, Writing index-friendly queries
8. **SQL in real applications**: SQL injection and parameterised queries, ORMs, query builders and N+1, Schema migrations, Connection pools, Users, roles and least privilege
9. **NoSQL and MongoDB**: Where NoSQL fits, Documents and collections, Queries and aggregation, mapped from SQL, Embedding versus referencing, Indexes and transactions in MongoDB

**By the end you can:**

- Write correct queries with joins, GROUP BY, subqueries, CTEs and window functions against a real sample database, and explain why each returns the rows it does
- Design a normalised schema with keys, constraints and sensible data types for your database, and know when a denormalised copy is worth it
- Change data inside transactions without lost updates, and explain isolation levels and locking in plain words
- Read an execution plan, add the right index and prove the speed-up with before-and-after numbers
- Call the database from code with parameterised queries, migrations and a connection pool, and restore a backup you took yourself

</details>

### [MongoDB](https://www.sefism.com/roadmaps/mongodb/)

For students and early-career engineers who want to use MongoDB properly from JavaScript, Python or Java, not just store JSON in it. By the end you can query and change documents confidently, model data around your queries, index and aggregate with evidence, and run MongoDB safely from application code.

**Choose your language:** JavaScript · Python · Java  
**Inside:** 8 stages · about 82 hours · 8 AI study prompts · 4 projects

<details><summary>The path (JavaScript shown) and what you can do at the end</summary>

1. **Documents and your setup**: Documents, fields and the document model, When MongoDB fits, and when it does not, BSON and data types, The _id field and ObjectId, An Atlas free cluster or a local server
2. **Reading and writing documents**: Inserting documents, find, findOne and equality filters, Comparison and logical query operators, Projection: choosing the fields you get back, Sorting, skip, limit and cursors
3. **Arrays and nested documents**: Dot notation for nested fields, Querying arrays, Several conditions on one element: $elemMatch, Array update operators, Updating matched elements: $, $[] and $[id]
4. **Data modelling and schema design**: Model for your queries, Embedding or referencing, Cardinality: one-to-few, many and squillions, Avoiding unbounded arrays, Extended reference and subset patterns
5. **Indexes and query plans**: How indexes work, and what they cost, Reading explain() output, Compound indexes and field order, The ESR guideline: equality, sort, range, Multikey indexes on arrays
6. **The aggregation pipeline**: Pipelines and $match, $group and accumulators, Flattening arrays with $unwind, Joining with $lookup, Reshaping with $set, $addFields and $project
7. **MongoDB from your code**: The Node.js driver and Mongoose, PyMongo with Pydantic models, The Java driver and Spring Data MongoDB, Connection strings and one client per process, The connection pool
8. **Transactions, replication and operations**: Replica sets and elections, Write concern, Read concern and read preference, Multi-document transactions, Sharding and shard keys

**By the end you can:**

- Write correct queries and updates with query operators, update operators, arrays and nested fields in mongosh, and explain why each matches the documents it does
- Model data around your application's queries, choose between embedding and referencing, and apply the common schema design patterns with a validation rule to protect them
- Read explain() output, design compound indexes with the ESR guideline and prove the speed-up with before-and-after numbers
- Build reports with the aggregation pipeline, including $group, $unwind, $lookup and $facet, and know its memory and size limits
- Use MongoDB from your code with one shared client, safe filters, range-based pagination, the right write concern and transactions where they are genuinely needed

</details>

### [Coding with AI tools](https://www.sefism.com/roadmaps/ai-coding/)

For students and developers who use Claude Code, Cursor or GitHub Copilot and want to get real work done without losing the skills that make them engineers. By the end you can set up your tool with good project context, prompt for small checkable changes, review and test everything it writes, run agents safely and ship a real project with an honest write-up.

**Choose your tool:** Claude Code · Cursor · GitHub Copilot  
**Inside:** 10 stages · about 81 hours · 10 AI study prompts · 5 projects

<details><summary>The path (Claude Code shown) and what you can do at the end</summary>

1. **What AI coding tools are good and bad at**: How a language model writes code, Hallucinations and the context window, Completions, chat and agents, Where AI helps and where it hurts, Automation bias and staying in charge
2. **Setup and project context**: Installing and starting Claude Code, Installing Cursor and opening a project, Setting up Copilot in VS Code and the CLI, Writing CLAUDE.md, Writing project rules in .cursor/rules
3. **Prompting for code: small tasks, clear specs**: Small, checkable tasks, Writing a task spec with a definition of done, Pointing at a pattern to follow, Plan before code, Prompt templates for everyday tasks
4. **Reading and reviewing AI code**: Reading every diff, A review checklist for AI code, Explaining it back in your own words, Catching invented and outdated APIs, Spotting unrequested changes
5. **Tests first, so AI output is checked**: Tests as the specification, Red, green, refactor with an AI tool, Writing the first test yourself, Recognising tests that cannot fail, Listing edge cases up front
6. **Debugging with AI**: Reproduce, then shrink the problem, Giving the tool full evidence, Hypotheses before fixes, Symptom patches versus root causes, Using the real debugger
7. **Agents: multi-file changes, permissions and safety**: How an agent works through a task, Permission modes and rules in Claude Code, Run Modes and approvals in Cursor, Permission levels and tool approval in Copilot, Checkpoints and Git as your safety net
8. **Security and licences**: What never goes into a prompt, Hallucinated packages and new dependencies, Insecure patterns AI repeats, Scanning code and secrets automatically, Licences, data settings and AI policies
9. **Keeping your skills**: Why skills fade with AI help, Regular practice with AI switched off, Attempt first, then compare, Using AI as a tutor, not an answer machine, Docs first and the fundamentals that last
10. **A real project shipped with an agent**: Scoping a project you can finish, A written spec and vertical slices, CI and one pull request per slice, Deploying and learning from real use, Disclosing AI use and writing it up

**By the end you can:**

- Explain what AI coding tools are good and bad at, and decide task by task whether to use one, which mode to use, or to write the code yourself
- Set up your tool in a real repository with a short, accurate instructions file, scoped rules and secrets kept out of its reach
- Turn a task into a small, specified prompt with a definition of done, and review every diff with a checklist before it is committed
- Use tests, debugging evidence, permission rules, checkpoints and Git so agent changes are verified, reversible and safe
- Keep your fundamentals sharp with regular AI-off practice, and ship a small real project with an agent plus a write-up of what you decided and what you caught

</details>

### [Software design and clean code](https://www.sefism.com/roadmaps/software-design/)

For students and early-career engineers who can make code work in Java, Python, TypeScript or C# and now want it to stay easy to read, test and change. By the end you can structure classes with OOP and SOLID, use the 23 classic design patterns with judgement, refactor safely, sketch a design in UML and take a small system from requirements to working code.

**Choose your language:** Java · Python · TypeScript · C#  
**Inside:** 10 stages · about 112 hours · 10 AI study prompts · 4 projects

<details><summary>The path (Java shown) and what you can do at the end</summary>

1. **Object-oriented programming properly**: Classes, objects and responsibilities, Encapsulation and invariants, Abstraction and interfaces, Inheritance, used sparingly, Polymorphism instead of type checks
2. **SOLID with before and after code**: Single responsibility, Open for extension, closed for modification, Liskov substitution, Interface segregation, Dependency inversion
3. **Clean code: naming, functions and errors**: Names that explain themselves, Small functions that do one thing, Arguments, flags and side effects, Comments that explain why, Guard clauses and flat code
4. **Creational patterns**: What a design pattern is, and is not, Singleton, and why to be careful, Factory Method, Abstract Factory, Builder
5. **Structural patterns**: Adapter, Bridge, Composite, Decorator, Facade
6. **Behavioural patterns**: Strategy, Observer and events, Command and Memento: actions and undo, State and state machines, Template Method
7. **UML and class diagrams you actually need**: Class diagrams, The five relationship arrows, Multiplicity and navigability, Sequence diagrams, State and use case diagrams
8. **Refactoring and code smells**: What refactoring is, and is not, Recognising code smells, From smell to named refactoring, Tests first: characterisation tests, Automated refactoring in your IDE
9. **Designing small systems end to end**: A repeatable method for low level design, Finding entities and responsibilities, Case study: parking lot, Case study: library management, Case study: rate limiter
10. **Code review: giving and taking it**: What to look for, in order, Approve when it improves the code, Writing comments people act on, Sending small, reviewable changes, Receiving review feedback

**By the end you can:**

- Model a problem with classes that protect their own rules, prefer composition over inheritance, and explain each choice in plain words
- Spot SOLID violations and code smells in your own and other people's code, and fix them with named refactorings in small steps behind tests
- Recognise when each of the 23 Gang of Four patterns fits, write it in your language, and say when a plain function is the better answer
- Take a small system such as a parking lot, a rate limiter or an expense splitter from requirements to a class diagram and working, tested code, which is also what a design coding round asks for
- Give code review comments people act on, and turn the comments you receive into a checklist that improves every change you send

</details>

### [Competitive programming](https://www.sefism.com/roadmaps/competitive-programming/)

For students who want to play competitive programming as a sport, on Codeforces, AtCoder and in ICPC, from a first contest to a regional with their university team. By the end you can write fast, correct C++ under a timer, recognise the standard techniques at your rating, learn from every contest by upsolving and play a five-hour team round with a plan.

**Choose your level:** Beginner · Intermediate · Advanced  
**Inside:** 10 stages · about 184 hours · 10 AI study prompts · 4 projects

<details><summary>The path (Beginner shown) and what you can do at the end</summary>

1. **C++ for contests**: Reading constraints and time limits, Compiler, editor and flags, Your template and fast input and output, Vectors, pairs and sorting, Sets, maps and priority queues
2. **Maths basics**: Modular arithmetic, GCD, LCM and Euclid's algorithm, Primes and the sieve, Factorisation and divisors, Fast exponentiation
3. **Greedy and sorting**: Greedy thinking, Proving a greedy with an exchange argument, Interval scheduling, Sort, then scan, Constructive problems
4. **Binary search**: Binary search on sorted data, lower_bound and upper_bound, Spotting a monotone check, Binary search on the answer, Loop invariants and off-by-one errors
5. **Prefix sums and two pointers**: Prefix sums, Difference arrays for range updates, Two pointers, Sliding windows, Counting subarrays with prefix sums and a map
6. **Graphs**: Reading and storing graphs, BFS and shortest paths without weights, DFS and connected components, Grids as graphs, Trees: parents, depths and subtree sizes
7. **Dynamic programming**: States and transitions, Memoisation and tabulation, One-dimensional DP, Grid DP, Knapsack
8. **Data structures**: Disjoint set union, Minimum spanning trees, Fenwick trees, Segment trees, Choosing the right range structure
9. **Contest strategy and upsolving**: Reading the problem set, Reading verdicts, Upsolving, Virtual contests and practice routines, Stress testing
10. **Team play and ICPC**: How the ICPC works, Eligibility and registration, Scoring and penalty time, The frozen scoreboard, Three people, one computer

**By the end you can:**

- Write contest C++ with the STL from a template you know by heart, and read the constraints to pick a complexity before writing any code
- Recognise and implement the core techniques for your rating band: maths basics, greedy with proofs, binary search, prefix sums, graphs, DP and range structures
- Take part in rated contests regularly and upsolve the problem just above your level after each one
- Find your own bugs with edge cases, sanitizers and stress tests instead of guessing
- Play an ICPC-style five-hour team contest with clear roles, problem triage, penalty awareness and a tested team notebook

</details>

### [Linux, terminal and Git](https://www.sefism.com/roadmaps/dev-tools/)

For students and early-career engineers who want to be at home in a Unix shell, whether they work on Windows with WSL, on a Mac or on Linux. By the end you can set up a machine from scratch, move around and fix things in the terminal, use Git and GitHub the way teams do, automate small jobs with scripts and look after a small server over SSH.

**Choose your computer:** Windows · macOS · Linux  
**Inside:** 8 stages · about 88 hours · 8 AI study prompts · 3 projects

<details><summary>The path (Windows shown) and what you can do at the end</summary>

1. **Set up your machine**: WSL 2 with Ubuntu, Windows Terminal as your home, Where your files should live, Terminal, iTerm2 and zsh, Xcode Command Line Tools
2. **Shell basics**: Paths and moving around, Creating, copying, moving and deleting, Wildcards and quoting, Pipes: joining small tools, Redirection and the three streams
3. **Text tools**: Viewing files: cat, less, head and tail, Searching text with grep, Finding files with find, Sort, uniq, cut and wc, Regular expressions basics
4. **Permissions, processes and packages**: Read, write and execute permissions, Users, groups, root and sudo, Processes and how to see them, Stopping processes: signals and kill, Foreground, background and jobs
5. **Git fundamentals**: How Git thinks: snapshots and history, Working tree, staging area and commits, Small commits with clear messages, .gitignore and what never goes in Git, Branches for every change
6. **GitHub and working with others**: Remotes: clone, fetch, pull and push, SSH keys for GitHub, GitHub flow, Writing a good pull request, Giving and receiving review
7. **Shell scripts and automation**: Anatomy of a script, Failing safely: exit codes and set -euo pipefail, Variables, arguments and input, Conditionals and loops, Functions and readable scripts
8. **SSH, servers and debugging**: Logging in with SSH, The SSH config file, Copying files: scp and rsync, Your first server, set up safely, tmux: sessions that survive disconnects

**By the end you can:**

- Set up a working development machine with a Unix shell, a package manager, Git and an editor, and explain every step you took
- Find, filter and transform files and text with the shell, pipes, grep, find and jq instead of clicking through folders
- Use Git and GitHub like a team member: small commits, branches, pull requests, conflict resolution and undoing mistakes safely
- Write a checked Bash script, schedule it with cron and run it on a small Linux server you reach over SSH with keys
- Debug a broken environment methodically: read the error, check PATH, permissions, processes, ports and logs

</details>

## Languages

_Go deep in one programming language._

### [JavaScript](https://www.sefism.com/roadmaps/javascript/)

For people who can already write basic programs and want to master JavaScript itself: the language under every framework, in the browser and on Node.js. By the end you can explain what your code does at the level of closures, prototypes, the event loop and modules, test and profile it, and ship a published package and a real project in plain JavaScript.

**Inside:** 10 stages · about 265 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Setup, runtimes and the core semantics**: Engines, runtimes and the yearly standard, Installing Node.js and a working toolchain, Values, types and coercion, precisely, Numbers, BigInt and money, Strings and Unicode
2. **Functions, closures, this and prototypes**: Functions as values and higher-order functions, Closures in depth, The rules for this, plus call, apply and bind, Objects and the prototype chain, Classes and what they really create
3. **Collections and the standard library**: Arrays: methods, mutation and copies, Map, Set, WeakMap and WeakRef, Iterators, generators and iterator helpers, JSON and structured data, Dates, Intl and Temporal
4. **Errors, modules and packages**: Errors in depth, Where to handle failure, ES modules properly, CommonJS and interop in Node.js, npm, versions and lockfiles
5. **The event loop and asynchronous JavaScript**: The event loop: stack, tasks and microtasks, Promises in depth, async/await patterns, Cancellation and timeouts with AbortController, Limiting concurrency
6. **JavaScript in the browser, beyond the basics**: The DOM and the cost of rendering, Events in depth, fetch done carefully, Storage: cookies, localStorage and IndexedDB, Web Workers and off-main-thread work
7. **JavaScript on the server with Node.js**: How Node.js is built, Core modules: fs, path, url and process, Streams and backpressure, A raw HTTP server, and why frameworks exist, Worker threads, child processes and cluster
8. **Testing, tooling and debugging**: The built-in Node.js test runner, Vitest for larger projects, Testing async code, time and randomness, Linting with ESLint, Formatting and editor setup
9. **Memory, performance and the engine**: The memory model and garbage collection, Finding and fixing memory leaks, What helps the engine, and what does not, Profiling CPU and measuring time, Loading cost: bundles, splitting and tree-shaking
10. **The ecosystem and a capstone**: Where JavaScript is used, and the jobs behind it, Node.js, Deno or Bun, Keeping up with the language, Reading other people's JavaScript, The capstone project

**By the end you can:**

- Predict what JavaScript code does: coercion, scope and the temporal dead zone, closures, `this`, prototypes and classes
- Use the modern standard library well: array methods that copy, Map and Set, iterators and generators, Intl, JSON and regular expressions
- Reason about the event loop, promises, async/await, cancellation with AbortController and concurrency limits, in the browser and in Node.js
- Structure code as ES modules, understand CommonJS interop, manage npm dependencies safely and publish a package with an `exports` map
- Use Node.js directly: core modules, streams with backpressure, a raw HTTP server, worker threads and the permission model
- Test with node:test or Vitest, lint with ESLint flat config, debug with breakpoints and profile CPU and memory instead of guessing
- Find and fix memory leaks and slow code paths with DevTools, heap snapshots and CPU profiles
- Choose where JavaScript fits a job (browser, server, desktop, mobile, edge) and move into TypeScript or a framework without confusing language problems with framework ones

</details>

### [TypeScript](https://www.sefism.com/roadmaps/typescript/)

For JavaScript developers who want to master TypeScript itself: the type system, narrowing, generics, type-level programming, tsconfig and typing real applications and libraries, on TypeScript 7. By the end you can type a production codebase or a published package precisely, migrate JavaScript safely and explain every type decision you made.

**Inside:** 9 stages · about 235 hours · 9 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Setup, the compiler and everyday types**: What TypeScript is, and what it is not, Installing TypeScript and running it, Reading compiler errors and using the editor, Everyday types: primitives, arrays, tuples and objects, Inference: when to annotate and when not to
2. **Unions and narrowing**: Union types and literal unions, Narrowing with ordinary checks, Discriminated unions, Exhaustiveness checks with never, Type predicates and assertion functions
3. **Typing functions, objects and classes**: Function types and overloads, Object types, index signatures and structural compatibility, readonly, as const and immutable data, Classes in TypeScript, Enums and their alternatives
4. **Generics**: Generic functions and inference, Constraints and keyof, Generic types, interfaces and defaults, const type parameters and literal inference, Variance and the known unsound corners
5. **Type operators, utility, mapped and conditional types**: keyof, typeof and indexed access types, The built-in utility types, Mapped types and key remapping, Conditional types and infer, Template literal types
6. **tsconfig, modules and builds**: The tsconfig options that matter, Strictness beyond strict, Modules: ESM output, extensions and verbatimModuleSyntax, Declaration files and @types, Project references and monorepos
7. **Typing real applications**: Runtime validation at the boundaries, Typed API clients, Typing errors and results, Branded types for ids and units, Typing the DOM, Node.js and environment variables
8. **Libraries, migration and large codebases**: Migrating JavaScript to TypeScript, Publishing a typed package, Testing types, Keeping the compiler and editor fast, Conventions for a TypeScript team
9. **The ecosystem and a capstone**: Where TypeScript is used, and what employers expect, How TypeScript runs in 2026, Keeping up with TypeScript, The capstone project, Explaining your type decisions

**By the end you can:**

- Explain how TypeScript works: structural typing, inference, erased types and what the compiler can and cannot prove
- Model data with unions, discriminated unions and literal types, and narrow them safely without `as` or `!`
- Write generic functions and types with sensible constraints, and read complex library signatures
- Use keyof, indexed access, mapped, conditional and template literal types, and know when to stop
- Configure tsconfig for Node.js, bundlers and libraries on TypeScript 7, including module settings and strictness flags
- Type real applications: runtime validation with Zod at the boundaries, typed API clients, branded ids and typescript-eslint
- Migrate a JavaScript codebase to strict TypeScript and publish a typed package that works for ESM and CommonJS users

</details>

### [Python](https://www.sefism.com/roadmaps/python/)

For people who can already write basic programs and want to master Python itself: its object model, idioms, typing, packaging, testing, concurrency and performance, on Python 3.14 and 3.15. By the end you write Python that experienced reviewers call idiomatic, ship it as a tested, typed, installable package, and know which part of the ecosystem to reach for in web, data, automation or AI work.

**Inside:** 10 stages · about 262 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Modern Python setup and toolchain**: Python versions and which one to use, Installing Python and projects with uv, Virtual environments and site-packages, Running code: scripts, modules and the REPL, Formatting and linting with Ruff
2. **Core semantics: names, objects and values**: Names, objects and identity, Mutability, aliasing and copies, Scope, closures, global and nonlocal, Numbers: int, float, Decimal and Fraction, Text, bytes and encodings
3. **Idiomatic Python and the standard collections**: Comprehensions and generator expressions, Dicts and sets used well, The collections module, Sorting, itertools and functools, Dataclasses and enums
4. **The data model: classes, dunder methods and protocols**: Classes, instances and attribute lookup, __repr__, __str__, __eq__ and __hash__, Operator overloading and NotImplemented, Container and iteration protocols, Properties and descriptors
5. **Iterators, generators, decorators and context managers**: The iteration protocol, Generators and lazy pipelines, First-class functions, lambdas and arguments, Decorators, Context managers
6. **Type hints and type checkers**: Why gradual typing, and what it does not do, Annotating functions, collections and optional values, Generics with the modern syntax, Protocol, TypedDict and structural types, Narrowing, overloads and casting
7. **Modules, packaging and testing**: Modules, packages and the import system, pyproject.toml and the src layout, Dependencies, version ranges and lock files, Building and publishing a package, pytest: tests, assertions and fixtures
8. **Concurrency: threads, processes, asyncio and the GIL**: I/O-bound versus CPU-bound work, The GIL and the free-threaded build, Threads, locks and concurrent.futures, Processes and ProcessPoolExecutor, asyncio: the event loop, coroutines and await
9. **Performance and profiling**: Measure first: timeit and benchmarks, CPU profilers: cProfile, Tachyon and py-spy, Memory: object sizes, tracemalloc and leaks, Algorithmic and data structure wins, Vectorising and pushing hot loops to native code
10. **The ecosystem and a capstone**: Python for the web: Django, FastAPI and Flask, Python for data: notebooks, pandas and Polars, Automation, scripting and CLIs, Python for AI: models, LLM APIs and agents, Reading real codebases and contributing

**By the end you can:**

- Set up a modern Python toolchain with uv, Ruff, a type checker, pytest and a debugger, and explain what each one does
- Explain names, objects, mutability and scope well enough to predict what tricky code prints before running it
- Write idiomatic Python with comprehensions, the collections module, dataclasses, generators, decorators and context managers
- Design classes that behave like built-in types through dunder methods, properties, protocols and the data model
- Add type hints that a checker such as mypy or pyright verifies, including generics, Protocol and narrowing
- Package a project with pyproject.toml and a lock file, test it with pytest and Hypothesis, and run it in CI
- Choose between threads, processes, asyncio and the free-threaded build for a given workload, and measure the result
- Profile slow code, fix the real bottleneck, and pick the right library for web, data, automation or AI work

</details>

### [Java](https://www.sefism.com/roadmaps/java/)

For people who can already write basic programs and want to master modern Java: the language up to Java 25, its standard library, the JVM, concurrency with virtual threads, builds, testing and profiling. By the end you can write idiomatic, tested, fast Java, explain what the JVM is doing underneath, and show a finished project that proves it.

**Inside:** 10 stages · about 260 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **The JDK, the toolchain and modern Java basics**: Which JDK and which Java version, javac, java, jar and jshell, Primitives, references and equality, Strings, text blocks and formatting, var, switch expressions and modern control flow
2. **Classes, interfaces, records, enums and sealed types**: Classes, constructors and encapsulation, Interfaces, default methods and polymorphism, Composition over inheritance, Records for data, Enums with behaviour
3. **Pattern matching, generics and Optional**: Pattern matching with instanceof, Switch with patterns and exhaustiveness, Record patterns and data-oriented programming, Generic classes and methods, Wildcards, PECS and type erasure
4. **Collections, streams and the standard library**: Choosing List, Set, Map and Deque, How HashMap works, and immutable collections, Sequenced collections, sorting and comparators, Lambdas, functional interfaces and method references, Streams: map, filter, reduce and laziness
5. **Exceptions, files, logging and modules**: Checked and unchecked exceptions, try-with-resources, wrapping and custom exceptions, Files and paths with java.nio, Logging that helps at 2 am, Jars, the classpath and the module system
6. **Maven, Gradle and testing with JUnit**: Maven: the POM, lifecycle and dependencies, Gradle: build scripts, tasks and the wrapper, Dependency conflicts and supply chain hygiene, Unit tests with JUnit, Test doubles with Mockito
7. **The JVM: memory, class loading, the JIT and garbage collection**: Bytecode and class loading, Heap, stacks and metaspace, The JIT, warmup and startup, How garbage collection works, G1, ZGC, Parallel and choosing a collector
8. **Concurrency, virtual threads and the Java memory model**: Threads, races and the Java memory model, synchronized, locks and atomics, Executors and concurrent collections, CompletableFuture and asynchronous pipelines, Virtual threads
9. **Debugging, profiling and performance**: Using the debugger properly, jcmd, thread dumps and JDK diagnostics, JDK Flight Recorder and Mission Control, async-profiler and flame graphs, Honest microbenchmarks with JMH
10. **The Java ecosystem, upgrades and a capstone**: Where Java is used, and what to learn next, Libraries every Java developer meets, Upgrading across LTS versions, Packaging: executable jars, jlink and containers, Reading large codebases and contributing

**By the end you can:**

- Set up a JDK 25 toolchain with Maven or Gradle and an IDE, and know which Java version a project should target and why
- Model data the modern way with records, sealed interfaces, enums and pattern matching, and write generic code that reads cleanly
- Choose the right collection, transform data with streams and collectors, and handle errors, files and dates correctly
- Explain the JVM memory model, class loading, the JIT and garbage collection, and pick and tune a collector from evidence
- Write correct concurrent code with executors, CompletableFuture, virtual threads and scoped values, and find races before users do
- Test with JUnit and Mockito, and profile with JFR, Mission Control and async-profiler instead of guessing
- Ship one capstone project with a clean build, tests, a container image and a README that explains every trade-off

</details>

### [C#](https://www.sefism.com/roadmaps/csharp/)

For people who can already program and want to master C# itself: the type system, modern idioms, LINQ, async, memory and the .NET runtime, testing and tooling. By the end you can write idiomatic, fast and well-tested C# 15 on .NET 11 or .NET 10, and you know where to take it next, from ASP.NET Core APIs to desktop apps and Unity games.

**Inside:** 9 stages · about 240 hours · 9 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Setup, the toolchain and how C# runs**: C#, .NET and which version to use, The SDK and the dotnet CLI, Projects, solutions and the .csproj file, From source to IL, JIT and AOT, Editors: Visual Studio, VS Code and Rider
2. **Types and core semantics**: Value types and reference types, Classes, properties and object initialisation, Structs, boxing and when a struct is right, Records and value equality, Equality, hashing and comparison
3. **Modern C# idioms: patterns, unions and functions**: Pattern matching and switch expressions, Union types and closed hierarchies (C# 15), Primary constructors and collection expressions, Extension methods and extension members, Delegates, lambdas and closures
4. **Generics, collections and LINQ**: Generics and constraints, Variance and generic math, Choosing the right collection, LINQ for querying data, Deferred execution, iterators and yield
5. **Errors, interfaces and organising code**: Exceptions done properly, IDisposable, using and resource cleanup, Expected failures: Try methods and result types, Interfaces, abstraction and dependency injection, Namespaces, assemblies and access
6. **Async and concurrency**: Tasks and async/await, How await works: state machines and context, Cancellation and timeouts, Running work concurrently: WhenAll and throttling, Async streams and Channels
7. **Memory, the runtime and performance**: The garbage collector, Where allocations hide, Span<T>, Memory<T> and slicing without copying, Pooling, stackalloc and reusing buffers, Structs, ref and readonly for performance
8. **Testing and tooling**: Unit tests with xUnit, Test doubles, time and async tests, What to test, coverage and test design, Analyzers, .editorconfig and dotnet format, Source generators and Roslyn
9. **Where C# is used, and a capstone**: Web APIs and cloud services, Desktop apps: WPF, WinForms, WinUI, Avalonia and MAUI, Unity and C# for games, CLI tools, automation and libraries, Choosing a direction and reading real code

**By the end you can:**

- Set up the .NET SDK, drive builds, tests and packages from the dotnet CLI and explain how C# becomes IL and then machine code
- Choose correctly between classes, structs, records and union types, and use nullable reference types, pattern matching and immutability as everyday tools
- Write generic code and LINQ queries that are clear and correct, and know when deferred execution or IQueryable changes the result
- Write async code that does not block, cancels cleanly and limits its own concurrency, and use Channels and locks when threads really share state
- Explain the garbage collector, measure allocations with BenchmarkDotNet and dotnet-counters, and cut them with Span<T>, pooling and structs
- Test C# with xUnit, keep code clean with analyzers, .editorconfig and warnings as errors, and package a library for NuGet
- Pick a direction for your C# (web, desktop, cloud services or Unity games) and show it with one finished capstone

</details>

### [C++](https://www.sefism.com/roadmaps/cpp/)

For people who can already program and want to master modern C++: value semantics, RAII and ownership, the standard library, templates and concepts, undefined behaviour and the tools that catch it, CMake and packages, concurrency and performance. By the end you can write safe, fast C++20 and C++23 that builds anywhere, and you know how it is used in games, embedded systems, finance and systems software.

**Inside:** 9 stages · about 270 hours · 9 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Toolchain: compilers, builds and the C++ standards**: Which C++: the standards from C++11 to C++26, Compilers and the flags that matter, The compile and link model, CMake basics, Editors, clangd and Compiler Explorer
2. **Types, values and core semantics**: Fundamental types and integer traps, Initialisation, auto and type deduction, const, constexpr and consteval, References and pointers, Value semantics and copies
3. **Objects, lifetimes and RAII**: Classes and invariants, Constructors, destructors and RAII, The rule of zero, three and five, Move semantics and rvalue references, Smart pointers: unique_ptr, shared_ptr and weak_ptr
4. **The standard library: containers, algorithms and ranges**: std::vector and contiguous memory, Maps, sets and hashing, Iterators and invalidation, Standard algorithms, Ranges and views (C++20 and C++23)
5. **Templates, concepts and compile-time code**: Function and class templates, Template argument deduction and CTAD, Concepts and requires clauses, Variadic templates and fold expressions, constexpr programming and type traits
6. **Errors, undefined behaviour and sanitizers**: Exceptions and exception safety, Error codes, expected and choosing a strategy, Undefined behaviour: what it is and the usual suspects, Sanitizers: ASan, UBSan and TSan, Hardened libraries, clang-tidy and static analysis
7. **Builds, packages and testing**: Modern CMake: targets, visibility and presets, Project layout and libraries, Dependencies with vcpkg and Conan, Unit testing with GoogleTest and Catch2, clang-format and code style
8. **Concurrency and performance**: Threads and std::jthread, Mutexes, locks and condition variables, Atomics and the memory model, Tasks, futures, thread pools and what is coming, Measure first: benchmarks and profilers
9. **Where C++ is used, and a capstone**: Games and engines, Embedded and firmware, Finance and low-latency systems, Systems, infrastructure and interop, Choosing a direction and reading real job ads

**By the end you can:**

- Set up GCC, Clang or MSVC with warnings, sanitizers and CMake, and explain the compile and link model behind every build error
- Write classes that manage resources with RAII and the rule of zero, and use move semantics and smart pointers to make ownership explicit
- Choose the right standard container and algorithm, use ranges and views, and know which operations invalidate iterators and references
- Write generic code with templates and concepts that gives readable errors, and move work to compile time with constexpr
- Recognise the common kinds of undefined behaviour and catch them with AddressSanitizer, UBSan, clang-tidy and a debugger
- Build multi-target projects with CMake presets, vcpkg or Conan, GoogleTest and CI on more than one compiler
- Write correct concurrent code with jthread, mutexes and atomics, and make code faster by measuring, profiling and fixing memory access patterns

</details>

### [Go](https://www.sefism.com/roadmaps/go/)

For developers who can already program and want to master Go itself: its toolchain, type system, slices and maps, interfaces, errors, generics, goroutines and channels, testing and the net/http services Go is famous for. By the end you can write idiomatic, tested, profiled Go and explain why it behaves the way it does, from slice aliasing to goroutine leaks.

**Inside:** 10 stages · about 280 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **The Go toolchain and modules**: Which Go to install, and how releases work, The go command: build, run, test, vet, fmt, Modules, go.mod and go.sum, Packages, imports and visibility, Project layout that Go teams expect
2. **Types, values and core semantics**: Basic types and zero values, Constants, iota and named types, Functions, multiple returns and closures, Pointers and value semantics, Control flow: for, range, switch
3. **Slices, maps and the standard collections**: Arrays versus slices, append, capacity and growth, Aliasing traps and copying safely, Maps: behaviour and internals, The slices, maps and cmp packages
4. **Structs, interfaces and generics**: Structs, methods and receivers, Embedding and composition, Interfaces: small and implicit, The nil interface trap, Type assertions and type switches
5. **Errors as values**: Errors are values, Wrapping with %w, errors.Is and errors.As, Sentinel errors and custom error types, panic, recover and when to crash, Errors and structured logging with slog
6. **Goroutines, channels, select, context and sync**: Goroutines and the scheduler, Channels: unbuffered, buffered and closed, select, timeouts and tickers, context: cancellation and deadlines, The sync package and atomics
7. **Testing, benchmarks and fuzzing**: The testing package and table-driven tests, Helpers, cleanup, parallel tests and fakes, Testing HTTP with httptest, Benchmarks with b.Loop, Fuzzing
8. **Building net/http services**: Handlers and the http.Handler interface, Routing with ServeMux patterns, Middleware, JSON in and out, Databases with database/sql, pgx and sqlc
9. **Tooling, profiling and performance**: vet, staticcheck and golangci-lint, Debugging with Delve, Profiling with pprof, Escape analysis and allocations, The garbage collector, GOGC and GOMEMLIMIT
10. **The Go ecosystem and a capstone**: Where Go is used, and the jobs behind it, Reading large Go codebases, gRPC services and command-line tools, Contributing to Go projects, Your capstone project

**By the end you can:**

- Set up Go 1.27 with modules, drive everything from the go command and lay out packages the way Go teams expect
- Explain slice headers, append and capacity, map behaviour and zero values, and avoid the aliasing and nil map traps
- Design with small interfaces, composition and generics where they help, and handle errors with wrapping, errors.Is and errors.As
- Write concurrent code with goroutines, channels, select, context and the sync package, and prove it is race-free
- Test with table-driven tests, httptest, benchmarks, fuzzing and testing/synctest
- Build a production net/http service with routing patterns, middleware, timeouts, structured logs and graceful shutdown
- Profile with pprof and the execution tracer, read escape analysis and tune the garbage collector with evidence

</details>

### [Swift](https://www.sefism.com/roadmaps/swift/)

For developers who can already program and want to master Swift itself: value types, optionals, protocols and generics, memory with ARC and Swift 6 concurrency with actors and Sendable, not just enough to copy SwiftUI code. By the end you can write idiomatic, data-race-safe Swift, package and test it with SwiftPM and Swift Testing, build a small SwiftUI app and use the same language on a server or the command line.

**Inside:** 9 stages · about 255 hours · 9 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Setup, toolchain and Swift basics**: What Swift is, and which version to use, Installing Swift: Xcode, swiftly and other platforms, The swift command and your first package, Xcode, VS Code and playgrounds, let, var, type inference and basic types
2. **Value types, optionals and enums**: Value types and reference types, Copy-on-write and why copies are cheap, Optionals instead of null, Unwrapping well: if let, guard let, ?? and chaining, Enums with associated values
3. **Functions, closures and collections**: Functions, argument labels and inout, Closures and trailing closure syntax, map, filter, reduce, compactMap and friends, Array, Dictionary and Set, Sequence, Collection and lazy
4. **Protocols, extensions and generics**: Protocols and conformance, Extensions and default implementations, Generic functions and types with constraints, Associated types and protocols with Self requirements, some versus any: opaque and existential types
5. **Error handling and memory with ARC**: throws, try and do/catch, Typed throws and Result, Automatic Reference Counting, Retain cycles, weak and unowned, Closures that capture self
6. **Swift concurrency: async/await, actors and Sendable**: async/await, Tasks, async let and task groups, Cancellation, Actors and actor reentrancy, MainActor, isolation and approachable concurrency
7. **Packages, testing and tooling**: Package.swift: targets, products and dependencies, Modules and access control, Swift Testing: @Test, #expect and #require, XCTest and test doubles with protocols, swift-format and SwiftLint
8. **SwiftUI basics**: Views as values and the body property, @State and @Binding, @Observable models, Lists and NavigationStack, Async work with .task
9. **Swift beyond iOS and the capstone**: Server-side Swift with Vapor and Hummingbird, Sharing code between an app and its server, Command-line tools with Swift Argument Parser, Linux builds, the static SDK and containers, Swift on Android, WebAssembly and embedded devices

**By the end you can:**

- Explain and choose between value and reference types, and model data with structs, enums with associated values and protocols
- Handle absence and failure safely with optionals, throws, typed throws and Result, without force unwraps
- Write generic code with protocols, associated types, some and any, and know what each costs
- Reason about ARC, find and fix retain cycles in closures and delegates, and profile memory in Instruments
- Write concurrent code that compiles cleanly in the Swift 6 language mode: async/await, task groups, actors, MainActor and Sendable
- Package, test and lint Swift code with SwiftPM, Swift Testing, XCTest, swift-format and SwiftLint
- Build a small SwiftUI app on an @Observable model, and run Swift on a server or as a command-line tool

</details>

### [Kotlin](https://www.sefism.com/roadmaps/kotlin/)

For developers who can already program and want to master Kotlin itself: null safety, data and sealed classes, functional collections, extensions, generics and coroutines with Flow, not just enough to follow an Android tutorial. By the end you can write idiomatic, well-tested Kotlin, build it with Gradle Kotlin DSL, write a small Jetpack Compose screen, run Kotlin on a server with Ktor or Spring and explain where Kotlin Multiplatform fits.

**Inside:** 9 stages · about 260 hours · 9 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Setup, toolchain and Kotlin basics**: What Kotlin is, and which version to use, JDK, IntelliJ IDEA and Android Studio, Your first Gradle project, val, var, type inference and basic types, Functions, default and named arguments
2. **Null safety and the type system**: Nullable and non-null types, Safe calls, the Elvis operator and !!, Smart casts and is checks, Platform types and calling Java, lateinit, lazy and initialisation
3. **Classes, data classes and sealed hierarchies**: Classes, constructors and properties, Data classes, Sealed classes and interfaces with exhaustive when, Enum classes, Objects, companion objects and top-level declarations
4. **Collections, lambdas and extensions**: Read-only and mutable collections, Lambdas and higher-order functions, map, filter, groupBy, associate and fold, Sequences and lazy evaluation, Scope functions: let, run, with, apply and also
5. **Generics, delegation, DSLs and error handling**: Generic functions, classes and constraints, Variance: out, in and star projections, Inline functions and reified type parameters, Class delegation and delegated properties, Lambdas with receivers and type-safe DSLs
6. **Coroutines and Flow**: Suspending functions, launch, async and runBlocking, Structured concurrency and scopes, Dispatchers and withContext, Cancellation and exception handling
7. **Gradle, testing and tooling**: Gradle Kotlin DSL: plugins, dependencies and tasks, Version catalogs and multi-module builds, Unit tests with kotlin.test, JUnit and Kotest, Test doubles: fakes and MockK, Testing coroutines and flows with runTest
8. **Jetpack Compose basics**: Composable functions and recomposition, State, remember and state hoisting, ViewModel, StateFlow and collectAsStateWithLifecycle, LazyColumn, keys and lists, Side effects: LaunchedEffect and friends
9. **Kotlin on the server, Multiplatform and the capstone**: HTTP services with Ktor, JSON with kotlinx.serialization, Spring Boot with Kotlin, and Java interop, Kotlin Multiplatform at a high level, Compose Multiplatform and other targets

**By the end you can:**

- Write idiomatic Kotlin on the current 2.x compiler: val by default, expressions, string templates and when with guard conditions
- Use the type system to rule out bugs: nullable types, smart casts, data, sealed and value classes, and exhaustive when
- Work fluently with collections, lambdas, sequences, scope functions and extension functions
- Read and write generic code with variance, reified type parameters, delegation and small type-safe DSLs
- Write structured concurrent code with coroutines, handle cancellation and errors correctly, and model streams with Flow and StateFlow
- Build, test and lint multi-module projects with Gradle Kotlin DSL, version catalogs, kotlin.test, Kotest or JUnit, MockK, runTest and detekt
- Build a small Jetpack Compose screen on a ViewModel, a Ktor or Spring Boot service, and explain where Kotlin Multiplatform fits

</details>

### [Dart](https://www.sefism.com/roadmaps/dart/)

For developers who already write code in some language and want to master Dart itself: its sound type system, classes and patterns, async model, isolates and tooling, for Flutter apps and beyond. By the end you can write idiomatic, tested Dart, publish a package, and ship a command-line tool and a small server that share code with a Flutter app.

**Inside:** 10 stages · about 214 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **The Dart SDK and toolchain**: What Dart is and where it runs, Installing the SDK and language versions, The dart command, Project layout: bin, lib, lib/src and test, pubspec.yaml and pub
2. **Types, sound null safety and functions**: Type inference, var, final and const, Sound null safety, Flow analysis and type promotion, late variables, and when not to use them, Numbers, strings and the web difference
3. **Classes, mixins and extension types**: Constructors: named, const, factory and initialiser lists, Primary constructors and private named parameters, Equality, hashCode and immutability, Inheritance, abstract classes and implicit interfaces, Class modifiers: sealed, final, base and interface
4. **Records, patterns and sealed types**: Records, Destructuring with patterns, Switch expressions and exhaustiveness, if-case, guards and validating JSON, Modelling states and results with sealed classes
5. **Collections and the core libraries**: List, Set and Map, and choosing between them, Collection if, for and spread, Iterable methods and laziness, Sorting, comparators and unmodifiable collections, Strings, RegExp, DateTime and Duration
6. **Errors, generics and packages**: Exceptions, Errors and try/on/catch, An error strategy: exceptions or Result types, Generic classes, methods and bounds, Covariance and runtime cast errors, Libraries, imports and privacy
7. **Async Dart: the event loop, Futures and Streams**: The event loop and microtasks, Futures and async/await, Parallel futures, timeouts and cancellation, Streams: single-subscription and broadcast, async* generators and StreamController
8. **Isolates, memory and the runtime**: The isolate model, Isolate.run for one-off work, Long-lived isolates with ports, Memory and garbage collection, Compile targets and the web exception
9. **Testing, debugging and performance**: Unit tests with package:test, Fakes, mocks and dependency injection, Coverage and tests in CI, Debugging with breakpoints and the VM service, Profiling with DevTools
10. **Dart beyond Flutter, and a capstone**: Command-line tools, HTTP servers with shelf, Code generation with build_runner, Sharing code with pub workspaces, Deploying a Dart server in a container

**By the end you can:**

- Set up the Dart SDK and drive projects with dart create, dart run, dart analyze, dart format, dart test and dart compile
- Use sound null safety, type promotion and generics so the analyzer catches bugs before your users do
- Model data with classes, class modifiers, mixins, extension types, records, sealed hierarchies and exhaustive switch expressions
- Write correct async code with Future, Stream, async* generators and cancellation, and move heavy work to isolates
- Test Dart code with package:test, fake time and mocks, and find slow code with DevTools and benchmarks
- Structure, version and publish a package on pub.dev with a clean public API and a good pub score
- Ship a Dart command-line tool and a shelf server that share models with a Flutter app in one pub workspace

</details>

### [Rust](https://www.sefism.com/roadmaps/rust/)

For developers who can already program and want to master Rust: cargo, ownership, borrowing and lifetimes, enums and pattern matching, traits and generics, error handling, iterators, smart pointers, concurrency and async with Tokio, testing and the crates ecosystem. By the end you can write safe, idiomatic, tested Rust, read the borrow checker instead of fighting it, and explain where unsafe code fits.

**Inside:** 10 stages · about 300 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Setup, cargo and the toolchain**: rustup, release channels and editions, cargo new, check, build, run and test, Cargo.toml, crates.io and Cargo.lock, rustfmt, clippy and rust-analyzer, Reading compiler errors
2. **Language basics the Rust way**: Variables, mutability and shadowing, Scalar types and integer overflow, Expressions, blocks and control flow, Functions and methods, String and &str
3. **Ownership, borrowing and lifetimes**: Ownership and moves, Copy, Clone and when cloning is fine, Borrowing and the rules of references, Working with &mut: splitting and scoping borrows, Slices as borrows
4. **Structs, enums and pattern matching**: Structs and impl blocks, Enums that carry data, Option instead of null, match and exhaustive patterns, if let, let else and let chains
5. **Traits and generics**: Traits: shared behaviour, Generics and trait bounds, The standard traits to know, Static versus dynamic dispatch: impl Trait and dyn Trait, Associated types and generic traits
6. **Error handling and collections**: Result and the ? operator, panic! versus Result, Error types: thiserror for libraries, anyhow for applications, Vec and slices in practice, HashMap, HashSet and the entry API
7. **Iterators, closures and smart pointers**: Closures and the Fn traits, Iterators and adapters, Writing your own iterator, Box and heap allocation, Rc, RefCell and interior mutability
8. **Concurrency and async with Tokio**: Threads and scoped threads, Send and Sync, Mutex, RwLock, atomics and channels, async/await and futures, Tokio runtime, tasks and JoinSet
9. **Testing, tooling and unsafe**: Unit tests and test organisation, Integration tests and doc tests, Property-based testing and fuzzing, Benchmarks and profiling, Clippy, rustfmt, cargo-deny and CI
10. **The crates ecosystem and a capstone**: The crates almost every project uses, Where Rust is used, and the jobs behind it, Workspaces, features and build profiles, Publishing a crate and semantic versioning, Your capstone project

**By the end you can:**

- Set up Rust with rustup and cargo on the 2024 edition, and use rustfmt, clippy and rust-analyzer every day
- Explain ownership, moves, borrowing and lifetimes well enough to fix borrow checker errors on purpose, not by trial and error
- Model problems with structs, enums, pattern matching and traits so invalid states cannot be represented
- Handle errors with Result, the ? operator, thiserror for libraries and anyhow for applications, without unwrap in production paths
- Use iterators, closures, Box, Rc, RefCell and Arc correctly, and know what each costs
- Write concurrent and async code with threads, channels, Send and Sync, and Tokio, without blocking the runtime
- Test with unit, integration, doc and property tests, fuzz parsers, and explain what unsafe means and when it is justified

</details>

### [PHP](https://www.sefism.com/roadmaps/php/)

For people who can already write basic programs and want to master modern PHP 8, the language behind most of the web, WordPress and Laravel. By the end you can write strictly typed, tested and statically analysed PHP, package it with Composer, keep it safe from SQL injection, XSS and CSRF, and run it fast in production.

**Inside:** 10 stages · about 265 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Modern PHP setup and the toolchain**: Which PHP to learn in late 2026, Installing PHP and its extensions, The CLI, the built-in server and the interactive shell, Error reporting, php.ini and development settings, An editor that understands PHP
2. **Types, strict_types and core semantics**: Values, types and type juggling, declare(strict_types=1), Union, nullable, intersection and special types, Comparisons, match and the null operators, Strings, interpolation and multibyte text
3. **Functions, closures and object-oriented PHP**: Functions, defaults, variadics and named arguments, Closures, arrow functions, callables and the pipe operator, Classes, constructor promotion and visibility, Interfaces, abstract classes, traits and late static binding, Enums
4. **Arrays, the standard library and error handling**: Array functions and when to use a loop, Iterators and generators, SPL data structures and the right tool, Dates, time zones and JSON, Exceptions, errors and the Throwable hierarchy
5. **Namespaces, Composer and the PSR standards**: Namespaces and use statements, Composer, Packagist and PSR-4 autoloading, composer.lock, version constraints and security, Coding style: PER Coding Style and fixers, The PSR interfaces: logging, HTTP, containers and middleware
6. **PHP on the web: requests, PDO and sessions**: How PHP serves a request, A front controller, routing and responses, PDO: connecting to a database, Prepared statements and SQL injection, Transactions and data integrity
7. **Security for PHP web apps**: XSS and escaping output, CSRF tokens, Password hashing and login, Access control and insecure direct object references, PHP-specific traps: include, unserialize and eval
8. **Testing, static analysis and debugging**: Unit tests with PHPUnit, Pest, the alternative test syntax, Test doubles and testable design, Testing database code, Static analysis with PHPStan
9. **Performance and the PHP runtime**: OPcache and preloading, PHP-FPM workers and memory, Profiling before optimising, Caching with APCu and Redis, Long-running runtimes, Fibers and concurrency
10. **The PHP ecosystem, legacy code and a capstone**: Where PHP is used, and what to learn next, Working in legacy PHP, Upgrading PHP versions safely, Deploying PHP apps, Your capstone project

**By the end you can:**

- Write modern PHP 8.4 and 8.5 with strict_types, union and nullable types, enums, readonly classes, match and property hooks, and read older PHP without copying its habits
- Use the standard library well: arrays and their functions, generators, dates, JSON, and a clear split between exceptions and errors
- Structure code with namespaces, Composer, PSR-4 autoloading and the PSR interfaces, and publish a small package to Packagist
- Serve web requests with plain PHP: a front controller, PDO with prepared statements and transactions, sessions and file uploads
- Defend against XSS, CSRF, session fixation, SQL injection and unsafe uploads, and store passwords with password_hash
- Test with PHPUnit or Pest, run PHPStan at a high level in CI, and debug with Xdebug instead of var_dump
- Tune OPcache and PHP-FPM, profile slow code, and know when Laravel, Symfony or WordPress is the right next step

</details>

## Build products

_Ship real apps for the web and phones._

### [Frontend development](https://www.sefism.com/roadmaps/frontend/)

For beginners and career switchers who want to build the parts of the web people use, and for backend developers filling in the browser side. By the end you can ship a typed, tested, accessible and fast app in React, Vue or Angular, deployed with real users on it.

**Choose your framework:** React · Vue · Angular  
**Inside:** 7 stages · about 395 hours · 7 AI study prompts · 6 projects

<details><summary>The path (React shown) and what you can do at the end</summary>

1. **How the web works, HTML and CSS**: From URL to page: DNS, TCP, TLS and HTTP, HTTP methods, status codes and headers, Semantic HTML, headings and landmarks, Accessible forms, The box model, the cascade and specificity
2. **JavaScript and the browser**: Values, types and equality, Functions and scope, Arrays, objects, destructuring and array methods, Closures, How this works
3. **Git, npm and build tooling**: Commits and branches, Merging, rebasing and conflicts, Pull requests and code review, npm, package.json and scripts, Semantic versioning and lockfiles
4. **React and Next.js**: Components, JSX and props, State with useState, Derived values instead of extra state, Lists, keys and conditional rendering, Forms, controlled inputs and actions
5. **TypeScript and testing**: Types, interfaces and unions, Narrowing and discriminated unions, Generics, Strict mode, unknown and validating API data, Typing props, events and API responses
6. **Performance, accessibility and security**: Core Web Vitals and how to measure them, Images, Fonts and compression, Code splitting and lazy loading, Prefetching and resource hints
7. **Ship a real product**: Scoping to three core flows, Choosing how the app renders, Loading, empty and error states, Environment variables and secrets, CI on every pull request

**By the end you can:**

- Build responsive, accessible pages with semantic HTML and modern CSS layout, and use them with only a keyboard
- Write plain JavaScript that handles the DOM, events, fetch and async code without guesswork
- Build a typed, component based app in your framework with routing, forms and data from an API
- Cover key user flows with Vitest and Playwright tests that run on every pull request
- Deploy an app with good Core Web Vitals on a throttled phone, and fix what real users report

</details>

### [Backend development](https://www.sefism.com/roadmaps/backend/)

For people who can already write a little code and want to build the server side of real products in Node.js, Python, Java, C#, Go, PHP or Rust. By the end you can design a schema and an API, secure it, make it fast, test and ship it in containers, and explain the architecture choices behind it.

**Choose your stack:** Node.js · Python · Java · C# · Go · PHP · Rust  
**Inside:** 7 stages · about 435 hours · 7 AI study prompts · 9 projects

<details><summary>The path (Node.js shown) and what you can do at the end</summary>

1. **Your language and how HTTP works**: The terminal and Git, JavaScript essentials, TypeScript types and strict mode, Modules and npm packages, Promises and async/await
2. **Relational databases and SQL**: Queries and joins, Grouping and aggregates, Data modelling and normalisation, Keys, constraints and relationships, Indexes
3. **Designing and building APIs**: Resources, routes and status codes, Validating every request, One error shape for every failure, Pagination, filtering and sorting, Idempotency keys and safe retries
4. **Authentication and API security**: Authentication versus authorisation, Password hashing, Sessions and cookies, JWT access and refresh tokens, OAuth 2.0 and OpenID Connect
5. **Caching, queues and performance**: Measuring latency with percentiles, Connection pooling, Cache-aside with Redis, TTLs and cache invalidation, Cache stampedes
6. **Testing, CI/CD and deployment**: Unit, integration and end-to-end tests, Unit tests and test doubles, Testing endpoints over HTTP, Containers, images and Dockerfiles, Docker Compose for local services
7. **Architecture and reliability**: Monolith first, then service boundaries, Logs, metrics and distributed traces, Timeouts, retries and backoff, Circuit breakers, API gateway and backend for frontend

**By the end you can:**

- Design a normalised PostgreSQL schema, write its queries by hand and prove with EXPLAIN that your indexes are used
- Build a documented REST API with pagination, idempotent writes, versioning and one predictable error shape
- Secure it with hashed passwords, short-lived access tokens and role checks, and review it against the OWASP API Security Top 10
- Add Redis caching and a queue-backed worker, then ship the service in Docker through a GitHub Actions pipeline with real tests
- Explain when an API gateway, circuit breaker, saga or CQRS earns its place, and trace one request across two services

</details>

### [Full stack development](https://www.sefism.com/roadmaps/fullstack/)

For developers who want to build and run a complete web product on their own, from the React interface to the database and the server it runs on, in Next.js, MERN, Django with React or Spring Boot with React. By the end you can model data, build a secure API and UI, deploy to Linux or AWS and ship every change through CI.

**Choose your stack:** Next.js and PostgreSQL · MERN · Django and React · Spring Boot and React  
**Inside:** 7 stages · about 445 hours · 7 AI study prompts · 8 projects

<details><summary>The path (Next.js and PostgreSQL shown) and what you can do at the end</summary>

1. **Web foundations: HTML, CSS and JavaScript**: How a request reaches a server, Semantic HTML and forms, Flexbox, Grid and responsive layout, JavaScript values, functions and scope, The DOM and events
2. **Git, npm and React**: Git commits, branches and pull requests, npm, package.json and lockfiles, Components, JSX and props, State, events and lifting state up, Effects, and when you do not need one
3. **The server side of Next.js**: Node.js under Next.js, Environment variables and secrets, Route handlers and HTTP methods, Server actions and form mutations, Input validation with a schema
4. **PostgreSQL, data modelling and Prisma**: Tables, keys and relationships, Normalisation, Constraints that protect your data, Joins and aggregates in SQL, Indexes and EXPLAIN
5. **APIs, authentication and caching**: Resources, methods and status codes, One predictable error shape, Pagination, filtering and versioning, Storing passwords safely, Sessions, cookies and tokens
6. **Deployment, CI/CD, Linux and AWS**: Shell, SSH and processes, Configuration and stateless processes, Core AWS: IAM, EC2, S3, RDS and Route 53, Domains, HTTPS and a reverse proxy, Docker images and containers
7. **Ship a complete product**: Scope and data model first, Tests on the critical paths, Spring Boot tests with MockMvc and Testcontainers, Safe database migrations, Backups you have restored

**By the end you can:**

- Build a React interface that talks cleanly to your own backend, with loading, error and signed in states
- Design a data model in PostgreSQL or MongoDB and write the queries, indexes and migrations your app needs
- Build an API with authentication, role checks, validation, pagination and caching on a slow endpoint
- Deploy to a Linux server or AWS with HTTPS and ship every change through a GitHub Actions pipeline
- Ship one complete product with real users, and explain its data model, architecture and trade-offs

</details>

### [Mobile development](https://www.sefism.com/roadmaps/mobile/)

For programmers who want to build and ship real Android and iOS apps with Flutter, React Native, Kotlin or Swift. By the end you can build a multi-screen app that works offline, uses device features, is tested and accessible, and is live in a store with real users.

**Choose your platform:** Flutter · React Native · Android · iOS  
**Inside:** 7 stages · about 325 hours · 7 AI study prompts · 9 projects

<details><summary>The path (Flutter shown) and what you can do at the end</summary>

1. **Dart fundamentals**: var, final, const and type inference, Sound null safety, Functions, named parameters and closures, Classes, constructors, mixins and enums, Sealed classes, records and patterns
2. **Widgets and layout**: Widgets and the widget tree, Hot reload, hot restart and the widget inspector, Constraints go down, sizes go up, Row, Column, Stack, Expanded and Padding, SafeArea, MediaQuery and LayoutBuilder
3. **State management and navigation**: setState and when it stops scaling, Lifting state up and callbacks, ChangeNotifier and view models, Provider or Riverpod for shared state, Separating UI, logic and data
4. **Networking, APIs and local storage**: http or dio and JSON serialisation, Loading, error and empty states, Timeouts and retries, shared_preferences for settings, SQLite with sqflite or drift
5. **Device features, permissions and notifications**: The app lifecycle in Flutter, Permission prompts with permission_handler, Camera and image_picker, Geolocation, Local notifications
6. **Testing, performance and accessibility**: Unit tests in Dart, Fakes and constructor injection, Widget tests, Integration tests on a device, DevTools: frames, rebuilds and memory
7. **Publishing to Google Play and the App Store**: App ID, version and build number, Release builds, Signing on both stores, Crash reporting and analytics, Privacy policy and data declarations

**By the end you can:**

- Build a multi-screen app with clear state management and navigation on your chosen platform
- Fetch, cache and sync API data so the app keeps working without a connection, with tokens in secure storage
- Use the camera, location and notifications with permission flows that handle a user saying no
- Test core logic and one full user flow, profile a release build and complete that flow with a screen reader
- Publish an app through Google Play closed testing or TestFlight with crash reporting live

</details>

### [WordPress and Shopify](https://www.sefism.com/roadmaps/cms-sites/)

For students and early-career developers who want to build business websites and online stores for real clients on WordPress, Shopify or Webflow. By the end you can set up domains and hosting, build and customise a site on your platform, run a store, make it fast, findable and accessible, keep it safe after launch and sell the work as a freelancer or small agency.

**Choose your platform:** WordPress · Shopify · Webflow  
**Inside:** 8 stages · about 202 hours · 8 AI study prompts · 3 projects

<details><summary>The path (WordPress shown) and what you can do at the end</summary>

1. **Web basics for site builders**: Domains and DNS records, Hosting: self-hosted or hosted platform, HTTPS and certificates, HTML you need to read, CSS for tweaks and fixes
2. **WordPress: hosting, blocks and themes**: Hosting choices and installing WordPress, The block editor and patterns, Full site editing and theme.json, Block themes and classic themes, Child themes
3. **WordPress development: PHP, hooks and blocks**: Local development and staging, PHP basics for WordPress, The template hierarchy, Hooks: actions and filters, Writing a small plugin
4. **Building a real client site**: Discovery call and written brief, Sitemap and content plan, Wireframes and design approval, Building on staging, Responsive and cross-browser testing
5. **Online stores**: Payment gateways and country availability, Shipping zones and rates, Tax settings, Checkout, policies and trust, Orders and fulfilment
6. **Performance, SEO and accessibility**: Core Web Vitals, Images and media, Caching, CDNs and third-party scripts, Titles, descriptions and headings, Sitemaps and Search Console
7. **Security, backups and handover**: Accounts, passwords and access, Updating WordPress safely, Hardening WordPress, Keeping a hosted site current, Backups and restore tests
8. **Selling the work**: A clear niche and offer, Portfolio and case studies, Finding clients, Proposals and pricing, Contracts and scope creep

**By the end you can:**

- Connect a domain, set up HTTPS and hosting, and read the HTML and CSS any page builder produces
- Build a complete client site on your platform, customised with code where settings run out
- Set up a working store with payments that work in the client's country, shipping, taxes and policies
- Measure and fix Core Web Vitals, basic SEO and accessibility before launch
- Hand a site over with backups, updates, training and a maintenance plan, and price the work fairly

</details>

### [UI/UX design](https://www.sefism.com/roadmaps/ui-ux/)

For students and early-career engineers who want to design interfaces that people can actually use, either as a product designer or as a developer who designs. By the end you can research a problem, design and test screens in Figma, meet accessibility basics, work inside a design system, and show the work in a portfolio case study or ship it in clean, responsive code.

**Choose your path:** Product designer · Developer who designs  
**Inside:** 8 stages · about 144 hours · 8 AI study prompts · 4 projects

<details><summary>The path (Product designer shown) and what you can do at the end</summary>

1. **How product design works**: UX and UI: what each one covers, The design process: discover, define, design, test, deliver, Framing the problem before the solution, Sketches, wireframes, mockups and prototypes, Who does what on a product team
2. **Visual design fundamentals**: Layout grids and columns, A spacing system and white space, Typography: scales, line height and line length, Colour and contrast, Visual hierarchy
3. **Figma in depth**: Plans, files, frames and constraints, Auto layout, Components and instances, Variants and component properties, Variables, styles and modes
4. **UX research and usability**: Research questions and choosing a method, User interviews, Personas, used carefully, Journey maps, Information architecture and navigation structure
5. **Interaction design and patterns**: Forms that people finish, Navigation patterns, Empty, loading, error and success states, Feedback, affordances and system status, Microcopy and interface writing
6. **Accessibility**: WCAG 2.2 and the four principles, Contrast and colour for everyone, Keyboard access and visible focus, Target size and pointer input, Structure, headings, labels and alt text
7. **Design systems**: What a design system is and is not, Design tokens, Component anatomy, states and rules, Documentation and governance, Material Design and Apple's Human Interface Guidelines
8. **Portfolio and first design role**: Case studies that show process, A portfolio site people can scan, Design critique: giving and receiving feedback, Design exercises and portfolio presentations in hiring, Freelance design work, honestly

**By the end you can:**

- Run a small research round: five user interviews, a usability test with five people and a written list of findings ranked by severity
- Design a multi-screen flow in Figma with auto layout, components, variants, variables and a clickable prototype
- Check a design against WCAG 2.2 AA basics: contrast, focus, touch targets, labels and screen reader order
- Build or document a small design system with tokens, components and usage notes
- Designers: publish two case studies that show the process and the decisions. Developers: turn a Figma file into a responsive, accessible component library

</details>

### [Game development](https://www.sefism.com/roadmaps/game-dev/)

For students and developers who want to make and ship their own games in Unity, Godot or Unreal Engine, starting from small finished projects rather than a dream game. By the end you have programmed games in your engine, understand game maths, feel and design, can make or source art and sound legally, have released games on itch.io, and know what shipping on Steam or mobile and working in a studio involve.

**Choose your engine:** Unity · Godot · Unreal Engine  
**Inside:** 8 stages · about 214 hours · 8 AI study prompts · 4 projects

<details><summary>The path (Unity shown) and what you can do at the end</summary>

1. **How games are made**: The game loop, What an engine gives you, and what it costs, Scope control and prototypes, Cloning a classic to learn the engine, 2D or 3D for your first games
2. **Programming for games**: C# for Unity, MonoBehaviour and its lifecycle, Components talking: references and C# events, GDScript with static types, Nodes, scenes and the scene tree
3. **The engine in depth**: Scenes, levels and moving between them, Prefabs, packed scenes and Blueprint classes, Input actions, keyboard and gamepad, Physics bodies, Collisions, triggers and layers
4. **Game maths and feel**: Vectors, Transforms, local and world space, Delta time and the fixed timestep, Interpolation, easing and tweens, Rotations and quaternions
5. **Game design basics**: The core loop, Mechanics and the behaviour they create, Level design that teaches, Difficulty curves and balance, Onboarding without walls of text
6. **Art and audio for programmers**: Greyboxing and visual readability, Asset licences, Free asset sources, Simple styles you can make: pixel art and low-poly, Sprite sheets, tilesets and atlases
7. **Performance, builds and shipping**: Frame budget and profiling, Draw calls and batching, at intuition level, Object pooling and garbage, Building for PC, web and mobile, Testing real builds on real hardware
8. **Money and careers**: Indie income, honestly, Payouts and tax forms, Studio roles for programmers, A portfolio of small finished games, How studios hire programmers

**By the end you can:**

- Scope, build and finish a small game around one core mechanic, then release it on itch.io as a browser or desktop build
- Write clean gameplay code in your engine using its lifecycle, components, events, input, physics, UI and audio systems
- Use vectors, delta time, interpolation and camera tricks to make movement smooth and actions feel responsive
- Run playtests with real players, find the problems in what they do, and change the design based on evidence
- Profile and build for PC, web or mobile, and know the steps, fees and rules for Steam, Google Play and the App Store
- Build a portfolio of small finished games aimed at a studio role, with a realistic view of indie income

</details>

### [Embedded systems and IoT](https://www.sefism.com/roadmaps/embedded-iot/)

For computer engineering, electrical engineering and CS students who want to build real devices on Arduino and ESP32, STM32 or Raspberry Pi. By the end you can write C for hardware, wire sensors safely, use UART, I2C and SPI, structure firmware with an RTOS, send data over MQTT to a dashboard and show a working device with measured results.

**Choose your board:** Arduino and ESP32 · STM32 · Raspberry Pi  
**Inside:** 10 stages · about 280 hours · 10 AI study prompts · 8 projects

<details><summary>The path (Arduino and ESP32 shown) and what you can do at the end</summary>

1. **C for embedded**: Why C still runs the hardware, Fixed-width integer types, Bitwise operations and masks, Pointers and memory-mapped registers, volatile and compiler optimisation
2. **Electronics you need**: Ohm's law and power, LEDs and current-limiting resistors, Voltage dividers, Logic levels: 3.3 V and 5 V, Pull-ups, pull-downs and buttons
3. **Microcontroller basics**: Microcontroller or Linux board, Arduino IDE and the ESP32 core, STM32CubeIDE, CubeMX and a Nucleo board, Raspberry Pi OS and gpiozero, GPIO inputs and outputs
4. **Protocols: UART, I2C and SPI**: UART serial, I2C, SPI, Choosing between UART, I2C and SPI, Using the buses on your board
5. **Sensors and actuators**: Reading a sensor datasheet, Analogue readings and the ADC, ESP32 ADC pins and calibration, Analogue sensors on a Raspberry Pi, Sensor libraries and drivers
6. **RTOS basics**: When a superloop is not enough, FreeRTOS tasks and the scheduler, Queues between tasks, Mutexes and semaphores, Priority inversion, deadlock and starvation
7. **Wireless and IoT**: Wi-Fi that recovers, Connecting an STM32, MQTT publish and subscribe, Designing MQTT topics, QoS, retained messages and Last Will
8. **Cloud dashboards for devices**: Running your own broker, Message format and timestamps, Storing readings over time, Flows with Node-RED, Choosing a dashboard
9. **Debugging hardware**: A method for hardware bugs, Multimeter and logic analyser, Logging that helps, Using a hardware debugger, Reading crashes
10. **Portfolio: a working device**: Picking a device worth finishing, Power budget and battery life, Sleep and low-power modes, A tidy build and a bill of materials, Testing and measured results

**By the end you can:**

- Write C that controls hardware directly with bitwise operations, fixed-width types, pointers to registers and volatile, and explain where every variable lives in memory
- Wire LEDs, buttons, sensors and loads safely using Ohm's law, voltage dividers, pull-ups, correct logic levels and transistor or relay drivers
- Read sensors over GPIO, ADC, UART, I2C and SPI on your board, debug the bus with a logic analyser and calibrate the readings against a reference
- Structure firmware with interrupts, timers and FreeRTOS tasks, queues and mutexes, or Linux services on a Raspberry Pi, so several jobs run reliably at once
- Send readings over Wi-Fi and MQTT to a broker, database and dashboard with alerts, and present a finished device with a power budget, BOM and measured results

</details>

### [.NET developer](https://www.sefism.com/roadmaps/dotnet/)

For people who want a .NET developer job, the stack behind banks, telecoms and enterprise software houses across Pakistan, the Gulf, India and beyond. By the end you can build, test, secure and ship a production-ready ASP.NET Core application with EF Core and SQL Server, with a Web API, Angular, React or Blazor front end, and explain the choices behind it.

**Choose your stack:** Web API · Full stack with Angular · Full stack with React · Blazor  
**Inside:** 10 stages · about 395 hours · 10 AI study prompts · 9 projects

<details><summary>The path (Web API shown) and what you can do at the end</summary>

1. **C# and the .NET platform**: What .NET is, and which version to use, The SDK, the runtime and the dotnet CLI, Projects, solutions and NuGet, Types, classes and interfaces, Records and pattern matching
2. **C# for real work: LINQ, collections, generics and async**: Collections and when to use each, LINQ: filter, shape, sort and group, Deferred execution, IEnumerable and IQueryable, Generics, delegates and lambdas, async/await and Tasks
3. **ASP.NET Core basics**: Program.cs, the host and Kestrel, Minimal APIs and controllers, The middleware pipeline and its order, Routing, model binding and validation, Dependency injection and lifetimes
4. **Data with EF Core and SQL Server**: SQL and SQL Server first, DbContext, entities and relationships, Migrations and evolving the schema, Querying: Include, projections and no-tracking, The N+1 and tracking traps
5. **Authentication, authorisation and security**: Authentication vs authorisation in ASP.NET Core, ASP.NET Core Identity, JWT bearer tokens, Policies, roles and resource ownership, OWASP basics for .NET APIs
6. **API design, OpenAPI and your clients**: Designing resources and URLs, One error shape with ProblemDetails, OpenAPI documents, Consuming APIs from a .NET client, CORS when browsers call your API
7. **Testing .NET applications**: Unit tests with xUnit, Mocks, stubs and fakes, Integration tests with WebApplicationFactory, Testing against a real database, What to test, and how much
8. **Production-ready ASP.NET Core**: Health checks and metrics, Observability with OpenTelemetry and the Aspire dashboard, Rate limiting and API versioning, Structured logging and what never to log, Caching: memory, output caching, HybridCache and Redis
9. **Ship it: Docker, CI/CD and Azure**: Containers for .NET apps, CI/CD with GitHub Actions, Azure App Service and Azure SQL, Configuration, secrets and Key Vault, Deploying database changes safely
10. **The enterprise .NET job**: Clean architecture without over-engineering, Background jobs: hosted services and Hangfire, Working in large existing codebases, What banks and software houses expect, One portfolio project that proves it all

**By the end you can:**

- Write modern C# on .NET 10 (records, pattern matching, nullable reference types, LINQ and async) and drive everything from the dotnet CLI
- Build an ASP.NET Core API with the right DI lifetimes, a correct middleware order, validation and one consistent error shape
- Model data with EF Core and SQL Server, write migrations, and find and fix N+1 queries and tracking mistakes
- Secure it with Identity or JWT bearer tokens and policy-based authorisation, and connect a front end or client safely
- Test it with xUnit, test doubles and WebApplicationFactory integration tests against a real database
- Make it production-ready: health checks, OpenTelemetry, rate limiting, versioning, structured logs, caching, SSE, feature flags, ProblemDetails and resilience
- Ship it with Docker and GitHub Actions to Azure App Service and Azure SQL, with secrets in Key Vault, and talk about it the way enterprise teams expect

</details>

### [Choosing the right database](https://www.sefism.com/roadmaps/choosing-databases/)

For students and developers building apps who keep hearing about SQL, NoSQL, Redis, vector databases and warehouses and want to know which one their project actually needs. By the end you can describe your data, pick a sensible database for each job, try every major type with a small hands-on task and explain your choice in plain words.

**Inside:** 9 stages · about 58 hours · 9 AI study prompts · 7 projects

<details><summary>The path and what you can do at the end</summary>

1. **Start from the data, not the product**: Structured, semi-structured and unstructured data, Access patterns: the questions your app asks, Reads, writes and how much data, How correct must the data be, and how fast, The questions to ask before naming a product
2. **Relational databases: the sensible default**: What a relational database gives you, Why PostgreSQL is usually the right default, MySQL, SQLite and SQL Server: when they fit, JSON columns for the flexible parts, Talking to it from code: drivers, ORMs and migrations
3. **Document databases: MongoDB and Firestore**: The document model, Embed or reference, MongoDB in brief, Firestore in brief, Schema in a "schemaless" database
4. **Key-value stores and caching**: The key-value model, Redis and its data types, Caching with cache-aside, Keeping a cache honest, Cache or primary store?
5. **Search: from Postgres full-text to search engines**: Why LIKE is not search, Inverted indexes and relevance, Start with PostgreSQL full-text search, Elasticsearch, OpenSearch, Meilisearch and Typesense, Keeping a search index in sync
6. **Vector databases for AI features**: Embeddings and similarity, in plain words, Approximate nearest neighbour indexes, pgvector: vectors inside PostgreSQL, Dedicated vector databases, Metadata filters and hybrid search
7. **Columnar databases and warehouses**: OLTP versus OLAP, Why columnar storage is fast for analytics, Cloud warehouses: BigQuery, Snowflake and Redshift, ClickHouse and DuckDB, Getting app data into analytics
8. **Graph, time-series and object storage**: Graph databases and Neo4j, Time-series data and databases, Retention and roll-ups, Object storage for files, What Postgres already covers
9. **Choosing, combining and running it**: Managed or self-hosted, The same database types on AWS, Azure and Google Cloud, Free tiers to learn on, What drives database cost, One Postgres is often enough

**By the end you can:**

- Describe any app's data by its shape, how it is read and written, and how correct it must be, before naming a product
- Explain why a relational database such as PostgreSQL is the usual default, and use its JSON columns when part of the data is flexible
- Say when a document store, a key-value store or a cache is the better fit, and the trade-off you accept with each
- Add search and vector similarity to an app, starting inside PostgreSQL and knowing when a dedicated engine is worth it
- Tell OLTP from OLAP and know when reports belong in a columnar warehouse, and where graphs, time series and files fit
- Choose between managed and self-hosted options across AWS, Azure and Google Cloud, learn on free tiers and justify the choice with a short checklist

</details>

### [Choosing an LLM and AI stack](https://www.sefism.com/roadmaps/choosing-llms/)

For developers, students and founders who are about to build something with a large language model and want to pick the model, hosting and tools on evidence rather than hype. By the end you can turn a task into requirements, compare three models on your own data, work out the cost per task, decide between an API and an open-weight model, and pick each layer of the stack with a reason you can defend.

**Inside:** 9 stages · about 54 hours · 9 AI study prompts · 8 projects

<details><summary>The path and what you can do at the end</summary>

1. **Start from the task, not the model**: Five kinds of task, Write the requirements before you look at models, The cheapest model that is good enough, Model families and tiers, Leaderboards: a shortlist, not a verdict
2. **Reasoning quality: when a bigger model pays off**: Reasoning models and fast models, Effort and thinking settings, Why multi-step tasks punish small errors, Instruction following, When a bigger model pays for itself
3. **Speed and cost per task**: Tokens, and why they are not equal, Input price and output price, Cost per task, not per token, Latency: time to first token and tokens per second, Small models: Haiku, Flash, Flash-Lite, Luna and mini
4. **Context windows and memory**: What a context window holds, Long documents: what really happens, Chat history and memory, When RAG beats a bigger window, Caching long, stable context
5. **Tools, structured output and agents**: Function calling, Structured output, MCP support, Agent reliability, Controlling when tools are used
6. **Privacy and deployment: API or your own servers**: What happens to data you send an API, Open-weight models and licences, What self-hosting really costs, Data residency, Compliance and governance
7. **The rest of the stack**: Model hosting, Choosing an embeddings model, Getting text out of documents, Getting clean text from websites, A framework, or none
8. **Run your own comparison**: A small golden test set, A scoring rubric, Code checks first, model judges second, Compare three models on your data, Read results as quality, cost and speed together
9. **Production choices: routing, fallbacks and lock-in**: Routing between cheap and strong models, Fallbacks for outages and limits, Avoiding lock-in, Pinning versions and planning for retirement, Re-evaluate every quarter

**By the end you can:**

- Turn a product idea into model requirements: quality bar, speed, volume, context, tools and privacy
- Decide when a reasoning model or a bigger model pays for itself, and when a small fast one is enough
- Work out the cost per task, including output, reasoning, caching and batch discounts, before you build
- Choose between a long context window, chat history tricks and retrieval for the data your feature needs
- Judge a model on tool calling, structured output and MCP support for the agent you want to build
- Decide between a cloud API and an open-weight model on your own servers, with privacy and compliance in view
- Pick hosting, embeddings, document extraction, a framework (or none) and a vector database with clear reasons
- Run a small comparison of three models on a golden test set, and re-run it every quarter in production

</details>

## Frameworks

_Master one framework, from first app to production._

### [React](https://www.sefism.com/roadmaps/react/)

For developers who know JavaScript and want to master React itself, not just copy patterns from tutorials: how rendering really works, hooks without the usual bugs, data, routing, forms, testing and performance on React 19. By the end you can build, test and ship a production React application, explain why it re-renders, and pick the right tool for state, data and styling without guessing.

**Inside:** 10 stages · about 243 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **The JavaScript, TypeScript and tooling React needs**: The JavaScript React leans on every day, ES modules, imports and exports, Closures, this and async code in components, Just enough TypeScript for components, Starting a project: Vite or a framework, not Create React App
2. **Components, JSX and props**: Thinking in React: UI as a function of state, JSX rules and how it compiles, Props, children and composition, Rendering lists with stable keys, Conditional rendering and early returns
3. **State, events and how React renders**: useState and state as a snapshot, Batching and updater functions, Updating objects and arrays immutably, Render, reconciliation and commit, State identity: preserving and resetting with keys
4. **Hooks in depth: effects, refs, memoisation and the React Compiler**: Effects synchronise with external systems, Dependency arrays and stale closures, You might not need an effect, useEffectEvent for non-reactive logic, useRef for DOM nodes and mutable values
5. **Context, client state and app architecture**: Context for values many components read, Context re-renders and splitting providers, The URL as state, Server state is not client state, Stores: Zustand and Redux Toolkit, when you need one
6. **Data fetching and server state with TanStack Query**: Fetching in effects, and why it is hard, TanStack Query: queries, keys and caching, Mutations, invalidation and optimistic updates, Suspense, use and error boundaries, A typed API layer and runtime validation
7. **Routing, forms, actions and auth**: React Router v8 and its three modes, Nested routes, layouts, loaders and errors, Controlled and uncontrolled inputs, Form actions, useActionState and useOptimistic, Validation users understand
8. **Styling options and accessibility**: Styling options: CSS Modules, Tailwind and CSS-in-JS, Design tokens, component libraries and headless UI, Semantic HTML and ARIA in JSX, Focus management and keyboard support, Responsive layouts, dark mode and motion
9. **Testing React apps**: What to test, and Testing Library's principle, Vitest and the test environment, Queries by role, label and text, Simulating users with user-event, Async tests and mocking the network with MSW
10. **Performance, modern React and the capstone**: Measuring with the React DevTools Profiler, Fixing unnecessary re-renders, Code splitting with lazy and Suspense, Long lists and virtualisation, Transitions, useDeferredValue and Activity

**By the end you can:**

- Explain how React renders, reconciles and commits, and predict when and why a component re-renders
- Use state, reducers, refs and effects correctly, and remove the effects you do not need
- Fetch, cache and mutate server data with TanStack Query, with loading, error and optimistic states handled
- Build routed, accessible forms with React 19 actions, useActionState and schema validation
- Test components the way users use them with Vitest, Testing Library and MSW, plus a few Playwright journeys
- Find and fix slow renders with the React DevTools Profiler, code splitting, virtualisation, transitions and the React Compiler
- Know where Server Components fit and when to move from a Vite single page app to a framework such as Next.js

</details>

### [Next.js](https://www.sefism.com/roadmaps/nextjs/)

For developers who know React and want to master Next.js itself: the App Router, Server and Client Components, Cache Components and revalidation, Server Actions, auth, SEO, testing and deployment. By the end you can build, secure, test and ship a production Next.js 16 app on Vercel or your own servers, and explain why each part renders where it does.

**Inside:** 10 stages · about 235 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Before Next.js, and your first App Router app**: What to know before Next.js, What Next.js adds to React, and which version to learn, create-next-app and the default setup, Project structure and file conventions, next dev, next build and next start
2. **Routing, layouts and navigation**: Pages and nested layouts, Dynamic segments and generateStaticParams, Link, prefetching and client navigation, loading.tsx, Suspense and streaming, error.tsx, not-found and catchError
3. **Server and Client Components**: Server Components by default, 'use client' and where to draw the boundary, Passing data across the boundary, Composition: Server Components inside Client Components, server-only, environment variables and secrets
4. **Data fetching, caching and revalidation**: Fetching in Server Components without waterfalls, Static shells, dynamic holes and Partial Prerendering, 'use cache' and cache keys, cacheLife and cacheTag, cookies, headers, searchParams and connection()
5. **Server Actions, forms and route handlers**: Server Actions, Forms with useActionState and useFormStatus, Validating input on the server with a schema, Optimistic updates, Every Server Action is a public endpoint
6. **Databases and authentication**: A database and an ORM, A data access layer, Sessions and cookies, Choosing an auth approach, Authorisation close to the data
7. **Styling, images, fonts, metadata and performance**: Styling: Tailwind, CSS Modules and global CSS, next/image, next/font, The Metadata API and Open Graph images, Sitemaps, robots and JSON-LD
8. **Testing Next.js apps**: What to test, and at which level, Unit and component tests with Vitest and Testing Library, Testing Server Actions and the data layer, End-to-end tests with Playwright, Linting, type checking and CI
9. **Deployment: Vercel and self-hosting**: Reading the production build, Deploying on Vercel, Self-hosting with next start, standalone and Docker, Caching and secrets across many instances, Adapters, OpenNext and static export
10. **Capstone: a production Next.js app**: Choosing and scoping the capstone, A rendering and caching plan, Accessibility and multiple languages, A production readiness review, Writing it up and explaining it

**By the end you can:**

- Structure an App Router project with layouts, dynamic routes, loading and error states, route groups and parallel routes
- Decide what runs on the server and what ships to the browser, and keep client bundles small
- Cache data and UI on purpose with 'use cache', cacheLife and cacheTag, and revalidate it with updateTag, revalidateTag and revalidatePath
- Build forms and mutations with Server Actions, useActionState and schema validation, and secure every action as a public endpoint
- Add a database through a server-only data access layer and authentication with checks close to the data
- Ship good SEO and Core Web Vitals with the Metadata API, next/image, next/font, sitemaps and JSON-LD
- Test with Vitest, Testing Library and Playwright, and deploy to Vercel or self-host with Docker

</details>

### [Vue](https://www.sefism.com/roadmaps/vue/)

For developers who know JavaScript and want to master Vue 3, from the first single-file component to a server-rendered Nuxt app in production. By the end you can design typed components and composables, manage routing and state with Vue Router and Pinia, test it all with Vitest, and ship a fast, secure Vue or Nuxt app you can explain line by line.

**Inside:** 10 stages · about 230 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Before Vue: what to know and the toolchain**: What Vue is, and which version to learn, The JavaScript Vue assumes, TypeScript for Vue developers, Starting a project with create-vue and Vite, Editor, type checking and Vue DevTools
2. **Single-file components and templates in depth**: What a single-file component compiles to, Bindings, directives and their modifiers, Conditional rendering, lists and keys, Class and style bindings, Template refs and direct DOM access
3. **Reactivity in depth**: How Vue tracks and triggers, ref, reactive and when to use each, Computed values done properly, watch, watchEffect and cleanup, shallowRef, markRaw and large data
4. **Components and their contracts**: Typed props and defaults, Emits and defineModel, Slots, scoped slots and typed slots, provide and inject without prop drilling, Attribute fallthrough and wrapper components
5. **Composables and reusable logic**: Writing a composable, Flexible inputs with MaybeRefOrGetter and toValue, Per-component versus shared state, Cleanup, effectScope and onScopeDispose, Async composables and race conditions
6. **Routing with Vue Router and state with Pinia**: Routes, params and history modes, Nested routes, layouts and lazy loading, Navigation guards and what they are for, File-based and typed routes in Vue Router 5, Pinia stores: setup stores and option stores
7. **Data, forms, validation and auth**: Fetching data with every state covered, Server state with TanStack Query for Vue, Forms and schema validation, Authentication in a Vue app, Error handling and recovery
8. **Testing Vue apps**: Vitest for Vue projects, Component tests with Vue Test Utils, Testing Pinia stores and composables, Mocking APIs realistically, End-to-end tests with Playwright
9. **Server rendering with Nuxt**: SPA, SSR, static and hybrid: choosing, Nuxt 4 project structure and auto-imports, Pages, layouts and route middleware, Data fetching with useFetch and useAsyncData, Server routes with Nitro
10. **Performance, security and shipping**: Measuring and fixing performance, Vapor Mode and where Vue is heading, Security in Vue apps, Building and deploying, Structuring a larger Vue codebase

**By the end you can:**

- Write Vue 3 single-file components with `<script setup lang="ts">`, typed props, emits, slots and `defineModel`
- Explain how Vue reactivity tracks and triggers updates, and avoid the classic traps with `ref`, `reactive`, `computed` and `watch`
- Extract reusable logic into composables with clean inputs, outputs and cleanup
- Build multi-page apps with Vue Router 5 and shared state in Pinia stores, with guards, lazy routes and typed routes
- Handle data fetching, forms, validation, auth and errors the way production apps need
- Test components, composables and stores with Vitest, Vue Test Utils and Playwright
- Server-render with Nuxt 4: pages, layouts, `useFetch`, server routes, route rules and SEO without hydration mismatches
- Measure and fix performance, close common security holes and deploy a Vue or Nuxt app

</details>

### [Angular](https://www.sefism.com/roadmaps/angular/)

For developers who know JavaScript and TypeScript and want to master modern Angular, the framework behind many enterprise, banking and government front ends. By the end you can build a signal-based, zoneless Angular 22 app with standalone components, dependency injection, routing, Signal Forms or reactive forms, HttpClient, tests, server rendering and a production setup you can explain.

**Inside:** 10 stages · about 220 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Before Angular: what to know and the CLI**: What Angular is, and which version to learn, The TypeScript Angular relies on, Driving everything from the Angular CLI, Anatomy of a new Angular project, Language service, DevTools and strict templates
2. **Components and templates**: Standalone components and their imports, Template binding in depth, Built-in control flow: @if, @for and @switch, @let and pipes, Content projection and templates
3. **Signals and component APIs**: signal and computed in depth, linkedSignal, effect and untracked, input(), output() and model(), Signal queries: viewChild and contentChildren, Async values with resource and httpResource
4. **Change detection, zoneless and deferred loading**: Zoneless change detection, OnPush by default in Angular 22, Working in Zone.js-based apps, Deferred loading with @defer, Profiling and runtime performance
5. **Dependency injection and app architecture**: Services and inject(), The injector hierarchy, Injection tokens and provider types, Start-up work and environment providers, State in services with signals, and NgRx SignalStore
6. **Routing in depth**: Routes, parameters and router links, Lazy loading routes and features, Functional guards and resolvers, Router state, events and URL design, View transitions and accessible navigation
7. **Forms: Signal Forms and reactive forms**: Signal Forms: model, form() and [formField], Validation and submission in Signal Forms, Typed reactive forms, Custom form controls, Dynamic and large forms
8. **HttpClient, RxJS, auth and errors**: HttpClient in Angular 22, Functional interceptors, The RxJS that still matters, Authentication and protecting requests, Error handling in one place
9. **Testing Angular apps**: Vitest as the default test runner, Component tests with TestBed, Testing services and HTTP, Component harnesses, End-to-end tests with Playwright
10. **Server rendering, production and shipping**: Server-side rendering and hydration, Render modes per route, Bundle size and budgets, Security in Angular apps, Angular Material, CDK and Angular Aria

**By the end you can:**

- Build standalone components with signal inputs, outputs, models, the built-in control flow and content projection
- Hold and derive state with signal, computed, linkedSignal, effect and resource, and bridge to RxJS only where it helps
- Explain zoneless and OnPush change detection in Angular 22 and fix views that do not update
- Design services and providers with inject(), hierarchical injectors and injection tokens
- Route with lazy loading, functional guards and resolvers, and build forms with Signal Forms or typed reactive forms
- Call APIs with HttpClient, interceptors and httpResource, handle auth and errors properly
- Test with Vitest, TestBed, HttpTestingController, component harnesses and Playwright
- Server-render with hydration, keep bundles inside budgets, close common security holes and keep the app current with ng update

</details>

### [Node.js](https://www.sefism.com/roadmaps/nodejs/)

For developers who know JavaScript and want to master Node.js as a backend runtime: the event loop, modules and npm, files and streams, HTTP and Express 5, validation, databases, auth, testing with node:test, performance and deployment. By the end you can build, test, secure, profile and ship a production Node.js API and explain how the runtime behaves under load.

**Inside:** 10 stages · about 243 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Node.js, the runtime and your setup**: What to know before Node.js, What Node.js is, and which version to run, Installing Node and switching versions, Running scripts, watch mode and env files, The process object, exit codes and globals
2. **The event loop and asynchronous Node**: The event loop and the libuv thread pool, Microtasks, nextTick, setImmediate and timers, From callbacks to promises and async/await, Blocking the event loop, EventEmitter
3. **Modules, npm and packages**: ES modules and CommonJS, package.json in depth, Semantic versioning and lockfiles, The built-in modules you will use every week, Workspaces, pnpm and monorepos
4. **Files, buffers and streams**: The file system with fs/promises, Buffers and encodings, Readable, writable, transform and duplex streams, pipeline and backpressure, Web streams and fetch bodies
5. **HTTP servers and Express 5**: HTTP with node:http first, Express 5: what it is and what changed, Middleware and its order, Structuring an Express codebase, Errors in Express and one error shape
6. **Validation and databases**: Validating input with Zod, PostgreSQL from Node with parameterised queries, ORMs, query builders and migrations, Transactions and connection pools, MongoDB and Mongoose, where they fit
7. **Authentication and security**: Storing passwords, Sessions or tokens, Cookies, CORS and CSRF, Signing in with Google or GitHub: OAuth and OpenID Connect, Authorisation on every record
8. **Errors, logging and testing with node:test**: Operational and programmer errors, Crashes, signals and graceful shutdown, Structured logging and request context, The node:test runner, Mocks, fakes and controlling time
9. **Performance, worker threads and scaling**: Load testing and what to measure, CPU profiling and flame graphs, Memory and finding leaks, Worker threads for CPU-heavy work, Using every core: cluster, processes and containers
10. **Deployment and capstone**: Docker images for Node, CI/CD with GitHub Actions, Configuration and health checks, Observability with OpenTelemetry, Where to run it

**By the end you can:**

- Explain the event loop, libuv, microtasks and the thread pool, and spot code that blocks them
- Organise a codebase with ES modules, npm scripts, a lockfile and a safe approach to dependencies
- Process large files and network data with streams, pipeline and backpressure instead of loading everything into memory
- Build an Express 5 API with ordered middleware, schema validation, one error shape and a clean project structure, and know when Fastify or NestJS fits better
- Use PostgreSQL through a driver or ORM with transactions and pooling, add Redis caching, and secure the API with proper sessions or tokens and OWASP defences
- Test with node:test and integration tests against a real database, and handle errors, logging and graceful shutdown correctly
- Profile CPU and memory, move CPU-heavy work to worker threads, and deploy in a small, safe Docker image with CI and observability

</details>

### [Django](https://www.sefism.com/roadmaps/django/)

For Python developers who want to build and ship real web applications and APIs with Django, from the first project to a secured, tested deployment. By the end you can model data with the ORM, keep queries fast, build an admin and forms, secure users and permissions, expose a Django REST Framework API and deploy it all with production settings.

**Inside:** 10 stages · about 224 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Django's mental model and your first project**: What to know before you start, Which Django version, and setting up, Projects and apps, settings.py and manage.py, The request and response cycle
2. **URLs, views and templates**: URL routing with path() and include(), Function views and the shortcuts, Class-based and generic views, Templates, inheritance and autoescaping, Template partials and server-rendered interactivity
3. **Models, the ORM and migrations**: Models and fields, Relationships and on_delete, Migrations, QuerySets: lazy, chainable and cached, Lookups, Q objects and F expressions
4. **Query performance**: N+1 queries, select_related and prefetch_related, Fetch modes in Django 6.1, Loading less: only, defer, values and bulk operations, Indexes and reading query plans, Measuring: Debug Toolbar, assertNumQueries and logs
5. **The admin, forms and uploads**: The admin as a staff tool, Admin actions, permissions and limits, Forms, ModelForms and validation, Formsets and inline formsets, File uploads and storage
6. **Users, authentication and permissions**: Django's auth system and sessions, A custom user model, from day one, Permissions and groups, Ownership checks: the bug that leaks data, Passwords, hashing and account flows
7. **APIs with Django REST Framework**: Why DRF, and when to use something else, Serializers and validation, Generic views, viewsets and routers, API authentication: sessions, tokens and JWT, Permissions and throttling
8. **Async views and background work**: WSGI, ASGI and what async buys you, Async views and the async ORM, Django's Tasks framework, Celery for production queues, Real-time features: polling, SSE and Channels
9. **Testing Django applications**: Django's TestCase and the test database, Testing views with the test client, pytest and pytest-django, Test data with factories, Testing the API
10. **Security settings, deployment and your capstone**: The deployment checklist and check --deploy, HTTPS, cookies and Content Security Policy, Static files in production, Application servers and Docker, Deploying database changes safely

**By the end you can:**

- Explain Django's request cycle (URLs, views, templates, middleware) and structure a project into small, focused apps
- Model data with the ORM, write and review migrations, and use transactions, constraints and indexes on PostgreSQL
- Find and fix N+1 queries with select_related, prefetch_related and fetch modes, and prove the query count in tests
- Build a staff admin, validated forms and file uploads, with custom users, permissions and per-object ownership checks
- Expose a versioned REST API with Django REST Framework: serializers, viewsets, token auth, throttling, pagination and an OpenAPI schema
- Run work outside the request with async views, the Tasks framework or Celery, and test it all with pytest-django
- Deploy with production security settings, collected static files, an application server, Docker and a real database

</details>

### [FastAPI](https://www.sefism.com/roadmaps/fastapi/)

For Python developers who want to build typed, well-documented APIs with FastAPI, including the backends that serve AI models and LLM features, and take them from a first endpoint to production. By the end you can design Pydantic models, structure dependencies, use async correctly, persist data with SQLModel or SQLAlchemy, secure it with OAuth2 and JWT, stream responses, test everything and deploy it in containers.

**Inside:** 10 stages · about 189 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Your first FastAPI app**: What to know before you start, Versions, pinning and setup, Starlette, Pydantic and ASGI, Path operations and parameters, Automatic docs and OpenAPI
2. **Pydantic v2 models and validation**: BaseModel, Field and constraints, Separate input and output models, Field and model validators, Strict input, extra fields and coercion, Query and header parameter models
3. **Dependency injection and app structure**: Depends and Annotated, Sub-dependencies and per-request caching, Dependencies with yield, Dependencies on routers and the whole app, Lifespan: app-wide resources
4. **Async, and when not to use it**: async def or def, Blocking the event loop, Concurrent calls with gather and TaskGroup, Calling other APIs with httpx, CPU-heavy work and the GIL
5. **Databases with SQLModel and SQLAlchemy**: SQLModel or SQLAlchemy, Engines, sessions and one session per request, Table models and relationships, Migrations with Alembic, Queries, loading strategies and N+1
6. **Authentication, authorisation and security**: OAuth2 password flow and bearer tokens, Hashing passwords with Argon2, JWTs: signing, expiry and revocation, Current user, roles and scopes, Ownership checks
7. **Errors, background work, streaming and AI backends**: Errors and exception handlers, BackgroundTasks or a real queue, Streaming with Server-Sent Events and JSON Lines, FastAPI as an LLM backend, File uploads and downloads
8. **Testing FastAPI applications**: TestClient and pytest, An isolated test database, Overriding auth, settings and external services, Async tests with httpx, What to test: the unhappy paths
9. **Structuring larger applications**: APIRouter and project layout, Thin endpoints and a service layer, OpenAPI as a contract, and generated clients, Versioning and evolving the API, Logging, tracing and metrics
10. **Deployment and your capstone**: Servers, workers and fastapi run, Docker images for FastAPI, Proxies, HTTPS and root paths, Migrations, health checks and safe releases, Running an AI backend in production

**By the end you can:**

- Build path operations with validated path, query and body parameters, correct status codes and accurate automatic OpenAPI docs
- Design Pydantic v2 models with separate input and output shapes, validators and typed settings
- Structure an app with dependencies, routers and a lifespan, and override any dependency in tests
- Choose async def or def per endpoint, avoid blocking the event loop and call other services concurrently with timeouts
- Persist data with SQLModel or SQLAlchemy 2.x and Alembic migrations, sync or async, without N+1 queries
- Secure the API with OAuth2 password flow, Argon2 hashing, short-lived JWTs, scopes and ownership checks
- Serve AI and LLM features: stream tokens with Server-Sent Events, validate model output with Pydantic and move slow work to a queue
- Test with TestClient and httpx, then deploy with uvicorn workers in Docker behind a proxy with logs and traces

</details>

### [Spring Boot](https://www.sefism.com/roadmaps/spring-boot/)

For Java developers who want to master Spring Boot from a first app to a production service: dependency injection, auto-configuration, REST APIs, Spring Data JPA, transactions, Spring Security, testing, observability and deployment on Spring Boot 4. By the end you can build, test, secure, observe and ship a Spring Boot service, and explain what the framework is doing for you at every step.

**Inside:** 10 stages · about 235 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Before Spring: what to know, and your first app**: The Java you need first, Spring Framework, Spring Boot and the versions now, Spring Initializr and project structure, Starters and Boot 4 modules, Running, configuration basics and the dev loop
2. **Spring core: beans, dependency injection and configuration**: The container and beans, Constructor injection, Component scanning and @Bean methods, Bean scopes and lifecycle, Externalised configuration and @ConfigurationProperties
3. **How Spring Boot auto-configuration works**: Auto-configuration and conditions, Reading the conditions report, Overriding and turning off defaults, Property binding, relaxed names and metadata, Writing your own auto-configuration
4. **Spring MVC and REST APIs**: How a request flows through Spring MVC, Controllers, mappings and status codes, Records, JSON and Jackson 3, Validation with Bean Validation, Errors with ProblemDetail and @RestControllerAdvice
5. **Data with Spring Data JPA, JDBC and Flyway**: JDBC, JdbcClient and when not to use JPA, Entities, ids and mapping on purpose, Repositories, derived queries, JPQL and projections, Relationships, fetching and the N+1 problem in depth, Paging, sorting and keyset pagination
6. **Transactions and consistency**: @Transactional: where it goes and what it does, Rollback rules and checked exceptions, Propagation: REQUIRED, REQUIRES_NEW and friends, Isolation levels and race conditions, Side effects after commit and the outbox pattern
7. **Spring Security**: The security filter chain, Configuring a SecurityFilterChain, Authentication: users, passwords and sessions, JWT and OAuth2 resource servers, Method security and ownership checks
8. **Testing Spring Boot applications**: Unit tests without Spring, Web slice tests with @WebMvcTest, Data slice tests with @DataJpaTest, Full integration tests with @SpringBootTest, Testcontainers and @ServiceConnection
9. **Production-ready: observability, performance and resilience**: Actuator, health groups and probes, Metrics and tracing with Micrometer and OpenTelemetry, Structured logging and correlation, Virtual threads and the thread model, Caching with @Cacheable
10. **Deployment, containers and a capstone**: Executable jars and container images, Configuration and secrets per environment, A CI/CD pipeline, Startup time: CDS, AOT cache and native images, Structuring a growing service

**By the end you can:**

- Explain the Spring container, bean lifecycles, proxies and auto-configuration well enough to debug any startup failure
- Build a versioned REST API with validated records, one ProblemDetail error shape, OpenAPI docs and typed HTTP clients
- Model data with Spring Data JPA and Flyway, and find and fix N+1 queries, lazy loading surprises and locking problems
- Use @Transactional correctly: propagation, isolation, rollback rules and the self-invocation trap
- Secure a service with Spring Security, sessions or JWT, method security and ownership checks, and test it
- Test with slices, @SpringBootTest, @MockitoBean and Testcontainers with @ServiceConnection, and keep the suite fast
- Run it in production with Actuator, Micrometer, OpenTelemetry, structured logs, virtual threads, retries and limits, then ship it in a container through CI

</details>

### [Laravel](https://www.sefism.com/roadmaps/laravel/)

For people who already know modern PHP and want to build and ship real applications with Laravel 13, the most popular PHP framework. By the end you can build a secure, tested Laravel app with Eloquent, policies, queues and an API, choose between Blade, Livewire and Inertia, and deploy it to production.

**Inside:** 10 stages · about 235 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Before Laravel, and your first app**: What to know before Laravel, Laravel versions and support, Installing Laravel and running it locally, The project structure, The request lifecycle and the service container
2. **Routing, controllers, middleware and Blade**: Routes, parameters and named routes, Route model binding, Controllers: thin, resourceful and invokable, Middleware, Blade layouts, components and safe output
3. **Eloquent, migrations and the database**: Migrations and schema changes, Models, conventions and mass assignment, Relationships, Eager loading and the N+1 problem, Casts, accessors, scopes and the query builder
4. **Forms, validation and file uploads**: Validation rules, Form requests, Showing errors and old input, CSRF and request forgery protection, File uploads and the Storage facade
5. **Authentication and authorisation**: Starter kits and Fortify, How authentication works underneath, Gates and policies, Scoping queries to the user or team, Email verification, two-factor and rate limits
6. **Queues, jobs, events and scheduling**: Queued jobs, Queue drivers and workers, Retries, timeouts, failed jobs and idempotency, Events, listeners and observers, Mail and notifications
7. **APIs with API resources and Sanctum**: API routes and design, API resources, Pagination, filtering and sorting, Sanctum: API tokens and SPA authentication, Consistent API errors and exception handling
8. **Testing Laravel applications**: Pest or PHPUnit in a Laravel app, HTTP feature tests, Database testing with factories, Fakes for queues, mail, notifications, events and HTTP, Testing authorisation and security rules
9. **Front ends: Blade, Livewire and Inertia**: Blade, Livewire or Inertia, Livewire at a high level, Inertia at a high level, Assets with Vite and Tailwind, Real-time updates with broadcasting
10. **Production, deployment and a capstone**: Caching and optimisation, A production security checklist, Deploying Laravel, Logging and monitoring, The ecosystem: first-party and community packages

**By the end you can:**

- Build Laravel 13 apps with routes, controllers, middleware, Blade components and a clear project structure
- Model data with Eloquent and migrations, eager load to avoid N+1 queries, and use transactions and locking where money or stock is involved
- Validate input with form requests, handle uploads with the Storage facade, and keep CSRF, mass assignment and escaping safe by default
- Add authentication with a starter kit and Fortify, and authorise every action with policies scoped to the right user or team
- Move slow work to queued jobs with retries, events, notifications and scheduled tasks
- Build a JSON API with API resources, pagination and Sanctum tokens, and test it all with Pest or PHPUnit feature tests and fakes
- Choose between Blade, Livewire and Inertia, cache and optimise the app, and deploy it with migrations, workers and monitoring

</details>

### [Flutter](https://www.sefism.com/roadmaps/flutter/)

For developers who already know some Dart and want to master Flutter, from how widgets really work to an app live on Google Play and the App Store. By the end you can build, structure, test, profile and ship a production Flutter app, and explain the choices behind its state, navigation, data and release setup.

**Inside:** 10 stages · about 235 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Before you start: Dart, the toolchain and a first project**: What to know before Flutter, Installing Flutter and reading flutter doctor, Project anatomy and pubspec.yaml, Hot reload, hot restart and full rebuilds, Widget previews and DevTools on day one
2. **How widgets really work: elements, context and keys**: Widgets, elements and render objects, BuildContext and looking up the tree, StatefulWidget and the State lifecycle, Keys: when Flutter needs help matching widgets, const widgets and small build methods
3. **Layout, slivers, theming and adaptive screens**: Constraints go down, sizes go up, Row, Column, Expanded, Flexible and Stack, Scrolling with slivers and CustomScrollView, Material 3 theming and design tokens, Adaptive and responsive layouts
4. **State management and app architecture**: Ephemeral state, app state and lifting state up, ChangeNotifier, ValueNotifier and ListenableBuilder, Provider: dependency injection over InheritedWidget, Riverpod: providers outside the widget tree, Bloc and Cubit: events in, states out
5. **Navigation with go_router, forms and user input**: Navigator, routes and passing results back, go_router: routes, parameters and navigation, Redirects and guarding routes, Tabs with StatefulShellRoute, and deep links, Forms and validation
6. **Networking, JSON and local storage**: HTTP calls and async UI states, JSON and code generation with json_serializable and freezed, Network errors, retries and auth tokens, Preferences and secure storage, Local databases: sqflite and drift
7. **Plugins, platform channels and native code**: Choosing plugins and packages, Permissions and the app lifecycle, Platform channels: talking to Kotlin and Swift, Pigeon: type-safe platform APIs, FFI: calling C libraries directly
8. **Testing Flutter apps**: Unit tests for logic, Fakes and mocks with mocktail, Widget tests with WidgetTester, Golden tests for visual regressions, Integration tests on real devices
9. **Performance, accessibility and polish**: Profile mode and DevTools, UI work versus raster work, Rebuilding and repainting less, Memory, leaks and app size, Animations that feel right
10. **Release to Google Play and the App Store, and a capstone**: Build modes, flavors and configuration, Android: signing, app bundles and Play testing tracks, iOS: signing, TestFlight and App Store review, Store listings, privacy and ratings, CI/CD for mobile releases

**By the end you can:**

- Explain how widgets, elements and render objects work together, and use keys, BuildContext and InheritedWidget on purpose
- Build adaptive layouts that respect constraints, with slivers, Material 3 theming and screens that work from small phones to tablets
- Choose and apply a state approach (setState, ChangeNotifier with Provider, Riverpod or Bloc) inside a layered app architecture
- Navigate with go_router, including redirects for sign-in, deep links and tabs that keep their own history
- Work with real data: HTTP and JSON with code generation, local storage, secure storage and an offline-first sync approach
- Reach native code through plugins, platform channels, Pigeon and FFI when a package is not enough
- Test with unit, widget, golden and integration tests, and find jank and memory problems with DevTools in profile mode
- Sign, build and release to Google Play and the App Store with flavors, CI and crash reporting

</details>

### [React Native](https://www.sefism.com/roadmaps/react-native/)

For developers who know React and want to master React Native itself: the New Architecture, Expo and development builds, navigation, native device APIs, animation, testing, performance and shipping through EAS to the App Store and Google Play. By the end you can build, test, release and update a production React Native app, and explain what runs on which thread and why.

**Inside:** 10 stages · about 210 hours · 10 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **What to know first, and how React Native works**: Prerequisites: JavaScript, TypeScript and React, How React Native renders native views, The New Architecture and Hermes, Expo as the framework, and the CLI alternative, Expo Go versus development builds
2. **Core components, styling and layout**: View, Text, Image and their rules, StyleSheet and flexbox, mobile defaults, Screen sizes, density and orientation, Safe areas and Android edge-to-edge, Pressable, touch targets and feedback
3. **Navigation with Expo Router**: File-based routes and layouts, Stacks, headers and the back button, Tabs, modals and sheets, Route params and typed routes, Protected routes and the sign-in flow
4. **State, data, storage and auth**: Where state lives in a mobile app, TanStack Query on mobile: focus and online state, Storage: AsyncStorage, MMKV, SQLite and the file system, Secure storage and token handling, Offline support, caching and sync
5. **Lists, animation and gestures**: FlatList done properly, FlashList for large and complex lists, Reanimated: animations on the UI thread, Gestures that follow the finger, Images, caching and memory
6. **Native modules and device APIs**: Permissions that users actually grant, Camera, barcodes and the photo picker, Location, maps and background tracking, Continuous Native Generation and config plugins, Choosing third-party native libraries
7. **Push notifications and background work**: How push notifications reach a phone, Setting up expo-notifications, Handling taps and deep linking from notifications, Local scheduled notifications, Background work and OS limits
8. **Testing and debugging**: React Native DevTools and debugging, Component tests with React Native Testing Library, Mocking native modules, the network and time, End-to-end flows with Maestro, Crash reporting and production monitoring
9. **Performance**: Measuring on release builds and real devices, Keeping the JavaScript thread free, Re-renders and the React Compiler on mobile, Startup time and bundle size, Memory, battery and network
10. **EAS builds, updates, store release and the capstone**: EAS Build and build profiles, Signing, credentials and app identity, Environment variables and app variants, Over-the-air updates with EAS Update, Store listings, review and testing tracks

**By the end you can:**

- Explain how React Native renders real native views through Fabric, TurboModules and JSI, and what Hermes does
- Build layouts that work on small Android phones and large iPhones, with safe areas, edge-to-edge and platform differences handled
- Structure an app with Expo Router: stacks, tabs, modals, protected routes, typed params and deep links
- Fetch, cache and store data correctly on mobile, including offline use, secure token storage and app state changes
- Use the camera, location, notifications and background tasks, and write a small native module with the Expo Modules API
- Test with React Native Testing Library and Maestro, and profile and fix slow lists, animations and startup
- Build, sign, submit and update the app with EAS Build, EAS Submit and EAS Update without breaking users on old binaries

</details>

## Specialise

_Go deep in one area of engineering._

### [AI engineering](https://www.sefism.com/roadmaps/ai-engineering/)

For developers who can already ship a web or backend app and want to build products on large language models. By the end you can build, evaluate and run an LLM feature with retrieval, tools and agents, and explain what it costs, how you measured it and where it fails.

**Choose your language:** Python · TypeScript  
**Inside:** 8 stages · about 265 hours · 8 AI study prompts · 8 projects

<details><summary>The path (Python shown) and what you can do at the end</summary>

1. **How LLMs work: tokens and context**: What a model does: predicting the next token, Tokens and tokenisation, The context window as a budget, Token pricing and rate limits, Temperature and sampling
2. **Prompting and model APIs**: The chat messages API, Specific instructions and output format, System prompts, Few-shot examples, Prompts in version control
3. **RAG: embeddings, chunking and retrieval**: What RAG is and the pipeline, Embedding models, Semantic search and cosine similarity, Getting data in: parsing PDFs, tables and websites, Chunking strategies
4. **Evals: measure before you add more**: What an eval is and why vibes fail, Error analysis on real outputs, A test set of 20 to 50 questions, Code-based assertions, LLM-as-judge, checked against your labels
5. **Tool calling, structured output and MCP**: The tool calling loop, Tool names, descriptions and parameters, Structured output with schemas, Validating and repairing model output, Tool errors a model can recover from
6. **Agents and durable execution**: Workflows vs agents, The agent loop, written by hand, Context engineering across steps, Step, time and cost limits, Checkpoints and resumable runs
7. **Running AI systems in production**: Tracing model, retrieval and tool calls, Prompt injection defence, Input and output guardrails, Prompt caching, Semantic caching
8. **Put it together: ship a production GenAI app**: The request flow and who owns each step, A project layout, including files for AI coding agents, Three guard layers, wired in, Evals in CI and traces from day one, Production checklist: Docker, CI/CD, secrets, limits

**By the end you can:**

- Estimate the token cost of a feature and decide what earns a place in the context window
- Build a RAG service over your own documents that cites its sources and refuses when retrieval finds nothing
- Measure every prompt, model or retrieval change with an eval suite that runs in CI
- Design tools and an MCP server a model uses reliably, and an agent that resumes after a crash
- Run a feature in production with tracing, guardrails, caching and model routing at a known cost per request

</details>

### [Machine learning](https://www.sefism.com/roadmaps/machine-learning/)

For programmers and students who want to train models on data rather than only call someone else's API. By the end you can clean a real dataset, choose and honestly evaluate a classical or deep learning model, and ship it as a reproducible, monitored service.

**Choose your focus:** General machine learning · Computer vision · NLP  
**Inside:** 7 stages · about 425 hours · 7 AI study prompts · 13 projects

<details><summary>The path (General machine learning shown) and what you can do at the end</summary>

1. **Python for data**: Core Python for data work, Working in Jupyter notebooks, NumPy arrays, shapes and indexing, Vectorisation and broadcasting, pandas DataFrames: selecting, filtering and cleaning
2. **The maths you need**: Vectors, matrices and the dot product, Matrix multiplication and shapes, Derivatives and gradients, The chain rule, Gradient descent
3. **Data cleaning and feature engineering**: Exploratory data analysis, Missing values, Outliers, Encoding categorical data, Scaling and normalisation
4. **Classical machine learning**: Supervised vs unsupervised learning, Linear regression, Logistic regression, Bias, variance and overfitting, Regularisation (L1 and L2)
5. **Evaluating and tuning models**: Train, validation and test splits, Baselines, Precision, recall and F1, ROC-AUC and PR-AUC, Regression metrics
6. **Deep learning**: Neural networks and activations, Tensors and autograd in PyTorch, Loss functions, Backpropagation, Optimisers: SGD and AdamW
7. **Production ML and MLOps**: Experiment tracking, Data and model versioning, Batch vs real-time serving, Training-serving skew, CI/CD for ML

**By the end you can:**

- Load, clean and explore a messy real dataset in pandas and explain what you found with charts
- Train, tune and compare scikit-learn models with proper validation and no data leakage
- Pick the right metric for a problem and explain bias, variance and leakage using your own projects
- Build, train and fine-tune neural networks in PyTorch for images or text
- Serve a model behind an API with tracked experiments, a versioned model and drift monitoring

</details>

### [System design](https://www.sefism.com/roadmaps/system-design/)

For engineers who can build a service and want to reason about how systems behave at scale, under failure and across teams. By the end you can take a vague product requirement to a defensible architecture and explain every trade-off in it.

**Inside:** 7 stages · about 285 hours · 7 AI study prompts · 6 projects

<details><summary>The path and what you can do at the end</summary>

1. **Core concepts and building blocks**: Vertical vs horizontal scaling and stateless services, Latency, throughput and percentiles, Availability, redundancy and SLOs, Back-of-the-envelope capacity estimates, Load balancers and balancing algorithms
2. **Data storage, partitioning and replication**: SQL vs NoSQL and the NoSQL families, Data modelling from access patterns, Indexes and query plans, ACID transactions and the write-ahead log, Isolation levels and concurrency anomalies
3. **Networking, APIs and messaging**: DNS and the request path, TCP and UDP, HTTP/1.1, HTTP/2, HTTP/3 and TLS, REST API design, gRPC and GraphQL
4. **Distributed systems fundamentals**: Partial failure, unreliable networks and clocks, Consistency models, strong to eventual, Heartbeats, failure detection and gossip, Quorum reads and writes, Leader election and consensus with Raft
5. **Architecture and resilience patterns**: Monolith vs microservices, API gateway and backend for frontend, Service discovery and sidecars, Timeouts, retries, backoff and jitter, Circuit breakers and bulkheads
6. **Performance, observability and safe releases**: Metrics and the golden signals, p99 latency and the hot path, Structured logs and correlation IDs, Distributed tracing, Health checks
7. **Designing real systems end to end**: Requirements and scope, Capacity estimates that drive decisions, API and data model, The high-level diagram, Recurring building blocks: IDs, search and storage

**By the end you can:**

- Estimate traffic and storage for a product and turn the numbers into decisions about caching, databases and partitioning
- Choose a database, replication setup, shard key and cache for a workload, and say what goes stale and why that is acceptable
- Explain what a distributed system does under partitions, slow replicas and retries, using quorums, consensus and idempotency
- Specify timeouts, retries, circuit breakers, SLOs and tracing for a service so it degrades gracefully and failures are visible
- Design a feed, chat app or ride-hailing service end to end in 45 minutes: requirements, estimates, diagram, bottlenecks and trade-offs

</details>

### [DevOps and cloud](https://www.sefism.com/roadmaps/devops-cloud/)

For developers and sysadmins who want to own how software gets built, shipped and kept running. By the end you can take an application from a Git repository to a monitored, automatically deployed service on AWS and Kubernetes, and run the incident when it breaks.

**Inside:** 7 stages · about 385 hours · 7 AI study prompts · 6 projects

<details><summary>The path and what you can do at the end</summary>

1. **Linux, the shell and scripting**: The filesystem, files and permissions, Users, groups and sudo, Processes and signals, Services with systemd, Packages and system logs
2. **Networking for engineers**: IP addresses, subnets and CIDR, TCP, UDP and ports, DNS records and resolution, HTTP requests and responses, TLS and certificates
3. **Containers with Docker**: What a container is, Images, containers and the Docker CLI, Writing Dockerfiles, Layer caching and build speed, Multi-stage builds and small images
4. **Cloud on AWS, service by service**: Regions, availability zones and a safe account, IAM users, roles and policies, EC2 instances and EBS volumes, Security groups, S3 object storage
5. **Infrastructure as code and CI/CD**: Why infrastructure as code, Terraform providers, resources and the plan and apply loop, Terraform state, Remote state and locking, Modules, environments and drift
6. **Kubernetes and GitOps**: Cluster architecture and kubectl, Pods, Deployments and rolling updates, Services and service discovery, ConfigMaps and Secrets
7. **Observability and incident response**: Metrics, logs and traces, Prometheus and PromQL, Grafana dashboards for the golden signals, Centralised, structured logs, Tracing with OpenTelemetry

**By the end you can:**

- Work comfortably on a Linux server over SSH, debug networking problems with dig, curl and ss, and automate routine jobs with Bash
- Run a three-tier application on AWS using IAM roles, a VPC, EC2 with Auto Scaling, a load balancer, RDS and Route 53
- Provision that infrastructure with Terraform and deploy to it from a GitHub Actions pipeline without long-lived keys
- Containerise an application and run it on Kubernetes with Helm and Argo CD
- Set up metrics, logs, traces and SLO-based alerts, and lead an incident through to a blameless postmortem

</details>

### [Cybersecurity](https://www.sefism.com/roadmaps/cybersecurity/)

For students and early-career engineers who want a first job in security, as a SOC analyst, in application security, in AI security or on the road to penetration testing. By the end you understand the foundations, run a safe home lab, have hands-on work in your chosen path to show, and know which certifications and entry routes are worth your time.

**Choose your path:** Defensive (SOC) · Penetration testing · Application security  
**Inside:** 8 stages · about 265 hours · 8 AI study prompts · 9 projects

<details><summary>The path (Defensive (SOC) shown) and what you can do at the end</summary>

1. **Security foundations**: Confidentiality, integrity and availability, Risk, threats and vulnerabilities, The networking you need, Linux and Windows for security work, Authentication and access control
2. **A safe home lab**: Virtual machines and snapshots, Isolated lab networks, Intentionally vulnerable practice apps, Practice platforms and their rules, Running targets in containers
3. **Logs and telemetry**: Logs, events and telemetry, Windows event logs, Sysmon for richer endpoint data, Linux logs, Network and cloud telemetry
4. **Detection, triage and threat intelligence**: What a SIEM does, MITRE ATT&CK as a defender's map, Detection rules and Sigma, Alert triage, Tuning and false positives
5. **Incident response**: The incident response lifecycle, Playbooks and runbooks, Containment, eradication and recovery, Evidence handling basics, Escalation and communication
6. **Certifications, honestly**: What certifications do and do not do, Entry-level certifications, Certifications for the defensive path, Certifications for the AppSec path, Certifications for the testing path
7. **A portfolio that shows your work**: What a security portfolio contains, Write-ups and what you may publish, Your path's main portfolio piece, Your AI security portfolio piece, A security final-year or side project
8. **Your first security job**: Realistic entry routes, What each junior role expects, Where AI security work is, Applying with evidence, Technical rounds in security hiring

**By the end you can:**

- Explain the CIA triad, risk, authentication, hashing and encryption in plain words, and the networking and Linux basics security work depends on
- Build and run a safe, isolated home lab with virtual machines and intentionally vulnerable practice apps, following each platform's rules
- Do the core work of your chosen path: triage alerts and handle an incident, prevent and review web weaknesses in code, plan an authorised test and write a clear professional report, or threat model and harden an LLM application
- Choose certifications in a sensible order for your path and budget, and avoid exam dumps and fee traps
- Show a portfolio of lab write-ups, rules, reports or secure code, and apply for SOC, junior AppSec or junior testing roles with a realistic plan

</details>

### [Data analytics](https://www.sefism.com/roadmaps/data-analytics/)

For students and early-career engineers who want to turn data into decisions as a data or BI analyst, whether you start from Excel and Power BI, Tableau or Python. By the end you can take a vague business question, answer it with spreadsheets, SQL, basic statistics and your chosen tool, and present a clear recommendation backed by a portfolio of real projects.

**Choose your tool:** Excel and Power BI · Tableau · Python  
**Inside:** 8 stages · about 238 hours · 8 AI study prompts · 4 projects

<details><summary>The path (Excel and Power BI shown) and what you can do at the end</summary>

1. **How analysts think**: What a data analyst does all day, Asking the right business question, Metrics, KPIs and precise definitions, Descriptive, diagnostic, predictive, prescriptive, The analysis workflow and tidy data
2. **Spreadsheets properly**: References and structured tables, SUMIFS, COUNTIFS and IF logic, Lookups with XLOOKUP, Cleaning text, numbers and dates, Pivot tables for exploring
3. **SQL for analysis**: SELECT, WHERE and how a query runs, GROUP BY, HAVING and counting correctly, Joins without inflating totals, NULLs and CASE WHEN, CTEs and subqueries for readable steps
4. **Statistics you need**: Averages and spread, Distributions and outliers, Samples and sampling bias, Correlation, causation and Simpson's paradox, A/B test basics
5. **Power BI in depth**: Power Query: repeatable data preparation, Data modelling and the star schema in Power BI, DAX measures, CALCULATE, filter context and time intelligence, Building Power BI reports
6. **Cleaning and modelling data**: Profiling a new dataset, Missing values: decide, do not default, Duplicates, keys and consistent categories, Types, dates and parsing, Grain, facts and dimensions
7. **Charts, dashboards and storytelling**: Choosing the right chart, Clutter, colour and focus, Accessible and honest charts, Designing a dashboard people use, Finding the one-sentence message
8. **Portfolio and first analyst role**: Finding public data worth analysing, Two or three question-driven projects, Writing up each project, Resume and profile for analyst roles, How analyst hiring works

**By the end you can:**

- Turn a vague request into a specific business question with written metric definitions
- Clean and summarise data in Excel or Google Sheets with lookups, conditional aggregation and pivot tables
- Write SQL with joins, CTEs and window functions for rankings, running totals and cohorts
- Explain averages, spread, correlation and an A/B test result with a confidence interval in plain words
- Build a trustworthy model and dashboard in Power BI, Tableau or Python that reconciles with an independent total
- Present a finding as a one-sentence message with clean charts, and publish two or three portfolio projects

</details>

### [QA and test automation](https://www.sefism.com/roadmaps/qa-testing/)

For students and early-career engineers who want to work in software quality, from careful manual testing to automated suites with Playwright, Selenium or API tools. By the end you can design tests from requirements, write bug reports that get fixed, automate the important flows in a maintainable suite that runs in CI, and show all of it in a portfolio.

**Choose your tool:** Playwright · Selenium · API testing  
**Inside:** 8 stages · about 282 hours · 8 AI study prompts · 4 projects

<details><summary>The path (Playwright shown) and what you can do at the end</summary>

1. **Testing fundamentals**: Why testing exists, SDLC, STLC and where testing fits, Verification and validation, Test levels: unit, integration, system, acceptance, Functional and non-functional testing
2. **Manual testing done well**: Analysing requirements and acceptance criteria, Partitions, boundaries and decision tables, Test cases and checklists, Exploratory testing with charters, Bug reports that get fixed
3. **Web and API basics for testers**: HTTP requests, responses and methods, Status codes and what they tell you, Browser DevTools for testers, JSON and REST APIs, Calling APIs by hand with Postman and curl
4. **Programming for testers**: TypeScript basics for Playwright, Java basics for Selenium, JavaScript basics for API tests, Conditions, loops and functions, Lists, maps and objects
5. **Playwright in depth**: Playwright set-up and first tests, Locators the Playwright way, Auto-waiting and web-first assertions, Fixtures, hooks and test isolation, Codegen, UI mode and the trace viewer
6. **Maintainable suites in CI**: Page objects and components, An API client layer, Data-driven tests and test data, Flaky tests: causes and cures, Running tests in GitHub Actions
7. **Performance, accessibility and security awareness**: Performance testing basics, A first load test with k6, and where JMeter fits, Accessibility and WCAG basics, Automated and manual accessibility checks, Security testing awareness
8. **Your QA career**: QA roles and what they involve, ISTQB Foundation: worth it or not, A portfolio of test suites, Public bug reports as proof, Getting through QA hiring

**By the end you can:**

- Turn a user story into test ideas with partitions, boundaries and risk, and run a timed exploratory session with notes
- Write bug reports with clear steps, evidence and a sensible severity that developers can reproduce in minutes
- Build an automated suite with your chosen tool, structured with page objects or an API client, that runs in GitHub Actions with a readable report
- Diagnose and fix flaky tests, and run basic performance, accessibility and security checks safely
- Show a public portfolio of test suites and bug reports, and apply for QA roles with a clear path towards SDET

</details>

### [Data engineering](https://www.sefism.com/roadmaps/data-engineering/)

For students and early-career engineers who know some Python and SQL and want to build the pipelines that move, model and serve data, on AWS, Google Cloud or Azure. By the end you can design a warehouse model, run batch and streaming pipelines with Spark, Airflow, dbt and Kafka, deploy them on your cloud and prove they are tested, observable and affordable.

**Choose your cloud:** AWS · Google Cloud · Azure  
**Inside:** 8 stages · about 200 hours · 8 AI study prompts · 4 projects

<details><summary>The path (AWS shown) and what you can do at the end</summary>

1. **What data engineers do**: The data engineer's job, The data lifecycle, Batch and streaming, ETL and ELT, Ingestion: full loads, incremental loads and CDC
2. **Analytical SQL and data modelling**: Analytical SQL: CTEs and aggregation, Window functions, SQL performance at scale, OLTP and OLAP, Facts, dimensions and grain
3. **File formats, lakes and Spark**: CSV, JSON, Parquet and Avro, Partitioning and file sizes, Lakes, warehouses and lakehouses, Open table formats: Iceberg and Delta Lake, How Spark works
4. **Orchestration with Airflow and transformation with dbt**: What an orchestrator does, Airflow DAGs, tasks and operators, Schedules, data intervals and catchup, Retries, idempotency and backfills, Dagster, Prefect and other orchestrators
5. **Your cloud data platform**: Account setup, free tiers and budget alerts, Identity and access for pipelines, Amazon S3 and the Glue Data Catalog, Amazon Athena and Amazon Redshift, AWS Glue jobs and Amazon EMR
6. **Streaming basics**: Events, logs and message brokers, Kafka topics, partitions and offsets, Producers, consumers and consumer groups, At-least-once, at-most-once and exactly-once, Event time, processing time and windows
7. **Quality, governance, cost and infrastructure**: Data quality checks, Schema changes and data contracts, Observability, freshness and alerting, Lineage and data catalogues, PII, privacy and access
8. **Portfolio and your first data engineering role**: A portfolio pipeline that stands out, README, diagram and design notes, AWS Certified Data Engineer: Associate, Google Cloud Professional Data Engineer, Microsoft Certified: Fabric Data Engineer Associate

**By the end you can:**

- Explain the data lifecycle from source to dashboard, and choose between batch and streaming, ETL and ELT, and a lake, warehouse or lakehouse for a given problem
- Write analytical SQL with window functions and design a star schema with a clear grain, slowly changing dimensions and medallion layers
- Process data in Parquet with Spark or DuckDB, partitioned so queries read only what they need
- Orchestrate idempotent pipelines in Airflow that retry safely and backfill cleanly, with dbt models that are tested and documented
- Build and run a pipeline on your cloud with its storage, warehouse, processing and streaming services, defined in Terraform and checked in CI
- Show a portfolio pipeline with data quality tests, lineage, PII handling and a cost note, and prepare for your cloud's data engineer certification

</details>

### [Data science](https://www.sefism.com/roadmaps/data-science/)

For students and early-career engineers who want to become data scientists and are lost in long courses with no clear order. By the end you can clean real data, test ideas with statistics and experiments, build and evaluate models, and show it all in a portfolio that answers real questions.

**Choose your focus:** Business data science · Towards ML engineering · Statistics and R  
**Inside:** 10 stages · about 215 hours · 10 AI study prompts · 5 projects

<details><summary>The path (Business data science shown) and what you can do at the end</summary>

1. **Python for data: NumPy and pandas**: Notebooks and a clean environment, NumPy arrays and vectorised maths, R vectors, types and NA, Loading and inspecting a DataFrame, Tibbles and the dplyr verbs
2. **Statistics and probability you actually use**: Describing data: centre and spread, Distributions you will meet, Conditional probability and base rates, Samples, the CLT and standard error, Confidence intervals
3. **SQL for data work**: Aggregate queries with GROUP BY, Joins at the right grain, Window functions, CTEs for readable analysis, Cohort and retention queries
4. **Data cleaning and EDA**: Getting data into a tidy shape, Types, dates and categories, Missing values, Duplicates and keys, Outliers: errors or the story?
5. **Visualisation and storytelling**: Choosing the right chart, Plotting in code, Showing distributions, not only averages, Showing uncertainty, Action titles
6. **Machine learning with scikit-learn**: Framing a supervised learning problem, Splitting the data, Baselines first, Linear and logistic regression, Random forests and gradient boosting
7. **Experiments and A/B testing**: Designing an A/B test, The unit of randomisation, Sample size and power, Analysing the result, Peeking and stopping early
8. **Feature engineering and model evaluation**: Creating useful features, Encoding categories and scaling numbers, Finding data leakage, Confusion matrix, precision and recall, ROC and precision-recall curves
9. **Working with messy real data**: Collecting data from APIs, Scraping responsibly, Finding public and government data, Documenting your data, Sampling and selection bias
10. **Portfolio, Kaggle profile and first role**: Question-driven portfolio projects, The README and the write-up, Making projects reproducible, Using Kaggle well, Data roles and routes into them

**By the end you can:**

- Load, clean, reshape and summarise a messy real dataset in Python with pandas, or in R with the tidyverse, and keep a log of every cleaning decision
- Choose the right statistical test or confidence interval for a question, and explain what the result does and does not mean in plain words
- Design an A/B test with a sample size worked out in advance, check it is healthy, and read the result without peeking or cherry-picking segments
- Build a model with a proper split, baseline, pipeline and cross-validation, choose the metric that matches the decision, and find leakage before it fools you
- Publish two or three question-driven projects with clear write-ups and rerunnable code, and know which first roles to apply for

</details>

### [AI agents and MCP](https://www.sefism.com/roadmaps/ai-agents/)

For developers who can already call a model API and want to build AI agents that hold up in real use, in Python or TypeScript. By the end you can write the agent loop by hand, pick and use a framework with reason, publish an MCP server, and prove your agent works with evals, guardrails and traces.

**Choose your language:** Python · TypeScript  
**Inside:** 10 stages · about 100 hours · 10 AI study prompts · 5 projects

<details><summary>The path (Python shown) and what you can do at the end</summary>

1. **How agents work**: What an agent is, Workflows versus agents, The agent loop, Ground truth from the environment, When not to build an agent
2. **Tool calling from scratch**: Defining tools, The tool call and result round trip, Writing the loop in code, Tool choice and parallel calls, Tool errors the model can recover from
3. **Structured output and validation**: Schemas as contracts, Strict mode and structured outputs, Validating with Pydantic, Validating with Zod, Validate, then retry with the error
4. **Memory and state**: Short-term memory and stateless APIs, Context engineering, Compaction and summaries, Explicit, typed state, Long-term memory
5. **Planning and multi-agent patterns**: Prompt chaining and routing, Parallelisation and voting, Plan and execute, Evaluator and optimiser loops, Orchestrators and workers
6. **Agent frameworks**: Choosing a framework, LangGraph: state, nodes and edges, LangGraph persistence and interrupts, The OpenAI Agents SDK, The Claude Agent SDK
7. **Build and publish an MCP server**: Hosts, clients and servers, Tools, resources and prompts, Transports: stdio and Streamable HTTP, Your first server with the official SDK, Testing with the MCP Inspector
8. **Evals and testing agents**: Tasks, trials and eval sets, Code, model and human graders, Tool selection tests with fake tools, Trajectory and outcome checks, Measuring reliability: pass@k and pass^k
9. **Guardrails, cost and safety**: Prompt injection, The lethal trifecta, Least privilege for tools, Human approval for risky actions, Sandboxing code and commands
10. **Observability and shipping**: Tracing every step, OpenTelemetry GenAI conventions, Running agents as background jobs, Durable execution, Retries and idempotent tools

**By the end you can:**

- Write a tool-calling agent loop from scratch against one provider API, with typed tools, validated output, clear errors and step, time and cost limits
- Add memory and explicit state to an agent, and choose between chaining, routing, orchestrator-workers and handoffs for a given task, including when not to use several agents
- Build the same agent in LangGraph, the OpenAI Agents SDK or the Claude Agent SDK, and explain what each framework adds over your own loop
- Build, test in the Inspector and publish an MCP server on the current stateless specification, with sensible tools, resources and authorisation
- Ship an agent with an eval suite in CI, prompt injection defences, human approval for risky actions and tracing of every step in production

</details>

### [MLOps and LLMOps](https://www.sefism.com/roadmaps/mlops/)

For developers and ML learners who can train a model or call an LLM but have never shipped one and kept it running. By the end you can package, version, track, serve, test, monitor and retrain a model or an LLM feature, and prove it with a monitored service in production.

**Choose your focus:** Classic ML · LLM apps  
**Inside:** 10 stages · about 265 hours · 10 AI study prompts · 5 projects

<details><summary>The path (Classic ML shown) and what you can do at the end</summary>

1. **From notebook to package**: The lifecycle and the tool map, Why notebook code breaks in production, Project layout and pyproject.toml, Dependencies and lockfiles with uv, Config and secrets outside the code
2. **Data and model versioning**: Why Git alone is not enough, DVC: versioning data next to Git, Reproducible stages with dvc.yaml, Validating data before you use it, A frozen evaluation set
3. **Experiment tracking and the model registry**: What to log for every run, MLflow tracking and a shared server, Comparing runs honestly, The model registry and aliases, Signatures and input examples
4. **Pipelines and orchestration**: Splitting work into pipeline steps, DAGs and choosing an orchestrator, Your first orchestrated flow, Idempotent tasks, Schedules, triggers and backfills
5. **Serving: batch, real time and GPUs**: Batch or online serving, A validated model API, Serving frameworks and when to use one, Packaging and deploying the service, Latency percentiles and load testing
6. **CI/CD for ML**: MLOps maturity levels, A CI pipeline for ML code, Quality gates and champion versus challenger, Eval gates for prompts and models, Shadow, canary and A/B releases
7. **Monitoring, drift and retraining**: Monitoring the service, Logging predictions, Types of drift, Detecting drift with statistics, Drift reports with Evidently
8. **LLMOps: prompts, evals, tracing, caching, cost**: Prompts as code, Building an eval set, Metrics and LLM judges, Tracing every call, Caching LLM calls
9. **Fine-tuning pretrained models and GPU serving**: Fine-tuning pretrained models, Prompting, RAG or fine-tuning, LoRA and QLoRA, Preparing fine-tuning data, Running a fine-tune
10. **Capstone: a monitored model in production**: Scope a problem you can run, Architecture and written decisions, Build the loop end to end, A model card, A runbook and an incident drill

**By the end you can:**

- Turn notebook code into a tested, locked and containerised Python project that trains or runs with one command
- Version data, models and prompts so any prediction can be traced back to the exact code, data and configuration that produced it
- Build an orchestrated pipeline that validates data, trains or evaluates, compares with the live version and promotes only on a quality gate
- Serve a model or LLM feature behind an API with sensible latency, batching and cost, and release it with shadow, canary and rollback
- Monitor service health, drift and output quality, trace LLM calls, and decide with evidence when to retrain, re-prompt or fine-tune

</details>

### [Cloud engineering](https://www.sefism.com/roadmaps/cloud-engineer/)

For students and early-career engineers who want to learn one cloud in depth, on AWS, Azure or Google Cloud, and pair each certification with real hands-on work. By the end you can secure an account, build networks, compute, storage and databases, keep costs under control, describe it all as code and show a deployed three-tier app to prove it.

**Choose your cloud:** AWS · Azure · Google Cloud  
**Inside:** 10 stages · about 174 hours · 10 AI study prompts · 5 projects

<details><summary>The path (AWS shown) and what you can do at the end</summary>

1. **Linux and networking you need for cloud**: The Linux shell on a server, SSH keys and remote access, IP addresses, CIDR and subnets, Ports, TCP and UDP, DNS records
2. **Cloud concepts and billing**: IaaS, PaaS and SaaS, The shared responsibility model, Regions and availability zones, AWS accounts and Organizations, Tenants, subscriptions and resource groups
3. **Identity and access**: Protecting the all-powerful account, Multi-factor authentication, Users, groups and roles, Least privilege, Reading and writing IAM policies
4. **Compute: VMs, containers and serverless**: Launching a virtual machine, Sizes, images and startup scripts, Autoscaling groups, Managed containers, Serverless functions
5. **Storage and databases**: Object storage and buckets, Keeping buckets private, Disks, snapshots and storage tiers, Managed relational databases, Managed NoSQL databases
6. **Virtual networks, DNS and load balancers**: Designing a virtual network, Public and private subnets, Routes, internet access and NAT, Security groups and firewall rules, Load balancers and health checks
7. **Monitoring and cost control**: Metrics and alerts, Central logs and audit trails, Tags and labels, Reading your bill, Cost traps and how to avoid them
8. **Infrastructure as code (intro)**: Why infrastructure as code, Your first Terraform configuration, Plan, apply and destroy, State and where to keep it, AWS CloudFormation
9. **Certifications: which, and in what order**: The order that makes sense, AWS Certified Cloud Practitioner, Azure Fundamentals (AZ-900), Cloud Digital Leader, AWS Certified Solutions Architect Associate
10. **Portfolio: a three-tier app deployed with IaC**: Design and diagram the architecture, Build it entirely from code, Secure it end to end, Health checks, alerts and a failure drill, A simple deployment pipeline

**By the end you can:**

- Set up a cloud account safely with MFA, least-privilege access, budgets and alerts, and explain the shared responsibility model in plain words
- Choose between virtual machines, managed containers and serverless functions for a workload, and deploy each one on your cloud
- Design a virtual network with public and private subnets, firewall rules, a load balancer and DNS, and debug why something cannot connect
- Read your bill, find the resources behind it, and cut waste with tags, rightsizing, schedules and teardown
- Pass the first associate-level certification on your cloud and back it with a three-tier app built in infrastructure as code, with a diagram and a cost report

</details>

### [Platform engineering and SRE](https://www.sefism.com/roadmaps/platform-sre/)

For DevOps engineers who already deploy to the cloud and Kubernetes and want the next step, into site reliability or platform engineering. By the end you can set SLOs and alert on them, run an incident and its postmortem, operate Kubernetes and Terraform at scale with GitOps, and build or improve the internal platform other teams ship on.

**Choose your path:** Site reliability · Platform engineering  
**Inside:** 10 stages · about 194 hours · 10 AI study prompts · 5 projects

<details><summary>The path (Site reliability shown) and what you can do at the end</summary>

1. **Reliability basics: SLIs, SLOs and error budgets**: Why 100 per cent is the wrong target, Choosing SLIs users would recognise, Setting SLOs and SLAs, Error budgets and the nines table, Error budget policies
2. **Observability: metrics, logs and traces**: Golden signals, RED and USE, The Prometheus data model, PromQL you use every week, Cardinality and what belongs in metrics, OpenTelemetry and the Collector
3. **Incident response and postmortems**: Alerting on burn rate, Severity levels and incident roles, Mitigate first, then find the cause, Troubleshooting under time pressure, Writing a blameless postmortem
4. **Kubernetes in production**: A Kubernetes troubleshooting flow, Disruption budgets and zone spreading, Requests, limits and QoS classes, Graceful shutdown and zero-downtime deploys, Cluster upgrades and deprecated APIs
5. **Infrastructure as code at scale**: Splitting state by blast radius, Shared modules with versions, Plan on pull request, apply from the pipeline, Policy as code for infrastructure, Drift, imports and the Terraform ecosystem
6. **GitOps and progressive delivery**: What GitOps actually means, Argo CD Applications and sync, App of apps and ApplicationSets, Promoting releases between environments, Secrets in a GitOps world
7. **Internal developer platforms**: Platform as a product, Golden paths, A software catalogue with Backstage, Software templates and docs like code, Cognitive load and team types
8. **Capacity, performance and cost**: Estimation and Little's law, Utilisation, queueing and headroom, Load testing to find the limits, Autoscaling at every layer, Cost allocation and FinOps
9. **Chaos and resilience testing**: Chaos experiments done properly, Fault injection in Kubernetes, Timeouts, retries, backoff and jitter, Circuit breakers and bulkheads, Load shedding and graceful degradation
10. **On-call without burnout**: Rotations and escalation policies, Alert hygiene and actionable pages, Runbooks that work at 3 a.m., Measuring and cutting toil, Handoffs and on-call reviews

**By the end you can:**

- Define SLIs, SLOs and an error budget policy for a real service, and turn them into multiwindow burn-rate alerts that page only when users are hurt
- Debug a production issue from a dashboard to a trace to a log line, using PromQL and OpenTelemetry data you set up yourself
- Run an incident with clear roles, mitigate before diagnosing, and write a blameless postmortem with owned action items
- Operate Kubernetes, Terraform and Argo CD at team scale: disruption budgets, zone spreading, split state, policy as code and progressive delivery
- Design a golden path or internal developer platform with Backstage, and plan capacity, cost, chaos experiments and an on-call rotation people can sustain

</details>

### [Network engineering](https://www.sefism.com/roadmaps/network-engineer/)

For students, IT graduates and support engineers who want to build and run networks, on the enterprise Cisco path, in cloud networking or in network security. By the end you can design and troubleshoot a routed, switched and secured network in a lab, pass the CCNA with understanding rather than memory, automate routine work with Python and Ansible, and walk into a NOC or junior network role ready to be useful.

**Choose your path:** Enterprise (Cisco) · Cloud networking · Network security  
**Inside:** 10 stages · about 180 hours · 10 AI study prompts · 5 projects

<details><summary>The path (Enterprise (Cisco) shown) and what you can do at the end</summary>

1. **How networks work and subnetting**: The OSI and TCP/IP models, TCP, UDP and port numbers, IPv4 addresses, masks and prefixes, Subnetting fast, without a calculator, VLSM and address plans
2. **Switching and VLANs**: How a switch learns and forwards, VLANs and access ports, Trunks, 802.1Q and the native VLAN, Routing between VLANs, Spanning tree
3. **Routing: static, OSPF and BGP**: Reading the routing table, Longest prefix match and administrative distance, Static, default and floating static routes, Single-area OSPF, OSPF network types and the DR election
4. **Your lab and the command line**: Packet Tracer as your first lab, The IOS command line and saving configs, Evidence first: show commands, Ping, extended ping and traceroute, Emulators: GNS3 and Cisco Modeling Labs
5. **Your certification plan**: Which certification first, The CCNA exam and its 2027 refresh, Turning the blueprint into a plan, A study schedule you can keep, Practice exams and weak areas
6. **Network security: ACLs, firewalls and VPNs**: Access control lists, NAT and PAT, Securing device access, Layer 2 attacks and switch protections, Stateful firewalls and zones
7. **Wireless networking**: Wi-Fi standards and generations, Bands, channels and SSIDs, Access points and controllers, Wireless security: WPA2, WPA3 and 802.1X, Troubleshooting Wi-Fi
8. **Network automation and monitoring**: Python for network engineers, Structured data: JSON and YAML, Scripts with Netmiko, APIs, RESTCONF and NETCONF, Ansible playbooks for network devices
9. **Cloud networking**: VPCs, VNets and address plans, Public and private subnets and route tables, Security groups and network ACLs, Internet and NAT gateways, Peering and transit hubs
10. **Your first network role**: What NOC work really looks like, Writing tickets people trust, A troubleshooting method, Changes and maintenance windows, Documentation habits

**By the end you can:**

- Subnet any IPv4 block in your head, plan addresses with VLSM and explain how a packet crosses a network layer by layer
- Build and troubleshoot a multi-VLAN, multi-router lab with trunks, spanning tree, OSPF, static routes and gateway redundancy from the Cisco command line
- Secure a network with ACLs, NAT, hardened device access, Layer 2 protections, firewall zones and an IPsec VPN, and explain every rule you wrote
- Automate backups, checks and simple changes with Python and Ansible, and read monitoring data from SNMP, syslog and flow logs
- Pass the CCNA (and the next certificate for your path) with a lab portfolio to show for it, and handle NOC tickets, escalations and change windows in your first role

</details>

### [AI security](https://www.sefism.com/roadmaps/ai-security/)

For developers and security learners who want to secure LLM applications and AI agents, or to test them as a red-teamer. By the end you can threat model an AI feature, defend it in layers against prompt injection, lock down agents, tools and MCP servers, check the data and model supply chain, test it within clear rules, watch it in production and show all of it in a portfolio.

**Choose your path:** App and agent security · Red-teaming and evaluation  
**Inside:** 9 stages · about 230 hours · 9 AI study prompts · 12 projects

<details><summary>The path (App and agent security shown) and what you can do at the end</summary>

1. **Security foundations for AI builders**: Threat modelling in four questions, Trust boundaries and untrusted input, Least privilege and who is asking, Secrets: keys, tokens and where they live, The web weaknesses AI apps inherit
2. **How LLM apps and agents work, and where they break**: How a request becomes a context window, Instructions and data share one channel, Where retrieval goes wrong, The agent loop as an attack surface, Probabilistic behaviour and what it means for security
3. **Risk maps: the OWASP lists and MITRE ATLAS**: Walking the 2025 LLM Top 10, Old web risks through new doors, The OWASP Top 10 for Agentic Applications, Reading MITRE ATLAS, Two more maps: NIST AI 100-2 and Google SAIF
4. **Prompt injection and layered defences**: Where injected instructions come from, Why no single filter fixes it, Input and content guards, Output guards and safe rendering, Privilege separation and safer agent designs
5. **Agent, tool and MCP security**: Designing tool permissions, The confused deputy, Trusting an MCP server, MCP authorisation: tokens, audience and scopes, Isolating code the agent runs
6. **Data and model supply chain**: Poisoning training and fine-tuning data, Poisoned documents in retrieval, Model files that run code, Provenance, model cards and signing, Keeping an AI bill of materials
7. **Testing: red-teaming and safety evals**: Scope and permission for AI tests, Red-teaming versus evals, A test plan built from the risk list, garak, PyRIT, promptfoo and Inspect by purpose, Scoring results: rules, classifiers and LLM judges
8. **Monitoring and incident response for AI apps**: What to log for every model and tool call, Logs are sensitive data too, Signals worth an alert, Kill switches and feature flags, An AI incident playbook
9. **Career: roles, certifications and a first job**: Where AI security work sits, AI security certifications, honestly, Portfolio: a hardened app and its evidence, Portfolio: an assessment report on your own target, Contributing to open source AI security tools

**By the end you can:**

- Threat model an LLM app or agent: trust boundaries, data flows, tools and the worst a fooled model could do
- Explain each OWASP Top 10 for LLM Applications risk, the agentic risks and MITRE ATLAS techniques in plain words, with the defences that work
- Build layered defences against prompt injection: input and content guards, output guards, privilege separation and human approval
- Secure agents, tools and MCP servers with narrow permissions, proper token handling, sandboxes and egress control
- Check the data and model supply chain: poisoning, unsafe model files, provenance and leakage of data and system prompts
- Test AI systems within written rules of engagement using red-teaming, security evals and tools such as garak, PyRIT, promptfoo and Inspect, and report findings clearly
- Monitor an AI app in production, respond to AI incidents and turn each one into a regression test

</details>

### [AI governance](https://www.sefism.com/roadmaps/ai-governance/)

For engineers, data people and students from law, risk, audit or business who want to work on making AI systems accountable, safe and lawful. By the end you can read the main AI rules, build an AI inventory, check data and models, design human oversight, map a system to the EU AI Act and show a governance portfolio project.

**Choose your background:** Technical · Policy and compliance  
**Inside:** 8 stages · about 114 hours · 8 AI study prompts · 9 projects

<details><summary>The path (Technical shown) and what you can do at the end</summary>

1. **Why AI governance, and the rules**: What AI governance is, and why it is a job now, The EU AI Act: risk tiers and prohibited practices, The EU AI Act timeline, including the 2026 delay, General-purpose AI models under the Act, NIST AI RMF and its Generative AI Profile
2. **AI inventory: know what you run**: What counts as an AI system, Finding shadow AI, Classifying systems and assigning a risk tier, Ownership: every system has a named person, Model registries and the inventory
3. **Data foundation**: Source tracking and provenance, Data lineage, Quality validation, Freshness: data that is too old, Bias screening in data
4. **Data security and access**: Encryption and key management, Anonymisation and pseudonymisation, Role-based access and least privilege, GDPR basics for AI, Implementing data protection in AI systems
5. **Model assurance**: Model cards, Benchmarks and disaggregated evaluation, Fairness testing, Red-teaming, Drift detection and monitoring
6. **Human oversight**: Decision review: in, on or out of the loop, Escalation paths, Override authority and the stop button, Output validation, Accountability mapping
7. **Compliance and audit**: Mapping a system to the EU AI Act, Policy enforcement, Audit trails, Incident reporting, Conformity assessment basics
8. **A career in AI governance**: The roles, honestly, Certifications and when they help, Your portfolio project: inventory and risk assessment, Staying current, The technical route in

**By the end you can:**

- Explain the EU AI Act risk tiers and dated timeline, the NIST AI RMF, ISO/IEC 42001, the OECD principles and the AI policies of Pakistan, India, the UAE and Saudi Arabia, citing official sources
- Build an AI inventory that finds shadow AI, classifies each system, assigns a risk tier and names an owner
- Check the data behind an AI system for source, lineage, quality, freshness, bias and lawful, secure handling
- Assure a model with a model card, disaggregated evaluation, fairness tests, red-teaming and drift monitoring, or assess that evidence as a reviewer
- Design human oversight with clear decision review, escalation, override authority and accountability
- Map a system to its legal obligations, keep audit trails, handle incidents and show a portfolio project to employers

</details>

### [Cloud cost and FinOps](https://www.sefism.com/roadmaps/finops/)

For cloud and DevOps engineers, analysts and students who want to understand, explain and reduce a cloud bill on AWS, Azure or Google Cloud, including the fast-growing AI and GPU part of it. By the end you can read a bill line by line, allocate it to teams, buy commitments safely, cut waste, forecast and catch spikes, and run a monthly cost review that engineers and finance both trust.

**Choose your cloud:** AWS · Azure · Google Cloud  
**Inside:** 9 stages · about 82 hours · 9 AI study prompts · 8 projects

<details><summary>The path (AWS shown) and what you can do at the end</summary>

1. **How cloud billing works**: What you are billed for: time, quantity and requests, Accounts, AWS Organizations and consolidated billing, Billing accounts, billing profiles and subscriptions, Cloud Billing accounts and projects, List, discounted and effective cost
2. **Reading the bill and tagging**: Cost Explorer: grouping and filtering, Cost analysis in Microsoft Cost Management, Cloud Billing reports, Data Exports and CUR 2.0, Cost Management exports
3. **Visibility and allocation: showback, chargeback and unit costs**: Allocate by structure first, tags second, Splitting shared costs, Cost Categories and split charges, Cost allocation rules, Allocation with projects, labels and BigQuery
4. **Rate optimisation: commitments and spot**: How commitment discounts work, Coverage, utilisation and break-even, Savings Plans and Reserved Instances, Reservations, savings plans and Azure Hybrid Benefit, Committed use and sustained use discounts
5. **Usage optimisation: rightsizing, waste, storage, data transfer and Kubernetes**: Rightsizing from real metrics, Compute Optimizer and Cost Optimization Hub, Azure Advisor cost recommendations, Recommender and the FinOps hub, Idle and orphaned resources
6. **Forecasting, budgets and anomaly alerts**: Forecasting: trend and driver-based, AWS Budgets and budget actions, Azure budgets and alerts, Google Cloud budgets and alerts, AWS Cost Anomaly Detection
7. **AI and GPU spend**: How AI APIs charge: tokens in and out, Caching and batch discounts, The cheapest model that passes, Amazon Bedrock pricing tiers, Microsoft Foundry deployment types and PTUs
8. **The FinOps Framework and the FOCUS billing spec**: The six FinOps principles, Inform, Optimize, Operate, Domains and capabilities, Who takes part: the personas, Crawl, walk, run
9. **Working with finance and a FinOps career**: Speaking finance: opex, accruals and cost centres, Invoices and month-end close, Running a monthly cost review, Getting engineers to act, FinOps roles and where they sit

**By the end you can:**

- Explain how your cloud charges, read a bill and a detailed billing export, and answer "what did this team spend and why" with a query
- Write and enforce a tagging policy, allocate shared costs fairly, and report unit costs such as cost per customer or per request
- Choose between reservations, savings plans, committed use discounts and spot capacity, and size a commitment from coverage and utilisation
- Find and fix waste: rightsizing, idle resources, storage tiers, data transfer and Kubernetes cost with OpenCost
- Forecast spend, set budgets and anomaly alerts that reach the right owner, and investigate a spike to its root cause
- Estimate and control AI spend: tokens, caching, batch, provisioned throughput and GPU capacity
- Use the FinOps Framework and the FOCUS billing format to talk to finance, and run a monthly cost review end to end

</details>

## Career

_Get hired, get seen and grow._

### [Job search](https://www.sefism.com/roadmaps/job-search/)

For students, graduates and working engineers who are ready to look for a software job and want a plan instead of mass applying. By the end you have a sharp one-page resume, proof of work that backs it up, a steady application rhythm with referrals, rehearsed answers for every round and the words to negotiate an offer.

**Inside:** 7 stages · about 146 hours · 7 AI study prompts · 3 projects

<details><summary>The path and what you can do at the end</summary>

1. **Know your target**: Role titles and your honest level, Your constraints, written down first, Reading real job descriptions, Marking your skill gaps honestly, A tiered company list
2. **Your resume**: How resumes are screened, One page, single column, PDF, Bullets that show results with numbers, Finding numbers when you think you have none, Projects with stack, scale and links
3. **Proof of work**: What proof of work means, Choosing and pinning the right projects, READMEs a reviewer can skim, A live demo, Commit history and repository hygiene
4. **Where and how to apply**: Job boards for your market, A tracker before the first application, Referrals, Short messages to hiring managers, A weekly application rhythm
5. **Coding and system design rounds**: Company rounds and what they score, Coding problems by pattern, A repeatable approach: restate, clarify, brute force, improve, Thinking out loud, Edge cases and testing your own code
6. **Behavioural rounds and your questions**: The STAR structure, A story bank from your own work, Tell me about yourself, Strengths and weakness, Stress, pressure and gaps
7. **Offers, pay and a strong start**: What is in an offer, Vesting and total compensation, Comparing offers against the market, Negotiation principles and leverage, Making a counter-offer

**By the end you can:**

- Write a one-page resume with results-first bullets and tailor it to a real job description in under 30 minutes
- Run a tracked weekly search that mixes applications, referrals and short messages to hiring managers
- Solve medium coding problems out loud in 45 minutes and answer the hard behavioural questions with real stories
- Compare offers by total compensation and negotiate politely with a researched counter

</details>

### [LinkedIn and personal branding](https://www.sefism.com/roadmaps/personal-branding/)

For students and engineers who want recruiters, peers and future teammates to find them for the right reasons, without turning into an influencer. By the end you have a clear niche, a profile that works as a landing page, a steady rhythm of useful posts and a network built on real conversations.

**Inside:** 6 stages · about 70 hours · 5 AI study prompts · 1 project

<details><summary>The path and what you can do at the end</summary>

1. **Your niche and story**: Real branding versus influencer habits, Proof of work over proof of authority, What you want to be known for, Your audience, Your positioning statement
2. **Your profile as a landing page**: Headline, Banner with offer, audience and call to action, About section, Experience as stories with results, Featured section and profile link
3. **Write posts people read**: One post, one topic, one goal, Hooks in the first three lines, Writing like you talk, Short paragraphs and simple words, An editing pass before you post
4. **A consistent posting rhythm**: A weekly minimum, Content pillars and post types, A swipe file, Learning in public, Batching and scheduling
5. **Grow your network through comments and relationships**: Thoughtful comments, Relationships in your niche, Connection requests with context, Helping first, From comments to conversations
6. **Measure and stay credible**: Numbers worth tracking, Monthly post review, Quality over volume, Using AI without losing your voice, Paid promotion

**By the end you can:**

- State what you want to be known for in one sentence, backed by real proof of work
- Turn your LinkedIn profile into a landing page a stranger understands in five seconds on a phone
- Write posts with a strong hook, one topic and one goal, and publish at least 3 a week
- Grow relationships in your niche through thoughtful comments and specific outreach
- Review your numbers monthly and decide what to keep, drop or improve

</details>

### [Open source](https://www.sefism.com/roadmaps/open-source/)

For students and engineers who can already build small programs and want to contribute to real open source projects, from a first pull request to a mentored programme. By the end you work confidently in someone else's codebase, have merged pull requests you can point to, and can run a small project of your own.

**Inside:** 6 stages · about 158 hours · 6 AI study prompts · 6 projects

<details><summary>The path and what you can do at the end</summary>

1. **How open source works**: Why people and companies contribute, What an open source licence does, Permissive and copyleft licences, Maintainers and project governance, Contributing guides and codes of conduct
2. **Git and GitHub for contributors**: Everyday commands: status, diff, stash, log, Forks, origin and upstream, Feature branches, Commit messages and Conventional Commits, Keeping a branch up to date with rebase
3. **Your first merged pull request**: Finding beginner-friendly issues, Claiming an issue the right way, Running a project locally, Documentation and test contributions, Opening a pull request
4. **Becoming a regular on one project**: Choosing one project to stay with, Reading a large codebase, Project discussions and channels, Issue triage, Reproducing bugs with a minimal example
5. **Mentored programmes**: GSoC, Outreachy and LFX Mentorship, Programme timelines and eligibility, Choosing an organisation and project idea, Contributing before you apply, Writing a proposal with milestones
6. **Maintaining your own project**: README and quick start, Choosing a licence, Contributing guide and code of conduct, CI with GitHub Actions, Issue and pull request templates

**By the end you can:**

- Fork, branch, rebase and open a clean pull request that follows a project's contributing guide
- Get at least three pull requests merged into a project you did not start
- Triage issues, review other people's pull requests and take part in project discussions as a regular
- Write a mentored programme proposal with weekly milestones, backed by merged contributions
- Maintain a public repository with a README, licence, CI, issue templates and tagged releases

</details>

### [Mid-level to senior](https://www.sefism.com/roadmaps/career-growth/)

For engineers with a few years of experience who ship reliably and want the scope, ownership and influence of a senior role. By the end you have a written bar for the next level, own problems nobody else did, turn debates into documented decisions, grow the people around you and have the evidence to show it.

**Inside:** 6 stages · about 145 hours · 6 AI study prompts

<details><summary>The path and what you can do at the end</summary>

1. **Seniority as scope, with a clear bar**: Seniority as scope, not years, Handling ambiguity, Impact over output, Your company's level framework, The gap to the next level
2. **Ownership and leverage**: What ownership means, Leverage: impact per hour, Finding unowned problems, Choosing the problem and saying no, Measuring before and after
3. **Own the design: write to decide**: What a design doc is for, Goals and non-goals, Trade-off analysis, One-way and two-way doors, Estimates as ranges, not promises
4. **Multiply the people around you**: Becoming a force multiplier, Code reviews that teach, Coding standards that end style debates, Using design principles in review comments, Mentoring a less experienced engineer
5. **Visibility without politics**: Keeping a brag document, Regular updates to your manager, Writing up incidents and outcomes, Asking for peer feedback, Sharing work beyond your team
6. **Influence and choosing your direction**: Persuasion through writing and reasoning, Talking one to one before the meeting, Building trust across teams, Disagree, then commit, Deep, broad or leadership

**By the end you can:**

- Get the expectations for the next level from your manager in writing and review progress against them monthly
- Own an unowned problem end to end and show the before and after with numbers
- Write design docs and decision records that turn technical debates into decisions
- Raise your team's output through reviews, mentoring and tooling, not only your own tickets
- Keep a brag document and regular updates so your manager and peers can describe your impact

</details>

### [Staff and leadership](https://www.sefism.com/roadmaps/leadership/)

For senior engineers who already own designs and influence their team, and want the next step: staff engineer, engineering manager, or an honest trial of both. By the end you own architecture across teams, lead projects and incidents, influence the wider organisation, and have evidence for the path you choose.

**Choose your path:** Staff engineer · Engineering manager · Not sure yet  
**Inside:** 5 stages · about 180 hours · 4 AI study prompts

<details><summary>The path (Not sure yet shown) and what you can do at the end</summary>

1. **Owning architecture across teams**: Service and data ownership boundaries, Trade-off analysis across teams, Build versus buy, Failure modes and blast radius, SLOs and error budgets
2. **Leading projects and incidents**: A one-page project brief, Shaping and cutting scope, Milestones and estimates as ranges, Risks and cross-team dependencies, Weekly status that surfaces trouble
3. **Communication and influence across the organisation**: Conclusion first, Writing for directors and product, One-page proposals and strategy documents, Stakeholder mapping and decision roles, Aligning teams without authority
4. **Try staff-shaped work**: What a staff engineer actually does, Staff archetypes, Scope across teams, Choosing work that matters, Glue work, made visible
5. **Try the manager side**: What the manager job really is, One-on-ones that belong to the report, Feedback, often and specific, Coaching instead of answering, Delegation

**By the end you can:**

- Own architecture decisions that span several teams, recorded so every team can find the reasoning
- Lead a multi-team project from scope to launch, and run an incident through to a blameless postmortem
- Write proposals and updates for directors and other teams that get decisions made
- Do the core work of your path for a quarter: strategy and sponsorship as staff, or one-on-ones, feedback and hiring as a manager
- Choose between the staff and manager paths with evidence from doing the work, knowing you can switch later

</details>

### [Your first tech job](https://www.sefism.com/roadmaps/first-job/)

For students and graduates who have accepted, or just started, their first software job and want to do well in it rather than just survive. By the end you can find your way around a new codebase and team, ship reviewed pull requests safely, keep your manager informed, look after yourself and walk into your first review and raise conversation with evidence.

**Inside:** 8 stages · about 74 hours · 8 AI study prompts · 4 projects

<details><summary>The path and what you can do at the end</summary>

1. **Before day one**: Reading your contract before you sign, IP, non-compete, side work and bond clauses, Spotting fake offers and joining fees, Learning about the company, Paperwork, accounts and security basics
2. **The first two weeks**: Agreeing your onboarding plan, Getting your development environment working, Reading an unfamiliar codebase, Following one feature end to end, Asking good questions, at the right time
3. **Working with your team**: Standups that help the team, Tickets and acceptance criteria, Giving honest estimates, Sprint planning, reviews and retrospectives, Written, low-context updates
4. **Your first pull requests**: Keeping pull requests small, Descriptions and self-review, Testing your change and passing CI, Receiving code review without taking it personally, Reviewing other people's code
5. **Communication and visibility**: Short weekly status updates, Raising blockers and risks early, Running useful one-on-ones, Starting your work log, Asking for and receiving feedback
6. **Productivity and learning on the job**: Knowing what matters most this week, Protecting focus time, A routine for getting unstuck, Using AI assistants within company policy, Owning what an AI assistant writes
7. **Workplace basics**: Getting through probation, How performance reviews work, Payslips, leave and benefits, Notice periods and leaving well, Workplace rights and reporting harassment
8. **Your first year plan**: Setting goals with your manager, Reading your career ladder, When and how to ask for more responsibility, Your first raise conversation, Mentors and your network inside the company

**By the end you can:**

- Read your contract, spot fake offers and arrive on day one with accounts secured and questions ready
- Get a working setup and merge a first small change within your first two weeks, with notes you can reuse
- Open small, well-described pull requests, take review well and review teammates' code with useful comments
- Send short weekly updates, raise blockers early and run your own one-on-ones with a list
- Keep a work log all year and agree written goals, so your probation, first review and raise conversation rest on evidence

</details>

### [Masters and scholarships abroad](https://www.sefism.com/roadmaps/higher-studies/)

For CS and engineering students and graduates anywhere who are thinking about a masters or PhD abroad and want a plan instead of rumours from agents and group chats. By the end you have a clear reason and budget, a shortlist of programmes that fit, a funding plan, test scores, strong documents, a visa file built from official pages and a plan for your time there.

**Choose your destination:** Europe · United States · United Kingdom · Canada and Australia · East Asia  
**Inside:** 8 stages · about 150 hours · 8 AI study prompts · 4 projects

<details><summary>The path (Europe shown) and what you can do at the end</summary>

1. **Decide whether, why and what**: Your real reason for going, Masters, PhD or working first, Taught or research degree, The full cost, not just tuition, Return on investment, honestly
2. **Your 12 to 18 month plan**: Intakes and application cycles, Planning backwards from the deadline, The cost of applying, Auditing your profile honestly, Getting research experience
3. **Choose programmes and supervisors**: Using rankings carefully, Reading a curriculum, Finding research groups, Where graduates end up, City and cost of living
4. **Funding and scholarships**: The kinds of funding, Fully funded scholarships, realistically, Assistantships and funded research degrees, University scholarships and fee waivers, Family money and education loans
5. **English tests and the GRE**: Which English test to take, IELTS Academic, TOEFL iBT, PTE Academic and the Duolingo English Test, English test waivers
6. **Documents, applications and offers**: A statement of purpose that is specific, Tailoring for each programme, A research proposal for PhD applications, An academic CV, Recommendation letters and how to ask
7. **Visa, money and pre-departure**: Proof of funds, German national visa and blocked account, The I-20 and F-1 visa, The CAS and UK Student visa, Canadian study permit
8. **Making the degree count**: The first weeks, Grades, thesis and supervisor, Working within your visa rules, Internships and research experience, Building a network

**By the end you can:**

- Decide between a taught masters, a research masters, a PhD or working first, with the full cost and a realistic return written down
- Build a 12 to 18 month plan and a tiered shortlist of programmes chosen on curriculum, research fit, outcomes and total cost
- Apply for the scholarships and assistantships that fit your profile and destination, and avoid funding and agent scams
- Write a specific statement of purpose, an academic CV and, for research degrees, a short proposal, and secure strong recommendation letters
- Prepare a visa file from official government pages and arrive knowing the work rules and post-study options where you study

</details>

### [Switch into tech](https://www.sefism.com/roadmaps/career-switch/)

For people moving into tech from a non-CS degree, another career or self-study, who want a realistic plan rather than a crash course. By the end you have a target role that uses your background, a learning plan that fits your life, proof a stranger can check, a clear story and a list of real doors to knock on.

**Choose your starting point:** A non-CS degree · Another career · Self-taught, no degree  
**Inside:** 8 stages · about 133 hours · 8 AI study prompts · 4 projects

<details><summary>The path (A non-CS degree shown) and what you can do at the end</summary>

1. **An honest reality check**: How long a switch really takes, What the entry-level market is like now, What a switch costs, Why some switches stall, Where a degree still matters
2. **A target role that fits your background**: The main entry points into tech, Auditing your transferable skills, Mapping your background to roles, Using your degree, Using your work experience
3. **Money, risk and the people around you**: Your runway, Keeping income while you switch, Expecting a pay reset, Checkpoints and a plan B, Family expectations
4. **A learning plan that fits your life**: Hours per week, honestly, One curriculum, not ten, Free versus paid learning, Bootcamps judged honestly, Red flags: income-share deals and job promises
5. **Proof without a CS degree**: Proof over credentials, A project from your old field, Scoping so you finish, A first open source contribution, Writing and learning in public
6. **Telling your story**: Your switch in one sentence, A resume for a career changer, Reframing your past experience, LinkedIn headline and About section, Answering "why did you switch?"
7. **Getting in the door**: Moving internally at your current employer, Apprenticeships and trainee roles, Internships and graduate programmes for switchers, Returnships after a career break, Freelance or volunteer work first
8. **Your first year after switching**: Your first weeks as a switcher, Handling impostor feelings, Asking for help well, Recording your wins, Using your background at work

**By the end you can:**

- Explain honestly how long your switch will take, what it will cost and what could make it stall
- Choose a first target role that uses your degree or experience, backed by conversations and real postings
- Run a weekly learning plan around work, study or family, and judge any bootcamp, certificate or degree before paying
- Show two or three pieces of proof built from problems in your old field, and tell your switch in one clear sentence
- Pursue the routes that suit career changers: internal moves, apprenticeships, internships, freelance work and referrals

</details>

### [Tech roles beyond coding](https://www.sefism.com/roadmaps/non-coding-roles/)

For students and early-career people who like technology but want a role where code is not the main output: product management, business analysis, technical writing or developer relations. By the end you understand the landscape, have the technical literacy these roles need, can do the core work of your chosen role, and have public work samples and a realistic plan to get your first role.

**Choose your role:** Product manager · Technical writer · Developer relations · Business analyst  
**Inside:** 7 stages · about 173 hours · 7 AI study prompts · 6 projects

<details><summary>The path (Product manager shown) and what you can do at the end</summary>

1. **The landscape of non-coding tech roles**: What "beyond coding" really means, Product manager: deciding what gets built and why, Technical writer: making products usable through docs, Developer relations: helping outside developers succeed, Business analyst: turning needs into clear requirements
2. **Technical literacy**: How software is built: the lifecycle, Agile, sprints, tickets and boards, Clients, servers and how the web works, HTTP, APIs and status codes, Reading JSON and API responses
3. **Discovery, prioritisation and specs**: Product discovery and user research, Framing the problem and the product risks, Prioritisation frameworks, used critically, Writing PRDs and specs, Roadmaps that communicate direction
4. **Metrics, experiments and stakeholders**: Metrics: north star, inputs and guardrails, Experiments and A/B tests, Stakeholder management, Trade-offs and saying no, Launches and go to market
5. **Your portfolio**: A portfolio as evidence, Writing up your work as case studies, Learning in public, Product teardowns, A full discovery case study
6. **Breaking in**: Internal transfers from engineering, support or QA, Bridge roles and first jobs, Finding roles and reading titles, Hiring exercises: cases, writing tests and content tasks, Informational conversations and referrals
7. **Growing in the role**: Your first 90 days, Influence without authority, Making your impact visible, Staying technical, Career paths: senior, lead or manager

**By the end you can:**

- Explain what product managers, business analysts, technical writers and developer advocates do day to day, and how they differ from project managers, solutions engineers and customer success
- Read an API response, a pull request, a JSON payload and a simple SQL query well enough to ask engineers precise questions
- Do the core work of your chosen role: a tested spec and prioritised plan, a requirements package with process models, a structured and reviewed docs set, or a tutorial, sample app and feedback report
- Publish three strong work samples and run a focused search through internal moves, bridge roles and targeted applications, while spotting scams

</details>

### [Layoffs and AI](https://www.sefism.com/roadmaps/layoffs-ai/)

For students, junior and experienced engineers worried about layoffs and what AI means for their jobs, and for anyone who has just been laid off. By the end you can read the evidence calmly, see your own risk, make yourself harder to cut, use AI to raise your value, build a safety net, and handle a layoff and the search after it with a plan.

**Inside:** 7 stages · about 115 hours · 7 AI study prompts

<details><summary>The path and what you can do at the end</summary>

1. **What AI is really doing to tech jobs**: The numbers since 2022, Why companies really cut jobs, When "AI" is the reason, and when it is the story, The junior squeeze: fewer doors, not mass firing, AI changes tasks before it removes jobs
2. **Read the signals and your own exposure**: How layoff lists are actually made, Warning signs at company level, Warning signs on your team and for you, Audit your own exposure, Cost centres, profit centres and location
3. **Be hard to cut at work**: Work close to money and customers, Own outcomes, not tickets, Make your impact easy to see, Relationships beyond your manager, Know the business, not only the code
4. **Work with AI so it raises your value**: Use AI on real work, inside the rules, Measure where AI actually helps you, Keep the skills AI cannot replace sharp, Move towards work that builds with AI, Depth in one area, range around it
5. **Career insurance before you need it**: An emergency fund in months, not money, Keep fixed costs low and debt small, A CV and profile that are always ready, Keep your network warm, Test the market once a year
6. **If you are laid off: the first two weeks**: In the meeting itself, Read the severance agreement before you sign, Add up what you are owed, Know the basic rules where you work, On a work visa, start the clock on day one
7. **Bounce back: the search after a layoff**: Explain the layoff in two sentences, Run the search as a weekly pipeline, Use your network and referrals, Close the gap the market is asking for, Bridge income: contract and freelance work

**By the end you can:**

- Explain what is really driving tech layoffs and what the evidence says about AI, without hype or panic
- Score your own exposure and spot the warning signs at company, team and personal level
- Move your work closer to revenue and make your impact visible to the people who decide
- Use AI tools daily on real work while keeping the judgement skills they cannot replace
- Build career insurance: an emergency fund, a ready CV, a warm network and a yearly market check
- Handle a layoff step by step: severance, what you are owed, local rules, visa deadlines and documents
- Run a job search after a layoff as a weekly pipeline and land somewhere more stable

</details>

### [Forward deployed and solutions engineering](https://www.sefism.com/roadmaps/forward-deployed/)

For software engineers and students who like people and messy real problems as much as code, and want a customer-facing engineering role: forward deployed engineer, solutions engineer or sales engineer. By the end you can run discovery, integrate with a customer's systems, prototype and demo fast, deploy AI on real customer data, write for non-engineers and plan a realistic way into the role.

**Choose your role:** Forward deployed engineer · Solutions engineer · Sales engineer  
**Inside:** 10 stages · about 165 hours · 10 AI study prompts · 5 projects

<details><summary>The path (Forward deployed engineer shown) and what you can do at the end</summary>

1. **The roles compared**: What a forward deployed engineer does, What a solutions engineer does, What a sales engineer does, Comparing timing, output and pressure, Why demand grew with AI
2. **Core engineering you still need**: One language you are fast in, SQL on someone else's data, HTTP, REST and reading a failed request, Git and code review in a customer's repository, Cloud basics: deploy, secrets, identity and networks
3. **Discovery and the customer's problem**: What discovery is for, A discovery question bank, Finding the business issue and its cost, Mapping the people who decide, Watching the real workflow
4. **Integrations, APIs and data plumbing**: Authentication for integrations, Webhooks and events, Rate limits, retries and idempotency, Data mapping and moving data, Single sign-on and user provisioning
5. **Fast prototypes and demos**: Rapid prototypes, Proofs of concept, Pilots and first users, Structuring a demo, A demo environment that does not break
6. **Writing and presenting to non-engineers**: Answer first, Solution design documents, Weekly customer updates, Whiteboarding an architecture live, Handling objections and hard questions
7. **AI deployment at a customer**: Retrieval on customer data, Agents, tools and workflows, MCP servers for customer systems, Evaluations from real cases, Guardrails, privacy and prompt injection
8. **Travel, on-site work and pressure**: Working as a guest with keys, Incidents with the customer watching, Scope creep and saying no with options, Travel and a pace you can keep, Embedded in a customer team
9. **Getting into the role**: Reading postings for the real signals, A deployment case study, Internal moves and bridge roles, What hiring loops test, Practising discovery and demos out loud
10. **Growth paths**: Feeding the field back to product, The senior specialist track, Moving back to product engineering, Moving into product management, Leading a field team

**By the end you can:**

- Explain how forward deployed, solutions and sales engineering differ in timing, output, coding and pressure, and read any posting to see which job it really is
- Run a discovery conversation that uncovers the business problem, the people involved, the data and written success criteria
- Build a working integration with authentication, webhooks, retries and data mapping, and check it against a go-live checklist
- Prototype and demo a solution on realistic data, including a RAG or agent workflow with evaluations and guardrails
- Publish a deployment case study, practise discovery and demos out loud, and plan a route in through postings, internal moves or bridge roles

</details>

### [Tech jobs abroad](https://www.sefism.com/roadmaps/work-abroad/)

For students, graduates and working engineers who want to relocate for a tech job in the Gulf, Germany and the EU, the UK and Ireland, or East Asia. By the end you can decide whether and where to move with real numbers, read the visa rules from official pages, get your documents attested, present a profile employers abroad shortlist, find employers that sponsor, compare offers and settle in safely.

**Choose your destination:** Gulf · Germany and the EU · UK and Ireland · East Asia  
**Inside:** 7 stages · about 62 hours · 7 AI study prompts · 5 projects

<details><summary>The path (Gulf shown) and what you can do at the end</summary>

1. **Decide if, and where**: Your reason to move, Net gain, not the gross salary, Family, partner and the life around the job, Why most routes want experience first, Nationals first: Emiratisation, Nitaqat and Qatarization
2. **Visas and work permits**: Employer-sponsored and job-seeker routes, Official sources, dated, UAE: work permit and employment visa, UAE Golden Visa basics, Saudi Arabia: work visa, iqama and Premium Residency
3. **Degrees, attestation and documents**: Why your degree must be recognised, Pakistan: HEC, IBCC and the Foreign Office, India, Bangladesh and other countries, Apostille or embassy legalisation, The Gulf attestation chain
4. **A profile employers abroad will shortlist**: Explain your context, do not assume it, The visa status line, CV norms in the Gulf, CV norms in Germany and the EU, CV norms in the UK and Ireland
5. **Find employers who hire from abroad**: Who actually sponsors, Where to search: the Gulf, Where to search: Germany and the EU, Where to search: the UK and Ireland, Where to search: Japan, Singapore and Korea
6. **The offer and the move**: Comparing offers properly, Reading a Gulf package, Contract terms that matter, Negotiating a relocation package, Negotiating salary in a new market
7. **Your first 90 days**: Residence ID in the Gulf, Registration and residence permit in Germany, eVisa, IRP and the first registrations, Residence cards in Japan, Singapore and Korea, Finding housing without getting scammed

**By the end you can:**

- Decide whether moving beats a remote job from home, and pick a destination on net savings, family rights and your experience level
- Explain the main work routes for your destination from official pages, with dated salary thresholds and conditions
- Get your degree and documents attested, apostilled or recognised in the order your destination needs
- Present a CV and LinkedIn profile that fit local norms and answer the visa question up front
- Build a list of employers with evidence that they sponsor, and recognise job and visa scams before they cost you
- Compare offers on what you keep, read the contract and relocation terms, and time your notice and visa without gaps
- Finish registration, find housing safely and protect yourself with savings and a plan for your next permit

</details>

## Earn independently

_Freelance, work remotely or sell what you build._

### [Freelancing](https://www.sefism.com/roadmaps/freelancing/)

For students and early-career engineers who want to earn from their skills with paying clients on Upwork, on Fiverr or directly through LinkedIn and referrals. By the end you have one clear service with proof behind it, a storefront where clients find you, the habits to price, scope, deliver and get paid safely, and a plan to turn first clients into steady work.

**Choose your platform:** Upwork · Fiverr · Direct clients  
**Inside:** 8 stages · about 81 hours · 8 AI study prompts · 4 projects

<details><summary>The path (Upwork shown) and what you can do at the end</summary>

1. **A service you can sell**: Skills you can deliver today, Selling an outcome, not a skill, Choosing a niche narrow enough to be found, Checking demand with real listings, One service with a defined scope
2. **Proof without reviews**: Three pieces that match your service, Sample projects to fill the gaps, Writing short case studies, A simple portfolio page, Honest testimonials without paid clients
3. **Your storefront**: Upwork title and overview, A 100 percent complete profile, One profile since Specialized Profiles ended, Portfolio items that match job posts, Connects and what they cost
4. **Pricing, scope and agreements**: Hourly, fixed price and packages, Your rate floor, Pricing in the Upwork service fee, Pricing with the Fiverr 80 percent share, Payment costs and deposits for direct work
5. **Landing your first clients**: Choosing which job posts to apply to, A proposal clients read past the first lines, A Connects and proposal routine, Invites, interviews and contract offers, Getting the first orders on Fiverr
6. **Delivering and earning reviews**: A clear kickoff, Regular status updates, Working across time zones, Handling revision rounds, Submitting work and tracking time on Upwork
7. **Getting paid, records and safety**: Your payout route, Payment options differ by country, Currency conversion costs, Keeping income records, Tax basics: check your local rules
8. **Growing your practice**: Repeat clients, Retainers and ongoing work, Raising your rates, Rising Talent and Top Rated, Seller levels

**By the end you can:**

- Define one sellable service for a specific kind of client, backed by three portfolio pieces written up as case studies
- Set up a complete Upwork profile, a Fiverr Gig with clear packages, or a LinkedIn and portfolio presence that brings enquiries
- Price with fees and tax included, write a scope and agreement before work starts, and handle revisions and change requests calmly
- Get paid through the right rails for your country, keep income records, and recognise the scams and policy breaks that cost freelancers their earnings or accounts

</details>

### [Remote jobs](https://www.sefism.com/roadmaps/remote-jobs/)

For students, graduates and working engineers who want to work for a company in another country without moving, as an employee through an employer of record or as a long-term contractor. By the end you can tell which remote roles you are actually eligible for, reach them through the right channels, get through an async hiring process, spot a scam before it costs you, and get paid and grow once you are in.

**Choose your work type:** Full-time role · Contract  
**Inside:** 8 stages · about 66 hours · 8 AI study prompts · 4 projects

<details><summary>The path (Full-time role shown) and what you can do at the end</summary>

1. **Are you ready for remote?**: How remote hiring differs from local hiring, The skills bar for your level, Written English that works at a distance, Async habits, Time zone overlap you can actually give
2. **What "remote" really means in a listing**: Remote-first, remote-friendly and hybrid, Country restrictions and the legal entity behind them, Work authorisation questions, Time zone requirements, Employee, contractor or agency: reading the type
3. **Where to look**: Remote job boards, Startup platforms, LinkedIn with remote filters, Company careers pages and remote-friendly lists, Vetted talent networks
4. **A remote-ready profile, resume and portfolio**: The header: location, time zone and arrangement, Bullets that prove remote habits, A portfolio that stands in for the office, Writing samples, LinkedIn set up for remote
5. **Applying and the remote hiring process**: The usual remote hiring loop, Async take-home tasks, Paid trials, Video rounds that go smoothly, Scheduling across time zones
6. **Spotting scams and protecting yourself**: Fake job offers, Chat-only interviews, Cheque and equipment scams, Paying for training, placement or tools, Task scams
7. **Employment models, contracts and getting paid**: The four ways you can be engaged, Employer of record, explained, Reading an EOR offer: pay, benefits and leave, Notice periods, probation and ending the job, Contract terms you must read
8. **Thriving once hired, and growing**: Protecting your overlap hours, Written updates people actually read, Visibility without being in the room, Meetings across time zones, Security of company devices and data

**By the end you can:**

- Judge honestly whether your skills, written English and working hours are ready for a remote team, and fix the gaps first
- Read any remote listing and say within a minute whether its country, time zone and legal entity rules let you apply
- Run a focused search across remote job boards, startup platforms, company careers pages and vetted talent networks
- Present a profile, resume and portfolio that prove you can work async, and handle take-home tasks, paid trials and video rounds across time zones
- Understand employer of record, direct contractor and agency arrangements, read a contract, and get paid across borders with realistic fees and tax awareness
- Recognise fake job offers, cheque, equipment and training-fee scams, and keep your identity documents safe

</details>

### [Automation for clients](https://www.sefism.com/roadmaps/automation/)

For students and early-career engineers who want to build workflow automations that real businesses pay for, using n8n, Make or Zapier. By the end you can connect apps and APIs, shape data, handle failures, add AI steps safely, protect client data, and scope, price and hand over the work.

**Choose your tool:** n8n · Make · Zapier  
**Inside:** 8 stages · about 147 hours · 8 AI study prompts · 3 projects

<details><summary>The path (n8n shown) and what you can do at the end</summary>

1. **How automation works**: Triggers, actions and what to automate, JSON and data types, Data mapping between steps, HTTP requests, methods and status codes, REST APIs and reading API documentation
2. **n8n in depth**: Nodes, connections and items, Triggers: webhook, schedule, app and manual, Expressions and built-in data, Credentials, The Code node
3. **Shaping data and logic**: Lists, loops and batches, Branches and merging data, Dates and time zones, Cleaning and parsing text, Lookups, search steps and sheets as a database
4. **Errors, retries and monitoring**: Why workflows fail, Retries and backoff, Error handling in n8n, Error handlers in Make, Error handling in Zapier
5. **AI steps in workflows**: What an LLM step does, Prompts for workflows, Structured output and validation, AI nodes and the AI Agent in n8n, AI modules and AI Agents in Make
6. **Common client workflows**: Lead capture to CRM, Email parsing and inbox triage, Document and invoice parsing, Invoicing and payment follow-up, Scheduled reports
7. **Data privacy and security**: Least-privilege credentials, Client-owned accounts, Handling secrets, Personal data and privacy law basics, Data minimisation and retention
8. **Finding clients and selling the work**: Choosing a niche and an offer, Finding clients, Discovery calls and process mapping, Scoping and proposals, Pricing by value

**By the end you can:**

- Explain triggers, actions, JSON, REST APIs, webhooks, API keys, OAuth and rate limits well enough to connect any app with a documented API
- Build, test and monitor multi-step workflows in your chosen tool, with retries, error alerts and no duplicate records
- Add AI steps that return structured, validated output, with a human check and a cost estimate before anything reaches a customer
- Deliver three common client workflows with least-privilege credentials, client-owned accounts and a written handover
- Scope a job from a discovery call, price it by the value it creates and offer a maintenance retainer

</details>

### [Build and sell your own product](https://www.sefism.com/roadmaps/indie-products/)

For students and early-career engineers who want to build a small product of their own and sell it: a SaaS, a digital product such as a template or starter kit, or a mobile app. By the end you have validated a real problem, shipped a first version, set up a way to get paid that works in your country, launched it in the right places and know from your numbers whether to keep going.

**Choose your product:** SaaS · Digital products · Mobile app  
**Inside:** 8 stages · about 175 hours · 8 AI study prompts · 5 projects

<details><summary>The path (SaaS shown) and what you can do at the end</summary>

1. **Find a problem worth solving**: Start from problems, not ideas, Pick one customer you can reach, What you know that others do not, Where pain shows up in public, Reading search demand
2. **Validate before you build**: Questions that do not invite lies, Running ten problem interviews, A one-page smoke test, Waitlists and what they prove, Pre-sales: the strongest signal
3. **Build a small first version**: The smallest sellable version, A stack you already know, Auth, database and billing, Plans, entitlements and limits, Choosing a format
4. **Getting paid**: Processor or merchant of record, When Stripe is not available in your country, VAT, GST and sales tax on digital sales, Getting the money home, Refunds and chargebacks
5. **Pricing**: Price from value, not cost, One-time price or subscription, Freemium or free trial, The lifetime deal trap, Tiers, value metrics and annual plans
6. **Position and launch**: Positioning in one sentence, A headline in the customer's words, A landing page that answers objections, Honest social proof, Before launch day
7. **Grow and measure**: Revenue metrics for your model, Activation and conversion, Churn and retention, Updates, bundles and a second product, Setting up product analytics
8. **Run it and decide**: Support that builds trust, Terms of service and privacy policy, A clear refund policy, Licences for digital goods, Company, taxes and records

**By the end you can:**

- Find a problem worth solving and test demand with interviews, a one-page smoke test and pre-sales before building
- Ship a small first version on a stack you know, with payments that work from your country and taxes handled
- Price it deliberately, write a clear landing page or store listing and launch within each community's rules
- Track activation, conversion, revenue and churn, handle support and legal basics, and decide on purpose whether to keep, pivot or stop

</details>

### [AI data and training work](https://www.sefism.com/roadmaps/ai-data-work/)

For students and graduates who want paid remote work helping AI companies build their data: labelling images, text and audio, or writing, rating and fixing model answers in your field or in code. By the end you understand what the work is and who pays for it, can spot the scams, have the core skills platforms test, know how to apply, get paid and stay safe, and have a plan to move up into reviewer, specialist, data or ML roles.

**Choose your path:** Data annotation · AI trainer  
**Inside:** 6 stages · about 61 hours · 6 AI study prompts · 8 projects

<details><summary>The path (Data annotation shown) and what you can do at the end</summary>

1. **What AI data work is and why it exists**: Labelled data and why models need it, What annotators actually label, What AI trainers actually do, Demonstrations, preferences and RLHF, Evals and safety testing
2. **The honest picture**: Pay varies by country, project and skill, Project-based work that can pause, Never pay for training or registration, Fake recruiters and payment tricks, Your account is yours alone
3. **Core annotation skills**: Reading a long guideline and following it exactly, Edge cases and asking good questions, Consistency, gold tasks and agreement, A steady pace, without shortcuts, Boxes, polygons and keypoints
4. **Getting accepted on platforms**: How qualification tests work, The main platforms and what they want, Which platforms work in your country, Identity checks and an honest profile, Annotation clients on Upwork
5. **Building a track record and getting paid**: Quality scores decide your next project, Using reviewer feedback, Payment methods that work where you live, Keeping records of every payout, Taxes in general terms
6. **Moving up**: From tasker to QA reviewer, Team leads and project roles, Specialist and expert projects, From rating to evals work, Into data analytics

**By the end you can:**

- Explain what labelled data, demonstrations, preference data, evals and safety testing are, and where your work ends up
- Judge pay, project gaps and contractor status honestly, and recognise the scams aimed at people looking for this work
- Follow a long guideline exactly and consistently, and understand how platforms measure quality
- Annotate images, video, text and audio in Label Studio or CVAT, or write ideal responses, rate against rubrics, fact-check and review code
- Apply to the platforms that operate in your country, pass their qualification tests and set up payment that works where you live
- Keep records, handle taxes and registration in general terms, and plan a move into reviewer, specialist, data or ML roles

</details>

### [AI video and design for clients](https://www.sefism.com/roadmaps/ai-creative/)

For students and early-career creatives who want to earn by making ads, explainers, shorts, product shots, thumbnails and brand visuals with AI tools. By the end you can plan work that sells, direct the tools with consistent results, stay inside each tool's terms and each platform's rules, and package, sell and deliver the work like a professional.

**Choose your service:** AI video · AI images and design  
**Inside:** 8 stages · about 125 hours · 8 AI study prompts · 3 projects

<details><summary>The path (AI video shown) and what you can do at the end</summary>

1. **What clients actually buy**: What the demand data says, What AI changed and what it did not, Video formats clients pay for, UGC-style ads and avatars, honestly, Image work clients pay for
2. **Video fundamentals AI does not replace**: Hooks and the first second, A simple story structure, Shots, pacing and editing, Sound, voice and captions, Composition and visual hierarchy
3. **The AI video tool stack**: Choosing tools by job, not by hype, Text-to-video and image-to-video generators, Avatar video tools, Voice and audio tools, The editor at the centre
4. **Prompting and consistency**: A prompt structure you can reuse, From brief to shot list, References, first and last frames, Style and character references, Iterating without wasting credits
5. **Rights, ethics and platform rules**: Commercial-use terms per tool, Who owns AI output, Brands, celebrities and other people's work, Faces, voices and consent, Deepfake and labelling laws
6. **Building a portfolio and offers**: A portfolio without clients, Case notes that sell, A reel and a portfolio page, Presenting image sets, Packages, turnaround and revisions
7. **Finding and keeping clients**: Marketplace gigs for creative AI work, Outreach to businesses already advertising, Small paid tests, Turning jobs into retainers, Speaking the client's language: testing and results
8. **Delivering like a pro**: A brief before any work, Versions, review rounds and feedback, Aspect ratios, lengths and safe zones for video, Export settings and captions, Sizes and formats for images

**By the end you can:**

- Name what businesses actually buy in AI video or AI imagery, and read the demand evidence without hype
- Apply the creative basics AI does not do for you: hooks, story, pacing, composition, colour, type and brand consistency
- Pick the right tool for each job and keep characters, products and styles consistent across a whole set of assets
- Check commercial-use terms, consent and platform labelling rules before anything you make is published
- Offer clear packages, find and keep clients, and deliver the right files in the right formats for every platform

</details>

## Life skills

_Confidence, wellbeing and the skills nobody teaches you._

### [Building real confidence](https://www.sefism.com/roadmaps/confidence/)

For students and early-career people who doubt themselves, feel like impostors, compare themselves with everyone on LinkedIn or stay quiet when they have something to say. By the end you can quieten your inner critic, collect real evidence of your ability, speak up in class and at work, and keep going when things go badly.

**Inside:** 6 stages · about 34 hours · 6 AI study prompts

<details><summary>The path and what you can do at the end</summary>

1. **What confidence really is**: Confidence, self-esteem and arrogance, Confidence follows action, Impostor feelings, Where your doubt comes from, Where you hold back
2. **Your inner critic and self-talk**: Noticing your inner critic, Thinking traps behind self-doubt, Testing a self-doubting thought, Stepping back from thoughts, Self-compassion, not self-criticism
3. **Comparison, LinkedIn and your own timeline**: Why we compare, LinkedIn and highlight reels, Your own timeline, When family compares you, Using envy as information
4. **Collecting evidence and small wins**: Your evidence file, The power of small wins, Knowing your strengths, Real skill is the foundation, A ladder of small challenges
5. **Speaking up in class and at work**: Asking questions in class, Speaking in meetings, Speaking with an accent or in a second language, Saying no and setting limits, Disagreeing respectfully
6. **Setbacks, rejection and keeping your confidence**: When it goes badly, Getting used to rejection, Mistakes as part of learning, Teaching and helping others, Keeping confidence over time

**By the end you can:**

- Explain what confidence is and why acting first, before you feel ready, builds it
- Recognise impostor feelings and harsh self-talk, and answer them with evidence
- Treat yourself with the kindness and honesty you would offer a friend
- Keep comparison on LinkedIn and social media from setting your standards
- Keep an evidence file of wins, skills and feedback that you can use when doubt hits
- Ask questions, share ideas and disagree politely in class, meetings and with seniors
- Recover from mistakes and rejection without deciding you are not good enough

</details>

### [Looking after your mental health](https://www.sefism.com/roadmaps/mental-health/)

For students and early-career people dealing with exam pressure, job-hunt stress, burnout, poor sleep or low mood, and for anyone who wants to look after a friend. By the end you can recognise what you are feeling, use evidence-based ways to manage stress, know when something needs a professional and how to get that help, and keep a simple plan that keeps you well.

**Inside:** 7 stages · about 42 hours · 7 AI study prompts

<details><summary>The path and what you can do at the end</summary>

1. **Start here: help now, and what mental health is**: If you are in crisis right now, Mental health is something everyone has, What this roadmap can and cannot do, Stress, anxiety, low mood and depression, The foundations that protect you
2. **Understanding and calming stress**: What stress does in your body, When stress helps and when it harms, Knowing your own stress signs, Calming your body in the moment, Thinking traps
3. **Exam and job-hunt stress**: Exam anxiety and preparation, The night before and the day itself, Results day and what comes after, Job-hunt stress, Focus on what you can control
4. **Burnout, sleep and energy**: What burnout is, Early signs of burnout, Recovering properly, Why sleep matters so much, Habits for better sleep
5. **Low mood and the signs of depression**: Low mood or depression?, Signs that need a professional, Doing comes before feeling better, Being kinder to yourself, Coping that makes things worse
6. **How to actually get help**: Counsellor, psychologist, psychiatrist: who does what, Your university counselling service, Help you can afford, Choosing someone good, What to say at a first appointment
7. **Helping a friend, and staying well**: Noticing when a friend is struggling, How to listen well, Asking directly about suicide, If a friend is in danger, Looking after yourself as a helper

**By the end you can:**

- Know where to get urgent help, in your country, if you or someone else is in danger
- Explain what stress does to your body and calm it with tools that are backed by evidence
- Handle exam and job-hunt pressure, and spot burnout and poor sleep before they take over
- Tell ordinary low mood apart from signs that need a doctor, counsellor or psychologist
- Find professional help that fits your budget, and know what to say at a first appointment
- Talk about mental health with family and friends, and support a friend who is struggling
- Keep a written plan with your warning signs, what helps and who to contact

</details>

### [Knowing yourself](https://www.sefism.com/roadmaps/self-awareness/)

For students and early-career people who are not sure what they are good at, what they care about or what they want, and who are tired of choosing by what is expected. By the end you can name your strengths, values, emotions and energy patterns with evidence, see your blind spots through honest feedback, and turn all of it into clearer choices about courses, careers and jobs.

**Inside:** 7 stages · about 40 hours · 7 AI study prompts

<details><summary>The path and what you can do at the end</summary>

1. **Start noticing: what self-knowledge is, and is not**: Two kinds of self-awareness, Ask "what", not "why", Why personality types are weak evidence, Journaling that actually helps, Three questions to write about
2. **Find your real strengths**: Strengths, skills and talents, The VIA character strengths survey, Evidence from your own best moments, Ask others when you were at your best, Good at it, but drained by it
3. **Values, and what you want vs what is expected**: Values are directions, goals are destinations, Finding your values, Clues in anger, envy and pride, Want vs should, Expectations often carry love and real limits
4. **Name your emotions and read what they tell you**: Emotions are information, Name it precisely, What your body notices first, Thoughts shape feelings, Your triggers and patterns
5. **Your energy and how you work best**: An energy audit, Your best hours, People and your energy, What actually motivates you, Where and how you work best
6. **Blind spots and feedback from others**: Why everyone has blind spots, Choose who to ask, Ask specific questions, Hear it without defending, Separate signal from noise
7. **Turn self-knowledge into choices**: Turn what you know into criteria, Choosing courses, electives and a specialisation, Sketch three possible lives, Test before you commit, Choosing a job that fits

**By the end you can:**

- Explain the difference between how you see yourself and how others see you, and why both matter
- Name your top strengths with evidence from your own life and from people who know you
- Write down your values in your own words and separate what you want from what is expected of you
- Name your emotions precisely and spot the thoughts and situations that trigger them
- Know when and where you work best, and what gives and drains your energy
- Ask for feedback, hear it without defending, and act on the patterns
- Turn self-knowledge into criteria for choosing a course, a career direction and a job

</details>

### [Building your support system](https://www.sefism.com/roadmaps/support-system/)

For students and early-career people who feel alone, have moved to a hostel, a new city or a new country, or simply have nobody to think out loud with about their studies and career. By the end you can make and keep friends, find peers who study and build with you, approach mentors, join communities online and offline, ask for help without shame, and be real support for others.

**Inside:** 7 stages · about 35 hours · 7 AI study prompts

<details><summary>The path and what you can do at the end</summary>

1. **Loneliness is common and changeable**: You are not the only one, Being alone is not the same as being lonely, The different kinds of support, Why loneliness grows after a move, Map the support you already have
2. **Making friends at university, hostel or a new city**: Friendship takes time, and time can be planned, Go to the same places again and again, Starting a conversation, Invite, then follow up, Hostel life and roommates
3. **Peers who study and build with you**: Study groups that actually work, An accountability partner, Build things together, Peers online, Peers, not competitors
4. **Finding and keeping mentors**: What a mentor is, and is not, Many small mentors, Where to find mentors, The first message, Asking good questions
5. **Communities online and offline**: Choosing communities that fit, Going to events in person, Online and offline: use both, Contribute, do not only consume, Faith, family and local roots
6. **Asking for help without shame**: Why asking feels so hard, What to ask, and whom, How to ask clearly, Help your university or workplace already offers, Family as support, when it works
7. **Being support, and when support is not enough**: Give and take, Being a good listener, When a friend is in serious difficulty, Helping without burning out, When friends are not enough

**By the end you can:**

- Understand loneliness as common and changeable, and map the support you already have
- Make friends in a new place on purpose: repeated places, small invitations and follow-ups
- Build a circle of peers who study, build and hold each other accountable
- Find and approach mentors, ask good questions and keep the relationship going
- Join and contribute to communities online and offline that fit you
- Ask for specific help without shame, and know where to go when support from friends is not enough
- Be good support for others while protecting your own time and energy

</details>

### [Family expectations and your own path](https://www.sefism.com/roadmaps/family-expectations/)

For students and early-career people whose family wants a different degree, career, city or life for them than the one they want, in Pakistan, India, Bangladesh and family-centred cultures everywhere. By the end you can understand where the pressure comes from, get clear on what you want, build a calm case with evidence, have the conversation, agree a compromise or trial, set boundaries with respect, and live with a choice when one has to be made.

**Inside:** 7 stages · about 40 hours · 7 AI study prompts

<details><summary>The path and what you can do at the end</summary>

1. **Why your family pushes**: Love and fear, usually together, Status, relatives and "log kya kahenge", The world your parents grew up in, Money, sacrifice and security, The information gap
2. **Name the pressure you are under**: Doctor, engineer, CSS or nothing, Switching from the "safe" degree, Going abroad, or not being allowed to, Marriage timing and career, Being the eldest, and supporting siblings
3. **Understand before you argue**: Listen to understand, not to reply, Find the goal you share, Do you want it, or want to escape?, Test your interest with small experiments, What you will accept, and what you will not
4. **Build your case with evidence**: Real salaries and real demand, Show them real people, A plan on one page, Your plan B, Answer their fears one by one
5. **Prepare for and have the conversation**: Choose the time and the place, Your opening lines, Practise with role-play, When it gets heated, One conversation is rarely enough
6. **Allies, compromise and trial periods**: A trusted relative on your side, A mentor, teacher or professional, Compromise plans that respect both sides, Trial periods with clear checkpoints, Keep every agreement you make
7. **Boundaries, independence and hard choices**: Boundaries with respect, Money and independence, Contributing to home on your terms, When you have to choose, Living with the choice

**By the end you can:**

- Explain why your parents want what they want, in their words, without dismissing it
- Separate what you truly want from what you are trying to escape, and test it with small experiments
- Build a one-page case with real salaries, real people, a timeline and a plan B
- Prepare for and hold a calm conversation, and keep it going over weeks rather than one big fight
- Bring in a trusted relative or mentor, and agree a compromise or trial period with clear checkpoints
- Set boundaries with respect and build the financial independence that makes your choices real
- Recognise when pressure has become coercion or abuse, and know that safety and professional help come first

</details>

### [Handling rejection and setbacks](https://www.sefism.com/roadmaps/rejection-setbacks/)

For students and early-career people who have failed an exam, been rejected for an internship or job, watched a project or startup fail, or received feedback that hurt. By the end you can get through the first days without making things worse, learn from what happened without blaming yourself, and start again with a written plan.

**Inside:** 7 stages · about 37 hours · 7 AI study prompts

<details><summary>The path and what you can do at the end</summary>

1. **Why rejection hurts**: Rejection is a real kind of pain, The event is not your worth, The three stories that make it worse, The CV nobody shows you, Skills grow, so results can change
2. **The first 48 hours**: Let yourself feel it, for a while, Look after your body first, No big decisions for now, Tell one or two people, Pause the feed
3. **Failed exams and a low CGPA**: Find out what actually happened, Fix how you study, not only how much, Know your options: resits, repeats and help, Telling your family about results, What a low CGPA does and does not close
4. **Internship and job rejections**: Why most applications end in no, Track every application, Find the stage where you drop out, When they never reply, Asking why, and what to do with silence
5. **Failed projects and startups**: Why projects usually fail, Stop, change course or keep going, Closing it properly, Money, debt and family after a failed venture, What a failed project gives you
6. **Feedback that stings**: Why feedback stings, Understand it before you judge it, Find the useful part, Harsh code review comments, When feedback is unfair or unkind
7. **Resilience, a post-mortem and starting again**: Comparison after a setback, Self-compassion, not self-pity, Habits that make setbacks easier to carry, Write a post-mortem without blame, Turn it into a plan with dates

**By the end you can:**

- Explain why rejection hurts and separate what happened from what it says about your worth
- Get through the first 48 hours after a bad result with a simple plan instead of a spiral
- Recover from a failed exam or a low CGPA with a study fix and an honest way to talk about it
- Treat internship and job applications as a pipeline, find where you drop out and fix that stage
- Close a failed project or startup properly and keep the skills and story it gave you
- Take stinging feedback, find the useful part and act on it
- Write a post-mortem without self-blame and turn it into a dated plan to start again

</details>

### [Speaking and being heard](https://www.sefism.com/roadmaps/speaking-up/)

For students and early-career people who stay quiet in class, meetings and events, whether from nerves, respect for seniors or speaking English as a second language. By the end you can ask questions, present, contribute in meetings and calls, make small talk, disagree politely, say no and back it all up in clear writing.

**Inside:** 7 stages · about 40 hours · 7 AI study prompts

<details><summary>The path and what you can do at the end</summary>

1. **Why speaking up is hard**: The fear of being judged, Respect, hierarchy and staying quiet, Speaking in a second language is extra work, Quiet is not a flaw, Use the nerves instead of fighting them
2. **Asking questions in class and at work**: Why your question helps others too, Prepare one question before you walk in, Asking in class, At work: show what you have tried, Asking in group chats and public channels
3. **Preparing and giving a presentation**: Start with one message, A simple structure, Slides that help instead of distract, Rehearse out loud, more than once, Voice, pace and where to look
4. **Meetings, stand-ups and online calls**: Clear stand-up updates, Speak in the first ten minutes, Getting a word in, and not being talked over, Teams where it is safe to speak, Online calls that work
5. **Small talk and networking events**: Why small talk matters, Starting a conversation, Keep it going by listening, Finding the right events, Leaving a conversation politely
6. **Speaking English as a second language**: Clarity matters more than accent, Slow down and pause, Word stress and intonation, Shadowing: copy a speaker, A 15-minute daily routine
7. **Disagreeing, saying no and writing clearly**: Disagreeing politely, Disagreeing with seniors and teachers, Saying no without guilt, Harder conversations, Writing clearly as your backup channel

**By the end you can:**

- Explain why speaking up feels hard and lower the fear with small, regular practice
- Ask clear questions in class and at work, showing what you have already tried
- Prepare and give a short presentation with one clear message, and handle questions
- Contribute in meetings, stand-ups and online calls instead of only listening
- Start and end conversations at events and follow up afterwards
- Speak English clearly with your own accent, using a regular practice routine
- Disagree politely, say no without guilt, and use writing as your backup channel

</details>

### [Focus, habits and time](https://www.sefism.com/roadmaps/focus-habits/)

For students and early-career people who procrastinate, lose hours to their phone or keep restarting routines that never stick. By the end you can understand why you avoid things, protect your attention, start when motivation is gone, build study and work habits that last, plan a realistic week with deep work and rest, and restart calmly after a bad week.

**Inside:** 7 stages · about 36 hours · 7 AI study prompts

<details><summary>The path and what you can do at the end</summary>

1. **Why you procrastinate (it is not laziness)**: Procrastination is about feelings, What makes a task easy to avoid, Perfectionism and fear of judgement, Forgive yourself to start sooner, Find your own pattern
2. **Your attention and your phone**: Attention is limited, and switching costs, Why your phone is so hard to put down, Measure your real use, Add friction, remove triggers, Out of sight while you focus
3. **Start when motivation is gone**: If-then plans, Make the first step tiny, Name the next physical action, The Pomodoro Technique, Action comes before motivation
4. **Habits that stick**: How habits really form, Habits take longer than 21 days, Anchor it to something you already do, Start tiny, then grow, Design your environment
5. **Study routines that work**: Test yourself instead of rereading, Space it out, Mix up your practice, A steady daily study block, Plan exams and deadlines backwards
6. **Plan your week and protect deep work**: A 30-minute weekly review, Choose three priorities, Block time on your calendar, Everything takes longer than you think, Protect deep work
7. **Rest, sleep and restarting after a bad week**: Rest is part of the work, Sleep basics, Breaks and movement, Notice burnout early, After a bad week

**By the end you can:**

- Explain why you procrastinate in terms of feelings, not laziness, and spot your own pattern
- Measure your phone and social media use and set it up so it serves you
- Start hard tasks with if-then plans, tiny first steps and timed work sessions
- Design habits around cues and your environment so they last beyond the first week
- Study with methods that work: testing yourself, spacing and a steady daily routine
- Plan a realistic week with priorities, deep work blocks and a clear end to the day
- Rest and sleep enough, notice burnout early and restart after a bad week without guilt

</details>

---

Generated from [sefism.com](https://www.sefism.com/) on 2026-11-12. The site is always the latest version.

<sub>Sefism is an independent project by Tauseef Fayyaz. It is not affiliated with, endorsed by, or operated on behalf of any current or former employer. All views are my own.</sub>

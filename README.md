# Engineer Quest

**A self-contained C17 interview-preparation app and complete study handbook.**

[Open the live GitHub Pages site](https://priyankvyas31.github.io/engineer-quest/)

Engineer Quest combines a sequenced learning path, detailed preparation material, visual explanations, practice prompts, and an in-browser progress tracker. It is designed as a broad preparation resource, not a guarantee of interview outcomes or a substitute for role-specific study.

## What is included

- A 36-week, three-stage roadmap from C and computer-science foundations through systems specialization and interview practice.
- A full foundations curriculum and detailed technical lessons with C17 examples and worked system scenarios.
- A 140-prompt DSA bank covering arrays, hashing, strings, linked lists, stacks/queues, search, trees, heaps, graphs, dynamic programming, backtracking, bits, and systems-oriented C.
- Sixteen visual concept tutorials, including pointers, double pointers, structures, unions, linked lists, recursion, memory, graphs, concurrency, storage, DMA, GPU work, and AI inference.
- Thirty-six weekly plain-language explanations, real-world examples, and flow diagrams.
- Systems and storage projects, system-design practice, testing/debugging exercises, and interview-readiness scorecards.
- Local progress tracking, spaced reviews, mock-interview logging, and JSON backup/restore.

## Run the app locally

Open `Interview_Quest.html` in a modern browser. The app is self-contained and does not require a build step or external JavaScript libraries. `index.html` is the GitHub Pages entry point.

Progress is stored in the browser's local storage. It is not synchronized between browsers or devices. The app does not require an account or send study progress to a server.

## Project files

- `index.html` - GitHub Pages entry point.
- `Interview_Quest.html` - standalone downloadable copy.
- `README.md` - this overview and the full static study material.

## Complete handbook

The full handbook follows. The interactive site adds the progress tracker and visual presentation.

<header class="handbook-cover"><h1 id="c17-systems-engineering-and-interview-preparation-handbook">C17 Systems Engineering and Interview Preparation Handbook</h1></header>
<p><strong>A beginner-friendly, trackable 36-week study guide</strong> Prepared: 30 November 2026 Focus: C17, software engineering fundamentals, embedded systems, storage, Linux/system programming, GPU concepts, and AI systems</p>
<hr>
<section class="handbook-section">
<h2 id="1-purpose-and-expectations">1. Purpose and expectations</h2>
<p>This document is a structured curriculum, not a promise that completing it will make someone the best engineer or guarantee an interview offer. No single document can contain all of computer science, all company-specific interview questions, or all the knowledge required for every engineering job.</p>
<p>The goal is to build a reliable foundation, deepen the areas that connect to your experience, and develop the judgment and communication expected of a senior engineer. Use the job description and the actual needs of your team to choose what to study more deeply.</p>
<p>There are two related but different goals:</p>
<ol>
<li><strong>Become more effective at engineering:</strong> understand systems, make sound decisions, deliver reliable outcomes, and help teammates succeed.</li>
<li><strong>Prepare for interviews:</strong> solve problems under time limits, explain your reasoning, and show evidence of your impact.</li>
</ol>
<p>This plan supports both. It uses a 36-week baseline at about <strong>12 hours per week</strong>. If you already know a topic, prove that with the checkpoint and move on; do not spend weeks rereading material you can already explain and use. If a checkpoint is difficult, repeat or extend that section.</p>
<h3 id="language-used-throughout">Language used throughout</h3>
<p>Use <strong>C17</strong> for every programming example, data-structure exercise, mini-project, and coding mock in this guide. For Linux systems work, use the relevant C and POSIX APIs; POSIX is an operating-system interface, not part of the ISO C language standard. C has no standard dynamic-array or hash-map container and does not automatically clean up resources, so this roadmap teaches you to work with arrays, <code>struct</code>, pointers, explicit allocation, and explicit error handling.</p>
<p>One important GPU limitation: ISO C does not define GPU kernels or GPU launch syntax. NVIDIA's CUDA kernel programming model uses CUDA C++, so this C-only guide covers GPU architecture and performance concepts and uses C to model parallelizable CPU work; it does not pretend that a normal C program is a CUDA kernel. If you later target roles requiring hands-on CUDA kernel development, plan a separate CUDA C++ module.</p>
<h3 id="what-this-expanded-handbook-covers">What this expanded handbook covers</h3>
<p>The handbook now adds a detailed C-oriented DSA curriculum and <strong>140 interview-style coding prompts</strong>, excluding beginner syntax drills. The prompts are original practice formulations of recurring interview patterns, not a claim that the exact wording appeared at every company. Public interview reports are anecdotal, and companies do not publish a complete, comparable question-frequency database.</p>
<p>The company and role families considered are Google, Microsoft, Amazon, Meta, Apple, Netflix, NVIDIA, Oracle, Cisco, Qualcomm, AMD, and Arm, across general software, storage, embedded, systems, and GPU-adjacent roles. Treat the company notes as targeting guidance only: a team's actual interview loop can differ substantially.</p>
<h3 id="contents">Contents</h3>
<ol>
<li><a href="#1-purpose-and-expectations">Purpose and expectations</a></li>
<li><a href="#2-how-to-use-this-guide">How to use this guide</a></li>
<li><a href="#3-core-concepts-in-simple-terms">Core concepts and prerequisite foundations</a></li>
<li><a href="#4-three-stage-roadmap">Three-stage roadmap</a></li>
<li><a href="#5-detailed-technical-lessons-and-worked-examples">Detailed technical lessons and worked examples</a></li>
<li><a href="#6-dsa-interview-curriculum-and-140-question-bank">DSA interview curriculum and 140-question bank</a></li>
<li><a href="#7-practice-problems-and-mini-projects">Practice problems and mini-projects</a></li>
<li><a href="#8-learning-materials-in-sequence">Learning materials, in sequence</a></li>
<li><a href="#9-ai-as-a-study-partner">AI as a study partner</a></li>
<li><a href="#10-progress-dashboard">Progress dashboard</a></li>
<li><a href="#11-turning-study-into-engineering-growth">Turning study into engineering growth</a></li>
<li><a href="#12-interview-readiness-scorecard">Interview readiness scorecard</a></li>
</ol>
<h3 id="a-note-about-workplace-information">A note about workplace information</h3>
<p>Use public learning materials and toy projects for practice. Do not put employer source code, internal documents, customer information, credentials, or confidential metrics into an unapproved tool or public repository. For personal interview stories, keep details truthful but appropriately sanitized. Follow your employer's policies and approved tools.</p>
<h3 id="what-senior-means-in-practice">What “senior” means in practice</h3>
<p>A senior engineer is not merely someone who writes more code. Senior engineers:</p>
<ul>
<li>Understand the actual problem and constraints before choosing a solution.</li>
<li>Make trade-offs explicit: cost, reliability, latency, complexity, security, and maintainability.</li>
<li>Reduce risk through tests, reviews, observability, staged rollout, and recovery plans.</li>
<li>Own outcomes across design, implementation, operation, and follow-up.</li>
<li>Communicate clearly, give useful feedback, and make teammates more effective.</li>
<li>Know what they do not know, find evidence, and adapt their plan.</li>
</ul>
<hr>
</section>
<section class="handbook-section">
<h2 id="2-how-to-use-this-guide">2. How to use this guide</h2>
<h3 id="the-learning-loop">The learning loop</h3>
<p>For each topic:</p>
<ol>
<li><strong>Learn:</strong> start with the matching explanation in this handbook; external links are optional deeper references, not prerequisites.</li>
<li><strong>Explain:</strong> write a short explanation in your own words, as if teaching a beginner.</li>
<li><strong>Build or solve:</strong> complete a small coding exercise, diagram, or design problem.</li>
<li><strong>Test:</strong> use examples, edge cases, and tools to check your work.</li>
<li><strong>Reflect:</strong> record what confused you and what you will do next.</li>
<li><strong>Review later:</strong> revisit the topic after a few days and again after a few weeks.</li>
</ol>
<p>Watching videos without solving problems is not enough. Solving problems without understanding why they work is not enough either.</p>
<h3 id="suggested-weekly-schedule">Suggested weekly schedule</h3>
<p>Target about 12 focused hours. One possible week:</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Day</th><th scope="col">Study session</th><th scope="col">Time</th></tr></thead><tbody>
<tr><td>Monday</td><td>Learn a new concept; write a plain-language explanation</td><td>90 min</td></tr>
<tr><td>Tuesday</td><td>Coding practice related to that concept</td><td>90 min</td></tr>
<tr><td>Wednesday</td><td>Read/watch the next lesson; draw a diagram</td><td>90 min</td></tr>
<tr><td>Thursday</td><td>Implement, test, or debug a small example</td><td>90 min</td></tr>
<tr><td>Friday</td><td>Review errors; solve one timed problem</td><td>90 min</td></tr>
<tr><td>Saturday</td><td>Longer lab, design exercise, or mock interview</td><td>3 hours</td></tr>
<tr><td>Sunday</td><td>Weekly review and plan next week; take the rest of the day off</td><td>90 min</td></tr>
</tbody></table></div>
<p>Adjust the days to fit your life. Protect sleep and sustainable energy. A consistent 8–12 hours every week is more useful than an occasional exhausting marathon.</p>
<p>The roadmap's 36 weeks at 12 hours per week is approximately <strong>432 focused hours</strong>. If you average 8 hours, the same time budget is about 54 weeks; at 16 hours, the arithmetic is about 27 weeks. These are planning estimates, not predictions of interview success. Difficult topics, review, work demands, and recovery time can extend the schedule. Do not compress learning simply to meet a date.</p>
<h3 id="daily-tracking-template">Daily tracking template</h3>
<p>Copy this block for each study day. Keep it short enough that you will actually use it.</p>
<pre><code class="language-text">Date:
Planned time / actual time:
Topic:
What I learned (3 sentences):
What I built or solved:
What failed or confused me:
How I checked my answer:
One question to resolve:
Next session:
Energy (1–5):</code></pre>
<h3 id="weekly-review-template">Weekly review template</h3>
<pre><code class="language-text">Week:
Planned hours / actual hours:
Topics completed:
Problems attempted / solved without help:
Tests or experiments completed:
Best explanation I can give from memory:
Most important mistake and what it taught me:
Stage checkpoint status: not attempted / partial / passed
Next week's top three outcomes:</code></pre>
<p>Do not treat “hours studied” as the main measure of progress. Track things you can demonstrate: working code, tests, explanations, design diagrams, and mock-interview feedback.</p>
<h3 id="choose-a-target-role-family">Choose a target role family</h3>
<p>The curriculum deliberately spans several specialties, but trying to prepare equally for every company and every role at once is inefficient. Keep the shared foundation, then select <strong>one primary role family and at most one secondary family</strong> for each preparation cycle. Revisit the choice when you have a specific job description.</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Role family</th><th scope="col">Shared foundation</th><th scope="col">Primary specialization evidence</th></tr></thead><tbody>
<tr><td>Senior general software engineer</td><td>C, DSA, testing, communication, design</td><td>Two strong project deep-dives, system design, leadership examples</td></tr>
<tr><td>Storage / systems engineer</td><td>C, OS, concurrency, networking, DSA</td><td>Durable write path, recovery, performance, failure analysis</td></tr>
<tr><td>Embedded / device / driver engineer</td><td>C, architecture, OS, DSA</td><td>Interrupt/DMA reasoning, state machines, resource limits, hardware-facing debugging</td></tr>
<tr><td>GPU / AI systems engineer</td><td>C, DSA, parallelism, performance, systems design</td><td>Data movement, inference serving, profiling; CUDA C++ for roles requiring kernel implementation</td></tr>
</tbody></table></div>
<p>Given your embedded and storage experience, a practical starting choice is <strong>storage/systems as the primary track</strong>, with general software interview skills shared across roles. Add embedded/device or GPU/AI as a secondary track only when a target role calls for it. This is a prioritization suggestion, not a claim about a particular employer's hiring bar.</p>
<p>Before each application cycle, copy the job description into a private, approved location and make a skill map with three labels: <strong>required</strong>, <strong>helpful</strong>, and <strong>not relevant to this role</strong>. Do not study a topic only because it appears in this broad handbook.</p>
<hr>
</section>
<section class="handbook-section">
<h2 id="3-core-concepts-in-simple-terms">3. Core concepts in simple terms</h2>
<p>This section and Section 5 provide the foundations for every track in the roadmap. You do not need to search elsewhere before starting. The linked resources are optional for deeper study and alternate explanations.</p>
<h3 id="foundation-gate-no-prior-knowledge-assumed">Foundation gate: no prior knowledge assumed</h3>
<p>Use this as the baseline curriculum before specializing. A topic is not “done” because you read its name: you should be able to explain it in plain language, draw its data/control flow, solve a small example, and identify one failure case.</p>
<h4 id="a-c-programming-and-the-build-pipeline">A. C programming and the build pipeline</h4>
<ul>
<li><strong>Source file:</strong> human-readable C statements, declarations, and definitions.</li>
<li><strong>Preprocessor:</strong> expands <code>#include</code> and macros before compilation.</li>
<li><strong>Compiler:</strong> checks C rules and translates each source file into object code.</li>
<li><strong>Linker:</strong> combines object files and libraries, resolving references between functions and global objects.</li>
<li><strong>Executable:</strong> the OS loads the program, creates its process state, and begins at the program entry point, which eventually calls <code>main</code>.</li>
</ul>
<pre><code class="language-text">main.c + headers -&gt; preprocess -&gt; compile -&gt; main.o
helper.c + headers -&gt; preprocess -&gt; compile -&gt; helper.o
main.o + helper.o + libraries -&gt; link -&gt; executable -&gt; OS loads -&gt; main()</code></pre>
<p>A <strong>declaration</strong> tells the compiler that a name and type exist; a <strong>definition</strong> provides the storage or function body. Headers normally contain declarations shared across <code>.c</code> files; one <code>.c</code> file provides each external definition. If compilation succeeds but linking reports an unresolved symbol, the definition may be missing, misspelled, or absent from the link command.</p>
<p>The <strong>terminal</strong> runs commands in a current working directory. Relative paths start there; absolute paths identify a location independently. A process reports an exit status, and standard output and standard error are separate streams. Learn to compile, run, redirect output, and inspect compiler errors. A <strong>debugger</strong> lets you set breakpoints, step through statements, inspect variables, and read a call stack; use it to test a specific hypothesis rather than stepping randomly.</p>
<p>In <strong>Git</strong>, the working tree is your files, the index/staging area selects the next snapshot, and a commit records that snapshot with a message. A branch is a movable name for a line of commits. Learn <code>status</code>, <code>diff</code>, <code>add</code>, <code>commit</code>, <code>log</code>, and how to inspect changes before committing; advanced branching workflows can come later.</p>
<p>Learn these C concepts before relying on systems code:</p>
<ol>
<li><strong>Types and conversions:</strong> <code>char</code>, integer types, floating-point types, <code>_Bool</code>, <code>size_t</code>, and fixed-width types such as <code>uint32_t</code>. Integer conversions can change signedness or lose range. Signed overflow is undefined; unsigned arithmetic wraps modulo its range.</li>
<li><strong>Expressions and control flow:</strong> operators, precedence, conditions, <code>switch</code>, loops, <code>break</code>, and <code>continue</code>. Use parentheses when they make intent clearer.</li>
<li><strong>Functions:</strong> parameters are passed by value. To let a function modify a caller's value, pass a pointer. A function should document valid input, output, ownership, and error results.</li>
<li><strong>Arrays and pointers:</strong> an array is a fixed contiguous sequence; in many expressions its name converts to a pointer to its first element, but an array is not itself a pointer. <code>sizeof array</code> gives the full array size only where the array type is still visible; a function parameter declared like an array is adjusted to a pointer.</li>
<li><strong>Strings:</strong> a C string is a sequence of bytes ending at <code>'\0'</code>. The buffer must include space for that terminator. A pointer to bytes is not automatically a valid string.</li>
<li><strong>Structures, enumerations, and unions:</strong> <code>struct</code> groups fields into a record; <code>enum</code> gives names to integer states; <code>union</code> overlays alternative representations and requires the program to track which member is active.</li>
<li><strong>Storage duration:</strong> local automatic objects usually live until their block exits; static objects live for the whole program; allocated objects live until explicitly released. The stack and heap are common implementation mechanisms, not rules that make invalid lifetimes safe.</li>
<li><strong>Qualifiers:</strong> <code>const</code> prevents modification through a particular access path. <code>volatile</code> tells the compiler that an access is externally observable, but does not make access atomic or provide thread synchronization.</li>
<li><strong>Undefined behavior:</strong> an invalid operation for which C gives no required result, such as out-of-bounds access or signed overflow. Do not rely on what “seems to happen” in one debug build.</li>
<li><strong>Resource ownership:</strong> every allocation, file descriptor, lock, and device buffer needs a defined owner, release point, and error cleanup path.</li>
</ol>
<p><strong>C foundation checkpoint:</strong> use a terminal to build and run a two-file program; inspect the diff and make a local Git commit; set a debugger breakpoint; explain a header guard and a prototype; pass an array and its length to a function; safely allocate and free an array; explain why <code>sizeof</code> on a pointer is not the pointed-to array's size; and test invalid input.</p>
<h4 id="b-number-systems-logic-and-mathematics">B. Number systems, logic, and mathematics</h4>
<ul>
<li>A <strong>bit</strong> is 0 or 1; a byte is commonly 8 bits. Binary is base 2; hexadecimal is base 16 and is a compact way to display bits (<code>0x2F</code> is <code>0010 1111</code>).</li>
<li>Bitwise AND keeps bits set in both operands; OR sets a bit present in either; XOR sets bits that differ; NOT flips bits within the chosen type width. A mask selects or changes particular bits.</li>
<li>Signed integer representation and bit-width matter. Use unsigned types for masks; use fixed-width integers for binary formats. <strong>Endianness</strong> describes byte order for a multi-byte value in memory; never assume a serialized file's byte order matches the host.</li>
<li><strong>Boolean logic</strong> (AND, OR, NOT) helps reason about conditions. A loop invariant is a statement that remains true before and after each iteration; it is a practical proof tool for algorithms.</li>
<li><strong>Sets and relations</strong> model membership, ordering, and connections. A graph is vertices plus edges. Trees are a special graph structure; DAGs are directed graphs with no cycles.</li>
<li><strong>Counting and recurrences</strong> support complexity analysis and dynamic programming. For example, repeatedly halving a search range yields about <code>log2(n)</code> steps; enumerating all subsets yields <code>2^n</code> choices.</li>
<li><strong>Probability/statistics</strong> basics include average, variance, distributions, and percentiles. Systems performance should use latency percentiles such as p50/p95/p99, not only an average.</li>
<li><strong>Linear algebra</strong> for AI begins with vectors, matrices, dot products, and matrix multiplication. A tensor is a multidimensional array. Inference systems engineers should understand shapes, data types, and memory use; ML research requires more mathematics than this roadmap's infrastructure track.</li>
</ul>
<h4 id="c-data-structures-and-algorithm-prerequisites">C. Data structures and algorithm prerequisites</h4>
<p>An <strong>abstract data type</strong> states what operations a structure supports; its implementation is a separate choice. A queue promises first-in-first-out behavior whether implemented with an array or linked nodes. Know how to reason about time and space, prove a loop invariant, and distinguish worst-case from expected and amortized cost.</p>
<p>The minimum structures are arrays/dynamic arrays, strings, linked lists, stacks, queues, hash tables, heaps, trees, and graphs. The minimum techniques are sorting, binary search, two pointers, sliding windows, prefix sums, recursion, BFS, DFS, topological sorting, union-find, greedy choices, backtracking, and dynamic programming. Section 5 teaches the core mechanics and Section 6 provides the problem bank. The fundamentals are explained here; no external problem list is required to understand them.</p>
<h4 id="d-computer-architecture-and-digital-systems">D. Computer architecture and digital systems</h4>
<p>At the simplest level, digital circuits represent bits with electrical states. Logic gates combine bits; an <strong>ALU</strong> performs arithmetic and logic; registers hold values close to the CPU. An instruction set architecture (ISA) defines the instructions and machine-visible state that compiled programs use.</p>
<p>The CPU loads instructions and data through a memory hierarchy: registers, caches, RAM, and persistent storage. Caches move data in cache lines, so sequential array access often uses bandwidth better than chasing unrelated pointers. A <strong>page</strong> is a unit used by virtual memory; a <strong>TLB</strong> caches address translations. A cache miss or page fault may require waiting for a slower level of memory or the OS.</p>
<p>Peripheral devices communicate over buses and expose control/status registers. <strong>MMIO</strong> maps those registers into an address range. <strong>DMA</strong> lets a device transfer data to/from memory with less CPU copying. Interrupts notify the CPU of events. Correct device software must obey platform-specific access ordering, alignment, and cache-coherence rules.</p>
<h4 id="e-operating-systems-and-concurrency">E. Operating systems and concurrency</h4>
<p>The OS starts processes, schedules threads, protects memory, provides files and networking, and mediates access to hardware. A process has its own virtual address space; threads in a process share that address space. A system call asks the kernel to perform a privileged operation. A file descriptor is a small process-local handle to an open file, socket, or similar resource.</p>
<p>Virtual memory maps each process's addresses to physical pages and enforces protection. A page fault may be normal (for example, loading a page on first use) or an error (invalid access). IPC mechanisms such as pipes, sockets, shared memory, and queues let processes communicate.</p>
<p>Concurrency introduces interleavings. A data race is unsynchronized conflicting access to shared memory; it can make a C program's behavior undefined. A mutex protects a critical section. A condition variable waits for a predicate to become true. An atomic operation protects a single object according to its memory-order rules, but does not automatically protect a multi-field invariant. Deadlock, starvation, and priority inversion are distinct liveness problems.</p>
<h4 id="f-networking-fundamentals">F. Networking fundamentals</h4>
<p>The network stack has layers. Link-layer addressing delivers frames on a local network; IP addresses route packets between networks; ports identify application endpoints on a host. DNS resolves names to addresses. TCP provides a reliable ordered byte stream, while UDP provides datagrams without TCP's delivery and ordering guarantees.</p>
<p>Because TCP is a stream, one read may return part of a message and one write may send only part of the requested bytes. Applications need framing, length validation, deadlines, reconnect behavior, and duplicate-safe retry semantics. HTTP is an application protocol; TLS protects a connection when configured and validated correctly. A successful connection does not guarantee the application request succeeded.</p>
<h4 id="g-storage-and-distributed-systems-fundamentals">G. Storage and distributed-systems fundamentals</h4>
<p>A <strong>block device</strong> reads/writes fixed-size addressable blocks; a <strong>filesystem</strong> organizes names, directories, metadata, and file contents; <strong>object storage</strong> exposes named objects through a service API. A cache improves speed but creates questions about when data is persisted and which copy is authoritative.</p>
<p>Know the difference between atomicity, consistency, isolation, and durability. A checksum detects some accidental corruption but does not repair it. A journal or write-ahead log records enough information to recover after a crash. Replication stores copies; RAID combines devices for performance or fault tolerance but does not replace backups or application-level correctness.</p>
<p>Distributed systems must assume machines and networks can fail independently. Replication raises questions about consistency, leader selection, quorum, stale reads, and recovery. <strong>Linearizability</strong> means completed operations appear to take effect atomically in an order consistent with real time; <strong>eventual consistency</strong> means replicas may temporarily disagree but converge if updates stop and communication recovers. A quorum is a configured subset of replicas; whether reads and writes see the latest value depends on quorum overlap and the replication protocol, not the word “quorum” alone.</p>
<p>A network partition can prevent nodes from communicating; timeouts cannot prove that a remote node is dead. Under a partition, a design may have to choose between rejecting some operations to preserve a strong consistency guarantee and accepting operations that may temporarily diverge. Consensus protocols help nodes agree on a value or order despite specified failures, but cannot make an unavailable network communicate. Design APIs and retries so uncertain outcomes do not duplicate unsafe work.</p>
<h4 id="h-embedded-and-real-time-fundamentals">H. Embedded and real-time fundamentals</h4>
<p>An embedded system combines software with a physical device under limits on memory, power, and response time. A microcontroller typically integrates a CPU, memory, and peripherals on one chip; a system-on-chip may combine more complex CPU clusters, memory controllers, and specialized accelerators. Startup code establishes the stack and runtime state, initializes clocks/memory, and then enters the application or RTOS.</p>
<p>GPIO is a software-controlled digital input/output pin. A timer counts clock ticks and can trigger events. UART is an asynchronous serial link using configured framing and transmit/receive lines; I2C is a shared two-wire addressed bus; SPI is a clocked serial interface commonly using chip-select lines; PCIe is a high-speed packet-based interconnect used by devices such as GPUs and storage controllers. Each has different throughput, wiring, addressing, and error-handling behavior.</p>
<p>An interrupt notifies the CPU about an event; it may be edge-triggered or level-triggered, and the device/OS contract determines how it must be acknowledged. An interrupt service routine should be short and bounded. A watchdog can reset a system that stops making progress. A real-time deadline is about meeting a timing bound, not merely having high average speed. DMA buffers need correct lifetime, alignment, direction, and ownership transitions. <code>volatile</code> alone does not make shared data race-free or guarantee device ordering.</p>
<h4 id="i-gpu-and-ai-systems-fundamentals">I. GPU and AI-systems fundamentals</h4>
<p>A GPU executes many similar operations using a SIMT-style model: groups of threads execute related instructions. Neighboring threads accessing neighboring addresses can improve memory coalescing; divergent branches within a group can reduce efficiency. Registers are fastest and private to a thread; shared memory is a small, fast resource shared within a block; global device memory is larger but slower. Occupancy describes how many active warps can run relative to hardware capacity and can help hide memory latency, but maximizing occupancy alone does not guarantee best performance. Host-to-device transfer and kernel launch have costs, so small jobs may be faster on the CPU.</p>
<p>AI inference uses a trained model to process input tensors. Model weights and intermediate activations consume memory. In language-model serving, text is tokenized; autoregressive generation processes tokens in stages, and a key/value (KV) cache stores prior attention data to avoid recomputing it, trading memory for speed. Batching may improve throughput while adding queueing delay. Quantization reduces representation precision and memory/bandwidth needs, with possible accuracy changes. Floating-point operations are approximate, so numerical comparisons generally need a justified tolerance. Track request latency (especially tail latency), throughput, memory, utilization, and quality metrics separately.</p>
<h4 id="j-testing-security-and-engineering-practice">J. Testing, security, and engineering practice</h4>
<p>Unit tests check a function; integration tests check components together; end-to-end tests exercise a user-visible flow. Stress tests examine behavior under load; fault-injection tests examine recovery. Sanitizers help find memory/undefined-behavior bugs; fuzzing explores unusual parser inputs; none proves the absence of defects.</p>
<p>Security basics for these roles include validating lengths before reading, preventing integer/buffer errors, minimizing privileges, protecting secrets, authenticating peers, and logging enough to investigate without exposing sensitive data. Reliability means defining measurable service-level objectives, monitoring symptoms, limiting overload, and practicing recovery.</p>
<h3 id="foundation-coverage-map">Foundation coverage map</h3>
<div class="table-wrap"><table><thead><tr><th scope="col">Topic you will study</th><th scope="col">Foundation explanation in this document</th><th scope="col">Evidence to proceed</th></tr></thead><tbody>
<tr><td>C17 and DSA</td><td>Section 3 foundation gate, Sections 3.1–4.5 and 5.1–5.9</td><td>Compile a C program, implement common structures, explain ownership and complexity</td></tr>
<tr><td>CPU, memory, and hardware</td><td>Sections 3.6 and Foundation D</td><td>Diagram instruction/data movement and explain cache, page, MMIO, DMA, and interrupt</td></tr>
<tr><td>OS, Linux, and concurrency</td><td>Sections 3.7–4.8, Foundation E, and 5.11</td><td>Explain process/thread/syscall and safely reason about a shared-state example</td></tr>
<tr><td>Networking and storage</td><td>Sections 3.9–4.10, Foundations F–G, and 5.12</td><td>Explain partial TCP reads, durability, and crash recovery</td></tr>
<tr><td>Embedded and drivers</td><td>Section 3.11, Foundation H, and 5.13</td><td>Draw a device state machine and explain interrupt/DMA ownership</td></tr>
<tr><td>GPU and AI systems</td><td>Sections 3.12–4.13, Foundation I, and 5.13</td><td>Explain parallel mapping, transfer cost, inference batching, and memory</td></tr>
<tr><td>Testing, reliability, and security</td><td>Section 3.14, Foundation J, and 5.14</td><td>Produce a test matrix, failure hypothesis, and safe recovery plan</td></tr>
<tr><td>Senior design and interviews</td><td>Section 3.15 and 5.15</td><td>Explain decisions, trade-offs, personal impact, and failure handling</td></tr>
</tbody></table></div>
<p>If you cannot pass an evidence check, repeat that foundation before moving on. The external links are optional references for depth, not hidden prerequisites you must discover yourself.</p>
<h3 id="31-what-is-a-program">3.1 What is a program?</h3>
<p>A program is a set of instructions a computer can execute. A human writes source code; a compiler translates it into machine instructions; the operating system loads and runs the program.</p>
<pre><code class="language-text">source code -&gt; compiler -&gt; executable -&gt; operating system loads it -&gt; CPU executes it</code></pre>
<p>Analogy: source code is a recipe, the compiler translates it into instructions a kitchen crew can follow, and the CPU carries them out.</p>
<pre><code class="language-c">#include &lt;stdio.h&gt;

int main(void) {
    int temperature_c = 20;
    printf("Temperature: %d C\n", temperature_c);
    return 0;
}</code></pre>
<p>The type <code>int</code> says the variable stores an integer. The variable name gives the value meaning. <code>main</code> is where this tiny program starts. Compile with a C17 compiler; for GCC or Clang, a useful starting command is <code>cc -std=c17 -Wall -Wextra -Wpedantic -g main.c -o main</code>.</p>
<p><strong>Practice:</strong> Change the program to convert Celsius to Fahrenheit. Check your formula with 0, 20, and 100 degrees.</p>
<h3 id="32-variables-types-and-functions">3.2 Variables, types, and functions</h3>
<p>A variable is a named place to store a value. A type describes what kind of value it is and what operations make sense. A function packages a task behind a name.</p>
<pre><code class="language-c">int add(int left, int right) {
    return left + right;
}</code></pre>
<p>The function receives two integer inputs and returns an integer result. Clear input/output boundaries make code easier to test.</p>
<p>Important beginner concepts:</p>
<ul>
<li><strong>Condition:</strong> choose what to do based on a true/false test.</li>
<li><strong>Loop:</strong> repeat work while a condition holds or for each item.</li>
<li><strong>Scope:</strong> the part of the program where a name can be used.</li>
<li><strong>State:</strong> the current values that affect what a program does next.</li>
<li><strong>Error handling:</strong> make failure visible and handle it intentionally instead of pretending success.</li>
</ul>
<p><strong>Practice:</strong> Write a function that returns the largest value in a list. Decide what should happen for an empty list.</p>
<h3 id="33-memory-addresses-pointers-and-ownership">3.3 Memory, addresses, pointers, and ownership</h3>
<p>Computer memory is a large set of numbered locations. A value lives at one or more locations. An <strong>address</strong> tells where a value is. A <strong>pointer</strong> stores an address.</p>
<pre><code class="language-c">int count = 7;
int *address = &amp;count;
*address = 8;</code></pre>
<p>After the last line, <code>count</code> is 8. Pointers are useful when code needs to refer to an existing object, but incorrect pointer use can create crashes or memory corruption.</p>
<p>In C, <strong>ownership</strong> answers: which part of the program must release a resource, and when? <code>malloc</code> allocates memory and <code>free</code> releases it. Every successful allocation needs one clear owner and a cleanup path; otherwise the program can leak memory, use freed memory, or free the same allocation twice.</p>
<pre><code class="language-c">#include &lt;stdlib.h&gt;

int main(void) {
    int *number = malloc(sizeof *number);
    if (number == NULL) {
        return 1;
    }
    *number = 42;
    /* Use number here. */
    free(number);
    number = NULL;
    return 0;
}</code></pre>
<p>Unlike languages with automatic destructors, C does not release this allocation when a variable goes out of scope. The program must release it explicitly, including on error paths.</p>
<p><strong>Practice:</strong> Draw the variable and its address for a pointer example. Then explain what would go wrong if the pointer referred to an object that had already been destroyed.</p>
<h3 id="34-algorithms-and-big-o">3.4 Algorithms and Big-O</h3>
<p>An algorithm is a repeatable method for solving a problem. Big-O describes how its work grows as input grows; it is not an exact time measurement.</p>
<p>If a list has <code>n</code> elements:</p>
<ul>
<li>Looking at each item once is typically <strong>O(n)</strong>.</li>
<li>Comparing every item with every other item is typically <strong>O(n²)</strong>.</li>
<li>Repeatedly halving a sorted search range is <strong>O(log n)</strong>.</li>
</ul>
<pre><code class="language-text">find a value in an unsorted list:
check item 1 -&gt; item 2 -&gt; item 3 -&gt; ... -&gt; maybe item n
work grows roughly with n: O(n)</code></pre>
<p>Big-O helps compare approaches, but real performance also depends on memory layout, constants, I/O, and hardware.</p>
<p><strong>Practice:</strong> For an algorithm with a loop inside another loop, count how many comparisons it performs for 10 and 100 elements. Compare that with a single loop.</p>
<h3 id="35-data-structures">3.5 Data structures</h3>
<p>A data structure is a way of organizing information so certain operations are convenient.</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Structure</th><th scope="col">Simple analogy</th><th scope="col">Good for</th></tr></thead><tbody>
<tr><td>Array / dynamic array</td><td>Numbered seats in a row</td><td>Fast access by index</td></tr>
<tr><td>Linked list</td><td>A chain where each item points to the next</td><td>Insert/remove when you already have the link</td></tr>
<tr><td>Hash map</td><td>A labeled cabinet with a lookup rule</td><td>Fast average lookup by key</td></tr>
<tr><td>Stack</td><td>A pile of plates</td><td>Last item in is first item out</td></tr>
<tr><td>Queue</td><td>A line of people</td><td>First item in is first item out</td></tr>
<tr><td>Heap</td><td>A priority line</td><td>Repeatedly retrieve the highest/lowest priority</td></tr>
<tr><td>Tree</td><td>A hierarchy of folders</td><td>Organize parent/child relationships</td></tr>
<tr><td>Graph</td><td>A map of connected places</td><td>Model networks and dependencies</td></tr>
</tbody></table></div>
<p>No structure is best for every task. A C array has fast indexed access; a dynamic array can grow by allocating a larger block and copying elements, while inserting at the beginning may require moving many items. C does not provide a built-in hash map or container library, so interview practice should include implementing common structures with <code>struct</code>, arrays, and pointers.</p>
<p><strong>Practice problems:</strong> implement a stack using a fixed or dynamically allocated C array; use a circular-buffer queue to process tasks in arrival order; implement a hash table to count words; use BFS to find the fewest edges between two vertices.</p>
<h3 id="36-cpu-memory-caches-and-storage">3.6 CPU, memory, caches, and storage</h3>
<p>The CPU performs instructions. Registers hold tiny amounts of data close to the CPU. Caches hold recently used data. RAM is larger but farther away. Persistent storage keeps data after power is off.</p>
<pre><code class="language-text">fast, small
CPU registers
      |
CPU caches (L1 -&gt; L2 -&gt; L3)
      |
RAM
      |
SSD / persistent storage
slow, large</code></pre>
<p>The exact hierarchy differs by device. The principle is that nearby, recently used data is usually faster to access. Programs that access memory in a predictable order often use caches better.</p>
<p><strong>Analogy:</strong> a desk, a nearby shelf, a storage room, and an off-site archive. The farther away the item, the longer it generally takes to retrieve.</p>
<p><strong>Practice:</strong> Compare scanning a contiguous array with following random pointers through a linked list. Predict which accesses the CPU can prefetch more easily, then measure on a test program.</p>
<h3 id="37-operating-system-process-and-thread">3.7 Operating system, process, and thread</h3>
<p>The operating system manages shared computer resources and gives programs useful abstractions.</p>
<ul>
<li>A <strong>process</strong> is a running program with its own address space and resources.</li>
<li>A <strong>thread</strong> is an execution path inside a process. Threads in the same process share memory.</li>
<li><strong>Virtual memory</strong> gives each process an apparently private address space; the OS and hardware map it to physical memory.</li>
<li>A <strong>system call</strong> asks the OS to do something a normal application cannot do directly, such as read a file or create a process.</li>
</ul>
<pre><code class="language-text">Application thread
   | system call: read(file)
Operating system kernel
   | device request
Storage device</code></pre>
<p>This abstraction makes it possible for many programs to share hardware safely, but it does not make resources unlimited.</p>
<p><strong>Practice:</strong> Explain what happens when an application opens and reads a file. Identify which part is application code, which part is the kernel, and which part is hardware.</p>
<h3 id="38-concurrency-and-synchronization">3.8 Concurrency and synchronization</h3>
<p>Concurrency means multiple tasks make progress during overlapping periods. They may run on different CPU cores or take turns on one core.</p>
<p>A <strong>race condition</strong> occurs when the result depends on the timing/order of operations that access shared state.</p>
<pre><code class="language-text">Thread A reads counter = 0
Thread B reads counter = 0
Thread A writes counter = 1
Thread B writes counter = 1
Expected result after two increments: 2
Actual result: 1</code></pre>
<p>A POSIX mutex protects a critical section in Linux programs:</p>
<pre><code class="language-c">#include &lt;pthread.h&gt;

static pthread_mutex_t counter_mutex = PTHREAD_MUTEX_INITIALIZER;
int counter = 0;

void increment(void) {
    pthread_mutex_lock(&amp;counter_mutex);
    ++counter;
    pthread_mutex_unlock(&amp;counter_mutex);
}</code></pre>
<p>Check return codes in production code. A lock can prevent races, but locks can also be misused. Deadlock can happen if one thread waits for a lock held by another thread that is itself waiting.</p>
<p><strong>Practice:</strong> Draw two threads and two locks. Create an example where they acquire the locks in opposite order. Then fix it by imposing one global lock order.</p>
<h3 id="39-networking">3.9 Networking</h3>
<p>A network lets separate computers exchange messages. An IP address identifies a destination at the network layer. A port identifies a service on a machine. TCP provides a reliable ordered byte stream; UDP sends datagrams without TCP's delivery guarantees.</p>
<pre><code class="language-text">Client application -&gt; socket -&gt; TCP/IP stack -&gt; network
                                           -&gt; server TCP/IP stack -&gt; socket -&gt; server</code></pre>
<p>Even when using TCP, applications must handle timeouts, disconnects, retries, duplicate requests, and partial failures.</p>
<p><strong>Practice:</strong> Design a simple request/response protocol. Decide how the client knows a request timed out and whether retrying can accidentally perform an operation twice.</p>
<h3 id="310-storage-durability-and-recovery">3.10 Storage, durability, and recovery</h3>
<p>Storage systems preserve information and make it available again. A successful write should have a clearly defined meaning: did bytes reach a device cache, persistent media, or a replicated quorum?</p>
<p>Important ideas:</p>
<ul>
<li><strong>Durability:</strong> data remains available after the failures the system claims to tolerate.</li>
<li><strong>Consistency:</strong> readers see data according to a defined set of rules.</li>
<li><strong>Replication:</strong> keep copies on separate devices or machines.</li>
<li><strong>Checksum:</strong> detect some forms of accidental corruption.</li>
<li><strong>Recovery:</strong> restore a valid state after crash, restart, or device failure.</li>
<li><strong>Idempotency:</strong> repeating an operation has the same effect as doing it once.</li>
</ul>
<pre><code class="language-text">Application -&gt; storage API -&gt; cache/buffer -&gt; filesystem/block layer -&gt; device
                 |                    |
            request rules         persistence rules</code></pre>
<p>For a write-ahead log, a simplified idea is: record enough information to recover first, then apply the update. After a crash, replay or discard records according to the format's rules.</p>
<p><strong>Practice:</strong> A system crashes after recording a write but before updating its index. Explain how restart can decide what to replay. Identify what information the log must contain.</p>
<h3 id="311-embedded-systems-and-device-drivers">3.11 Embedded systems and device drivers</h3>
<p>An embedded system is a computer built into a larger product. It often has strict limits on time, memory, power, and hardware behavior.</p>
<ul>
<li><strong>Polling:</strong> repeatedly ask a device whether it is ready.</li>
<li><strong>Interrupt:</strong> the device signals the CPU when it needs attention.</li>
<li><strong>DMA:</strong> a device transfers data to/from memory without the CPU copying every byte.</li>
<li><strong>MMIO:</strong> device registers appear at special memory addresses.</li>
<li><strong>RTOS:</strong> an operating system designed to schedule tasks with timing constraints.</li>
</ul>
<pre><code class="language-text">CPU configures device registers
          |
          v
Device performs operation --DMA--&gt; RAM
          |
          +-- interrupt --&gt; CPU handles completion</code></pre>
<p>Drivers need to handle timeouts, ordering, concurrency, device removal/reset, malformed input, and error recovery. A design that works in the happy path may fail under interrupt races or during reset.</p>
<p><strong>Practice:</strong> Draw a sensor driver state machine: <code>OFF -&gt; INITIALIZING -&gt; READY -&gt; ERROR</code>. Define what happens when initialization times out or the device disconnects.</p>
<h3 id="312-gpu-programming-and-cuda">3.12 GPU programming and CUDA</h3>
<p>A GPU is designed to perform many similar operations in parallel. A CPU is optimized for flexible, sequential work and fast reaction to individual tasks. GPUs can be much faster when work is parallel and data movement is managed well.</p>
<p>Conceptually:</p>
<pre><code class="language-text">CPU prepares input
       |
       | copy input to GPU memory
       v
GPU launches many parallel threads
       |
       | copy result back
       v
CPU uses output</code></pre>
<p>A C implementation of vector addition on the CPU:</p>
<pre><code class="language-c">#include &lt;stddef.h&gt;

void add_vectors(const float *a, const float *b, float *result, size_t count) {
    for (size_t i = 0; i &lt; count; ++i) {
        result[i] = a[i] + b[i];
    }
}</code></pre>
<p>Each output element is independent, which makes the loop's work suitable for parallel execution. A GPU maps those elements onto many threads, but that mapping and the device launch cannot be expressed in portable ISO C. The NVIDIA CUDA guide is useful for understanding that model; its kernel examples are not C17 examples.</p>
<p>GPU performance depends on more than arithmetic. Data transfer, memory access patterns, occupancy, synchronization, and launch overhead all matter.</p>
<p><strong>Practice:</strong> In C, divide an array into chunks and simulate which worker would process each index. Explain how a real GPU implementation must handle a count that is not a multiple of its thread-group size and prevent two workers from writing the same output element.</p>
<h3 id="313-ai-and-machine-learning-systems">3.13 AI and machine-learning systems</h3>
<p>An AI model is a mathematical function whose parameters were learned from data. <strong>Training</strong> adjusts the parameters. <strong>Inference</strong> uses the trained parameters to produce outputs for new inputs.</p>
<ul>
<li>A <strong>tensor</strong> is a multi-dimensional array of numbers.</li>
<li>A <strong>batch</strong> groups multiple requests so hardware can process them together.</li>
<li><strong>Latency</strong> is how long one request takes.</li>
<li><strong>Throughput</strong> is how many requests or items are processed in a period.</li>
<li><strong>Quantization</strong> uses fewer bits for values to reduce memory or computation, with possible accuracy trade-offs.</li>
</ul>
<pre><code class="language-text">request -&gt; preprocessing -&gt; model/runtime -&gt; GPU kernels -&gt; postprocessing -&gt; response
                    |             |              |
                 CPU work     model memory    parallel compute</code></pre>
<p>AI systems engineering may involve model serving, batching, memory management, distributed inference, and performance—not necessarily inventing new model architectures. AI research/ML engineering is a separate specialization that requires deeper math, statistics, and model-training knowledge.</p>
<p><strong>Practice:</strong> A service receives small requests at low load and large batches at high load. Explain how batching might improve throughput but increase an individual request's waiting time.</p>
<h3 id="314-testing-debugging-and-reliability">3.14 Testing, debugging, and reliability</h3>
<ul>
<li><strong>Unit test:</strong> checks a small unit in isolation.</li>
<li><strong>Integration test:</strong> checks that multiple parts work together.</li>
<li><strong>Stress test:</strong> checks behavior under heavy load.</li>
<li><strong>Fault injection:</strong> deliberately creates failures to test recovery.</li>
<li><strong>Observability:</strong> logs, metrics, and traces help explain what a system is doing.</li>
<li><strong>Root-cause analysis:</strong> find the underlying cause, not just the visible symptom.</li>
</ul>
<p>When debugging, first make the failure reproducible if possible. Gather evidence, form one hypothesis at a time, change one variable, and record the result.</p>
<p><strong>Practice:</strong> A service's error rate rises only under load. List five possible causes, what evidence would distinguish them, and one safe test for each.</p>
<h3 id="315-senior-communication-and-technical-leadership">3.15 Senior communication and technical leadership</h3>
<p>Use a simple decision structure:</p>
<ol>
<li>What problem are we solving?</li>
<li>What constraints matter?</li>
<li>What options did we consider?</li>
<li>Why did we choose this option?</li>
<li>What can fail?</li>
<li>How will we test, monitor, and recover?</li>
<li>What did the outcome teach us?</li>
</ol>
<p>For interview stories, use <strong>STAR-L</strong>:</p>
<ul>
<li><strong>Situation:</strong> context.</li>
<li><strong>Task:</strong> what needed to happen.</li>
<li><strong>Action:</strong> what you personally did and why.</li>
<li><strong>Result:</strong> measurable outcome, when it can be shared.</li>
<li><strong>Learning:</strong> what you would repeat or change.</li>
</ul>
<p>Never invent metrics or claim another person's work as your own. If a work metric is confidential, describe the result qualitatively or use an approved, non-sensitive level of detail.</p>
<hr>
</section>
<section class="handbook-section">
<h2 id="4-three-stage-roadmap">4. Three-stage roadmap</h2>
<h3 id="stage-1-computer-science-and-programming-foundations-weeks-112">Stage 1 — Computer science and programming foundations (Weeks 1–12)</h3>
<p><strong>Goal:</strong> Build confidence from first principles: how programs are written and run, how memory works, how to reason about algorithms, and how an operating system manages a computer.</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Week</th><th scope="col">Main topic</th><th scope="col">Required output</th></tr></thead><tbody>
<tr><td>1</td><td>Programs, terminal, C17 compiler, editor, Git, and running a tiny C program</td><td>Build, run, change, and debug a small C program; make a local Git history</td></tr>
<tr><td>2</td><td>Variables, types, expressions, conditions, loops, functions, input/output</td><td>Command-line calculator with input validation and tests</td></tr>
<tr><td>3</td><td>Arrays, null-terminated strings, pointers, stack and heap</td><td>Explain the difference between a value, an address, and a pointer</td></tr>
<tr><td>4</td><td>Complexity, arrays, strings, searching, sorting</td><td>Compare a linear search with a faster search; measure both</td></tr>
<tr><td>5</td><td>Hash tables, sets, linked lists, stacks, queues using C structs and arrays</td><td>Implement each structure and explain its trade-offs</td></tr>
<tr><td>6</td><td>Recursion, binary search, trees, and heaps</td><td>Solve tree traversal and priority-queue problems</td></tr>
<tr><td>7</td><td>Graphs, BFS, DFS, topological order</td><td>Draw and traverse a dependency graph</td></tr>
<tr><td>8</td><td>Computer architecture: CPU, registers, instructions, memory hierarchy</td><td>Diagram a program's path from source code to CPU execution</td></tr>
<tr><td>9</td><td>Operating systems: process, thread, virtual memory, files</td><td>Explain what the OS provides to an application</td></tr>
<tr><td>10</td><td>Concurrency: races, locks, atomics, deadlocks</td><td>Write a small thread-safe counter and test it</td></tr>
<tr><td>11</td><td>Networking fundamentals: addresses, TCP/UDP, sockets, timeouts</td><td>Explain and diagram a request from client to server</td></tr>
<tr><td>12</td><td>Testing, debugging, review, and Stage 1 assessment</td><td>Complete a timed coding set and explain three topics without notes</td></tr>
</tbody></table></div>
<p><strong>Stage 1 checkpoint</strong></p>
<ul>
<li>Explain a program, function, variable, pointer, array, and memory address simply.</li>
<li>Solve familiar easy and medium problems without copying a solution.</li>
<li>Explain the time and memory cost of a simple algorithm.</li>
<li>Explain process vs. thread, stack vs. heap, and a race condition.</li>
<li>Compile, run, test, and debug a small program from the command line.</li>
</ul>
<p>If these feel difficult, extend Stage 1. Do not advance only because the calendar says so.</p>
<h3 id="stage-2-systems-storage-embedded-gpu-and-ai-foundations-weeks-1324">Stage 2 — Systems, storage, embedded, GPU, and AI foundations (Weeks 13–24)</h3>
<p><strong>Goal:</strong> Connect the fundamentals to the kinds of systems you have worked on and the roles you want to explore.</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Week</th><th scope="col">Main topic</th><th scope="col">Required output</th></tr></thead><tbody>
<tr><td>13</td><td>C memory ownership, object lifetime, allocation, cleanup, and error handling</td><td>Write a small C component that owns memory or a file and test every cleanup path</td></tr>
<tr><td>14</td><td>Linux system programming: files, processes, threads, IPC, system calls</td><td>Draw and explain a user-space program's path through the OS</td></tr>
<tr><td>15</td><td>Embedded systems and real-time concepts: interrupts, timers, scheduling</td><td>Draw an event-driven device state machine</td></tr>
<tr><td>16</td><td>Hardware/software interfaces: MMIO, DMA, I2C/SPI/UART, PCIe overview</td><td>Diagram a device request from CPU to hardware and back</td></tr>
<tr><td>17</td><td>Storage foundations: block/file/object, I/O path, filesystem basics</td><td>Draw a write path from application to persistent device</td></tr>
<tr><td>18</td><td>Storage correctness: durability, crash recovery, checksums, replication, RAID</td><td>Explain what happens if power fails during a write</td></tr>
<tr><td>19</td><td>Distributed systems: failure, consistency, replication, partitioning</td><td>Design a simple replicated key-value service on paper</td></tr>
<tr><td>20</td><td>System design method: requirements, API, capacity, bottlenecks, trade-offs</td><td>Complete one timed design discussion</td></tr>
<tr><td>21</td><td>GPU foundations: parallel work, warps/threads, memory hierarchy</td><td>Explain CPU/GPU differences and data movement</td></tr>
<tr><td>22</td><td>GPU execution model, CUDA concepts, and GPU performance</td><td>Implement vector addition in C on the CPU; diagram how GPU threads would divide the work</td></tr>
<tr><td>23</td><td>AI/ML vocabulary: model, tensor, training, inference, batch</td><td>Explain the path from input data to model output</td></tr>
<tr><td>24</td><td>AI systems: inference service, batching, latency, throughput, memory</td><td>Draw a simple inference-serving architecture and identify bottlenecks</td></tr>
</tbody></table></div>
<p><strong>Stage 2 checkpoint</strong></p>
<ul>
<li>Explain a storage or embedded component from input to output, including failure handling.</li>
<li>Explain DMA, interrupts, concurrency, and memory ownership using a concrete example.</li>
<li>Complete a system design that covers requirements, data flow, scaling, failure, and observability.</li>
<li>Explain how a simple GPU kernel maps many data elements to parallel work.</li>
<li>Explain the difference between an AI model and the software system that serves the model.</li>
</ul>
<p>You do not need a GPU to learn the core ideas. If you do not have authorized CUDA-capable hardware, study the programming model and use diagrams or available course exercises; do not buy hardware just for this roadmap.</p>
<h3 id="stage-3-senior-engineering-specialization-and-interview-readiness-weeks-2536">Stage 3 — Senior engineering, specialization, and interview readiness (Weeks 25–36)</h3>
<p><strong>Goal:</strong> Demonstrate technical judgment, operational ownership, communication, and consistent interview performance.</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Week</th><th scope="col">Main topic</th><th scope="col">Required output</th></tr></thead><tbody>
<tr><td>25</td><td>Testing strategy: unit, integration, stress, fault injection</td><td>Write a test plan for a storage or device component</td></tr>
<tr><td>26</td><td>Debugging and performance: profiling, latency, CPU, memory, I/O</td><td>Write a root-cause analysis for a toy failure or slow program</td></tr>
<tr><td>27</td><td>Reliability: SLOs, monitoring, overload, recovery, rollout</td><td>Design a safe rollout and rollback plan</td></tr>
<tr><td>28</td><td>Security basics: input validation, memory safety, access boundaries</td><td>Threat-model a small service or device interface</td></tr>
<tr><td>29</td><td>Low-level design: components, APIs, ownership, state machines</td><td>Design a bounded queue or device-management module</td></tr>
<tr><td>30</td><td>High-level design: service boundaries, scale, consistency, failure</td><td>Complete a second senior-level system design</td></tr>
<tr><td>31</td><td>Performance engineering and measured trade-offs</td><td>Benchmark a small program; explain what the measurement proves and does not prove</td></tr>
<tr><td>32</td><td>Technical leadership: decisions, reviews, mentoring, collaboration</td><td>Prepare truthful stories about influence and teamwork</td></tr>
<tr><td>33</td><td>Project deep dives: storage, embedded, and systems work</td><td>Explain two projects in 10 minutes each, with follow-up questions</td></tr>
<tr><td>34</td><td>Coding interview simulations</td><td>Complete two timed mocks and review mistakes</td></tr>
<tr><td>35</td><td>Design/behavioral interview simulations</td><td>Complete one design and one behavioral mock</td></tr>
<tr><td>36</td><td>Role targeting, final review, sustainable practice plan</td><td>Build a role-to-skill map and a next-90-day plan</td></tr>
</tbody></table></div>
<p><strong>Stage 3 checkpoint</strong></p>
<ul>
<li>In three consecutive mocks, communicate clearly, make progress, test assumptions, and respond constructively to hints or new constraints.</li>
<li>Present a system design with explicit trade-offs, failure modes, and operation/monitoring.</li>
<li>Explain your personal contribution to projects without taking credit for work you did not do.</li>
<li>Identify role-specific gaps honestly and make a plan to close them.</li>
</ul>
<p>Passing these checkpoints means you are better prepared; it does not guarantee a job offer.</p>
<h3 id="specialization-routing-after-the-shared-foundation">Specialization routing after the shared foundation</h3>
<p>Weeks 1–16 provide the common base. From Week 17 onward, keep DSA and communication practice in the schedule, but let the chosen role family determine which labs receive the most time:</p>
<ul>
<li><strong>Storage/systems:</strong> deepen file and block I/O, caching, write-ahead logging, crash consistency, replication, performance measurement, Linux tracing, and recovery testing.</li>
<li><strong>Embedded/device/driver:</strong> deepen real-time constraints, interrupt context, DMA ownership, memory-mapped I/O, device state machines, boot/update/rollback, and hardware failure diagnosis.</li>
<li><strong>GPU/AI systems:</strong> deepen parallel execution, memory hierarchy, batching, queueing, inference latency/throughput, GPU profiling, and accelerator failure handling. Add CUDA C++ practice if the target role requires kernels.</li>
<li><strong>Senior general software:</strong> deepen API and service design, data modeling, scaling, reliability, security, technical decision-making, and cross-team leadership.</li>
</ul>
<p>These are emphasis tracks, not separate prerequisites. Keep the shared foundation and replace only the less relevant advanced labs; do not skip C safety, testing, or communication.</p>
<hr>
</section>
<section class="handbook-section">
<h2 id="5-detailed-technical-lessons-and-worked-examples">5. Detailed technical lessons and worked examples</h2>
<p>The short introductions in Section 3 are a map, not a substitute for these worked lessons. For each subject, learn the model, implement a small C example, explain why it works, and test the boundary cases.</p>
<h3 id="51-a-repeatable-method-for-coding-interviews">5.1 A repeatable method for coding interviews</h3>
<p>Before coding, establish the contract:</p>
<ol>
<li>What are the input types, valid ranges, and output?</li>
<li>Can inputs be empty, duplicated, negative, sorted, or malformed?</li>
<li>What size can the input reach? Is an O(n²) method too slow?</li>
<li>Does the caller retain ownership of the input? Who owns returned memory?</li>
<li>What should happen on allocation failure or invalid input?</li>
</ol>
<p>Then describe a straightforward correct solution. Improve it only after identifying its bottleneck. While coding, explain the invariant that makes the algorithm correct. Finish by testing ordinary, boundary, and failure cases and state both time and auxiliary-space complexity.</p>
<p>For C17 specifically, check:</p>
<ul>
<li>Array lengths and capacities are represented with <code>size_t</code>; do not mix signed and unsigned values casually.</li>
<li>An expression such as <code>count * sizeof *items</code> can overflow before allocation. Validate the multiplication when sizes can be large.</li>
<li><code>malloc</code>/<code>realloc</code> can fail. Never overwrite the only pointer to an allocation with a failed <code>realloc</code> result.</li>
<li>Every pointer has a clear lifetime and owner. Define whether a function borrows memory or returns newly owned memory.</li>
<li>C strings end at <code>'\0'</code>; the allocated buffer must have room for the terminator.</li>
<li>Signed integer overflow is undefined behavior in C. Check arithmetic before it overflows.</li>
<li>Array indices must be validated before access; C does not perform bounds checks for you.</li>
</ul>
<p>When growing an allocation, keep the old pointer until <code>realloc</code> succeeds:</p>
<pre><code class="language-c">#include &lt;stdbool.h&gt;
#include &lt;stdint.h&gt;
#include &lt;stdlib.h&gt;

bool reserve_ints(int **items, size_t *capacity, size_t requested) {
    if (items == NULL || capacity == NULL ||
        requested &gt; SIZE_MAX / sizeof **items) {
        return false;
    }
    if (requested &lt;= *capacity) {
        return true;
    }

    int *grown = realloc(*items, requested * sizeof **items);
    if (grown == NULL) {
        return false;
    }
    *items = grown;
    *capacity = requested;
    return true;
}</code></pre>
<p>On failure, the caller's original allocation and capacity are unchanged. The caller still owns the allocation and must eventually <code>free(*items)</code>. A complete dynamic-array type must also track its logical length and ensure capacity is at least the length. The caller must initialize <code>*items</code> to either <code>NULL</code> or a valid allocation and initialize <code>*capacity</code> consistently; never pass an uninitialized or dangling pointer.</p>
<h3 id="52-complexity-how-to-reason-about-growth">5.2 Complexity: how to reason about growth</h3>
<p>Complexity estimates describe how work or memory grows with input size, not the number of seconds on one computer.</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Complexity</th><th scope="col">Common example</th><th scope="col">What happens when input doubles?</th></tr></thead><tbody>
<tr><td>O(1)</td><td>Read an array element by a valid index</td><td>Work stays about the same</td></tr>
<tr><td>O(log n)</td><td>Binary search in sorted data</td><td>Adds about one comparison</td></tr>
<tr><td>O(n)</td><td>Scan every element</td><td>Work roughly doubles</td></tr>
<tr><td>O(n log n)</td><td>Merge sort</td><td>Slightly more than doubles</td></tr>
<tr><td>O(n²)</td><td>Compare every pair</td><td>Work roughly quadruples</td></tr>
<tr><td>O(2^n)</td><td>Try every subset</td><td>Work grows very rapidly</td></tr>
</tbody></table></div>
<p>For n = 100,000, a single pass is practical in many settings; a nested pair comparison may require roughly 10 billion iterations. Constraints therefore help select an algorithm before coding.</p>
<p>An important subtlety is <strong>amortized complexity</strong>. Appending to a dynamic array is O(1) on most appends, but occasionally the array must allocate a larger buffer and copy all elements, which costs O(n). If capacity doubles each time, the total number of copied elements over many appends is bounded by a geometric series, so the average cost per append is O(1) amortized. Worst-case cost for one append remains O(n).</p>
<p>Always distinguish:</p>
<ul>
<li><strong>Time complexity:</strong> number of operations as input grows.</li>
<li><strong>Auxiliary space:</strong> extra memory used beyond the input and required output.</li>
<li><strong>Total space:</strong> input, output, and extra memory together.</li>
<li><strong>Worst-case vs. average-case:</strong> hash lookup is expected O(1) with a good hash and controlled load factor, but can degrade to O(n) under heavy collisions.</li>
</ul>
<h3 id="53-arrays-hashing-and-prefix-sums">5.3 Arrays, hashing, and prefix sums</h3>
<p>Arrays store elements contiguously. This gives O(1) indexing and good cache locality, but inserting in the middle generally requires shifting later elements. A hash table adds a mapping from a key to a bucket. Different keys can map to the same bucket, so a correct implementation needs collision handling, such as separate chaining or open addressing.</p>
<p>For a <strong>two-sum</strong> problem, scanning every pair costs O(n²). A hash table can store values already seen: for each value x, look for target - x; if absent, insert x. This is expected O(n) time and O(n) extra space. The important interview details are whether the table returns indices or values, how duplicates work, whether target - x can overflow, and whether the table distinguishes an empty slot from a stored zero.</p>
<p>For <strong>prefix sums</strong>, define prefix[0] = 0 and prefix[i + 1] = prefix[i] + values[i]. Then the sum of half-open range [left, right) is prefix[right] - prefix[left]. A range-sum query becomes O(1) after O(n) preprocessing. Use a sufficiently wide signed type for sums and check overflow if the input constraints do not prove safety.</p>
<p>These are typical operation costs; a hash table's O(1) is expected, not a worst-case guarantee:</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Structure</th><th scope="col">Read/search</th><th scope="col">Insert</th><th scope="col">Remove</th><th scope="col">Main trade-off</th></tr></thead><tbody>
<tr><td>Unsorted array</td><td>O(n) search, O(1) index</td><td>O(1) at end if capacity exists</td><td>O(n) if order must remain</td><td>Compact and cache-friendly</td></tr>
<tr><td>Sorted array</td><td>O(log n) search</td><td>O(n)</td><td>O(n)</td><td>Fast lookup, expensive updates</td></tr>
<tr><td>Singly linked list</td><td>O(n)</td><td>O(1) after known node</td><td>O(1) after known previous node</td><td>Flexible links, poor random access</td></tr>
<tr><td>Hash table</td><td>O(1) expected</td><td>O(1) expected</td><td>O(1) expected</td><td>Needs hashing, collision handling, and extra capacity</td></tr>
<tr><td>Binary heap</td><td>O(1) peek at root</td><td>O(log n)</td><td>O(log n) remove root</td><td>Good for repeated priority selection</td></tr>
<tr><td>Balanced search tree</td><td>O(log n)</td><td>O(log n)</td><td>O(log n)</td><td>Maintains sorted order with more implementation complexity</td></tr>
<tr><td>Stack / queue</td><td>O(1) top/front</td><td>O(1)</td><td>O(1)</td><td>Restricted access order simplifies operations</td></tr>
</tbody></table></div>
<h3 id="54-pointers-linked-structures-and-ownership">5.4 Pointers, linked structures, and ownership</h3>
<p>A linked-list node stores a value and a pointer to another node. Inserting after a known node can be O(1), but finding a position is O(n), and nodes are scattered in memory, so traversal often has worse cache behavior than an array.</p>
<p>Here is the core pointer-reversal algorithm. It uses three pointers so that the next node is saved before the current link is changed:</p>
<pre><code class="language-c">#include &lt;stddef.h&gt;

typedef struct Node {
    int value;
    struct Node *next;
} Node;

Node *reverse_list(Node *head) {
    Node *previous = NULL;
    Node *current = head;

    while (current != NULL) {
        Node *next = current-&gt;next;
        current-&gt;next = previous;
        previous = current;
        current = next;
    }
    return previous;
}</code></pre>
<p>The loop invariant is: <code>previous</code> is the reversed prefix already processed, and <code>current</code> begins the untouched suffix. Each node is visited once, so time is O(n) and extra space is O(1). Test an empty list, one node, two nodes, and a longer list. This function only changes links; it does not allocate or free nodes, so ownership remains with the caller.</p>
<p>In C, document ownership at API boundaries. A function that receives a <code>Node *</code> might only borrow it, mutate it, or take ownership; those are different contracts. Do not free memory that the caller still owns. Do not return a pointer to a local stack variable.</p>
<h3 id="55-stacks-queues-and-ring-buffers">5.5 Stacks, queues, and ring buffers</h3>
<p>A stack is last-in-first-out; a queue is first-in-first-out. A ring buffer stores a fixed number of elements and wraps its indexes to the beginning. It avoids shifting elements and is useful for device data, network packets, and bounded work queues.</p>
<p>This single-threaded fixed-capacity C queue uses <code>head</code> and <code>size</code>; the next insertion position is <code>(head + size) % capacity</code>:</p>
<pre><code class="language-c">#include &lt;stdbool.h&gt;
#include &lt;stddef.h&gt;

#define QUEUE_CAPACITY 64

typedef struct {
    int items[QUEUE_CAPACITY];
    size_t head;
    size_t size;
} IntQueue;

bool enqueue(IntQueue *queue, int value) {
    if (queue == NULL || queue-&gt;size == QUEUE_CAPACITY) {
        return false;
    }
    size_t tail = (queue-&gt;head + queue-&gt;size) % QUEUE_CAPACITY;
    queue-&gt;items[tail] = value;
    ++queue-&gt;size;
    return true;
}

bool dequeue(IntQueue *queue, int *value_out) {
    if (queue == NULL || value_out == NULL || queue-&gt;size == 0) {
        return false;
    }
    *value_out = queue-&gt;items[queue-&gt;head];
    queue-&gt;head = (queue-&gt;head + 1) % QUEUE_CAPACITY;
    --queue-&gt;size;
    return true;
}</code></pre>
<p>Both operations are O(1). This example is not thread-safe: concurrent producers or consumers need synchronization and a carefully defined memory-ordering design. In an interrupt handler, blocking locks and OS calls may be forbidden; use only operations approved for that execution context.</p>
<h3 id="56-binary-search-and-its-invariant">5.6 Binary search and its invariant</h3>
<p>Binary search requires sorted input. It repeatedly discards half of the remaining candidate range. The safest version uses a half-open interval <code>[low, high)</code>: <code>low</code> is included and <code>high</code> is excluded. Its invariant is that the desired lower-bound position remains inside that interval.</p>
<pre><code class="language-c">#include &lt;stddef.h&gt;

size_t lower_bound_int(const int *values, size_t count, int target) {
    size_t low = 0;
    size_t high = count;

    while (low &lt; high) {
        size_t middle = low + (high - low) / 2;
        if (values[middle] &lt; target) {
            low = middle + 1;
        } else {
            high = middle;
        }
    }
    return low;
}</code></pre>
<p>The precondition is that <code>values</code> points to at least <code>count</code> valid integers whenever <code>count &gt; 0</code>. The result is the first index whose value is at least <code>target</code>, or <code>count</code> if no such element exists. Check <code>count == 0</code> before dereferencing; this implementation does so naturally because the loop does not execute. Time is O(log n), extra space O(1). The expression <code>low + (high - low) / 2</code> avoids overflow that can occur in <code>(low + high) / 2</code>.</p>
<h3 id="57-trees-graphs-and-traversal">5.7 Trees, graphs, and traversal</h3>
<p>A tree is a connected structure with no cycles; a general graph may have cycles, self-edges, and disconnected components. Decide whether the input is directed or undirected and whether duplicate edges are possible before choosing a representation.</p>
<ul>
<li><strong>Adjacency list:</strong> stores each vertex's neighbors; space O(V + E), usually best for sparse graphs.</li>
<li><strong>Adjacency matrix:</strong> stores whether every pair has an edge; space O(V²), fast O(1) edge checks, useful for dense or small graphs.</li>
<li><strong>BFS:</strong> uses a queue and visits vertices in layers; gives shortest path length in an unweighted graph, O(V + E).</li>
<li><strong>DFS:</strong> uses recursion or an explicit stack; useful for reachability, components, and cycle reasoning, O(V + E).</li>
<li><strong>Topological order:</strong> applies only to a directed acyclic graph. Kahn's algorithm repeatedly removes a zero-indegree vertex; if fewer than V vertices are removed, a cycle exists.</li>
</ul>
<p>For any traversal, mark a vertex visited when it is scheduled, not only when it is removed from the queue. Otherwise the same vertex can be queued many times. In C, allocate visited state and queues using the vertex count, check allocation failures, and guard multiplication such as <code>vertex_count * sizeof *visited</code>.</p>
<p>For weighted nonnegative edges, Dijkstra's algorithm uses a min-heap and runs in O((V + E) log V) with an adjacency list. It does not work with negative edges. For negative edges, choose an algorithm such as Bellman-Ford and account for its O(VE) cost and negative-cycle detection.</p>
<h3 id="58-heaps-intervals-and-scheduling">5.8 Heaps, intervals, and scheduling</h3>
<p>A binary heap is a complete binary tree stored in an array. For zero-based index i, children are <code>2*i + 1</code> and <code>2*i + 2</code>, and parent is <code>(i - 1) / 2</code> for i &gt; 0. A min-heap gives access to the smallest item in O(1); insertion and removal cost O(log n). Building a heap from n items can be done in O(n), not O(n log n).</p>
<p>Heaps are useful for top-K problems, merging sorted streams, event scheduling, and Dijkstra's algorithm. For example, to find the k largest values, maintain a min-heap of at most k items: insert until full, then replace the root only when a larger value arrives. Time is O(n log k), extra space O(k).</p>
<p>Intervals require an explicit endpoint convention: are they closed <code>[a,b]</code> or half-open <code>[a,b)</code>? For meeting-room counts, sort start and end times; when an end time is less than or equal to the next start, the room can be reused for half-open intervals. Clarify this in interviews—equal endpoints change the answer.</p>
<h3 id="59-dynamic-programming-and-backtracking">5.9 Dynamic programming and backtracking</h3>
<p>Dynamic programming (DP) is useful when a problem has overlapping subproblems and optimal substructure. Design it in this order:</p>
<ol>
<li>Define the state in one sentence.</li>
<li>Write the recurrence using smaller states.</li>
<li>Define base cases.</li>
<li>Choose an evaluation order so dependencies are ready.</li>
<li>Estimate the number of states and work per state.</li>
<li>Reduce memory only after the recurrence is correct.</li>
</ol>
<p>For minimum coin change, <code>dp[x]</code> can mean the fewest coins needed to make amount x. Set <code>dp[0] = 0</code>; for each amount x, consider each coin c &lt;= x and update <code>dp[x] = min(dp[x], dp[x-c] + 1)</code>. With A amounts and C coin types, time is O(AC), space O(A). Use a sentinel that cannot overflow when adding one.</p>
<p>Backtracking explores choices, then undoes the choice. A subset search has up to 2^n leaves, so pruning matters. Make the state change, recurse, and restore the state on return; forgetting the restore step leaks one branch's choices into another. Test duplicate inputs because they can generate duplicate results unless the algorithm deliberately skips them.</p>
<h3 id="510-c-integer-bit-and-binary-format-safety">5.10 C integer, bit, and binary-format safety</h3>
<p>Use unsigned integer types for bit masks and raw bit fields. Shift counts must be less than the width of the promoted left operand. Shifting a negative signed value or overflowing signed arithmetic can invoke undefined behavior. Prefer fixed-width types such as <code>uint32_t</code> when the external format specifies an exact width.</p>
<p>When parsing a packet or file record, do not cast an arbitrary byte pointer to a structure and assume alignment, padding, and byte order match. Read fields explicitly, validate the available length before each read, convert endianness deliberately, and reject impossible lengths before allocation. Check that <code>offset + field_size</code> cannot overflow; a safer check is <code>field_size &lt;= total_size - offset</code> after first proving <code>offset &lt;= total_size</code>.</p>
<h3 id="511-processes-threads-and-synchronization">5.11 Processes, threads, and synchronization</h3>
<p>A process has an address space and OS-managed resources; a thread is an execution path sharing that process's memory. A context switch lets the OS schedule another task. A system call crosses from user mode into the kernel to request a protected operation.</p>
<p>Use a mutex when a group of operations must appear indivisible to other threads. Use an atomic for a single shared value only when the required memory-ordering semantics are understood. An atomic counter does not automatically make a larger multi-field invariant safe. A condition variable lets a thread sleep until a predicate may have changed; always wait in a loop that rechecks the predicate because wakeups do not guarantee the condition is true.</p>
<p>Deadlock requires a cycle of waiting. Common prevention techniques are a global lock order, reducing nested locks, and avoiding callbacks while holding locks. Also analyze starvation, priority inversion, cancellation, and shutdown: a design that is race-free can still hang or fail to make progress.</p>
<h3 id="512-networking-and-durable-storage">5.12 Networking and durable storage</h3>
<p>TCP is a byte stream, not a message protocol. One <code>send</code> or <code>recv</code> call may process fewer bytes than requested. Correct code loops until a full header/payload is transferred, EOF occurs, an error occurs, or a deadline expires. A timeout does not prove that the server did not perform the request; retries need an idempotency key or another duplicate-protection rule.</p>
<p>For durable storage, separate:</p>
<ul>
<li><strong>Atomicity:</strong> after a crash, an operation appears wholly applied or not applied.</li>
<li><strong>Durability:</strong> acknowledged data survives the failures promised by the design.</li>
<li><strong>Consistency:</strong> invariants remain true after each committed operation.</li>
</ul>
<p>A write-ahead log commonly records a checksummed, length-delimited record before applying the corresponding index update. On restart, the system scans records, validates lengths and checksums, and replays only complete records. The exact point at which data is durable depends on the OS, filesystem, device cache, flush/barrier behavior, and hardware guarantees; calling <code>write</code> alone does not universally mean data reached persistent media.</p>
<h3 id="513-embedded-driver-gpu-and-ai-system-reasoning">5.13 Embedded, driver, GPU, and AI-system reasoning</h3>
<p>In a device driver, define the state machine before writing handlers. Track states such as <code>RESET</code>, <code>INITIALIZING</code>, <code>READY</code>, <code>IN_FLIGHT</code>, and <code>ERROR</code>; specify allowed transitions, timeouts, reset behavior, and ownership of DMA buffers. An interrupt handler should do the minimum bounded work required, acknowledge the device correctly, and defer long work when the OS permits. Register access may require platform-specific ordering rules; ordinary C <code>volatile</code> does not by itself provide inter-thread synchronization or a universal hardware memory barrier.</p>
<p>For GPUs, first ask whether the work is parallel enough to amortize launch and transfer overhead. Adjacent threads should generally access adjacent memory addresses to improve coalescing. Divergent branches within a warp can serialize execution. These are execution-model concepts; the C exercises in this guide model the work on the CPU and do not claim to launch a GPU kernel.</p>
<p>For inference services, distinguish model computation from service overhead. Preprocessing, queuing, batching, memory copies, model loading, postprocessing, and network time can dominate. Batching may improve throughput while increasing waiting time; measure a latency distribution (including tail latency), throughput, memory use, and error behavior rather than only average kernel time.</p>
<h3 id="514-testing-debugging-and-performance">5.14 Testing, debugging, and performance</h3>
<p>For each C function, test normal inputs, empty inputs, one-element inputs, duplicates, maximum supported sizes, invalid arguments, allocation failure where practical, and arithmetic boundaries. Use assertions for internal invariants, but return explicit errors for invalid external input. Keep tests deterministic unless testing concurrency or timing behavior deliberately.</p>
<p>Useful local tools include compiler warnings, AddressSanitizer, UndefinedBehaviorSanitizer, a debugger, a profiler, and a fuzzer for parsers. Tool availability varies by compiler and platform. A sanitizer finding is evidence of a defect to investigate, not proof that unreported code is safe.</p>
<p>When a program is slow, measure first. Profile to locate where time is spent; change one bottleneck; rerun the same workload; compare correctness and performance. Report the workload, compiler options, machine, number of runs, and variation. Avoid optimizing a microbenchmark that does not represent the real workload.</p>
<h3 id="515-design-and-senior-level-explanation">5.15 Design and senior-level explanation</h3>
<p>For a system-design answer, proceed from requirements to constraints, API, data model, components, capacity, failure modes, security boundaries, observability, and trade-offs. State assumptions explicitly and ask which requirement matters most when requirements conflict.</p>
<p>For a project deep dive, explain the problem and impact, your individual responsibility, the architecture, alternatives you rejected, the hardest failure, how you tested and operated the change, and what you learned. A senior answer is not just a diagram: it demonstrates ownership and explains how the system behaves when assumptions fail.</p>
<h3 id="516-real-world-walkthroughs-connect-the-fundamentals">5.16 Real-world walkthroughs: connect the fundamentals</h3>
<p>The following are deliberately small, invented examples of real engineering situations. They are not descriptions of any employer's confidential systems. For each one, trace the data, identify the owner of every resource, state what can fail, and describe how you would test the behavior.</p>
<h4 id="example-1-a-battery-powered-temperature-logger">Example 1: A battery-powered temperature logger</h4>
<p>A device samples a temperature sensor once per second and stores readings for later upload.</p>
<ol>
<li>A timer triggers the sampling task. The driver starts an I2C transaction; it checks the returned status and times out instead of waiting forever.</li>
<li>The sensor returns a signed raw measurement. The driver validates the response length and converts the raw value using the sensor's documented scale and offset. Keep enough precision; do not silently truncate a fractional temperature.</li>
<li>The task adds a timestamp and status to a <code>struct</code> sample, then puts it into a bounded ring buffer. If the buffer is full, the design must choose explicitly: drop the newest sample, drop the oldest, pause sampling, or signal an error.</li>
<li>A storage task removes samples and appends records to a file or flash log. A later network task uploads a batch and marks it acknowledged only after the server confirms the operation.</li>
</ol>
<p>This one flow uses C types, structures, pointer ownership, I2C, timers, task scheduling, queues, storage, network retries, and battery/performance trade-offs. Test sensor timeout, malformed data, full queue, low battery, storage-full, reboot during write, and retry after a lost response. A timestamp and sequence number help distinguish a missing sample from a duplicate upload.</p>
<h4 id="example-2-safely-decoding-a-network-packet">Example 2: Safely decoding a network packet</h4>
<p>Imagine a packet starts with a 4-byte big-endian payload length. A careless parser reads the length, allocates that many bytes, and then copies without proving the packet contains them. A malicious or corrupted length can cause an out-of-bounds read, a huge allocation, or integer overflow.</p>
<p>The first operation should decode only after verifying that all four header bytes exist:</p>
<pre><code class="language-c">#include &lt;stdbool.h&gt;
#include &lt;stddef.h&gt;
#include &lt;stdint.h&gt;

bool read_be_u32(const unsigned char *bytes, size_t length,
                 size_t offset, uint32_t *value_out) {
    if (bytes == NULL || value_out == NULL ||
        offset &gt; length || length - offset &lt; 4) {
        return false;
    }

    *value_out = ((uint32_t)bytes[offset] &lt;&lt; 24) |
                 ((uint32_t)bytes[offset + 1] &lt;&lt; 16) |
                 ((uint32_t)bytes[offset + 2] &lt;&lt; 8) |
                 (uint32_t)bytes[offset + 3];
    return true;
}</code></pre>
<p>After decoding, compare the payload length with both the protocol maximum and the bytes actually available. Before allocating <code>count * element_size</code>, check that the multiplication fits in <code>size_t</code>. Do not cast the input buffer to a C structure: padding, alignment, and host endianness may not match the wire format.</p>
<p>Tests: zero-length packet, 1/2/3-byte header, exact valid header, maximum allowed payload, one byte over the maximum, truncated payload, and arithmetic boundary values. The security lesson is general: validate the boundary before dereferencing or allocating.</p>
<h4 id="example-3-reading-a-framed-record-from-a-socket-or-file">Example 3: Reading a framed record from a socket or file</h4>
<p>TCP and many file APIs can return fewer bytes than requested without indicating an error. If a protocol needs a 12-byte header, one <code>read</code> call returning 5 bytes is not necessarily a failure; the remaining 7 bytes may arrive later.</p>
<p>For POSIX code, a helper can make the contract explicit: return 1 when the entire requested amount was read, 0 if EOF arrived early, and -1 for an error. The caller must treat early EOF as an incomplete record.</p>
<pre><code class="language-c">#include &lt;errno.h&gt;
#include &lt;limits.h&gt;
#include &lt;stddef.h&gt;
#include &lt;sys/types.h&gt;
#include &lt;unistd.h&gt;

int read_exact(int fd, void *buffer, size_t length) {
    unsigned char *bytes = buffer;
    size_t completed = 0;

    while (completed &lt; length) {
        size_t request = length - completed;
        if (request &gt; (size_t)SSIZE_MAX) {
            request = (size_t)SSIZE_MAX;
        }

        ssize_t result = read(fd, bytes + completed, request);
        if (result == 0) {
            return 0;
        }
        if (result &lt; 0) {
            if (errno == EINTR) {
                continue;
            }
            return -1;
        }
        completed += (size_t)result;
    }
    return 1;
}</code></pre>
<p>The caller must provide a writable buffer of at least <code>length</code> bytes and a valid descriptor; in production, also define a deadline because a peer can send one byte and then stop. For a socket, nonblocking I/O and cancellation require a different event-loop contract. A write helper needs the same partial-progress logic. This is why a protocol parser should be separated from the transport code: one validates bytes; the other obtains them.</p>
<h4 id="example-4-a-multi-threaded-telemetry-pipeline">Example 4: A multi-threaded telemetry pipeline</h4>
<p>Suppose one thread receives device events while another writes them to disk. A plain shared <code>count</code> and array are unsafe: the producer can overwrite a slot while the consumer reads it, or both can update the queue index concurrently.</p>
<p>A mutex-protected bounded queue makes each enqueue/dequeue transition atomic. With condition variables, the consumer waits in a loop while the queue is empty; producers signal after adding an item. The loop matters because a wake-up only means “check again,” not “the queue definitely has data.” During shutdown, set a stop flag while holding the same mutex, broadcast to waiters, and decide whether queued work must be drained or discarded.</p>
<p>Measure queue depth, oldest-item age, dropped-event count, and write latency. If the consumer is slower than the producer for a sustained period, a larger queue only delays the failure; it does not fix insufficient throughput. For an interrupt handler, do not blindly use a blocking mutex: the OS and hardware context determine which operations are legal.</p>
<h4 id="example-5-a-durable-storage-update">Example 5: A durable storage update</h4>
<p>Consider updating a key-value index on disk. A naive implementation overwrites the old record and then updates the index. If power fails halfway through, the index may point to a partial record.</p>
<p>A simplified write-ahead-log protocol is:</p>
<ol>
<li>Build a record containing a version, length, key, value, and checksum.</li>
<li>Append the complete record to the log and request the platform's required persistence operation.</li>
<li>Only after the record is durable, update the in-memory index and acknowledge success.</li>
<li>On restart, scan records, verify lengths/checksums, and replay complete committed records.</li>
</ol>
<p>Draw crash points before and after each step. A crash before durable logging should leave the old value; a crash after the durable record but before index update should be repaired by replay. A partial trailing record should be detected and handled according to the log format. The exact flush operation is OS/filesystem/device specific, so the design must state its assumptions instead of claiming that an ordinary <code>write</code> always guarantees persistence.</p>
<h4 id="example-6-choosing-an-algorithm-for-a-support-dashboard">Example 6: Choosing an algorithm for a support dashboard</h4>
<p>A dashboard stores one million event records and repeatedly asks for the number of events in time range <code>[a,b)</code>. Scanning all records for every query is O(n) per query. If the events are sorted by timestamp, binary search finds the first timestamp at least <code>a</code> and the first timestamp at least <code>b</code>; subtracting indices gives the count in O(log n) per query.</p>
<p>If the dashboard instead asks for the sum of a numeric field across many static ranges, prefix sums give O(1) range queries after O(n) preprocessing. If records arrive continuously and old values must be removed, a fixed-size sliding window or a tree structure may fit better. The key is to derive the data structure from the operation mix, update frequency, memory limit, and latency target—not to choose a structure because it is familiar.</p>
<p>In C, consider whether the event array is sorted, whether timestamps can tie, how the range endpoints are defined, and whether a sum can overflow. Test empty data, all timestamps equal to an endpoint, a query outside the stored range, and a very large sum.</p>
<h4 id="example-7-finding-a-cache-related-performance-problem">Example 7: Finding a cache-related performance problem</h4>
<p>A storage component reads a large table. One implementation walks a contiguous array; another follows a linked list whose nodes were allocated over time. Both visit n records and are O(n), but the array may be much faster because neighboring values share cache lines and hardware prefetch can recognize sequential access. Pointer chasing may require a dependent memory access for every node.</p>
<p>Do not conclude from theory alone. Build a representative C benchmark, use the same number of records and equivalent work, warm up if appropriate, run multiple trials, and profile cache misses and time. Prevent the compiler from removing the work. Then test the actual application because allocator behavior, data size, NUMA placement, and competing threads can change results.</p>
<p>The lesson: Big-O rules out obviously poor growth; profiling explains constant factors and hardware effects. Report both the asymptotic complexity and measured conditions.</p>
<h4 id="example-8-deciding-whether-work-belongs-on-a-gpu">Example 8: Deciding whether work belongs on a GPU</h4>
<p>Suppose a CPU must add two arrays of 128 floating-point values once. Moving inputs to a GPU, launching a kernel, and copying the result back may cost more than the addition itself. If the same operation runs over millions of values or is part of a larger GPU-resident pipeline, the transfer cost can be amortized.</p>
<p>The C-only exercise is to divide an array into chunks, count the operations and bytes moved, and compare the CPU loop with a hypothetical parallel execution model. Draw each thread's input and output index and prove that every output is written exactly once. Then discuss coalesced memory access, branch divergence, synchronization, occupancy, and launch overhead. This teaches the reasoning without pretending the ISO C code launches NVIDIA GPU threads.</p>
<h4 id="example-9-an-inference-serving-service">Example 9: An inference-serving service</h4>
<p>A request arrives with text. The service validates it, tokenizes it, places it in a queue, selects a batch, invokes a model runtime, and returns generated tokens. Each stage has a different cost and failure mode: malformed input, queue overload, model load failure, device out-of-memory, cancellation, or partial generation.</p>
<p>Batching improves accelerator utilization but makes an early request wait for later requests or a batch timeout. Larger batches also increase memory use. For autoregressive language generation, the KV cache grows with sequence length and concurrent requests; a service can run out of memory even when model weights fit. Measure queue delay separately from compute time, plus p50/p95/p99 latency, tokens per second, throughput, memory, cancellation rate, and output-quality constraints.</p>
<p>For a C exercise, implement a bounded request queue and a batch scheduler simulator. Give requests arrival times, sizes, and deadlines; compare fixed-size batching with a short timeout-based batch. Do not paste private prompts, model data, or internal logs into an unapproved tool.</p>
<h4 id="example-10-a-replicated-configuration-service">Example 10: A replicated configuration service</h4>
<p>A service stores a small configuration value on three machines. A client writes a new value while one machine is disconnected. If the service acknowledges after only one copy, it may lose the update when that machine fails. If it waits for all three, one unavailable machine blocks writes.</p>
<p>Before choosing a protocol, define the guarantee: can clients see stale values, must acknowledged writes survive one machine failure, and should reads remain available during a partition? A quorum policy may allow two of three replicas to make progress, but the read/write protocol must ensure the required overlap and version ordering. A timeout only means the response did not arrive in time; the write may still have committed.</p>
<p>Draw the healthy case, one-node failure, and network-partition case. Define request IDs so a client retry does not apply the same logical update twice. Add metrics for leader changes, replication lag, rejected writes, stale reads, and recovery time.</p>
<h4 id="example-11-testing-a-firmware-update">Example 11: Testing a firmware update</h4>
<p>A device downloads a signed firmware image, checks its size and signature, writes it to an inactive slot, verifies the written image, then switches boot selection. If power fails during download or flash programming, the old slot should still boot. If the new firmware starts but fails a health check, a boot counter or watchdog can trigger rollback.</p>
<p>Create tests for truncated downloads, wrong signatures, full storage, power loss after every state transition, corrupted written bytes, repeated update requests, and rollback itself failing. A success-path-only test does not establish recoverability. The design should state which component owns the update state and how the device determines that the new image is healthy.</p>
<h4 id="example-12-turning-a-production-incident-into-a-senior-answer">Example 12: Turning a production incident into a senior answer</h4>
<p>Suppose a service's p99 write latency rises after a release while average latency remains normal. First establish the time window and affected population. Compare the release, workload, queue depth, device latency, retry rate, and error rate. Form competing hypotheses—for example, a lock-contention regression, increased flush frequency, or a slower device path—and select the next measurement that distinguishes them.</p>
<p>Mitigate safely if user impact is ongoing: stop a rollout, shed nonessential work, or roll back if the change is reversible and rollback risk is understood. Preserve evidence, communicate impact and uncertainty, verify recovery, and follow up with a test or guardrail. A strong interview answer explains your own decisions, the alternatives, the safety checks, and what changed afterward—not only that “we fixed performance.”</p>
<h3 id="real-example-mastery-check">Real-example mastery check</h3>
<p>Choose any three scenarios and write a one-page design for each. Include the normal data flow, a diagram, a C-level component/API, memory/resource ownership, two failure cases, tests, and measurable success criteria. Explain the design aloud in five minutes, then answer “what happens if this part fails?” at every boundary.</p>
<hr>
</section>
<section class="handbook-section">
<h2 id="6-dsa-interview-curriculum-and-140-question-bank">6. DSA interview curriculum and 140-question bank</h2>
<h3 id="how-to-use-this-bank">How to use this bank</h3>
<p>These are <strong>140 non-fundamental coding prompts</strong> grouped by reusable interview pattern. They are original paraphrases of common problem families, not a verbatim dump of company interview questions and not a statistically ranked list. The public evidence does not justify saying a specific prompt is asked by every company or appears at a precise frequency. The category order is a recommended learning progression, not an official difficulty rating; some prompts have harder variants than their short descriptions suggest.</p>
<p>The general coding set is relevant to roles at Google, Microsoft, Amazon, Meta, Apple, Netflix, Oracle, and many other software organizations, depending on team and level. For NVIDIA, AMD, Qualcomm, Arm, and Cisco systems/device roles, keep that set but give additional practice to pointer correctness, bit manipulation, parsing, bounded queues, memory constraints, concurrency, and hardware-adjacent state machines. These are preparation priorities, not promises about an individual interview loop.</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Company</th><th scope="col">Useful preparation emphasis for the role families discussed</th><th scope="col">Important qualification</th></tr></thead><tbody>
<tr><td>Google</td><td>Graphs, trees, arrays/strings, dynamic programming, complexity, and design for senior roles</td><td>Team and level change the interview mix</td></tr>
<tr><td>Microsoft</td><td>General DSA, trees/graphs, testing, communication, and system design</td><td>Follow the specific role's current interview guidance</td></tr>
<tr><td>Amazon</td><td>Arrays, trees, graphs, heaps, system design, and behavioral examples</td><td>Behavioral evaluation is distinct from coding preparation</td></tr>
<tr><td>Meta</td><td>Arrays/hash tables, trees, graphs, intervals, and system design</td><td>Public reports are role- and team-dependent</td></tr>
<tr><td>Apple</td><td>General DSA plus OS, performance, or device-specific topics for platform roles</td><td>Hardware, software, and services teams can differ substantially</td></tr>
<tr><td>Netflix</td><td>General coding plus distributed-system design, reliability, and ownership for senior service roles</td><td>Not every team uses the same interview loop</td></tr>
<tr><td>NVIDIA</td><td>C/system fundamentals, memory, concurrency, performance, parallelism, and role-relevant DSA</td><td>GPU-kernel roles may require CUDA-specific skills beyond a C-only plan</td></tr>
<tr><td>Oracle</td><td>General DSA plus backend, database, or distributed-system design as relevant</td><td>Product area and level matter</td></tr>
<tr><td>Cisco</td><td>Networking fundamentals, graphs, C/system topics, and role-specific DSA</td><td>Networking/product teams have different emphasis</td></tr>
<tr><td>Qualcomm</td><td>C, memory, bit operations, embedded/real-time concepts, concurrency, and DSA</td><td>Device and platform teams vary</td></tr>
<tr><td>AMD</td><td>C/system fundamentals, architecture, performance, parallelism, and DSA</td><td>Driver, GPU, and platform roles differ</td></tr>
<tr><td>Arm</td><td>C, architecture, embedded/OS concepts, performance, and DSA</td><td>The exact role description should drive specialization</td></tr>
</tbody></table></div>
<p>For every prompt, write a C17 solution and include:</p>
<ol>
<li>A clear function contract: input, output, ownership, and error behavior.</li>
<li>A correct simple approach, followed by the optimized approach.</li>
<li>A correctness argument or loop invariant.</li>
<li>Time and auxiliary-space complexity.</li>
<li>Tests for empty, smallest, duplicate, boundary, and failure cases.</li>
<li>Safe C handling for lengths, allocation, integer overflow, and string termination.</li>
</ol>
<p>Do not memorize code without understanding it. First solve each problem unassisted; then compare against a reference, explain the difference, and solve a changed variant.</p>
<p>The 140-item list is a <strong>practice bank, not a complete answer key</strong>. A problem is not complete when you have read its hint or copied code. For each item, keep a solution record containing:</p>
<pre><code class="language-text">Problem number / name:
Date first attempted:
Clarifications and input contract:
Simple correct approach:
Optimized approach and why it is correct:
C17 implementation:
Tests (normal, boundary, invalid/failure):
Time / auxiliary space:
What I got wrong:
Follow-up variant:
Re-solve dates and independent result:</code></pre>
<p>The reference solution below demonstrates the expected level of contract, invariant, safe indexing, and tests for a representative problem. Apply the same standard to the rest of the bank; do not interpret this single example as a complete solution manual.</p>
<h3 id="a-arrays-hashing-and-prefix-sums-110">A. Arrays, hashing, and prefix sums (1–10)</h3>
<ol>
<li><strong>Pair to target:</strong> Return the indices of two values whose sum equals a target; handle duplicates and no-solution input. (Hash table; expected O(n) time, O(n) space.)</li>
<li><strong>First repeated value:</strong> Return the earliest value whose second occurrence appears first in the scan. (Hash set; expected O(n).)</li>
<li><strong>Multiset intersection:</strong> Return common values with multiplicity equal to the smaller input count. (Frequency table; expected O(n + m).)</li>
<li><strong>Longest consecutive run:</strong> Find the length of the longest run of consecutive integers without sorting. (Hash set; expected O(n).)</li>
<li><strong>Most frequent K values:</strong> Return the K values with highest frequency, defining tie behavior. (Frequency table plus heap/buckets; target O(n log k) or O(n).)</li>
<li><strong>Product except current index:</strong> For each position, return the product of all other values without division. (Prefix/suffix products; O(n), O(1) extra excluding output.)</li>
<li><strong>Subarray sum equals target:</strong> Count contiguous subarrays whose sum equals a target, including negative values. (Prefix sum plus frequency map; expected O(n).)</li>
<li><strong>Maximum-sum subarray:</strong> Return the maximum sum and its boundaries; specify behavior for all-negative input. (Kadane's algorithm; O(n), O(1).)</li>
<li><strong>Maximum-product subarray:</strong> Find the contiguous subarray with the largest product despite negative values. (Track current max and min; O(n), O(1).)</li>
<li><strong>First missing positive:</strong> Find the smallest missing positive integer in an unsorted array with O(n) time and O(1) auxiliary space. (In-place index placement; O(n).)</li>
</ol>
<h3 id="b-two-pointers-and-sliding-windows-1120">B. Two pointers and sliding windows (11–20)</h3>
<ol>
<li><strong>Pair in sorted array:</strong> Return a pair summing to target using constant extra space. (Two pointers; O(n).)</li>
<li><strong>Remove duplicates in place:</strong> Compact a sorted array to unique values and return the new length. (Read/write pointers; O(n), O(1).)</li>
<li><strong>Move zeroes:</strong> Move all zeroes to the end while preserving the relative order of nonzero values. (Stable compaction; O(n), O(1).)</li>
<li><strong>Maximum container area:</strong> Choose two vertical lines that hold the greatest area. (Two pointers; O(n).)</li>
<li><strong>Three values to zero:</strong> Return unique triplets summing to zero, avoiding duplicate output. (Sort plus two pointers; O(n²).)</li>
<li><strong>Shortest qualifying subarray:</strong> Find the shortest positive-number subarray whose sum is at least a target. (Sliding window; O(n); discuss why negative values break the simple method.)</li>
<li><strong>Longest unique-character substring:</strong> Find the longest substring with no repeated byte/character under a stated encoding assumption. (Last-seen table; O(n).)</li>
<li><strong>Anagram windows:</strong> Find all starting offsets where a window is an anagram of a pattern. (Frequency counts/sliding window; O(n + alphabet).)</li>
<li><strong>Permutation inclusion:</strong> Decide whether one string contains a permutation of another as a contiguous substring. (Fixed-window frequency counts; O(n + alphabet).)</li>
<li><strong>Maximum in every window:</strong> Return the maximum for each window of width K. (Monotonic deque; O(n), O(k).)</li>
</ol>
<h3 id="c-string-algorithms-and-parsing-2130">C. String algorithms and parsing (21–30)</h3>
<ol>
<li><strong>Alphanumeric palindrome:</strong> Check whether a string is a palindrome while ignoring case and non-alphanumeric bytes; define locale/UTF-8 assumptions. (Two pointers; O(n).)</li>
<li><strong>Longest common prefix:</strong> Return the longest prefix shared by all strings, including an empty collection. (Vertical scan or sorted endpoints; O(total input).)</li>
<li><strong>Checked integer parser:</strong> Parse optional sign and digits into a bounded integer, detecting invalid characters and overflow. (State machine; O(n).)</li>
<li><strong>Run-length encoding:</strong> Encode repeated byte runs into a caller-provided buffer and report required capacity safely. (Read/write pointers; O(n).)</li>
<li><strong>Anagram grouping:</strong> Group words that contain the same character counts. (Canonical key or sorted signatures; expected O(total characters) with counts.)</li>
<li><strong>Substring search:</strong> Find the first pattern occurrence in a text without repeated rescanning. (KMP prefix table; O(n + m).)</li>
<li><strong>Minimum covering window:</strong> Find the shortest substring containing all required characters with multiplicity. (Frequency counts/sliding window; O(n + alphabet).)</li>
<li><strong>Version comparison:</strong> Compare dotted numeric version strings, including long components and leading zeroes. (Streaming parser; O(total characters), avoid integer overflow.)</li>
<li><strong>Decode nested repetition:</strong> Decode an encoded string such as count-bracketed repeated segments; reject malformed nesting and oversized output. (Stack/parser; O(encoded + decoded output).)</li>
<li><strong>Wildcard matching:</strong> Match a text against a pattern containing <code>?</code> and <code>*</code>, with clearly defined semantics. (Greedy or DP; explain the chosen complexity.)</li>
</ol>
<h3 id="d-linked-lists-3140">D. Linked lists (31–40)</h3>
<ol>
<li><strong>Reverse a list:</strong> Reverse a singly linked list iteratively and recursively; compare extra-space costs. (Pointer rewiring; O(n), iterative O(1) space.)</li>
<li><strong>Cycle detection:</strong> Detect a cycle and return its entry node if present. (Floyd slow/fast pointers; O(n), O(1).)</li>
<li><strong>Merge sorted lists:</strong> Merge two sorted singly linked lists without allocating replacement nodes. (Dummy head/tail; O(n + m), O(1).)</li>
<li><strong>Remove Nth from end:</strong> Remove the Nth node from the end in one pass and handle removing the head. (Gap pointers/dummy node; O(n).)</li>
<li><strong>List intersection:</strong> Return the first shared node by identity, not merely an equal value. (Length alignment or pointer switching; O(n + m), O(1).)</li>
<li><strong>Reorder list:</strong> Transform first, last, second, second-last, and so on without changing node values. (Middle, reverse, weave; O(n), O(1).)</li>
<li><strong>Add reversed-digit numbers:</strong> Add two numbers whose digits are stored least-significant first. (Carry propagation; O(max(n,m)).)</li>
<li><strong>Deep-copy random-pointer list:</strong> Clone nodes with next and arbitrary random links without retaining links to original nodes. (Hash map or interleaving; explain space trade-off.)</li>
<li><strong>Sort a linked list:</strong> Sort in O(n log n) time with list-friendly memory use. (Merge sort; O(n log n), O(log n) recursion or iterative O(1) auxiliary.)</li>
<li><strong>Flatten multilevel list:</strong> Flatten nodes with next/child pointers while preserving the specified traversal order. (Stack or pointer rewiring; define ownership and ordering.)</li>
</ol>
<h3 id="e-stacks-queues-and-monotonic-structures-4150">E. Stacks, queues, and monotonic structures (41–50)</h3>
<ol>
<li><strong>Balanced delimiters:</strong> Validate nested <code>()</code>, <code>[]</code>, and <code>{}</code> and reject mismatched order. (Stack; O(n).)</li>
<li><strong>Minimum stack:</strong> Support push, pop, top, and minimum in O(1). (Auxiliary minima stack or paired entries.)</li>
<li><strong>Queue using two stacks:</strong> Implement FIFO enqueue/dequeue and state amortized complexity. (Two stacks; amortized O(1).)</li>
<li><strong>Stack using queues:</strong> Implement LIFO push/pop using one or two FIFO queues. (Queue rotations; explain operation cost.)</li>
<li><strong>Next greater element:</strong> For every array position, find the next strictly greater value to its right. (Monotonic stack; O(n).)</li>
<li><strong>Largest histogram rectangle:</strong> Find the largest rectangle under adjacent bars. (Monotonic index stack; O(n).)</li>
<li><strong>Days until warmer:</strong> For each day, report how many later days until a warmer temperature. (Monotonic decreasing stack; O(n).)</li>
<li><strong>Normalize a path:</strong> Simplify an absolute Unix-style path with <code>.</code> and <code>..</code>, defining behavior above root. (Token stack; O(path length).)</li>
<li><strong>Evaluate postfix expression:</strong> Evaluate integer tokens and operators with malformed-input and overflow handling. (Operand stack; O(tokens).)</li>
<li><strong>Bounded producer-consumer queue:</strong> Implement a fixed-capacity queue and explain full/empty behavior, shutdown, and synchronization. (Ring buffer; O(1) operations.)</li>
</ol>
<h3 id="f-binary-search-sorting-and-intervals-5160">F. Binary search, sorting, and intervals (51–60)</h3>
<ol>
<li><strong>First and last occurrence:</strong> Find the inclusive range of a target in a sorted array with duplicates. (Two lower bounds; O(log n).)</li>
<li><strong>Rotated-array search:</strong> Search a rotated strictly increasing array in O(log n). (Modified binary search.)</li>
<li><strong>Minimum of rotated array:</strong> Find the minimum with and without duplicates; explain the duplicate worst case. (Binary search; O(log n) typical.)</li>
<li><strong>Peak element:</strong> Return an index whose value is greater than its neighbors under stated boundary rules. (Binary search on slope; O(log n).)</li>
<li><strong>Integer square root:</strong> Return floor(sqrt(x)) without floating-point dependence. (Binary search; use division to avoid multiplication overflow.)</li>
<li><strong>Median of two sorted arrays:</strong> Find the combined median in logarithmic time in the shorter array. (Partition binary search; O(log min(n,m)).)</li>
<li><strong>Merge intervals:</strong> Merge overlapping intervals and clarify whether touching endpoints overlap. (Sort then scan; O(n log n).)</li>
<li><strong>Minimum meeting rooms:</strong> Find the maximum simultaneous room demand. (Sorted endpoints or min-heap; O(n log n).)</li>
<li><strong>Insert interval:</strong> Insert a new interval into a sorted non-overlapping set and merge as needed. (Linear scan; O(n).)</li>
<li><strong>Sort three categories:</strong> Sort values 0, 1, and 2 in one pass and constant space. (Three-way partition; O(n).)</li>
</ol>
<h3 id="g-trees-and-binary-search-trees-6170">G. Trees and binary search trees (61–70)</h3>
<ol>
<li><strong>Maximum tree depth:</strong> Compute maximum root-to-leaf depth recursively and iteratively. (DFS/BFS; O(n).)</li>
<li><strong>Balanced-tree check:</strong> Determine whether every node's subtree heights differ by at most one. (Postorder height; O(n), avoid repeated rescans.)</li>
<li><strong>Level-order traversal:</strong> Return nodes grouped by depth. (BFS queue; O(n).)</li>
<li><strong>Zigzag levels:</strong> Traverse alternating levels left-to-right and right-to-left. (BFS with index placement or reverse; O(n).)</li>
<li><strong>Validate a BST:</strong> Check the global ordering constraint, not only parent-child comparisons. (Bounds or inorder traversal; O(n).)</li>
<li><strong>Kth smallest BST value:</strong> Return the Kth value in sorted order and handle invalid K. (Inorder traversal; O(h + k).)</li>
<li><strong>Lowest common ancestor:</strong> Find the lowest common ancestor in a general binary tree and in a BST. (Recursive/general or order-guided BST search; O(n) or O(h).)</li>
<li><strong>Tree diameter:</strong> Find the longest path between any two nodes, not necessarily through the root. (Postorder heights; O(n).)</li>
<li><strong>Serialize and deserialize:</strong> Convert a tree to a format that can be parsed back exactly, including null children. (Preorder/BFS with delimiters; O(n).)</li>
<li><strong>Build from traversals:</strong> Reconstruct a tree from preorder and inorder traversals with unique keys; discuss duplicate-key ambiguity. (Index map and recursion; O(n) expected.)</li>
</ol>
<h3 id="h-heaps-and-data-structure-design-7180">H. Heaps and data-structure design (71–80)</h3>
<ol>
<li><strong>Kth largest stream value:</strong> Maintain the Kth largest value as numbers arrive. (Min-heap of size K; O(log k) per update.)</li>
<li><strong>Merge K sorted lists:</strong> Produce one sorted sequence from K sorted linked lists. (Min-heap; O(N log k).)</li>
<li><strong>K closest points:</strong> Return K points closest to an origin without sorting all points. (Bounded heap or quickselect; compare trade-offs.)</li>
<li><strong>Running median:</strong> Support insertion and median lookup over a stream. (Two heaps; O(log n) insert, O(1) query.)</li>
<li><strong>Cooldown task schedule:</strong> Find minimum schedule length when identical tasks require a cooldown. (Frequency reasoning/heap; prove the formula or simulate.)</li>
<li><strong>LRU cache:</strong> Implement O(1) average lookup, insertion, and eviction. (Hash table plus doubly linked list; define ownership.)</li>
<li><strong>LFU cache:</strong> Evict the least-frequently-used item, with a stated recency tie-break. (Frequency lists plus key lookup; discuss complexity.)</li>
<li><strong>Trie:</strong> Implement insert, exact search, and prefix search for byte strings. (Child arrays or maps; state alphabet and allocation policy.)</li>
<li><strong>Median with deletion:</strong> Maintain a median while values are inserted and arbitrary values removed. (Heaps plus lazy deletion or balanced structure; explain stale-entry cleanup.)</li>
<li><strong>Merge K sorted arrays:</strong> Merge sorted arrays while tracking source and position for each candidate. (Min-heap; O(N log k), O(k).)</li>
</ol>
<h3 id="i-graph-traversal-and-connectivity-8190">I. Graph traversal and connectivity (81–90)</h3>
<ol>
<li><strong>Count islands:</strong> Count connected land regions in a grid using 4-way or 8-way adjacency as specified. (BFS/DFS; O(rows × columns).)</li>
<li><strong>Flood fill:</strong> Recolor the connected component starting from a cell without revisiting cells. (BFS/DFS; O(cells reached).)</li>
<li><strong>Clone a graph:</strong> Deep-copy a graph with cycles while preserving neighbor relationships. (Visited map plus BFS/DFS; O(V + E).)</li>
<li><strong>Course feasibility:</strong> Decide whether prerequisites contain a directed cycle. (DFS coloring or Kahn's algorithm; O(V + E).)</li>
<li><strong>Course ordering:</strong> Return a valid topological order or report that none exists. (Kahn/DFS; O(V + E).)</li>
<li><strong>Unweighted shortest path:</strong> Return a shortest path between two graph vertices. (BFS plus parent array; O(V + E).)</li>
<li><strong>Rotting grid spread:</strong> Compute the minutes until all reachable fresh cells change state, or report impossible. (Multi-source BFS; O(grid cells).)</li>
<li><strong>Word transformation path:</strong> Find the fewest one-character transformations between words in a dictionary. (BFS; discuss neighbor generation cost.)</li>
<li><strong>Bipartite test:</strong> Determine whether vertices can be split into two groups with no within-group edge. (BFS/DFS coloring; O(V + E).)</li>
<li><strong>Connected components:</strong> Count components in an undirected graph and return a component identifier for each vertex. (DFS/BFS or union-find; O(V + E).)</li>
</ol>
<h3 id="j-weighted-graphs-union-find-and-advanced-graph-problems-91100">J. Weighted graphs, union-find, and advanced graph problems (91–100)</h3>
<ol>
<li><strong>Single-source weighted shortest paths:</strong> Compute distances with nonnegative edge weights and report unreachable vertices. (Dijkstra plus min-heap; O((V + E) log V).)</li>
<li><strong>Network arrival delay:</strong> Find the latest shortest-path arrival from a source to all nodes. (Dijkstra; handle unreachable nodes and overflow.)</li>
<li><strong>Redundant connection:</strong> Find an edge that closes a cycle in an incrementally built undirected graph. (Disjoint-set union; near O(1) amortized.)</li>
<li><strong>Merge user accounts:</strong> Merge records sharing an identifier and return deterministic groups. (Map identifiers to DSU roots; O(total identifiers × inverse Ackermann), plus sorting.)</li>
<li><strong>Minimum spanning tree:</strong> Connect all weighted vertices at minimum total cost or report disconnected input. (Kruskal plus DSU or Prim; O(E log E).)</li>
<li><strong>Cheapest route with stop limit:</strong> Find the least cost path using at most K intermediate stops. (Layered relaxation/DP; explain why ordinary Dijkstra state may be insufficient.)</li>
<li><strong>Critical connections:</strong> Find edges whose removal increases the number of connected components. (DFS discovery/low-link times; O(V + E).)</li>
<li><strong>Strongly connected components:</strong> Partition a directed graph into maximal mutually reachable sets. (Kosaraju or Tarjan; O(V + E).)</li>
<li><strong>Infer alphabet order:</strong> Derive character precedence from a sorted dictionary and reject contradictions. (Build graph, topological sort; O(total input + alphabet edges).)</li>
<li><strong>Evaluate ratios:</strong> Answer queried ratios from pairwise equations and report unknown/disconnected variables. (Weighted graph traversal or weighted DSU; define floating-point tolerance.)</li>
</ol>
<h3 id="k-dynamic-programming-101110">K. Dynamic programming (101–110)</h3>
<ol>
<li><strong>Ways to climb:</strong> Count ways to reach step n using allowed step sizes. (1D DP; O(n × step choices), define overflow/modulus.)</li>
<li><strong>Non-adjacent maximum sum:</strong> Choose values with no adjacent indices to maximize total. (House-robber recurrence; O(n), O(1) space.)</li>
<li><strong>Minimum coins:</strong> Find fewest coins for an amount, or report impossible. (Unbounded knapsack DP; O(amount × coin types).)</li>
<li><strong>Number of coin combinations:</strong> Count unordered ways to make an amount. (Coin-outer-loop DP; define whether order matters.)</li>
<li><strong>Longest increasing subsequence:</strong> Find the maximum length of a strictly increasing subsequence. (O(n log n) tails method; explain why tails is not itself the final subsequence.)</li>
<li><strong>Longest common subsequence:</strong> Find the length, and optionally reconstruct a sequence, for two inputs. (2D DP; O(nm), optimize length-only memory.)</li>
<li><strong>Edit distance:</strong> Find minimum insertions, deletions, and substitutions to transform one string into another. (2D DP; O(nm), define operations.)</li>
<li><strong>Grid paths with obstacles:</strong> Count or minimize cost of paths through a grid with blocked cells. (2D/1D DP; define movement and overflow.)</li>
<li><strong>Equal partition:</strong> Decide whether a set can be split into equal-sum subsets. (Subset-sum DP; O(n × target), state nonnegative assumption.)</li>
<li><strong>Maximum circular subarray:</strong> Find the maximum sum in a circular array, including all-negative input. (Kadane plus total-minus-minimum; handle wraparound edge case.)</li>
</ol>
<h3 id="l-backtracking-and-search-111120">L. Backtracking and search (111–120)</h3>
<ol>
<li><strong>All subsets:</strong> Return every subset of distinct values. (Include/exclude recursion; O(n × 2^n) output-sensitive.)</li>
<li><strong>All permutations:</strong> Generate all permutations, handling duplicates without repeated output. (Swap/backtrack or used array; O(n × n!).)</li>
<li><strong>Combination sum:</strong> Find unique combinations that reach a target when values may be reused. (Sorted backtracking with pruning; define duplicate rules.)</li>
<li><strong>Palindrome partitions:</strong> Split a string so every piece is a palindrome. (Precomputed palindrome table plus DFS; output-sensitive.)</li>
<li><strong>N queens:</strong> Place N queens so no pair shares a row, column, or diagonal. (Backtracking with column/diagonal sets or bit masks.)</li>
<li><strong>Grid word search:</strong> Determine whether a word can be traced through adjacent cells without reusing a cell. (DFS/backtracking; mark and restore state.)</li>
<li><strong>Generate balanced parentheses:</strong> Produce all valid sequences with N pairs. (Backtracking; never allow closing count to exceed opening count.)</li>
<li><strong>Phone keypad strings:</strong> Generate all character combinations represented by digit input. (Cartesian-product backtracking; define 0/1 behavior.)</li>
<li><strong>Restore addresses:</strong> Insert separators into a digit string to form all valid four-part IPv4 addresses. (Bounded DFS; validate leading zeroes and range.)</li>
<li><strong>Solve a Sudoku board:</strong> Fill an incomplete board while respecting row, column, and box constraints. (Backtracking with candidate sets; validate input and stop after solution as required.)</li>
</ol>
<h3 id="m-bits-numeric-reasoning-and-matrices-121130">M. Bits, numeric reasoning, and matrices (121–130)</h3>
<ol>
<li><strong>Count set bits:</strong> Return the number of one-bits for a fixed-width unsigned value. (Clear lowest set bit or lookup table; O(number of set bits).)</li>
<li><strong>Unique among pairs:</strong> Find the value appearing once when all others appear twice. (XOR; O(n), O(1); state integer representation.)</li>
<li><strong>Reverse fixed-width bits:</strong> Reverse all bits in a 32-bit unsigned integer. (Shift/mask loop or staged masks; O(word width).)</li>
<li><strong>Add without arithmetic operators:</strong> Add two unsigned values using XOR and carry propagation. (Bitwise loop; discuss fixed-width overflow semantics.)</li>
<li><strong>Power-of-two test:</strong> Test whether a positive unsigned integer has exactly one set bit. (n != 0 and <code>(n &amp; (n - 1)) == 0</code>.)</li>
<li><strong>Rotate square matrix:</strong> Rotate an N×N matrix in place by 90 degrees. (Transpose plus row reversal; O(n²), O(1).)</li>
<li><strong>Search sorted matrix:</strong> Search a matrix sorted by rows and columns. (Start at a corner; O(rows + columns).)</li>
<li><strong>Spiral traversal:</strong> Return matrix elements in clockwise spiral order. (Four boundaries; O(rows × columns), test thin matrices.)</li>
<li><strong>Zero rows and columns:</strong> If a cell is zero, set its whole row and column to zero in place. (Use first row/column as markers; O(1) extra.)</li>
<li><strong>Range AND:</strong> Compute the bitwise AND of every integer in inclusive range [left,right]. (Common-prefix shift or bit clearing; avoid signed shifts.)</li>
</ol>
<h3 id="n-systems-oriented-c-coding-exercises-131140">N. Systems-oriented C coding exercises (131–140)</h3>
<ol>
<li><strong>Bounded ring buffer:</strong> Implement push/pop for a fixed-capacity byte ring, distinguishing full from empty. (O(1); define whether capacity is fully usable.)</li>
<li><strong>SPSC queue design:</strong> Implement or reason about a single-producer/single-consumer ring with C11 atomics. (State acquire/release ordering and wraparound assumptions; test on the target architecture.)</li>
<li><strong>Safe packet parser:</strong> Parse a length-prefixed binary message from a byte buffer and reject truncation, invalid fields, and oversized payloads. (Bounds checks before reads and allocations.)</li>
<li><strong>Fixed-block memory pool:</strong> Manage N equal-sized blocks with bounded allocation/free time. (Free list or bitmap; define double-free and exhaustion behavior.)</li>
<li><strong>Token-bucket limiter:</strong> Allow bursts while enforcing a long-term rate. (Monotonic time, fractional token accounting, overflow-safe elapsed-time math.)</li>
<li><strong>Rolling average:</strong> Maintain the average of the most recent K sensor samples as new samples arrive. (Running sum plus ring buffer; handle startup and sum overflow.)</li>
<li><strong>C LRU cache:</strong> Implement a key/value cache with a hash table and doubly linked list. (Expected O(1); define allocation failure and eviction ownership.)</li>
<li><strong>Blocking work queue:</strong> Support multiple producers and consumers with a bounded queue and graceful shutdown. (POSIX mutex/condition variables; wait in predicate loops.)</li>
<li><strong>Robust file reader:</strong> Read a file in chunks and handle short reads, interrupted system calls, EOF, and errors. (POSIX <code>read</code>; preserve progress and report failures.)</li>
<li><strong>Versioned log decoder:</strong> Decode records containing version, length, payload, and checksum; reject malformed and truncated records. (Checked arithmetic, explicit byte order, and clear recovery policy.)</li>
</ol>
<h3 id="coverage-and-readiness-target">Coverage and readiness target</h3>
<p>These 140 prompts span the recurring interview patterns used across general software and systems roles; they are not a guarantee of matching a specific company's questions. For a first serious pass, solve the first 80 across arrays, strings, lists, stacks, search, trees, and heaps. Then cover graphs, DP, backtracking, bits, and systems exercises. For senior roles, also explain correctness, complexity, API design, memory ownership, failure handling, and tests—not only produce code.</p>
<p>Suggested readiness evidence:</p>
<ul>
<li>Solve 30 mixed medium problems in C without looking up solutions, explaining invariants and complexity.</li>
<li>Solve 10 harder problems involving graphs, DP, backtracking, or data-structure design.</li>
<li>Complete at least 8 systems-oriented exercises with clear memory/error contracts.</li>
<li>Re-solve missed problems after one week and again after one month without notes.</li>
<li>Track time only as one signal; correctness, clarity, edge-case handling, and independent recall matter more.</li>
</ul>
<h3 id="fitting-the-140-prompts-into-the-36-week-roadmap">Fitting the 140 prompts into the 36-week roadmap</h3>
<p>The schedule below assumes five focused prompts per week during the DSA-heavy weeks. A prompt may take more than one session; correctness and review matter more than keeping pace. Extend the plan if your C fundamentals or work schedule require it.</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Weeks</th><th scope="col">Problem numbers</th><th scope="col">Weekly target</th><th scope="col">Main emphasis</th></tr></thead><tbody>
<tr><td>1–3</td><td>—</td><td>Learn C17, memory, and basic debugging</td><td>Build the language foundation before timed DSA</td></tr>
<tr><td>4–15</td><td>1–60</td><td>5 prompts/week</td><td>Arrays through sorting, binary search, and intervals</td></tr>
<tr><td>16–23</td><td>61–100</td><td>5 prompts/week</td><td>Trees, heaps, graph traversal, and weighted graphs</td></tr>
<tr><td>24–31</td><td>101–140</td><td>5 prompts/week</td><td>DP, backtracking, bit operations, and systems C</td></tr>
<tr><td>32–36</td><td>Revisit all missed prompts</td><td>2–3 mixed mocks/week</td><td>Timed practice, role-specific review, and explaining solutions</td></tr>
</tbody></table></div>
<p>Track each prompt as <strong>Not attempted / Attempted with help / Solved independently / Re-solved after a delay</strong>. An independent solve should include tests and an explanation, not merely code that passes one sample.</p>
<h3 id="worked-reference-solution-first-and-last-occurrence-question-51">Worked reference solution: first and last occurrence (question 51)</h3>
<p><strong>Contract:</strong> Input is a nondecreasing array of <code>int32_t</code> values. Return the inclusive first and last indices of <code>target</code>. Return <code>RANGE_NOT_FOUND</code> if absent. Return <code>RANGE_INVALID_ARGUMENT</code> if an output pointer is null, the two output pointers alias, or a nonempty array has a null data pointer. Outputs are written only when the target is found. The caller retains ownership of the input.</p>
<p><strong>Approach and invariant:</strong> Use lower bound to find the first position whose value is at least the target. Use upper bound to find the first position whose value is greater than the target. At each iteration, the answer remains in the half-open interval <code>[low, high)</code>. The two bounds take O(log n) time and O(1) auxiliary space. The midpoint formula avoids <code>low + high</code> overflow.</p>
<pre><code class="language-c">#include &lt;assert.h&gt;
#include &lt;stddef.h&gt;
#include &lt;stdint.h&gt;

typedef enum {
    RANGE_INVALID_ARGUMENT = -1,
    RANGE_NOT_FOUND = 0,
    RANGE_FOUND = 1
} RangeStatus;

static size_t lower_bound_i32(const int32_t *values, size_t length,
                              int32_t target) {
    size_t low = 0;
    size_t high = length;

    while (low &lt; high) {
        size_t mid = low + (high - low) / 2;
        if (values[mid] &lt; target) {
            low = mid + 1;
        } else {
            high = mid;
        }
    }
    return low;
}

static size_t upper_bound_i32(const int32_t *values, size_t length,
                              int32_t target) {
    size_t low = 0;
    size_t high = length;

    while (low &lt; high) {
        size_t mid = low + (high - low) / 2;
        if (values[mid] &lt;= target) {
            low = mid + 1;
        } else {
            high = mid;
        }
    }
    return low;
}

static RangeStatus search_range_i32(const int32_t *values, size_t length,
                                    int32_t target, size_t *first_out,
                                    size_t *last_out) {
    size_t first;
    size_t after_last;

    if (first_out == NULL || last_out == NULL || first_out == last_out ||
        (length != 0 &amp;&amp; values == NULL)) {
        return RANGE_INVALID_ARGUMENT;
    }

    first = lower_bound_i32(values, length, target);
    if (first == length || values[first] != target) {
        return RANGE_NOT_FOUND;
    }

    after_last = upper_bound_i32(values, length, target);
    *first_out = first;
    *last_out = after_last - 1;
    return RANGE_FOUND;
}

int main(void) {
    const int32_t values[] = {-4, 1, 2, 2, 2, 9};
    size_t first = 99;
    size_t last = 99;

    assert(search_range_i32(values, 6, 2, &amp;first, &amp;last) == RANGE_FOUND);
    assert(first == 2 &amp;&amp; last == 4);

    assert(search_range_i32(values, 6, -4, &amp;first, &amp;last) == RANGE_FOUND);
    assert(first == 0 &amp;&amp; last == 0);

    first = 99;
    last = 99;
    assert(search_range_i32(values, 6, 3, &amp;first, &amp;last) == RANGE_NOT_FOUND);
    assert(first == 99 &amp;&amp; last == 99);

    first = 99;
    last = 99;
    assert(search_range_i32(NULL, 0, 7, &amp;first, &amp;last) == RANGE_NOT_FOUND);
    assert(first == 99 &amp;&amp; last == 99);
    assert(search_range_i32(NULL, 1, 7, &amp;first, &amp;last) ==
           RANGE_INVALID_ARGUMENT);
    assert(search_range_i32(values, 6, 2, NULL, &amp;last) ==
           RANGE_INVALID_ARGUMENT);
    assert(search_range_i32(values, 6, 2, &amp;first, &amp;first) ==
           RANGE_INVALID_ARGUMENT);
    return 0;
}</code></pre>
<p>Compile the self-test with a C17 compiler and warnings enabled, for example: <code>cc -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow -O2 range_search.c -o range_search</code>. In a real solution file, add the expected inputs and outputs, and run tests in both a debug and optimized build.</p>
<hr>
</section>
<section class="handbook-section">
<h2 id="7-practice-problems-and-mini-projects">7. Practice problems and mini-projects</h2>
<p>These are learning exercises. They are intentionally small. Implement them in a personal sandbox, not with employer code or data.</p>
<h3 id="programming-and-data-structures">Programming and data structures</h3>
<ol>
<li>Read integers and print their sum, minimum, and maximum. Define behavior for empty input.</li>
<li>Count the frequency of each word in a short text.</li>
<li>Implement a stack and a queue. Add tests for empty and full behavior.</li>
<li>Given a sorted list, implement binary search and return the first matching index.</li>
<li>Given a graph of tasks and dependencies, detect whether a cycle exists.</li>
<li>Traverse a tree in pre-order, in-order, and post-order.</li>
<li>Implement an LRU cache. Explain what data structures make lookup and eviction efficient.</li>
<li>Given a stream of events, compute the maximum number seen in each sliding window.</li>
</ol>
<h3 id="operating-systems-and-concurrency">Operating systems and concurrency</h3>
<ol>
<li>Spawn multiple threads that increment a shared counter. First demonstrate the race, then fix it.</li>
<li>Write a producer-consumer queue with a fixed capacity. Explain what happens when it is full.</li>
<li>Write a program that reads a file in chunks and handles short reads and errors.</li>
<li>Draw a deadlock scenario and repair it using a consistent lock order.</li>
<li>Write a small program that reports memory use as input size grows.</li>
</ol>
<h3 id="storage-and-reliability">Storage and reliability</h3>
<ol>
<li>Design a file format with a version field, length, payload, and checksum.</li>
<li>Design a tiny write-ahead log and explain recovery after a crash at each write step.</li>
<li>Implement a toy key-value store in memory; add a log to persist updates.</li>
<li>Design a snapshot and restore workflow. What happens if restore is interrupted?</li>
<li>Compare replication and erasure coding for reliability, storage overhead, and rebuild behavior.</li>
</ol>
<h3 id="embedded-and-hardware">Embedded and hardware</h3>
<ol>
<li>Draw a state machine for a device that can initialize, operate, time out, reset, and fail.</li>
<li>Compare polling and interrupts for a slow sensor and a high-rate data source.</li>
<li>Explain how DMA changes the path of a large data transfer.</li>
<li>Design a bounded ring buffer for data arriving from an interrupt handler. State what operations must be safe in interrupt context.</li>
<li>List the evidence you would collect when a board fails during boot.</li>
</ol>
<h3 id="gpu-and-ai-systems">GPU and AI systems</h3>
<ol>
<li>Implement vector addition in C on the CPU. Draw how a GPU would assign independent indices to threads; keep the exercise code in C and treat CUDA kernel syntax as out of scope.</li>
<li>Explain why transferring a tiny amount of data to a GPU may be slower than doing the calculation on a CPU.</li>
<li>Design a service that batches inference requests. Identify trade-offs among latency, throughput, memory, and fairness.</li>
<li>Profile a toy application if suitable tools and hardware are available. Find whether time is spent in CPU work, data transfer, or GPU kernels.</li>
<li>Explain how a GPU reset or process crash should affect in-flight requests and model state.</li>
</ol>
<h3 id="system-design">System design</h3>
<p>Practice designing these on a whiteboard or in a document:</p>
<ul>
<li>A durable key-value store.</li>
<li>A replicated block-storage service.</li>
<li>A device telemetry service.</li>
<li>A bounded, reliable message queue.</li>
<li>A GPU inference service with batching.</li>
<li>A firmware update and rollback service.</li>
</ul>
<p>For every design, include requirements, APIs, data model, components, capacity assumptions, failure handling, security, monitoring, and trade-offs.</p>
<h3 id="worked-design-single-node-durable-key-value-store">Worked design: single-node durable key-value store</h3>
<p><strong>Scope and assumptions:</strong> Support <code>PUT(key, value)</code> and <code>GET(key)</code> for bounded binary keys and values on one Linux host. A successful <code>PUT</code> must survive process restart and a host crash once the storage layer confirms the required durability operation. This design does <strong>not</strong> claim survival of device loss or multi-host failure; those require replication and a different consistency protocol.</p>
<pre><code class="language-text">Client
  | PUT / GET
  v
Request validation -&gt; append-only log -&gt; durability boundary -&gt; in-memory index
                                                |
Restart: scan log -&gt; validate record -&gt; rebuild index</code></pre>
<p><strong>Write path:</strong> Validate key/value lengths and total record size with checked arithmetic. Encode a version, record type, key length, value length, sequence number, key, value, and checksum in an explicit byte order. Append the complete record. Apply the platform's documented flush/durability sequence. Only then update the in-memory index and acknowledge success. Never serialize a native C struct directly as an on-disk format because padding and byte order are not a stable file format.</p>
<p><strong>Read path:</strong> Look up the key in the in-memory index. The index points to the latest valid log record. Return a copied value or a documented borrowed view; make ownership and lifetime explicit in the API.</p>
<p><strong>Recovery:</strong> Scan records from the beginning. Before accessing any field, verify that the bytes exist. Reject unsupported versions and impossible lengths. Verify checksums. Replay complete valid records in sequence order. Treat a truncated final record as an incomplete tail according to a documented recovery policy; do not silently accept corruption in the middle of the log.</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Failure point</th><th scope="col">Required behavior</th></tr></thead><tbody>
<tr><td>Before append</td><td>Old value remains visible; report failure</td></tr>
<tr><td>Partial append</td><td>Do not acknowledge; detect the incomplete tail on recovery</td></tr>
<tr><td>After durable append, before index update</td><td>Recovery replays the record and restores the new value</td></tr>
<tr><td>After acknowledgement</td><td>The stated durability guarantee must hold under the documented platform assumptions</td></tr>
<tr><td>Checksum/version/length invalid</td><td>Reject the record and report corruption; do not read beyond its validated bounds</td></tr>
</tbody></table></div>
<p><strong>Trade-offs and next steps:</strong> The log is simple and supports recovery, but grows without bound and the in-memory index consumes RAM. A production design would need compaction/snapshots, disk-full handling, quotas, concurrent request semantics, backup/restore, checksums appropriate to the threat model, and measured recovery-time limits. If multiple writers are allowed, define ordering and synchronization before implementing them.</p>
<p><strong>Interview follow-ups:</strong> What exact operation makes a write durable on the chosen filesystem/device? What if a write is acknowledged but the device lies about flush completion? How would you compact without losing acknowledged data? How would you add replication, and what consistency guarantee would clients observe?</p>
<hr>
</section>
<section class="handbook-section">
<h2 id="8-learning-materials-in-sequence">8. Learning materials, in sequence</h2>
<p>The handbook contains the baseline explanations and exercises. These links are optional references for a second explanation, deeper implementation details, or advanced study; you do not need to search them to understand the foundations in this plan.</p>
<h3 id="programming-and-algorithms">Programming and algorithms</h3>
<ol>
<li><a href="https://cs50.harvard.edu/x/2025/" target="_blank" rel="noopener noreferrer">CS50x 2025</a> — beginner-friendly introduction to computational thinking, C, memory, algorithms, and data structures.</li>
<li><a href="https://www.gnu.org/software/c-intro-and-ref/manual/html_node/" target="_blank" rel="noopener noreferrer">GNU C Language Introduction and Reference Manual</a> — C language fundamentals and reference material.</li>
<li><a href="https://beej.us/guide/bgc/" target="_blank" rel="noopener noreferrer">Beej's Guide to C</a> — approachable C guide; the author labels it beta-quality, so cross-check important details.</li>
<li><a href="https://algs4.cs.princeton.edu/home/" target="_blank" rel="noopener noreferrer">Princeton Algorithms, 4th Edition site</a> — use for algorithm explanations; write all implementations and practice solutions in C17.</li>
</ol>
<h3 id="operating-systems-linux-and-networking">Operating systems, Linux, and networking</h3>
<ol>
<li><a href="https://pages.cs.wisc.edu/~remzi/OSTEP/" target="_blank" rel="noopener noreferrer">Operating Systems: Three Easy Pieces</a> — free online book about virtualization, concurrency, and persistence.</li>
<li><a href="https://pdos.csail.mit.edu/6.1810/2026/" target="_blank" rel="noopener noreferrer">MIT 6.1810 Operating System Engineering</a> — operating-systems course and xv6 material; follow the current schedule when available.</li>
<li><a href="https://docs.kernel.org/" target="_blank" rel="noopener noreferrer">Linux Kernel Documentation</a> — authoritative reference for kernel and driver interfaces; use after learning the basic concepts.</li>
<li><a href="https://beej.us/guide/bgnet/" target="_blank" rel="noopener noreferrer">Beej's Guide to Network Programming</a> — C socket programming explained with examples.</li>
</ol>
<h3 id="distributed-systems-reliability-and-performance">Distributed systems, reliability, and performance</h3>
<ol>
<li><a href="https://pdos.csail.mit.edu/6.5840/" target="_blank" rel="noopener noreferrer">MIT 6.5840 Distributed Systems</a> — use lectures for replication, fault tolerance, and consistency; keep this roadmap's implementation exercises in C.</li>
<li><a href="https://sre.google/sre-book/table-of-contents/" target="_blank" rel="noopener noreferrer">Google SRE Book</a> — reliability, monitoring, overload, incidents, testing, and operational practice.</li>
<li><a href="https://www.brendangregg.com/" target="_blank" rel="noopener noreferrer">Brendan Gregg's systems performance material</a> — Linux performance, profiling, tracing, and flame graphs.</li>
</ol>
<h3 id="gpu-programming-and-ai-systems">GPU programming and AI systems</h3>
<ol>
<li><a href="https://docs.nvidia.com/cuda/cuda-programming-guide/" target="_blank" rel="noopener noreferrer">NVIDIA CUDA Programming Guide</a> — consult for GPU execution and performance concepts; CUDA kernel code is outside this C17-only guide.</li>
<li><a href="https://developer.nvidia.com/nsight-systems" target="_blank" rel="noopener noreferrer">NVIDIA Nsight Systems</a> — profiling and tracing concepts; use only if you have an appropriate environment.</li>
<li>Start with GPU execution and memory movement before studying advanced kernel optimization or distributed model training. Use C for CPU-side simulations; actual NVIDIA CUDA kernel development requires CUDA C++.</li>
<li>For ML fundamentals, study linear algebra, probability, basic neural-network concepts, training vs. inference, and model evaluation. Do not confuse AI infrastructure engineering with ML research.</li>
</ol>
<hr>
</section>
<section class="handbook-section">
<h2 id="9-ai-as-a-study-partner">9. AI as a study partner</h2>
<p>AI can explain, quiz, review, and simulate an interviewer. It can also confidently give an incorrect explanation or code. Always verify important technical claims, compile code, run tests, and compare with trusted references.</p>
<h3 id="tutor-prompt">Tutor prompt</h3>
<pre><code class="language-text">Teach me [topic] as if I am new to it. Use C17 for every code example.
Use one simple analogy, then a precise explanation.
Show a small example.
Ask me three questions, one at a time.
Do not give the answers until I try.
Point out misconceptions respectfully.</code></pre>
<h3 id="coding-interviewer-prompt">Coding interviewer prompt</h3>
<pre><code class="language-text">Act as a senior software engineering interviewer. Require ISO C17 for coding problems.
Give me one problem at a time.
Do not show a solution.
Let me ask clarifying questions and explain my approach.
After I submit code, review correctness, complexity, edge cases,
readability, and tests. Give hints before giving a full solution.</code></pre>
<h3 id="system-design-interviewer-prompt">System design interviewer prompt</h3>
<pre><code class="language-text">Ask me to design [storage service / device service / inference service].
Ask one requirement question at a time.
Challenge my assumptions about failures, consistency, scaling,
latency, security, operation, and cost.
At the end, give feedback on my reasoning and communication.
Do not invent company-specific interview rules.</code></pre>
<h3 id="debugging-coach-prompt">Debugging coach prompt</h3>
<pre><code class="language-text">Here is a small, non-confidential C17 example and its observed behavior.
Do not immediately tell me the fix.
Ask what evidence I have, help me list hypotheses,
and suggest the next safe experiment.</code></pre>
<h3 id="rules-for-productive-ai-use">Rules for productive AI use</h3>
<ul>
<li>Try first; ask for hints before asking for a complete answer.</li>
<li>Explain the answer back in your own words without looking.</li>
<li>Ask AI to find counterexamples and edge cases.</li>
<li>Run code and tests yourself; do not assume generated code is correct.</li>
<li>Do not use AI assistance in an interview or assessment unless the rules explicitly allow it.</li>
<li>Never paste employer/customer confidential material into an unapproved tool.</li>
</ul>
<hr>
</section>
<section class="handbook-section">
<h2 id="10-progress-dashboard">10. Progress dashboard</h2>
<p>Update this dashboard once a week.</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Area</th><th scope="col">Confidence 1–5</th><th scope="col">Evidence I can show</th><th scope="col">Next action</th></tr></thead><tbody>
<tr><td>C17, data structures, and memory ownership</td><td></td><td></td><td></td></tr>
<tr><td>Data structures and algorithms</td><td></td><td></td><td></td></tr>
<tr><td>OS/Linux</td><td></td><td></td><td></td></tr>
<tr><td>Concurrency</td><td></td><td></td><td></td></tr>
<tr><td>Networking</td><td></td><td></td><td></td></tr>
<tr><td>Embedded and drivers</td><td></td><td></td><td></td></tr>
<tr><td>Storage systems</td><td></td><td></td><td></td></tr>
<tr><td>Distributed systems/design</td><td></td><td></td><td></td></tr>
<tr><td>GPU concepts and C CPU models</td><td></td><td></td><td></td></tr>
<tr><td>AI/ML systems</td><td></td><td></td><td></td></tr>
<tr><td>Testing/debugging/performance</td><td></td><td></td><td></td></tr>
<tr><td>Communication/leadership</td><td></td><td></td><td></td></tr>
</tbody></table></div>
<h3 id="personal-definition-of-ready">Personal definition of “ready”</h3>
<p>Check a box only when you have evidence, not just when you have read about the topic.</p>
<ul class="check-list">
<li>I can explain a core concept simply and accurately.</li>
<li>I can implement a small example without copying.</li>
<li>I can test normal, boundary, and failure cases.</li>
<li>I can explain trade-offs and limitations.</li>
<li>I can connect the topic to a real system or project.</li>
<li>I can answer follow-up questions without pretending to know what I do not.</li>
<li>I can teach the idea to another engineer.</li>
</ul>
<hr>
</section>
<section class="handbook-section">
<h2 id="11-turning-study-into-engineering-growth">11. Turning study into engineering growth</h2>
<p>The best way to become a stronger engineer is to apply learning to real, authorized work and measure outcomes. For each meaningful task, ask:</p>
<ol>
<li>Who is the user or system that benefits?</li>
<li>What requirement or failure mode matters most?</li>
<li>What is the simplest correct design?</li>
<li>How will I test it, observe it, and recover if it fails?</li>
<li>What did the result teach me?</li>
<li>What knowledge or context can I share with teammates?</li>
</ol>
<p>Seek feedback from trusted colleagues and your manager using the appropriate workplace channels. Choose one technical growth goal and one collaboration or communication goal per quarter. Keep confidential work details inside approved company systems.</p>
<p>The aim is not to know every fact. It is to become the engineer who can understand a problem, learn what is needed, make a sound decision, deliver reliable results, and help the people around them do the same.</p>
<hr>
</section>
<section class="handbook-section">
<h2 id="12-interview-readiness-scorecard">12. Interview readiness scorecard</h2>
<p>This scorecard turns practice into evidence. It is a <strong>self-calibration tool</strong>, not a company's hiring rubric and not a prediction of an offer. Use the job description to decide which areas are must-haves.</p>
<h3 id="score-each-competency-from-0-to-4">Score each competency from 0 to 4</h3>
<div class="table-wrap"><table><thead><tr><th scope="col">Score</th><th scope="col">Evidence</th></tr></thead><tbody>
<tr><td>0</td><td>Cannot yet explain or attempt the task</td></tr>
<tr><td>1</td><td>Can make a start but needs the solution or repeated hints</td></tr>
<tr><td>2</td><td>Understands the approach but has correctness gaps or needs substantial help</td></tr>
<tr><td>3</td><td>Solves or explains independently, checks important edge cases, and communicates clearly</td></tr>
<tr><td>4</td><td>Handles follow-ups, trade-offs, failure cases, and changed constraints; can teach the reasoning</td></tr>
</tbody></table></div>
<p>Rate yourself separately in these interview dimensions:</p>
<div class="table-wrap"><table><thead><tr><th scope="col">Dimension</th><th scope="col">Evidence to collect</th></tr></thead><tbody>
<tr><td>Coding / DSA</td><td>Timed C solutions, clear contracts, correctness, complexity, tests, safe memory handling</td></tr>
<tr><td>Systems / role specialty</td><td>Deep explanation of one relevant component, failure modes, debugging and performance evidence</td></tr>
<tr><td>System design</td><td>Requirements, APIs, data flow, capacity estimates, bottlenecks, consistency, failures, monitoring, trade-offs</td></tr>
<tr><td>Project deep-dive</td><td>Clear personal contribution, decisions, alternatives, outcome, and learning without confidential details</td></tr>
<tr><td>Behavioral / leadership</td><td>Specific truthful examples of ownership, disagreement, feedback, ambiguity, and impact</td></tr>
<tr><td>Communication</td><td>Clarifies assumptions, narrates reasoning, responds to hints, and summarizes decisions</td></tr>
</tbody></table></div>
<h3 id="practical-readiness-gate">Practical readiness gate</h3>
<p>Use the following as a conservative practice target, not a guarantee:</p>
<ul>
<li>Complete <strong>three consecutive mock cycles</strong> with no dimension below 3 for the role's must-have areas.</li>
<li>In coding mocks, reach a correct solution or explain a viable path, test boundary cases, and state complexity without relying on a copied answer.</li>
<li>In at least two system-design mocks, explain capacity assumptions, a failure path, and one meaningful trade-off; revise the design when a constraint changes.</li>
<li>Deliver two project deep-dives and six behavioral stories truthfully, with a specific action and a result or lesson.</li>
<li>Re-solve previously missed problems after a delay without notes; record what changed and whether the same mistake returned.</li>
<li>Ask a knowledgeable reviewer for feedback at least twice and record the feedback you acted on.</li>
</ul>
<p>If a mock falls below the target, classify the failure (knowledge gap, problem-solving, coding accuracy, communication, or time management), choose one corrective exercise, and repeat the mock later. Do not average away a critical weakness in a role-essential area.</p>
<h3 id="one-page-mock-feedback-form">One-page mock feedback form</h3>
<pre><code class="language-text">Date / role family / interview type:
Problem or design prompt:
What I clarified:
What I communicated well:
Where I got stuck:
Correctness / testing gaps:
Role-specific knowledge gap:
Interviewer hints and how I used them:
Score (0-4) by relevant dimension:
One change for the next mock:
Next practice task and re-test date:</code></pre>
<h3 id="what-a-1010-handbook-can-and-cannot-mean">What a “10/10” handbook can and cannot mean</h3>
<p>A handbook can be complete, well-sequenced, technically checked, and fit for a clearly defined target role. It cannot contain every possible question, replace hands-on practice or role-specific job descriptions, or guarantee an interview outcome. The 140 prompts in this document still require a separately completed solution record for each prompt; the worked examples model the expected standard but do not constitute a full reference solution set. Treat a literal promise of “10/10 for every interview” as misleading.</p>
</section>

## Visual concept tutorials

The following tutorial content is included in full; the live app styles the diagrams and presents them interactively.

<article class="concept-card" data-concept="pointers">
      <h4>Pointers: a value and the address where it lives</h4>
      <p><strong>Simple explanation:</strong> A variable is a box holding a value. A pointer is another box holding the location of that first box. In C, <code>&amp;value</code> asks for an object's address; <code>*pointer</code> follows that address to read or change the object.</p>
      <div class="concept-visual">
        <div class="memory-relationship" role="img" aria-label="Pointer p stores address 0x1000, which points to integer value 7.">
          <div class="memory-item"><strong>pointer p</strong><small>pointer's own address: 0x2000</small><code>stores 0x1000</code></div>
          <span class="concept-arrow" aria-hidden="true">&rarr;</span>
          <div class="memory-item"><strong>integer value</strong><small>object address: 0x1000</small><code>7</code></div>
        </div>
      </div>
      <p class="concept-example"><strong>Real-world example:</strong> A linked-list node stores a pointer to the next node. The pointer lets the program follow the chain without copying every node.</p>
      <pre><code>int value = 7;
int *pointer = &amp;value;
*pointer = 9; /* value is now 9 */</code></pre>
      <p><strong>Safety check:</strong> Only dereference a pointer that is initialized, non-null, correctly aligned, and still refers to a live object.</p>
    </article>
    <article class="concept-card" data-concept="double-pointers">
      <h4>Double pointers: changing a caller's pointer</h4>
      <p><strong>Simple explanation:</strong> If <code>p</code> points to an object, <code>&amp;p</code> is the address of the pointer variable itself. A function receiving <code>Node **</code> can follow one level to find the caller's <code>Node *</code>, then change it. Two stars mean “pointer to pointer”; they do not mean “two values.”</p>
      <div class="concept-visual">
        <div class="memory-relationship" role="img" aria-label="head_ref points to the caller's head pointer; head points to the first node.">
          <div class="memory-item"><strong>head_ref</strong><small>parameter: Node **</small><code>address of head</code></div>
          <span class="concept-arrow" aria-hidden="true">&rarr;</span>
          <div class="memory-item"><strong>head</strong><small>caller variable: Node *</small><code>address of first node</code></div>
          <span class="concept-arrow" aria-hidden="true">&rarr;</span>
          <div class="memory-item"><strong>first node</strong><small>allocated object</small><code>value + next</code></div>
        </div>
      </div>
      <p class="concept-example"><strong>Real-world example:</strong> Inserting at the front of a linked list must replace the caller's head pointer. Passing <code>&amp;head</code> gives the function access to that pointer slot, even when the list is empty.</p>
      <pre><code>#include &lt;stdbool.h&gt;
#include &lt;stdlib.h&gt;

typedef struct Node {
    int value;
    struct Node *next;
} Node;

bool push_front(Node **head_ref, int value) {
    if (head_ref == NULL) return false;
    Node *node = malloc(sizeof *node);
    if (node == NULL) return false;
    node-&gt;value = value;
    node-&gt;next = *head_ref;
    *head_ref = node;
    return true;
}</code></pre>
      <p>Calling <code>push_front(&amp;head, 42)</code> lets the function assign the new node to the caller's <code>head</code>.</p>
    </article>
    <article class="concept-card" data-concept="structures">
      <h4>Structures: keep related fields together</h4>
      <p><strong>Simple explanation:</strong> A <code>struct</code> is a named record containing several fields. Each field has its own storage, so one sensor reading can carry a temperature, a timestamp, and a validity flag together.</p>
      <div class="concept-visual">
        <div class="record-box" role="img" aria-label="One SensorReading structure containing celsius, timestamp, and valid fields.">
          <strong>SensorReading record</strong>
          <div class="record-field"><span>celsius</span><code>21.5</code></div>
          <div class="record-field"><span>timestamp_ms</span><code>12500</code></div>
          <div class="record-field"><span>valid</span><code>true</code></div>
        </div>
      </div>
      <p class="concept-example"><strong>Real-world example:</strong> A telemetry sample should keep its measurement and timestamp together; otherwise code can accidentally pair the temperature from one event with the time from another.</p>
      <pre><code>#include &lt;stdbool.h&gt;

typedef struct {
    double celsius;
    unsigned long timestamp_ms;
    bool valid;
} SensorReading;

SensorReading reading = {
    .celsius = 21.5,
    .timestamp_ms = 12500,
    .valid = true
};</code></pre>
      <p>The compiler may add padding between fields for alignment. Use <code>sizeof</code> on the actual type; do not assume a portable byte layout for files or networks.</p>
    </article>
    <article class="concept-card" data-concept="unions">
      <h4>Unions: different views of the same storage</h4>
      <p><strong>Simple explanation:</strong> A <code>union</code> reserves one shared area large enough for its largest member. Its members overlap, so it holds one selected representation at a time—not all values simultaneously. Pair it with a tag that says which member is valid.</p>
      <div class="concept-visual">
        <div class="union-visual" role="img" aria-label="A ValueKind tag says VALUE_INT; one shared union storage area currently contains integer 42 and could instead hold a double.">
          <div class="union-tag">tag: VALUE_INT</div>
          <div class="union-storage">shared union storage<br>current value: 42</div>
          <div class="union-options"><span>int member</span><span>double member</span><small>same bytes, alternate use</small></div>
        </div>
      </div>
      <p class="concept-example"><strong>Real-world example:</strong> A device event might contain either a temperature reading or an error code. A tag distinguishes the event kind; the union avoids storing both payloads when only one applies.</p>
      <pre><code>typedef enum { VALUE_INT, VALUE_DOUBLE } ValueKind;

typedef struct {
    ValueKind kind;
    union {
        int integer;
        double real;
    } as;
} Value;

Value v = { .kind = VALUE_INT, .as.integer = 42 };
if (v.kind == VALUE_INT) {
    /* Read v.as.integer, not v.as.real. */
}</code></pre>
      <p>Always keep the tag consistent with the member written. Do not treat the union as several independent fields.</p>
    </article>
    <article class="concept-card" data-concept="linked-lists">
      <h4>Linked lists: nodes joined by pointers</h4>
      <p><strong>Simple explanation:</strong> A linked list is a chain of nodes. Each node stores data and the address of the next node. The head pointer identifies the first node; a null next pointer marks the end.</p>
      <div class="concept-visual">
        <div class="linked-chain" role="img" aria-label="A linked list: head points to node 10, whose next points to node 20, whose next points to null.">
          <strong>head</strong><span class="concept-arrow" aria-hidden="true">&rarr;</span>
          <div class="list-node"><strong>10</strong><span>next</span></div><span class="concept-arrow" aria-hidden="true">&rarr;</span>
          <div class="list-node"><strong>20</strong><span>next</span></div><span class="concept-arrow" aria-hidden="true">&rarr;</span>
          <div class="memory-item"><strong>NULL</strong><small>end of list</small></div>
        </div>
      </div>
      <p class="concept-example"><strong>Real-world example:</strong> An operating system or cache may keep objects in a list when items are frequently inserted or removed. If you already have the previous node, relinking can be constant time; finding an item still takes a scan.</p>
      <pre><code>typedef struct Node {
    int value;
    struct Node *next;
} Node;

/* Walk without losing the head pointer. */
for (Node *current = head; current != NULL; current = current-&gt;next) {
    /* Use current-&gt;value. */
}</code></pre>
      <p>Arrays are often faster to scan because their elements are adjacent in memory. Choose a list when its insertion/removal behavior is useful enough to justify pointer and allocation overhead.</p>
    </article>
    <article class="concept-card" data-concept="recursion">
      <h4>Recursion: solve a smaller version, then return</h4>
      <p><strong>Simple explanation:</strong> A recursive function calls itself with a smaller problem. It needs a <em>base case</em> that stops, and a recursive step that moves toward that case. Each call waits on the call stack for the smaller call to return.</p>
      <div class="concept-visual">
        <div class="recursion-frames" role="img" aria-label="Recursive sum calls count down from sum 3 to sum 2 to sum 1 to base case sum 0, then return upward.">
          <div class="call-frame">sum_to(3) waits</div>
          <div class="call-frame">sum_to(2) waits</div>
          <div class="call-frame">sum_to(1) waits</div>
          <div class="call-frame">sum_to(0) = 0 · base case</div>
          <div class="call-frame returning">return values unwind back up</div>
        </div>
      </div>
      <p class="concept-example"><strong>Real-world example:</strong> Walking a folder tree is naturally recursive: inspect a folder, then apply the same operation to each child folder. A very deep tree may exceed the call stack, so production code may use an explicit stack.</p>
      <pre><code>unsigned sum_to(unsigned n) {
    if (n == 0) return 0;             /* base case */
    return n + sum_to(n - 1);         /* smaller problem */
}</code></pre>
      <p>This example is for small values. Large inputs can overflow the result or exhaust stack space; an iterative loop may be safer.</p>
    </article>
    <article class="concept-card" data-concept="stack-heap">
      <h4>Automatic storage and allocated storage</h4>
      <p><strong>Simple explanation:</strong> Local variables usually have automatic storage duration: they stop being usable when their block/function ends. Memory returned by <code>malloc</code> remains allocated until the program releases it with <code>free</code>. “Stack” and “heap” are common implementation terms for these patterns.</p>
      <div class="concept-visual">
        <div class="stack-heap-visual" role="img" aria-label="Automatic local variable belongs to the current function lifetime; heap allocation stays alive until explicitly freed.">
          <div class="memory-column"><strong>Function lifetime</strong><span>local variable: valid in this call</span><span>return from function: lifetime ends</span></div>
          <div class="memory-column"><strong>Allocated lifetime</strong><span>malloc returns an object</span><span>free releases it when owner is done</span></div>
        </div>
      </div>
      <p class="concept-example"><strong>Real-world example:</strong> A short-lived calculation can use local variables. A response buffer that must outlive the helper function needs a clear owner, explicit allocation, and a cleanup path.</p>
      <pre><code>#include &lt;stdlib.h&gt;

int local_value = 3;
int *dynamic_value = malloc(sizeof *dynamic_value);
if (dynamic_value != NULL) {
    *dynamic_value = local_value;
    free(dynamic_value);
}</code></pre>
    </article>
    <article class="concept-card" data-concept="hash-tables">
      <h4>Hash tables: turn a key into a search location</h4>
      <p><strong>Simple explanation:</strong> A hash function turns a key into a number; the table uses that number to choose a bucket. Different keys can choose the same bucket, so the table must compare keys and handle collisions. Resizing keeps buckets from becoming too crowded.</p>
      <div class="concept-visual"><div class="concept-flow" role="list" aria-label="Key to hash value to bucket to key comparison to stored value."><div class="concept-flow-step" role="listitem">key<br><code>cat</code></div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">hash function<br>number</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">bucket<br>candidate</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">compare key<br>return value</div></div></div>
      <p class="concept-example"><strong>Real-world example:</strong> A service can map a user ID to a session record without scanning every session. Average lookup is fast when the hash spreads keys well; worst-case collisions still matter.</p>
    </article>
    <article class="concept-card" data-concept="graph-traversal">
      <h4>Graphs: model relationships, then traverse them</h4>
      <p><strong>Simple explanation:</strong> A graph has vertices (things) and edges (relationships). Breadth-first search (BFS) explores the nearest layer first using a queue; depth-first search (DFS) follows one path using a stack or recursion.</p>
      <div class="concept-visual"><div class="concept-flow" role="list" aria-label="BFS explores start node, then its neighbors, then the next layer."><div class="concept-flow-step" role="listitem">start<br>A</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">distance 1<br>B, C</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">distance 2<br>D, E</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">mark visited<br>avoid loops</div></div></div>
      <p class="concept-example"><strong>Real-world example:</strong> In a dependency graph, vertices are build tasks and edges mean “must finish first.” A topological order is possible only when the directed graph has no cycle.</p>
    </article>
    <article class="concept-card" data-concept="dynamic-programming">
      <h4>Dynamic programming: remember answers to smaller problems</h4>
      <p><strong>Simple explanation:</strong> When a problem repeats the same smaller questions, calculate each answer once and store it. A recurrence explains how a larger answer uses smaller answers; a table is the memory of prior work.</p>
      <div class="concept-visual"><table class="dp-table" aria-label="Example dynamic-programming table for fewest coins using denominations 1 and 3."><thead><tr><th>amount</th><th>0</th><th>1</th><th>2</th><th>3</th><th>4</th></tr></thead><tbody><tr><th>fewest coins</th><td>0</td><td>1</td><td>2</td><td>1</td><td>2</td></tr></tbody></table></div>
      <p class="concept-example"><strong>Real-world example:</strong> A vending machine can compute the fewest coins for each amount and reuse previous amounts instead of trying every possible combination repeatedly.</p>
      <p>Define the state, base case, and transition first. Choose a sentinel carefully so adding one cannot overflow.</p>
    </article>
    <article class="concept-card" data-concept="concurrency">
      <h4>Concurrency: coordinate threads that share data</h4>
      <p><strong>Simple explanation:</strong> Two threads can interleave their steps. If both update the same value without coordination, one update may be lost. A mutex gives one thread at a time access to a protected region; all code must follow the same locking rule.</p>
      <div class="concept-visual">
        <div class="concept-lanes" role="img" aria-label="Thread A and Thread B both need a shared counter; a mutex lets one update at a time.">
          <div class="thread-lane"><strong>Thread A</strong><span>lock</span><span>counter++</span><span>unlock</span></div>
          <div class="thread-lane"><strong>Thread B</strong><span>wait for lock</span><span>counter++</span><span>unlock</span></div>
          <div class="shared-resource">shared counter: protected invariant</div>
        </div>
      </div>
      <p class="concept-example"><strong>Real-world example:</strong> Multiple request workers updating a shared metrics counter need synchronization or an atomic operation; otherwise reports can undercount events.</p>
      <p>Locking prevents a data race only when every conflicting access follows the lock discipline. Keep critical sections short and avoid inconsistent lock ordering.</p>
    </article>
    <article class="concept-card" data-concept="network-framing">
      <h4>Network framing: turn a byte stream into messages</h4>
      <p><strong>Simple explanation:</strong> TCP delivers an ordered stream of bytes, not ready-made messages. One read may return half a message, several messages, or any amount in between. The application defines framing, often with a fixed header that contains the payload length.</p>
      <div class="concept-visual"><div class="concept-flow" role="list" aria-label="Read fixed-size length header, validate it, read exactly that many payload bytes, then parse."><div class="concept-flow-step" role="listitem">read full<br>length header</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">validate length<br>and limit</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">read payload<br>until complete</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">parse or reject<br>safely</div></div></div>
      <p class="concept-example"><strong>Real-world example:</strong> A chat client may receive a message in multiple TCP reads. It accumulates the header, checks the announced size, and then waits for the full body before decoding it.</p>
      <p>Reject lengths that exceed configured limits before allocating memory. Handle timeout, orderly close, interruption, and other I/O errors distinctly.</p>
    </article>
    <article class="concept-card" data-concept="storage-durability">
      <h4>Storage durability: what must survive a crash?</h4>
      <p><strong>Simple explanation:</strong> A write is durable only when the system's promised data has reached the persistence boundary. Software often writes a recovery record first, flushes it, then writes data. After a crash, recovery checks records and finishes or discards incomplete work.</p>
      <div class="concept-visual"><div class="concept-flow" role="list" aria-label="Write intent log, persist log, write data, commit, replay valid records after restart."><div class="concept-flow-step" role="listitem">write intent<br>to log</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">flush log<br>to stable storage</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">write data<br>and commit</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">after crash<br>replay safely</div></div></div>
      <p class="concept-example"><strong>Real-world example:</strong> A file system journal or database write-ahead log helps reconstruct a consistent state after sudden power loss.</p>
      <p>Checksums detect some corruption but do not repair it. Correctness depends on write ordering, flush semantics, and a tested recovery procedure.</p>
    </article>
    <article class="concept-card" data-concept="dma">
      <h4>DMA: a device moves data with less CPU copying</h4>
      <p><strong>Simple explanation:</strong> Direct Memory Access lets a device transfer a block between itself and memory. The CPU prepares the transfer, the device performs it, then an interrupt or completion signal tells software the work is done.</p>
      <div class="concept-visual"><div class="concept-flow" role="list" aria-label="CPU prepares buffer, device transfers via DMA, completion interrupt arrives, CPU synchronizes and consumes data."><div class="concept-flow-step" role="listitem">CPU prepares<br>buffer and request</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">device transfers<br>to or from RAM</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">completion<br>interrupt</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">CPU syncs and<br>uses the data</div></div></div>
      <p class="concept-example"><strong>Real-world example:</strong> A storage controller can DMA a disk block into a prepared RAM buffer while the CPU does other work.</p>
      <p>The driver must keep the buffer alive, follow alignment and cache-coherence rules, and transfer ownership at the documented points. <code>volatile</code> alone is not enough.</p>
    </article>
    <article class="concept-card" data-concept="gpu-parallelism">
      <h4>GPU parallelism: many similar operations at once</h4>
      <p><strong>Simple explanation:</strong> A CPU is optimized for a few flexible tasks; a GPU is built to run many similar operations in parallel. Work is divided among threads, grouped into warps, and fed by device memory.</p>
      <div class="concept-visual"><div class="concept-flow" role="list" aria-label="CPU prepares data, transfers to GPU, many GPU threads compute, results return."><div class="concept-flow-step" role="listitem">CPU prepares<br>input array</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">transfer to<br>device memory</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">many threads<br>compute items</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">collect result<br>and validate</div></div></div>
      <p class="concept-example"><strong>Real-world example:</strong> Adding two very large arrays offers many independent additions. For a tiny array, launch and transfer overhead may cost more than the calculation.</p>
      <p>This page uses C for CPU examples. NVIDIA CUDA kernel syntax is CUDA C++, not ISO C; do not confuse a CPU C loop with a GPU kernel.</p>
    </article>
    <article class="concept-card" data-concept="ai-inference">
      <h4>AI inference: use a trained model to answer a request</h4>
      <p><strong>Simple explanation:</strong> A trained model contains learned weights. Inference converts an input into tensors, runs the model using those weights, and turns the output into a result. The model, temporary activations, and any cache all use memory.</p>
      <div class="concept-visual"><div class="concept-flow" role="list" aria-label="Request arrives, becomes tensors, waits or joins a batch, model runs, response and metrics are returned."><div class="concept-flow-step" role="listitem">request<br>and tokenize</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">queue or<br>form a batch</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">run model<br>and manage memory</div><span class="concept-arrow" aria-hidden="true">&rarr;</span><div class="concept-flow-step" role="listitem">return output<br>and measure</div></div></div>
      <p class="concept-example"><strong>Real-world example:</strong> An assistant service may combine several small requests into a batch to improve hardware use, but waiting for a batch can increase a user's response time.</p>
      <p>Measure throughput, p95/p99 latency, memory, and output quality separately. Batching and key/value caching trade memory and delay against compute reuse.</p>
    </article>

## All 36 weekly explanations, examples, and visual flows

### Week 1: Programs, terminal, C17 compiler, editor, Git

**Weekly checkpoint:** Build, run, change, and debug a tiny C program; create a local Git history.

**In simple terms:** A C program moves through tools before the computer can run it: source is translated, linked, then loaded by the operating system.

**Real-world example:** A small temperature converter is a good first project: edit one source file, compile it, run it, change a formula, and inspect the new result.

**Visual flow - From C source to a running program:** Write .c and .h source -> Preprocess includes and macros -> Compile each file to an object -> Link objects and libraries -> OS loads and runs the executable

**Diagram takeaway:** The compiler translates source; the linker joins separately compiled pieces; the operating system starts the executable.

### Week 2: C variables, types, expressions, conditions, loops, functions, I/O

**Weekly checkpoint:** Build a command-line calculator with input validation and tests.

**In simple terms:** Types describe what a value means and which operations make sense; functions give repeated work a named, testable boundary.

**Real-world example:** A calculator should parse text, reject invalid numbers, perform one operation, and print either a result or a useful error.

**Visual flow - A safe command-line calculator:** Read input text -> Parse numbers and operator -> Validate syntax and range -> Compute only valid operands -> Print result or clear error

**Diagram takeaway:** Keep parsing, validation, computation, and output separate so each part can be tested.

### Week 3: Arrays, strings, pointers, stack and heap

**Weekly checkpoint:** Explain the difference between a value, an address, and a pointer.

**In simple terms:** A pointer stores a location. Dereferencing follows that location to the object; the pointer and the object are separate things.

**Real-world example:** A linked-list node points to the next node. If the pointer is wrong or the node's lifetime ended, following it is unsafe.

**Visual flow - Values, addresses, pointers, and ownership:** Object stores a value -> Pointer stores its address -> Dereference accesses that object -> Owner uses the allocation -> Owner releases it once

**Diagram takeaway:** A pointer is an address, not the object itself. Lifetime and ownership determine when access is safe.

### Week 4: Complexity, arrays, strings, searching, sorting

**Weekly checkpoint:** Compare linear search with a faster search and measure both.

**In simple terms:** Complexity describes how work grows as input grows. Count repeated work, then state time and extra memory separately.

**Real-world example:** For a contact search, scanning 100 names may be fine; at millions of names, sorting or indexing can change the growth dramatically.

**Visual flow - Reasoning about algorithm growth:** Choose input size n -> Count repeated operations -> Keep the dominant growth term -> State time and extra space -> Measure real workloads

**Diagram takeaway:** Big-O compares growth as inputs scale; measurement checks constants, memory layout, and I/O in practice.

### Week 5: Hash tables, sets, linked lists, stacks, queues

**Weekly checkpoint:** Implement each structure and explain its trade-offs.

**In simple terms:** Data structures are ways to organize data around the operations you need: lookup, insertion, removal, or priority.

**Real-world example:** A cache can use a hash table to find a key and a linked list to move recently used entries to the front.

**Visual flow - How a hash-table lookup works:** Start with a key -> Hash key to an index -> Select a bucket -> Compare keys to handle collisions -> Return the matching value

**Diagram takeaway:** A hash narrows the search; collision handling and resizing keep the table correct as it grows.

### Week 6: Recursion, binary search, trees, and heaps

**Weekly checkpoint:** Solve tree traversal and priority-queue problems.

**In simple terms:** Recursion solves a smaller instance until a base case stops the calls. Trees and divide-and-conquer problems naturally repeat this pattern.

**Real-world example:** A folder-size tool can total a directory by adding each file size and recursively visiting its subfolders.

**Visual flow - Binary search halves a sorted range:** Set a sorted half-open range -> Choose its midpoint -> Compare midpoint with target -> Keep the possible half -> Stop when found or range is empty

**Diagram takeaway:** The comparison chooses left or right. Each step discards about half the remaining candidates.

### Week 7: Graphs, BFS, DFS, topological order

**Weekly checkpoint:** Draw and traverse a dependency graph.

**In simple terms:** A graph models things and their relationships. BFS explores near neighbors first; DFS follows one path before backing up.

**Real-world example:** Build software uses a dependency graph so a library is built before programs that depend on it.

**Visual flow - Traversing a dependency graph:** Choose a start vertex -> Mark it visited -> Queue for BFS or push for DFS -> Visit unvisited neighbors -> Repeat until work is empty

**Diagram takeaway:** Marking vertices prevents repeated work. Topological ordering additionally requires a directed acyclic graph.

### Week 8: CPU, registers, instructions, memory hierarchy

**Weekly checkpoint:** Diagram a program's path from source code to CPU execution.

**In simple terms:** The CPU gets data from a hierarchy: tiny fast registers and caches, larger RAM, then much slower persistent storage.

**Real-world example:** A video filter often runs faster when it walks image pixels in adjacent memory rather than jumping randomly between them.

**Visual flow - The memory hierarchy:** Registers: tiniest and fastest -> CPU caches: nearby copies -> RAM: working data -> SSD or disk: persistent -> Fetch data back toward the CPU

**Diagram takeaway:** Capacity grows as access gets slower. Locality lets caches keep recently or nearby used data close.

### Week 9: Operating systems: process, thread, virtual memory, files

**Weekly checkpoint:** Explain what the OS provides to an application.

**In simple terms:** The operating system gives programs protected memory and services such as files and sockets; system calls request privileged work.

**Real-world example:** When an application opens a file, it asks the OS; the process receives a handle and does not directly control the disk hardware.

**Visual flow - An application request through the OS:** Process uses virtual addresses -> Call an OS service -> Kernel checks permissions -> Driver or subsystem does work -> Result returns to the process

**Diagram takeaway:** The OS isolates processes and mediates protected operations such as files, networking, and devices.

### Week 10: Concurrency: races, locks, atomics, deadlocks

**Weekly checkpoint:** Write and test a small thread-safe counter.

**In simple terms:** Threads can interleave unpredictably. Protect shared invariants with a mutex or an appropriate atomic operation.

**Real-world example:** Two web workers incrementing one shared request counter can lose updates unless the increment is synchronized.

**Visual flow - Protecting shared state with a lock:** Thread requests the mutex -> One thread acquires the lock -> Read or change shared invariant -> Release the lock -> Another waiting thread proceeds

**Diagram takeaway:** Keep the critical section small and use one consistent lock order to reduce races and deadlocks.

### Week 11: Networking: addresses, TCP/UDP, sockets, timeouts

**Weekly checkpoint:** Explain and diagram a request from client to server.

**In simple terms:** A network is not a perfect pipe. Data can arrive late, partially, more than once after retries, or not at all.

**Real-world example:** A chat client should assemble a framed message from TCP bytes, validate its size, and use a deadline when waiting.

**Visual flow - A reliable client-server exchange:** Resolve server name -> Connect with a deadline -> Send framed request bytes -> Read until full response arrives -> Validate result or retry safely

**Diagram takeaway:** TCP is a byte stream: reads and writes can be partial. A timeout does not prove the server did no work.

### Week 12: Testing, debugging, review, Stage 1 assessment

**Weekly checkpoint:** Complete a timed coding set and explain three topics without notes.

**In simple terms:** Tests provide evidence about behavior. Good coverage includes ordinary inputs, boundaries, invalid inputs, and failure paths.

**Real-world example:** For a parser, test an empty file, a valid record, a truncated record, an oversized length, and a bad checksum.

**Visual flow - From implementation to interview-ready evidence:** Clarify expected behavior -> Implement a small solution -> Test normal and boundary cases -> Debug and review failures -> Explain choices without notes

**Diagram takeaway:** A passing happy-path test is not enough; demonstrate edge cases, reasoning, and a clear explanation.

### Week 13: C ownership, lifetime, allocation, cleanup, error handling

**Weekly checkpoint:** Write a C component that owns memory or a file and test cleanup paths.

**In simple terms:** C does not automatically release allocated resources. Make one owner responsible for each allocation and every cleanup path.

**Real-world example:** A request handler that allocates a response buffer must free it after sending and also free it if validation or writing fails.

**Visual flow - C resource ownership and cleanup:** Acquire memory or a handle -> Record its owner and lifetime -> Use it while valid -> Handle every failure path -> Release exactly once

**Diagram takeaway:** Make cleanup visible. One owner and one cleanup path help avoid leaks, use-after-free, and double-free.

### Week 14: Linux system programming: files, processes, threads, IPC, syscalls

**Weekly checkpoint:** Draw and explain a user-space program's path through the OS.

**In simple terms:** System programming connects a C process to OS interfaces: files, processes, threads, pipes, sockets, and system calls.

**Real-world example:** A log collector reads a file in chunks and must handle short reads, interrupted calls, end-of-file, and errors distinctly.

**Visual flow - A POSIX system call path:** C program calls an API -> Library wrapper prepares request -> System-call boundary enters kernel -> Kernel accesses file or device -> Return value or error comes back

**Diagram takeaway:** POSIX APIs are operating-system interfaces, not ISO C. Check return values and preserve error information.

### Week 15: Embedded systems and real-time concepts

**Weekly checkpoint:** Draw an event-driven device state machine.

**In simple terms:** Embedded software works with physical inputs and strict limits. Interrupt handlers should be short; deadlines matter, not just average speed.

**Real-world example:** A thermostat samples a sensor, filters readings, and switches a heater while staying within a temperature and timing range.

**Visual flow - An embedded sensor event:** Sensor signals a new sample -> Interrupt handler does bounded work -> Sample enters a buffer or queue -> Worker task processes it -> Output meets its deadline

**Diagram takeaway:** Keep interrupt work short; move longer processing to a task and account for timing and buffer limits.

### Week 16: Hardware/software interfaces: MMIO, DMA, I2C/SPI/UART, PCIe

**Weekly checkpoint:** Diagram a device request from CPU to hardware and back.

**In simple terms:** MMIO exposes device controls; DMA moves data between a device and memory. Correctness depends on ownership, ordering, and alignment.

**Real-world example:** A network card can DMA incoming packets into prepared buffers while the CPU processes other packets.

**Visual flow - CPU, MMIO, and DMA working together:** CPU configures device registers -> Device owns a DMA buffer -> Device transfers data -> Interrupt reports completion -> CPU synchronizes and checks data

**Diagram takeaway:** DMA requires explicit buffer lifetime, alignment, cache handling, and ownership transitions.

### Week 17: Storage: block/file/object, I/O path, filesystem basics

**Weekly checkpoint:** Draw a write path from application to persistent device.

**In simple terms:** Storage has layers: an application writes, a file system and block layer prepare I/O, and a device eventually persists it.

**Real-world example:** Saving a document may pass through a page cache before a storage device confirms durable data.

**Visual flow - An application write through storage:** Application writes bytes -> Filesystem updates file state -> Block layer forms I/O -> Controller sends device commands -> SSD or disk persists blocks

**Diagram takeaway:** A successful write call may only mean data reached a cache. Persistence needs the right flush and durability contract.

### Week 18: Storage correctness: durability, crash recovery, checksums, replication, RAID

**Weekly checkpoint:** Explain what happens if power fails during a write.

**In simple terms:** Crash recovery needs a defined order: record enough intent, make it durable, update data, and replay only valid work after restart.

**Real-world example:** If power fails while updating an account balance, a write-ahead log helps the service restore a consistent old or new value.

**Visual flow - Crash-safe update with a write-ahead log:** Append intent to the log -> Persist the log record -> Write the new data -> Mark or checkpoint completion -> Replay valid records after a crash

**Diagram takeaway:** Write ordering matters: recovery uses durable log records to decide which changes are safe to replay.

### Week 19: Distributed systems: failure, consistency, replication, partitioning

**Weekly checkpoint:** Design a simple replicated key-value service on paper.

**In simple terms:** Distributed nodes fail independently. A timeout means the answer is unknown; it does not prove the remote node is dead.

**Real-world example:** An order service may replicate a purchase record and use an idempotency key so a retry does not charge the customer twice.

**Visual flow - Replicating a key-value update:** Client sends an idempotent request -> Leader assigns an update order -> Replicas store the update -> Required acknowledgements arrive -> Leader commits and responds

**Diagram takeaway:** A timeout leaves the outcome uncertain. Retries need request IDs or another duplicate-safe design.

### Week 20: System design: requirements, API, capacity, bottlenecks, trade-offs

**Weekly checkpoint:** Complete one timed design discussion.

**In simple terms:** System design begins with users and requirements, then chooses APIs, data, capacity, components, and failure behavior.

**Real-world example:** Designing a photo service starts by estimating upload size and reads, then deciding how metadata and image files are stored.

**Visual flow - A system-design conversation:** Clarify users and requirements -> Define API and data model -> Estimate scale and capacity -> Choose components and boundaries -> Explore bottlenecks and failures

**Diagram takeaway:** Start from requirements, then justify each design choice with trade-offs and operational consequences.

### Week 21: GPU foundations: parallel work, warps/threads, memory hierarchy

**Weekly checkpoint:** Explain CPU/GPU differences and data movement.

**In simple terms:** A GPU is useful when there is enough similar work to run in parallel and data movement does not dominate the calculation.

**Real-world example:** Adding two million array elements is many independent operations; adding ten elements may be cheaper on the CPU.

**Visual flow - How work moves through a GPU:** CPU prepares input -> Copy input to device memory -> Launch a kernel -> Threads execute in warps -> Copy or consume the result

**Diagram takeaway:** Parallel execution helps only when enough work offsets launch and data-transfer costs.

### Week 22: GPU execution, CUDA concepts, and performance

**Weekly checkpoint:** Implement CPU vector addition in C and diagram GPU work distribution.

**In simple terms:** Performance work is a measured loop: profile, find a bottleneck, change one thing, benchmark, and re-check correctness.

**Real-world example:** If a GPU program spends more time copying arrays than calculating, reducing transfers can help more than optimizing arithmetic.

**Visual flow - A GPU performance-improvement loop:** Profile the full workload -> Find transfer or kernel bottleneck -> Improve access or parallel mapping -> Benchmark the same workload -> Check correctness and latency

**Diagram takeaway:** Coalesced memory access can help; maximizing occupancy alone does not guarantee better performance.

### Week 23: AI/ML vocabulary: model, tensor, training, inference, batch

**Weekly checkpoint:** Explain the path from input data to model output.

**In simple terms:** Training adjusts model weights from examples; inference uses fixed learned weights to process new input tensors.

**Real-world example:** A camera classifier trains on labeled images, then uses the saved model to label a new frame.

**Visual flow - From training data to AI inference:** Prepare and validate data -> Train and evaluate a model -> Save model weights -> Convert input to tensors -> Run inference and inspect output

**Diagram takeaway:** Training produces parameters; inference applies them to new inputs. Tensor shape, precision, and memory all matter.

### Week 24: AI systems: inference service, batching, latency, throughput, memory

**Weekly checkpoint:** Draw an inference-serving architecture and identify bottlenecks.

**In simple terms:** Inference serving manages queues, batches, model memory, and response deadlines; improving throughput can increase waiting time.

**Real-world example:** A translation service may batch requests for GPU efficiency but cap the wait so a single user is not delayed too long.

**Visual flow - An inference-serving request:** Receive and tokenize request -> Queue by deadline and size -> Batch compatible requests -> Run model with memory or KV cache -> Return output and record metrics

**Diagram takeaway:** Batching can raise throughput but add queueing delay. Track tail latency, memory, and quality separately.

### Week 25: Testing strategy: unit, integration, stress, fault injection

**Weekly checkpoint:** Write a test plan for a storage or device component.

**In simple terms:** Unit, integration, stress, and fault-injection tests answer different questions; combine them around risks and failure modes.

**Real-world example:** A storage component should be tested for normal writes, full disks, interrupted writes, restart recovery, and concurrent access.

**Visual flow - Testing from small parts to failures:** Unit-test a function -> Integrate collaborating components -> Stress realistic workloads -> Inject failures and recover -> Review results before release

**Diagram takeaway:** Different test levels reveal different defects; none alone proves the system is defect-free.

### Week 26: Debugging and performance: profiling, latency, CPU, memory, I/O

**Weekly checkpoint:** Write a root-cause analysis for a toy failure or slow program.

**In simple terms:** Debugging starts with a reproducible symptom. Profiling helps distinguish CPU, memory, I/O, and waiting time.

**Real-world example:** If a dashboard is slow only with large accounts, profile a representative account and inspect query, allocation, and sorting costs.

**Visual flow - Debugging and performance investigation:** Reproduce the symptom -> Measure a baseline -> Profile to find a hot path -> Test one root-cause hypothesis -> Compare results and regressions

**Diagram takeaway:** Change one thing at a time and use measurements that match the actual user-visible problem.

### Week 27: Reliability: SLOs, monitoring, overload, recovery, rollout

**Weekly checkpoint:** Design a safe rollout and rollback plan.

**In simple terms:** Reliability is planned response to failure: detect symptoms, limit harm, recover safely, and learn from what happened.

**Real-world example:** A rollout with health checks and a tested rollback can stop a bad release before it affects every user.

**Visual flow - Reliability and incident response:** Observe SLO and symptoms -> Detect and declare the incident -> Mitigate user impact -> Recover or roll back safely -> Review causes and follow-ups

**Diagram takeaway:** Prefer controlled mitigation and verified recovery over speculative changes during an incident.

### Week 28: Security basics: input validation, memory safety, access boundaries

**Weekly checkpoint:** Threat-model a small service or device interface.

**In simple terms:** Treat input as untrusted. Check lengths and arithmetic before accessing memory, then validate meaning and permission.

**Real-world example:** A packet parser must reject a claimed payload length larger than the received buffer before copying bytes.

**Visual flow - Safely handling untrusted bytes:** Receive untrusted input -> Check length and bounds -> Decode with explicit format -> Validate values and permissions -> Reject safely or process

**Diagram takeaway:** Validate before reading or allocating. A parser should never trust a length or offset from input.

### Week 29: Low-level design: components, APIs, ownership, state machines

**Weekly checkpoint:** Design a bounded queue or device-management module.

**In simple terms:** Low-level design makes one component's API, state, ownership, errors, and tests explicit.

**Real-world example:** A bounded queue needs defined behavior when empty, full, closing, or used by multiple threads.

**Visual flow - Low-level design for a component:** Define caller-facing API -> Assign data and resource owners -> Model valid states -> Handle errors and transitions -> Test invariants and boundaries

**Diagram takeaway:** A clear API, ownership contract, and state machine make a small component easier to review and reuse.

### Week 30: High-level design: service boundaries, scale, consistency, failure

**Weekly checkpoint:** Complete a second senior-level system design.

**In simple terms:** High-level design connects service boundaries, data ownership, consistency, scale, and recovery into one system.

**Real-world example:** A configuration service needs a clear owner for updates, a replication rule, and a safe behavior when a region is unreachable.

**Visual flow - High-level service design:** Define user-visible behavior -> Split service responsibilities -> Choose storage and replication -> Plan scale and consistency -> Design failure and recovery

**Diagram takeaway:** Service boundaries should follow requirements and ownership, not just fashionable architecture patterns.

### Week 31: Performance engineering and measured trade-offs

**Weekly checkpoint:** Benchmark a small program and explain what the measurement proves.

**In simple terms:** A benchmark is evidence only when the workload is representative, the baseline is reproducible, and correctness is unchanged.

**Real-world example:** Compare p95 latency for the same request mix before and after a cache change, not just a tiny synthetic loop.

**Visual flow - Measure before and after optimization:** Choose representative workload -> Record a reproducible baseline -> Identify the limiting resource -> Make a focused change -> Compare latency, throughput, and cost

**Diagram takeaway:** A faster microbenchmark is useful only if it represents the real workload and preserves correctness.

### Week 32: Technical leadership: decisions, reviews, mentoring, collaboration

**Weekly checkpoint:** Prepare truthful stories about influence and teamwork.

**In simple terms:** Technical leadership is helping a group make sound decisions, see risks, and deliver outcomes—not simply assigning tasks.

**Real-world example:** An engineer can unblock a project by writing down two design options, their failure modes, and a reversible next step.

**Visual flow - Turning technical leadership into outcomes:** Understand team context -> Surface options and trade-offs -> Make and explain a decision -> Align, review, and mentor -> Measure outcome and learn

**Diagram takeaway:** Leadership is visible in clearer decisions, reduced risk, and stronger teammates—not title alone.

### Week 33: Project deep-dives: storage, embedded, and systems work

**Weekly checkpoint:** Explain two projects in 10 minutes each, with follow-up questions.

**In simple terms:** A project deep-dive explains the problem, constraints, your decisions, failures, results, and what you learned.

**Real-world example:** For a storage project, show the write path, a crash scenario, the recovery choice, and a measured reliability or latency result.

**Visual flow - A clear project deep-dive:** State the problem and constraints -> Draw the system boundary -> Explain a key decision -> Describe a failure and response -> Show measured impact and learning

**Diagram takeaway:** Separate your contribution from the team's and support claims with truthful, appropriately sanitized evidence.

### Week 34: Coding interview simulations

**Weekly checkpoint:** Complete two timed mocks and review mistakes.

**In simple terms:** A coding interview is a reasoning conversation: clarify, choose an approach, implement, test, and explain complexity.

**Real-world example:** For a duplicate-detection task, discuss a simple nested-loop baseline before choosing a set or hash table.

**Visual flow - A repeatable coding-interview flow:** Clarify examples and constraints -> State a simple baseline -> Choose a data structure or invariant -> Implement in small steps -> Test edges and explain complexity

**Diagram takeaway:** Communicate while solving. A correct solution plus edge-case reasoning is stronger than rushing silently.

### Week 35: Design and behavioral interview simulations

**Weekly checkpoint:** Complete one design and one behavioral mock.

**In simple terms:** Design interviews test trade-offs; behavioral interviews test how you acted in real situations. Both need clear evidence and reflection.

**Real-world example:** For an outage story, state the impact, your role, the mitigation, the verified recovery, and the follow-up that prevented recurrence.

**Visual flow - Design and behavioral interview practice:** Clarify the prompt and scope -> Explain architecture or situation -> Compare decisions and alternatives -> State outcomes with evidence -> Reflect on lessons and trade-offs

**Diagram takeaway:** For behavioral stories, be specific about your own actions; for design, make assumptions and failures explicit.

### Week 36: Role targeting, final review, sustainable practice plan

**Weekly checkpoint:** Build a role-to-skill map and a next-90-day plan.

**In simple terms:** A study plan should connect role requirements to demonstrated skills, then target the biggest gaps with practice and review.

**Real-world example:** Compare three real job descriptions, mark repeated skills, and build one project or interview exercise that provides evidence for a gap.

**Visual flow - A sustainable role-targeting plan:** Read a real role description -> Map required skills to evidence -> Choose the highest-value gaps -> Schedule study and practice -> Review results and adjust

**Diagram takeaway:** Use the job requirements and your evidence to guide the next cycle; keep the plan sustainable and specific.

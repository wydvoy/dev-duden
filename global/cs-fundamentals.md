# CS Fundamentals

Basic computer science and computing terms used across every field.

### ASCII
**Meaning:** The American Standard Code for Information Interchange, a 7-bit character set mapping 128 codes to English letters, digits, punctuation and control characters. Its codes form the first 128 code points of Unicode and the single-byte range of UTF-8.
**Usage:** "Keep the file names plain ASCII so the old build tools don't choke on them."
**Related:** Unicode (code point), UTF-8 and UTF-16 (Unicode encodings), character encoding
**Plain:** ASCII (American Standard Code for Information Interchange) is an old, basic list that gives each English letter, digit and symbol a number computers can store.
**Simple:** A secret-code chart where A is 65, B is 66, and so on, shared by nearly every computer.

### Base64
**Meaning:** An encoding that represents binary data using 64 printable ASCII characters, turning every 3 bytes into 4 characters. It lets binary content travel through text-only channels like JSON, email or data URLs, but adds about 33% size and is not encryption.
**Usage:** "The image is embedded as Base64 in the JSON, which is why the payload is a third bigger."
**Related:** ASCII, character encoding, data URL
**Plain:** A way of turning any file, like a picture, into plain letters and numbers so it can be sent where only text is allowed. It does not hide or protect the content.
**Simple:** Spelling out a phone number in words so it fits in a form that only accepts letters.

### binary and hexadecimal (number bases)
**Meaning:** Base-2 notation uses digits 0 and 1, matching how hardware stores bits; base-16 (hex) uses 0-9 and A-F, with each hex digit standing for exactly four bits. Hex is the compact way to read memory addresses, colors and byte dumps.
**Usage:** "The flag is 0x20 in hex, which is bit five in binary."
**Related:** bit and byte, bit manipulation (bitwise operations, bitmask), endianness
**Plain:** Two ways of writing numbers: binary uses only 0 and 1, the way computers store them; hexadecimal packs four binary digits into one symbol for easier reading.
**Simple:** Like writing a date as 2026-12-20 or 'twentieth of December': same value, different notation for different readers.

### bit and byte
**Meaning:** A bit is the smallest unit of digital data, a single 0 or 1. A byte is a group of bits, today almost always 8, and is the smallest unit most computers address in memory; storage and file sizes are counted in bytes.
**Usage:** "Network speed is quoted in megabits, file size in megabytes, so divide by eight."
**Related:** binary and hexadecimal (number bases), bit manipulation (bitwise operations, bitmask), endianness
**Plain:** A bit is one tiny on-or-off value. A byte is a group of eight bits, enough to store one simple letter.
**Simple:** A bit is one light bulb on or off; a byte is a row of eight bulbs spelling one letter.

### Boolean logic (AND, OR, NOT, XOR)
**Meaning:** The algebra of true and false values with operations AND, OR, NOT and XOR. It underlies conditions in code, search filters and digital circuits, and identities like De Morgan's laws help simplify complex conditions.
**Usage:** "That condition is unreadable; apply De Morgan and flip it to a single OR."
**Related:** bit manipulation (bitwise operations, bitmask), short-circuit evaluation, conditional
**Plain:** Rules for combining yes-or-no answers, such as 'both must be true' (AND) or 'at least one is true' (OR).
**Simple:** You can go out if homework is done AND it isn't raining; you're happy with tea OR coffee.

### character encoding
**Meaning:** The rules mapping characters to byte sequences so text can be stored and transmitted, such as ASCII, UTF-8, UTF-16 or legacy code pages. Reading bytes with the wrong encoding produces garbled text known as mojibake.
**Usage:** "The names show up as garbage because the CSV is Windows-1252 and we're reading it as UTF-8."
**Related:** UTF-8 and UTF-16 (Unicode encodings), Unicode (code point), ASCII
**Plain:** The agreed rule for turning letters into numbers a computer stores, and back. If two programs use different rules, words come out scrambled.
**Simple:** Two people using different cipher wheels: the message arrives, but reads as nonsense.

### command-line interface (CLI)
**Meaning:** A text-based interface where users run programs by typing commands with arguments and flags, receiving text output. CLIs are scriptable and composable, which makes them central to automation, servers and developer tooling.
**Usage:** "There's no UI yet, but the CLI takes a --dry-run flag so you can see what it would change."
**Related:** shell (command interpreter, Bash), standard streams (stdin, stdout, stderr), pipe (shell pipeline)
**Plain:** A way of using a program by typing text commands instead of clicking buttons. CLI stands for command-line interface.
**Simple:** Ordering at a counter by saying exactly what you want, instead of pointing at pictures on a menu.

### operating system (OS)
**Meaning:** The core software that manages hardware such as CPU, memory, storage and devices, and provides services to programs, including processes, files, networking and security. Windows, Linux, macOS, Android and iOS are examples.
**Usage:** "It works on Linux but the operating system on the test machines handles file paths differently."
**Related:** kernel, process (OS process), system call, file system
**Plain:** The main software that runs a computer or phone, shares its parts between apps and lets them save files and use the network. OS stands for operating system.
**Simple:** The manager of a building who hands out rooms, keys and electricity so every tenant can work.

### pipe (shell pipeline)
**Meaning:** An operating-system mechanism that connects one process's standard output to another's standard input, written with | in shells. Pipelines chain small tools into data-processing workflows that stream without temporary files.
**Usage:** "Pipe the log through grep and sort to see which error shows up most."
**Related:** standard streams (stdin, stdout, stderr), shell (command interpreter, Bash), process (OS process)
**Plain:** A way of connecting programs so the output of one is fed straight into the next, like linking tools in a row.
**Simple:** A bucket brigade: each person passes what they receive to the next, who does something with it.

### process (OS process)
**Meaning:** A running instance of a program with its own virtual address space, open files and resources, managed by the operating system. A process contains one or more threads, which share its memory; separate processes are isolated from each other.
**Usage:** "Run the importer as a separate process so a crash in it can't take down the editor."
**Related:** Main thread, operating system (OS), virtual memory (address space), process model (title process)
**Plain:** A program that is currently running, with its own private memory. One app can run as one or several of these.
**Simple:** A process is a kitchen with its own pantry; threads are cooks sharing that kitchen and pantry.

### pseudo-random number generator (PRNG)
**Meaning:** An algorithm that produces a deterministic sequence of numbers that looks random, fully determined by its initial seed. Simulations and games use fast PRNGs for reproducibility; security needs a cryptographically secure generator instead.
**Usage:** "Give each system its own PRNG so adding a particle effect doesn't change the loot rolls."
**Related:** seeds (random seeds, RNG state), world seed (seeded procedural generation), DRBG (deterministic random bit generator)
**Plain:** A formula that makes numbers that look random but are actually fixed by a starting number, so the same start gives the same sequence.
**Simple:** A shuffled deck stacked in a known order: it looks random, but anyone with the same stack deals identical cards.

### regular expression (regex)
**Meaning:** A compact pattern language for matching, searching, extracting and replacing text, using constructs like character classes, quantifiers, anchors and groups. Supported in most languages and tools, though dialects differ slightly.
**Usage:** "A quick regex pulls the version number out of every file name in the folder."
**Related:** Regex DoS (ReDoS), string matching, grep
**Plain:** A short code that describes a text pattern, like 'five digits in a row', so a computer can find or change every match.
**Simple:** Like telling a helper 'find every word that starts with capital B and ends in -ing' instead of listing each word.

### shell (command interpreter, Bash)
**Meaning:** A program that reads typed commands or scripts, runs other programs and connects them with pipes, variables and control flow. Common shells include Bash, Zsh and PowerShell; a terminal window is the app that hosts the shell.
**Usage:** "Wrap those five steps in a shell script so CI runs the same commands we do."
**Related:** command-line interface (CLI), pipe (shell pipeline), Shell injection
**Plain:** The program behind a text window that takes the commands you type and runs them, one after another or as saved scripts.
**Simple:** Like a receptionist who takes your typed requests and sends each one to the right department.

### SSH (Secure Shell)
**Meaning:** A cryptographic network protocol for secure remote login, command execution, port forwarding and file transfer, authenticated by passwords or key pairs. It is also a common transport for Git.
**Usage:** "Add your public key to the server so you can SSH in without typing a password."
**Related:** public-key cryptography, shell (command interpreter, Bash), lateral movement via SSH
**Plain:** A safe, encrypted way to log in to and control another computer over the internet. SSH stands for Secure Shell.
**Simple:** A locked, private phone line to a distant office where you can give instructions nobody else can overhear.

### standard streams (stdin, stdout, stderr)
**Meaning:** The three default channels every process gets: standard input for reading, standard output for normal results, and standard error for diagnostics. Shells can redirect them to files or pipe them to other programs independently.
**Usage:** "Write progress messages to stderr so stdout stays clean JSON for the next tool in the pipe."
**Related:** pipe (shell pipeline), command-line interface (CLI), process (OS process)
**Plain:** Every running program gets one line for input, one for its normal output, and one for error messages, which can each be sent somewhere different.
**Simple:** A shop with an entrance, a delivery exit for finished goods, and a separate door for complaints.

### Unicode (code point)
**Meaning:** The universal character standard that assigns a unique number, called a code point, to characters from virtually all writing systems, plus symbols and emoji. Encodings like UTF-8 and UTF-16 store these code points as bytes.
**Usage:** "Count code points, not bytes; that name has accented letters and an emoji."
**Related:** UTF-8 and UTF-16 (Unicode encodings), character encoding, ASCII, grapheme cluster
**Plain:** A worldwide list that gives every letter, symbol and emoji from every language its own number, so all computers agree on text.
**Simple:** A global phone book where every character on Earth has its own unique number.

### Unix time (Unix timestamp, epoch time)
**Meaning:** A count of seconds, or milliseconds in some systems, since 00:00:00 UTC on 1 January 1970, ignoring leap seconds. It is timezone-independent and easy to compare, but signed 32-bit storage overflows in 2038.
**Usage:** "Store the Unix timestamp in UTC and only convert to local time when displaying it."
**Related:** time zone, ISO 8601, Year 2038 problem
**Plain:** A way to record a moment in time as one big number: the seconds passed since the start of 1970, the same everywhere in the world.
**Simple:** Like a stopwatch started on New Year's Day 1970 that everyone's computer still reads.

### UTF-8 and UTF-16 (Unicode encodings)
**Meaning:** Variable-length encodings of Unicode. UTF-8 uses one to four bytes per code point, is ASCII-compatible and is the default on the web and most systems; UTF-16 uses two or four bytes and is used internally by Windows, Java and JavaScript strings.
**Usage:** "Save the localization files as UTF-8 without a BOM or the parser trips on the first line."
**Related:** Unicode (code point), character encoding, ASCII
**Plain:** The most common way to store text from any language as computer bytes. Simple English letters take little space, other characters take a bit more.
**Simple:** Like postage: a light letter needs one stamp, a heavier parcel needs two or three.

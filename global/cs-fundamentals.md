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

### archive file (zip, tarball)
**Meaning:** A single file that bundles many files and directories with their metadata, often compressed. Zip compresses each entry and allows random access; a tarball is a tar archive usually compressed as a whole, such as .tar.gz.
**Usage:** "Attach the logs as a tarball so the folder structure and permissions survive."
**Related:** Archive bomb (zip bomb), archive extraction safety (Zip Slip), binary file vs text file
**Plain:** One file that packs many files and folders together, usually squeezed to take less space, so they are easy to send or store.
**Simple:** Like a suitcase: pack lots of clothes into one bag to carry, then unpack them at the other end.

### binary file vs text file
**Meaning:** A text file contains bytes meant to be read as characters in some encoding, organized in lines; a binary file holds arbitrary bytes, such as images or compiled code, that only make sense to a specific program. Tools like diff and Git treat them differently.
**Usage:** "Git marks the database dump as binary, so you won't get a useful diff of it."
**Related:** character encoding, line endings (CRLF vs LF), diff (unified diff)
**Plain:** A text file holds readable letters and lines you can open in any editor. A binary file holds data, like photos or programs, that only special software can make sense of.
**Simple:** A handwritten letter anyone can read versus a music CD, which only makes sense once a player decodes it.

### command-line flag (option, argument)
**Meaning:** A named parameter passed to a command-line program to change its behavior, such as -v or --output=file. Short flags use one dash and a letter; long flags use two dashes and a word; positional arguments are passed without a name.
**Usage:** "Run it with --dry-run first so it prints what it would delete without deleting anything."
**Related:** command-line interface (CLI), shell (command interpreter, Bash), environment variable (env var)
**Plain:** An extra word you type after a command to change what it does, often starting with one or two dashes.
**Simple:** Ordering coffee and adding "extra hot, no sugar": same drink, adjusted to how you want it.

### config file (configuration file)
**Meaning:** A file holding settings, such as ports, paths and feature switches, that a program reads at startup to change its behavior without changing code. Common formats are YAML, TOML, JSON, INI and .env files.
**Usage:** "Move the timeout into the config file so ops can tune it without a release."
**Related:** YAML (YAML Ain't Markup Language), TOML (Tom's Obvious Minimal Language), environment variable (env var), dotfiles
**Plain:** A file of settings a program reads when it starts, so people can change how it behaves without rewriting it.
**Simple:** Like a thermostat: you change the temperature on the dial, not by rewiring the heater.

### CSV (comma-separated values)
**Meaning:** A plain-text tabular format where each line is a row and fields are separated by commas, with quoting for fields that contain commas or line breaks. It is widely used for spreadsheet exports, but dialects vary in delimiter, quoting and encoding.
**Usage:** "The import broke because the CSV used semicolons and the parser expected commas."
**Related:** JSON (JavaScript Object Notation), binary file vs text file, character encoding
**Plain:** A simple file format for tables, where each line is a row and commas separate the columns. Spreadsheets can open and save it.
**Simple:** A shopping list written as "apples,3,red" on each line, one item per line, columns split by commas.

### file path (absolute vs relative path)
**Meaning:** The textual location of a file or directory in a filesystem. An absolute path starts from the root, such as /etc/hosts or C:\Windows; a relative path is resolved from the current working directory, which is why scripts break when run from another folder.
**Usage:** "Use a path relative to the script's own directory, not the shell's working directory."
**Related:** glob pattern (wildcard pattern), PATH environment variable, shell (command interpreter, Bash)
**Plain:** The address of a file on a computer. A full address starts from the top folder; a short one starts from wherever you currently are.
**Simple:** A full postal address versus "two doors down from here": the second only works if you know where you're standing.

### glob pattern (wildcard pattern)
**Meaning:** A simple pattern syntax for matching file paths, where * matches any run of characters, ? one character, [abc] a set, and ** in many tools any number of directories. Shells expand globs before running a command; ignore files and build tools use them too.
**Usage:** "The glob src/**/*.test.ts picks up every test file in every subfolder."
**Related:** wildcard, regular expression (regex), .gitignore (ignore file), shell (command interpreter, Bash)
**Plain:** A short pattern with stand-in symbols, like a star meaning "anything", used to pick many files by name at once.
**Simple:** Asking for "all files ending in .jpg" instead of naming every photo one by one.

### line endings (CRLF vs LF)
**Meaning:** The characters that mark the end of a line in a text file: Unix-like systems use LF (\n), Windows traditionally uses CRLF (\r\n). Mismatches cause noisy diffs and broken shell scripts, so teams normalize them with .gitattributes or editor settings.
**Usage:** "The script fails with 'bad interpreter' because it was saved with CRLF line endings on Windows."
**Related:** binary file vs text file, character encoding, diff (unified diff)
**Plain:** Invisible characters that mark where each line of text ends. Windows and other systems use different ones, which can confuse programs moving files between them.
**Simple:** Like two countries using different paper sizes: the letter is the same, but it doesn't fit neatly in the other's folders.

### Turing complete (Turing completeness)
**Meaning:** The property of a language or system that can compute anything a Turing machine can, given unlimited memory and time. General-purpose languages are Turing complete; some surprising things are too, such as spreadsheet formulas, CSS with HTML, and some games' mechanics.
**Usage:** "Once the config language got loops and conditionals it became Turing complete, and now configs can hang."
**Related:** algorithm, regular expression (regex), recursion (recursive function)
**Plain:** A label for any system that, in principle, can carry out any calculation a computer can, given enough time and memory.
**Simple:** A set of building blocks so flexible that, with enough pieces, you could build any machine you can imagine.

### Unix philosophy
**Meaning:** A design approach from early Unix: write small programs that do one thing well, make them work together, and use text streams as the universal interface. It explains why command-line tools are combined with pipes rather than built as monoliths.
**Usage:** "Following the Unix philosophy, the tool just prints JSON; filtering is left to jq."
**Related:** pipe (shell pipeline), standard streams (stdin, stdout, stderr), command-line interface (CLI), cohesion (high cohesion, low cohesion)
**Plain:** An approach to building software where each program does one job well and can easily be connected to others to do bigger tasks.
**Simple:** A kitchen with a good knife, a good pan and a good whisk, rather than one gadget that does everything badly.

### XML (Extensible Markup Language)
**Meaning:** A markup format that represents structured data as nested, tagged elements with attributes, optionally validated against a schema such as XSD. It remains common in enterprise integration, document formats, SOAP and configuration, though JSON has replaced it in most web APIs.
**Usage:** "The partner's API still returns XML, so we validate it against their XSD before parsing."
**Related:** JSON (JavaScript Object Notation), HTML (HyperText Markup Language), XML bomb / entity expansion (server)
**Plain:** A text format that labels pieces of data with tags in angle brackets, nested inside each other, so programs can exchange structured information.
**Simple:** Like putting labelled envelopes inside labelled folders inside a labelled box, so anyone can find each piece.

### YAML (YAML Ain't Markup Language)
**Meaning:** A human-friendly data serialization format that uses indentation for nesting, dashes for lists and key: value pairs for maps. It is a superset of JSON and widely used for configuration, such as CI pipelines and Kubernetes manifests, but indentation and implicit typing cause surprising bugs.
**Usage:** "The pipeline broke because one line in the YAML was indented with a tab."
**Related:** JSON (JavaScript Object Notation), TOML (Tom's Obvious Minimal Language), config file (configuration file), Kubernetes manifest (YAML manifest)
**Plain:** A tidy text format for settings and data, where indentation shows what belongs inside what. Many tools use it for configuration.
**Simple:** Like an outline in a notebook: sub-points are indented under their main point to show they belong together.

### byte order mark (BOM, Unicode signature)
**Meaning:** A special code point, U+FEFF, placed at the start of a text file to signal UTF-16 or UTF-32 byte order or that the file is UTF-8. It is optional in UTF-8 and often breaks scripts, CSV parsers and shebang lines that do not expect it.
**Usage:** "The first header column reads as garbage because the CSV starts with a UTF-8 BOM."
**Related:** endianness (byte order), UTF-8 and UTF-16 (Unicode encodings), character encoding
**Plain:** A few hidden bytes at the very start of a text file that announce how the text is encoded. Some programs expect it, others trip over it.
**Simple:** Like a small "this side up" sticker on a box: helpful to some movers, confusing clutter to others.

### De Morgan's laws
**Meaning:** Rules of Boolean logic stating that NOT (A AND B) equals (NOT A) OR (NOT B), and NOT (A OR B) equals (NOT A) AND (NOT B). Developers use them to simplify or invert conditions correctly.
**Usage:** "Apply De Morgan's laws: !(a && b) becomes !a || !b, which reads better in the guard clause."
**Related:** Boolean logic (AND, OR, NOT, XOR), boolean (bool), bit manipulation (bitwise operations, bitmask)
**Plain:** Two simple rules for flipping a "both" or "either" condition into its opposite correctly.
**Simple:** "Not both tea and coffee" means "no tea or no coffee"; "neither tea nor coffee" means "no tea and no coffee".

### dotfiles
**Meaning:** Configuration files and directories whose names start with a dot, such as .bashrc, .gitconfig or .vimrc, which Unix-like systems hide by default. Developers often keep their dotfiles in a Git repository to set up new machines quickly.
**Usage:** "Clone my dotfiles repo and run the install script to get the same shell setup."
**Related:** config file (configuration file), shell (command interpreter, Bash), .gitignore (ignore file)
**Plain:** Hidden settings files whose names begin with a dot, holding personal preferences for tools on a computer.
**Simple:** Like your saved seat and mirror settings in a car, which you can copy to a new car.

### kibibyte vs kilobyte (KiB, MiB, GiB)
**Meaning:** Two families of size units: SI prefixes like kilobyte (kB) mean powers of 1000, while binary prefixes like kibibyte (KiB) mean powers of 1024. Mixing them explains why a "500 GB" disk shows about 465 GiB.
**Usage:** "The limit is 64 MiB, not 64 MB; that's an extra 3 MB you'd otherwise lose."
**Related:** bit and byte, binary and hexadecimal (number bases)
**Plain:** Two ways of counting computer storage: one counts in thousands, the other in groups of 1,024. That is why storage sizes often look smaller than advertised.
**Simple:** Like a "dozen" that sometimes means twelve and sometimes thirteen: both are used, so totals don't match.

### man page (manual page)
**Meaning:** The built-in reference documentation for commands, system calls and library functions on Unix-like systems, opened with the man command. It is organized into numbered sections, such as 1 for commands and 2 for system calls.
**Usage:** "Check the man page; the flag you want is documented under OPTIONS."
**Related:** command-line interface (CLI), command-line flag (option, argument), shell (command interpreter, Bash)
**Plain:** The instruction manual built into Unix-like systems, which you can read for any command by typing "man" followed by its name.
**Simple:** Like the user guide in a glovebox: it's right there in the car whenever you need it.

### mojibake (encoding mismatch)
**Meaning:** Garbled text produced when bytes in one character encoding are decoded with another, such as UTF-8 read as Latin-1 turning é into Ã©. It signals that somewhere a system assumed the wrong encoding.
**Usage:** "Names show up as mojibake in the export, so something is decoding the UTF-8 as Windows-1252."
**Related:** character encoding, UTF-8 and UTF-16 (Unicode encodings), byte order mark (BOM, Unicode signature)
**Plain:** Scrambled, strange-looking characters that appear when a program reads text using the wrong decoding rules.
**Simple:** Like reading a message with the wrong codebook: the letters are there, but the words come out as nonsense.

### Moore's law
**Meaning:** The observation that the number of transistors on a chip doubles roughly every two years, which drove decades of cheaper and faster computing. Its slowdown pushed the industry toward multicore CPUs, specialized accelerators and parallel software.
**Usage:** "We can't wait for Moore's law to make this fast anymore; we need to parallelize it."
**Related:** concurrency vs. parallelism, SoC (system on chip), FPGA (field-programmable gate array)
**Plain:** An old prediction, which held for decades, that computer chips would pack twice as many tiny parts about every two years, making computers steadily faster and cheaper.
**Simple:** Like a city that could fit twice as many homes on the same land every two years.

### TOML (Tom's Obvious Minimal Language)
**Meaning:** A minimal configuration format with INI-like sections, key = value pairs and explicit types such as strings, integers, dates and arrays. It is used by Rust's Cargo.toml and Python's pyproject.toml because it is unambiguous and easy to read.
**Usage:** "Add the dependency to the [dependencies] table in Cargo.toml."
**Related:** YAML (YAML Ain't Markup Language), config file (configuration file), JSON (JavaScript Object Notation)
**Plain:** A simple, readable text format for settings, with headings in square brackets and lines like "name = value".
**Simple:** Like a well-labelled form with sections and boxes, where each box holds one clear answer.

### cloud computing (the cloud)
**Meaning:** Renting computing power, storage and services from a provider over the internet and paying for use instead of owning the machines. The provider runs the hardware, while configuration, access and costs remain your responsibility.
**Usage:** "Moving to the cloud won't make it cheaper if the servers idle all night."
**Related:** SaaS, elasticity, region, multi-cloud and hybrid cloud
**Plain:** Using computers that belong to someone else over the internet.
**Simple:** Taking a taxi instead of buying a car: no garage, but every ride costs.

### TUI (text-based user interface)
**Meaning:** An interactive interface drawn with characters inside a terminal, with menus, panels and keyboard control. It works over SSH and starts fast, sitting between plain commands and a graphical app.
**Usage:** "The deploy tool has a TUI, so you can pick the server with the arrow keys."
**Related:** command-line interface, GUI, shell, SSH
**Plain:** A program with menus and boxes made of text, used in a command window.
**Simple:** An old departure board: only letters, yet you can read everything at a glance.

### source code
**Meaning:** The human-readable text of a program, written in a programming language, from which the runnable form is compiled or interpreted. It is what gets versioned, reviewed and licensed.
**Usage:** "The vendor ships only the binary, we have no source code to fix it."
**Related:** compiler, binary file vs text file, version control, software license
**Plain:** The text programmers write that tells a computer what to do.
**Simple:** The sheet music, not the sound of the orchestra.

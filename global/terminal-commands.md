# Terminal and commands

The command line and its most used commands.

### terminal (console, terminal emulator)
**Meaning:** A window or device where you type commands as text and read text output. The terminal displays and forwards input, while a shell running inside it interprets the commands.
**Usage:** "Open a terminal in the project folder and run the tests."
**Related:** shell, command line, command prompt, SSH
**Plain:** A window where you control the computer by typing instead of clicking.
**Simple:** Like texting your computer: you send a short message, it does the thing and writes back.

### command prompt ($ and #)
**Meaning:** The text a shell shows when it is ready for input. By convention $ marks a normal user and # the root user, though prompts can be customized. On Windows, Command Prompt is also the name of the cmd program.
**Usage:** "Don't copy the $ from the docs, it's just the prompt."
**Related:** shell, terminal, root user, sudo
**Plain:** The little symbol that means the computer is waiting for you to type. A # usually warns that you have full admin power.
**Simple:** A blinking "your turn" sign. When it shows #, it's your turn with the master key in hand.

### PowerShell
**Meaning:** Microsoft's command-line shell and scripting language, which passes structured objects rather than plain text between commands. It ships with Windows, and newer versions also run on Linux and macOS.
**Usage:** "On the Windows build agent, that step has to be written in PowerShell."
**Related:** shell, cmdlet, terminal, Bash script
**Plain:** A powerful way to control Windows by typing commands and saving them as scripts.
**Simple:** Instead of clicking through settings for twenty accounts, one typed line changes them all.

### WSL (Windows Subsystem for Linux)
**Meaning:** A Windows feature that runs a Linux environment and its command-line tools alongside Windows, without a separate computer or dual boot. WSL 2 uses a real Linux kernel in a lightweight virtual machine.
**Usage:** "Run the build inside WSL so it matches the Linux server."
**Related:** Linux, virtual machine, shell, dual boot
**Plain:** It lets you use Linux tools on a Windows computer.
**Simple:** A guest room in your house set up the Linux way, which you can walk into without moving.

### Bash script (shell script)
**Meaning:** A text file of shell commands, with variables, conditions and loops, executed by a shell such as Bash. It is often used for setup, builds and deployments.
**Usage:** "Put those five commands in a shell script so nobody forgets the order."
**Related:** shebang, exit status, shell, automation
**Plain:** A saved list of typed commands that the computer runs one after another.
**Simple:** A shop's closing checklist that does itself: lights off, till locked, alarm on, in that order.

### cd and pwd (change directory)
**Meaning:** cd changes the shell's current directory and pwd prints it. In Unix shells, cd .. goes up one level and cd on its own goes to the home directory.
**Usage:** "Run pwd first, I think you're still in the wrong folder."
**Related:** current directory, home directory, ls, absolute path
**Plain:** One command moves you into another folder, the other tells you which folder you're in.
**Simple:** Walking between rooms, and checking the sign on the door to see where you are.

### ls (list files, dir)
**Meaning:** ls lists the contents of a directory on Linux and macOS, with -l for details and -a to include hidden files. The Windows Command Prompt uses dir.
**Usage:** "Do an ls -la, the config file is hidden because it starts with a dot."
**Related:** cd and pwd, hidden file, file permissions, find command
**Plain:** A command that shows which files and folders are in a place.
**Simple:** Opening a drawer to see what's inside.

### cp, mv and rm
**Meaning:** Unix commands to copy, to move or rename, and to delete files. rm removes without using a trash bin, and cp and mv can overwrite existing files without asking, depending on options and settings.
**Usage:** "Use mv to rename it, then cp a backup next to it."
**Related:** rm -rf, ls, file permissions, wildcard
**Plain:** Three typed commands to duplicate, move or erase files. Erasing this way usually can't be undone.
**Simple:** Photocopying a page, putting it in another folder, or feeding it into a shredder.

### rm -rf
**Meaning:** Deletes files and whole directory trees recursively and without confirmation, with no trash to restore from. A wrong path or an empty variable can wipe far more than intended.
**Usage:** "Read the path twice before you press Enter on that rm -rf."
**Related:** cp, mv and rm, sudo, dry run, backup
**Plain:** A command that permanently erases a folder and everything inside, without asking if you're sure.
**Simple:** A shredder that takes the whole filing cabinet at once and never says "wait".

### mkdir and touch
**Meaning:** mkdir creates a directory, with -p also creating missing parent folders. touch creates an empty file if none exists, or updates the timestamp of an existing one.
**Usage:** "Use mkdir -p for the logs folder and touch an empty file so the script doesn't fail."
**Related:** cd and pwd, ls, file system, permissions
**Plain:** One command makes a new folder, the other makes a new blank file.
**Simple:** Putting up an empty binder, and slipping a blank sheet into it.

### cat and less
**Meaning:** cat prints a file's whole content to the terminal or joins several files. less shows it one screen at a time with scrolling and search, and you press q to quit.
**Usage:** "Don't cat that huge log, open it with less."
**Related:** tail, grep, redirection, terminal
**Plain:** Two ways to read a file in the terminal: dump it all at once, or page through it.
**Simple:** Unrolling an entire scroll across the floor versus reading a book one page at a time.

### grep
**Meaning:** A command that prints the lines of files or input that match a pattern, as plain text or a regular expression. With -r it searches folders and with -i it ignores case.
**Usage:** "grep the logs for that request ID and see where it stops."
**Related:** regular expression, pipe, find command, sed and awk
**Plain:** A command that searches inside text and shows only the lines containing what you're looking for.
**Simple:** Using a highlighter on a long receipt to pick out every line that says "coffee".

### find command
**Meaning:** A Unix command that searches a directory tree for files by name, type, size, age or other properties, and can run an action on each match.
**Usage:** "Use find to list log files older than a week before you delete anything."
**Related:** grep, ls, wildcard, cron job
**Plain:** A command that hunts through folders for files that fit your description.
**Simple:** Asking someone to search the whole attic for boxes labeled "photos" that haven't been opened in a year.

### chmod and chown
**Meaning:** chmod changes who may read, write or execute a file on Unix-like systems, and chown changes which user and group own it.
**Usage:** "The script isn't executable, fix it with chmod +x."
**Related:** file permissions, root user, sudo, shebang
**Plain:** Commands that set who is allowed to do what with a file, and who it belongs to.
**Simple:** Deciding who gets a key to a locker, and whose name is on its door.

### sudo (run as administrator)
**Meaning:** A command that runs one command with another user's rights, by default root, after checking you're allowed to. On Windows, "Run as administrator" serves a similar purpose.
**Usage:** "If it needs sudo to install a project dependency, something is set up wrong."
**Related:** root user, permissions, least privilege, chmod and chown
**Plain:** A way to do one thing with full control of the computer, usually after entering your password.
**Simple:** Borrowing the manager's key for a single task and handing it straight back.

### root user (superuser)
**Meaning:** The Unix account with user ID 0, which bypasses normal permission checks and can change anything on the system. Daily work and services should run as less privileged users.
**Usage:** "The container runs as root, let's switch it to a normal user."
**Related:** sudo, least privilege, permissions, service account
**Plain:** The all-powerful account on a computer. It can do anything, including breaking everything.
**Simple:** The building caretaker with a master key to every door, including the fuse box.

### curl (wget)
**Meaning:** curl transfers data to or from a URL from the command line and is widely used to test APIs. wget is a similar tool aimed mainly at downloading files.
**Usage:** "curl the health endpoint and check what status code comes back."
**Related:** HTTP, API, status code, header
**Plain:** A command that fetches a web address without a browser and shows or saves what comes back.
**Simple:** Phoning a shop to ask for one piece of information instead of walking around inside.

### ps, top and kill
**Meaning:** Unix commands for processes: ps lists them, top shows a live view with CPU and memory use, and kill sends a signal, by default asking a process to terminate.
**Usage:** "Find it with ps and kill it by its PID, try without -9 first."
**Related:** process, PID, signal, Ctrl+C
**Plain:** Commands to see which programs are running, how hungry they are and to stop one.
**Simple:** Looking at who's using the shared washing machines and politely asking one person to finish up.

### Ctrl+C (interrupt, SIGINT)
**Meaning:** A key combination that sends an interrupt signal to the program running in the foreground of a terminal, usually stopping it. A program can catch the signal to clean up first or ignore it.
**Usage:** "Hit Ctrl+C to stop the dev server, then restart it."
**Related:** signal, ps, top and kill, foreground job, graceful shutdown
**Plain:** Pressing these keys in a terminal tells the running command to stop.
**Simple:** Raising your hand to say "stop". The speaker may wrap up before falling silent.

### Ctrl+D (end of input, EOF)
**Meaning:** In Unix terminals, signals that there is no more input, known as end of file. On an empty prompt it makes many shells and REPLs exit. It is not a signal that kills the program.
**Usage:** "Type your lines, then press Ctrl+D so the command knows you're done."
**Related:** standard input, REPL, Ctrl+C, pipe
**Plain:** A way of telling a program "that's all I have to type".
**Simple:** Saying "over" on a walkie-talkie: you're finished, and the other side can now act on it.

### environment variable (env var)
**Meaning:** A named value that a process receives from its environment and that child processes inherit. Programs use them for settings such as database addresses, modes and keys, without changing code.
**Usage:** "It fails locally because the env var for the database isn't set."
**Related:** configuration, PATH variable, secret, shell
**Plain:** A named setting handed to a program from outside when it starts.
**Simple:** A note on the fridge for the babysitter: same babysitter, different instructions in each home.

### PATH variable
**Meaning:** An environment variable listing the directories the system searches, in order, when you type a command name. If a program's folder is missing, you get a "command not found" style error.
**Usage:** "The tool installed fine, its folder just isn't on your PATH."
**Related:** environment variable, shell, executable, installation
**Plain:** The list of places the computer looks for a program when you type its name.
**Simple:** Looking for scissors, you check the usual drawers in order. Scissors kept elsewhere are "not found".

### redirection (>, >>, 2>&1)
**Meaning:** Shell syntax that sends a command's input or output to files or other streams. > overwrites a file, >> appends to it, and 2>&1 sends error output to the same place as normal output.
**Usage:** "Use >> or you'll overwrite the whole log."
**Related:** pipe, standard output, standard error, /dev/null
**Plain:** Instead of showing results on screen, you send them into a file.
**Simple:** Pointing a printer's output into a folder, either replacing what's there or adding on top.

### /dev/null
**Meaning:** A special file on Unix-like systems that discards everything written to it and returns end of file when read. It is used to silence output you don't want.
**Usage:** "Redirect the noisy warnings to /dev/null, but keep the errors."
**Related:** redirection, standard output, standard error, shell
**Plain:** A digital bin: whatever you send there disappears.
**Simple:** A paper chute that leads nowhere. Drop in as much junk mail as you like and it never piles up.

### shebang (#!)
**Meaning:** The characters #! at the start of a script's first line, followed by the path of the program that should run it. This lets you execute the file directly on Unix-like systems.
**Usage:** "Add a shebang so the script doesn't get run with the wrong shell."
**Related:** Bash script, interpreter, chmod and chown, PATH variable
**Plain:** The first line of a script that says which program should read it.
**Simple:** A note on top of a letter saying "please have the French speaker read this".

### alias (shell alias)
**Meaning:** A custom short name that the shell replaces with a longer command, such as gs for git status. To keep it, you put it in a shell configuration file.
**Usage:** "I made an alias for that long docker command."
**Related:** shell, shell configuration file, command history, shell function
**Plain:** A nickname you give to a long command so you can type less.
**Simple:** Saving a contact as "Mom" so you never type the full number again.

### tab completion
**Meaning:** A shell or editor feature that finishes commands, file names or options when you press Tab, or lists the possibilities if there are several.
**Usage:** "Use tab completion and you won't mistype that folder name."
**Related:** shell, autocomplete, command history, terminal
**Plain:** Type the first few letters, press the Tab key and the computer fills in the rest.
**Simple:** Your phone guessing the word after three letters, but only from things that really exist.

### command history
**Meaning:** The shell's saved list of previously entered commands. The arrow keys step through it, and Ctrl+R searches it in Bash. Secrets typed as arguments can end up in it.
**Usage:** "Press Ctrl+R and search your command history for that long ssh line."
**Related:** shell, alias, tab completion, terminal
**Plain:** The computer remembers the commands you typed so you can use them again.
**Simple:** The list of recent calls on a phone: scroll back and dial again instead of looking up the number.

### current directory (cwd, current working directory)
**Meaning:** The directory a process is working in, against which relative paths are resolved. The same command can read or change different files depending on where it is run.
**Usage:** "The script can't find the file because it assumes a different cwd."
**Related:** relative path, absolute path, cd and pwd, file system
**Plain:** The folder you are "standing in" when you run a command.
**Simple:** "The second drawer" means something different in the kitchen than in the bedroom.

### home directory (~)
**Meaning:** A user's personal folder for documents and settings, written ~ in Unix shells. Many tools keep their configuration files there.
**Usage:** "Your SSH keys live in the .ssh folder in your home directory."
**Related:** dotfiles, current directory, user account, cd and pwd
**Plain:** Your own folder on the computer, where your files and personal settings live.
**Simple:** Your own bedroom in a shared flat: your stuff is there, and others have their own.

### foreground and background jobs (&, nohup)
**Meaning:** A foreground job occupies the terminal until it finishes. Adding & runs a command in the background so you can keep typing. nohup makes it ignore the hangup signal, so it can survive closing the session.
**Usage:** "Start it with nohup and & so it keeps running after you log out."
**Related:** process, signal, tmux and screen, Ctrl+C
**Plain:** Some commands make you wait. Others can run behind the scenes while you carry on, even after you leave.
**Simple:** Standing by the toaster until it pops, versus starting the dishwasher and walking away.

### tmux and screen (terminal multiplexer)
**Meaning:** Tools that run terminal sessions independently of your window, split one screen into panes and let you detach and reattach later. A dropped SSH connection then doesn't stop your work.
**Usage:** "Run the migration inside tmux in case your connection drops."
**Related:** SSH, terminal, background job, session
**Plain:** Programs that keep your typed-command workspace running even when you close the window, so you can return to it.
**Simple:** Leaving your desk with everything still laid out, and coming back to it from another chair.

### Vim (how to exit Vim, vi)
**Meaning:** A keyboard-driven text editor, descended from vi, with separate modes for typing and for commands. To leave, press Esc, then type :wq to save and quit or :q! to quit without saving.
**Usage:** "Git dropped me into Vim, press Esc and type :wq."
**Related:** text editor, Nano, terminal, commit message
**Plain:** A text editor in the terminal where keys act as commands until you switch to typing mode. That's why newcomers get stuck.
**Simple:** A remote whose buttons do something else in menu mode: press them without knowing the mode and nothing makes sense.

### Nano (terminal editor)
**Meaning:** A small, beginner-friendly text editor for the terminal that shows its main shortcuts at the bottom of the screen. Ctrl+O saves and Ctrl+X exits.
**Usage:** "Just open the config in Nano, change the port and press Ctrl+X."
**Related:** Vim, text editor, terminal, configuration file
**Plain:** An easy text editor inside the terminal, with the key instructions listed right on screen.
**Simple:** A basic notepad with its instructions printed at the bottom of every page.

### sed and awk
**Meaning:** Two classic Unix text tools. sed applies editing rules such as search and replace to a stream of lines. awk is a small language that splits lines into fields to filter, compute and report.
**Usage:** "A quick awk sums the third column, no need for a script."
**Related:** grep, pipe, regular expression, one-liner
**Plain:** Commands that change or analyze text line by line, handy for large files.
**Simple:** One worker crosses out a word on every line of a list, another adds up the numbers in one column.

### jq
**Meaning:** A command-line tool for reading, filtering and reshaping JSON. It pretty-prints responses and extracts fields with a short query syntax.
**Usage:** "Pipe the response into jq and pull out just the IDs."
**Related:** JSON, curl, pipe, API
**Plain:** A small tool that picks the bits you want out of structured data, in a common format called JSON, and makes it readable.
**Simple:** A helper who goes through a thick stack of forms and reads you only the email field from each.

### diff and patch commands
**Meaning:** diff shows the lines that differ between two files or folders. patch applies such a difference file to the original to produce the changed version.
**Usage:** "Send me the diff, I'll apply it with patch."
**Related:** git diff, unified diff, merge conflict, version control
**Plain:** One command shows what changed between two versions. The other applies those changes to a copy.
**Simple:** A list of corrections for a printed booklet, which someone else then pencils into their own copy.

### tar and gzip
**Meaning:** tar bundles many files and folders into one archive, keeping their structure. gzip compresses a single file. Together they produce the common .tar.gz format.
**Usage:** "Pack the logs into a tar.gz before you send them over."
**Related:** archive, compression, zip, scp and rsync
**Plain:** One tool puts lots of files into a single package, the other squeezes it smaller.
**Simple:** First pack the clothes into one bag, then suck the air out to shrink it.

### scp and rsync (remote copy)
**Meaning:** scp copies files between machines over SSH. rsync also synchronizes folders, transferring only what changed, and is often run over SSH too.
**Usage:** "Use rsync, it only sends the files that are different."
**Related:** SSH, deployment, backup, tar and gzip
**Plain:** Commands to copy files from one computer to another over a secure connection.
**Simple:** Mailing a whole photo album again versus sending only the new pictures.

### apt, brew and winget (system package managers)
**Meaning:** Command-line tools that install and update programs from repositories: apt on Debian and Ubuntu, Homebrew (brew) mainly on macOS and winget on Windows.
**Usage:** "Install it with brew or apt so updates are easy later."
**Related:** package manager, software repository, sudo, installer
**Plain:** An app store you use by typing: name a program and it gets installed.
**Simple:** Ordering groceries by item name from your usual supplier instead of visiting each shop.

### make (Makefile)
**Meaning:** A tool that runs commands defined in a Makefile as named targets with dependencies, rebuilding only what is out of date based on file timestamps. Many projects also use it as a task shortcut.
**Usage:** "Just run make test, the Makefile knows the right flags."
**Related:** build tool, build target, dependency, Bash script
**Plain:** A tool that follows a recipe file to build a project, skipping steps that are already done.
**Simple:** A cook who sees the sauce is already made and only redoes the pasta.

### dry run (--dry-run)
**Meaning:** Running an operation in a mode that reports what it would do without making changes. Many tools offer a flag for it, but the exact name and behavior depend on the tool.
**Usage:** "Do a dry run first and check which files it wants to delete."
**Related:** rm -rf, deployment, logging, confirmation prompt
**Plain:** A rehearsal: the program shows what it would do but doesn't actually do it.
**Simple:** Reading out the seating plan before anyone moves a single chair.

### --help and --version (help flag)
**Meaning:** Conventional command-line options: --help prints usage and available options, and --version prints the installed version. Most tools support them, some with -h or other short forms.
**Usage:** "Run it with --version first, the docs might be for a newer release."
**Related:** command-line flag, man page, CLI, documentation
**Plain:** Two things you can add to a command: one asks how to use it, the other asks which edition you have.
**Simple:** Checking the instruction leaflet and the model number on the back of an appliance.

### exit status check ($?, &&, ||)
**Meaning:** Every command returns a number when it ends, where 0 means success. In shells, $? holds the last one, && runs the next command only on success and || only on failure.
**Usage:** "Chain it with && so we don't deploy when the tests fail."
**Related:** exit code, Bash script, pipeline, error handling
**Plain:** Each command reports whether it worked, and you can decide what happens next based on that.
**Simple:** "If the dough rose, bake it, otherwise start again."

### one-liner
**Meaning:** A short program or command pipeline written on a single line to do one job, typed directly into a shell or interpreter. Clever ones can be hard to read later.
**Usage:** "I've got a one-liner that counts the errors per hour."
**Related:** pipe, script, shell, sed and awk
**Plain:** A tiny program that fits on one line and gets a small job done quickly.
**Simple:** A single sentence that gets a whole errand done: "Grab milk on the way and leave the receipt."

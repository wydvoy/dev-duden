# Linux administration

Users, services, disks and daily work on Linux servers.

### root user (superuser)
**Meaning:** The account with user ID 0, which bypasses normal permission checks and can change anything on the system. Admins usually avoid logging in as root and raise privileges only for single tasks.
**Usage:** "Don't run the app as root, a single bug would hand over the whole server."
**Related:** sudo, su, user and group (UID, GID), least privilege
**Plain:** The all-powerful account on a Linux computer. It can read, change or delete anything, so it is used sparingly.
**Simple:** The building manager's master key: handy for repairs, dangerous if left lying around.

### sudo
**Meaning:** A command that runs one command as another user, root by default, if the sudoers rules allow it. It asks for the caller's own password and logs what was run, so admins don't need to share the root password.
**Usage:** "You need sudo to restart that service."
**Related:** sudoers file (visudo), root user (superuser), su, Permission denied
**Plain:** A word you put in front of a command to run it with administrator rights, just that once.
**Simple:** A supervisor's override at the checkout: used for one action, noted in the log, then back to normal.

### sudoers file (visudo)
**Meaning:** The configuration in /etc/sudoers and /etc/sudoers.d that states which users or groups may run which commands as whom, and whether a password is needed. visudo edits it safely by locking the file and checking the syntax before saving.
**Usage:** "Add a rule in sudoers.d with visudo so the deploy user may only restart the app."
**Related:** sudo, least privilege, root user (superuser), system user (service account)
**Plain:** The rulebook saying who may act as administrator and for which tasks. A special editor stops you from saving it broken.
**Simple:** A list at reception: who may enter the server room, and whether they must show ID each time.

### su
**Meaning:** A command that starts a shell as another user, root by default, after asking for that user's password. With a dash, as in su -, it also loads that user's login environment.
**Usage:** "Use su - postgres so you get that account's environment."
**Related:** sudo, root user (superuser), shell (Bash, Zsh), system user (service account)
**Plain:** A command that switches you to another account inside the same window until you leave it again.
**Simple:** Logging into a colleague's desk as them, with their password, and staying in their seat until you log out.

### useradd and usermod
**Meaning:** Low-level commands that create and change user accounts, including home directory, login shell and groups. With usermod, adding a group needs -aG, because -G alone replaces all supplementary groups.
**Usage:** "Run usermod -aG docker for that account, and don't forget the -a."
**Related:** user and group (UID, GID), /etc/passwd and /etc/shadow, adduser, passwd
**Plain:** The commands for adding a person's account to a server and changing it later.
**Simple:** Filling in a new staff card, and later updating which teams it belongs to.

### user and group (UID, GID)
**Meaning:** Linux identifies users and groups by numbers, the UID and GID, and stores these numbers on files and processes. Names are only a lookup, so the same number on two machines or in a container refers to the same owner there, unless user namespaces remap it.
**Usage:** "The files show up as UID 1001 because that account doesn't exist inside the container."
**Related:** chown, file permissions, /etc/passwd and /etc/shadow, root user (superuser)
**Plain:** The computer tracks who owns what by number. A group is a number shared by several people so they get the same rights.
**Simple:** A locker is tagged with a number, not a name. Whoever is issued that number is treated as its owner.

### system user (service account)
**Meaning:** An account created for a daemon or service instead of a person, usually without a password or login shell. It owns only the files the service needs, which limits the damage if that service is compromised.
**Usage:** "Create a system user for the exporter and set it in the unit file."
**Related:** systemd unit, least privilege, useradd and usermod, root user (superuser)
**Plain:** An account for a program, not a human. Nobody can log in with it, and it may touch only its own things.
**Simple:** A delivery robot with a pass that opens the loading dock and nothing else.

### /etc/passwd and /etc/shadow
**Meaning:** /etc/passwd lists local accounts with UID, home directory and shell, and is readable by everyone. The password hashes are kept in /etc/shadow, which only privileged processes can read, together with password expiry data.
**Usage:** "Check /etc/passwd for the account's shell, it's probably set to nologin."
**Related:** user and group (UID, GID), useradd and usermod, password hashing, PAM
**Plain:** Two lists of accounts: a public one with names and settings, and a locked one holding scrambled versions of the passwords.
**Simple:** The staff directory in the lobby shows names and rooms. The sensitive records sit in a locked cabinet.

### home directory
**Meaning:** A user's personal directory, usually under /home or /root for root, holding their files, shell startup files and SSH keys. The shell refers to it as ~ or $HOME.
**Usage:** "The key has to go into .ssh in the service user's home directory, not yours."
**Related:** .bashrc and .profile, SSH config file (~/.ssh/config), Filesystem Hierarchy Standard (/etc, /var, /usr), useradd and usermod
**Plain:** Your own folder on a computer, where your files and personal settings live. Other ordinary users usually can't change it.
**Simple:** Your own desk drawer in a shared office.

### chown
**Meaning:** A command that changes the owning user and group of files and directories, with -R for a whole tree. Only root can give a file to another user.
**Usage:** "Chown the data folder to the service user, it can't write there."
**Related:** chmod, user and group (UID, GID), Permission denied, sudo
**Plain:** The command that says who a file belongs to, which affects what people may do with it.
**Simple:** Changing the name on a car's registration papers to the new owner.

### POSIX ACL (setfacl)
**Meaning:** Access control lists that grant permissions to additional named users or groups beyond a file's single owner and group. setfacl sets them, getfacl shows them, and default entries on a directory are inherited by new files.
**Usage:** "Use setfacl to give the backup user read access instead of opening the folder to everyone."
**Related:** chmod, chown, umask, least privilege
**Plain:** A way to give extra, specific people access to a file without changing who owns it. ACL means access control list.
**Simple:** A guest list added to the door: the owner stays the same, and a few named people may also come in.

### sticky bit
**Meaning:** A permission flag on a directory that lets only a file's owner, the directory's owner or root delete or rename that file, even if others may write to the directory. /tmp uses it, shown as a t in the permissions.
**Usage:** "Set the sticky bit on the shared upload folder so users can't delete each other's files."
**Related:** chmod, /tmp directory, setgid bit, file permissions
**Plain:** A rule for shared folders: everyone may put things in, but only the owner may throw their own things away.
**Simple:** A shared office fridge where anyone can add food, but only you may remove your own lunch.

### Permission denied
**Meaning:** The EACCES error, meaning the current user lacks the rights for a file or operation. Common causes are wrong ownership or mode, no execute bit on a script or parent directory, or a security module such as SELinux.
**Usage:** "Permission denied on the script, it's missing the execute bit."
**Related:** chmod, chown, Operation not permitted, SELinux
**Plain:** The computer refuses because your account isn't allowed to read, change or run that item.
**Simple:** Your badge doesn't open this door. It also may be a door further up the hallway that blocks the way.

### Operation not permitted
**Meaning:** The EPERM error, meaning the action itself is forbidden rather than access to a file by its mode. Typical causes are needing root or a capability, signaling another user's process, an immutable file attribute, or a seccomp or container restriction.
**Usage:** "Even root gets Operation not permitted, check whether the file has the immutable flag."
**Related:** Permission denied, Linux capabilities, chattr, seccomp
**Plain:** The system says this kind of action isn't allowed here, even if you can see the file.
**Simple:** You may enter the museum and look at the painting, but no ticket allows you to take it off the wall.

### SSH (Secure Shell)
**Meaning:** The encrypted protocol and tools, usually OpenSSH, used to log in to servers, run commands, copy files and forward ports. The server listens on port 22 by default and proves its identity with a host key.
**Usage:** "SSH into the box and check why the service is down."
**Related:** SSH key pair (ssh-keygen, authorized_keys), scp and sftp, SSH tunnel (ssh -L, -R), known_hosts (host key verification failed)
**Plain:** A secure way to control another computer over a network by typing commands, with everything scrambled in transit.
**Simple:** A private, tap-proof phone line to a computer far away, on which you tell it what to do.

### SSH key pair (ssh-keygen, authorized_keys)
**Meaning:** A private key that stays on your machine, ideally protected by a passphrase, and a public key listed in the server account's authorized_keys file. ssh-keygen creates the pair, and login works by proving possession of the private key without sending it.
**Usage:** "Send me your public key and I'll add it to authorized_keys, never the private one."
**Related:** ssh-agent, SSH certificate authority, publickey login failure (SSH permission denied), passphrase
**Plain:** Two matching files used instead of a password: one you keep secret, one you give to the server.
**Simple:** You hand out copies of your padlock but keep the only key. Anyone can install the lock, only you can open it.

### ssh-agent
**Meaning:** A background program that holds decrypted private keys in memory and signs login requests for SSH, so the passphrase is typed once per session. Keys are added with ssh-add, and agent forwarding should only be used to trusted hosts.
**Usage:** "Add the key to ssh-agent so you stop typing the passphrase for every git pull."
**Related:** SSH key pair (ssh-keygen, authorized_keys), ssh-add, ProxyJump (ssh -J), SSH (Secure Shell)
**Plain:** A helper that remembers your unlocked key while you work, so you only type its password once.
**Simple:** A valet who unlocks your key box in the morning and opens doors for you until you go home.

### SSH config file (~/.ssh/config)
**Meaning:** A per-user client configuration with blocks for hosts, setting alias, hostname, user, port, identity file, jump host and other options. It turns long ssh commands into a short name, and tools such as scp and git use it too.
**Usage:** "Add a Host entry in your SSH config and you can just type ssh staging."
**Related:** SSH (Secure Shell), ProxyJump (ssh -J), SSH key pair (ssh-keygen, authorized_keys), SSH tunnel (ssh -L, -R)
**Plain:** A settings file where you save shortcuts for the servers you connect to.
**Simple:** Speed dial: you press "mom" instead of typing the whole number every time.

### SSH certificate authority
**Meaning:** A key that signs user or host public keys into certificates with an identity and an expiry time. Servers trust the authority instead of listing every user key, and clients can trust signed hosts without first-connect prompts.
**Usage:** "With an SSH certificate authority, access expires by itself and we stop editing authorized_keys."
**Related:** SSH key pair (ssh-keygen, authorized_keys), known_hosts (host key verification failed), short-lived credentials, LDAP directory (SSSD)
**Plain:** One trusted signer hands out temporary login passes, so servers don't need a list of every person's key.
**Simple:** A festival office issues dated wristbands. Each gate checks the band, not a list of names.

### known_hosts (host key verification failed)
**Meaning:** The file where the SSH client stores each server's host key. If a server later presents a different one, the connection is refused, because it was either rebuilt or someone is intercepting. Confirm the new fingerprint before removing the old entry with ssh-keygen -R.
**Usage:** "Host key verification failed because we reinstalled that server, verify the fingerprint and remove the old line."
**Related:** SSH (Secure Shell), fingerprint, man-in-the-middle attack, SSH certificate authority
**Plain:** Your computer remembers each server's identity and warns you if it suddenly looks different.
**Simple:** You know your courier's face. If a stranger shows up in the same uniform, you ask before handing over the parcel.

### publickey login failure (SSH permission denied)
**Meaning:** The message "Permission denied (publickey)" means the server accepted none of the offered keys and allows no other method. Check the username, which key ssh -v offers, the authorized_keys content, file permissions and the server's auth log.
**Usage:** "Run ssh -v, the publickey failure is probably because it offers the wrong key."
**Related:** SSH key pair (ssh-keygen, authorized_keys), SSH config file (~/.ssh/config), ssh-agent, /var/log and syslog (rsyslog)
**Plain:** The server didn't recognize any of the digital keys your computer showed it, so it won't let you in.
**Simple:** You try the keys on your ring one by one and none fits: wrong door, wrong key, or the lock was never set up for you.

### SSH tunnel (ssh -L, -R)
**Meaning:** Forwarding a port through an SSH connection. -L opens a local port that leads to a destination reachable from the server, and -R opens a port on the server that leads back to your side. The traffic between the two ends is encrypted.
**Usage:** "Open an SSH tunnel with -L and point your database client at localhost."
**Related:** port forwarding, ProxyJump (ssh -J), VPN, SSH (Secure Shell)
**Plain:** Sending another connection through your secure login, so you can reach something that isn't open to the internet.
**Simple:** A private passage from your office into a locked building: things go through it unseen and come out inside.

### ProxyJump (ssh -J)
**Meaning:** An OpenSSH client option that reaches a server through one or more intermediate hosts in a single command, as ssh -J or a ProxyJump line in the config file. The session stays encrypted end to end, and your private key never has to be copied to the host in between.
**Usage:** "The database servers have no public address, set ProxyJump to the bastion and connect directly."
**Related:** bastion host, SSH config file (~/.ssh/config), SSH tunnel (ssh -L, -R), private subnet
**Plain:** A setting that takes your secure login through a middle computer to one you can't reach directly, without extra steps.
**Simple:** A receptionist puts your call through to an inside line. You talk to the person directly, and the receptionist can't listen in.

### scp and sftp
**Meaning:** Commands that copy files over an SSH connection. scp copies in one shot with a cp-like syntax, while sftp offers an interactive session to list, upload and download. Recent OpenSSH versions of scp use the SFTP protocol underneath.
**Usage:** "Just scp the log file over to your machine."
**Related:** SSH (Secure Shell), rsync, SSH config file (~/.ssh/config), curl and wget
**Plain:** Tools for moving files between computers securely, using the same protected connection as remote login.
**Simple:** A locked courier bag for sending a file from one office to another.

### Fail2ban
**Meaning:** A service that watches logs for repeated failures, such as wrong SSH logins, and temporarily blocks the source address in the firewall. It reduces brute force noise but doesn't replace key-based login.
**Usage:** "Fail2ban banned the office IP after someone mistyped the password too often."
**Related:** brute force attack, host firewall, server hardening, SSH (Secure Shell)
**Plain:** A guard that notices someone guessing passwords again and again and shuts them out for a while.
**Simple:** A phone that locks for some minutes after too many wrong PIN attempts.

### server hardening
**Meaning:** Reducing what an attacker could use on a machine: removing unneeded packages and services, closing ports, requiring key-based SSH, limiting privileges, patching and logging. It is usually written down as a baseline and applied with automation.
**Usage:** "Run the hardening playbook before that new server gets a public address."
**Related:** CIS benchmark (kube-bench), attack surface, least privilege, configuration management
**Plain:** Locking a server down so there are as few ways as possible to break into it.
**Simple:** Before going on holiday you close unused windows, lock side doors and remove the spare key under the mat.

### unattended upgrades (automatic security updates)
**Meaning:** Letting a server install selected updates by itself, typically security fixes, for example with the unattended-upgrades package on Debian and Ubuntu or dnf-automatic on Red Hat systems. Reboots and service restarts still need a plan.
**Usage:** "Unattended upgrades patched the library overnight, but the service still needs a restart to use it."
**Related:** patch management, reboot required, apt update and apt upgrade, maintenance window
**Plain:** The server installs important fixes on its own, without someone having to remember.
**Simple:** A phone that updates itself while you sleep, though now and then it still asks for a restart.

### patch management
**Meaning:** The process of tracking which updates each server needs, testing them, rolling them out in stages and verifying the result. It sets deadlines by severity and covers kernels, packages, reboots and rollback.
**Usage:** "Patch management rules say critical fixes reach staging first and production shortly after."
**Related:** unattended upgrades (automatic security updates), vulnerability scanning, maintenance window, canary release
**Plain:** An organized routine for keeping many computers up to date without breaking them.
**Simple:** A car fleet's service calendar: which vehicle gets which repair, by when, and a test drive afterwards.

### reboot required
**Meaning:** A state where installed updates take effect only after a restart, mainly for a new kernel, or a restart of processes still using old libraries. Debian-based systems mark it with /var/run/reboot-required.
**Usage:** "Half the fleet shows reboot required, schedule a rolling restart."
**Related:** live patching, patch management, unattended upgrades (automatic security updates), uptime
**Plain:** The update is installed, but the computer still runs the old version until it is restarted.
**Simple:** New tires sitting in the trunk don't help until someone stops the car and puts them on.

### LTS release (long-term support distribution)
**Meaning:** A distribution version that receives security and bug fixes for several years, with package versions kept largely stable. Servers usually run these to avoid frequent major upgrades, and each has an end-of-life date to plan for.
**Usage:** "Use the LTS release on the servers, nobody wants to upgrade them twice a year."
**Related:** distribution upgrade (do-release-upgrade), end of life, Debian and Ubuntu Server, LTS kernel (long-term support kernel)
**Plain:** A version of an operating system that stays supported for years. LTS means long-term support.
**Simple:** A car model with spare parts guaranteed for years, compared with one that changes every season.

### distribution upgrade (do-release-upgrade)
**Meaning:** Moving an installed system to a newer major release, on Ubuntu with do-release-upgrade. It replaces many packages and may change configuration formats, so you back up, read the release notes and test first, or build a new server and migrate.
**Usage:** "Don't do-release-upgrade the production box, build a fresh one and switch over."
**Related:** LTS release (long-term support distribution), immutable infrastructure, apt update and apt upgrade, backup
**Plain:** Moving a server to the next big version of its operating system, which can change how things work.
**Simple:** Renovating the whole kitchen, not just replacing a light bulb: plan it and have a fallback.

### auditd (Linux audit framework)
**Meaning:** The daemon that records events from the kernel audit system according to rules, such as changes to sensitive files, privileged commands or specific system calls. Logs are searched with ausearch and summarized with aureport.
**Usage:** "Add an auditd watch on the sudoers file so we know who changed it."
**Related:** system call (syscall), SELinux, log aggregation, server hardening
**Plain:** A built-in recorder that notes who did what on a server, for security checks later.
**Simple:** The visitor logbook and door sensor records that tell you who entered the archive and when.

### shell (Bash, Zsh)
**Meaning:** The program that reads typed or scripted commands, expands variables and patterns, and starts other programs. Bash is the usual default on Linux servers, Zsh is common for interactive use, and sh means a minimal POSIX shell.
**Usage:** "It works in your shell because it's Bash, the container only has sh."
**Related:** Bash script (shell script), shell expansion and quoting, .bashrc and .profile, terminal emulator
**Plain:** The program behind a text window that takes your typed instructions and makes the computer carry them out.
**Simple:** A waiter who takes your order, fills in the details and passes it to the kitchen.

### Bash script (shell script)
**Meaning:** A file of shell commands with variables, conditions and loops, used to automate admin tasks such as backups, deploys and checks. It needs careful quoting and error handling, and larger logic is often better in a general-purpose language.
**Usage:** "Wrap those five commands in a Bash script and run it from cron."
**Related:** shebang (#!/bin/bash), set -euo pipefail, cron job, ShellCheck
**Plain:** A saved list of commands that the computer runs in order, so nobody has to type them again.
**Simple:** A morning checklist that carries itself out: unlock, switch on the lights, start the coffee machine.

### shebang (#!/bin/bash)
**Meaning:** The first line of a script, starting with #!, that tells the kernel which interpreter runs the file when it is executed directly. #!/usr/bin/env bash looks the interpreter up in PATH instead of using a fixed location.
**Usage:** "The shebang says sh, but the script uses Bash arrays."
**Related:** Bash script (shell script), chmod, PATH variable (command not found), interpreter
**Plain:** A first line in a script that says which program should read the rest.
**Simple:** "Please read in French" written at the top of a letter, so the right translator gets it.

### set -euo pipefail
**Meaning:** A common line near the top of Bash scripts: -e exits on a failing command, -u treats unset variables as errors, and pipefail makes a pipeline fail if any part fails. -e has exceptions, for example inside if conditions.
**Usage:** "Add set -euo pipefail, the script kept going after the download failed."
**Related:** Bash script (shell script), exit status ($?), pipe operator (command pipeline), ShellCheck
**Plain:** A safety switch that makes a script stop when something goes wrong instead of carrying on blindly.
**Simple:** A recipe that says "if any step fails, stop cooking", so you don't ice a cake that never baked.

### ShellCheck
**Meaning:** A static analysis tool for shell scripts that warns about unquoted variables, wrong test syntax, Bash features used under sh and other traps, each with a code and explanation. It is often run in editors and pipelines.
**Usage:** "ShellCheck flags that unquoted variable, it breaks on paths with spaces."
**Related:** Bash script (shell script), linting, shell expansion and quoting, CI/CD pipeline
**Plain:** A proofreader for command scripts that spots likely mistakes before you run them.
**Simple:** A friend reading your instructions and asking, "What happens if the file name has a space in it?"

### pipe operator (command pipeline)
**Meaning:** The shell symbol | that connects the standard output of one command to the standard input of the next, with all commands running at the same time. Standard error is not passed on unless redirected.
**Usage:** "Pipe the log into grep and then count the lines."
**Related:** stdin, stdout and stderr, redirection (>, 2>&1, /dev/null), pipe and FIFO, xargs
**Plain:** A vertical bar that feeds the result of one command straight into another.
**Simple:** An assembly line: one worker hands each part directly to the next without putting it in storage.

### redirection (>, 2>&1, /dev/null)
**Meaning:** Shell syntax that points a command's streams elsewhere: > overwrites a file, >> appends, 2> captures errors, 2>&1 sends errors to wherever output currently goes, and /dev/null discards data. Order matters.
**Usage:** "Put 2>&1 after the file redirect, or the errors still land on the terminal."
**Related:** stdin, stdout and stderr, pipe operator (command pipeline), cron job, tee
**Plain:** Choosing where a command's messages go: the screen, a file, or nowhere at all.
**Simple:** Forwarding your mail: to another address, into a folder, or straight into the bin.

### stdin, stdout and stderr
**Meaning:** The three streams every process starts with, numbered 0, 1 and 2: input, normal output and error messages. Keeping errors separate lets you pipe results onward, and service managers and container runtimes collect both outputs as logs.
**Usage:** "Log to stdout and let the platform collect it, don't write your own files in the container."
**Related:** redirection (>, 2>&1, /dev/null), pipe operator (command pipeline), file descriptor, log aggregation
**Plain:** Each program has one channel for receiving data, one for results and one for complaints. "std" stands for standard.
**Simple:** An office desk with an inbox tray, an outbox tray and a separate tray for problem reports.

### PATH variable (command not found)
**Meaning:** An environment variable listing directories that the shell searches, in order, for a command name. "command not found" means no match there. Cron jobs and services often have a shorter PATH than your login shell.
**Usage:** "The job fails in cron because /usr/local/bin isn't in its PATH."
**Related:** environment variable, .bashrc and .profile, which, cron job
**Plain:** The list of places the computer looks for a program when you type its name.
**Simple:** You check the kitchen drawer, then the hall cupboard. A tool kept in the shed is "not found".

### .bashrc and .profile
**Meaning:** Startup files in the home directory. Bash reads .profile, or .bash_profile if present, for login shells, and .bashrc for interactive non-login shells. Scripts run by cron or systemd normally read neither.
**Usage:** "Your alias is in .bashrc, so the script never sees it."
**Related:** shell (Bash, Zsh), PATH variable (command not found), environment variable, home directory
**Plain:** Files with your personal settings that are read automatically when you open a command window or log in.
**Simple:** The things you do on arriving at your desk: adjust the chair, open your usual folders. A visiting robot does none of them.

### shell expansion and quoting
**Meaning:** Before running a command the shell replaces variables, command substitutions and wildcards and splits unquoted results into words. Double quotes keep a variable as one word, single quotes keep text literal.
**Usage:** "Quote that variable, otherwise a file name with a space becomes two arguments."
**Related:** glob pattern, Bash script (shell script), ShellCheck, xargs
**Plain:** The command window rewrites parts of what you type before running it, and quote marks control how much it rewrites.
**Simple:** Ordering "fish and chips" as one dish or two separate things depends on where you draw the brackets.

### job control (&, nohup, disown)
**Meaning:** Shell features for managing commands: & starts one in the background, Ctrl+Z suspends, fg and bg resume. nohup ignores the hangup signal and disown removes a job from the shell, so it can survive logout.
**Usage:** "Start the import with nohup and an ampersand, or use tmux so you can reattach."
**Related:** signal (SIGTERM, SIGHUP, SIGINT), tmux, session and controlling terminal (TTY, PTY), systemd unit
**Plain:** Ways to let a long task run while you keep working, or even after you disconnect.
**Simple:** Start the washing machine and walk away. Make sure it doesn't stop just because you left the house.

### man page
**Meaning:** The installed reference documentation read with man, organized in numbered sections such as commands, system calls, file formats and admin tools. man 5 crontab shows the file format, not the command.
**Usage:** "Check the man page for the flag, it differs between GNU and BSD."
**Related:** --help, shell (Bash, Zsh), section number, apropos
**Plain:** The instruction manual built into the computer for each command. "man" is short for manual.
**Simple:** The booklet in the drawer for each appliance, available even when the internet is down.

### grep
**Meaning:** A command that prints lines matching a pattern or regular expression from files or input. On servers it is the quick way to search logs and configs, with options such as -r for directories, -i to ignore case and -C for context.
**Usage:** "Grep the logs for the request ID and show a few lines around it."
**Related:** regular expression, sed and awk, pipe operator (command pipeline), less and tail -f
**Plain:** A search command that pulls out every line containing the text you're looking for.
**Simple:** Running a highlighter through a thick printout and copying only the marked lines.

### sed and awk
**Meaning:** Two classic text processors. sed applies editing commands such as substitutions to a stream or file, and awk splits lines into fields and can filter, calculate and summarize them with a small language.
**Usage:** "Use awk to pull the status column and sed to strip the quotes."
**Related:** grep, regular expression, pipe operator (command pipeline), jq and yq
**Plain:** Two tools that change or pick apart text automatically, line by line.
**Simple:** One clerk corrects the same typo on every page, the other copies a column into a tally sheet.

### find
**Meaning:** A command that walks a directory tree and selects files by name, type, age, size, owner or permissions, and can run an action on each match. Test the expression before adding -delete or -exec.
**Usage:** "Find all logs older than a month before you delete anything."
**Related:** xargs, grep, df and du, locate
**Plain:** A command that hunts through folders for files that fit your description.
**Simple:** Asking someone to fetch every box in the attic that is large, labeled "taxes" and older than five years.

### xargs
**Meaning:** A command that reads items from input and passes them as arguments to another command, in batches and optionally in parallel with -P. Use -0 with null-separated input so names with spaces stay intact.
**Usage:** "Pipe find -print0 into xargs -0 so odd file names don't break it."
**Related:** find, pipe operator (command pipeline), shell expansion and quoting, GNU parallel
**Plain:** A helper that takes a list and hands its items to another command to work on.
**Simple:** An assistant who takes a stack of names and feeds them to the label printer a batch at a time.

### tar (gzip archive)
**Meaning:** A tool that bundles many files and directories into one archive while keeping names and permissions, commonly compressed with gzip into .tar.gz. List contents with -t before extracting an archive you don't trust.
**Usage:** "Tar up the config folder before you change anything."
**Related:** gzip, backup, scp and sftp, rsync
**Plain:** A way to pack a whole folder into a single file, often squeezed smaller, for moving or saving.
**Simple:** Packing many things into one suitcase, then using a vacuum bag to make it smaller.

### curl and wget
**Meaning:** Command line tools for transferring data from URLs. curl prints to standard output and gives detailed control over requests, which suits testing APIs, while wget is built around downloading to files, including recursively.
**Usage:** "curl the health endpoint from the server itself to rule out the load balancer."
**Related:** HTTP status code, health check, jq and yq, scp and sftp
**Plain:** Commands that fetch a web address without a browser, to download a file or check that a service answers.
**Simple:** Calling a shop to see whether anyone picks up, without walking over there.

### jq and yq
**Meaning:** Command line processors for structured data. jq filters and transforms JSON, and yq does the same for YAML; several different tools share the name yq and their syntax differs.
**Usage:** "Pipe the API output into jq and print only the instance names."
**Related:** JSON, YAML, curl and wget, sed and awk
**Plain:** Tools that pick out or change specific pieces of structured data files without opening an editor. JSON and YAML are common formats for such data.
**Simple:** Asking a librarian for just the publication year of every book in a catalog, not the whole catalog.

### less and tail -f
**Meaning:** less opens a file page by page with search, without loading it all into memory. tail shows the end of a file, and with -f keeps printing new lines as they are written, while -F also follows across log rotation.
**Usage:** "Tail -f the error log while you reproduce the bug."
**Related:** log rotation, grep, journalctl, /var/log and syslog (rsyslog)
**Plain:** One command lets you read a long file a screen at a time, the other shows new lines as they arrive.
**Simple:** Leafing through a thick book, compared with watching a ticker as new headlines roll in.

### watch command
**Meaning:** A command that runs another command repeatedly, every two seconds by default, and shows the latest output full screen. With -d it highlights what changed since the last run.
**Usage:** "Put watch in front of df and see whether the disk is still filling."
**Related:** df and du, ps, top, less and tail -f
**Plain:** A command that keeps repeating another one so you can see changes as they happen.
**Simple:** Glancing at the oven every minute, except the computer does the glancing and shows you the latest view.

### vim and nano
**Meaning:** Terminal text editors used to edit files on remote servers. vim, or the older vi, is nearly everywhere and works with modes, so Esc then :wq saves and quits. nano is modeless and lists its shortcuts on screen.
**Usage:** "If you're stuck in vim, press Esc and type :q! to leave without saving."
**Related:** SSH (Secure Shell), sudoers file (visudo), EDITOR variable, shell (Bash, Zsh)
**Plain:** Two programs for changing files inside a text window. One is powerful but odd at first, the other is simple.
**Simple:** A stick-shift car and an automatic: both get you there, one needs practice.

### df and du
**Meaning:** df reports used and free space per mounted filesystem, and with -i the inodes. du adds up the size of files in directories. They can disagree, for example when deleted files are still held open by a process.
**Usage:** "df says the disk is full but du finds nothing, look for deleted open files."
**Related:** No space left on device (ENOSPC, disk full), deleted but open file, inode, lsof
**Plain:** One command shows how full each disk is, the other how much room each folder takes.
**Simple:** One gauge tells you the fridge is full, the other tells you which shelf takes up the space.

### No space left on device (ENOSPC, disk full)
**Meaning:** The error when a write can't get space on a filesystem, because blocks or inodes are used up. Databases stop, logs vanish and services fail to start. Check df, df -i and large or deleted-but-open files.
**Usage:** "Everything broke because of No space left on device, some debug log ate the disk."
**Related:** df and du, log rotation, inode, growing a disk (growpart, resize2fs)
**Plain:** The storage is completely full, so programs can't save anything and start to fail.
**Simple:** A warehouse with no free shelf, or with shelves free but no labels left. Either way nothing new can be stored.

### lsblk and blkid
**Meaning:** lsblk shows block devices as a tree of disks, partitions and volumes with sizes and mount points. blkid prints filesystem types, labels and UUIDs, which are used in /etc/fstab because device names can change.
**Usage:** "Run lsblk to find the new volume, then blkid for its UUID."
**Related:** /etc/fstab, mount point, partitioning (parted, fdisk), device file (/dev)
**Plain:** Commands that list the disks in a machine, how they are divided and their unique ID numbers.
**Simple:** An inventory of filing cabinets, their drawers and the serial number on each drawer.

### lsof
**Meaning:** A command that lists open files and the processes holding them, including sockets, pipes and deleted files. It answers which process blocks an unmount, uses a port or keeps disk space occupied.
**Usage:** "Use lsof on that port to see which process is still listening."
**Related:** ss and netstat, deleted but open file, file descriptor, ps
**Plain:** A tool showing which programs are currently using which files or network connections. The name means "list open files".
**Simple:** The library's loan list: it tells you who is still holding the book you want.

### ps
**Meaning:** A command that prints a snapshot of processes with IDs, owners, state, CPU and memory use and command lines. Common forms are ps aux and ps -ef, and --forest shows parent and child relations on Linux.
**Usage:** "Check ps to see whether the old worker is still running."
**Related:** top, kill command (pkill, killall), parent and child process (PPID), procfs and sysfs (/proc, /sys)
**Plain:** A command that lists the programs running right now.
**Simple:** A single photo of who is in the office at this moment, not a live camera.

### kill command (pkill, killall)
**Meaning:** Commands that send a signal to processes: kill by process ID, pkill by pattern and killall by name. The default is SIGTERM, which asks for a clean shutdown. Check the matches with pgrep before using a broad pattern.
**Usage:** "Use pkill with care, that pattern matches the backup job too."
**Related:** signal (SIGTERM, SIGHUP, SIGINT), kill -9 (forced kill), ps, pgrep
**Plain:** Commands for telling running programs to stop or react. Despite the name, the normal message is a polite request.
**Simple:** Tapping a worker on the shoulder to say "please wrap up", chosen by badge number or by name.

### strace
**Meaning:** A tool that shows the system calls a process makes and their results, useful on servers to see which file is missing, which permission fails or where a hung process waits. Tracing slows the target noticeably, so take care in production.
**Usage:** "strace it with -f and you'll see which config path it tries to open."
**Related:** system call (syscall), perf (Linux perf), ltrace, ptrace
**Plain:** A tool that reports every request a program makes to the operating system, which reveals why it fails or stalls.
**Simple:** Listening to everything a clerk asks the archive for, and hearing which request comes back "not found".

### perf (Linux perf)
**Meaning:** The Linux performance tool that samples stacks and reads hardware and kernel counters. On a live server, perf top and perf record show which functions use CPU time, and the samples are often turned into flame graphs.
**Usage:** "Record half a minute with perf and make a flame graph of the hot path."
**Related:** flame graph, profiling, strace, eBPF
**Plain:** A measuring tool that shows where the processor is spending its effort while a system runs.
**Simple:** Checking on a team at random moments and noting what each person is doing, to learn where the hours go.

### ss and netstat
**Meaning:** Commands that list sockets: listening ports, established connections and their states, optionally with the owning process. ss is the current tool, netstat the older one from net-tools.
**Usage:** "Run ss -tlnp and check whether anything listens on that port at all."
**Related:** listening port, Address already in use (EADDRINUSE), lsof, host firewall
**Plain:** Commands showing which doors into a computer are open for network connections and who is connected.
**Simple:** A switchboard panel showing which lines are waiting for calls and which are busy.

### Address already in use (EADDRINUSE)
**Meaning:** The error when a program tries to listen on an address and port that is already taken. Often an old instance is still running or two services share a default. Find the owner with ss or lsof.
**Usage:** "The restart fails with Address already in use, the old process never exited."
**Related:** ss and netstat, lsof, port, SO_REUSEADDR
**Plain:** Two programs want the same network door, and only the first one gets it.
**Simple:** You can't move into a flat number where someone else still lives.

### ip command (ifconfig)
**Meaning:** The iproute2 tool for viewing and changing network interfaces, addresses, routes and neighbors, as in ip addr and ip route. It replaces ifconfig and route, and changes made with it don't survive a reboot without network configuration.
**Usage:** "Check ip route, the default gateway is missing."
**Related:** network interface, default gateway, routing table, systemd-resolved and systemd-networkd
**Plain:** The command for seeing and changing a computer's network addresses and the paths its traffic takes.
**Simple:** Looking up your own house number and which road you take to leave town.

### ping and traceroute
**Meaning:** ping sends ICMP echo requests to test whether a host answers and how long it takes. traceroute shows the routers along the path. Firewalls often drop these probes, so silence doesn't prove a host is down.
**Usage:** "Ping fails but HTTPS works, they just block ICMP."
**Related:** ICMP, latency, packet loss, curl and wget
**Plain:** Tools to check whether another computer answers and which stops the data passes on the way.
**Simple:** Shouting "hello?" across a valley, and then following the road to see each village your letter passes.

### dig and nslookup
**Meaning:** Commands that query DNS directly and show the returned records. dig gives detailed output with TTLs and can ask a specific server, which shows whether a wrong answer comes from your resolver or from the authoritative source.
**Usage:** "dig the record against the authoritative server to see if the change is live."
**Related:** DNS record, TTL, /etc/resolv.conf, DNS propagation
**Plain:** Commands that ask the internet's address book which number belongs to a name.
**Simple:** Calling directory assistance yourself, and asking a second operator if the first gives an odd number.

### tcpdump (packet capture on a server)
**Meaning:** A command line tool that captures packets on an interface, filtered by host or port, and prints them or saves a file for Wireshark. It shows whether traffic arrives at all. Captures can contain sensitive data and need elevated rights.
**Usage:** "Run tcpdump on the port and see whether the request even reaches the server."
**Related:** Wireshark, ss and netstat, pcap file, host firewall
**Plain:** A tool that records the network messages entering and leaving a server, to find out where communication breaks.
**Simple:** A clerk at the mailroom door noting every envelope that comes in and goes out.

### /etc/hosts
**Meaning:** A local text file mapping hostnames to IP addresses, normally consulted before DNS. It is handy for tests and overrides, and a forgotten entry can make one machine reach a different server from everyone else.
**Usage:** "It only fails on your box, check /etc/hosts for an old override."
**Related:** DNS, /etc/resolv.conf, hostname (hostnamectl), dig and nslookup
**Plain:** A small personal address book on the computer that wins over the internet's public one.
**Simple:** A number you scribbled on the wall by the phone: you use it even if the official one has changed.

### /etc/resolv.conf
**Meaning:** The file listing the DNS servers and search domains the system resolver uses. It is often generated by a network manager or systemd-resolved, so manual edits may be overwritten.
**Usage:** "Resolv.conf points at a local stub, ask resolvectl for the real upstream servers."
**Related:** DNS, systemd-resolved and systemd-networkd, ndots (resolv.conf search domains), /etc/hosts
**Plain:** The file that tells a computer whom to ask when it needs the address behind a name.
**Simple:** The sticky note saying which information desk to call. An assistant may rewrite it without asking you.

### hostname (hostnamectl)
**Meaning:** The name a machine uses for itself, shown in prompts and logs and set persistently with hostnamectl set-hostname. Changing it doesn't create a DNS record, so other machines may not find the server by that name.
**Usage:** "Set a proper hostname, half our logs just say localhost."
**Related:** DNS record, /etc/hosts, FQDN, log aggregation
**Plain:** The computer's own name, which helps you tell which machine you're looking at.
**Simple:** A name badge. Wearing it doesn't put you in the phone directory.

### time synchronization (NTP, chrony)
**Meaning:** Keeping server clocks aligned with reference time sources using NTP, through chrony or systemd-timesyncd. Drift causes confusing log order, rejected tokens, certificate errors and trouble in distributed systems.
**Usage:** "The tokens are rejected as not yet valid, check chrony, that clock is off."
**Related:** NTP, clock drift, time zone on servers (UTC), distributed tracing
**Plain:** Making sure all computers agree on the exact time. NTP is the Network Time Protocol.
**Simple:** A team setting their watches together so "meet at noon" means the same moment for everyone.

### time zone on servers (UTC)
**Meaning:** The convention of running servers, logs and databases in UTC and converting to local time only for display. It avoids daylight saving jumps and makes events from different regions comparable. Check which zone cron and scheduled jobs use.
**Usage:** "The report ran an hour off because that one server isn't on UTC."
**Related:** cron job, time synchronization (NTP, chrony), timestamp, timedatectl
**Plain:** Servers all use one worldwide reference clock, called UTC, so nobody has to guess which local time was meant.
**Simple:** Pilots everywhere note times on the same clock, so a flight log makes sense on both sides of an ocean.

### locale settings (LANG, LC_ALL)
**Meaning:** Environment variables that set language, character encoding, sorting and number and date formats. LC_ALL overrides the others. Scripts that parse command output often set LC_ALL=C to get stable, predictable behavior.
**Usage:** "The script breaks on that server because the locale uses commas as decimals."
**Related:** environment variable, UTF-8, Bash script (shell script), cron job
**Plain:** Settings that tell programs which language and writing habits to follow, which can change how results look and sort.
**Simple:** The same date written 03/04 means March to one reader and April to another.

### ufw and firewalld
**Meaning:** Friendlier tools for managing the Linux packet filter. ufw is common on Ubuntu with short allow and deny rules, and firewalld, common on Red Hat systems, groups interfaces into zones and separates runtime from permanent rules.
**Usage:** "Allow SSH in ufw before you enable it, or you'll lock yourself out."
**Related:** host firewall, iptables and nftables, port, SSH (Secure Shell)
**Plain:** Simpler control panels for deciding which network connections a server accepts.
**Simple:** A labeled switch board in front of a tangle of wiring: you flip "web" and "login" on.

### iptables and nftables
**Meaning:** Tools for configuring the kernel's Netfilter packet filtering and address translation with chains of rules. nftables is the successor, and on many current systems the iptables command writes nftables rules underneath.
**Usage:** "Docker added its own iptables rules, so that port is open even though ufw says otherwise."
**Related:** Netfilter, host firewall, NAT, ufw and firewalld
**Plain:** The low-level rule lists that decide which network messages a Linux computer lets in, passes on or drops.
**Simple:** A bouncer's detailed instruction sheet, checked line by line for each person at the door.

### host firewall
**Meaning:** A packet filter on the server itself that decides which ports accept connections, independent of network or cloud firewalls. A typical setup denies inbound traffic by default and opens only what services need.
**Usage:** "The security group allows it, so the host firewall must be dropping the packets."
**Related:** ufw and firewalld, iptables and nftables, security group, default deny policy
**Plain:** A guard built into the server that blocks unwanted network connections, even if the network around it lets them through.
**Simple:** Your flat's own door lock, in addition to the locked main entrance.

### apt update and apt upgrade
**Meaning:** On Debian and Ubuntu, apt update refreshes the list of available packages and versions without installing anything. apt upgrade then installs newer versions of installed packages, and full-upgrade may also remove packages.
**Usage:** "Run apt update first, the install fails because the package list is stale."
**Related:** deb and rpm package, package repository, unattended upgrades (automatic security updates), dnf and yum
**Plain:** One command fetches the newest catalog of software, the other actually installs the updates.
**Simple:** First you get the new catalog, then you order the newer versions of things you own.

### dnf and yum
**Meaning:** Package managers of the Red Hat family that install, update and remove RPM packages from repositories and resolve dependencies. dnf replaced yum, and on current systems yum usually just calls dnf.
**Usage:** "On the Rocky box it's dnf install, not apt."
**Related:** deb and rpm package, package repository, apt update and apt upgrade, Red Hat Enterprise Linux (Rocky Linux, AlmaLinux)
**Plain:** The app store commands for one major group of Linux systems.
**Simple:** Two stores selling similar goods, each with its own ordering form. This is the Red Hat form.

### deb and rpm package
**Meaning:** The two common Linux package formats: .deb for Debian-based systems and .rpm for the Red Hat and SUSE families. Each holds files, metadata, dependencies and install scripts, and a package manager tracks what was installed.
**Usage:** "The vendor ships a deb and an rpm, take the one matching the distribution."
**Related:** apt update and apt upgrade, dnf and yum, dependency, package repository
**Plain:** Ready-to-install software bundles. Which kind you need depends on the type of Linux.
**Simple:** Two shapes of wall plug: both deliver power, but each fits only its own socket.

### Could not get lock /var/lib/dpkg/lock
**Meaning:** An apt or dpkg error saying another process is already managing packages, often automatic updates just after boot. Wait or find the holder, and don't delete lock files while it runs, which can corrupt the package database.
**Usage:** "Could not get lock, unattended upgrades is running, give it a few minutes."
**Related:** unattended upgrades (automatic security updates), apt update and apt upgrade, file locking (flock, lock file), lsof
**Plain:** Only one installation may run at a time, and something else is already installing.
**Simple:** The single photocopier is busy with someone else's job. Pulling the plug would leave both jobs in a mess.

### unmet dependencies (broken packages)
**Meaning:** A package manager error when a package needs others in versions that can't be installed together. Typical causes are mixed repositories, held packages or an interrupted install. apt --fix-broken install repairs many such states.
**Usage:** "Unmet dependencies again, someone added a repository for a different release."
**Related:** deb and rpm package, apt update and apt upgrade, package pinning, package repository
**Plain:** A program needs other software in a certain version that isn't available, so installation stops.
**Simple:** A flat-pack shelf needs a screw size that none of your kits can supply.

### Snap and Flatpak
**Meaning:** Package formats that ship applications with shared runtimes or bundled dependencies and run them with some sandboxing, independent of the distribution's libraries. Snap also covers server software, while Flatpak targets mainly desktop apps.
**Usage:** "The snap updates itself, so hold its refreshes if you need a fixed version."
**Related:** deb and rpm package, sandboxing, AppImage, container
**Plain:** Ways of delivering an app with most of what it needs packed in, so it runs on many kinds of Linux.
**Simple:** A lunch box with its own cutlery: it works in any office, but takes more room.

### update-alternatives
**Meaning:** A system for choosing which of several installed programs a generic command points to, using symbolic links under /etc/alternatives. It is often used for editors or Java versions.
**Usage:** "Java still shows the old version, switch it with update-alternatives."
**Related:** symbolic link (symlink, soft link), PATH variable (command not found), deb and rpm package, version manager
**Plain:** A switch that decides which version starts when you type a general command name.
**Simple:** A "default printer" setting: you just press print, and the chosen one does the job.

### Filesystem Hierarchy Standard (/etc, /var, /usr)
**Meaning:** The convention for where things live on Linux: /etc for configuration, /var for changing data such as logs, /usr for installed programs and libraries, /opt for add-on software and /home for users.
**Usage:** "Per the Filesystem Hierarchy Standard, config goes in /etc and state under /var."
**Related:** /tmp directory, /var/log and syslog (rsyslog), home directory, procfs and sysfs (/proc, /sys)
**Plain:** An agreed floor plan for Linux folders, so people know where to look for things.
**Simple:** In most supermarkets you expect dairy in the fridges and bread on the shelves.

### /var/log and syslog (rsyslog)
**Meaning:** /var/log is the traditional directory for log files. Syslog is a standard for log messages with facility and severity, and daemons such as rsyslog write them to files or forward them to a central server, alongside the systemd journal.
**Usage:** "Look in /var/log for the auth entries, rsyslog also forwards them to the central server."
**Related:** journalctl, log rotation, log aggregation, less and tail -f
**Plain:** The folder where a server keeps its diaries, and the service that writes and forwards the entries.
**Simple:** A ship's logbooks kept on one shelf, with a clerk who also mails copies to headquarters.

### /tmp directory
**Meaning:** A world-writable directory for short-lived files, protected by the sticky bit. Depending on the system it is cleared at reboot or by age, and may live in memory, so nothing important belongs there. Scripts should create files with mktemp.
**Usage:** "Don't keep the export in /tmp, it's gone after the reboot."
**Related:** sticky bit, systemd-tmpfiles, mktemp, tmpfs
**Plain:** A shared scratch folder for temporary files that may be deleted at any time.
**Simple:** A hallway whiteboard: anyone can jot something down, and it gets wiped.

### partition table (GPT, MBR)
**Meaning:** The data on a disk describing where each partition starts and ends. GPT is the current format with many partitions and large disks, while the older MBR is limited to four primary partitions and, with 512-byte sectors, about 2 TiB.
**Usage:** "That new volume is bigger than 2 TB, create a GPT table, not MBR."
**Related:** partitioning (parted, fdisk), lsblk and blkid, UEFI, filesystem
**Plain:** A table of contents at the start of a disk that says how it is divided.
**Simple:** A site plan showing where each plot of land begins and ends.

### partitioning (parted, fdisk)
**Meaning:** Dividing a disk into partitions with tools such as fdisk or parted, before creating filesystems or volume groups on them. Wrong device names or changes to existing partitions can destroy data.
**Usage:** "Check the device with lsblk twice before you start partitioning."
**Related:** partition table (GPT, MBR), LVM, mkfs, lsblk and blkid
**Plain:** Cutting one physical disk into separate sections that can each be used on their own.
**Simple:** Putting walls into a large room to make a few smaller ones, ideally while it is empty.

### growing a disk (growpart, resize2fs)
**Meaning:** Using added disk space in steps: enlarge the volume, grow the partition with growpart, then grow the filesystem with resize2fs for ext4 or xfs_growfs for XFS. With LVM the physical and logical volumes are extended too.
**Usage:** "You resized the cloud volume, but df won't change until you run growpart and resize2fs."
**Related:** partition table (GPT, MBR), LVM, df and du, No space left on device (ENOSPC, disk full)
**Plain:** Making a disk bigger isn't enough: the system also has to be told to use the new space.
**Simple:** After extending your garden you still have to move the fence before you can plant there.

### read-only file system error (remount-ro)
**Meaning:** Writes fail with "Read-only file system" when a filesystem is mounted read-only, often because ext4 hit an error and remounted itself to prevent more damage. Check the kernel log and disk health, then repair it unmounted with fsck.
**Usage:** "Everything says read-only file system, dmesg shows I/O errors on that disk."
**Related:** fsck, dmesg, rescue mode (single-user mode), /etc/fstab
**Plain:** The system has stopped allowing changes to a disk because something looks wrong with it.
**Simple:** A librarian who finds torn pages declares the book "look only" until it has been repaired.

### rescue mode (single-user mode)
**Meaning:** A minimal boot with few services and a root shell, used to fix a broken fstab, reset a password or repair a filesystem. On cloud servers a rescue system or a console, or attaching the disk to another machine, serves the same purpose.
**Usage:** "A bad fstab line stops the boot, go into rescue mode and fix it."
**Related:** /etc/fstab, fsck, GRUB, serial console
**Plain:** A stripped-down way of starting a computer so you can repair it when normal startup fails.
**Simple:** Taking a car into the workshop with the engine idling and nothing else switched on.

### headless server
**Meaning:** A server running without monitor, keyboard or graphical desktop, managed through SSH, APIs or a remote console. Software on it must not depend on a display.
**Usage:** "It tries to open a browser window, but that's a headless server."
**Related:** SSH (Secure Shell), serial console, BMC, X11 forwarding
**Plain:** A computer with no screen attached, controlled entirely from somewhere else.
**Simple:** A vending machine in a remote station that you restock and check from the office.

### Cockpit and Webmin
**Meaning:** Web interfaces for administering Linux servers from a browser, showing services, logs, storage and users and allowing changes. They should not be exposed openly to the internet.
**Usage:** "Cockpit is fine for checking services, just keep it behind the VPN."
**Related:** SSH (Secure Shell), systemd, VPN, server hardening
**Plain:** Websites running on a server that let you manage it by clicking instead of typing commands.
**Simple:** The settings page of your home router, but for a whole server.

### motd (message of the day)
**Meaning:** Text shown after a successful login, traditionally from /etc/motd and on some systems built from scripts. Admins use it for maintenance notices or to warn that this is a production machine.
**Usage:** "Put a big production warning in the motd."
**Related:** SSH (Secure Shell), /etc/issue, login shell, server hardening
**Plain:** A notice that greets you when you log in to a server.
**Simple:** The sign by the entrance saying "wet floor" or "restricted area".

### Red Hat Enterprise Linux (Rocky Linux, AlmaLinux)
**Meaning:** RHEL is a commercially supported Linux distribution with a long lifecycle, sold by subscription. Rocky Linux and AlmaLinux are free community distributions designed to be compatible with it, using RPM packages and dnf as well.
**Usage:** "The vendor only certifies RHEL, we test on Rocky Linux."
**Related:** dnf and yum, deb and rpm package, Fedora, LTS release (long-term support distribution)
**Plain:** A business version of Linux with paid support, plus free look-alikes that behave very similarly.
**Simple:** A brand-name medicine with a support hotline, and generics that work much the same without it.

### Debian and Ubuntu Server
**Meaning:** Debian is a community-run distribution known for stable releases, and Ubuntu Server is Canonical's distribution based on it, with regular LTS versions and optional paid support. Both use deb packages and apt and are common on servers and cloud images.
**Usage:** "Our images are Debian, the setup script assumes apt."
**Related:** apt update and apt upgrade, deb and rpm package, LTS release (long-term support distribution), Alpine Linux
**Plain:** Two widely used free versions of Linux for servers, closely related to each other.
**Simple:** A classic bread recipe and a popular bakery's version of it with extra service.

### Alpine Linux
**Meaning:** A small, security-minded distribution built on musl and BusyBox with the apk package manager, popular as a container base image. Software expecting glibc may fail or behave differently on it.
**Usage:** "The binary won't start on Alpine, it was linked against glibc."
**Related:** glibc and musl, BusyBox, base image, apk
**Plain:** A tiny version of Linux that keeps software packages small, though not every program runs on it unchanged.
**Simple:** A compact travel toolkit: light to carry, but some tools from home don't fit it.

### Windows Server (Active Directory)
**Meaning:** Microsoft's server operating system. Its Active Directory Domain Services keeps users, computers and groups centrally, handles sign-in with Kerberos and applies Group Policy. Linux machines can join such a domain.
**Usage:** "The Linux hosts authenticate against Active Directory through SSSD."
**Related:** LDAP directory (SSSD), Group Policy, Kerberos, domain controller
**Plain:** Microsoft's system for company servers, including one central list of who may log in where.
**Simple:** One staff office that issues every employee a single badge valid at all company doors they are cleared for.

### PowerShell
**Meaning:** Microsoft's shell and scripting language that passes .NET objects through pipelines instead of plain text. It is the main tool for administering Windows Server and Microsoft cloud services, and it also runs on Linux and macOS.
**Usage:** "Script the user cleanup in PowerShell, you can filter on the account properties directly."
**Related:** cmdlet, Windows Server (Active Directory), shell (Bash, Zsh), Azure CLI
**Plain:** A command tool for managing Windows computers and cloud services, which hands structured information from one command to the next.
**Simple:** Instead of passing notes that must be reread, colleagues pass filled-in forms where every field is already labeled.

### WSL (Windows Subsystem for Linux)
**Meaning:** A Windows feature for running Linux distributions alongside Windows; the current version, WSL 2, runs a real Linux kernel in a lightweight virtual machine. Admins and developers use it for Linux tooling, containers and scripts without a separate server.
**Usage:** "Run the Ansible playbook from WSL, it doesn't run natively on Windows."
**Related:** virtual machine, shell (Bash, Zsh), Docker Desktop, SSH (Secure Shell)
**Plain:** A built-in way to use Linux inside Windows, without restarting or a second computer.
**Simple:** A workshop set up inside your garage: a separate space with its own tools, under the same roof.

### LDAP directory (SSSD)
**Meaning:** A central tree of users and groups queried with the LDAP protocol. On Linux, SSSD connects machines to it, handling name lookups and logins and caching them, so one account works across many servers.
**Usage:** "Disable the account in the LDAP directory and it's gone from every server."
**Related:** Windows Server (Active Directory), PAM, user and group (UID, GID), single sign-on
**Plain:** One shared list of people and their groups that all machines consult. LDAP is the language for asking it.
**Simple:** One membership database for all branches of a gym, so you don't register at each one.

# Version Control

Terms for Git and everyday version control workflows.

### .gitignore (ignore file)
**Meaning:** A file in a Git repository listing path patterns that Git should not track, such as build outputs, dependencies, logs and local settings. It affects only untracked files; files already committed stay tracked.
**Usage:** "Add the build folder to .gitignore so nobody commits 2 GB of binaries again."
**Related:** Git, Git repository (code repository), Git index (staged changes)
**Plain:** A list telling the version-tracking tool which files to leave out, such as temporary or generated files.
**Simple:** A 'do not pack' list for a move: the movers skip anything on it.

### branch (Git branch)
**Meaning:** A named, movable pointer to a commit that marks a separate line of development; new commits advance it. Branches let work proceed in isolation and are later merged or rebased back.
**Usage:** "Make a branch for the fix and open a pull request when it's ready."
**Related:** feature branch, main branch (default branch, master), merge (git merge), trunk-based development
**Plain:** A separate line of work in a project where you can make changes without affecting the main version until you're ready.
**Simple:** Writing a draft chapter in a copy of a document, then adding it to the main book once it's approved.

### git clone (cloning a repository)
**Meaning:** Creating a local copy of a remote Git repository including its full history, branches and a link to the original as the origin remote. Shallow and partial clones fetch less history or content to save time.
**Usage:** "Do a shallow clone in CI; we don't need ten years of history to run the tests."
**Related:** Git repository (code repository), pull (git pull), repository fork (forked repo)
**Plain:** Downloading your own complete copy of a shared project, with its whole change history, onto your computer.
**Simple:** Photocopying an entire binder, including all previous versions of each page, to work on at home.

### Git commit (changeset)
**Meaning:** A recorded snapshot of the tracked files in a Git repository, identified by a hash and storing author, timestamp, message and parent commits. Commits form the project's history and can be compared, reverted or cherry-picked.
**Usage:** "Split that into two commits: one for the rename and one for the actual fix."
**Related:** commit message, Git index (staged changes), diff (unified diff), cherry-pick (selective commit)
**Plain:** A saved checkpoint of a project at a moment in time, with a note explaining what changed and who changed it.
**Simple:** A dated save point in a video game that you can always return to.

### commit message
**Meaning:** The text attached to a commit describing what it changes and why, usually a short summary line followed by an optional body. Good messages make history, reviews, blame and release notes useful.
**Usage:** "'Fix stuff' isn't a commit message; say which crash and why the null check fixes it."
**Related:** Git commit (changeset), Conventional Commits, code review (pull-request review, PR review)
**Plain:** A short note saved with each change to a project, explaining what was changed and why.
**Simple:** The label on a moving box: 'kitchen, plates, fragile' tells everyone later what's inside.

### diff (unified diff)
**Meaning:** A line-by-line comparison of two versions of files, showing added, removed and unchanged context lines, usually in unified format. Diffs drive code review, patches and merge tools.
**Usage:** "The diff is huge because the formatter touched every file; split that into its own commit."
**Related:** Git commit (changeset), merge conflict (conflict, three-way merge), patch
**Plain:** A view that shows exactly what changed between two versions of a file: lines added, lines removed.
**Simple:** Track changes in a word processor, highlighting every deleted and added sentence.

### feature branch
**Meaning:** A short-lived branch holding work on one feature or fix, branched from the main branch and merged back through a pull request after review and tests. It keeps unfinished work out of the main line.
**Usage:** "Keep the feature branch small and rebase it daily so the merge doesn't turn into a week of conflicts."
**Related:** branch (Git branch), pull request (PR, merge request), trunk-based development
**Plain:** A temporary separate copy of the project used to build one new thing, added back to the main version when finished.
**Simple:** Testing a new recipe on a side counter before adding it to the restaurant's menu.

### repository fork (forked repo)
**Meaning:** A server-side copy of someone else's repository under your own account, used to propose changes without write access to the original. Changes go back upstream through pull requests.
**Usage:** "Fork the repo, push your fix to the fork and open a pull request against upstream."
**Related:** git clone (cloning a repository), pull request (PR, merge request), upstream
**Plain:** Your own online copy of someone else's project that you can change freely, then offer your changes back to them.
**Simple:** Photocopying a public recipe book to scribble improvements in, then mailing your best ones to the author.

### Git
**Meaning:** A free, open-source distributed version control system where every clone holds the full history. It stores snapshots as content-addressed commits and makes branching and merging cheap; it is the dominant tool for source code.
**Usage:** "Git tracks the code; the big binary art files go through LFS."
**Related:** version control (VCS, source control), Git repository (code repository), Git commit (changeset)
**Plain:** The most widely used tool for keeping track of every change to a project's files, so a team can work together and go back to any earlier version.
**Simple:** A shared notebook with unlimited undo, where everyone's edits are recorded with a name and date.

### main branch (default branch, master)
**Meaning:** The primary branch of a repository, conventionally named main (formerly master), into which finished work is merged. It is usually protected and expected to always build and pass tests.
**Usage:** "Main is red; nobody merge until the broken test is fixed."
**Related:** branch (Git branch), feature branch, branch protection rule (protected branch, branch rule)
**Plain:** The official, up-to-date version of a project that everyone's finished work is added to.
**Simple:** The master copy of a contract that every approved edit is written into.

### merge (git merge)
**Meaning:** Combining the history of one branch into another, either by fast-forwarding or by creating a merge commit with two parents. Overlapping changes to the same lines produce merge conflicts to resolve by hand.
**Usage:** "Merge main into your branch first and fix the conflicts there, not in the pull request."
**Related:** merge conflict (conflict, three-way merge), rebase (git rebase), squash (squash commits, squash merge)
**Plain:** Joining the changes from one separate line of work into another so both sets of changes end up together.
**Simple:** Two people edit different chapters of a shared document, then combine them into one final version.

### pull (git pull)
**Meaning:** A Git command that fetches new commits from a remote and integrates them into the current branch, by merge or by rebase depending on configuration. It equals git fetch followed by merge or rebase.
**Usage:** "Pull before you start so you're not building on yesterday's code."
**Related:** push (git push), git clone (cloning a repository), merge (git merge)
**Plain:** Getting the latest changes that others have shared and adding them to your copy of the project.
**Simple:** Downloading the newest edits to a shared document before you start writing.

### push (git push)
**Meaning:** A Git command that uploads local commits to a branch on a remote repository. It is rejected if the remote has commits you don't have, unless forced, which can overwrite others' work.
**Usage:** "Push your branch and I'll review it this afternoon."
**Related:** pull (git pull), force push, Git repository (code repository)
**Plain:** Sending the changes you saved on your computer up to the shared copy of the project so others can get them.
**Simple:** Uploading your finished pages to the shared folder so the team can see them.

### rebase (git rebase)
**Meaning:** Rewriting a branch by replaying its commits on top of another base commit, producing a linear history without merge commits. Because it creates new commit IDs, shared branches should not be rebased without coordination.
**Usage:** "Rebase onto main before merging so the history stays a straight line."
**Related:** merge (git merge), squash (squash commits, squash merge), force push
**Plain:** Moving your changes so they appear to have started from the newest version of the project, giving a tidy, straight history.
**Simple:** Rewriting your notes as if you had started after reading the latest memo, instead of patching them afterward.

### Git repository (code repository)
**Meaning:** A project's tracked files together with their complete version history, branches and configuration, stored in a .git directory locally and usually mirrored on a hosting server.
**Usage:** "The tools live in their own Git repository so their releases don't block the game."
**Related:** Git, git clone (cloning a repository), version control (VCS, source control)
**Plain:** The storage place for a project's files plus the full record of every change ever made to them.
**Simple:** A library archive that holds the current book and every earlier draft, dated and labelled.

### squash (squash commits, squash merge)
**Meaning:** Combining several commits into a single commit, either interactively before sharing or automatically when merging a pull request. It produces a cleaner history at the cost of losing the intermediate steps.
**Usage:** "Squash merge the pull request; nobody needs the twelve 'fix typo' commits on main."
**Related:** rebase (git rebase), merge (git merge), Git commit (changeset)
**Plain:** Turning many small saved changes into one single change before adding them to the main project.
**Simple:** Rewriting a messy page of crossed-out drafts as one clean final paragraph.

### Git index (staged changes)
**Meaning:** Git's staging area, an intermediate snapshot between the working directory and the next commit. Changes are added to it with git add, letting developers choose exactly which modifications, even individual hunks, go into a commit.
**Usage:** "Only stage the shader fix; leave the debug prints out of the index."
**Related:** Git commit (changeset), diff (unified diff), .gitignore (ignore file)
**Plain:** A holding area where you pick which changes go into your next saved checkpoint, leaving other changes for later.
**Simple:** Placing items on a shop counter before paying: only what's on the counter gets bought.

### version control (VCS, source control)
**Meaning:** A system that records changes to files over time so teams can see history, compare versions, work in parallel on branches and restore earlier states. Git is distributed; Perforce and Subversion are centralised alternatives.
**Usage:** "If it's not in version control, it doesn't exist; check the config file in."
**Related:** Git, Git repository (code repository), branch (Git branch)
**Plain:** A system that keeps a history of every change to a project's files, so people can work together and go back to any earlier version.
**Simple:** A document's full edit history, where you can see who changed what and restore any older copy.

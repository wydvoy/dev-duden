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

### amend (git commit --amend)
**Meaning:** Replacing the most recent commit with a new one that includes staged changes or an edited message. Because it creates a new commit hash, amending a commit that was already pushed requires a force push.
**Usage:** "I forgot a file; I'll amend the commit before opening the PR."
**Related:** Git commit (changeset), force push (git push --force), interactive rebase (git rebase -i), commit message
**Plain:** Fixing your last saved change in version control, for example adding a forgotten file or correcting the message, instead of making a new save.
**Simple:** Like reopening an envelope you just sealed to add a forgotten page before posting it.

### blame (git blame, annotate)
**Meaning:** A version control command that shows, for each line of a file, the commit, author and date that last changed it. It helps find why and when code changed, not who to fault, and can ignore formatting-only commits.
**Usage:** "Run blame on that line to find the commit that added the timeout and read its PR."
**Related:** Git commit (changeset), commit hash (commit SHA, commit ID), bisection (git bisect)
**Plain:** A tool that shows, line by line, which change last touched each part of a file and when, so you can find out why it was written.
**Simple:** Like a shared document's edit history that tells you who last changed each sentence and when.

### commit hash (commit SHA, commit ID)
**Meaning:** The unique identifier of a Git commit, a cryptographic hash (SHA-1, or SHA-256 in repositories that opt in) of its content, parents and metadata. Any change to history produces different hashes, and a short prefix is usually enough to reference a commit.
**Usage:** "Which commit hash is deployed? Paste the first seven characters."
**Related:** Git commit (changeset), Git object model (blob, tree, commit object), HEAD (detached HEAD)
**Plain:** A long, unique code that names one saved change in a project's history. It changes if anything in that change or its past is altered.
**Simple:** Like a fingerprint for a saved version: unique, and different the moment anything about it changes.

### conflict marker
**Meaning:** The lines Git inserts into a file during a merge conflict, <<<<<<<, ======= and >>>>>>>, to separate your version from the incoming version. They must be resolved and removed before committing, and leftover markers break builds.
**Usage:** "The build failed because a conflict marker slipped into the config during the rebase."
**Related:** merge conflict (conflict, three-way merge), merge (git merge), rebase (git rebase)
**Plain:** Special lines placed in a file when two people's changes clash, showing both versions so someone can choose what to keep.
**Simple:** Like a teacher writing both students' answers side by side with arrows, asking you to decide which stays.

### conventional commits
**Meaning:** A commit message convention with a structured prefix such as feat:, fix: or chore:, an optional scope and a breaking-change marker. Tools read it to generate changelogs and determine semantic version bumps automatically.
**Usage:** "Write it as 'fix(auth): handle expired tokens' so the release tool bumps the patch version."
**Related:** commit message, semantic versioning (semver), release notes (changelog, what's new)
**Plain:** A shared rule for writing change notes with a short label at the start, like "fix" or "feat", so tools can sort and summarize them automatically.
**Simple:** Like labelling every receipt "food", "travel" or "rent" so an app can total your spending by category.

### fast-forward merge
**Meaning:** A merge where the target branch has no new commits of its own, so Git simply moves its pointer forward to the source branch's tip without creating a merge commit. It keeps history linear.
**Usage:** "Main hasn't moved since you branched, so it'll be a fast-forward merge."
**Related:** merge (git merge), merge commit, linear history, rebase (git rebase)
**Plain:** Joining two lines of work when one simply continues the other, so the history just moves forward with no extra joining step.
**Simple:** Like catching up on a TV series: no plot to reconcile, you just skip ahead to the latest episode.

### force push (git push --force)
**Meaning:** Pushing local history to a remote branch even when it does not contain the remote's commits, overwriting them. It is needed after rebasing or amending, but on shared branches it can destroy others' work; --force-with-lease is the safer variant.
**Usage:** "I rebased my branch, so I'll force push with lease; nobody else works on it."
**Related:** push (git push), rebase (git rebase), amend (git commit --amend), interactive rebase (git rebase -i)
**Plain:** Making the shared copy of your project match your copy exactly, even if that erases changes others had added there.
**Simple:** Like replacing a shared whiteboard with your own photo of it, wiping anything someone wrote since.

### Git Flow (gitflow branching model)
**Meaning:** A branching model with long-lived main and develop branches plus feature, release and hotfix branches, each with defined merge rules. It suits scheduled, versioned releases but is heavier than trunk-based development for continuous delivery.
**Usage:** "We dropped Git Flow for trunk-based development once we started deploying daily."
**Related:** trunk-based development, release branch, feature branch, hotfix (bugfix release, emergency patch)
**Plain:** A set of rules for organizing parallel lines of work in a project, with separate lines for new features, releases and urgent fixes.
**Simple:** Like a kitchen with separate stations for prep, plating and urgent orders, each passing dishes along in a set order.

### git hooks (pre-commit hook)
**Meaning:** Scripts Git runs automatically at events such as before a commit, before a push or after a merge, stored in .git/hooks or managed by tools. Teams use them to run linters, formatters and tests before code leaves a developer's machine.
**Usage:** "The pre-commit hook runs the formatter, so the CI style check never fails."
**Related:** Linter, Git commit (changeset), CI (continuous integration)
**Plain:** Small scripts that run by themselves at certain moments, like just before you save a change, to check or tidy your work.
**Simple:** Like a spell checker that pops up automatically before an email is sent.

### HEAD (detached HEAD)
**Meaning:** Git's pointer to the currently checked-out commit, normally via a branch name. In detached HEAD state it points directly at a commit, so new commits belong to no branch and can be lost unless a branch is created.
**Usage:** "You're in detached HEAD after checking out the tag; create a branch before committing."
**Related:** branch (Git branch), commit hash (commit SHA, commit ID), working tree (working directory)
**Plain:** A marker showing which saved version of the project you are currently looking at. If it isn't attached to a named line of work, new changes can get lost.
**Simple:** Like a bookmark: normally it follows the chapter you're reading; loose in the book, it's easy to lose your place.

### interactive rebase (git rebase -i)
**Meaning:** A rebase mode that opens a list of commits so you can reorder, edit, reword, squash, fix up or drop them before replaying them. It is used to clean up local history before review or merge.
**Usage:** "Do an interactive rebase to squash the 'fix typo' commits before I review."
**Related:** rebase (git rebase), squash (squash commits, squash merge), amend (git commit --amend), force push (git push --force)
**Plain:** A way to tidy up your recent saved changes by reordering, combining, editing or removing them before sharing.
**Simple:** Like editing a photo album before showing it: reorder pages, merge duplicates and remove blurry shots.

### merge commit
**Meaning:** A commit with two or more parents that records the joining of branches. It preserves the full branch history and when integration happened, unlike a fast-forward or squash merge.
**Usage:** "Keep the merge commit so we can revert the whole feature in one step."
**Related:** merge (git merge), fast-forward merge, squash (squash commits, squash merge), linear history
**Plain:** A special saved change that marks the point where two lines of work were joined together.
**Simple:** Like the spot on a map where two rivers meet and flow on as one.

### release branch
**Meaning:** A branch cut from the main line to stabilize a specific release: only fixes go in, while new features continue on main. Patches made there are tagged as releases and merged or cherry-picked back.
**Usage:** "The 4.2 release branch is frozen; cherry-pick only the crash fix into it."
**Related:** Git Flow (gitflow branching model), Cherry-Pick (Release Branching), hotfix (bugfix release, emergency patch), feature branch
**Plain:** A separate copy of the project made to prepare one version for release, where only fixes are allowed while new work continues elsewhere.
**Simple:** Like setting aside a finished cake for decorating while the kitchen keeps baking the next one.

### reset (git reset, soft vs hard reset)
**Meaning:** A Git command that moves the current branch to another commit. --soft keeps changes staged, --mixed unstages them, and --hard discards them from the working tree too, which can lose uncommitted work.
**Usage:** "Do a soft reset to undo the last commit but keep the changes staged."
**Related:** git revert (revert commit), Git index (staged changes), working tree (working directory), HEAD (detached HEAD)
**Plain:** A command that moves your project back to an earlier saved point. Gentle versions keep your recent edits; the harsh version throws them away.
**Simple:** Like rewinding a recording: you can keep the cut-out bits on the side or delete them for good.

### git revert (revert commit)
**Meaning:** Creating a new commit that applies the inverse of an earlier commit, undoing its changes without rewriting history. It is the safe way to undo something already pushed to a shared branch.
**Usage:** "Don't force push main; revert the bad commit so history stays intact."
**Related:** reset (git reset, soft vs hard reset), rollback (deploy rollback, revert), Git commit (changeset)
**Plain:** Undoing an earlier change by adding a new change that cancels it out, so the history still shows both.
**Simple:** Like a bank posting a refund rather than erasing the original charge from your statement.

### stash (git stash)
**Meaning:** Temporarily saving uncommitted changes onto a stack and restoring a clean working tree, so you can switch tasks or branches. Later git stash pop reapplies them.
**Usage:** "Stash your changes, pull the hotfix branch, then pop them back."
**Related:** working tree (working directory), Git index (staged changes), branch (Git branch)
**Plain:** Setting aside unfinished work for a moment so you can do something else, then bringing it back later.
**Simple:** Like sweeping a half-done puzzle into a box to clear the table for dinner, then tipping it back out.

### submodule (git submodule)
**Meaning:** A Git repository embedded inside another at a pinned commit, recorded by path and URL. It keeps external code versioned separately, but contributors must initialize and update submodules explicitly, which often causes confusion.
**Usage:** "After cloning, run git submodule update --init or the vendored library folder will be empty."
**Related:** Git repository (code repository), Monorepo, commit hash (commit SHA, commit ID)
**Plain:** A separate project placed inside your project and locked to one specific version of it.
**Simple:** Like a book that includes another author's chapter, always the exact edition you chose, until you swap it on purpose.

### upstream branch (tracking branch)
**Meaning:** The remote branch that a local branch is linked to, so git pull, git push and status commands know where to sync and can report ahead and behind counts. It is set with git push -u or --set-upstream.
**Usage:** "Push with -u the first time so the branch tracks its upstream."
**Related:** push (git push), pull (git pull), branch (Git branch)
**Plain:** The shared online copy of a line of work that your local copy is linked to, so your tools know where to send and fetch changes.
**Simple:** Like pairing your phone's notes with one cloud folder so it always knows where to sync.

### working tree (working directory)
**Meaning:** The checked-out files on disk that you actually edit, as distinct from the repository's history and the staging index. Git compares them to the index to report modified and untracked files.
**Usage:** "Your working tree is dirty, so commit or stash before switching branches."
**Related:** Git index (staged changes), Git repository (code repository), stash (git stash)
**Plain:** The actual files you see and edit on your computer, as opposed to the saved history of the project.
**Simple:** Like the papers spread on your desk, as opposed to the filed copies in the cabinet.

### Git object model (blob, tree, commit object)
**Meaning:** Git stores history as content-addressed objects: blobs hold file contents, trees map names to blobs and subtrees, commits point to a tree plus parent commits, and tags name objects. Identical content is stored once, keyed by its hash.
**Usage:** "Renames are cheap because the blob is the same; only the tree object changes."
**Related:** commit hash (commit SHA, commit ID), Git commit (changeset), Content hash
**Plain:** The way Git stores a project internally: file contents, folder listings and saved versions are each kept as pieces named by a fingerprint of their content.
**Simple:** Like a library storing each unique page once, with indexes listing which pages make each book edition.

### hunk (diff hunk)
**Meaning:** A contiguous block of changed lines in a diff, with surrounding context and a header like @@ -10,4 +10,6 @@ giving line positions. Tools let you stage, review or revert individual hunks.
**Usage:** "Stage only the second hunk; the first one is debug logging."
**Related:** diff (unified diff), Git index (staged changes), diff algorithm (Myers diff)
**Plain:** One block of changed lines when comparing two versions of a file, shown with a few unchanged lines around it for context.
**Simple:** Like a single highlighted paragraph in a marked-up essay, among other paragraphs left untouched.

### linear history
**Meaning:** A commit history that forms a single straight line with no merge commits, kept by rebasing or squash-merging. It makes logs, bisecting and reverting easier at the cost of hiding when branches were integrated.
**Usage:** "The repo enforces linear history, so rebase onto main before merging."
**Related:** rebase (git rebase), squash (squash commits, squash merge), merge commit, fast-forward merge
**Plain:** A project history that reads as one straight line of changes, with no side branches joining in.
**Simple:** Like a diary with one entry per day in order, rather than several notebooks stitched together.

### reflog (reference log)
**Meaning:** Git's local, per-repository record of every position HEAD and each branch tip has pointed to, including after resets, rebases and amends. It lets you find and restore commits that no branch references any more, until they expire.
**Usage:** "Don't panic about the bad reset; grab the old commit hash from the reflog and branch off it."
**Related:** commit, rebase (git rebase), branch (Git branch), git reset
**Plain:** A private history Git keeps of where your work pointed over time. It lets you recover work that seems lost after an undo or rewrite.
**Simple:** Like a browser's history: even after you close a tab, you can still find the page you visited earlier.

### shallow clone (git clone --depth)
**Meaning:** A Git clone that downloads only the most recent commits up to a given depth instead of the full history. It makes CI checkouts of large repositories much faster, but history-dependent commands like blame or bisect see only part of it.
**Usage:** "Use a shallow clone in the pipeline; the build doesn't need ten years of history."
**Related:** clone, sparse checkout, partial clone, CI pipeline
**Plain:** Copying a project's code with only its latest changes instead of its whole history. It is faster and smaller, but older history is missing.
**Simple:** Taking home only this week's newspapers instead of the library's entire archive.

### signed commit (GPG-signed commit, SSH-signed commit)
**Meaning:** A commit carrying a cryptographic signature made with the author's GPG, SSH or X.509 key, which hosts and tools can verify. It proves the commit came from the key holder and was not altered, since the author field alone is trivially forged.
**Usage:** "Branch protection now requires signed commits, so set up your SSH signing key before pushing."
**Related:** commit, branch protection rule (protected branch, branch rule), code signing, public-key cryptography
**Plain:** A saved code change stamped with a digital signature that proves who made it and that nobody changed it afterwards.
**Simple:** A letter sealed with your personal wax stamp: anyone can check the seal is yours and unbroken.

### sparse checkout (git sparse-checkout)
**Meaning:** A Git feature that populates the working tree with only selected directories or paths while the repository still tracks everything. It keeps checkouts of large monorepos small and fast, often combined with partial or shallow clones.
**Usage:** "Set up a sparse checkout of just the payments service; the full monorepo takes forever to check out."
**Related:** shallow clone (git clone --depth), monorepo, working tree, partial clone
**Plain:** Getting only the folders you need from a huge shared code project, instead of every file in it.
**Simple:** Borrowing just the two chapters you need from a giant encyclopedia set instead of carrying home all thirty volumes.

### Git tag (annotated tag, release tag)
**Meaning:** A named pointer to one specific commit that, unlike a branch, is not meant to move. Annotated tags store author, date and message and are typically used for releases; tags must be pushed explicitly.
**Usage:** "Push the Git tag v2.3.0 and the release pipeline starts."
**Related:** Git commit, release, semantic versioning, branch
**Plain:** A permanent label on one exact version of a project.
**Simple:** A sticky flag on the page of a diary where something important happened.

### Git remote (origin, upstream)
**Meaning:** A named reference to another copy of the repository, usually on a server. By convention, origin is the one you cloned from, and upstream the original project of a fork.
**Usage:** "Add the main project as a second Git remote called upstream."
**Related:** git clone, repository fork, git fetch, push
**Plain:** A saved address of another copy of your project.
**Simple:** A contact in your phone: you tap "Mum" instead of dialling the number.

### git fetch
**Meaning:** Downloading new commits and branches from a remote without changing your own branches or files. Pull does the same and then integrates the result, so fetching first lets you look before merging.
**Usage:** "Run git fetch and compare with origin/main before you rebase."
**Related:** pull, Git remote, upstream branch, merge
**Plain:** Getting the latest changes to look at, without applying them yet.
**Simple:** Collecting the post from the box without opening it.

### git log (commit history)
**Meaning:** The command that lists commits with author, date and message, with options to filter by file, author, text or range. It is the quickest way to find out when and why something changed.
**Usage:** "Use git log on that file, the timeout was raised last March for a reason."
**Related:** blame, commit message, commit hash, bisection
**Plain:** A list of everything that was changed in a project, by whom and when.
**Simple:** A ship's logbook.

### Git merge vs rebase
**Meaning:** Merge combines two branches and keeps their history, often adding a merge commit. Rebase replays your commits on top of another branch, creating new commits and a linear history. Avoid rebasing commits others already use.
**Usage:** "Rebase your local branch onto main, but merge the shared one."
**Related:** merge commit, branch, merge conflict, force push
**Plain:** Two ways to bring changes together in Git: join both timelines, or move your changes to the end of the other one.
**Simple:** Two diaries stapled together with a joining page, versus rewriting your entries so they follow your friend's.

### remote vs local repository
**Meaning:** The local repository is the full copy with history on your machine. A remote is another copy, usually on a server such as GitHub, that you fetch from and push to.
**Usage:** "It's committed locally but not pushed, so the remote doesn't have it."
**Related:** push, fetch, clone, origin
**Plain:** One copy of the project lives on your computer, another is shared online. Changes move between them only when you send or fetch them.
**Simple:** Your own notebook and the shared one in the office. Writing in yours doesn't change theirs until you copy it over.

### pull request template
**Meaning:** A file in the repository whose text prefills the description of new pull requests on hosts such as GitHub, prompting authors for things like the purpose, testing done and related issue.
**Usage:** "Add a 'how to test' section to the pull request template."
**Related:** pull request, code review, checklist, CONTRIBUTING file
**Plain:** A ready-made form that appears when you propose a change, so you don't forget to explain it.
**Simple:** A repair slip at a bike shop with lines for what's wrong, what was done and what to check.

### already tracked file (.gitignore not working)
**Meaning:** .gitignore only affects untracked files, so a file that was committed earlier keeps showing changes. Remove it from the index with git rm --cached and commit. The old versions stay in history.
**Usage:** "It's in .gitignore but still shows up because it's already tracked."
**Related:** .gitignore, staging area, git rm, leaked secret in Git
**Plain:** Telling Git to ignore a file doesn't work if Git is already following it. You first have to tell it to stop.
**Simple:** Adding someone to the "don't invite" list doesn't remove them from the party they're already at.

### Git LFS (Large File Storage)
**Meaning:** A Git extension that stores large files separately and keeps small pointer files in the repository, so clones stay manageable. Collaborators need LFS installed, and hosts may limit storage and bandwidth.
**Usage:** "Track the video files with Git LFS before you commit them."
**Related:** repository, clone, binary file, .gitattributes
**Plain:** An add-on that keeps very big files outside the normal project history and leaves a small ticket in their place.
**Simple:** A coat check: the bulky coat goes in the back room and you carry only the ticket.

### push rejected (non-fast-forward)
**Meaning:** Git refuses a push because the remote branch has commits your branch doesn't contain. Fetch and then merge or rebase before pushing again. Force pushing would discard others' work.
**Usage:** "Push got rejected, pull with rebase first and don't force it."
**Related:** fetch, rebase, force push, remote-tracking branch
**Plain:** The shared copy has newer changes than yours, so you must get them before you can send yours.
**Simple:** You can't add page ten to the shared story if someone already wrote a page ten you haven't read.

### merge base (common ancestor)
**Meaning:** The most recent commit that two branches both descend from. Git uses it as the starting point of a three-way merge to work out what each side changed.
**Usage:** "The diff is huge because the merge base is months old."
**Related:** three-way merge, branch, rebase, merge conflict
**Plain:** The last moment in history where two versions of the project were the same.
**Simple:** Two cooks changed the same family recipe. The original card they both started from shows who changed what.

### atomic commit
**Meaning:** A commit containing one complete, self-contained change that doesn't break the build. It is easier to review, revert and find with bisect.
**Usage:** "Split that into atomic commits, the rename and the fix are separate things."
**Related:** commit message, git bisect, revert, staging area
**Plain:** Each saved step holds one whole change and nothing unrelated.
**Simple:** One receipt per purchase, so you can return the shoes without touching the groceries.

### Git history rewrite (filter-repo)
**Meaning:** Changing past commits, for example to remove a large file or secret, with tools such as git filter-repo. Commit IDs change, so the result must be force pushed and collaborators need fresh clones or careful cleanup.
**Usage:** "Warn everyone before the history rewrite, their old clones could bring the file back."
**Related:** force push, leaked secret in Git, commit hash, clone
**Plain:** Editing the project's past. Everyone else's copy then no longer matches and has to be updated.
**Simple:** Reprinting a book without one chapter: all later page numbers shift, and old copies still exist.

### Mercurial and Subversion (SVN, hg)
**Meaning:** Two version control systems besides Git. Mercurial, with the command hg, is distributed like Git. Subversion, or SVN, is centralized, with history kept on one server.
**Usage:** "That old project is still in SVN, we'll migrate it to Git later."
**Related:** version control, Git, centralized version control, repository
**Plain:** Other tools that, like Git, keep track of changes to files over time.
**Simple:** Different brands of logbook: they record the same kind of history, each with its own rules.

### centralized vs distributed version control
**Meaning:** In centralized systems the full history lives on one server and clients check out working copies. In distributed ones every clone normally holds the history, so you can commit and browse offline.
**Usage:** "Git is distributed, so you can still commit on the train."
**Related:** Git, Subversion, clone, remote repository
**Plain:** Either one central place keeps the whole history, or everyone has their own complete copy.
**Simple:** One reference book at a library desk versus every student owning the whole book.

### git restore and git switch
**Meaning:** Two Git commands that split up jobs of git checkout: git switch changes branches, and git restore brings files back from the index or a commit. Restoring a file can discard uncommitted changes for good.
**Usage:** "Use git switch for the branch and git restore only if you want to lose those edits."
**Related:** git checkout, branch, staging area, working tree
**Plain:** One command moves you to another line of work, the other puts files back to an earlier state.
**Simple:** Switching is moving to another desk. Restoring is throwing away today's scribbles and taking a clean copy.

### git add (staging, git add -p)
**Meaning:** Puts changes into the staging area, which defines the next commit. With -p you review and pick individual chunks of a file.
**Usage:** "Use git add -p so the debug line doesn't slip into the commit."
**Related:** staging area, git commit, git status, atomic commit
**Plain:** You choose which changes go into the next saved step.
**Simple:** Picking photos for an album page: the others stay in the box until you choose them for a later page.

### git status
**Meaning:** Shows the current branch and which files are staged, modified or untracked, with hints about what to do next. It changes none of your files.
**Usage:** "Run git status before you commit, you may have forgotten a new file."
**Related:** git add, git diff, working tree, staging area
**Plain:** A summary of what has changed since your last saved step.
**Simple:** Glancing at the kitchen counter to see what's ready, what's half done and what's new.

### git diff
**Meaning:** Shows line-by-line changes. Without arguments it compares the working tree with the staging area, and with --staged it shows what will be committed. It can also compare commits and branches.
**Usage:** "Check git diff --staged before committing."
**Related:** git status, git add, patch, code review
**Plain:** It shows exactly which lines were added or removed.
**Simple:** Tracked edits in a text document, showing what was crossed out and what was written in.

### origin/main vs main (remote-tracking branch)
**Meaning:** main is your local branch. origin/main is your local record of where main was on the remote when you last contacted it, for example by fetching. It doesn't update by itself.
**Usage:** "Fetch first, your origin/main is a week old."
**Related:** fetch, remote repository, upstream branch, pull
**Plain:** One is your own version, the other is your last snapshot of the shared version.
**Simple:** Your draft timetable versus a photo you took of the noticeboard. The board may have changed since.

### long-lived branch
**Meaning:** A branch that stays separate from main for a long time. It drifts further away, which leads to large conflicts and late surprises. Small, frequent merges or feature flags reduce the problem.
**Usage:** "That long-lived branch is going to be painful to merge."
**Related:** trunk-based development, merge conflict, feature flag, rebase
**Plain:** A separate line of work that goes on so long it becomes hard to join back.
**Simple:** Two roads that split: the longer you drive, the farther the detour to get back together.

### merge strategy (ours, theirs)
**Meaning:** Settings that tell Git how to merge or resolve conflicts. -X ours or -X theirs pick one side only for conflicting parts, while the ours strategy ignores the other branch's changes entirely. During a rebase the two sides appear swapped.
**Usage:** "Don't just take theirs, you'd silently drop your own fix."
**Related:** merge conflict, rebase, merge base, three-way merge
**Plain:** A rule for whose version wins when two changes clash.
**Simple:** Two people editing one invitation agree in advance: where our wording differs, yours counts.

### .git folder
**Meaning:** The hidden directory at the root of a repository that holds its objects, branches, configuration and history. Deleting it removes the local history, and exposing it on a web server can leak source code.
**Usage:** "Make sure the deployment doesn't publish the .git folder."
**Related:** repository, clone, git config, commit
**Plain:** The hidden folder where Git keeps everything it remembers about the project.
**Simple:** The black box of a project: you rarely open it, but the whole flight record is inside.

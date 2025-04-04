<h1>
  <span class="headline">Intro to Git and GitHub</span>
  <span class="subhead">Git Advanced Operations</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to create and manage branches, navigate commit history using git log, and perform checkouts.

## Viewing Commit History with `git log`

The `git log` command allows you to view the commit history of your repository. It displays a list of commits in reverse chronological order (newest first).

### Basic Usage

```
git log
```

This will display detailed information about each commit, including:
- Commit hash (a unique identifier)
- Author name and email
- Date and time of the commit
- Commit message

### Limiting the Number of Commits

To view only the most recent commits, you can limit the output:

```
git log -n 3    # Shows only the last 3 commits
git log -n 5    # Shows only the last 5 commits
git log -n 10   # Shows only the last 10 commits
```

This is especially useful when your project has a large commit history.

## Understanding Git Branches

Branches are one of Git's most powerful features. Think of branches as separate versions or paths of your project that can be developed independently.

### Why We Need Branches

Branches allow you to:
- Work on new features without affecting the main codebase
- Experiment with changes in a safe, isolated environment
- Collaborate with others without stepping on each other's work
- Keep your main branch (often called `main` or `master`) stable and ready for deployment

In real-world projects, it's common to have multiple branches for different purposes, such as feature development, bug fixes, and experiments.

### Creating a Branch

To create a new branch, use the following command:

```
git branch branch-name
```

This creates a new branch, but doesn't switch to it. To create a new branch AND switch to it in one command:

```
git checkout -b branch-name
```

The new branch will be based on your current branch at the point where you create it.

Example:
```
git checkout -b feature-test
```

This creates a new branch called "feature-test" and switches to it, allowing you to start working on your login feature without affecting other parts of the project.

## Pushing from a New Branch

After creating a new branch and making commits, you'll likely want to share your branch with others by pushing it to GitHub or another remote repository.

### The "Set Upstream" Error

When you try to push a new branch for the first time using:

```
git push
```

You might encounter an error like this:

```
fatal: The current branch feature-test has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin feature-test
```

### What Does This Mean?

This isn't actually an error, but Git telling you something important:

- Your new branch exists only on your local machine
- Git doesn't know which remote branch to connect it to
- You need to establish this connection by setting an "upstream" branch

An "upstream" branch is simply the remote branch that your local branch tracks and synchronizes with.

### How to Fix It

You can follow Git's suggestion:

```
git push --set-upstream origin feature-test
```

Or use the shorter version:

```
git push -u origin feature-test
```

Where:
- `origin` is the name of the remote repository (typically GitHub)
- `feature-test` is the name of your branch

After running this command once, future pushes from this branch can simply use `git push` without any additional parameters.

## Merging Your Branch with Pull Requests on GitHub

Once you've completed work on your branch and pushed it to GitHub, the next step is to merge it into the main branch. The professional way to do this is by creating a Pull Request (PR).

### What is a Pull Request?

A Pull Request is a GitHub feature that:
- Shows the changes you're proposing to make to the main branch
- Allows team members to review your code
- Provides a place for discussion about the changes
- Helps maintain code quality through review

### Creating a Pull Request

1. **Push your branch to GitHub** (if you haven't already):
   ```
   git push -u origin your-branch-name
   ```

2. **Go to your repository on GitHub** in your web browser

3. **Look for the notification banner** that appears at the top of the repository page
   - It will say something like "your-branch-name had recent pushes X minutes ago"
   - Click the green "Compare & pull request" button

4. **If you don't see the banner**, you can:
   - Click on the "Pull requests" tab
   - Click the green "New pull request" button
   - Select your branch from the dropdown menu to compare with main/master

5. **Add information to your pull request**:
   - Write a clear title that explains the change
   - Add a description with details about what you did and why
   - GitHub will show you the changes (diff) below

6. **Create the pull request** by clicking the green "Create pull request" button

### Getting Your PR Merged

After creating your PR:

1. **Wait for reviews** - Team members can comment, suggest changes, or approve
2. **Make changes if needed** - If reviewers request changes, you can:
   - Make more commits to your branch
   - Push the changes to GitHub
   - The PR will update automatically

3. **Merge the pull request** - Once approved, you or a team member can merge by:
   - Clicking the green "Merge pull request" button
   - Selecting the merge type (usually "Merge pull request")
   - Confirming the merge

4. **Delete the branch** (optional) - After merging, GitHub offers to delete the remote branch

### Why Use Pull Requests?

Pull requests are better than direct merges because they:
- Create a record of who made what changes and why
- Allow for team review before adding code to the main branch
- Help catch bugs and issues before they affect the main codebase
- Document the development process for future reference



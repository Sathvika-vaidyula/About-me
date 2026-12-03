# About-me

# Week 1 – Git and GitHub Learning Assignment

This README documents my hands-on learning and practical work with Git and GitHub during Week 1. I used my personal `about-me` webpage to understand how repositories, branches, commits, pushes, pull requests, code reviews, merges, and GitHub Issues work in a development workflow.

**Repository:** [about-me](https://github.com/Sathvika-vaidyula/about-me)

---

## Day 1 – Git and GitHub Fundamentals

**Date:** December 2, 2026

### 1. Creating a GitHub Repository

A GitHub repository is an online location where I can store project files, track changes, and collaborate with others.

**What I did:**
- Signed in to GitHub and selected **New Repository**.
- Created a public repository named `about-me`.
- Selected **Add a README file**.
- Created the repository.

**What I observed:** The `about-me` repository was successfully created on GitHub with a `README.md` file.

### 2. Cloning a Repository

Cloning means creating a local copy of an existing remote GitHub repository on my computer. It allows me to work locally while maintaining a connection with the remote repository.

**What I did:**
- Opened VS Code and selected **Clone Repository**.
- Entered my repository URL: `https://github.com/Sathvika-vaidyula/about-me`.
- Selected a local folder and opened the cloned repository in VS Code.

**What I observed:** The repository was successfully cloned to my laptop, and I could access its files through VS Code.

### 3. Creating Project Files

HTML is used to structure webpage content, while CSS is used to style it with colours, layouts, fonts, and other visual properties.

I created the following files and folders for my personal About Me webpage:

```text
about-me/
├── images/
│   └── profile.jpeg
├── index.html
├── style.css
└── README.md
```

- `index.html` – Added my personal introduction and webpage structure.
- `style.css` – Added styling for the webpage.
- `images/` – Stored my profile photograph.
- `profile.jpeg` – My profile photograph.

I created the files using the VS Code Explorer, wrote my introduction in `index.html`, added styling in `style.css`, and linked the CSS file to the HTML file.

**What I observed:** I could open the HTML file in a browser and view my introduction with the applied CSS styling and profile photograph.

### 4. Checking Git Status

`git status` checks the current state of the working directory and staging area. It helps identify the current branch, untracked files, modified files, and staged changes.

**Command:**

```bash
git status
```

**What I observed:**
- `On branch main` showed that I was working on the `main` branch.
- `.vscode/`, `images/`, `index.html`, and `style.css` appeared as untracked.
- No modified files were displayed because these were newly created files.
- No files were staged.
- Git reported that nothing was added to commit, but untracked files were present.

This helped me understand the difference between untracked, modified, and staged files.

### 5. Adding Files to the Staging Area

`git add` moves new or modified files into the staging area and prepares them for the next commit.

Initially, I mistakenly entered:

```bash
git ad .
```

Git displayed an error because `ad` is not a valid Git command. I corrected it using:

```bash
git add .
```

**What I observed:** The command executed successfully and staged the new project files and folders.

### 6. Creating a Commit

A commit records a snapshot of the changes staged in Git. Its message describes the changes for future reference.

**Command:**

```bash
git commit -m "my first push"
```

**What I observed:**
- `main` represented the branch where I created the commit.
- `a3c53bd` was the shortened commit ID.
- `my first push` was the commit message.
- Four files were included in the commit.
- 304 lines were inserted across those files.

This confirmed that my first commit was successfully created in my local repository.

### 7. Pushing Changes to GitHub

`git push` uploads local commits to a remote repository on GitHub.

**Command:**

```bash
git push -u origin main
```

**What I observed:**
- Git successfully transferred my committed changes to GitHub.
- `origin` referred to my remote GitHub repository.
- `main` was the destination branch.
- The remote `main` branch was updated from `09af54d` to `a3c53bd`.
- My local `main` branch was configured to track `origin/main`.

**Day 1 – Final Observation:** I created my personal About Me webpage, cloned my GitHub repository using VS Code, created HTML and CSS files, added my profile photograph, staged my changes, created my first commit, and pushed the changes to the remote `main` branch.

---

## Day 2 – Branches and Pull Requests

**Date:** December 2, 2026

### 1. Checking the Current Branch

`git branch` displays the local branches and helps identify the branch I am currently working on.

**Command:**

```bash
git branch
```

**What I did:** I checked my current branch before starting Day 2 to make sure I was working from `main` and that my previous changes had been pushed.

### 2. Checking the Working Directory

`git status` checks the current state of the working directory and staging area.

**Command:**

```bash
git status
```

**What I did:** I checked whether my `main` branch had any pending changes before creating a new branch.

### 3. Creating a New Branch

A branch is an independent line of development. It allows me to work on a feature or improvement without directly changing the `main` branch.

I needed to add a **My Skills** section to my webpage. I created a separate branch for this work.

**Command:**

```bash
git branch add-skills
```

**What I observed:** Git successfully created the local branch named `add-skills`.

### 4. Switching to Another Branch

`git switch` moves from one branch to another.

**Command:**

```bash
git switch add-skills
```

**What I observed:** I switched from `main` to `add-skills` to start working on the new section.

### 5. Adding the My Skills Section

I modified `index.html` to add a **My Skills** section containing:

- Python
- HTML and CSS
- JavaScript
- AWS
- Docker
- Kubernetes
- Git and GitHub

I also modified `style.css` to display the skills as pill-shaped labels with background colours, rounded corners, spacing, and hover effects.

**Files modified:**
- `index.html` – Added the My Skills section.
- `style.css` – Added styling for the skills section.

**What I observed:** The new section was displayed on my webpage with the CSS styling. These changes were made on the `add-skills` branch.

### 6. Checking Modified Files

After making the changes, I checked the repository status.

**Command:**

```bash
git status
```

**What I observed:**
- I was working on `add-skills`.
- Git detected modifications in `index.html` and `style.css`.
- The changes were not yet staged.

### 7. Staging Modified Files

`git add` stages new or modified files for the next commit.

**Command:**

```bash
git add .
git status
```

**What I observed:** The command executed successfully, and I checked the status again to verify the staged changes.

### 8. Creating a Commit

**Command:**

```bash
git commit -m "Add skills section with styling"
```

**What I observed:**
- `add-skills` was the branch where I created the commit.
- `090c6bd` was the shortened commit ID.
- `Add skills section with styling` was the commit message.
- Two files were included.
- 50 lines were inserted.

This saved the skills section changes in my local `add-skills` branch.

### 9. Pushing the Branch to GitHub

**Command:**

```bash
git push -u origin add-skills
```

**What I observed:**
- Git uploaded my local `add-skills` branch to GitHub.
- A new remote branch was created.
- My local branch was configured to track `origin/add-skills`.
- Git provided a link to create a Pull Request.

### 10. Creating a Pull Request

A Pull Request (PR) is a request to merge changes from one branch into another. It allows changes to be reviewed before they are merged.

**What I did on GitHub:**
1. Opened the `about-me` repository.
2. Clicked **Compare & pull request**.
3. Selected `main` as the base branch.
4. Selected `add-skills` as the compare branch.
5. Entered the title **Add skills section with styling**.
6. Added a description explaining the HTML and CSS changes.
7. Clicked **Create pull request**.

**What I observed:**
- GitHub created Pull Request **#1**.
- Base branch: `main`.
- Compare branch: `add-skills`.
- Status: Open.
- Files changed: 2.
- Commit: `090c6bd`.
- GitHub showed that there were no conflicts and the changes could be merged automatically.

### 11. Exploring the Files Changed Tab

The **Files changed** tab in a Pull Request displays the differences between the base branch and the compare branch.

**What I did:** I opened Pull Request #1 and selected the **Files changed** tab.

**What I observed:**
- `index.html` displayed the newly added My Skills section.
- `style.css` displayed the new styling.
- Added lines were highlighted in green.

This helped me understand how reviewers can inspect exact code changes before merging.

### 12. Switching Back to Main

**Command:**

```bash
git switch main
```

**What I observed:** I opened my webpage while on `main` and found that the My Skills section was missing.

This happened because the changes were committed and pushed to the separate `add-skills` branch. They had not yet been merged into `main`.

**Day 2 – Final Observation:** I learned how to create and manage branches, switch between branches, stage modified files, create commits, and push a separate branch to GitHub. I also created Pull Request #1, explored the Files changed tab, and verified that `main` still displayed the old webpage before merging.

---

## Day 3 – Pull Request Review and Merge

**Date:** December 3, 2026

### 1. Reviewing a Pull Request

Code review is the process of examining code changes before merging them into the main branch. It helps identify improvements and maintain code quality.

After creating Pull Request #1, I reviewed my My Skills section and suggested organizing the skills into categories.

**What I did on GitHub:**
1. Opened my repository and navigated to **Pull Requests**.
2. Opened Pull Request #1 – Add skills section with styling.
3. Selected the **Files changed** tab.
4. Selected a line in the newly added section.
5. Added a review comment and submitted it using **Submit review**.

**Review comment:**

> The skills section looks good. One improvement would be to organize the skills into categories such as Programming Languages, Cloud Technologies, and DevOps Tools to make the section easier to read.

**What I observed:** My review comment was successfully submitted and displayed in the Pull Request.

### 2. Switching to the add-skills Branch

I needed to implement the suggested improvement, so I switched to the branch where I had originally added the skills section.

**Command:**

```bash
git switch add-skills
```

**What I observed:** Git switched my working branch to `add-skills`.

### 3. Improving the My Skills Section

I modified `index.html` and organized the skills into three categories:

**Programming Languages**
- Python
- JavaScript

**Cloud Technologies**
- AWS

**DevOps Tools**
- Docker
- Kubernetes
- Git and GitHub

I also updated `style.css` to maintain the styling of the newly organized section.

### 4. Checking Git Status

**Command:**

```bash
git status
```

**What I observed:**
- I was working on `add-skills`.
- My local branch was up to date with `origin/add-skills`.
- Git detected modifications in `index.html` and `style.css`.
- The changes were not yet staged.

### 5. Staging Modified Files

**Command:**

```bash
git add .
```

**What I observed:** Both `index.html` and `style.css` were staged and prepared for the next commit.

### 6. Creating a Second Commit

**Command:**

```bash
git commit -m "oragnize skills into categories"
```

**What I observed:**
- `add-skills` was the branch where I created the commit.
- `3c145ab` was the shortened commit ID.
- `oragnize skills into categories` was the commit message.
- Two files were included.
- 55 lines were inserted and 2 lines were deleted.

This confirmed that my second commit was successfully created in the local `add-skills` branch.

### 7. Pushing the Second Commit

**Command:**

```bash
git push
```

**What I observed:**
- `090c6bd` was the previous commit.
- `3c145ab` was the newly pushed commit.
- `add-skills -> add-skills` indicated that my local branch was pushed to its remote branch.
- Git successfully uploaded my second commit to GitHub.

### 8. Verifying Local and Remote Branches

`git branch -vv` displays local branches with their latest commit information and remote tracking branches.

**Command:**

```bash
git branch -vv
```

**What I observed:**
- `add-skills` was my current local branch.
- `3c145ab` was its latest commit.
- `[origin/add-skills]` showed the remote branch it tracked.
- `main` was still pointing to its previous commit, `1231c88`.
- `[origin/main]` showed that the local `main` branch tracked the remote `main` branch.

### 9. Checking Commit History

`git log` displays the commit history of a repository.

**Command:**

```bash
git log --oneline --all --decorate
```

**What I observed:**
- `3c145ab` was the latest commit on `add-skills`.
- `090c6bd` was the previous commit containing the initial skills section and styling.
- `1231c88` was the latest commit on `main` before merging.
- `40ec1a0` was the initial commit.
- `HEAD` indicated the branch I was currently working on.

This helped me understand how Git maintains commit history across branches.

### 10. Updating the Existing Pull Request

After pushing the second commit, I opened the existing Pull Request #1 and checked its commit history and **Files changed** tab.

**What I observed:**
- GitHub automatically updated the existing Pull Request with the newly pushed commit.
- The Pull Request contained two commits:
  - `090c6bd` – Add skills section with styling.
  - `3c145ab` – Organize skills into categories.
- GitHub showed that `add-skills` was two commits ahead of `main`.

I learned that pushing additional commits to the same source branch automatically updates its existing Pull Request. I did not need to create another Pull Request.

### 11. Merging the Pull Request

`git merge` combines changes from one branch into another branch.

After reviewing the updated Pull Request, I merged `add-skills` into `main` using GitHub.

**What I did:**
1. Opened Pull Request #1.
2. Reviewed the updated changes.
3. Clicked **Merge pull request**.
4. Confirmed the merge.

**What I observed:** GitHub successfully merged the Pull Request, and the changes from `add-skills` became part of the remote `main` branch.

### 12. Switching Back to Main

**Command:**

```bash
git switch main
```

**What I observed:** I successfully switched from `add-skills` to my local `main` branch.

### 13. Pulling the Latest Changes

`git pull` fetches the latest changes from a remote repository and integrates them into the current local branch.

**Command:**

```bash
git pull
```

**What I observed:**
- Git fetched the latest changes from the remote repository.
- The remote `main` branch was updated from `1231c88` to `c4a45ec`.
- My local `main` branch was updated successfully.
- Git performed a fast-forward update.
- `index.html` and `style.css` were updated.
- A total of 103 lines were inserted across the two files.

### 14. Verifying the Final Webpage

After running `git pull`, I opened `index.html` in the browser.

**What I observed:** My webpage displayed the updated My Skills section with three categories:
- Programming Languages
- Cloud Technologies
- DevOps Tools

This confirmed that the changes from `add-skills` were merged into `main` and updated in my local repository.

**Day 3 – Final Observation:** I learned how to review code, add review comments, and improve a feature based on feedback. I updated the My Skills section, created and pushed a second commit, and verified that the existing Pull Request updated automatically. Finally, I merged Pull Request #1, switched to my local `main` branch, ran `git pull`, and verified the merged changes in my webpage.

---

## Day 4 – GitHub Issues, Branching and Automatic Issue Closing

**Date:** December 4, 2026

### 1. Creating a GitHub Issue

GitHub Issues are used to identify, describe, and track tasks, bugs, or improvements that need to be made in a project.

I created an issue to track an improvement to my website: changing its background colour.

**What I did on GitHub:**
1. Opened my repository and navigated to **Issues**.
2. Clicked **New issue**.
3. Entered the title **Change website background color**.
4. Added a description explaining the required CSS changes.
5. Created the issue.

**What I observed:** GitHub created Issue **#2** with the title **Change website background color**.

### 2. Creating a New Branch

A branch provides a separate line of development so that changes can be made without directly modifying `main`.

I created a branch named `change-background` for the background colour update.

**Commands:**

```bash
git switch main
git branch change-background
git switch change-background
git branch
```

**What I observed:** I successfully created and switched to `change-background`.

### 3. Modifying the CSS File

I opened `style.css` and modified the background and text colours inside the `body` selector.

**Changes made:**

```css
background-color: #f0f4ff;
color: #1e293b;
```

**What I observed:** The website background changed to a light shade, and the text colour was adjusted to maintain readability.

### 4. Checking Git Status

**Command:**

```bash
git status
```

**What I observed:** Git identified `style.css` as a modified file.

### 5. Staging and Committing Changes

`git add` stages the changes, while `git commit` records a snapshot of the staged changes in the local repository.

**Commands:**

```bash
git add style.css
git status
git commit -m "Change website background color"
```

**What I observed:** The modified CSS file was staged and committed successfully.

### 6. Pushing the Branch to GitHub

**Command:**

```bash
git push -u origin change-background
```

**What I observed:** I pushed the `change-background` branch to GitHub and configured my local branch to track its remote branch.

### 7. Creating a Pull Request and Linking an Issue

After pushing the changes, I created a Pull Request to merge `change-background` into `main`.

**What I did on GitHub:**
1. Opened the **Pull Requests** section.
2. Created a new Pull Request.
3. Selected `main` as the base branch.
4. Selected `change-background` as the compare branch.
5. Added a title and description explaining the changes.
6. Included `Closes #2` in the description.

**What I observed:**
- GitHub displayed my Pull Request with one commit.
- GitHub recognized the linked Issue #2 in the Development section.

### 8. Understanding `Closes #2`

`Closes #2` is a GitHub keyword used to link a Pull Request with Issue #2.

When a Pull Request containing this keyword is merged into the repository's default branch, GitHub automatically closes the linked issue.

**What I observed:** GitHub recognized the linked issue and displayed it under the Development section.

### 9. Merging the Pull Request

I reviewed the Pull Request, verified that there were no conflicts with the base branch, and merged it into `main`.

**What I did:**
1. Opened my Pull Request.
2. Checked the changes.
3. Verified that there were no conflicts.
4. Clicked **Merge pull request**.
5. Confirmed the merge.

**What I observed:** GitHub successfully merged the Pull Request, and the background colour changes became part of `main`.

### 10. Switching to Main and Pulling the Latest Changes

`git switch` changes the current branch, while `git pull` fetches and integrates the latest remote changes into the current local branch.

**Commands:**

```bash
git switch main
git pull origin main
```

**What I observed:**
- I successfully switched to the local `main` branch.
- Git fetched the latest changes from GitHub.
- The remote `main` branch moved from `c4a45ec` to `7fbb759`.
- Git performed a fast-forward update.
- `style.css` was updated.
- One line was inserted and one line was deleted.

This confirmed that my local `main` branch received the changes merged on GitHub.

### 11. Verifying Automatic Issue Closing

After merging the Pull Request, I opened the **Issues** section and selected the **Closed** filter.

**What I observed:**
- Issue title: Change website background color.
- Issue number: #2.
- Status: Closed.

This confirmed that GitHub automatically closed Issue #2 after its linked Pull Request was merged.

**Day 4 – Final Observation:** I learned how to create and manage GitHub Issues, create a separate branch for a change, modify CSS, stage and commit changes, and push a branch to GitHub. I then created a Pull Request linked to Issue #2 using `Closes #2`, merged it into `main`, pulled the latest changes locally, and verified that GitHub automatically closed the linked issue.

---

## Important Git and GitHub Commands – Week 1

| Command | Purpose |
|---|---|
| `git clone URL` | Creates a local copy of a remote repository. |
| `git status` | Checks the current repository state. |
| `git branch` | Lists local branches. |
| `git branch branch-name` | Creates a new branch. |
| `git switch branch-name` | Switches to another branch. |
| `git add .` | Stages eligible changes in the current directory. |
| `git add filename` | Stages a specific file. |
| `git commit -m "message"` | Records staged changes in a commit. |
| `git push -u origin branch-name` | Pushes a branch and sets its upstream tracking branch. |
| `git push` | Pushes local commits to the tracked remote branch. |
| `git pull` | Fetches and integrates remote changes into the current branch. |
| `git pull origin main` | Pulls changes from the remote `main` branch. |
| `git remote -v` | Displays configured remote repository URLs. |
| `git branch -vv` | Displays local branches and their tracking information. |
| `git log --oneline --all --decorate` | Displays a compact commit history across branches. |

## Important Concepts Learned

| Concept | What I learned |
|---|---|
| Repository | A location for project files and Git history. |
| Clone | Creates a local copy of a remote repository. |
| Working directory | Where I create and modify project files. |
| Untracked file | A new file Git has not started tracking. |
| Modified file | A tracked file whose content has changed. |
| Staging area | Holds changes selected for the next commit. |
| Commit | Records a snapshot of staged changes. |
| Branch | An independent line of development. |
| `main` | The primary branch used in my project. |
| `origin` | The name of my remote GitHub repository. |
| Pull Request | Proposes changes from one branch to another for review and merging. |
| Code review | Examines proposed changes and suggests improvements. |
| Files changed | Displays additions, modifications, and deletions in a Pull Request. |
| Merge | Combines changes from one branch into another. |
| Pull | Fetches and integrates remote changes into the local branch. |
| GitHub Issue | Tracks a task, bug, or improvement. |
| `Closes #2` | Links a Pull Request to Issue #2 and automatically closes it when merged into the default branch. |

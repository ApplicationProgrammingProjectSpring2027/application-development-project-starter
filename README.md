# GitHub collaboration practice

Practice the GitHub workflow of forking, fetching, branching, committing, opening a pull request, reviewing, and merging. Use your own fork so your practice PR does not change the course starter repository.

## 1. Fork and clone

1. On GitHub, open the course starter repository and select **Fork** to create a copy under your account.
2. Clone your fork, replacing `<YOUR-USERNAME>` with your GitHub username:

   ```sh
   git clone https://github.com/<YOUR-USERNAME>/application-development-project-starter.git
   cd application-development-project-starter
   ```

3. Add the course starter as `upstream` and fetch its branches:

   ```sh
   git remote add upstream https://github.com/ApplicationProgrammingProjectSpring2027/application-development-project-starter.git
   git fetch upstream
   ```

   `git fetch` downloads remote updates without merging them into your current branch. Your fork is `origin`; the course starter is `upstream`.

## 2. Create a branch

Create a branch for this change, using `<type>/<short-description>` (`feat`, `docs`, or `fix` are useful types):

```sh
git switch -c docs/add-learning-introduction
```

## 3. Make the required change and commit

Add **2–3 sentences** to the end of this README about a programming topic you hope to learn or a project idea. Do not include private contact information.

Stage and commit the change using `<type>: <short description>`:

```sh
git add README.md
git commit -m "docs: add learning introduction"
```

Push your branch to your fork:

```sh
git push -u origin docs/add-learning-introduction
```

## 4. Open a pull request

On GitHub, open a pull request from `docs/add-learning-introduction` into `main` **in your fork**. Give it a descriptive title and briefly explain your change. Check that the PR shows only your intended README change.

## 5. Review a teammate's pull request

Ask a teammate to review your PR, and review a teammate's PR in return. For the PR you review:

- Leave at least one specific, useful comment about the change (for example, suggest a clearer explanation).
- Submit a review using **Comment**, **Approve**, or **Request changes**, as appropriate and available to you.
- If you are the PR author, reply to the feedback, make any agreed changes on the same branch, and push them. The PR updates automatically; ask the reviewer to check the update.

## 6. Merge

After the discussion is resolved and the status check passes, merge your PR into your fork's `main` branch. If a status check is unavailable, tell your instructor rather than treating it as a passing check.


I would like to learn more about building accessible web applications with responsive and intuitive interfaces. 

I am also interested in creating a small project tracker that helps teams organize tasks, deadlines, and progress.


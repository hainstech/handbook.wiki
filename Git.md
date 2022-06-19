# How we use git

We use [Git](https://git-scm.com/) for our development process. We also use [GitHub](https://github.com/) to host our repositories and manage them.

## Workflow

The typical workflow to develop on a repository goes as followed:

- Clone the repository locally using `git clone <repo-url.git>`

- Create your branch with `git checkout -b <branch-name>`

- Stage your files with `git add .`

- Create a conventionnal commit message using `Commitizen: Conventional Commit` by pressing CMD/CTRL + SHIFT + P.

- Push your changes with `git push`

- Open a pull request on GitHub

- Ping the relevant team members to review your changes

- Once you get at least 1 approval, merge your changes

## Special rules

- For big changes, wait for 2 approvals, 1 of them being from a lead.

- _DO NOT MERGE OTHERS BRANCHES_

- _DO NOT COMMIT IN THE MAIN BRANCH_

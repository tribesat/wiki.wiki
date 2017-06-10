# Branches

You can think of a branch as your personal workspace for the repository. You are free to make whatever changes you want in your branch.

All changes to code should be done in a branch which will be merged into the master branch (where the official version of the code lives) via a [pull request](#pull-requests).

To create a branch:

1. Clone the repository to your computer
```sh
git clone <URL>
cd <REPO NAME>
```

2. Create a new branch
```sh
git checkout -b <branch-name>
```

3. Make your changes to the code and commit them

4. Push your branch to github

```sh
git push origin <branch-name>
```

5. Open a [pull request](#pull-requests)

### Naming your branch

You branch name should include your username, the type of modification you're making, and a small description of what you changed (separated by hyphens and dashes). Good examples of branch names are:
- `sally/feature/temp-sensor`
- `bob/fix/user-database`
- `julia/refactor/server-routes`


# Pull Requests

A pull request is a request to apply the changes you made in your branch into the master branch. You can issue (create) pull requests on github.

The pull request is the place for others to review your work before it is merged (accepted) into the master branch. Before your branch is merged into master:

1. It must be *reviewed* and *approved* by at least one other team member (github will enforce this). Depending on how major the change is, it may also need approval from Kelvin and/or William. This ensures that the codebase maintains a high quality and our satellite doesn't die in orbit.

2. It must pass all existing tests in that repository (including linters)

3. It must successfully build

4. You must add new tests for any new features or cases introduced in your pull request

This way we can write code and be confidently that it works!

# Merging

- Rebase your commits onto master
    - Squash into one commit with a descriptive message
```sh
git checkout master
git pull
git checkout <YOUR BRANCH>
git rebase -i master
# for all but the first commit, change pick to squash
# save and close
# Create a descriptive commit message
# save and close
git push -f origin <YOUR BRANCH>
```

- Make sure tests still pass

- Merge!

# Testing

Write unit tests _and_ integration tests!

For Python we will use the built in [unittest](https://docs.python.org/3.6/library/unittest.html) package with [nose](http://nose.readthedocs.io/en/latest/) as our test runner.

For C we will use ...

Aim for *100%* test coverage!
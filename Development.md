# Development model

We are using the [Git Flow branching model](https://nvie.com/posts/a-successful-git-branching-model/) with rebased feature branches and GitHub Pull Requests (**PR**).

This means:

* `develop` is our default & development branch. Developers can submit single, short commits directly here.
* For larger changes, please use a `feature/...` branch (whether in your fork or on the DBCSR repo does not matter) and submit a PR for review.
* Do a `git rebase develop` of your feature branch before submitting the Pull Request or merging.
* Always do `git pull --rebase` to update your clone (or setup git to rebase by default by setting once `git config --global pull.rebase true`)
* `master` is the release branch. Every merge here constitutes a new release.
* Split your commits into reasonable junks (use `git add -i`) and squash fixes in your feature branch before merging or submitting a PR (use `git rebase --interactive develop`) .

Links to Git Flow:

* Alternative description: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
* Python-based tools for Git: https://github.com/petervanderdoes/gitflow-avh

# Commit messages

* keep the summary (first line) short (usually <=50 characters), possibly include a tag. Examples:

      travis: add required package lapack

      libcusmm: add parameters for new Turing card
* use [proper references](https://help.github.com/articles/autolinked-references-and-urls/) to existing issues in the bug tracker or keywords to [automatically close issues](https://help.github.com/articles/closing-issues-using-keywords/) in your commit messages

# Release procedure

* Release tagging happens on the `master` branch.
* Therefore, directly after a release, add another merge from `develop` to `master` to establish a relationship between tags and commits on `develop` (the `git-flow` tools prefiously mentioned do that automatically when using the `git flow release ...` commands).
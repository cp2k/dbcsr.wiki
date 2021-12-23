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
* Therefore, directly after a release, add another merge from `develop` to `master` to establish a relationship between tags and commits on `develop` (the `git-flow` tools previously mentioned do that automatically when using the `git flow release ...` commands).

## Walkthrough (manual)

The following assumes that you are in an up-to-date clone of `dbcsr` and that the remote pointing to https://github.com/cp2k/dbcsr is called `upstream`.

```console
$ git checkout -b release-X.Y.Z develop  # create new release branch based on develop, when not using the tip of develop, use a hash instead of "develop"
$ $EDITOR VERSION  # update the version number and the release date
$ git commit -m "Bump version to X.Y.Z" VERSION
$ git checkout master
$ git merge --no-ff release-X.Y.Z  # merge the release branch
$ git tag -a -m "Version X.Y.Z" vX.Y.Z
$ git checkout develop
$ git merge --no-ff master  # merge the master into develop to ensure common ancestry
$ git remote add upstream https://github.com/cp2k/dbcsr.git
$ git push --atomic --follow-tags upstream master develop  # push the two branches
$ git branch -d release-X.Y.Z
```

## Walkthrough (with git-flow tools)

Using the [git-flow tools](https://github.com/petervanderdoes/gitflow-avh), the process is a bit easier:

```console
$ git flow release start X.Y.Z  # additionally specify a git commit hash if you do not want to make the release from the tip of develop
$ $EDITOR VERSION  # update the version number
$ git commit -m "Bump version to X.Y.Z" VERSION
$ git flow release finish X.Y.Z
$ git push --atomic --follow-tags upstream master develop  # push the two branches
```

## Release on GitHub

* GitHub does a release on https://github.com/cp2k/dbcsr/releases for each tag
* CI is setup to build a complete tarball including all submodules for each tag and upload it as a draft
* After this is done, you have to update the release information for the release (update the changelog, etc.) and toggle the flag to mark is as a non-draft.

## pre-commit hooks

We're using the https://pre-commit.com/ project to manage pre-commit hooks. Those hooks will also be executed by the CI, but it is highly recommended to enable them locally.

To install them you need Python and the `pip` command (usually already installed). To install the `pre-commit` command itself, use `pip`:

```console
$ pip install pre-commit
```

you may have to specify the `--user` option if you get an error message for not having sufficient permissions.

Afterwards run the following **once** in your clone of DBCSR (if you `clone` again you have to run this command again, but not when switching or creating branches):

```console
$ pre-commit install
```

Afterwards, `git` will automatically run all our required hooks on each commit on the files to be committed and refuse the commit if one or more of the checks failed.

*Note*: Some of the checks may also modify the files. If that happens you should check the changes using `git diff` and then use `git add` to incorporate them into your commit before trying `git commit` again.

Should you already have committed without the hooks and the CI complains about your commits, then run the following to check all files:

```console
$ pre-commit run --all-files
```
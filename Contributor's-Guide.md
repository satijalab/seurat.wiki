Thank you for your interest in contributing.

## Initial Setup

This guide assumes that you have [created your own fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) of the `seurat` repository, cloned the repository on your local machine, and successfully installed it. Before getting started, there are a couple of other one-time setup steps you need to complete.

1. Introduce yourself to Git by running the following commands in a terminal:

```
git config --global user.email you@yourdomain.com
git config --global user.name "Your Name"
```

This information credits you for your work, but note that it will become publicly available if you “push” your work to GitHub. See [Setting your commit email address](https://help.github.com/en/articles/setting-your-commit-email-address-in-git) for more information.

2. Navigate to the root directory of your local copy of `seurat/` and run:

```
git remote add upstream git@github.com:satijalab/seurat.git
```

This associates the name `upstream` with the official `seurat` repository. Note that when you cloned your fork, Git automatically associated it with the name `origin`. You need both of these _[remotes](https://help.github.com/en/categories/managing-remotes)_ because you will typically start with the latest version of `seurat` from `upstream` (the official repository), make changes locally, _push_ your changes to `origin` (your fork), and then submit a _pull request_ asking `seurat` to _merge_ your changes from `origin` into `upstream`.

## Development workflow

### Start a new feature branch

Fetch new commits from the `upstream` repository:

```
git fetch upstream
```

Next, create a new branch based off the `upstream` repository's `main` branch - the branch name should help to indicate the change being made. (Use `feat/*` for new features, `fix/*` for bug fixes, and `docs/*` for documentation updates.)

```
git checkout -b <branch-name> upstream/main
```

### Make and commit local changes

Make some changes. When you feel that you've made a complete, working set of related changes, identify which files have been updated:

```
git status
```

Stage the files you want to include in your commit:

```
git add <file1> <file2>
```

Commit your changes — commit messages should be written in the present tense using the imperative mood, and should provide a brief description of the change being made:

```
git commit -m "Improve feature X"
```

### Push the feature branch and submit a pull request

Push your feature branch to your fork:

```
git push origin <branch-name>
```

When you feel that your work is finished, create a pull request by following GitHub's [guide](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) and request a review from [@rsatija](https://github.com/rsatija). 

Before submitting the request, please ensure that:

- You have updated and regenerated all documentation with `roxygen2` — see [Roxygen2's documentation](https://roxygen2.r-lib.org/) for guidance
- You have written or updated tests for your changes*
- All tests are passing

Once your pull request has been approved but before it has been merged a maintainer will 
- Incremented the package version*
- Add a description of your updates to the package's [changelog](https://github.com/satijalab/seurat/blob/main/NEWS.md)

*_The current test coverage for the package is a bit limited. While we encourage contributors to write unit tests for their changes, it is not mandatory. If no tests are introduced or updated, please include a small reproducible example of your fix/feature in the description of your pull request._

**_`origin/main` always contains a pre-release version of `Seurat` - version bumps should increment the pre-release version number (e.g. `5.0.2.9001` -> `5.0.2.9002`)._

## Style Guide

In general, we try to adhere to [Google's R Style Guide](https://google.github.io/styleguide/Rguide.html) which is a fork of the [Tidyverse Style Guide](https://style.tidyverse.org/). The main exceptions are described below.

### Variable Names

According to [section 2.1] of the Tidyverse Style Guide:

> Variable and function names should use only lowercase letters, numbers, and _. Use underscores (_) (so called snake case) to separate words within a name.

> Base R uses dots in function names (contrib.url()) and class names (data.frame), but it’s better to reserve dots exclusively for the S3 object system. In S3, methods are given the name function.class; if you also use . in function and class names, you end up with confusing methods like as.data.frame.data.frame().

However, we make liberal use of dots in variable names (e.g. `pt.size`).

### Named Arguments

According to [section 2.4.1](https://style.tidyverse.org/syntax.html#argument-names) of the Tidyverse Style Guide:

> A function’s arguments typically fall into two broad categories: one supplies the data to compute on; the other controls the details of computation. When you call a function, you typically omit the names of data arguments, because they are used so commonly. 

However, thoughout much of the codebase we explicitly name _all_ arguments in function calls. Moving forward, we'd like to ammend this practice to conform to the Tidyverse style guide. Although you may notice in the form `mean(x = 1:10, na.rm = TRUE)`, we now prefer `mean(1:10, na.rm = TRUE)` instead. 

### Documentation

We following [section 7](https://style.tidyverse.org/documentation.html) of the Tidyverse Style Guide, rather than Google's [guidance](https://google.github.io/styleguide/Rguide.html#documentation), meaning we document our code in-line using [roxygen2](https://roxygen2.r-lib.org/)'s syntax.
 


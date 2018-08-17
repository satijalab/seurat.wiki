# Issues
## Before submitting an issue
First, please do a search in [open issues](https://github.com/satijalab/seurat/issues) to see if the issue or feature request has already been filed.
If you find your issue already exists, make relevant comments and/or add your [reaction](https://github.com/blog/2119-add-reactions-to-pull-requests-issues-and-comments) to it. For example, use the :+1: - upvote reaction to indicate features or problems that you would like to see or experience.
If you cannot find an existing issue that describes your bug or feature, please consider the following to help us answer quickly!

## Writing good bug reports and feature requests
File a single issue per problem and feature request.
* Do not enumerate multiple bugs or feature requests in the same issue
* Do not add your issue as a comment to an existing issue unless it's for the identical input. Many issues look similar, but have different causes.

The more information you can provide, the more likely someone will be successful reproducing the issue and finding a fix.
## Bug reports
When filing an issue, it's far more likely that the issue will be resolved quickly if you include a minimal reproducible example so that we can quickly verify the problem, and then figure out how to fix it. There are some things you need to include to make your example reproducible: required packages, data, code, and session info:
1.  **Packages** that you're actively using should be loaded at the top of the script, so it's easy to see which ones the example needs.
1.  The easiest dataset to use to try to recreate the issue is the `pbmc_small` dataset that is included with Seurat. If the issue isn't reproducing with that dataset, try with one of the datasets provided on our website. As a last resort, you can provide a download link to your object that is causing the issue.
1.  Spend a little bit of time ensuring that your *code* is easy for others to
    read:

    * Use [proper Markdown formatting](https://help.github.com/articles/basic-writing-and-formatting-syntax/#quoting-code) to distinguish code blocks from non-code
    * Ensure you've used spaces and your variable names are concise, but informative
    * Use comments to indicate where your problem lies
    * Do your best to remove everything that is not related to the problem. The shorter your code is, the easier it is to understand.
1.  Provide the output of `sessionInfo()`; sometimes issues come up from conflicting packages that were loaded silently or forgotten about.
Don't feel bad if we can't reproduce the issue and ask for more information!
You can check you have actually made a reproducible example by starting up a fresh R session and pasting your script in.
## Feature Requests
When requesting a new feature for Seurat, please check the current documentation and glance at the [NEWS.md](https://github.com/satijalab/seurat/blob/develop/NEWS.md) file in the develop branch to make sure the feature doesn't already exist. If you already have some code for the feature but are unsure of how to incorporate it into the package, feel free to submit a pull request and we can provide some guidance there (also see the Pull Request section below).


# Pull requests
To contribute new code or to fix a bug, please follow these steps:
1. Create a branch in git and make your changes
1. Push branch to github and issue pull request to the develop branch
1. If any of the continuous integration (Travis CI and AppVeyor) tests fail, update the pull request until they pass
1. Discuss the pull request: tell us what your contributions provides and why it would be a good fit for Seurat
1. Iterate until either we accept the pull request or decide that it's not a good fit for Seurat.

If you're not familiar with Git or Github, here is a [great resource](http://r-pkgs.had.co.nz/git.html) to start out with.

Here's a brief checklist to go over before submitting the pull request:

* [ ] Check pull request only includes relevant changes
* [ ] Keep the coding style consistent with the package, see the [Package conventions](https://github.com/satijalab/seurat-private/wiki/Package-Conventions) section.
* [ ] Update documentation and re-run roxygen2 (`devtools::document`)
* [ ] Add tests and ensure the test suite runs properly (`devtools::test`)
* [ ] Add minimal example if contributing new functionality
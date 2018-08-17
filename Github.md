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
New to Git or Github? Here is a [great resource](http://r-pkgs.had.co.nz/git.html) to start out with.

# Issues

We encourage you to submit an issue to our GitHub repository if you have any questions about installing or using Seurat. We're also very grateful to members of the community who help us answer user questions. When posting, here are a few things to consider that can help get an answer quickly:

- You can search [open issues](https://github.com/satijalab/seurat/issues) to see if the issue or feature request has already been filed
- If at all possible, please try to include a reproducible code example so that we can help debug or troubleshoot on our end. See if you can recreate your issue on the `pbmc_small` dataset that is included with Seurat, or on the datasets we use in our tutorials. You can also include a download link to your own data.
- Provide the output of `sessionInfo()`; sometimes issues come up from conflicting packages that were loaded silently or forgotten about.

# Pull requests

If you'd like to contribute new features or bug fixes to Seurat, we would welcome a Pull Request (PR) through GitHub! A few things to keep in mind when doing so:
- You can read about the general procedure for making pull requests at : https://help.github.com/articles/about-pull-requests/
- PRs should be made with `release/3.0` as the base branch.
- To help ensure that new code additions don't conflict with existing functionality, we have 'continuous integration' tests implemented through (Travis CI and AppVeyor). You can read more about how this works [here](https://docs.travis-ci.com/user/for-beginners/). 
- We've put together a brief list [Package conventions](https://github.com/satijalab/seurat-private/wiki/Package-Conventions) section to help maintain a consistent coding style.
- If adding new functionality, please consider adding a minimal example in the documentation
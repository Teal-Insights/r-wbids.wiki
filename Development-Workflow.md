## Issue Resolution

The typical workflow to resolve issues is as follows:

1. Create an [issue on GitHub](https://github.com/Teal-Insights/r-wbids/issues) where you briefly describe the intended changes and their goals. Tag persons from which you might need additional inputs or approvals in the issue description text (they should get an email). You can get feedback as early as possible, not just when you create the pull request. 
1. In the issue, click on "Create a branch for this issue or link a pull request" to create a new branch. Click on "Open the branch with GitHub Desktop" to automatically switch your local repo to the new branch. Otherwise, you could end up developing in the wrong brach, which is annoying.
1. Implement code changes.
   - 1. If you are confident that you did the right thing, you can proceed with preparing the PR for review (see next steps). 
   - 2. If you are still unsure, you can create a PR in "Draft mode". 
1. Check your code formatting with `lintr::lint_package()` and get rid of any markers that it creates. Otherwise, the corresponding GitHub Actions workflow fails in the PR and you cannot merge. 
1. Check your code coverage with `cov <- covr::package_coverage()` and print `cov` to hopefully see 100% test coverage of the code even after your changes. If you want to get markers, call `covr::zero_coverage(cov)` and get rid of all the markers. Note that the idea of unit tests is to replicate all conditions such that all code is executed at least once in any test. Maybe you can even remove redundant conditions at this stage. 
1. Run `devtools::check()`
1. Push your code changes to the PR and change it to review mode when you are ready.
1. Get the approval of at least one person.
1. Make sure that your PR is up to date with the main branch.
1. Merge the PR to main. 

## CRAN Releases

In your local R project, run `usethis::use_release_issue(version="x.x.x")`, replacing the Xes with your target version number. This will create a Github issue with a release checklist. The items are grouped into three groups.

Create a new branch for your version release. On this branch, complete the first set of checklist items. (The `usethis::use_github_links()` and `urlchecker::url_check()` will probably raise some alerts you can ignore.) When done, open a pull request from your branch on Github and merge to main. (If the pull request is linked to the release issue, it may close the issue, and you may need to reopen it.)

In your local R project, navigate to the main branch and run a `git pull`. The complete the second group of checklist items.

Wait for CRAN notice of acceptance, and complete the third group.
## Introduction
GitFlow is a developing methodology which standardizes complex code development process. It will help us keep the main project working and everybody up-to-date with everybody.

## Branches Types
We have two branches that have special purpose:
1. `master`: this is the production branch. It is the code our users run for real. It has to be both **tested** and **stable**.
2. `development`: this is the development branch. It contains all the features we have completed the implementation for. All features are tested by the developer, both by unit test and by integration test to the rest of the program.

We have four more _types_ of branches (branch catagories):
1. `feature`: the is a branch for developing a single new feature. It is branched of the development branch and, when the new feature is fully implemented, merged (with pull request) back to the development branch.
2. `issue`: the is a branch for fixing a single issue. It is branched of the development branch and, when the issue is fully fixed, merged (with pull request) back to the development branch.
3. `release`: the is a branch for a new version release. It is branched of the development branch and, when all the testers have finished tested it (and if no issues have been opened regarding this version), merged with both the development and master branch.
4. `hotfix`: this is a branch for fixing a critical error **in the master branch**. That is to say, we found a crucial bug in the product the real users use, and we decided it is needed to be fixed right-away. When the bug is fixed, this branch is merge with both the development and the master branch.

## Naming conventions
1. **Feature Branch** - will be named `feature/<feature-title>`.
For example: `feature/add-support-for-multiscreen-display`
2. **Issue Branch** - will be named `issue/<issue-number>/<issue-title>`.
For example: `issue/14/add-unit-test-for-class-box`
3. **Release Branch** - will be named `release/<product-name>/<product-version>`.
For example: `release/Spartan/1.13`
4. **Hotfix Branch** - will be named `hotfix/<bug-title>`.
For example: `hotfix/credit-card-not-charged`

## Our Methodology
In the current sprint (sprint0), we are focusing on fixing the issues in the Spartan project. When we start working on our actual project, our methodology will change a bit, but for now, here it is.
We will work only with the **master** and **issue/** branches, as we currently don't have testers to check the releases, don't create new features, and don't have critical bugs to address to. Also, the development branch is redundant at this point, as this is not our actual project for the course, but just an example project. 

Follow the guide lines bellow to fix an issue:
1. **Choose an issue you want to address** - start with those assigned to you. When all of those are finished, check for issues labeled with the _help-wanted_ label. Ask the assigned team member if he needs help completing the issue. If no issues are flagged for help, ask in the group chat if help is needed.
2. **Pull latest version from master branch** - open your local directory, open `Git Bash Here`, checkout to master branch and pull all latest code.
3. **Branch to an issue** - branch from the master branch to a new branch of your own (see Naming Conventions above). make sure you are checkout to that branch (run `git status` and make sure it says you are on your newly created branch).
4. **Fix the issue** - work on fixing the issue, making as many commits and pushes as you'd like, until the issue addressed is completely fixed
5. **Create a pull request** - after you fixed the issue in you own branch and it is ready to be merged to the master branch, enter the GitHub project site, and choose the `Pull Requests` tab (located left of the code and issues tabs). Then choose to merge your branch (right hand side) to the master branch (left hand side). Assign one or more team members as Reviewers so they can make sure your merge makes sense and approve it.
6. **Close the issue** - once your pull request will be approved by all it's reviewers, your changes will be made to the master branch and you will need to manually close the issue.

## Notes
- If the GIT terminology is confusing you, please address the [Git Fundamentals](https://github.com/TechnionYP5779/team4/wiki/Git-Fundamentals) wiki page.
- I know this methodology adds a bit of overhead to your work (branch for every issue, pull request each time), but once getting used to working in this manner, merges happen much faster (with many less conflicts, and thus time spent on resolving them), and the history is well documented, allowing each team member to keep track not only of his own work, but the work of everyone else.
- Pull requests help us, the don't slow us down. By working with them, we allow the catching of mistakes way before the become a real hassle. They help us integrate different code by making sure all relevant team members are on the same page.
- Don't be shy with your commits. Generally speaking, the more the merrier. Make sure every commit is documented with a well phrased message with meaning, though.
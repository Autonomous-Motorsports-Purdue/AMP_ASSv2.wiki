In order to maintain readability of the `git` commit history and Pull Request history, this document will outline the standard AMP will expect for its branches, issues, and pull requests.

# Branches
Branches of this main repository should only every be created for two reasons:
* Work on an issue
* Make a quick fix

### Working on an Issue
When someone starts to work on an issue, a dedicated issue branch should be created to house the changes made to close it. It should be named 
`iss-<issue number>-<issue>-<description>`.

### Making a Quick Fix
These type of branches should be minimized and avoided, since the PR review process should catch most bugs that will warrant such fix. If the fix is aimed at fixing a minor bug, it should be named `fix-<changes>-<made>`. Any major bugs, or larger fixes to the code base should have an issue made to tackle them.

# Issues
Issues should be created for new features, fixing of bugs, refactoring of the code base, or anything else that will cause changes to the code base. In order to make the issues readable and clear to other contributors, they should have a descriptive, short title and must have a detailed description that holds all the features and/or changes that need to be implemented. Tags should be used to label issues as adequate.

# Pull Requests
Pull requests are made when a feature branch is deemed mature enough to be merged into the main branch. This could be when a branch checks all the boxes of an issue. They should have a title of a format `<Type of change>: <Description of change>`.

A type of change could be a:
* `fix`: A bug or typo fix
* `feat`: A new feature implemented
* `change`: A refactor of the code base
* `doc`: A change to the documentation (wiki or comments)
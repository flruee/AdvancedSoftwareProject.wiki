# Git Process of FairBnB

We split up git into two main branches

* Main
* Development

## Main Branch
This is where our production code is running. A stable version of the current features. Once a new stable version was developed we made a pull request from the Development branch. A stable version is by our definition a succesful build on Travis CI.

## Development Branch
This is the branch for pre-production code. From this branch every member of the team created their own local branches for individual features. They were merged into the Development branch. Again, once a stable version was implemented it was merged into the Main branch.


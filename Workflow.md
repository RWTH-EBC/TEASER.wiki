We use a workflow similar to that of the [AixLib](https://github.com/RWTH-EBC/AixLib/wiki/Workflow) Library. Therefore, the following text is taken from the AixLib Wiki with some modifications:

We have the major, permanently existing branches:

1. **master** - This branch should always be a stable version. Bugfixes will be merged directly into the master, with changing version number [see Semantic Versioning](http://semver.org/).
2. **development** - Between each release the development of new features and minor revision is coordinated in this branch. The targets of each release are documented via Milestones. After all Milestones are successfully implemented in the development branch, they are merged into the master, and a new version will be released. The development branch is also kept up to date with the master.

If you want to contribute to TEASER, this is our Git workflow:


1.     Open a new issue, and assign it to the one who can address it (which may be you).
2.     Make a new branch starting from the **development** branch. Call this branch something like issue17_templateBoiler, use the issue number and a brief description of the revised feature.
3.     Document your changes on the issue tracker and implement them on the branch. You may want to include in the commit message a string such as #17. This will automatically add a link to the commit from the issue.
4.     When done with the implementation:
  - merge the latest version from the **development** branch to your branch
  - make a pull request from your branch to the **development** branch
  - assign the issue to someone for review and for merging it into the **development** branch
5.     When reviewing other's code, add your comments on the issue tracker
6.     If the revisions are reviewed and correct, merge the pull requests to the **development** branch, delete the branch and close the ticket. If the revisions need further work, assign the issue to the original author.

Note that only the person who reviewed the code will merge it to the master. Don't merge your own revisions without having them reviewed.


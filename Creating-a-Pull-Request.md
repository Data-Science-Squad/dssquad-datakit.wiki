A Pull Request (PR) is a way to merge code from one branch into another through a formal review process. For example, if you develop code in a feature branch that needs to be merged into the production branch (i.e. main branch), you will need to submit a PR and the repo administrator will review the code prior to acceptance into the main branch. This is the approach we will take to ensure the main branches (and other deployment branches) are maintained at a high standard.

Follow these steps to submit a Pull Request:

1. Create a feature branch
2. Commit files and push your feature branch
3. Sign in to the GitHub repo and click on the 'Pull requests' tab
4. Click 'New pull request'
5. Configure the appropriate branch comparison. Example: `base:develop` *<-* `compare:your-feature-branch`
6. Click 'Create pull request'
7. Leave a comment describing the PR and click `Create pull request` to finalize
8. If necessary, notify the administrator of the repo that you submitted a PR
The main branch should not be used for development. It should contain only production code and always be deployable. Datakit features (e.g. new tables, data sources, reports, etc.) should be developed in "feature branches" and merged into the main branch via pull requests. The repo administrator will review the pull request and accept it.

An example workflow to create a feature branch using the latest copy of the main branch as the starting point:

```
git checkout main
git pull origin main
git checkout -b address-table
```

Once you've developed the feature, push the new feature branch using the following:

```
git add --all
git commit -m "created the address table"
git push origin address-table
```

To merge the feature into the main branch, sign in to GitHub and open a Pull Request.

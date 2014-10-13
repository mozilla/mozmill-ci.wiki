In case you want to help us in further developing Mozmill CI, you might wanna be interested in the details for developers as listed below.

## Testing changes
In order to check that patches will apply and no Jenkins configuration changes are missing from your changes you can run the `run_tests.sh` script. This uses [Selenium](http://code.google.com/p/selenium/) and [PhantomJS](http://phantomjs.org/) to save the configuration for each job and reports any unexpected changes. Note that you will need to [download](http://phantomjs.org/download.html) PhantomJS and put it in your
path in order for these tests to run.

## Merging branches
Development on the Mozmill CI code happens on the master branch. In not yet specified intervals we are merging changesets into the staging branch. That branch is used for testing all the new features before those go live on production. When running the merge tasks you will have to obey the steps below.

Merge from master branch to staging:

1. `git checkout master` to select the master branch
2. `git pull upstream master` to retrieve the latest changes from upstream
3. `git checkout staging` to select the staging branch
4. `git pull upstream staging` to retrieve the latest changes from upstream
5. `git rebase master` to merge all the latest changes from master into staging
6. `git log` to check if all the changesets are listed
7. `git rebase -i HEAD^` in case a merge changeset is listed on top
8. Ensure that the Jenkins patch can be applied by running `patch --dry-run -p1
 <config/%BRANCH%/jenkins.patch`
6. `git push upstream staging` to push the changes to upstream

Merge from staging branch to production:

1. `git checkout staging` to select the staging branch
2. `git pull upstream staging` to retrieve the latest changes from upstream
3. `git checkout production` to select the production branch
4. `git pull upstream production` to retrieve the latest changes from upstream
5. `git rebase staging` to merge all the latest changes from staging into production
6. `git log` to check if all the changesets are listed
7. `git rebase -i HEAD^` in case a merge changeset is listed on top
8. Ensure that the Jenkins patch can be applied by running `patch --dry-run -p1
 <config/%BRANCH%/jenkins.patch`
6. `git push upstream production` to push the changes to upstream

Once the changes have been landed you will have to update the staging or production machines. Run the following steps:

1. Run `git reset --hard` to remove the locally applied patch
2. Pull the latest changes with `git pull` from the appropriate branch
3. Apply the Jenkins patch with `patch -p1 <config/%environment%/jenkins.patch`
4. Restart Jenkins and Pulse listeners if necessary

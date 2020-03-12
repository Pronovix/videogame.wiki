# New task

1. (optional) `git clone git@github.com:Pronovix/videogame.git`
1. `git checkout master`
1. `git pull origin master`
1. `git checkout -b issue/1234`
1. Make changes
1. `git add .` 
1. `git commit -m "Do stuff"`
1. `git push origin issue/1234`
1. Create PR
1. Wait for build to finish, fix problems if any
1. Ping mentor in Slack to review changes
1. Wait for review (ping mentor again if no response given in reasonable time), do fixes if requested (~ repeat from step 5)
1. When the build doesn’t fail and a mentor approved the PR, merge
1. Visit staging site, test changes (check the redmine wiki for access info)
1. If something's wrong, go back to step 5

# Existing task

1. `git checkout issue/1234`
1. `git pull origin master`
1. Continue with steps from step 5 in **New Task**

# Before pushing issue branch, make sure you run

* TODO: add linter commands
* `git pull origin master`

# Prod release

1. After the `master` branch reached a release ready state and you are ready to create a new release, navigate to the [github project](https://github.com/Pronovix/videogame).
1. Click the **release** tab
1. Click **Draft new release**
1. With the help of [semantic versioning](https://semver.org/) determine the nature of the release and increment the version number accordingly
1. Title is up to you
1. Description should contain a list of features/fixes/tasks done in the release
1. When ready, click **Publish release**
1. Check prod site if everything went correctly (check the redmine wiki for access info)
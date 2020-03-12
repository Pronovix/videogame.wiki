# How to develop

## Git steps

### New task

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
1. Ping mentor in Slack
1. Wait for review (ping mentor again if no response given in reasonable time), do fixes if requested
1. When the build doesn’t fail and a mentor approved the PR, merge

### Existing task

1. `git checkout issue/1234`
1. `git pull origin master`
1. Continue with steps from step 5 in **New Task**

### Before pushing issue branch

1. TODO: add linter commands
1. `git pull origin master`
## 1. Naming of our branches
* feature branches as "feature"
* bug fix branches as "bugfix" or "fix"
* other branches "dev" or "chore"

## 2. How to create a new branch and how to fix one
* pull the latest master from origin: `git pull origin master`
* create new branch with correct syntax: `git checkout -b feature/yourFeatureName`
* happy developing

## 3. Push to local feature branch to master as a new remote branch
* `git push origin feature/yourFeatureName`
* or if you want to give you local branch a different remote name
  * `git push origin feature/(the name of the branch on your local machine) feature/(the name of the branch on the remote server)`

## 4. Check out remote branch on local machine
* You can check all available remote branches with `git branch -r`
* Then just check out on the remote branch `git checkout (name of the remote branch)`

## 5. Pull-Request
You developed a feature or a bug fix and now you are pretty proud and you want to push your work to the master or milestone branch. Cool, but maybe your code is not this perfect as you think it is :). So after you pushed your branch to the project as a new branch, go to "pull requests" and click on "create new pull request". Now select the branch you want to push into the master or milestone branch and create the new pull request. Rename the pull request like this: [JSpace] (feature XYZ makes super stuff) and write a short description in the text field below. Assign the pull request to you at the right side in the menu and set the status of the pull request to:
+ "wip" means you"re still working on it
+ "review" means you think you are done and someone should review your code
Once your code is reviewed and there are no issues anymore(it's important that the status is merged at this point), you can squash merge your branch. When you are done delete the branch.

6. How to rebase feature branch....coming soon
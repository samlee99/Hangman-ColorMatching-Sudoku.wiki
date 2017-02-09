`git init` : initializes a folder for git work

`git config --global user.name "<username>"` : sets up git to use a specific username 

`git config --global user.email "<email>"` : sets up git to use a specific email. Github uses this to properly track commits, make sure this is your primary email on github ( https://help.github.com/articles/setting-your-email-in-git/ )

`git remote add origin <repo link>` : adds a remote repo and names it origin

`git pull <repo link> <branch>` : fetches and updates the current local branch from the remote branch

`git pull origin master` : origin should be set up to be the repo link, master is the master branch

`git status` : checks the currently changed files

`git add <file>` : adds the file to commit

`git add .` : adds all changed files to commit

`git rm <file>` : removes file from being tracked in commit

`git commit -m "<message>"` : commits all files added from git add and gives it a message

`git push <repo link> <branch>` : pushes the last commit to repo link in the given branch

`git push origin master` : pushes the last commit to the master branch on the remote server

`git config --global credential.helper wincred` : Allows for a nice GUI to log in with. https://help.github.com/articles/caching-your-github-password-in-git/

Sometimes there is an error about git not being able to read the username when trying to push to the remote branch; check out this link: http://stackoverflow.com/a/22852314
TL;DR the link: `git remote add origin https://{username}:{password}@github.com/{username}/project.git` is the quickest fix for this issue.


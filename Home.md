Welcome to the working-with-git wiki!

# Create a New Repository in the Command Line

echo "# working-with-git" >> README.md

git init

git add README.md

git commit -m "first commit"

git remote add origin https://github.com/ea991/working-with-git.git

git push -u origin master

# Push existing local repository from the command line

git remote add origin https://github.com/ea991/working-with-git.git

git push -u origin master

git push --tags (to push tags to GitHub)

git remote -v (to see which repository you're working with)

# Generate SSH Key to connect to GitHub and test SSH connection
ssh-keygen -t rsa -b 4096 -C "ea991@yahoo.com"

ssh -T git@github.com

ssh -Tv git@github.com (gets you more verbose information on authentication)

# Commands for Branching
git branch [branch name]
- Create a local branch

git checkout [branch name] 
- Switch to a local branch to work with, files in working directory are replaced with that branch
- git checkout -b [branch name] will automatically create the branch and checkout at the same time

git push -u [origin] [branch]
- Push the branch to GitHub and create a relationship between the local branch and the remote branch in GitHub

# Git Log command to get information about history of commits

git log --oneline --graph --decorate --all
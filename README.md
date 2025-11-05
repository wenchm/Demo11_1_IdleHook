# Demo11_1_IdleHook

# create a new repository on the command line
echo "# Demo11_1_IdleHook" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M  master
git remote add origin https://github.com/wenchm/Demo11_1_IdleHook.git
git remote -v
git push -u origin  master

# push an existing repository from the command line
git remote add origin https://github.com/wenchm/Demo11_1_IdleHook.git
git branch -M  master
git push -u origin  master

# add all files and dir
git status
git add .
git commit -m "origin"
git push -u origin master


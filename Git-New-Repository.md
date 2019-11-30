## Command line instructions

#### Git global setup
```
git config --global user.name "exemple Graziele"
git config --global user.email "graziele@exemple.com"
```


#### Create a new repository
```
git clone git@gitlab.com:bjgrassi/exemple.git
cd apaga
touch README.md
git add README.md
git commit -m "add README"
git push -u origin master
```

#### Existing folder
```
cd existing_folder
git init
git remote add origin git@gitlab.com:bjgrassi/exemple.git
git add .
git commit -m "Initial commit"
git push -u origin master
```

```
cd <localdir>
git init
git add .
git commit -m 'message'
git remote add origin <url>
(achei outro com mais esse) git pull origin master --allow-unrelated-histories
git push -u origin master
```

```#  Initialize the local directory as a Git repository.
git init

# Add files
git add .

# Commit your changes
git commit -m "First commit"

# Add remote origin
git remote add origin remote repository URL
# Remote URL look like this https://github.com/user/repo.git

# Verifies the new remote URL
git remote -v
# https://i.stack.imgur.com/YoriQ.png -> tem q ficar assim

# Push your changes
git push origin master

# If you still get an error, you can force it with -f. But if you are working in a team environment, be careful not to force or you could create more problems.

git push -f origin master
```

#### Existing Git repository
```
cd existing_repo
git remote rename origin old-origin
git remote add origin git@gitlab.com:bjgrassi/exemple.git
git push -u origin --all
git push -u origin --tags
```
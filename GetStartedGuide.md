Forking the repo

...

Setting the upstream

...

Submitting a pull request

...

Forking a wiki:

Prerequisite: fork the repo

1. create a new wiki in your forked repo

2. clone the original wiki

`git clone https://github.com/jjaimealeman/wdb-get-good-with-git.wiki.git`

3. Using your forked repos wiki url, add it as a remote to your cloned wiki

`git remote add fork https://github.com/<your-username>/wdb-get-good-with-git.wiki.git`

4. Push changes to your fork remote with the force `-f` flag

`git push -f fork master`

The wiki page is looking for a `master` branch, so don't change the branch name to main, or else your work won't end up in the wiki page!
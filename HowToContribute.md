# How To Contribute

#### In this guide:

1. [Prerequisites](#prerequisites)
2. [Forking the Repo](#forking)
3. [Cloning to Your Machine](#cloning)
4. [Setting the Upstream](#upstream)
5. [Working on the Repo](#editing)
6. [Making a Pull Request](#pull-requests)
7. [Forking a Wiki](#wiki)

----
## Prerequisites <a id="prerequisites"></a>
Before you can contribute, you will need:

1. [x] A GitHub account
2. [x] The `git` CLI tool
3. [x] SSH or other valid auth set up for GitHub

*Advised, but not essential:*
- [ ] A configured `gitignore_global` file

> ***NOTE*** *Recent downloads of VSCode will not be configured to comply to the* `gitignore_global` *rules by default. If VSCode is not complying to your* `gitgnore_global`*, you can set this up by going to* `settings > Use Global Ignore Files`

----
## Forking The Repo <a id="forking"></a>
Before you can contribute, you must first fork the original repo *(this is different to cloning a repo)*. 

![Screenshot](./images/githubGuide_forking.png "Screenshot")

On the repo's main page, click on the 'Fork' button, this will create a copy of this repo in your own GitHub reposisitories. It works similar to cloning, however the copy is sent to your GitHub as opposed to your local machine, and the copy will "watch" the original, in order to compare changes, and to direct pull requests.

## Cloning To Your Machine <a id="cloning"></a>

Next you will need to clone your copy of the repo from your own GitHub. In the forked GitHub repository, on the main page, click the "Code" button, if you are using SSH authorization, copy the SSH text.

![Screenshot](./images/githubGuide_cloning.png "Screenshot")

On your local machine in a terminal, go the desired parent directory and type the `git clone` command, use `CTRL + SHIFT + V` to paste in the address and then hit `Return`, this will clone the forekd repo down to your local machine.

`git clone git@github.com:your-username/wdb-get-good-with-git.git`

----
## Setting The Upstream <a id="upstream"></a>

Before starting any work, it is advisable to set the upstream for the fork. This will allow you to fetch and pull changes down from the original repo, so you can deal with any conflicts before making a pull request.

![Screenshot](./images/githubGuide_upstream.png "Screenshot")

Back in the original GitHub repo (not your forked version), click on the 'Code' button, this time copy the https text. Back in terminal, in the project directory type `git remote add upstream`, then `CTRL + SHIFT + V` to paste in the url, and hit `Return`. This will add a new "Upstream" remote that points back to the original repository.

`git remote add upstream https://github.com/jjaimealeman/wdb-get-good-with-git.git`

You can check the remote has been added by using the `-v`/`--verbose` flag:

```
your-username@host:~/dev/wdb-get-good-with-git $ git remote -v
origin	git@github.com:your-username/wdb-get-good-with-git.git (fetch)
origin	git@github.com:your-username/wdb-get-good-with-git.git (push)
upstream	https://github.com/jjaimealeman/wdb-get-good-with-git.git (fetch)
upstream	https://github.com/jjaimealeman/wdb-get-good-with-git.git (push)

```

Now that your upstream is configured, you will be able to pull and fetch changes from the original repo from the command line using `git pull upstream main` and `git fetch upstream main`.

> If you copied the SSH text by mistake, rectify this using `git remote set-url upstream https://github.com/jjaimealeman/wdb-get-good-with-git.git`
----
## Working On The Repo <a id="editing"></a>

You should be working on your a seperate branch from `main`. You can create a new branch in your local repository using`git switch` with the `-c`/`--create` flag:

```git switch -c branchName```

Any uncommitted or unstaged changes you have made before creating and switching to the new branch will persist, and you can stage and commit them on the new branch.

Commits messages should be as clear and descriptive as possible to allow for easier merging. The following format is suggested:

```
++ newfile.css // new layout to override the global.css

~~ global.css // change #container > background:#000 to #333

-- test.js // depreciated - merged with app.js
```
----
## Making A Pull Request <a id="pull-requests"></a>

Before making a pull request, you must first clear any conflicts with the main branch of the original repo. First run `git pull upstream main` while in your new branch. If there are no conflicts, it will update to match to the upstream repositories current state, plus the changes you have made. If there are conflicts, you will need to go through and resolve these before you can commit the merge. *VSCode will indicate a* `!` *beside any files that contain merge conflicts*. Once all conflicts have been resolved, stage and commit the changes, then push to your GitHub repo:

```
git add .
git commit -m "merge conflicts resolved"
git push origin yourBranch
```

![Screenshot](./images/githubGuide_pullRequests.png "Screenshot")

Now, you can go to your forked version of the GitHub repository. Click on Pull Requests, then on the 'New Pull Request' button, and select the branch you want to merge with the main repository.
----
## Forking a Wiki <a id="wiki"></a>

Collaborating on Wiki's is not something that GitHub supports *out of the box*, but we can work around that..

> For small changes, it may be easier to simply log an issue. For larger contributions, follow the steps below..

1. Create a new wiki in your forked repo

> Click on the wiki link in your forked repo and create a wiki. You don't need to add anything to it, as will be using the original repo's wiki.
2. Clone the original wiki to your local machine. This cannot be within the same directory, as it will be it's own repository on your local machine, and will need it's own remotes.

```
git clone https://github.com/jjaimealeman/wdb-get-good-with-git.wiki.git
```

3. Your forked repo's *wiki* will have it's own remote address, it only provides https but it isn't too complicated to change it to SSH. On your local machine, copy the following command in to the command line while in the cloned ***wiki*** repo, making sure to switch `<your-username>` with your username:

```
git remote add fork https://github.com/<your-username>/wdb-get-good-with-git.wiki.git
```

4. We can now push any changes to our own repo wiki using the `-f`/`--force` flag:

```
git push -f fork master
```
> The GitHub Wiki expects a `master` branch, as opposed to main, if yours is not named master, just use `git branch -M master` to rename the branch

5. Open a new issue, with a link to your updated wiki. Unfortunately, Pull Requests on wikis are not supported by GitHub :s
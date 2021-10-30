# How To Contribute

#### In this guide:

1. [Prerequisites](#prerequisites)
2. [Forking the Repo](#forking)
3. [Cloning to Your Machine](#cloning)
4. [Setting the Upstream](#upstream)
5. [Working on the Repo](#editing)

----
## Prerequisites <a id="prerequisites"></a>
Before you can contribute, you will need:
1. A GitHub account
2. The `git` CLI tool
3. SSH or other valid auth set up for GitHub

*Advised, but not essential:*
- A configured `gitignore_global` file

> ***NOTE*** *Recent downloads of VSCode will not be configured to comply to the* `gitignore_global` *rules by default. If VSCode is not complying to your* `gitgnore_global`*, you can set this up by going to* `settings > Use Global Ignore Files`

----
## Forking The Repo <a id="forking"></a>
Before you can contribute, you must first fork the original repo *(this is different to cloning a repo)*. 

![Screenshot](./images/githubGuide_forking.png "Screenshot")

On the repo's main page, click on the 'Fork' button, this will create a copy of this repo in your own GitHub reposisitories. It works similar to cloning, however the copy is sent to your GitHub as opposed to your local machine, and the copy will "watch" the original, in order to compare changes, and to direct pull requests.

## Cloning To Your Machine <a id="cloning"></a>

Next you will need to clone your copy of the repo from your own GitHub. In the forked GitHub repository, on the main page, click the "Code" button, if you are using SSH authorization, copy the SSH text.

![Screenshot](./images/githubGuide_cloning.png "Screenshot")

On your local machine in a terminal, go the desired parent directory and type the `git clone` command, then use `CTRL + SHIFT + V` to paste in the address and then hit `Return`, this will clone the forekd repo down to your local machine.

`git clone git@github.com:your-username/wdb-get-good-with-git.git`

----
## Setting The Upstream <a id="upstream"></a>

Before starting any work, it is advisable to set the upstream for the fork. This will allow you to fetch and pull changes down from the original repo, so you can deal with any conflicts before making a pull request.

![Screenshot](./images/githubGuide_upstream.png "Screenshot")

Back in the original GitHub repo (not your forked version), click on the 'Code' button, this time copy the https text.

`git remote add upstream https://github.com/jjaimealeman/wdb-get-good-with-git.git`

You can check the remote has been added by using the `-v`/`--verbose` flag:

```shell session
your-username@host:~/dev/wdb-get-good-with-git $ git remote -v
origin	    git@github.com:your-username/wdb-get-good-with-git.git (fetch)
origin	    git@github.com:your-username/wdb-get-good-with-git.git (push)
upstream	https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)
upstream	https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)

```

----

## Working On The Repo <a id="editing"></a>


----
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
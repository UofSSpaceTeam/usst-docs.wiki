This page will walk you through how to use git. The goal is to teach you
everything you need to contribute to our team and follow are workflow. Nothing
more, nothing less.
I will be using git on the command line, as it is the most stable and feature
complete way to use git, and you can copy and paste the commands to your shell
:wink: . If you want to you can try using a graphical front end to git, but
keep in mind that we have had issues with some of them in the past, and not all
of git's features will be accessible.

Windows users can install git here: [https://git-scm.com/download/win](https://git-scm.com/download/win). This comes with both a gui program as well as a "git-bash" program. Use the git-bash program for this tutorial.

-------------------

## Introduction to Git
More detailed documentation for git can be found at [git-scm](https://git-scm.com/documentation).
If you feel inspired, please read through any chapters that seem relevant to our
work flow. It is also recommended that you create your own repository for
testing and practicing git and Github.
This tutorial will explain only what you need to know for working with the USST,
and is the only required reading (along with the page on our git workflow).
The link above is totally optional, but encouraged.

### What is Git?
Git is a version control system (VCS) that keeps track of the changes made to
software. There are three key features about git that make it different from
other VCS programs:
- Repositories are distributed
- Branching is easy
- Git tracks changes to your code, not files.

I'll explain what both these points mean soon. Basically, git is like an
advanced backup system, but instead of just keeping a database of previous
versions of your files, you manually take snapshots of your code each time you
make changes (this can be as often as you need), you write descriptions of what
each change was and why it was made, and multiple people can do this _without
messing up eachother's work_. Unfortunately, if you don't know how to use git,
it is easy to accidentally mess up your work, or even other people's work, hence
why the lengthy tutorial. Stick with me, it's not that hard once you learn it :smile:.


## 1. Clone a repository.
~~We will be messing around in the [usst-github-testing](https://github.com/UofSSpaceDesignTeam/github-testing.git) repo.~~ It may be easiest to create your own repository. In the upper right hand corner, there is a '+' menu; Click it and select "New Repository".
On the home page of the repo, there is a button to clone the repo. Copy the URL
that is displayed when you click it.
Open a command line prompt and navigate to a directory (folder) that you want to
work from. Enter:

```git clone <url>```

and replace <url> with the URL of the repo that you copied (it's not the same as
the url of the website).
This will create a __local__ version of the github-testing repo on your
computer. Changes made on your computer will not be seen by other people until
you "push " them to Github (more on that later).

After you have the repo cloned, move into that directory/folder by typing:

```cd <name-of-repo> ```

## 2. Make changes to the code.
This is the basic process of how changes are made with git:
- Make changes with text editor/IDE.
- Add changes or new files to git.
- Commit them to git.
- Repeat

The next few steps will explain these in detail

Before we make changes to the code, enter ```git status```.
The shell should respond with the following (you will get different output if you just created your
repo, and there is no code on Github yet:

```
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working tree clean
```

We'll talk about branches later, but note the third line says.
Lets create a new file. With the text editor of your choice, make a new file and
write something in it.


## 3. Add changes
Now enter ```git status```. You should get something like:

```
On branch master
Your branch is up-to-date with 'origin/master'.
Untracked files:
  (use "git add <file>..." to include in what will be committed)

        Carls-test.txt

nothing added to commit but untracked files present (use "git add" to track)
```

git realises that you made a new file, but have not added it to be tracked by
git. As the git output states, we can use "git add" to tell git to track it.
Enter ```git add <name of file>``` replacing <name of file> with the name of the
file you created in the previous step.
Entering ```git status``` should now output:

```
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   Carls-test.txt

```

Now git has your change in the "Staging area". As you work on changes, you use
the ```add``` comand to mark the changes you want in the next commit. I tend to
use a shortcut to combine the adding and commiting stages, but everytime you add
a new file, you must use ```git add```. Read chapter 1.3 in the book linked at
the begining of the tutorial for a more accurate description of what is going on
here.

## 4. Commit changes
Now that you have a change added to the staging area, it is time to commit this
change to git. Commiting is like taking a snapshot of the code in it's current
state. One important feature of commits are commit messages. When you commit
your changes, you will attach a message telling everyone what the change was. We
don't want to have to read every line of your code to find out what you did, so
make sure you give a brief, high level summary of what you did and why. Perform
a commit by entering the following:
```
git commit -m "Added <name of your file>"
```
As always, replace <name of your file> with the name of the file you created
earlier. Git will print out something like:

```
[master 90a7113] Added Carls-test.txt
 1 file changed, 1 insertion(+)
 create mode 100644 Carls-test.txt
```

The first line states what branch the commit was on (master), and the
hexidecimal number is the first bit of the hash code of the commit. Every
commit has a unique hash code, and this is how we can identify commits when we
want to roll back to them later on.

The second line tells us how many changes were made, as well as the type of
changes.

I forget what the third line means, so it's not important. Read the
official documentation if you're currious :wink:

It is important to note that the -m option allows you to specify a message to you commit.
Commit messages are important as they summarize the changes you made, letting other developers
know what is going on without having to read the code line by line. If you forget the -m option,
git will open up a text editor called vim for you to write a commit message. If you've never used vim,
look up a basic tutorial (maybe I'll write one later if people want), and just know that you:
1. Enter Insert mode by pressing the "i" key.
2. Type your commit message.
3. Exit Insert mode by pressing the "Escape" key.
4. Type ```:wq``` and hit Enter/return. 

Enter ```git status``` again and you should get:

```
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)
nothing to commit, working tree clean
 ```

This is pretty much the same as when we started, but git tells you that your
local repo is ahead of the one on Github. We'll fix this after we've made a few
more changes.

## 5. Repeat the process
Make a modification to the file we made. It doesn't matter what it is.
When you're done, the command ```git diff```
displays the changes that have been made since the last commit. For me it looks
like:

```
diff --git a/Carls-test.txt b/Carls-test.txt
index 40e50fa..427132a 100644
--- a/Carls-test.txt
+++ b/Carls-test.txt
@@ -1 +1,2 @@
-Testing for the git tutorial
+Testing for the git tutorial.
+Adding more text.
 ```

 The output is a bit cryptic, but basically the lines beggining with '-' are
 deletions, and lines beggining with '+' are additions. I added a period to the
 first line, and the line "Adding more text" was a whole new line that I added.
Running ```git status``` produces:

```
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   Carls-test.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

Git knows about the file "Carls-test.txt" already, but it noticed that it was
changed since the last commit, and gives us some options of what to do. We've
seen ```git add``` already, but the other useful command is ```git checkout --
<file>```. As git describes, this will discard the changes made to <file> since the last
commit. This is useful if you've messed things up and want to throw it away and start over.

We could use ```git add``` to stage this for the next commit, but instead I will
use a shortcut. The command ```git commit -a``` adds all the changes (provided
the files containing them have previously been added to git), and performs a
commit. I will run the command ```git commit -am "Fix typo and add more text."```
to commit this change.

## 6. Push your changes upstream.
Now that we have made some changes, lets get this on Github. This step is easy.
Simply run ```git push```. This will push the branch you're currently in
(master) to the remote named "origin". Knowing about how remote repositories
work in git is not necesarry for the day to day usage that you will be doing, so
I'll leave that to research on your own if you're interested. Here is my
output for ```git push```:

```
Username for 'https://github.com': ottopasuuna
Password for 'https://ottopasuuna@github.com':
Counting objects: 6, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (6/6), 639 bytes | 0 bytes/s, done.
Total 6 (delta 0), reused 0 (delta 0)
To https://github.com/UofSSpaceDesignTeam/github-testing.git
   fb338f9..b51b113  master -> master
```

If you cloned the repo with HTTPS (which is the default), it will prompt you for
your github username and password. You can look up how to configure git to
remember your credentials for a period of time, or set up and use SSH keys to
bypass passwords altogether. I use the latter method, but it's beyond the scope
of this tutorial. Talk to me (Carl) if you want to do this and need help.

## 7. Pull new changes from upstream
**NOTE: I usually pull first before I push. I used the opposite order for this tutorial to make it flow better.**

As other people push changes to the master branch on Github, you will have to manually
update your own local copy. This is also simple by running ```git pull```.
This is actually performing two actions: ```git fetch``` and ```git merge
orign/master```. You've heard me mention branches several times in the
tutorial, and don't worry; The next section finally explains what they are and
how to use them. ```git fetch``` downloads the latest version of the remote
branch, and the git merge command merges the changes of the remote branch into
your local branch. This is explained below, so just ignore it for now. I bring
this up because sometimes you will update your local repo with ```git pull```,
and have to deal with a "merge conflict". This happens when someone else changes
the same things that you did, but changed it differently. This is where git gets messy and hard
to use. If you thought the process of committing was annoying, merge conflicts
are worse! Luckily, we have a git workflow as described in [this wiki page](https://github.com/UofSSpaceDesignTeam/rover-software/wiki/USST-git-work-flow).
The goal of a workflow is to eliminate merge conflicts for the average developer,
and prevent them for project managers. In our workflow, you will be working and
pushing code from a different branch than the one you pull from, so merge
conflicts from ```git pull``` should be minimal, and you shouldn't need to worry
about it's dual action nature.

I included that wall of text to lead into branches, because while you can
technically use git without using multiple branches, they are so central to git
that you'd be crazy not to. That meens that the USST electrical team has been
crazy for 1.5 years now (or maybe just lazy).

## 8. Branches
If commits are snapshots representing different iterations of your code, branches
are groups of commits that represent different version of your code base.
Branches allow you to develop multiple versions of a software project in
parallel. We can visulaize code as a stream of commits in a timeline:

```
A--B--C--D--E--> master
```

One timeline equals one branch. If we add another branch our code could look
like this:

```
A--B---C--G--> master
   \
    D--E--F--> feature-one
```

In the above tree, the branch "feature-one" branched off of the master branch at
commit B. "feature-one" has commits A and B, and adds D,E,and F, which are
exclusive to "feature-one", and are not present in "master". Development
continued in "master" with commits C and G, which are exclusive to "master", and
are not present in "feature-one". We now have two versions of the software being
developed in parallel. This is useful because while we are working on our
feature branch, our code isn't being messed up by other peoples work. Once the
developer of "feature-one" feels their work is ready to be included in master,
they can merge "feature-one" into "master":

```
A--B---C--G---H--> master
   \         /
    D--E--F--
```

Here, commit H is a "merge commit". It doesn't represent new code changes, but
represents the changes from "feature-one" being merged into the "master" branch.
While conflicts can occur at the merge stage, this typically only happens once
at the end of the feature development so we can deal with any issues all at
once. If we used one branch that we frequently updated, we could run into conflicts
multiple times during development which would distract us from our work and
make the commit history messy. Further more, having multiple branches means that
we can keep the master branch in a state that is always working, and only
completed (hopefully) bug free code is added.

Lets create a branch: ```git checkout -b carl-branch```

```git checkout``` moves you to another branch, and the -b flag creates the branch
if it doesn't already exist. Replace "carl-branch" with what ever you want.
Git will output:

```
Switched to a new branch 'carls-branch'
```

Now create a new file, add some text to it, and commit it to git. Make any other
changes you feel like.
Here is a slick command to view the history of the git repo along with it's
output:

```
git log --oneline --decorate=short --graph --all


* 00332fc (HEAD -> carls-branch) Modifications to Carls-branch-test.txt
* ee9975c Added branch text file
* b51b113 (origin/master, origin/HEAD, master) Fix typo and add more text.
* 90a7113 Added Carls-test.txt
* fb338f9 Create README.md
```

HEAD is where you currently are in the line of commits. This lists commits from
most recent to least recent. As you can see the branch I created "carls-branch"
has two commits, and then comes the master branch. The master branch is two
commits behind carls-branch.

Lets go back to the master branch and make changes there: ```git checkout master```.
Using ```git checkout``` without the -b flag switches you to an already existing
branch. You will notice that the file you created in the other branch is no
longer there. Make a modification to the file you made at the beginning of the
tutorial, and commit it. Lets use the same ```git log``` command used above:

```
git log --oneline --decorate=short --graph --all

* e886fb2 (HEAD -> master) Add tests for branching.
| * 00332fc (carls-branch) Modifications to Carls-branch-test.txt
| * ee9975c Added branch text file
|/
* b51b113 (origin/master, origin/HEAD) Fix typo and add more text.
* 90a7113 Added Carls-test.txt
* fb338f9 Create README.md
```

This time, we can see how commits ```ee9975c ``` and ```00332fc ``` branched off
of master, while master kept going with ```e886fb2 ```.

## 9. Pull requests
Lets push this branch to Github. Checkout the branch you made with ```git
checkout carls-branch```, and run ```git push -u origin carls-branch```.

```
Username for 'https://github.com': ottopasuuna
Password for 'https://ottopasuuna@github.com':
Counting objects: 6, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (5/5), done.
Writing objects: 100% (6/6), 677 bytes | 0 bytes/s, done.
Total 6 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), done.
To https://github.com/UofSSpaceDesignTeam/github-testing.git
 * [new branch]      carls-branch -> carls-branch
Branch carls-branch set up to track remote branch carls-branch from origin.

```

This pushes your branch to github, and sets your local branch to "track" the
remote one. If you want to push more updates to your branch, you can simply run
```git push``` from your branch.

If you go to the github page for the github-testing repo, you will see a yellow
bar with the branch you just pushed. Press the "Compare and pull request"
button. This will bring you to a page to create a pull request. There should be
two drop down menus: base and compare. For "compare", select the branch you
made, and for "base" select master (this should be the default). Base is the
branch you want your changes to be merged _into_. Add a title describing what
your branch does, and add more descriptions in the comment (These can be bogus
for this tutorial repo). Click the button to submit the pull request.

Now your code can be reviewed by other members of the team, just in case you
forgot something. When the rest of the team feels your branch is ready, one of
the senior members will merge and close your pull request. We hope that this code
review process provides a valuable learning experience for _all_ of us, and
increase the stability of our software significantly.

### Optional
For this testing repo however, I will show you how to do your own merges.
**Don't do this for the rover-software or rover-webui repos**. Github has a
single-button solution to merge pull requests, but we'll do this from the
command line to get a better understanding of what's going on. From the branch
that you made, run ```git merge master```. I got the following:

```
Merge made by the 'recursive' strategy.
 Carls-test.txt | 2 ++
 1 file changed, 2 insertions(+)
```

This updates your branch with the changes made in master. If you only edited
files you created, you shouldn't run into issues. Git log should show something
like this:


```
*   56a911d (HEAD -> carls-branch) Merge branch 'master' into carls-branch
|\
| * e886fb2 (origin/master, origin/HEAD, master) Add tests for branching.
* | 00332fc (origin/carls-branch) Modifications to Carls-branch-test.txt
* | ee9975c Added branch text file
|/
* b51b113 Fix typo and add more text.
* 90a7113 Added Carls-test.txt
* fb338f9 Create README.md
```

There is a new commit created by git to mark the point where the changes in
master got merged into your branch. Now checkout the master branch and run
```git merge --no-ff carls-branch```. This will take the changes from your
branch, and merge them into the master branch. The --no-ff option tells git to
not use a "fast-forward" strategy. You can read up on fast-forwarding in the
official documentation, but for now just know that without fast forwarding, git
will create another commit to mark the point at which code from the carls-branch
branch got merged into the master branch. We want this because it gives valuable
history as to how code was added to the master branch. Here is the output I got:

```
Merge made by the 'recursive' strategy.
 Carls-branch-test.txt | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 Carls-branch-test.txt
```

Here is the git log result:

```
*   47ceb27 (HEAD -> master) Merge branch 'carls-branch'
|\
| *   08fcfa1 (carls-branch) Merge branch 'master' into carls-branch
| |\
| |/
|/|
* | e886fb2 (origin/master, origin/HEAD) Add tests for branching.
| * 00332fc (origin/carls-branch) Modifications to Carls-branch-test.txt
| * ee9975c Added branch text file
|/
* b51b113 Fix typo and add more text.
* 90a7113 Added Carls-test.txt
* fb338f9 Create README.md
```

This doesn't look too pretty on the command line, but the graph on Github of
this makes it easier to see what was going on. Commits started in master,
branched off into carls-branch, and then the changes made in master after the
branching were merged back into carls-branch and the whole thing was merged back
into master. Explaining this in words is confusing, sorry. Push your local
branches (master and carls-branch in my case).

On the Github page, go to the Graphs/Network tab. You should see your branch
merging at the right-most end. Thats it, you've successfully created a branch
and merged it in git! This tutorial used the instructions that Github shows to
merge from the command line, and there definately other ways of doing it. One
annoyance about this method is the unnecessary "merge commits": Two for each
time we merge. There are methods such as rebasing that prevent these commits, to
create a nice clean git history. They can mess things up if not used properly
however, so I did not show them here. You could also skip the first step where you
merged master with your branch.

Again, do not do this merge process yourself for repos other than
github-testing. Senior members and/or team leads will deal with the merging of
rover code.

## 10. Next steps
Read the official documentation to learn how to delete the branch you created,
as it's safely merged with master and is not needed anymore. Now that you know
how to use git, read our [USST workflow](https://github.com/UofSSpaceDesignTeam/rover-software/wiki/USST-git-work-flow).

you may have very little to no clue of what git is, or does. if so this page is for you. and if you don't like reading, you can also watch this [video](https://youtu.be/hwP7WQkmECE?si=HaKg3BCiabzjubnO) by FireShip (Additional resources at the [bottom](https://github.com/HeapasS420/BearPack/wiki/What-is-git#additional-learning-resources)).

## What is a Version control System
Think of a version control system as a sophisticated tool for Tracking Changes, and Version History for any kind of work, not just a single document. A great way to picture it is like working on a shared Google Document, but with far more power and control.


## What is git
Git is the name of the specific software that does this job. It's the most popular version control system in the world, used by millions of developers, writers, designers, and mod-pack developers. Here’s how it works at a high level.


### Your Project's History
Git organizes your project's history as a series of moments in time. Each moment is called a commit. A commit is a snapshot of your project at a specific point, It contains all the files and a message from you explaining what you changed and why.


to manage a projects history git uses a few simple powerful ideas.


**1. The Repository (or "Repo")**

This is the project's home. It’s a folder in your project that contains all your files and the entire Git timeline of changes. You can have a repository on your own computer (a local repo) and a copy on a server like GitHub (a remote repo) for sharing.  
  

**2. Working Locally**

This is one of Git's best features. The entire history and all of Git's tools live on your computer. This means you can:
 
* Look at any previous version of your project.
* Create new commits to save your work.
* Experiment with new ideas.

You can do all of this **without an internet connection**, completely independent of the remote repo. It’s fast and private.  
  

**3. Pushing and Pulling**

When you're ready to share your work with your team, you connect to the remote repo.

* `push`: You send your new commits from your local repo to the remote repo. You're "pushing" your changes out to the team.
* `pull`: You get any new commits from the remote repo that your teammates have pushed. You're "pulling" their changes into your local copy to stay up to date.  
  

**4. Branching and Merging**

This is how you work on new ideas without breaking the main project.

* `branch`: You create a separate, independent timeline from the main one. Think of it as a personal sandbox or a "what if" scenario. You can work on this branch, making commits, and it won't affect the stable main branch until you're ready.
* `merge`: When your work on the branch is complete, you can merge it back into the main branch. Git is smart about this, combining your changes with the main branch.

You can imagine how this might be useful, say you make a change and everything breaks, all you have to do to revert the changes is switch back to main branch.  
  

### Putting It All Together
A typical workflow looks like this:

1. You pull the latest changes from the team to make sure you're up to date.
2. You create a branch to work on a new feature.
3. You do your work, saving your progress along the way with commits.
4. When you're done, you merge your branch into the main branch.
5. Finally, you push the updated main branch to the remote repo so everyone else can get your new feature.

## additional learning resources:
* [Official guide](https://git-scm.com/learn)
* [Git Tutorial For Dummies](https://youtu.be/mJ-qvsxPHpY?si=l0XX2Dsh4sIrng97) -- by [Nick White](https://www.youtube.com/@NickWhite)
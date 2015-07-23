### Working with Github:

_Attention: This is a RAW version, and there isn't any pictures now Update soon._

There is some things to know if you want to collaborate on Github without having a real mess to repair each time that you commit a thing (I speak from experience).

I am not a "Master user" on Github, but it's true that I registered some time ago…
Well, all this to say that Github is pretty tricky sometimes, and then I share with you some things that I've seen when working with the website and the desktop app'.

### 1. Working on the Github platform:

Like you surely know, Github is a collaborative platform for developers, but it can be used in many way if it involve a project that use "text-based content".

It will have some issues anyway, first here's some rules to try to avoid the common "Conflict" that require the use of "Git Shell" to resolve (and do many messy things).

**What is a conflict?**

It's what happen when one file have the same lines edited more than one time, by one or more users, when it happen you can't send files to the Branch that have the issue.

**What can we do to resolve it?**

You need to open the Git-Shell from the desktop app', and follow the instructions (I will add theses instructions here later).

**And what the Resolving with Git Shell do?**

It will merge all conflicted data into the same file, you will see all content from the users into the same file, and then repair manually while editing.

<hr/>
After some info on the most common issue, you need to know how to collaborate, and there is some rules to.

  1. Never edit the Master branch manually, it can show a conflict when we update it later.

  2. Don't edit the Branch of another person than yourself, it can cause a conflict too, and it's easier to manage the collaboration like this.

  3. Try to not edit the same files with the desktop and web app at the same time, it can cause unexpected issues. Then when you launch the desktop app, start by Syncing all data.

  4. Never delete your Branch after a pull request, except if you don't want to contribute anymore.

<strong id="CreateOwnBranch">Creating your own Branch</strong>

Before all you need a way to contribute, without erasing the work of others, and will displaying what you've contributed, you need a Branch.

It's fairly easy to create your branch, all you need is a Github account, here's how to do it:

1. Got to the Repository of the project, and select "Create a new Branch", then Give it your **Displayed Name on Github** (Not your login credentials!, you can edit this in your settings).

2. Edit a file in the Repository, and at the bottom select "Create a New Branch", you'll rediscover the features of the first example.

3. Using the desktop App', all you have to do is cloning the repository (see the chapter "2. Working with the desktop app"), Select the project repo', click on the name of the branch that have a little down-arrow at the right, select "Manage", and at the right of the Branch name you'll see a little "+", click on it where it's after the Master Branch, and give a name to your new Branch. All set ! You can now make the needed changes, and don't forget to publish your branch too (it will appear where the "Sync" button is, and revert to sync after submission).

If possible try to make a Branch based on Master, but start by contacting the Original Author on Github, to know if an update is on it's way.  
The files will be updated immediately to let you contribute with the last data.

<strong id="Contributing">Contributing</strong>

Github use a collaboration system based on individual releases, theses releases regroup all the last changes and a specific identifier, theses are called "Commits".

>A commit is created when:

> + You want to update one or more file.
> + You want to create a "Pull Request" of your Branch.

When you make changes to a file - on the web based app - you need to commit the changes of each files, using the desktop app can do this in a grouped way.

<hr/>
### 2. Working with the desktop app:

It's harder to work with it, for example you don't have the real-time preview of your work, but you'll see all the repository files on your desktop, in a specific directory, and it's much easier to create directories structures like this, or make quick edit.
If we worked on a Software development, we will be able to share all the source code keeping the same structure.

Sometimes it's simpler to have the files on dekstop, you can commit the changes directly and the app detect any changes, you don't need to commit the files one by one, instead you release a full group of changed files.

But you need to pay attention of each things to sync, and always follow the rules in **1.Working on the Github platform**, if you don't want too much problems.

For working with Github Desktop, you need to **Clone** the Repository on your desktop, it will save the data in a folder named "Github" usually in your Documents folder.

**To do this:**
1. Use the "Run…" command (Keybind Windows+R), and paste this command:  
github-windows://openRepo/https://github.com/JpotatO/CtrlPaint_Helper-Website-Collaboration.git

It's all, you can now follow the <a href="#CreateOwnBranch">**Creating your own Branch**<a/> described in the first chapter of this guide.

The Repository will be created in the Github folder, and from there you can start your branch and work like you want. 
 
<hr/>
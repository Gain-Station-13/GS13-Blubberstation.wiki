This page will guide you on how to configure git, VSC and BYOND to contribute to the GS13 repository (or in fact, any other SS13 codebase).

If you're interested in contributing to the wiki, please read [this article](https://gist.github.com/omaraboumrad/35654da0a376c57a2e0ab4d92ad0c339).

# The initial setup

This section will assume that you are starting from an almost fresh install of windows 10: no git/github, no VSC, never coded before. The 3 sections here can be performed in any order.

## Visual Studio Code (VSC)

You must download [Visual Studio Code](https://code.visualstudio.com/) from Microsoft's website. If you really despise Microsoft, you may consider downloading [VSCodium](https://vscodium.com/) instead, which is an open source project without the telemetry featured in original VSC (which on itself can be turned off in the settings).

In any case, once you download it, you will require these extensions:

- [DreamMaker](https://marketplace.visualstudio.com/items?itemName=ss13.byond)

- [DreamMaker Language Client](https://marketplace.visualstudio.com/items?itemName=platymuus.dm-langclient)

- [SS13 Build Flags](https://marketplace.visualstudio.com/items?itemName=ss13.ss13buildflags)

- [DMI Editor](https://marketplace.visualstudio.com/items?itemName=AnturK.dmi-editor)

This one is used to run unit tests, particularly useful if you have a problem with one and you need to test locally before pushing it to the repo.

- [Tgstation Test Explorer](https://marketplace.visualstudio.com/items?itemName=Donkie.vscode-tgstation-test-adapter)

This one is used to write AI behavior trees.

- [BehaviorTreeG](https://marketplace.visualstudio.com/items?itemName=BehaviorTreeG.behaviortreeg)

These should provide you with the tools necessary to use VSC to (almost) its full potential when writing DM code.

## Git/GitHub

To properly contribute to the repo, you will require a GitHub account and have Git installed on your PC.

You can download Git here: https://git-scm.com/

You may consider also downloading GitHub Desktop, which may be more useful to you: https://desktop.github.com/download/

Once you have done that, you will have to create a fork of our repo. Go to its GitHub page, and near the upper right corner, find the **fork** button.

<img src="images/Beginner-contributor-guide/forking.png"/>

Follow the steps of creating your own fork, making sure to select the **Copy the DEFAULT branch only** option (this is not required, but recommended, you MOST LIKELY won’t need other branches - and when you do, you’ll probably be able to get them on your own).

When you’re done, you should be brought to a page of your fork - that is, a repo that you own, connected to our main repo. The page should look something like this:

<img src="images/Beginner-contributor-guide/finished_fork.png">

Note the **forked from Gain-Station-13/GS13-Blubberstation** link, indicating that it is a fork of the server repo.

## BYOND

As of the time of writing this (20.08.2026) the best BYOND version to try and compile the codebase is **516.1685**. Debugger support is also available for the newest (as of time of writing this, **516.1687**) version of BYOND, but it doesn't seem to come bundled with the VSC extensions yet. For more information, ask Swan.

You can find BYOND versions here: https://www.byond.com/download/build/

# Setting up the repo

Once you have completed the above steps, it is now time to download the repo. Go to the page of your fork and press the big green **Code** button, and copy the link in the **HTTPS** tab.

<img src="images/Beginner-contributor-guide/cloning_the_repo.png">

Go to the directory in which you wanna place the FOLDER in which the repo will be, **shift+right click**, and select **Open powershell terminal here**. Then, input the command `git clone URL_YOU_HAVE_COPIED`. This will begin the process of downloading your repo onto your PC.

Once you have done that, open VSC in the folder the repo has been downloaded to. Click the cog on the lower left, navigate to settings tab, workspace, extensions, DreamMaker Language Client Configuration. Find the **DreamMaker: Byond path** setting, and input the path to your BYOND installation folder, like this:

<img src="images/Beginner-contributor-guide/byond_path.png">

Go to the user tab, find the same DreamMaker Language Client Configuration setting, and make sure you have **Auto Update** enabled.

<img src="images/Beginner-contributor-guide/dm_auto_update.png">

Next, open up the inbuilt VSC terminal, and type in `./BUILD.bat`. This will download some additions needed to compile the repo. If it fails, don’t worry - close the terminal and open a new one.

# First proper compilation

Now, go into the **Run and Debug** tab on the left, and make sure you have the **Launch DreamSeeker** option enabled. Then, press **F5**, and the repo should compile properly!

Now, if after doing that, you are greeted with something similar to this:

<img src = "images/Beginner-contributor-guide/runtime_error.png">

You have now been introduced to the debugger. This is a runtime error, and you should not be alarmed that it appeared (for now). This means the program has found a non-critical exception, and is now paused its execution to let you know what broke and where it broke (as well as all the events that lead to the accident). For your first compilation, you really just want to ignore it, so go to the **Run and Debug** tab, unfold the **Breakpoints** section, and untick the **Runtime errors** button: 

<img src = "images/Beginner-contributor-guide/breakpoint.png">

Then, simply press the play the Play button on the debugger gizmo that appeared somewhere in your VSC window:

<img src = "images/Beginner-contributor-guide/gizmo.png">

The game should now initialize properly.

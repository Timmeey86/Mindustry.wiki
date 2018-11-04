This article is intended for developers who want to compile mindustry on their own, but don't know much about Git, Gradle or IntelliJ IDEA. If you know about these things, the information in [the readme](../blob/master/README.md#building) is probably sufficient.

## Prerequesites

You need to have the following things installed (they are pretty standard for open source Java projects):
* [Java SE Development Kit (JDK) 8:] (https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Git] (https://git-scm.com/downloads)
* [IntelliJ IDEA] (https://www.jetbrains.com/idea/download/) (If you want to use Eclipse instead, feel free, but you may need to do additional work.)

Additionally, a GitHub account is highly recommended. This guide will assume you have one.

## Getting a local copy of the source code (Windows Guide)

1. After logging in to GitHub, go to https://github.com/Anuken/Mindustry and click the "Fork" button in the top-right corner.
1. Click on "Clone or download" and copy the link
1. In Windows explorer, right-click a folder which shall get a subfolder with the Mindustry code and select "Git GUI Here" in the context menu. (Yes, it's possible through the command line, too, but this won't be described here).
1. Click "Clone Existing Repository",enter the cloned link (should end with Mindustry.git) as source location and "Mindustry" as target directory and then click "Clone".
1. Wait for like 5 minutes. Unfortunately, you currently don't seem to get any progress in the GUI.
1. Close the Git GUI.

## Setting up your repository clone

In order to properly work with the repository in future, there are a couple of things to do.

1. Open the Git shell / command line / terminal at your repository clone (i.e. the "Mindustry" folder) and type<br />
`git remote -v`.<br />
You will usually get output like this:
> origin  https\://github.com/YourGitHubName/Mindustry.git (fetch)<br />
> origin  https\://github.com/YourGitHubName/Mindustry.git (push)
1. This basically means, in your git commands, you can refer to your Fork of Mindustry as "origin". However, sometimes we want to pull updates from the original repository into our own (this won't be automatic). This means we need to add another remote to the original repository. Usually, people call this `upstream`. We do this with the command<br />
`git remote add upstream https://github.com/Anuke/Mindustry.git`
1. Type `git remote -v` again and check the output. You will see that git now knows about both `origin` and `upstream`


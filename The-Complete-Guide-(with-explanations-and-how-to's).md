All you can ever need to know for creating, developing and releasing packages.

# Table of Contents
**[Section 1 - Basics](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#section-1---basics)**
- [How the Package Development System works](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#how-the-package-development-system-works)
- [SmartGit Setup](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#smartgit-setup)
- [Initial Repo Setup](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#initial-repo-setup)
	- [Setup a Submodule (ie. the different Package-projects) for development from SmartGit](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#setup-a-submodule-ie-the-different-package-projects-for-development-from-smartgit)
- [When working on Packages](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#when-working-on-packages)

---

**[Section 2 - Developing and Releasing your own Packages](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#section-2---developing-and-releasing-your-own-packages)**
- [How to add a new Package](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#how-to-add-a-new-package)
- [Adding your packages as dependecies in your work-projects](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#adding-your-packages-as-dependecies-in-your-work-projects)
	- [More info on how to specify a specific version of your package](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#more-info-on-how-to-specify-a-specific-version-of-your-package)
- [Creating a "tag" to make a release-version](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#creating-a-tag-to-make-a-release-version)

---

**[Section 3 - Adding and handling Dependencies to other Packages](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#section-3---adding-and-handling-dependencies-to-other-packages)**
- [Nested Dependencies - Adding dependencies in your package to OTHER packages](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#nested-dependencies---adding-dependencies-in-your-package-to-other-packages)
- [Handling packages that have nested dependencies to GitHub-repositories](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#handling-packages-that-have-nested-dependencies-to-github-repositories)

---

# SECTION 1 - Basics

---

# How the Package Development System works
The *Package Development System* is made of 3 parts:
- Packages with their own GitHub repositories
- A "Master Package Development Project" which has *Submodules* for the different Packages
- Work Projects that implement these Packages (through the Unity Package Manager)

The main workflow is this:
- We create an empty package with its own repository. 
- We add that package to the Master Project as a Submodule.
- We develop that package in the Master Project. When it is ready for distribution, we do a release.
- The Work Projects that implement these packages reference the package's GitHub repos through the `Packages/manifest.json`-file by specifying the Package's GitRepo URL, as well as which release-version they need.

**Flowchart:** 
![Flowchart for main package development and usage](https://user-images.githubusercontent.com/10932943/73168338-eae2fc00-40f9-11ea-93fe-057d8e9505df.png)

# SmartGit Setup
Why SmartGit? Well, the main reason for using SmartGit in this package development system is that it gives a very graphical and clear view of how the hierarchies for the submodules within the Master Project look like, and it also makes it really easy to switch between the submodules and the Master Project by just double-clicking their individual repositories.

- Download [SmartGit](https://www.syntevo.com/smartgit/download/) and Install it.
- Open SmartGit 
- When asked, choose "Log-view" for your main window (instead of "File-view").
- Choose **"Free non-commercial use"-option** (the third option)
- Wait for the popup timer to be done (~15 seconds)
- Check the "I have read and agree"-checkboxes and click "Next".

---

**Extra SmartGit Setup stuff**
- Change to Dark Theme by going to `Edit > Preferences > User Interface` and on "Theme:", choose `Dark (independent of system)`.
- Click on "Window > Output" to see what is happening in the background when you do git commands through SmartGit. 
- Arrange the windows/tabs in a logical way (for you).

**This is how my window setup looks like:**
![SmartGit Window Setup](https://user-images.githubusercontent.com/10932943/73072662-d57d9000-3eb5-11ea-8dc1-e7c975e5ad70.png)


# Initial Repo Setup
To work on a package you should work from the Master Development Project (ie. this project). Follow these steps:
- Clone the master project (using SmartGit or GitHub Desktop)
- [Enter the submodule (package) you want to work on](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#entering-a-submodule)
- [Check out the submodule's `master` branch](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#checking-out-the-master-branch)

## Cloning the master project (ie. this project) from SmartGit
- Click on "Repository > Clone..." (at the top left).
- In the "Repository URL"-field, paste this url: `https://github.com/OutHereVR/OutHereSuperTools` 
- Make sure that "Include Submodules" and "Fetch all Heads and Tags" are checked, and that "Check Out Branch" is set to `master`. Click "Next".
- Choose a local path on your machine where you want the project to be (eg. `D:\UnityProjects\OutHereSuperTools`)

**The repository should look like this in the "Repositories" tab (left):**
![image](https://user-images.githubusercontent.com/10932943/73070165-ee834280-3eaf-11ea-83e1-cea1930ff182.png)

## Setup a Submodule (ie. the different Package-projects) for development from SmartGit
As mentioned before, SmartGit gives a very graphical and clear view of how the hierarchies for the submodules within the Master Project look like, and makes it really easy to switch between submodules and the Master Project by just double-clicking their individual repositories. Now is the time to use this functionality:

### Entering a Submodule
**You need to enter the submodule you want to work in (eg. `com.outhere.core`) to be able to commit, pull and push from it:** 
- Go to the "Repositories"-window/tab 
	- If it's not open, go to "Window > Repositories" (or type the shortcut `Ctrl + Shift + 1`)
- Double click on the submodule under the master git repo (eg. `OutHereSuperTools > Assets/com.outhere.core`: \
![image](https://user-images.githubusercontent.com/10932943/73073545-dd3e3400-3eb7-11ea-891b-c75383caf121.png)

### Checking Out the `master` branch
**IMPORTANT: For the initial setup of a submodule, we need to Check Out the `master` branch of the submodule:**
- To check out the `master`-branch, go to the "Branches"-window/tab and double-click on "Local Branches > master": 
- Double-click here: \
![image](https://user-images.githubusercontent.com/10932943/73073676-21c9cf80-3eb8-11ea-817b-d7116196665f.png)
- Check it out: \
![image](https://user-images.githubusercontent.com/10932943/73073757-56d62200-3eb8-11ea-9e0b-3f5427fcd57f.png)
- After checking out `master`, the graph should update to the latest commit, not just the latest release: \
![image](https://user-images.githubusercontent.com/10932943/73073869-98ff6380-3eb8-11ea-960e-de9f1bd824dc.png)
- Pull one more time for good measure
- You're good to go!

---

# When working on Packages 
**During development:**
- Enter the submodule (ie. the package) that you want to work on.
- Do your commits from the submodule.
- Push these commits from the submodule. 

That way the package's github repository will be updated, and projects using your package will be able to upgrade to the latest version of your package.

---

**When you are done with all your changes:**
- Enter the main git repo (`OutHereSuperTools`)
- The submodule you worked on should have a change: \
![image](https://user-images.githubusercontent.com/10932943/73075673-bdf5d580-3ebc-11ea-9905-8e5a63929f78.png)
- Commit the changes you've made to the submodule
- Push these changes

This will make it so that when a new developer clones the project, they will automatically end up on the latest commit for the submodule you've been working on (eg. `com.outhere.core`), with all the latest changes and features.

---

# SECTION 2 - Developing and Releasing your own Packages

---

# How to add a new Package
For the Unity Package Manager (UPM) to accept a package, each package needs to have a separate GitHub-repo so that the UPM can reference that repo's URL in the project's `Packages/manifest.json`-file. With that reference, the UPM will download the package to the latest commit on that repo. 

This is also why we are using this project (*OutHereSuperTools*) as a "hub"/"master"-project, where we gather all our packages as submodules. That way all the submodules (ie. packages) get their meta-files set correctly by the master unity project. That alone is VERY important, since **if the meta files change, then references in the projects that use these packages will break.**

In addition we will always know if a change in one package breaks something in another package before we send out that to the users.

**Here's an example of when the meta-files haven't been generated properly:**
![image](https://user-images.githubusercontent.com/10932943/72715859-8d870200-3b71-11ea-86fd-bae1a4cf55b9.png)

## Adding a new package to the Master Project

### Step 1: Make a new empty Package Project

Easiest thing to do is to copy the template project and make a new GitHub-repository for it:

Template Project: 
[com.outhere.templatepackage.zip](https://github.com/OutHereVR/com.outhere.myawesomepackage/files/4127492/com.outhere.templatepackage.zip)

---

**How To: Prepare an empty Package**
- Download the [Template Project](https://github.com/OutHereVR/com.outhere.myawesomepackage/files/4127492/com.outhere.templatepackage.zip)
- Make sure that the `.gitignore`-file is correct. Else, replace it with a new one.
- Rename the `com.outhere.packagetemplate`-folder to `com.outhere.yourpackagename`
- Open the `package.json`-file (located in the template's root directory) and edit the `"name"`- and `"displayName"`-variables to your package's name. *Example:*

```json
    "name": "com.outhere.myawesomepackage",
    "displayName": "The OutHere Awesome Package",
```
- *Optional but recommended:* Change the name of the namespace for the default scripts in the template-project to the name of your package. It's good practise to use your new namespace for all scripts you'll create for the package in the future too.
Or you can go wild and just use the main namespace: `namespace OutHere {}` 

---

**Editing the Assembly Definition File in the Runtime-folder**
- We need to edit the `.asmdef`-files to reflect the Package-name change.
- In `com.outhere.templatepackage\Runtime` rename `OutHere.[your-package-name].asmdef` to the name of your package. *Example:* `OutHere.myawesomepackage.asmdef`
- Open the `.asmdef`-file and change its `"name"`-property to the same name as the file. *Example:* `"name": "OutHere.[your-package-name].Runtime"` → `"name": "OutHere.myawesomepackage.Runtime"` 

---

**Now we'll do the same thing for the Assembly Definition in the `Editor`-folder:**
- In `com.outhere.templatepackage\Editor` rename `OutHere.myawesomepackage.Editor.asmdef` to the name of your package. *Example:* `OutHere.myawesomepackage.Editor.asmdef`
- Open the `.asmdef`-file and change its `"name"`-property to the same name as the file. *Example:* `"name": "OutHere.[your-package-name].Editor"` → `"name": "OutHere.myawesomepackage.Editor"`
- Don't worry about the `"references"`-field - it will be set by you in Unity later on, in the Master Project (*OutHereSuperTools*).

---

### Step 2: Finishing up the package and making a git-repo for it:
- Make sure that there are no `.meta`-files anywhere in the package - these will be created by the Master Project (*OutHereSuperTools*) later on.
- Make a git repo with GitHub Desktop / SmartGit and publish it to the OutHere-organization on GitHub.

---

### Step 3: Add the newly created Package Project's repo as a Submodule in the Master Project
- Open a command terminal in the root of the *OutHereSuperTools*-git repository. 
	- Tip: On Windows you can browse to the folder with File Explorer and then type in `cmd` in the path-field (at the top of the Explorer Window). This will open the command terminal in the correct path. Or you can just use the `cd`-command instead: `cd D:\UnityProjects\OutHereSuperTools`
- Now we'll **add** your submodule into a subfolder of the Master Project by using this git command:
```
git submodule add https://github.com/OutHereVR/com.outhere.myawesomepackage.git Assets/com.outhere.myawesomepackage
```
- **IMPORTANT:** Make sure that the submodule's destination path starts with `Assets/`, else it won't end up in the Master Project's asset-folder, which we need for it to give us the correct `.meta`-files and for us to be able to work with it in context with the rest of the packages in the Master Project. 
- Make also sure that the final destination folder of your package is named `com.outhere.[your-package-name]`, else we're gonna have problems when we distribute the package.

That command would clone the submodule into the Master Project. The folder structure should look like this:
```
OutHereSuperTools //ie. the directory where your git command starts in
	Assets
		com.outhere.myawesomepackage
			Editor
				OutHere.myawesomepackage.Editor.asmdef
				YourDefaultEditorScript.cs
			Runtime
				OutHere.myawesomepackage.Runtime.asmdef
				YourDefaultBehaviourScript.cs
```

### Step 4: Fix references for the Assembly Definition Files (.asmdef) of your new package
- In Unity: go to `com.outhere.myawesomepackage\Editor` and click the `OutHere.myawesomepackage.Editor.asmdef`-file.
- Change the "Assembly Definition References"-field to point to your `OutHere.myawesomepackage.Runtime.asmdef`-file.
- When you're done, scroll down in the inspector window and click on "Apply".

Here's a picture on what to set in the Assembly Def-file for the `OutHere.myawesomepackage.Editor.asmdef`:
<img src="https://user-images.githubusercontent.com/10932943/72426529-2e4c7a80-378a-11ea-8f47-7f280266eb07.png">

---

# Adding your packages as dependecies in your work-projects
- Open the `manifest.json`-file located at `YourWorkProject/Packages/manifest.json`
- Under `"dependencies"`, add an entry for your package. To do that add the exact name of your package (ie. the value of the *name*-variable that you specified in the `package.json`-file) and then follow that with the url to the git repository for the package. The entry should look something like this: 
	- `"com.outhere.yourpackagename": "https://github.com/OutHereVR/com.outhere.yourpackagename.git"`

So in our case the *name* would be `"com.outhere.myawesomepackage"` and the *url* would be `"https://github.com/OutHereVR/com.outhere.myawesomepackage.git"` which would give us this entry: 

```json
"com.outhere.myawesomepackage": "https://github.com/OutHereVR/com.outhere.myawesomepackage.git"
```

- **IMPORTANT:** The url **must** end with `.git` for the Package Manager to be able to understand that it's working with a git repo.
- **IMPORTANT:** The *name*-variable **must** match the name that you have specified in the `package.json`-file in the package that you're going to download. Else you're just going to get errors (see the screenshot below).

**This is what happens when the name-variable is incorrect**
![image](https://user-images.githubusercontent.com/10932943/72728106-e2844180-3b8c-11ea-80d9-a7ccbcf70f84.png)

## More info on how to specify a specific version of your package
By just adding the url you'll get the latest *commit* that is up on the github repo, but not necessarily the latest stable *version* that the devs have released. So if you want to specify a specific release-version/tag or commit - you can specify that by adding a hashtag (`#`) after the `.git` in your url, which is then followed by the identifier for your release/tag or commit. Example:

Getting (release) version `1.0.5` of `myawesomepackage`:
```json
"com.outhere.myawesomepackage": "https://github.com/OutHereVR/com.outhere.myawesomepackage.git#1.0.5"
```

Getting a specific commit through its hash-value:
```json
"com.outhere.myawesomepackage":"https://github.com/OutHereVR/com.outhere.myawesomepackage.git#3c8d473c15c72a3fb7d1545b9ce7cd86e6831c90"
```

**Here's an example-snippet for how your work-project's `manifest.json`-file could look like:**
```
{
  "dependencies": {
    "com.outhere.core": "https://github.com/OutHereVR/com.outhere.core.git",
    "com.outhere.wrongnamepackage": "https://github.com/OutHereVR/com.outhere.myawesomepackage.git#1.0.5",
    "com.unity.textmeshpro": "2.0.1",
    "com.unity.timeline": "1.2.6",
    "com.unity.modules.tilemap": "1.0.0",
    "com.unity.modules.uielements": "1.0.0",
    etc
    }
}
```

# Creating a "tag" to make a release-version
So a "release-version" is just a fancy name for git "tags", which in turn are just human readable names for a specific git revision (eg. a commit). They are mostly used to easily identify and find specific points in history, instead of searching for the 40-character long unique (and random) hash-code that each commit has. So when you're doing a release-version you're just saying that at this commit here (or the latest commit on the active branch) the project is stable and ready for release --> let's **tag** this state so that we more easily can find it later.

Here's a pretty good and concise description of what tags are (and how revisions work in git) if you wanna learn more:
http://dionisev.com/2016/03/git-revisions

## Final note about version numbers
Unity has decided to go for the "SEMVER"-versioning system, which means that all releases should follow this syntax: **MAJOR.MINOR.PATCH**

*From the Unity Docs:*
> Semantic Versioning expresses versions as **MAJOR.MINOR.PATCH**, where **MAJOR** introduces one or more breaking changes, **MINOR** introduces one or more backward-compatible API changes, and **PATCH** only introduces bug fixes with no API changes at all.
>
> When you begin to develop a package, start the version number at `0.1.0`. The MAJOR version number `0` is reserved for packages in their initial development phase. During initial development, package APIs change often, frequently in a breaking manner, so keep the **MAJOR** version number at `0` until you consider your package stable enough and ready for use in production.
>
> After a package is officially in production, increment the **MAJOR** version to `1`. 

Read more on it at the [Unity Docs](https://docs.unity3d.com/Manual/upm-semver.html).

## How to add a tag to make a release version
So now it's time to add our tag to make our first release. It can be done through the command line, through a visual client such as SmartGit or right here on GitHub.com. We'll go through all of these methods here.

---

**Add a tag via GitHub**
- In your web browser, go to the root of the github-repo (ie. in our case `https://github.com/OutHereVR/com.outhere.myawesomepackage`).
- Click on the "Releases"-tab
- Click on the "Draft New Release"-button
- Add the version number for the tag/release (eg. `1.0.5`)
- Add a longer description of what features/changes were introduced in this version
- The change is automatically pushed. 

---

**Add a tag via command line:**

Use this command to add your tag:

```
git tag version-name-for-release
``` 

So a real version would look like this: 

```
git tag 1.0.5
```

And don't forget to push the tag to the origin (ie. github) using: 

```
git push
```

---

**Add a tag via SmartGit:**
- Go to `Branch > Add Tag...` 
- Add the version number for the tag/release (eg. `1.0.5`)
- Add a longer description of what features/changes were introduced in this version
- Push the tag to the origin (ie. github)

---

# SECTION 3 - Adding and handling Dependencies to other Packages

---

# Nested Dependencies - Adding dependencies in your package to OTHER packages
Sometimes a package that you're developing will need to use other pre-existing packages to create some functionality. One example would be if you do a package called `MySickTimelines` with a bunch of cool *Unity Timeline*-assets, then `MySickTimelines` will need to use Unity's "*Timeline*"-package (`com.unity.timeline`) for it to function properly --> thus `MySickTimelines` will need a dependency of its own to the official *Unity Timeline*-package. 

This will in turn mean that the Work Project which implements the `MySickTimelines`-package will also need to download/have access to the official *Unity Timeline*-package, so that `MySickTimelines` will be able to work properly. This is called having "nested dependencies". 

The Unity Package Manager (UPM) handles nested dependencies pretty good, as long as the nested dependency is for an Official Unity Package. Unfortunately, it does currently (2020 01 22) not handle nested dependencies to GitHub-repositories correctly, but there is a workaround. We'll go through how to add a depency in your package, as well as how to handle nested GitHub-dependencies in your Work Project.

Here's the Unity Manual's page on [Dependencies](https://docs.unity3d.com/Manual/upm-dependencies.html#Git).

## Adding a dependency in your `package.json`-file

### Adding a "normal" Unity Dependency 
To add a "normal" Unity package as a dependency within your custom package (ie. making a "nested dependency"), you just need to add this in the `package.json`-file for your package:

```
"dependencies": {
        "com.unity.timeline": "1.2.6"
	}
```

- Change "`timeline`" to the Unity package that you need for your package to work properly.
- Don't forget to change "`1.2.6`" to the version of the package that you want to have a dependency to.

---

### Adding a GitHub-dependency 
Adding a GitHub-dependency is exactly the same as adding a "normal" Unity Dependency, **but you need to specify the release version of the github package** that you want to use. This is **VERY IMPORTANT** for the next step to work.

When you know what release version you need for your package to work, go to the `package.json`-file, add a line for the package and specify what release version you want to download:
```
"dependencies": {
        "com.outhere.test": "https://github.com/OutHereVR/com.outhere.test.git#0.1.0"
	}
```

---

### More info on the importance of specifying a release version

Your `package.json`-file **NEEDS** to point to a specific release-version for the package you want to have as a dependency. That means that the url needs to end with a [SemVer](https://semver.org/)-style release (ie. `.git#MAJOR.MINOR.PATCH`) for the UPM to know what version to get. Just pointing to the git repo to try to get the current HEAD (ie. the latest pushed commit on the repo) or pointing to a specific commit by using the commit's hash will **NOT** work.

**This is the CORRECT way to do it:**
```
"dependencies": {
        "com.outhere.test": "https://github.com/OutHereVR/com.outhere.test.git#0.1.0"
	}
```

This will **NOT** work:
```
"dependencies": {
        "com.outhere.test": "https://github.com/OutHereVR/com.outhere.test.git"
	}
```

This will also **NOT** work:
```
"dependencies": {
        "com.outhere.test": "https://github.com/OutHereVR/com.outhere.test.git#62e123d1"
	}
```

---

# Handling packages that have nested dependencies to GitHub-repositories
As mentioned before, the UPM currently doesn't handle nested dependencies correctly. This is where the workaround comes into play:

**WORKAROUND: Add the *[Git Dependency Resolver For Unity](https://github.com/mob-sakai/GitDependencyResolverForUnity)*-package to the Work Project's `manifest.json`-file!**

That package resolves the nested git url dependencies in packages for the UPM, which means that you can use a git url as a package dependency! Credit to [mob-sakai](https://github.com/mob-sakai) for writing this helpful package.

---

To add the *Git Dependency Resolver* to your Work Project, add this line in the `Packages\manifest.json`-file:
```
{
  "dependencies": {
    "com.coffee.git-dependency-resolver": "https://github.com/mob-sakai/GitDependencyResolverForUnity.git#1.1.3",
    ...
  }
}
```

This *should* work automatically, but if there are any issues, look at the [Usage](https://github.com/mob-sakai/GitDependencyResolverForUnity#usage)-section at the *Git Dependency Resolver's* GitHub-page. 

---

That's it! You should now be ready to create, release and implement your custom packages in your Work Projects and distribute them to other people! 

Have fun developing!
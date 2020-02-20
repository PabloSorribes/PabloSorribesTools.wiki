A condensed version of how to do all the setup steps

# Table of contents
- [Setup the Package Development System](https://github.com/PabloSorribes/PabloSorribesTools/wiki/tl;dr-Creating,-developing-&-releasing-Packages#setup-the-package-development-system)
- [Working on a package](https://github.com/PabloSorribes/PabloSorribesTools/wiki/tl;dr-Creating,-developing-&-releasing-Packages#working-on-a-package)
- [Creating a new package](https://github.com/PabloSorribes/PabloSorribesTools/wiki/tl;dr-Creating,-developing-&-releasing-Packages#creating-a-new-package)
- [Adding the new package to the Master Project](https://github.com/PabloSorribes/PabloSorribesTools/wiki/tl;dr-Creating,-developing-&-releasing-Packages#adding-the-new-package-to-the-master-project)
- [Fixing references for the Assembly Definition files](https://github.com/PabloSorribes/PabloSorribesTools/wiki/tl;dr-Creating,-developing-&-releasing-Packages#fixing-references-for-the-assembly-definition-files)
- [Adding your packages as dependecies in your work-projects](https://github.com/PabloSorribes/PabloSorribesTools/wiki/tl;dr-Creating,-developing-&-releasing-Packages#adding-your-packages-as-dependecies-in-your-work-projects)
- [Nested Dependencies (aka Indirect Dependencies)](https://github.com/PabloSorribes/PabloSorribesTools/wiki/tl;dr-Creating,-developing-&-releasing-Packages#nested-dependencies-aka-indirect-dependencies)
- [Removing a Submodule](https://github.com/PabloSorribes/PabloSorribesTools/wiki/tl%3Bdr-Creating%2C-developing-%26-releasing-Packages/_edit#removing-a-submodule)

# Setup the Package Development System
- Clone the [Master Project](https://github.com/OutHereVR/OutHereSuperTools "OutHereSuperTools")
- Enter a Submodule
- Check out the `master`-branch in the submodule

# Working on a package
- Enter the package's submodule
- Do a change
- Commit and Push → This will update the remote which the Work Projects use
- Make a tag-release on GitHub (the first release should default to version `0.1.0`)
  - [Tutorial on how to create a tag](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#how-to-add-a-tag-to-make-a-release-version "A tag released as a 'version' on GitHub")
- Enter the Master Project's repo
- Commit the changes to your submodule and Push → This will update the Master Project + Submodules for all developers.

---

# Creating a new package
- Download the [template project](https://github.com/OutHereVR/com.outhere.myawesomepackage/files/4127492/com.outhere.templatepackage.zip)
- Follow the [tutorial](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#step-1-make-a-new-empty-package-project) on what files to change the name on etc.
- When done, make a git-repo for the Package and Publish it to GitHub

# Adding the new package to the Master Project
- Open a command terminal in the root of the *OutHereSuperTools*-git repository.
- Add the submodule (the Package's GitRepo) into a **subfolder** under `Assets/` → eg. `Assets/YourPackageNameHere`, using the following Git Command: 
```
git submodule add https://github.com/OutHereVR/com.outhere.your-package-name.git Assets/com.outhere.your-package-name
```

For more info on each step, follow the [Full Tutorial Section](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#step-3-add-the-newly-created-package-projects-repo-as-a-submodule-in-the-master-project).

# Fixing references for the Assembly Definition files
- Open the Master Unity project (*OutHereSuperTools*)
- Select the `OutHere.YourPackageName.Editor`-assembly definition file.
- Change the "Assembly Definition References"-field to point to the `OutHere.YourPackageName.Runtime`-assembly definition file.
- When done click on "Apply".

For more info on each step, follow the [Full Tutorial Section](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#step-4-fix-references-for-the-assembly-definition-files-asmdef-of-your-new-package).


---

# Adding your packages as dependecies in your work-projects
- Open the manifest.json-file located at YourWorkProject/Packages/manifest.json
- Under "dependencies", add an entry for your package and specify the release version you want to get.
```
"com.outhere.yourpackagename": "https://github.com/OutHereVR/com.outhere.yourpackagename.git#0.1.0"
```

---

- **IMPORTANT:** The url must end with .git for the Package Manager to be able to understand that it's working with a git repo.
- **IMPORTANT:** The name-variable must match the name that you have specified in the package.json-file in the package that you're going to download. Else you're just going to get errors (see the screenshot below).

For more info on each step, follow the [Full Tutorial Section](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#adding-your-packages-as-dependecies-in-your-work-projects).


---

# Nested Dependencies (aka Indirect Dependencies)
- In your `package.json`-file, add a dependency to another package, and specify its VERSION NUMBER.

```
"dependencies": {
        "com.outhere.test": "https://github.com/OutHereVR/com.outhere.test.git#0.1.0"
	}
```
- Push the changes as a new [release](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#how-to-add-a-tag-to-make-a-release-version "A tag released as a 'version' on GitHub")

---

- In the `manifest.json`-file in the Work Project: add a dependency to the *[Git Dependency Resolver For Unity](https://github.com/mob-sakai/GitDependencyResolverForUnity)*

```
{
  "dependencies": {
    "com.coffee.git-dependency-resolver": "https://github.com/mob-sakai/GitDependencyResolverForUnity.git#1.1.3",
    ...
  }
}
```
- Still in the `manifest.json`-file: Change the dependency to your package to the newest version:

```
{
  "dependencies": {
    "com.coffee.git-dependency-resolver": "https://github.com/mob-sakai/GitDependencyResolverForUnity.git#1.1.3",
    "com.outhere.yourpackagename": "https://github.com/OutHereVR/com.outhere.yourpackagename.git#YOUR.LATEST.VERSION",
    ...
  }
}
```
- The [UPM](https://docs.unity3d.com/Packages/com.unity.package-manager-ui@1.8/manual/index.html "Unity Package Manager") should download a local copy of `com.outhere.test`.

---

# Removing a SubModule
Source: https://gist.github.com/myusuf3/7f645819ded92bda6677

**To remove a submodule you need to:**
- Delete the relevant section from the .gitmodules file.
- Stage the .gitmodules changes: 
    ```git add .gitmodules```
- Delete the relevant section from .git/config.
- Run `git rm --cached path_to_submodule` (no trailing slash).
- Run `git rm -rf .git/modules/path_to_submodule` (no trailing slash).
- Commit `git commit -m "Removed submodule SubModuleName"`
- Delete the now untracked submodule files 
    `git rm -rf path_to_submodule`
---

For more info on each step, follow the [Full Tutorial Section](https://github.com/PabloSorribes/PabloSorribesTools/wiki/The-Complete-Guide-(with-explanations-and-how-to's)#nested-dependencies---adding-dependencies-in-your-package-to-other-packages).

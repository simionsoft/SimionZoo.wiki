# Branch-based workflow

Each collaborator will work on a project, which will have issues (they may be bugs or features to be added) and notes (which are more generic descriptions of a feature). These tasks need to be done before the project is finished and they will be moved in the project from "_TODO_" to "_In progress_", then to "_Testing_", then to "_Finished_". Going from "_Testing_" to "_In progress_" is, of course, an option. Issues may be assigned to a certain collaborator or the may be marked as _help-wanted_.
These issues will be named using the following convention: first the name of the application the issue belongs to, a colon, and then, a short description. For example: "_Badger: add a button in the report viewer to save all the reports_". Inside the issue, a description will be added. Before starting on an issue, the collaborator will assign (if it has not already been assigned by the project owner) it to himself, letting the rest of collaborators know who is working on what.
Each task (issue/feature) will be done in branch off the "_develop_" branch. The name of the branch may be a very short description of its goal (i.e, "_badger-add-save-button_") if more than one person is going to work on it, or include the assignee's name before the description (i.e, "_dan-simmons-badger-add-save-button_").
When a feature is finished (after testing the feature itself and making sure all the projects within the solution compile), then the feature's branch is merged with the "_develop_" branch (Team explorer->select develop branch->merge from->{my branch}).
More info on how to use branches can be found [[here|https://www.atlassian.com/git/tutorials/comparing-workflows]].

# Basic steps

## Visual Studio - Team Explorer

Connections to repositories and code versioning is done in the _Team Explorer_ tab. Use the arrows in upper left corner to navigate the different views: _Changes_, _Sync_, ...

![Team explorer](http://i.imgur.com/5ODHYO5.png)

## Clone the repository

First, we need to download a copy of the remote repository. This copy will have a reference to the remote server so that both repositories can be synchronized later. We can clone the repository from github.com using a web client:

![Clone from a web client](http://i.imgur.com/rOcty0P.png)

or using _Visual Studio\Team Explorer_:

![Clone from Visual Studio](http://i.imgur.com/wTKMELN.png)

After cloning it, we can open the solution file (.sln) and browse the source code.

## Branches

A branch is an isolated version of the copy where we can program without interfering with other developers. The main branch is called _main. We only want stable versions of the code in this branch, those which can be downloaded in _GitHub/Releases_. From this main branch hangs the development branch (_develop_), where we only should have versions of the code that compile correctly. Instead of working directly on this branch, each developer will create its own branch hanging from _develop_, where the developer can work on a feature. When the feature is finished (please compile all the projects and run all the tests), the branch can be merged back with _develop_.

### Creating our own branch

To create our own branch in _Visual Studio_:

![Create branch](http://i.imgur.com/4A8vCVZ.png)

## Making changes

After creating our own branch, we start making changes to the code. Then, after some time, we will want to commit our changes. We commit our changes ("_Commit All_")against the local repository providing a description of what we have done:

![Commit changes](http://i.imgur.com/WwtAziX.png)

Note: commit changes often, since we will only be able to go back to committed code. Uncommitted code won't be available anymore.

## Sync local and remote repositories

Whenever we want to upload our changes to the server and download remote changes (remote changes should be in a different branch most of the time so they shouldn't interfere with our work) we sync repositories:

![Sync changes](http://i.imgur.com/5ODHYO5.png)
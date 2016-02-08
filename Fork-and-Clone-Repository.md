A guide to using [git](https://git-scm.com/) and [GitHub](github.com) with examples from [Swarmathon-ROS](https://github.com/BCLab-UNM/Swarmathon-ROS) code from the [Moses Biological Computation Laboratory](https://github.com/BCLab-UNM) at the University of New Mexico

#### 1. Fork the github repository

**i.e. create YOUR remote copy**

You should have been added as a read-only collaborator to the [Swarmathon-UH](https://github.com/BCLab-UNM/Swarmathon-UH) repository.

You should fork this repository, as a test bed for github actions. For the actual competition we'll use a different model where the team leaders will fork the repository and add team members as collaborators.

To fork the repository, click on the fork button:
![Fork button](images/fork.png)

Pick your username, not any organization you belong to:
![Fork account](images/fork_2.png)

Once forked, the repository will show up in your account like this:
![Forked Repo](images/fork_3.png)

#### 2. Clone the Repository to your computer 

**i.e. Create a local copy, using YOUR forked repository** 

I favor the command line for this, mostly because there's no GitHub GUI application for Linux, and even then most moderately advanced features and tutorials are done through the command line anyway.

To get the clone URL, use the URL in the address in the address bar of the browser (Note that the address here say `github.com/AlpNov/Swarmathon-UH`, you're clone from the forked repository, not the main repository:
![Clone URL](images/clone_url.png)

**Note**: You will need to enter your GitHub username and password, since this is a private repository, not anybody can clone it.

Command line:
![Clone Command line](images/clone_progress.png)

In this terminal windows, I executed the following lines:
* `cd ~` to go to my home directory. `~` is shortcut for your home directory in any Unix based system (Linux, Mac OS, BSD, etc...)
* `pwd` to display the current folder I'm in. It returned `/home/alpnov_ros` which is my home folder.
* `git clone https://github.com/AlpNov/Swarmathon-UH` which clones the repository to the current folder, under the folder `Swarmathon-UH`

**Note**: You can clone a git repository anywhere, just like you can initialize a git repository anywhere. I cloned this repository to my home folder because the Swarmathon code requires it, not because git does.

Result of this:
![Clone done](images/clone_done.png)

#### 3. Git Repo status check

I executed some commands to check the status of the repository:
![Git status](images/status.png)

* `mv Swarmathon-UH rover_workspace` renamed `Swarmathon-UH` to `rover_workspace`, because the Swarmathon code requires it
* `cd rover_workspace` change directory to `rover_workspace` folder
* `ls` list contents of the current directory
* `git status`, this tells me the status of my current code. Namely:
    * What repository version and branch I am on
    * How updated am I compared to `origin/master` (the master branch of my repository)
    * Which files are staged for commits, which are not
    * And many more, we'll use `git status` to check the status of our repository after every major changes (commit code change, sync code, pull request, etc...).
* `git remote -v`, this show all the remote repository that this local repository can link to. We have one remote `origin` and it uses the same URL `https://github.com/AlpNov/Swarmathon-UH` for both fetching (updating from the remote) and pushing (updating to the remote) changes.
* You can add and remove remote repository as needed. For example, later on we'll add the <https://github.com/BCLab-UNM/Swarmathon-UH> repository as `upstream` so we can make sure our code is the most up to date while we make our changes.
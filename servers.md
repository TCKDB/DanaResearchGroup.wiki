# Atlas

The main server our group uses is called Atlas. It is part of the [Atlas Experiment](https://atlas.cern/) in which the Technion takes part.

## The structure of the Atlas server

Atlas has a unique folder structure that we need to follow. We were asked by the administrator **not to install any software** (other than git repositories we **develop** and need to work on specific git branches). If you're in doubt, consult an experienced group member before installing something yourself.

Atlas has three main parent folders:

- **Home** (`/srv01/technion/[username]`): This is where you login at first. Here you will create a `Code` folder, and clone our git repositories (RMG, ARC, etc.). You have 10 GB of disk space, anything you put here is also backed up periodically by the server admin.
- **Storage** (`/storage/ce_dana/[username]`): This is where you will actually upload and download files. Here you will create a `runs` folder with additional organized sub folders to execute jobs on the server. This section of the server is **not backed up**. Keep that in mind, you may want to always download important outputs of jobs you run.
- **Local** (`/Local/ce_dana`): This is where we put software installation files. You do not have write access to this folder, only the server admin and one designated group member can install software here. Don't worry, you will be able to run the software we install there (you have "read access").

### We emphasize again two things:

- Only run jobs from **Storage**, _not_ from **Home**.
- ***Do not install any software yourself!**



## Connecting to Atlas

Open a terminal and type `ssh [username]@tech-ui01.hep.technion.ac.il`

Don't forget to replace `[username]` with your actual username on this server (don't keep the brackets `[`, `]`).

The first time you access the server, your computer will ask you if you're sure, since it still does not recognizes this server. Type "yes", and it will remember it from now on.

At this point you will be asked for a password. This is the temporary password you received in the intro meeting to Atlas. If you don't know it, ask one of the group members. This password needs to be changed within a week. So do it now :)

## Changing your password

Once connected to the server, type <code>passwd</code>. 

You will be asked to write your "current LDAP password", this is the temporary password that needs to be changed.
Afterwards, choose a new password. You'll need to type it twice for verification.

NOTE: Don't worry if nothing appears on the screen when typing passwords, it receives what you wrote (just press ENTER when you are done). 

## Logging out

To logout from the server, simply type `logout` and hit Enter. You are now logged out from the server. The terminal will remain open, but new commands will be executed on your local computer and not on the server.

## Set a password-less access (using an RSA SSH key)

Here we'll guide you how to access the server in a secure manner without typing your password every time.
It's more convenient, but more importantly it will allow your copy of ARC on your local PC to autonomously access the server.

- Open a terminal on you computer, but don't log in to the server yet (if you're already logged in, just type `logout`)
- type  `ssh-keygen -t rsa` (alternatively replace `rsa` with `ecdsa` here and below for a newer cryptography)
- You will be asked to `"Enter file in which to save the key (/home/<user>/.ssh/id_rsa):"`. Just hit Enter (no need to type anything) to accept the default path.
- You will be asked to provide a passphrase to protect the key. It could be your server password or anything else. Remember this passphrase, you'll soon need it.
- The above command creates a private key (`id_rsa`) and a public key (`id_rsa.pub`) inside a `.ssh` folder under your `Home` directory. (`.ssh` is a [hidden](https://github.com/TCKDB/DanaResearchGroup/wiki/tips#hidden-files) folder)
- Copy the public key to the server by typing `ssh-copy-id [username]@tech-ui01.hep.technion.ac.il`. Don't forget to replace `[username]` with your actual username on this server.
- Log into the server: `ssh [username]@tech-ui01.hep.technion.ac.il`. It will ask you for your passphrase once.
- Test that this works by typing 'logout' and then logging in back again. The server should not ask you for your password anymore during login.
- If this does not work and you are still prompted for a password, attempt to force key authentication with `ssh -i ~/.ssh/id_rsa [username]@tech-ui01.hep.technion.ac.il` and check for error messages from Atlas. A known error message is `WARNING: UNPROTECTED PRIVATE KEY FILE!`. This may be fixed by locally running `chmod 600 ~/.ssh/id_rsa`. 

For additional troubleshooting (or an authoritative guide) read [ssh.com](https://www.ssh.com/academy/ssh/copy-id).

If you're curious to know what SSH keys are, read [this](https://en.wikipedia.org/wiki/Ssh-keygen).

## Access files on the server

You could upload and download files straight from the terminal. However, this is not very convenient. Here, we'll guide you how to conveniently transfer files between your computer and the server.

First, open your Files browser.
On the left bottom you will see `+ Other Locations`. Click it.

A new box will open at the bottom of the Files window that says `Connect to server`. It will let you type in the server address in a blank box.

First, let's connect you to **Home**. Type `sftp://[username]@tech-ui01.hep.technion.ac.il/srv01/technion/[username]` in the "Enter server address..." blank box. Note that you need to replace the **two** `[username]` in the above address with your actual username on the server.

Click `Connect`. The server should not ask you for a password if you followed [the above SSH key instructions](https://github.com/TCKDB/DanaResearchGroup/wiki/servers/_edit#set-a-password-less-access-using-an-rsa-ssh-key). You're in!

Now right click on the orange line on the left (you will see it's named after your server account), click "Add Bookmark". You will see this new bookmark at the end of the folders list to the left. Right click the created bookmark and select "Rename...". Type "Atlas Home" to rename it.

Let's do the same thing for **Storage**. Type `sftp://[username]@tech-ui01.hep.technion.ac.il/storage/ce_dana/[username]` in the "Enter server address..." blank box. Note that you need to replace the **two** `[username]` in the above address with your actual username on the server.

Click `Connect`. Now right click on the orange line on the left, click "Add Bookmark". Right click the created bookmark and select "Rename...". Type "Atlas Storage" to rename it.

Reminder: On **Home** just clone your git repositories, but don't run jobs from there. On **Storage** you will actually put job input files and execute them.

## HTCondor

[HTCondor](https://htcondor.readthedocs.io/en/latest/) is the software Atlas uses to manage jobs you (and many others) submit. It is a job queue management system.

**HTC** stands for high-throughput-computing, as opposed to **HPC** that stands for high-performance-computing.

Some HTCondor commands:

- `condor_submit submit.sub`: will submit a job using a submit file called "`submit.sub`"
- `condor_q`: will check the status of all running jobs
- `condor_q -better-analyze 421225.0` - will check the status of a certain job by its ID (replace `421225.0` with the actual job ID of interest)

Tips:

- If the HTCondor submit file calls an external script to run (e.g., `job.sh`), make sure that this external script is executable (e.g., by `chmod u+x path/to/folder/job.sh`)
- There is a second login node that is usually less busy, `tech-ui02.hep.technion.ac.il`
- No compute or memory intensive work should be done on the interactive (login) nodes. You can use "condor_submit -interactive job.sub" for that (make sure to close that job when done, to free the resources).



## Set up convenient shortcuts

To make your work much smoother, consider making the following modifications to your `.bashrc` file on the server. Note that this is your `.bashrc` file **on the Atlas server**. You have a separate `.bashrc` file on your local computer and on any other server you might be using. Read [here](https://github.com/TCKDB/DanaResearchGroup/wiki/tips/_edit#bashrc) for more information about what a `.bashrc` file is, and tips for modifying your **local** `.bashrc`.

Note: Now we are editing the  `.bashrc` file on the Atlas server (not the one on your personal computer).

Login into Atlas. Type 'nano ~/.bashrc`. Use only the keyboard (not the mouse) to navigate the file. You can use the arrows and the PageUp/PageDown keys.

First, modify the lines

```
# If not running interactively, don't do anything
[ -z "$PS1" ] && return
```

that are relatively at the top of the file. Just add another `#` before the second line, so you should get:

```
# If not running interactively, don't do anything
#[ -z "$PS1" ] && return
```

This will allow the `.bashrc` file to function even inside jobs you submit to the server (important).

While still editing `.bashrc`, find the following code block:

```
#if [ -f ~/.bash_aliases ]; then
#    . ~/.bash_aliases
#fi
```

Uncomment (remove the leading `#`) from all three lines - this directs our `.bashrc` to execute the `.bash_aliases` file _if it exists_.

Next, we're going to create an aliases file (`.bash_aliases`) for storing shortcut commands.

[Create a new file](https://github.com/TCKDB/DanaResearchGroup/wiki/tips#create-new-files) under your Home folder on the server, and rename it as `.bash_aliases`.

Paste the entire following content into the new `.bash_aliases` file you created:

```
# >>> conda initialize >>>
__conda_setup="$('/Local/ce_dana/anaconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/Local/ce_dana/anaconda3/etc/profile.d/conda.sh" ]; then
        . "/Local/ce_dana/anaconda3/etc/profile.d/conda.sh"
    else
        export PATH="/Local/ce_dana/anaconda3/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<


# RMG-Py
export rmgpy_path='/Local/ce_dana/Code/RMG-Py/'
export rmgdb_path='/Local/ce_dana/Code/RMG-database/'
export PYTHONPATH=$PYTHONPATH:$rmgpy_path

# ARC
export arc_path='/Local/ce_dana/Code/ARC/'
export PYTHONPATH=$PYTHONPATH:$arc_path
export PYTHONPATH=$PYTHONPATH:/Local/ce_dana/Code/AutoTST/
export PYTHONPATH=$PYTHONPATH:/Local/ce_dana/Code/KinBot/
export PYTHONPATH=$PYTHONPATH:/Local/ce_dana/Code/TS-GCN/

# T3
export t3_path='/Local/ce_dana/Code/T3/'
export PYTHONPATH=$PYTHONPATH:$t3_path

# TCKDB
export tckdb_path='/Local/ce_dana/Code/TCKDB/'
export PYTHONPATH=$PYTHONPATH:$tckdb_path

# RMS
export PATH="/Local/ce_dana/julia/bin:$PATH"
export JULIA_DEPOT_PATH=/Local/ce_dana/julia/packages

# personalized aliases

alias rc='source ~/.bashrc'
alias rce='nano ~/.bashrc'
alias erc='nano ~/.bashrc'

alias rmge='conda activate rmg_env'
alias arce='conda activate arc_env'
alias tcke='conda activate tck_env'
alias t3e='conda activate t3_env'
alias rmse='conda activate rms_env'
alias deact='conda deactivate'

alias rmgcode='cd $rmgpy_path'
alias dbcode='cd $rmgdb_path'
alias arcode='cd $arc_path'
alias t3code='cd $t3_path'
alias tckcode='cd $tckdb_path'

alias rmg='python $rmgpy_path/rmg.py input.py'
alias arkane='python $rmgpy_path/Arkane.py input.py'
alias arc='python $arc_path/ARC.py input.yml'
alias t3='python $t3_path/T3.py input.yml'

alias tst='pytest -ra -vv'

alias sb='condor_submit submit.sub'
alias st='condor_q -cons "Member(Jobstatus,{1,2})" -af:j "{\"0\",\"P\",\"R\",\"X\",\"C\",\"H\",\">\",\"S\"}[JobStatus]" RequestCpus RequestMemory JobName "(Time() - EnteredCurrentStatus)"'
alias runs='cd /storage/ce_dana/[username]/runs'
```

You can also download this file straight from [here](https://github.com/TCKDB/DanaResearchGroup/blob/main/scripts/Atlas/.bash_aliases).

Do not forget to change all `[username]` occurrences with your actual username.

For developers only: You need to clone only the git repositories that you will actively develop (i.e., repositories for which you require specific branches) into a `Code` folder (with capital `C`) under **Home**. Don’t forget to change the aliases in the `.bash_aliases` accordingly. If you’re not sure whether to install a repository or not, please ask.

### How to use these shortcuts (aliases)?

These commands are useful and will save you time, it's worth learning and using them.

Typing `rc` will "source" the `.bashrc` file. Do this if you update `.bashrc` or `.bash_aliases`, and you'd like the changes to be in effect immediately (otherwise, they'll only affect newly opened terminal windows).

Typing `erc` (or `rce`) will open an editor and allow you to edit the `.bashrc` file.

Activate the RMG, ARC, TCKDB, T3, or RMS conda environments by typing `rmge`, `arce`, `tcke`, `t3e`, or `rmse`, respectively.

Deactivate a conda environment you are on by typing `deact`.

Change directory to the Code directories under **Home** of RMG-Py, RMG-database, ARC, T3, TCKDB, by typing `rmgcode`, `dbcode`, `arcode`, `t3code`, or `tckcode`, respectively. Remember you can start typing just `rmgc` and press Tab and it will autocomplete you to `rmgcode`.

Run RMG, Arkane, ARC, or T3 by typing `rmg`, `arkane`, `arc`, or `t3`, respectively.

Execute tests for T3 or TCKDB by typing `tst`.

Submit a job on the server by typing `sb`.

Check the status of a job on the server by typing `st`.

Change directory to your runs folder under **Storage** by typing `runs`.


### So what do these shortcuts actually do?

All lines preceded by `#` are comments and not executed.

The first block (`conda initialize`) is automatically created as part of a `conda` installation and intiaizes the use of `conda`.
Don't worry about the details as you should neither need to edit nor write this section.

Next, grouped by program (for readability only) we set a series of _system-dependent_ variables that we need to run those programs properly.

For setting variables in `BASH`, there is no space around the `=`.
Looking at the first line for `RMG`, we see `export rmgpy_path='/srv01/technion/[username]/Code/RMG-Py/'`: this creates a variable `rmgpy_path`, which is a string with the value `/srv01/technion/[username]/Code/RMG-Py/`.
By prefacing the assignation with `export` we make the variable available outside of the `.bashrc` script (it is global in scope).

Considering now the third line, `export PYTHONPATH=$PYTHONPATH:/srv01/technion/[username]/Code/RMG-Py/`, `$PYTHONPATH` is how we refer to the existing `PYTHONPATH` variable in `BASH` - we use `$` to indicate that it is a variable name.
In this command, we globally set (`export`) the variable `PYTHONPATH` to its previous value (`$PYTHONPATH`) appended by `:/srv01/technion/[username]/Code/RMG-Py/`.
This is a common formulation with the variables `$PATH` and `$PYTHONPATH`.
These variables are strings which contain colon (`:`) separated lists of directories in which we search for executables when making calls.
The locations are searched in the order in which they appear in the list.
Practically, this means that in using `conda` we have multiple installations of `python` on our system (and probably some other programs, too) and so we will have different _environment variables_ in our different `conda` environments pointing the computer to the right executables for our needs.

After that, we have a block of `# personalized aliases`.
Aliases are shortcuts are session-specific to map a new name to an existing command, typically to provide a short name to a longer command that is executed frequently.
Looking at the first one, `alias rc='source ~/.bashrc'`, we could execute `source ~/.bashrc` at the command prompt to (re)run the `.bashrc`.
Since we're developers and we might wantto make changes to our `.bashrc` "on-the-fly", it's nice to have a shortcut to do that, which we have aliased to `rc`.
Right below that, we have also created an alias for editing the `.bashrc` in the terminal with both `alias rce='nano ~/.bashrc'` and `alias erc='nano ~/.bashrc'`.
Both aliases (`rce` and `erc`) execute the same command: `nano ~/.bashrc`.

If you find yourself routinely executing the same long command, you can add your own aliases, including ones that substitute for only a partial command, e.g. without the target file.
An example of this is aliasing a function to itself with options that you want to bepart of the default behavior, like adding color-coded output to the `ls` command (`alias ls='ls --color=auto'`) or automatically executing `colordiff` whenever `diff` is used to view the differences between files (`alias diff='colordiff'`).
In both cases, the aliased command may then be followed by additional options or arguments,just like if you hadtyped the whole long command in the alias.

Finally, it is possible to put variables inside aliases, e.g. `alias rce='${EDITOR} ~/.bashrc'` where we have previously set the variable `EDITOR` to the program we wish to use to edit text files, instead of hard-coding `nano` or `vim`, etc. into the alias, as above.

# Running our software on Atlas

We already have our software (RMG, ARC, T3...) installed on Atlas, including the conda environments. So please don't install software and don't create conda environments. Only if you actively develop a software package and require to run on a specific branch, you may install your own copy (don't forget to modify your `.bashrc` to adapt the `PYTHONPATH`s and other aliases).

Note that any `job.sh` file your run must be defined as "executable" by typing `chmod u+x job.sh` in the folder this file is located. This only needs to be done once, and the "executable" property of the file will remain every time you copy-paste it into additional run folders.

## Running RMG on Atlas

Assuming you've set up the proper aliases on Atlas (the `.bash_aliases` file), you'll now need three files to spawn an RMG run:

- `submit.sub` - A submit script that tells the server how many resources (CPU, memory) to allocate and what to run.
- `job.sh` - A short scripts that tells the server how to run RMG (**needs to be "executable", see above)**.
- `input.py` - The RMG input file that tells RMG which system to generate a model for.

You can find examples for these files [here](https://github.com/TCKDB/DanaResearchGroup/tree/main/scripts/Atlas/RMG).

If you'd like to run RMG on several CPUs in parallel, make sure to request the correct amount of resources (CPUs, memory) in the submit script, and modify the execution line in the `job.sh` file to the following:

`python $rmgpy_path/rmg.py -n <Max number of processes allowed> input.py`

Change "`<Max number of processes allowed>`" to the number of processors you'd like, e.g., `8`.

See more information about running RMG in parallel [here](http://reactionmechanismgenerator.github.io/RMG-Py/users/rmg/running.html#details-on-the-multiprocessing-implementation).

## Running ARC on Atlas

We run ARC directly on the head node of Atlas. This means that we simply run it, and we don't submit it as a job.

Before running ARC, create a new folder under **home** and name it `.arc` (yes, it starts with a `.`).
This folder should contain two files, `settings.py` and `submit.py`.

The `settings.py` file contains instructions for ARC for how to submit jobs inside the Atlas server. You need to change `[username]` to your actual username. Any parameter you add to this file will override the corresponding parameter in the `setting.py` in the ARC repository (`ARC/arc/settings/settings.py`).
Here's the recommended content for this file:

```python
"""
ARC's settings
"""

import os
import string
import sys

servers = {
    'local': {
        'path': '/storage/ce_dana/',
        'cluster_soft': 'HTCondor',
        'un': '[username]',
        'cpus': 8,
        'memory': 40,
    },
}


global_ess_settings = {
    'gaussian': 'local',
    'orca': 'local',
    'molpro': 'local',
}

# Electronic structure software ARC may access (use lowercase):
supported_ess = ['gaussian', 'molpro', 'orca']

```

You may find these two files [here](https://github.com/TCKDB/DanaResearchGroup/tree/main/scripts/Atlas/.arc).

To actually run ARC, create a dedicated project for this run (e.g., `/storage/ce_dana/[username]/runs/ARC/xa1001/`, do this under **Storage** only, see above), and create an ARC input file (`input.yml`) there (see examples [here](https://github.com/ReactionMechanismGenerator/ARC/tree/master/examples)).

Then just activate the conda arc environment (type `arce`) and run ARC (type `arc`). Simple. (really)

We will take care of updating the ARC and RMG repos and the `arc_env` conda environment for everyone in the group. Contact Alon if you're missing a specific update to the master branch of any of these repos.

## Running T3 on Atlas

Comming soon...
# Atlas

The main server our group uses is called Atlas. It is part of the [Atlas Experiment](https://atlas.cern/) in which the Technion takes part.

## The structure of the Atlas server

Atlas has a unique folder structure that we need to follow. We were asked by the administrator not to install any software (other than git repositories we **develop** and need to work on specific git branches). If you're in doubt consult a group member before installing simething yourself.

Atlas has three main parent folders:

- **Home** (`/srv01/technion/[username]`): This is where you login at first. Here you will create a `Code` folder, and clone our git repositories (RMG, ARC, etc.). You have 10 GB of disk space, anything you put here is also backed up periodically by the server admin.
- **Storage** (`/storage/ce_dana/[username]`): This is where you will actually upload and download files. Here you will create a `runs` folder with additional organized sub folders to execute jobs on the server. This section of the server is **not backed up**. Keep that in mind, you may want to always download important outputs of jobs you run.
- **Local** (`/Local/ce_dana`): This is where we put software installation files. You do not have write access to this folder, only the server admin and one designated group member can install software here. Don't worry, you will be able to run the software we install it (you have "read access").

### We emphasize again two things:

- Only run jobs from **Storage**, _not_ from **Home**.
- Do not install any software yourself.


## Connecting to Atlas

Open a terminal and type `ssh [username]@tech-ui01.hep.technion.ac.il`

Don't forget to replace `[username]` with your actual username on this server (don't keep the brackets `[`, `]`).

The first time you access the server, your computer will ask you if you're sure, since it still does not recognizes this server. Type "yes", and it will remember it from now on.

<p>At this point you will be asked for a password, this is the temporary password you received in the intro meeting to Atlas. If you don't know it, ask one of the group members. This password needs to be changed within a week. So do it now.</p>

## Changing your password

Once connected to the server, type <code>passwd</code>. 

You will be asked to write your "current LDAP password", this is the temporary password that needs to be changed.
Afterwards, choose a new password. You'll need to type it twice for verification.

NOTE: Don't worry if nothing appears on the screen when typing passwords, it receives what you wrote (just press ENTER when you are done). 

## Logging out

To logout from the server, simply type `logout` and hit Enter. The terminal will remain open, but new commands will be executed on your local computer and not on the server.

## Set a password-less access (using an RSA SSH key)

Here we'll guide you how to access the server in a secure manner without typing your password every time.
It's more convenient, but more importantly it will allow you copy of ARC to autonomously access the server.

- Open a terminal on you computer, don't log in to the server yet (if you're already logged in, just type `logout`)
- type  `ssh-keygen -t rsa`
- You will be asked to `"Enter file in which to save the key (/home/<user>/.ssh/id_rsa):"`. Just hit Enter (no need to type anything) to accept the default path.
- You will be asked to provide a passphrase to protect the key. It could be your server password or anything else. Remember this passphrase, you'll soon need it.
- The above command creates a private key (`id_rsa`) and a public key (`id_rsa.pub`) inside a `.ssh` folder under your `Home` directory. (`.ssh` is a [hidden](https://github.com/TCKDB/DanaResearchGroup/wiki/tips#hidden-files) folder)
- Copy the public key to the server by typing `ssh-copy-id [username]@tech-ui01.hep.technion.ac.il`. Don't forget to replace `[username]` with your actual username on this server.
- Log into the server: `ssh [username]@tech-ui01.hep.technion.ac.il`. It will ask you for your passphrase once.
- Test that this works by typing 'logout' and then logging in back again. The server should not ask you for your password anymore during login.

If you're curious to know what SSH keys are, read [this](https://en.wikipedia.org/wiki/Ssh-keygen).

## Access files on the server

You could upload and download files straight from the terminal. However, this is not very convenient. Here, we'll guide you how to conveniently transfer files between your computer and the server.

First, open your Files browser.
On the left bottom you will see `+ Other Locations`. Click it.

A new box will open at the bottom of the Files window that says `Connect to server`. It will let you type in the server address in a blank box.

First, let's connect you to **Home**. Type `sftp://[username]@tech-ui01.hep.technion.ac.il/srv01/technion/[username]` in the "Enter server address..." blank box. Note that you need to replace the **two** `[username]` in the above address with your actual username on the server.

Click `Connect`. The server should not ask you for a password if you followed [the above SSH key instructions](https://github.com/TCKDB/DanaResearchGroup/wiki/servers/_edit#set-a-password-less-access-using-an-rsa-ssh-key). You're in!

Now right click on the orange line on the left (you will see its named after your server account), click "Add Bookmark". You will see this new bookmark at the end of the folders list to the left. Right click the created bookmark and select "Rename...". Type "Atlas Home" to rename it.

Let's do the same thing for **Storage**. Type `sftp://[username]@tech-ui01.hep.technion.ac.il/storage/ce_dana/[username]` in the "Enter server address..." blank box. Note that you need to replace the **two** `[username]` in the above address with your actual username on the server.

Click `Connect`. Now right click on the orange line on the left, click "Add Bookmark". Right click the created bookmark and select "Rename...". Type "Atlas Storage" to rename it.

Reminder: On **Home** just clone your git repositories, but don't run jobs from there. On **Storage** you will actually put job input files and execute them.

## HTCondor

[HTCondor](https://htcondor.readthedocs.io/en/latest/) is the software Atlas uses to manage jobs you (and many others) submit (a job queue management system).

**HTC** stands for high-throughput-computing, as opposed to **HPC** that stands for high-performance-computing.

Some HTCondor commands:

- `condor_submit submit.sub`: will submit a job using a submit file called "`submit.sub`"
- `condor_q`: will check the status of all running jobs
- `condor_q -better-analyze 421225.0` - will check the status of a certain job by its ID (replace `421225.0` with the actual job ID of interest)

Tips:

If the HTCondor submit file calls an external script to run (e.g., `job.sh`), make sure that this external script is executable (e.g., by `chmod u+x path/to/folder/job.sh`)


## Set up convenient shortcuts

To make your work much smoother, consider making the following modifications to your `.bashrc` file on the server. Note that this is your `.bashrc` file **on the Atlas server**. You have a separate `.bashrc` file on your local computer and on any other server you might be using. Read here for more information about what a `.bashrc` file is, and tips for modifying you **local** `.bashrc`.

Login into atlas. Type 'nano ~/.bashrc`. Use only the keyboard (not the mouse) to navigate the file. You can use the arrows and the PageUp/PageDown keys.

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








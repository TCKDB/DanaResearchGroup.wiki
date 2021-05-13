# Atlas

The main server our group uses is called Atlas. It is part of the [Atlas Experiment](https://atlas.cern/) in which the Technion takes part.
 
## Connecting to Atlas
Open a terminal and type `ssh [username]@tech-ui01.hep.technion.ac.il`
Don't forget to replace `[username]` (don't keep the brackets `[`, `]`) with your actual username on this server.
The first time you access the server, your computer will ask you if you're sure, since it still does not recognizes this server. Type "yes", and it will remember it from now on.

<p>At this point you will be asked for a password, this is the temporary password you received in the intro meeting to Atlas. If you don't know it, ask one of the group members. This password needs to be changed within a week. So do it now.</p>

<p><strong>How to change the password</strong></p>
Once connected to the server, type <code>passwd</code>. 
<p>You will be asked to write your "current LDAP password", this is the temporary password that needs to be changed.</p>
Afterwards, choose a new password. You'll need to type it twice for verification.

NOTE: Don't worry if nothing appears on the screen when typing passwords, it receives what you wrote (just press ENTER when you are done). 

<p><strong>Logging out of the server:</strong></p>

To logout, simply type <code>logout</code> and hit Enter. The terminal will remain open, but new commands will be executed on your local computer and not on the server.

Next, open your 'File browser'. 
on the left bottom you will see <code>+ Other Locations </code> on the side bottom, in the blank box next to <code>Connect to Server</code> 

Replace `[user]` with your actual username:

- Home: sftp://`[user]`@tech-ui01.hep.technion.ac.il/srv01/technion/`[user]`  -  put your Code repos here

Right click on the orange line (you will see its named after your server account), click "add bookmark" and rename "Atlas home". 

- Local: sftp://`[user]`@tech-ui01.hep.technion.ac.il/Local/ce_dana  -  not everyone at the group has access
- Storage: sftp://`[user]`@tech-ui01.hep.technion.ac.il/storage/ce_dana/`[user]`  - run jobs from here



<strong>How to create an RSA SSH key
</strong>

<p>In the terminal: <code>ssh-keygen -t rsa"</code></p>
After entering this command, enter again, the files will be saved in the default -this is recommended. 
Now you will be asked to provide a passphrase, choose any passphrase you desire. 

Access the .ssh folder on your computer, and copy the public file (ends in .pub) to the .ssh folder on the server. 

In the terminal, write <code>ssh-copy-id</code> 

log into the server: <code>ssh [username]@tech-ui01.hep.technion.ac.il</code> - will ask for passphrase once. 

By doing this you will no longer be needed to provide passwords when connecting to the server. 




HTCondor is not really a "language", but we need to document somewhere the commands that HTCondor accepts.

HTC stands for high-throughput-computing, and the Technion ATLAS Server that we're using utilizes HTCondor as the job queue management system.

Some HTCondor commands:

- `condor_submit submit.sub`: will submit a job using a submit file called "`submit.sub`"
- `condor_q`: will check the status of all running jobs
- `condor_q -better-analyze 421225.0` - will check the status of a certain job by its ID (replace `421225.0` with the actual job ID of interest)

Tips:
If the HTCondor submit file calls an external script to run (e.g., `submit.sh`), make sure that external script is executable (e.g., by `chmod u+x /srv01/technion/user/path...to...file/submit.sh`)



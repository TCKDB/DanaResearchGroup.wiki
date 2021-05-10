## Atlas

Replace `[user]` with your actual username:

- Home: sftp://`[user]`@tech-ui01.hep.technion.ac.il/srv01/technion/`[user]`  -  put your Code repos here
- Local: sftp://`[user]`@tech-ui01.hep.technion.ac.il/Local/ce_dana  -  not everyone at the group has access
- Storage: sftp://`[user]`@tech-ui01.hep.technion.ac.il/storage/ce_dana/`[user]`  - run jobs from here


HTCondor is not really a "language", but we need to document somewhere the commands that HTCondor accepts.

HTC stands for high-throughput-computing, and the Technion ATLAS Server that we're using utilizes HTCondor as the job queue management system.

Some HTCondor commands:

- `condor_submit submit.sub`: will submit a job using a submit file called "`submit.sub`"
- `condor_q`: will check the status of all running jobs
- `condor_q -better-analyze 421225.0` - will check the status of a certain job by its ID (replace `421225.0` with the actual job ID of interest)

Tips:
If the HTCondor submit file calls an external script to run (e.g., `submit.sh`), make sure that external script is executable (e.g., by `chmod u+x /srv01/technion/user/path...to...file/submit.sh`)

How to change the password (passwd)

How to create an RSA SSH key

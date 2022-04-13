# Atlas Server

See: https://www.hep.technion.ac.il/DokuWiki/doku.php/danagroup:start

(you'll need your Atlas login credentials view/edit this content)

## Connecting
To connect via `ssh`, run the command `ssh -Y $USERNAME@$ADDRESS` (where $USERNAME and $ADDRESS are the variables you have been provided) and follow the commend prompts to enter your password and login.
The `-Y` is needed to allow graphical programs to run.
`PuTTY` users may have already turned on X forwarding by default.

## Launching graphical applications
At the command prompt, enter the program name followed by `&` (to background the process) and enter.
Some of the graphical applications you are most likely to launch are (N.B. `$` just means "at a regular prompt"):
1. PyCharm Python IDE (select from toolbox menu):        $ jetbrains-toolbox&
2. VS Codium IDE (same as Visual Studio Code):           $ codium&
3. Nautilus file browser:                                $ nautilus&

If you forget the `&`, the application will take over the terminal until it is closed!
If this happens, don't panic - there is an easy way to fix it:
1. From the terminal, `ctrl+z` to pause the application
2. A message in the terminal will appear (followed by a command prompt):
`[$n]+  Stopped                 $PROGRAM`
where `$n` is an integer and $PROGRAM is the application name
3. At the terminal command prompt, enter `bg $n` (`$n` is the integer!) and enter to background the application
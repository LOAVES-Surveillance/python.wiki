Open a terminal and type (or copy and paste) the following commands:

cd into the working directory of the python file that will run the camera.

**touch launcher.sh**

Now open the launcher file.

**nano launcher.sh**

Once inside add these lines of code:

#!/bin/sh
# launcher.sh
# navigate to home directory, then to this directory, then execute python script, then back home

cd /
cd home/pi/LOAVES
sudo python Pi_Camera.py
cd /


**Cntl-X, Return** to save and exit


Now on the command line type the following to make our launcher.sh file executable:

**chmod 755 launcher.sh**

Now test the launcher.sh file by running it.

**sh launcher.sh**

This should run your python file and you should see the start up indicator. 


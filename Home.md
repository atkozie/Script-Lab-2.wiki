```
Welcome to the Script-Lab-2 wiki!

We are doing task #3 from the Script Lab 2: * _Where am I and what is going on?: Write a script that will print your (the user's) location, username, uid, sudo privileges, and a list of all processes the user is running._

This is script is ran by typing the name of our script "scriptlab2" on the commandline. 

Here are the commands we are using in our script:

#!/bin/bash

user=$( whoami)
uid=$( id -u $user )
processes=$( ps -aux | less )
location=$( pwd )
priv=$( sudo -l | grep \( )

echo -en " This is a snapshot of your current system
  User is: $user
  UID : $uid
  Processes: $processes
  location: $location
  privelages: $priv 
"


~                                                                               
~                                                                               
~                                                                               
~                                                                               
~                                                                               
~                                                                               
"scriptlab2" 17L, 284C                                        1,1           All






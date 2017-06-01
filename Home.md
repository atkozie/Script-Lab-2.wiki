```
Welcome to the Script-Lab-2 wiki!

Here are the commands we are using in our script:

#!/bin/bash

# example form:

# for i in $(); do
#       $i
# done
for user in $( cat /etc/passwd | awk -F ":" '{print $1}'); do
 echo " There is a user called $user"
done



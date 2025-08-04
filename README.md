# Personal-Browser
Purpose: The purpose of making this project is to hide a browser (brave) in my Linux system from other users.

The Way:
Stage1: Hiding the browser from GUI:  normally users who moderately uses computer are only able to open and close softwares graphically so if we can delete the .desktop file of the software at the directory 
sudo nano /usr/share/applications/

Or you can make it change just like that NoDisplay=true (SO NO DELETION NEEDED)

THEN log out and log in again to apply the changes 
Stage 2: changing the name: ok now in this stage it is not possible to open the browser via in GUI search so it  may be the only way to open the browser by using the terminal { just type “brave-browser”}

So our first tusk now is : By changing the name of this file of that particular  at this directory

/usr/bin

And change the name by using the command “mv <old file name> <new file name>”


Now there are still some drawbacks. If anyone checks the history of the terminal he will find out the new name of the software so we need a bash script which will be callable globally and it will ask for a password if it is matched then it will open the newly named browser silently. 

Directory to save the script:

/usr/local/bin/scriptName

Now the script is here:

#!/bin/bash

# Define your secret password (hashed or plaintext for demo, use safer ways in real pr>
PASSWORD="BRPGAVTAN(90deg)"

# Ask for password
read -sp "" input
echo

if [[ "$input" == "$PASSWORD" ]]; then
    # Launch the hidden brave-browser binary
    /usr/bin/PersonalB &
else
    echo "❌ Incorrect password. Access denied."
    exit 1
fi


The most important thing is that it is not necessary to give the extension .sh to the file. You can only save the name just like ABCD.
						And at the end you have to give the executable permission to the script other wise it will not work.

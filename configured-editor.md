***Configuring configurable editor
The configurable editor can be set up to work with any editor. It will give you limited integration options but supports go to file and set focus. To set up a specific editor edit the configured.editor file as follows:<br>
1. editor/launch is the command line for launching the editor<br>
2. editor/alive is the command to launch to look for running process. Look for is text to search for<br>
3. editor/goto is the command for navigating to a line \ column in a spesific file<br>
4. editor/setfocus is the command for setting focus to the application. (On windows the oi set-to-foreground command can be taken advantage of<br>
To launch editor run "oi editor configured"
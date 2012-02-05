# Getting started

### Installation
1. Clone this git repository to your computer
2. If on Windows run deploy.bat else run deploy.sh on project root
3. Copy the contents of the ReleaseBinaries folder to wherever you want OpenIDE placed (needs write access)
4. Add the path to where OpenIDE was copied to the $PATH environment variable
5. Go to a terminal window and write the command "oi" to see a list of available commands

### Setup wanted editors
OpenIDE uses EditorEngine to communicate with text editors. You will find available editor plugins in the EditorEngine/plugins directory.

**Configuring vim**<br>
In the EditorEngine plugins directory you will find vim.dll and the vim.executable and vim.parameters configuration files. You can either add the path to your gvim executable to the $PATH environment variable or configure vim.executable to point to gvim. To launch the editor run "oi editor vim".

**Configuring configurable editor**<br>
The configurable editor can be set up to work with any editor. It will give you limited integration options but supports go to file and set focus. To set up a specific editor edit the configured.editor file as follows:<br>
1. editor/launch is the command line for launching the editor<br>
2. editor/alive is the command to launch to look for running process. Look for is text to search for<br>
3. editor/goto is the command for navigating to a line \ column in a spesific file<br>
4. editor/setfocus is the command for setting focus to the application. (On windows the oi set-to-foreground command can be taken advantage of<br>
To launch editor run "oi editor configured"

### When launching editor
Some of the commands available in oi can be executed without the editor running but many rely on the editor engine and the code engine running. When running "oi editor [plugin]" it launches the application with the key path of where you executed the statement. It will launch the editor engine and the code engine using the same key path. When executing a command oi will always look backwards down the directory tree to find the first active key path to find which editor engine and code engine to use. Together with launching the editor engine and code engine it also run's the general [[initialize]] file and the [[initialize]] file for each supported language.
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
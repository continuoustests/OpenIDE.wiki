OpenIDE scripts are command extensions to the oi program. It can create new command options and extend existing options. When running `oi script` you will get a list of available scripts. Available scripts are located in your global active/default profile, your local active/default profile and under enabled languages. To create a simple script run `oi script new myscript.py`. This will create a script in your local active profile that can be accessed through running `oi myscript`. Since we chose .py as extension the python template will be used. Scripts can be written in any language supporting stdin and stdout. The script will look like this:

```
#!/usr/bin/env python
import sys

def print_definitions():
    # Definition format usually represented as a single line:

    # Script description|
    # command1|"Command1 description"
    #   param|"Param description" end
    # end
    # command2|"Command2 description"
    #   param|"Param description" end
    # end
    print("Script description?")

def run_command(run_location, global_profile, local_profile, args):
    # Script parameters
    #   Param 1: Script run location
    #   Param 2: global profile name
    #   Param 3: local profile name
    #   Param 4-: Any passed argument
    #
    # When calling oi use the --profile=PROFILE_NAME and 
    # --global-profile=PROFILE_NAME argument to ensure calling scripts
    # with the right profile.
    #
    # To post back oi commands print command prefixed by command| to standard output
    # To post a comment print to std output prefixed by comment|
    # To post an error print to std output prefixed by error|
    # Place script core here
    print("Hello world!")

if __name__ == "__main__":
    args = sys.argv
    if len(args) > 1 and args[2] == 'get-command-definitions':
        print_definitions()
    else:
        run_command(args[1], args[2], args[3], args[4:])
```

If we now run `oi myscript` it will output Hello World! as the code shows.

### Script definition
The first thing we will look at inside this script is the script definition. OpenIDE will expect to have the definitions written to stdout when the script is called with `myscript.py TOKEN_PATH get-command-definitions` The definition determines how basic docs and auto completion will work for your script. You can run `oi help myscript` to see what definition has been read from your script. The format is as seen above `command|"description" end` whith the option of sub commands / params inside.

The command parts of the definition has a few options. When using all lowercase for the command like `new` it will be interpreted as a command. If writing it in all uppercase like `FILENAME` it will assume that the user is supposted to input it. When starting the command with - like `-g` or `--global` it will assume that these are options. By wrapping the command in square braces like this `[new]` or `[FILENAME]` the command is marked as optional. The last option is overriding which is marked with double square braces like this `[[script]]`. We will look more into overriding command later.

Building up a definition for creating a new file and editing an existing file would look something like this:

```
Manages files|
new|"Creates a new file"
    FILENAME|"The name of the file to create" end
end
edit|"Edit a file"
    FILEPATH|"The path to the file you want to edit" end
end
```

### Running the script
When running a script OpenIDE will pass to it `TOKEN_PATH GLOBAL_PROFILE_NAME LOCAL_PROFILE_NAME CMD_ARG1 CMD_ARG2 CMD_ARG3...`. Inside the script anything that is written to stdout will be written out to the terminal by OpenIDE when calling the script. Stdin is also forwarded to support scripts getting user input.

Any type of special formatting/command/request is done using the | delimiter inside of a script. Supported are:

* `warning|some text` Outputs warning text
* `error|some text` Outputs error text
* `command|editor goto /my/file.txt|10|5` Runs an OpenIDE command.
    * end-of-command is printed to stdin when command has completed
* `request|editor get-caret` Runs a request where result is printed to stdin
    * end-of-conversation is printed to stdin when command has completed
    * editor, codemodel and languages are supported for request

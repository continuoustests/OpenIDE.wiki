When you want to grab command output from a script other than editor, codemodel and language command (see request samples) use standard process features. In this sample we are reading the configuration item `read-configuration.test` from the system and printing it to the output. If we cannot find the configuration entry we print en error to output.
> This sample is in python as I enjoy using python. You can use any language you want


```python
#!/usr/bin/env python
import sys, subprocess

# Runs process and returns lines ouputted by the process
def run_process(exe):
    p = subprocess.Popen(exe, stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
    lines = []
    while(True):
        retcode = p.poll() # returns None while subprocess is running
        line = p.stdout.readline().strip('\n').strip('\r')
        if line != "":
            lines.append(line)
        if(retcode is not None):
            break
    return lines

def print_definitions():
    # Definition format usually represented as a single line:

    # Script description|
    # command1|"Command1 description"
    #   param|"Param description" end
    # end
    # command2|"Command2 description"
    #   param|"Param description" end
    # end
    print("Reads configuration and prints value")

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
    lines = run_process(["oi","conf","read","read-configuration.test"])
    if len(lines) != 1:
        print("error|Could not find a config entry for read-configuration.test")
        return
    print("Entry is: "+lines[0])

if __name__ == "__main__":
    args = sys.argv
    if len(args) > 1 and args[2] == 'get-command-definitions':
        print_definitions()
    else:
        run_command(args[1], args[2], args[3], args[4:])
```
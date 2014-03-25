For a full list of available commands in OpenIDE run `oi help`. For more information about a specific command run `oi help COMMAND_NAME`.

## Configuration points
There are a few concepts that are important to OpenIDE. The first concepts we will look into is configuration. There is a global configuration point and a local configuration point. The global config point is located where you placed the binary files. If you run the command `oi conf read cfgpoint -g`. This command will output the global configuration point. This configuration point will contain configuration, scripts and plugins that are global to the machine you are on.

Your local configuration points are defined by you. You initialize local configuration points much like you do with the git init command. If you go to the root folder of your workspace / solution and type `oi init` it will create a .OpenIDE folder in this position. After you do this you can run `oi conf read cfgpoint` in this folder or any sub folder to print the path to the local config point. Not surprisingly this config point contains configuration and scripts local to this workspace / solution.

## Environment
Now that you have a local configuration point we can look into the OpenIDE environment. The environment consists of a few processes running in the background taking care of communicating with active plugins, a running editor and any other extension. While within your local configuration point you can start the environment by running the `oi environment start` command. Now if you run the `oi environment` command it will list running environments.

Lets have a look at some of what is going on inside here. First of all you can see some information about a running environment by running the `oi environment details KEY` where KEY is the path listed by the environment command. From the output you can see that it has a endpoint running but no editor meaning it's a headless environment. Ok, let's see what's going on inside. Run the `oi event-listener` command. After it has connected to the running environment try to create or modify a file. As you can see file system events are passing through the system.

To shut down a running environment use the `oi shutdown` command. This will shut down the running environment for the current configuration point. If you give shutdown the optional KEY argument it will shut down the specified environment.

## The editor
If you have gone through the nessecary steps to set up a supported editor
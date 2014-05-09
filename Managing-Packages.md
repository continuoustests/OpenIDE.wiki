A package can either be installed by referring to the package file directly or through a package source (repository). We will look into package sources a bit later. Installing a package is done using the `oi package install PACKAGE_NAME/PACKAGE_FILE` command. This command will install the package in your local active profile. If you want to install the package in your global active profile just add the -g option like this `oi package install PACKAGE_NAME/PACKAGE_FILE -g`.

After installing/creating packages you can list installed packages using `oi package`. To print more detailed information about a specific package using the `oi package read PACKAGE` command.
If you make any changes to an installed package you can use the package build command to create an updated installable package file. For more information on creating and building packages have a look at [Creating packages](Creating-packages).

To update or uninstall a package run `oi package update PACKAGE_NAME/PACKAGE_FILE` or `oi package uninstall PACKAGE_NAME`.

### Package sources

### Prerequisites
As OpenIDE is built on Microsofts .Net platform  you need to have either Microsoft .Net or [Xamarin's Mono runtime](http://www.mono-project.com) installed. It will run under the Linux, Windows and MacOSX platforms.

Requirements:
* .Net/Mono runtime
* Python
* On OSX => X11

(installing wmctrl on linux and osx gives improved window focus handling)

### Installation
You can either [[build it from source|Building-OpenIDE-from-source]] or you can simply get the latest binary version:

1. Clone this OpenIDE.binaries repository (https://github.com/continuoustests/OpenIDE.binaries.git)
2. Add the repository path to the $PATH environment variable
3. On osx run `oi conf interpreter.exe=/path/to/mono -g` to have .exe files handled by mono
4. Go to a terminal window and write the command "oi help" to see a list of available commands

### Setting up your editor
To have OpenIDE integrated to your editor go through the setup for you particular editor:
* [[Sublime]]
* [[vim]]
* [[Configured editor]]
The Editor Engine is a service that handles integrating with various text editors and exposing it's features through a basic null char terminated text tcp endpoint. It is written in C# and runs with both Microsoft .Net and mono. External applications wanting to integrate with it will connect to this endpoint sending commands. All commands sent will be re-published out to all connected clients in addition to the active plugin.

### Locating a running Editor Engine
Every running editor will write a connection file to $TempDir/EditorEngine/[pid].pid where [pid] is the applications process id. The first line of the file is the engines [[key path]] while the second line contains the port used by the editor.

### Editor plugins
For an editor to be supported it needs a plugin written for it. Every plugin has to conform to the [IEditor](https://github.com/continuoustests/EditorEngine/blob/master/src/EditorEngine.Core/Editors/IEditor.cs) interface in EditorEngine.Core. 

### Initializing editor

### Editor messages



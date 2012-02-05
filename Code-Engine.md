The Code Engine is a background service that keeps track of code information. It contains a basic null char terminated text tcp endpoint that external clients can connect to. The [[key path]] passed to it at startup decides what directories it handles. It uses a file system watcher to keep track of changes of files and directories inside the [[key path]]. For each changed file it will ask each [[supported language|supported languages]] plugin to provide all projects, files, type signatures and signature references if it supports the file extension. The Code Engine contains facilities for doing various searches and navigation.

### Start up parameters
OpenIDE.CodeEngine.exe key_path default_language list_of_languages

1 [[Key path]]

> [[Key path]] for the Code Engine.

2 [[Default language]]

> Language to use as the [[default language]] plugin. Use the plugin name or an empty string.

3 [[Supported languages]]

> A comma list of [[language plugins]] to use
### Version Support
Integration with vim is done through the NetBeans API so NetBeans support is required. Gvim is supported as it supports the NetBeans API.

### Configuring vim
In the EditorEngine plugins directory you will find vim.dll and the vim.executable and vim.parameters configuration files. You can either add the path to your gvim executable to the $PATH environment variable or configure vim.executable to point to gvim.

###Running OpenIDE with vim
To launch the editor run "oi editor vim".
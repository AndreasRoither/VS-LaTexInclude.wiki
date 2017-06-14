# Settings
Explanations for the settings

[General](#general)

- [Save Whitelsit](#savewhitelist)
- [Status bar](#statusbar)
- [Start on context click](#contextclick)
- [Use relative path](#relativepath)
- [Copy tex to clipboard](#copyclipboard)
- [Custom path](#custompath)

[Advanced](#advanced)

- [File context](#filecontext)
- [Folder context](#foldercontext)

___
## <a name="general"></a>General
- <a name="savewhitelist"></a>Save whitelist [Standard: ON]

  Save the current whitelist when closing the application. Removed endings or languages will be saved.

- <a name="statusbar"></a>Status bar [Standard: ON]

  Messages will be seen on the bottom of the application if the setting is active.

- <a name="contextclick"></a>Start on context click [Standard: ON]

  #### Only available if you registered the .exe in the file or folder context under the Advanced tab.
  If the setting is active the application is starting when clicking on the context menu item Open with LatexInclude from 
  the windows context menu. If the setting is not active, an outputfile will be generated without starting LatexInclude.

- <a name="relativepath"></a>Use relative path [Standard: Off]

  This allows you to generate a relative path from your working directory to the file directory.
  If set to active, two windows will pop up, one for the working directory and one for the file directory.

- <a name="copyclipboard"></a>Copy tex to clipboard [Standard: Off]
  
  If this setting is active, clicking on the tex button in the homeview will copy the finished tex code to your clipboard.
  Furthermore, you will get a notification instead of switching to the texteditor view.

- <a name="custompath"></a>Use custom start path [Standard: Off]

  If this setting is active, folder selection windows will have the path you set as startup path. To select a custom startup path for the folder selection click on the button "Path". If you want to delete the path click the "Clear" button.
___
## <a name="advanced"></a>Advanced
#### Must start the application as admin to use these.
- <a name="filecontext"></a>File context

  Register/unregisters file context menu item in the windows explorer context using the registry

- <a name="foldercontext"></a>Folder context

  Register/unregisters folder context menu item in the windows explorer context using the registry


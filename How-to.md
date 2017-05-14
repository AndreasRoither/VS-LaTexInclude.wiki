
- [Install](#install)
- [Update](#update)
- [Add languages or endings](#lore)
- [Your own templates](#yourowntemplates)

## <a name="install"></a> Installing LatexInclude
Download the latest release from here: [VS-LaTeX-Include release](https://github.com/AndiRoither/VS-LaTexInclude/releases)  
Place the .exe anywhere and run it. The application will create the necessary files. Make sure the application has the rights to do so (start as admin or change folder rights).

## <a name="update"></a> Updating LatexInclude
LaTexInclude automatically checks on startup if a new version is available.


## <a name="lore"></a> Adding languages or endings
Locate to the folder you placed the .exe in. Open the Ressource folder in which you will find a file called "WhiteList.txt". Open the file with a text editor and edit it to your liking. Languages are marked with # and every ending below the # will be categorized as that language till the next #.

## <a name="yourowntemplates"></a> Using your own latex templates
You can always use your own Latex code/text. Locate the folder you placed the .exe in and open up the Resources folder. If you can' find this folder it hasn't been created by the application yet. In this case start the application and close it after it started properly.

Following options (placeholder) are available for you to use in the template files:
- $Language$

  Will be replaced by the language associated with the file ending. 

  Example: Language C with ".c" and ".h" files in the whitelist. Files with ".c" and ".h" as ending will have C as 
  Language.

- $Path$

  Will be replaced with the path to your file. Could either be the relative path or the absolute path, depending on your settings.

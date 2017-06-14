
- [Install](#install)
- [Update](#update)
- [Add languages or endings](#lore)
- [Your own templates & premable](#yourowntemplates)

## <a name="install"></a> Installing LatexInclude
Download the latest release from here: [VS-LaTeX-Include release](https://github.com/AndiRoither/VS-LaTexInclude/releases)  
Place the .exe anywhere and run it. The application will create the necessary files. Make sure the application has the rights to do so (start as admin or change folder rights).

## <a name="update"></a> Updating LatexInclude
LaTexInclude automatically checks on startup if a new version is available. If a new version is available a window will open up, displaying information of the new update. You have three options:
- Download

  You can choose where you want to download the new .exe but standardpath is the executing folder (where you started the 
exe). After selecting the path, the new version will get downloaded. If a file "LaTexInclude.exe" is already existing, a file with a similiar name will be created. When the download is finished a commando prompt will open and delete the old .exe and rename the new .exe to "LaTexInlcude.exe". This wil ensure that if you already had settings or a registry entry that you still have the same settings.
- Github

  This will open up the Github page with the latest releases.

- Later

  This will allow you to continue without updating.


## <a name="lore"></a> Adding languages or endings
Locate to the folder you placed the .exe in. Open the Ressource folder in which you will find a file called "WhiteList.txt". Open the file with a text editor and edit it to your liking. Languages are marked with # and every ending below the # will be categorized as that language till the next #.

## <a name="yourowntemplates"></a> Using your own latex templates
You can always use your own Latex code/text. Locate the folder you placed the .exe in and open up the Resources folder. If you can' find this folder it hasn't been created by the application yet. In this case start the application and close it after it started properly. Additionally there is an option to use a premable.tex file. You can add all the stuff you want in it, basically its text or a header before your tex code.

To use a premable locate the Ressource folder and create a new file "premable.tex" without the ". That's it, now add your own stuff to it.

Following options (placeholder) are available for you to use in the template files, some can't be used in all of the templates:
- $Language$

  Will be replaced by the language associated with the file ending. 

  Example: Language C with ".c" and ".h" files in the whitelist. Files with ".c" and ".h" as ending will have C as 
  Language.

- $Path$

  Will be replaced with the path to your file. Could either be the relative path or the absolute path, depending on your settings.

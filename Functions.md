## Functions by Type

**Dialogs**

* BE_DisplayDialog
* BE_SelectFile
* BE_SelectFolder

**Clipboard**

* BE_ClipboardFormats
* BE_ClipboardText
* BE_SetClipboardText

**File**

* BE_CopyFile
* BE_CreateFolder
* BE_DeleteFile
* BE_FileExists
* BE_ListFilesInFolder
* BE_MoveFile
* BE_ReadTextFromFile
* BE_SelectFile
* BE_SelectFolder
* BE_StripInvalidUTF16CharactersFromXMLFile
* BE_WriteTextToFile

**XSLT**

* BE_ApplyXSLT
* BE_ApplyXSLTInMemory
* BE_XPath
* BE_XPathAll

**FileMaker**

* BE_FileMaker_Fields
* BE_FileMaker_Tables

**URLs**

* BE_GetURL
* BE_SaveURLToFIle
* BE_OpenURL

**Preferences**

* BE_GetPreference
* BE_SetPreference

**Misc**

* BE_ExecuteScript
* BE_ExecuteShellCommand
* BE_ExtractScriptVariables
* BE_FileMakerSQL
* BE_GetLastError
* BE_MessageDigest
* BE_StripInvalidUTF16CharactersFromXMLFile

**Constants**

* BE_AlternateButton
* BE_CancelButton
* BE_OKButton
* BE_FileType_All
* BE_FileType_File
* BE_FileType_Folder
* BE_MessageDigestType_MD5
* BE_MessageDigestType_SHA256

**Version**

* BE_Version
* BE_VersionAutoUpdate

Notes about file paths : The paths used by the plugin are Operating System paths, not FileMaker paths.  To get an example of the sorts of paths required, use the BE_SelectFile function, and choose a file with a known path.

## BE_AlternateButton

Returns true when the user clicks the alternateButton option of the BE_DisplayDialog function.

Version : 1.0  
Result : True or False  

## BE_ApplyXSLT ( xmlPath; xslt; outputPath )

Applies the XSLT given by the _xslt_ parameter, to the XML file at _xmlPath_, and writes the output to _outputPath_.  

Version : 1.0  
Parameters :  
xmlPath : a system file path.  
xslt : the text content of the xslt to process with.  
xmlPath : a system file path for the output file.  

Result : 0 when successful.  Otherwise will return any error text that the process generates.

## BE_ApplyXSLTInMemory ( xml; xslt )

Applies the XSLT given by the _xslt_ parameter, to the XML given by the _xml_ parameter, and and returns the result.  

Version : 1.2  
Parameters :  
xml : the xml to process.  
xslt : the text content of the xslt to process with.  

Result : Output will be the result of the process.  Otherwise will return any error text that the process generates.

## BE_CancelButton

Returns true when the user clicks the cancelButton option of the BE_DisplayDialog function.

Version : 1.0  
Result : True or False  

## BE_ClipboardFormats

Returns a return delimited list of the formats of the content of the current clipboard.

Version : 1.0  
Result : A text list of clipboard formats  

## BE_ClipboardText ( format )

Tries to convert the item on the current clipboard, designated by the _format_ passed to the function.  The function will only deal with text objects, so other clipboard types are ignored.

Version : 1.0  
Result : The content of the clipboard, or empty for non-text objects.  

## BE_CopyFile ( from; to )

Copies the file specified in the _from_ parameter, to the location in the _to_ parameter.

Version : 1.1  
Parameters :  
from : a system file path.  
to : a system file path.  

Result : 0 for a successful copy, or an OS error number for failure. eg 17 if a file already exists with the to name.  In that case the file isn't copied, original file in the to location is not overwritten.  

This function does not behave the same as /bin/cp. 

Important to note that the 'to' path needs to end with the desired name of the file.

eg. BE_CopyFile ( /Users/username/Desktop/fileA.fp7; /Users/username/path/to/file/fileA_copy.fp7 )

## BE_CreateFolder ( path )

Creates a new folder at the location _path_.  This doesn't create any subfolders required, so will only create one folder at a time.

Version : 1.0  
Parameters :  
path : a system file path.  

Result : 0 for success, or an OS error number for failure, eg : 2 if the folder was not created successfully (usually because the path is invalid).  

## BE_DeleteFile ( path )

Deletes the file at location _path_.  This function doesn't send files to the trash or recycle bin, so use with caution.  Files deleted are gone.

Version : 1.0  
Parameters :  
path : a system file path.  

Result : 0 for success, 0 if the file doesn't exist, 1 if the file to delete is locked and can't be deleted, or an OS error number for failure.

## BE_DisplayDialog ( title; message; defaultButton {; cancelButton; alternateButton } )

Puts up a dialog almost exactly the same as the one that you can get with the Show Custom Dialog script step, minus the fields, but with the additional option of allowing programmable button names.  Use this as a replacement for this step when calculated buttons are required.

Version : 1.0  
Parameters :  
title : the dialog title.  
message : the content of the dialog.  
defaultButton : required - the left most button text.  
cancelButton ( optional ) : when empty or not included this button will not be shown.  
alternateButton ( optional ) : when empty or not included this button will not be shown.   

Result : A number corresponding to which button is pressed : 1= defaultButton, 2= cancelButton, 3= alternateButton.  

## BE_ExecuteScript ( scriptName {; fileName; parameter } )

Performs the script in the current file ( if no fileName provided, or in fileName if available ).

Version : 1.2  
Parameters :  
scriptName : the name of the script to perform.  
fileName ( optional ) : a filename to locate the script.  Defaults to the current file if not supplied.  
parameter ( optional ) : the parameter to pass to the script called.   

Result : A number corresponding to which button is pressed : 1= defaultButton, 2= cancelButton, 3= alternateButton.  

## BE_ExecuteShellCommand ( command {; waitForResponse } )

Performs a command line script of the _command_ parameter.  Essentially the same as using Terminal on the Mac, or CMD.exe on Windows.

Version : 1.1  ( Modified in version 1.2 to include an optional waitForResponse parameter. )
Parameters :  
command : the content of the command to run.  
waitForResponse ( optional ) : If True will wait for the command to complete.  If false will return to FileMaker immediatly regardless of the result.  

Result : the result of the command, if any.  

## BE_ExtractScriptVariables ( calculation )

Takes a block of text as the parameter _calculation_, and returns a paragraph delimited list of all of the variables in the text.  For example you can run this on the text of a calculation and it tells you which variables, both global and local, are in the text.

Version : 1.0  
Parameters :  
calculation : a FileMaker calculation text block.  

Result : a list of variables in the text, if any.  

## BE_FileExists ( path )

Checks if the file or folder given in the _path_ exists and returns True or False.  For folders it accepts the name of the folder (and reports existence correctly) with or without a trailing "/".

Version : 1.0  
Parameters :  
path : a system file path. 
 
Result : True ( 1 ) if the file exists, False ( 0 ) if the path doesn't correspond to a file - ie file not found.  

## BE_FileMaker_Fields

Returns a list of the fields in open files.

Version : 1.1  
Result :  returns a list of fields with the following values separated by tabs :  
	table occurrence name  
	name  
	type  
	id  
	class  
	repetitions  
	modification count   

## BE_FileMaker_Tables

Returns a list of the Tables in open files.

Version : 1.1  
Result : returns a list of TOs with the following values separated by tabs :  
	table occurrence name  
	table occurrence id  
	table name  
	file name  
	schema modification count   

## BE_FileMakerSQL ( sqlStatement {; columnSeparator; rowSeparator } )

Perfomrs SQL commands on the tables inside FileMaker.

Version : 1.2
Parameters :  
sqlStatement : the command to perform.  
columnSeparator ( optional ) : the column separator for the output data - single characters only.  
rowSeparator ( optional ) : the row separator for the output data - single characters only.  

Result : a return separated list of file names.  Returns a ? if the path is invalid.  

## BE_FileType_All
## BE_FileType_File
## BE_FileType_Folder

Version : 1.2

The functions are type constants for use with the BE_ListFilesInFolder function.  This allows you to specify types by name instead of number.

## BE_GetPreference ( key {; domain} )

Gets the preference value stored by BE_SetPreference that has the matching key.

Version : 1.3
Parameters :  
key : the key code for the value to return.  
domain ( optional ) : the domain value of where to locate the preference file.  If not included, it will be 

    Mac :  au.com.goya.baseelements.plugin-user
    Windows : Software\\Goya\\BaseElements\\PluginUser    ( stored inside HKEY_CURRENT_USER ).

You can override the domain to specify a different file name on the mac, or a different path on Windows.  To respect the various OS conventions you should use something similar to the above.

Result : the value found at the domain, stored against the key.  Returns blank if the key or the domain does not exist, or "?" if there are any other errors.

## BE_GetLastError

Returns the last error generated by the plugin.  Not currently applicable in all situtations.

Version : 1.2
Result : the code or text of the last error generated by a function call.  

## BE_GetURL ( url {; filename ; username ; password } )

Does a http GET function and returns the results.  This uses the curl library so output will be similar to that.

Version : 1.2
Parameters :  
url : the url to retrieve.  
filename ( optional ) : Required if you're saving the contents of the url ( i.e. text or a file ) into a container field.  The container field uses the name supplied here for the name of the resulting file.
username ( optional ) : The username if the url requires authentication.
password ( optional ) : The password if the url requires authentication.

Result : the code or text of the last error generated by a function call.  

## BE_ListFilesInFolder ( path {; type } )

Lists the contents of a folder at the _path_, both files and folders.

Version : 1.1  Modified in 1.2 to include the optional type parameter.
Parameters :  
path : a system file path.  
type ( optional ) : The type of files required, either Files, Folders or both.  Default is to files only.  Use the functions BE_FileType_All, BE_FileType_File and BE_FileType_Folder to request specific types.

Result : a return separated list of file names.  Returns a ? if the path is invalid.  

## BE_MessageDigest ( text {; type } )

Returns a hash value generated by the MD5 or SHA functions from the text given.

Version : 1.2
Parameters :  
text : the text to process.  
type ( optional ) : The type of hashing function to use.  Default is to use SHA256.

Result : the output of the hash function specified.

## BE_MessageDigestType_MD5
## BE_MessageDigestType_SHA256

Version : 1.2

The functions are type constants for use with the BE_MessageDigest function.  This allows you to specify types by name instead of number.

## BE_MoveFile ( from; to )

Moves the file specified in the _from_ parameter, to the location in the _to_ parameter.

Version : 1.1  
Parameters :  
from : a system file path.  
to : a system file path.  

Result : 0 for a successful move, or an OS error number for failure.  

## BE_OKButton

Returns true when the user clicks the defaultButton option of the BE_DisplayDialog function.

Version : 1.0  
Result : True or False  

## BE_OpenURL ( url )

Sends the _url_ to the users default web browser.

Version : 1.1  
Parameters :  
url : a url.  

Result : no result.  

## BE_ReadTextFromFile ( path )

Reads the contents of the file at _path_ as text and returns the content.

Version : 1.0  
Parameters :  
path : a system file path.  

Result : content of the file if it exists, ? for an invalid path or a system level error code for a failure to read the file.  

## BE_SaveURLToFIle ( url; path {; username ; password } )

Does a http GET function and writes the result to disk.  This uses the curl library so output will be similar to that.

Version : 1.2
Parameters :  
url : the url to retrieve.  
path : the path to write the file to.  
username ( optional ) : The username if the url requires authentication.
password ( optional ) : The password if the url requires authentication.

Result : the code or text of the last error generated by a function call.  

## BE_SelectFile ( prompt )

Displays the standard OS select file dialog.  Changes the title of the dialog to the _prompt_ specified.

Version : 1.0  
Parameters :  
prompt : the text to display in the dialog.  

Result : the path to the file selected, or an empty string if the user cancels.  

## BE_SelectFolder ( prompt )

Displays the standard OS select folder dialog which doesn't allow you to choose a file, only a folder.  Changes the title of the dialog to the _prompt_ specified.

Version : 1.0  
Parameters :  
prompt : the text to display in the dialog.  

Result : the path to the folder selected, or an empty string if the user cancels.  

## BE_SetClipboardText ( text; format )

Sets the clipboard to the _text_ and applies a clipboard _format_.  Clipboard formats are usually set by the application and depend on the content types.  When setting a type it's best to copy a sample and then use BE_ClipboardFormats to see what types are used.  You only need to apply a single _format_ when setting the clipboard.

Version : 1.0  
Parameters :  
text : the text to set the clipboard to.  
format : the format code for the content.  

Result : the path to the file selected, or an empty string if the user cancels.  

## BE_SetPreference ( key; value {; domain} )

Sets the preference _value_ with the _key_ in the preferences file located at the _domain_.

Version : 1.3
Parameters :  
key : the key code for the value to set.  
value : value to store.  
domain ( optional ) : the domain value of where to locate the preference file.  If not included, it will be 

    Mac :  au.com.goya.baseelements.plugin-user
    Windows : Software\\Goya\\BaseElements\\PluginUser    ( stored inside HKEY_CURRENT_USER ).

You can override the domain to specify a different file name on the mac, or a different path on Windows.  To respect the various OS conventions you should use something similar to the above.

Result : 1 if storing the preference was successful, "?" if there was an error.

## BE_StripInvalidUTF16CharactersFromXMLFile ( path )

Modifies the content of the text file at _path_ and removes any Invalid UTF16 characters from the file.

Version : 1.0  
Parameters :  
path : a system file path.  

Result : an empty string on success or an OS level error code on failure.  

## BE_Version

The plugin version number as text. For example: "1.1.3".

Version : 1.0  
Result : The version text.  

## BE_VersionAutoUpdate

The text of the plugin number, formatted as an 8 digit number.

Version : 1.0  
Result : The version number, like 00010712

## BE_WriteTextToFile ( path; text {; append} )

Writes the contents specified in _text_ to the file at the _path_.  Using the optional _append_ parameter you can choose to either write a new file ( or overwrite an existing one ), or to append the text to the end of the file.

Version : 1.0  
Parameters :  
path : a system file path.  
text : the contents to write to the file.  
append ( optional ) : True or False - True will append to the file, False or no parameter will either write over an existing file or set the contents of a new file.  

Result : 0 on success, ? for an invalid path and a OS error code on failures.  

## BE_XPath ( xml; xpath {; namespaceList } )

This finds the first instance of a node at the path _xpath_ within the text _xml_. 

Version : 1.2 
Parameters :  
xml : the XML text to use.  
xpath : the path to the node you require.  
namespaceList ( optional ) : Namespace list. Format "prefix1=href1 prefix2=href2..." 

Result : the text content of the nodes at the xpath location.  

## BE_XPathAll ( xml; xpath {; namespaceList } )

This finds all instances of a node at the path _xpath_ within the text _xml_. 

Version : 1.2
Parameters :  
xml : the XML text to use.  
xpath : the path to the node you require.  
namespaceList ( optional ) : Namespace list. Format "prefix1=href1 prefix2=href2..." 

Result : the text content of the nodes at the xpath location.  

## Functions by Type

**Dialogs**

* [BE_DisplayDialog](#BE_DisplayDialog)

* [BE_ProgressDialog](#BE_ProgressDialog)

* [BE_ProgressDialog_Update](#BE_ProgressDialog_Update)

* [BE_SelectFile](#BE_SelectFile)

* [BE_SelectFolder](#BE_SelectFolder)


**Clipboard**

* [BE_ClipboardFormats](#BE_ClipboardFormats)

* [BE_ClipboardText](#BE_ClipboardText)

* [BE_SetClipboardText](#BE_SetClipboardText)


**File**

* [BE_CopyFile](#BE_CopyFile)

* [BE_CreateFolder](#BE_CreateFolder)

* [BE_DeleteFile](#BE_DeleteFile)

* [BE_FileExists](#BE_FileExists)

* [BE_FileSize](#BE_FileSize)

* [BE_ListFilesInFolder](#BE_ListFilesInFolder)

* [BE_MoveFile](#BE_MoveFile)

* [BE_OpenFile](#BE_OpenFile)

* [BE_ReadTextFromFile](#BE_ReadTextFromFile)

* [BE_SaveFileDialog](#BE_SaveFileDialog)

* [BE_SelectFile](#BE_SelectFile)

* [BE_SelectFolder](#BE_SelectFolder)

* [BE_SetTextEncoding](#BE_SetTextEncoding)

* [BE_StripInvalidUTF16CharactersFromXMLFile](#BE_StripInvalidUTF16CharactersFromXMLFile)

* [BE_WriteTextToFile](#BE_WriteTextToFile)


**XSLT and JSON**

* [BE_ApplyXSLT](#BE_ApplyXSLT)

* [BE_ApplyXSLTInMemory](#BE_ApplyXSLTInMemory)

* [BE_JSON_ArraySize](#BE_JSON_ArraySize)

* [BE_JSON_Encode](#BE_JSON_Encode)

* [BE_JSON_Error_Description](#BE_JSON_Error_Description)

* [BE_JSONPath](#BE_JSONPath)

* [BE_StripXMLNodes](#BE_StripXMLNodes)

* [BE_XML_Parse](#BE_XML_Parse)

* [BE_XPath](#BE_XPath)

* [BE_XPathAll](#BE_XPathAll)


**FileMaker**

* [BE_FileMaker_Fields](#BE_FileMaker_Fields)  **Removed**

* [BE_FileMaker_Tables](#BE_FileMaker_Tables)  **Removed**


**URLs**

* [BE_Curl_Set_Option](#BE_Curl_Set_Option)

* [BE_FTP_Upload](#BE_FTP_Upload)

* [BE_GetURL](#BE_GetURL)

* [BE_HTTP_DELETE](#BE_HTTP_DELETE)

* [BE_HTTP_POST](#BE_HTTP_POST)

* [BE_HTTP_PUT_DATA](#BE_HTTP_PUT_DATA)

* [BE_HTTP_PUT_FILE](#BE_HTTP_PUT_FILE)

* [BE_HTTP_Response_Code](#BE_HTTP_Response_Code)

* [BE_HTTP_Response_Headers](#BE_HTTP_Response_Headers)

* [BE_HTTP_Set_Custom_Header](#BE_HTTP_Set_Custom_Header)

* [BE_HTTP_Set_Proxy](#BE_HTTP_Set_Proxy)

* [BE_OpenURL](#BE_OpenURL)

* [BE_SaveURLToFile](#BE_SaveURLToFile)

* [BE_Xero_SetTokens](#BE_Xero_SetTokens)


**Encoding and Encryption**

* [BE_Base64_Decode](#BE_Base64_Decode)

* [BE_Base64_Encode](#BE_Base64_Encode)

* [BE_Base64_URL_Encode](#BE_Base64_URL_Encode)

* [BE_Decrypt_AES](#BE_Decrypt_AES)

* [BE_Encrypt_AES](#BE_Encrypt_AES)

* [BE_HMAC](#BE_HMAC)

* [BE_MessageDigest](#BE_MessageDigest)


**Preferences**

* [BE_GetPreference](#BE_GetPreference)

* [BE_SetPreference](#BE_SetPreference)


**Zip**

* [BE_Unzip](#BE_Unzip)

* [BE_Zip](#BE_Zip)


**Time**

* [BE_CurrentTimeMilliseconds](#BE_CurrentTimeMilliseconds)

* [BE_TimeZoneOffset](#BE_TimeZoneOffset)

* [BE_UTCMilliseconds](#BE_UTCMilliseconds)


**Errors**

* [BE_GetLastDDLError](#BE_GetLastDDLError)

* [BE_GetLastError](#BE_GetLastError)


**Misc**

* [BE_ExecuteScript](#BE_ExecuteScript)

* [BE_ExecuteShellCommand](#BE_ExecuteShellCommand)  **Removed**

* [BE_ExecuteSystemCommand](#BE_ExecuteSystemCommand)

* [BE_ExportFieldContents](#BE_ExportFieldContents)

* [BE_ExtractScriptVariables](#BE_ExtractScriptVariables)

* [BE_FileMakerSQL](#BE_FileMakerSQL)

* [BE_GetLastError](#BE_GetLastError)

* [BE_StripInvalidUTF16CharactersFromXMLFile](#BE_StripInvalidUTF16CharactersFromXMLFile)


**Value Lists**

* [BE_Values_FilterOut](#BE_Values_FilterOut)

* [BE_Values_Sort](#BE_Values_Sort)

* [BE_Values_Unique](#BE_Values_Unique)


**Constants**

* [BE_AlternateButton](#BE_AlternateButton)

* [BE_CancelButton](#BE_CancelButton)

* [BE_OKButton](#BE_OKButton)

* [BE_FileType_All](#BE_FileType_All)

* [BE_FileType_File](#BE_FileType_File)

* [BE_FileType_Folder](#BE_FileType_Folder)

* [BE_MessageDigestType_MD5](#BE_MessageDigestType_MD5)

* [BE_MessageDigestType_SHA256](#BE_MessageDigestType_SHA256)


**Version**

* [BE_Version](#BE_Version)

* [BE_VersionAutoUpdate](#BE_VersionAutoUpdate)


Notes about file paths : The paths used by the plugin are Operating System paths, not FileMaker paths.  To get an example of the sorts of paths required, use the BE_SelectFile function, and choose a file with a known path.

## <a name="BE_AlternateButton">BE_AlternateButton</a>

Returns true when the user clicks the alternateButton option of the BE_DisplayDialog function.

Version : 1.0  

Result : True or False  

## <a name="BE_ApplyXSLT">BE_ApplyXSLT</a> ( xmlPath; xslt; outputPath )

Applies the XSLT given by the _xslt_ parameter, to the XML file at _xmlPath_, and writes the output to _outputPath_.  

Version : 1.0  

Parameters :  
xmlPath : a system file path.  
xslt : the text content of the xslt to process with.  
xmlPath : a system file path for the output file.  

Result : 0 when successful.  Otherwise will return any error text that the process generates.

## <a name="BE_ApplyXSLTInMemory">BE_ApplyXSLTInMemory</a> ( xml; xslt )

Applies the XSLT given by the _xslt_ parameter, to the XML given by the _xml_ parameter, and and returns the result.  

Version : 1.2  

Parameters :  
xml : the xml to process.  
xslt : the text content of the xslt to process with.  

Result : Output will be the result of the process.  Otherwise will return any error text that the process generates.

## <a name="BE_Base64_Decode">BE_Base64_Decode</a> ( text {; name } )

Decodes _text_ from Base64 into it's original value.

Version : 1.3  

Parameters :  
text : the text to decode.  
name ( optional ) : the name of the output file.

Result : by default will output plain text.  By using a name for the output you can also decode binary data such as images into a container field.  These are stored as files, in much the same way as a insert file operation would produce.  So if you're decoding a jpeg file, you need to specify a name ending in .jpg or .jpeg in order to get a valid result.  If you're decoding text, leave the name off and set the result into a text field or variable.

## <a name="BE_Base64_Encode">BE_Base64_Encode</a> ( data )

Encodes _data_ as Base64 values.

Version : 1.3  

Parameters :  
data : the data to encode.  

Result : You can either encode plain text or binary files.  If you're encoding a binary file, first insert it into a container field using the FileMaker script step "Insert File", and pass the contents of the field to this function.  Text encoding can come from any other source.

Examples :

`BE_Base64_Encode ( "sometexthere" )  //just encoding plain text`

`BE_Base64_Encode ( tableName::textField )  //just encoding plain text`

`BE_Base64_Encode ( tableName::containerField )  //encoding the file from an "Insert File" script step. ( "Insert Image" won't work. )`


## <a name="BE_Base64_URL_Encode">BE_Base64_URL_Encode</a> ( data )

Encodes _data_ as Base64 values with url safe encoding.  URL safe encoding gives output that is consistent with other online tools such as php.

Version : 2.0

Parameters :  
data : the data to encode.  

Result : You can either encode plain text or binary files.  If you're encoding a binary file, first insert it into a container field using the FileMaker script step "Insert File", and pass the contents of the field to this function.  Text encoding can come from any other source.

## <a name="BE_CancelButton">BE_CancelButton</a>

Returns true when the user clicks the cancelButton option of the BE_DisplayDialog function.

Version : 1.0  

Result : True or False  

## <a name="BE_ClipboardFormats">BE_ClipboardFormats</a>

Returns a return delimited list of the formats of the content of the current clipboard.

Version : 1.0  

Result : A text list of clipboard formats, for example, copying FileMaker Script Steps on the mac will give the formats :

	dyn.ah62d4rv4gk8zuxnxnq
	CorePasteboardFlavorType 0x584D5353

## <a name="BE_ClipboardText">BE_ClipboardText</a> ( format )

Tries to convert the item on the current clipboard, designated by the _format_ passed to the function.  The function will only deal with text objects, so other clipboard types are ignored.

Version : 1.0  

Result : The content of the clipboard, or empty for non-text objects.  

Example :

`BE_ClipboardText ( "dyn.ah62d4rv4gk8zuxnxnq" ) // turns a copied FileMaker Script Step into the text XML representation.`

## <a name="BE_CopyFile">BE_CopyFile</a> ( from; to )

Copies the file specified in the _from_ parameter, to the location in the _to_ parameter.

Version : 1.1  

Parameters :  
from : a system file path.  
to : a system file path.  

Result : 0 for a successful copy, or an OS error number for failure. eg 17 if a file already exists with the to name.  In that case the file isn't copied, original file in the to location is not overwritten.  

This function does not behave the same as /bin/cp. 

Important to note that the 'to' path needs to end with the desired name of the file.

Examples :

`BE_CopyFile ( "/Users/username/Desktop/fileA.fp7" ; "/Users/username/path/to/file/fileA_copy.fp7" )`

## <a name="BE_CreateFolder">BE_CreateFolder</a> ( path )

Creates a new folder at the location _path_.  This doesn't create any subfolders required, so will only create one folder at a time.

Version : 1.0

Version : 2.1 : changed the folder to be recursive, so any required subfolders are also created.  

Parameters :  
path : a system file path.  

Result : 0 for success, or ? for an error.  An OS error number is returned in the BE_GetLastError function for failure, eg : 2 if the folder was not created successfully (usually because the path is invalid).  

Examples :

`BE_CreateFolder ( "/Users/username/Desktop/myNewFolder" )`

`BE_CreateFolder ( "/Users/username/Desktop/myNewFolder/anotherNewFolder" ) //Creates both myNewFolder and anotherNewFolder. Requires v2.1.0 or later.`

## <a name="BE_Curl_Set_Option">BE_Curl_Set_Option</a> ( option ; value )

Sets one of the Curl library optional variables, as used in all of the HTTP functions.  The list of possible options is documented here : http://www.goya.com.au/blog/curl-options-our-filemaker-plugin  but the list of possible values depends on the option being set.  Some require explicit values ( such as CURLOPT_USERAGENT ) and others require a flag.  The full list of options and their possible values is in the curl documentation here: http://curl.haxx.se/libcurl/c/curl_easy_setopt.html

Restoring all values to their default can be done with 

`BE_Curl_Set_Option`

Restoring any one value to it's default state requires you to send the default value for that option, which will be different depending on the option you used.

Version : 2.1

Parameters :  
option : the name of the option to set.  
option : the value to set it to.  

Result : NA  

Examples :

`BE_Curl_Set_Option ( "CURLOPT_HTTPAUTH" ; 1 ) //Use "Basic" Authentication`
`BE_Curl_Set_Option ( "CURLOPT_HTTPAUTH" ) //Clear out any previous custom settings for this option`
`BE_Curl_Set_Option //Clear all custom options at once.`

## <a name="BE_CurrentTimeMilliseconds">BE_CurrentTimeMilliseconds</a>

Returns the current time as number of milliseconds.  Effectively the same as GetAsNumber ( Get ( CurrentTimestamp ) ).

Version : 2.0  

Result : The current time as number of milliseconds.  


## <a name="BE_Decrypt_AES">BE_Decrypt_AES</a> ( key ; text )

Decrypts the value in _text_ encrypted with the BE_Encrypt_AES function and using the supplied _key_.
	
Version : 2.3

Parameters :  
key : the secret key used in the BE_Encrypt_AES function when the text was Encrypted.  
text : the text to be decoded.  

Result : The raw text.  


## <a name="BE_DeleteFile">BE_DeleteFile</a> ( path )

Deletes the file at location _path_.  This function doesn't send files to the trash or recycle bin, so use with caution.  Files deleted are gone.

Version : 1.0  

Parameters :  
path : a system file path.  

Result : 0 for success, 0 if the file doesn't exist, 1 if the file to delete is locked and can't be deleted, or an OS error number for failure.

Examples :

`BE_DeleteFile ( "/Users/username/Desktop/myNewFolder" ) //deletes a folder and all of it's contents`

`BE_DeleteFile ( "/Users/username/Desktop/fileA.fp7" ) //deletes a file`


## <a name="BE_DisplayDialog">BE_DisplayDialog</a> ( title; message; defaultButton {; cancelButton; alternateButton } )

Puts up a dialog almost exactly the same as the one that you can get with the Show Custom Dialog script step, minus the fields, but with the additional option of allowing programmable button names.  Use this as a replacement for this step when calculated buttons are required.

Version : 1.0  

Parameters :  
title : the dialog title.  
message : the content of the dialog.  
defaultButton : required - the left most button text.  
cancelButton ( optional ) : when empty or not included this button will not be shown.  
alternateButton ( optional ) : when empty or not included this button will not be shown.   

Result : A number corresponding to which button is pressed : 1= defaultButton, 2= cancelButton, 3= alternateButton.  


## <a name="BE_Encrypt_AES">BE_Encrypt_AES</a> ( key ; text )

Performs AES Encryption on the supplied _text_, using _key_.  The intention of this is purely that anything encrypted by the plugin can only be decrypted by the plugin, although it is based on open standards, so could work outside as well.

Version : 2.3 

Parameters :  
key : the secret key to use to encrypt the string.  
text : the text to be encoded.  To encode a file, use Base64 on the file first.  

Result : The encrypted text.  


## <a name="BE_ExecuteScript">BE_ExecuteScript</a> ( scriptName {; fileName; parameter } )

Performs the script in the current file ( if no fileName provided, or in fileName if available ).  Scripts are run when the current script queue is empty, so you can't have a calculation within a script, call a script and have it start immediately, it will run at the completion of the current script.  Script results are not set and cannot be returned.

Version : 1.2  

Parameters :  
scriptName : the name of the script to perform.  
fileName ( optional ) : a filename to locate the script.  Defaults to the current file if not supplied.  Be aware, there is an issue in the plugin API where filenames can only have a single "." in their name.  Files with more than one will return an error 100 - File is missing.  
parameter ( optional ) : the parameter to pass to the script called.   

Result : 0 for success or ? for failure.

## <a name="BE_ExecuteShellCommand">BE_ExecuteShellCommand</a> ( command {; waitForResponse } )

**Deprecated - this function still exists and will work, but no longer appears in the function list.  Please use BE_ExecuteSystemCommand instead.**

Performs a command line script of the _command_ parameter.  Essentially the same as using Terminal on the Mac, or CMD.exe on Windows.

Version : 1.1 

Version : 1.2 : Modified to include an optional waitForResponse parameter.

Version : 2.0 : Deprecated.

Version : 3.0 : Removed.

Parameters :  
command : the content of the command to run.  
waitForResponse ( optional ) : If True will wait for the command to complete.  If false will return to FileMaker immediatly regardless of the result.  

On Windows you need to prefix your command with "cmd.exe /c".  For example "cmd.exe /c dir" will list the directory contents.  No prefix is required for Mac.

Result : the result of the command, if any.  

## <a name="BE_ExportFieldContents">BE_ExportFieldContents</a> ( field ; outputPath )

Exports the contents of container fields to disk at the _outputPath_ specified.  Container fields should be inserted via "Insert File".  This provides a similar functionality to the Export Field Contents script step, but is also available via FileMaker Server.

Version : 3.0

Parameters :  
field : the content of the command to run.  
outputPath : a system file path.  

Result : 0 for success, or ? for failure.  Error codes can be retrieved with BE_GetLastError.

## <a name="BE_ExecuteSystemCommand">BE_ExecuteSystemCommand</a> ( command {; timeout } )

Performs a command line script of the _command_ parameter.  Essentially the same as using Terminal on the Mac, or CMD.exe on Windows.

Version : 2.0

Parameters :  
command : the content of the command to run.  
timeout ( optional ) : A value, in milliseconds that the plugin should wait for a result before returning.  Using a value of -1 will wait forever, until the command finishes.  A value of 0 will return to FileMaker immediatly, and any other value will wait a maximum of the time in milliseconds or when the command finishes, whichever is first.  

On Windows you need to prefix your command with "cmd.exe /c".  For example "cmd.exe /c dir" will list the directory contents.  No prefix is required for Mac.

On the Mac this uses the "sh" shell, which is different from the default Terminal.app shell which is "bash".  There can be syntax differences between commands using these shells, so if you find a difference between the two, first try running BE_ExecuteSystemCommand ( "/bin/bash -c \"commandhere\"" ) to see if that removes the difference.

Result : the result of the command, if any, up to the point of the timeout.  Function calls that have a timeout of 0 will not return any values ( obviously ).

## <a name="BE_ExtractScriptVariables">BE_ExtractScriptVariables</a> ( calculation )

Takes a block of text as the parameter _calculation_, and returns a paragraph delimited list of all of the variables in the text.  For example you can run this on the text of a calculation and it tells you which variables, both global and local, are in the text.

Version : 1.0  

Parameters :  
calculation : a FileMaker calculation text block.  

Result : a list of variables in the text, if any.  

## <a name="BE_FileExists">BE_FileExists</a> ( path )

Checks if the file or folder given in the _path_ exists and returns True or False.  For folders it accepts the name of the folder (and reports existence correctly) with or without a trailing "/".

Version : 1.0  

Parameters :  
path : a system file path. 
 
Result : True ( 1 ) if the file exists, False ( 0 ) if the path doesn't correspond to a file - ie file not found.  

## <a name="BE_FileMaker_Fields">BE_FileMaker_Fields</a>

**Deprecated - this function still exists and will work, but no longer appears in the function list.  This is now available via the internal ExecuteSQL API.**

Returns a list of the fields in the current open file.

Version : 1.1  

Version : 2.0 : Deprecated.

Version : 3.0 : Removed.

Result :  returns a list of fields with the following values separated by tabs :  

	table occurrence name  
	name  
	type  
	id  
	class  
	repetitions  
	modification count   

## <a name="BE_FileMaker_Tables">BE_FileMaker_Tables</a>

**Deprecated - this function still exists and will work, but no longer appears in the function list.  This is now available via the internal ExecuteSQL API.**

Returns a list of the Tables in the current open file.

Version : 1.1  

Version : 2.0 : Deprecated.

Version : 3.0 : Removed.

Result : returns a list of TOs with the following values separated by tabs :  

	table occurrence name  
	table occurrence id  
	table name  
	file name  
	schema modification count   

## <a name="BE_FileMakerSQL">BE_FileMakerSQL</a> ( sqlStatement {; columnSeparator; rowSeparator ; database } )

Performs SQL commands on the tables inside FileMaker.

Version : 1.2  

Parameters :  
sqlStatement : the command to perform.  
columnSeparator ( optional ) : the column separator for the output data - single characters only.  
rowSeparator ( optional ) : the row separator for the output data - single characters only.  
database ( optional, introduced in 1.3 ) : allows you to specify an open database other than the current one.  

Result : Empty String or ? for direct errors.  All SQL/DDL errors can be obtained via the BE_GetLastDDLError function.

## <a name="BE_FileSize">BE_FileSize</a> ( path )

Returns the number of bytes in the file at _path_.

Version : 2.0  

Parameters :  
path : the path to the file.  
Result : returns a number corresponding to the number of bytes in the file.

## <a name="BE_FileType_All">BE_FileType_All</a>
## <a name="BE_FileType_File">BE_FileType_File</a>
## <a name="BE_FileType_Folder">BE_FileType_Folder</a>

Version : 1.2

The functions are type constants for use with the BE_ListFilesInFolder function.  This allows you to specify types by name instead of number.

## <a name="BE_FTP_Upload">BE_FTP_Upload</a> ( url ; data {; username ; password } )

Uploads the to the ftp _url_ specified, the container field  _data_.

Version : 3.0  

Parameters :  
url : the ftp url to upload to.  
data : the container field file to upload.  
username ( optional ) : The username if the url requires authentication.  
password ( optional ) : The password if the url requires authentication.  

`BE_FTP_Upload ( "ftp://example.com/path/folder/" & FTPTest::File ; FTPTest::File )`

`BE_FTP_Upload ( "sftp://example.com:2000/path/folder/" & FTPTest::File ; FTPTest::File ; "account" ; "password" )`


## <a name="BE_GetLastDDLError">BE_GetLastDDLError</a>

Returns the last DDL error generated by the plugin.

Version : 2.0 

Result : DDL errors are errors when using the ALTER TABLE, CREATE INDEX or DROP INDEX functions in the FileMaker SQL engine.  In this case only when using BE_FileMakerSQL and these SQL commands.  

## <a name="BE_GetLastError">BE_GetLastError</a>

Returns the last error generated by the plugin.  Each of the libraries we use have their own error codes. Not currently applicable in all situtations.

In the case of the http functions we're using the curl libraries. You can try looking here : http://curl.haxx.se/libcurl/c/libcurl-errors.html

Version : 1.2  

Version : 2.0 : changed the way this works so that successive calls to the BE_GetLastError function don't reset the value that is returned, it's only reset when performing any other function call.

Result : the code or text of the last error generated by a function call.  


## <a name="BE_GetPreference">BE_GetPreference</a> ( key {; domain} )

Gets the preference value stored by BE_SetPreference that has the matching key.

Version : 1.3  

Parameters :  
key : the key code for the value to return.  
domain ( optional ) : the domain value of where to locate the preference file.  If not included, it will be 

    Mac :  au.com.goya.baseelements.plugin-user
    Windows : Software\\Goya\\BaseElements\\PluginUser    ( stored inside HKEY_CURRENT_USER ).

You can override the domain to specify a different file name on the mac, or a different path on Windows.  To respect the various OS conventions you should use something similar to the above.

Result : the value found at the domain, stored against the key.  Returns blank if the key or the domain does not exist, or "?" if there are any other errors.

## <a name="BE_GetURL">BE_GetURL</a> ( url {; filename ; username ; password } )

Does a http GET function and returns the results.  This uses the curl library so output will be similar to that.  This is used in conjunction with the _BE_HTTP_Set_Custom_Header_ function to set custom headers in advance and the _BE_HTTP_Response_Code_ and _BE_HTTP_Response_Headers_ functions to get the result values after the GET is complete.

Version : 1.2  

Parameters :  
url : the url to retrieve.  
filename ( optional ) : Required if you're saving the contents of the url ( i.e. text or a file ) into a container field.  The container field uses the name supplied here for the name of the resulting file.  
username ( optional ) : The username if the url requires authentication.  
password ( optional ) : The password if the url requires authentication.  

Result : The result values from the url. 

## <a name="BE_HMAC">BE_HMAC</a> ( text ; key {; algorithm ; encoding } )

Does HMAC encoding on the _text_, using the _key_ with a specific _algorithm_ and _encoding_.

Version : 3.0

Parameters :  
text : the text to be encoded.  
key : the key to encode with.  
algorithm ( optional ) : Possible values are any of the _BE_MessageDigestAlgorithm_ options, with a default of _BE_MessageDigestAlgorithm_SHA1_.  
encoding ( optional ) : Possible values are _BE_Encoding_Hex_ or _BE_Encoding_Base64_ with hex being the default.  

Result : The encoded text. 

## <a name="BE_HTTP_DELETE">BE_HTTP_DELETE</a> ( url {; username ; password } )

Does a http DELETE function and returns the results.  This uses the curl library so output will be similar to that.  This is used in conjunction with the _BE_HTTP_Set_Custom_Header_ function to set custom headers in advance and the _BE_HTTP_Response_Code_ and _BE_HTTP_Response_Headers_ functions to get the result values after the DELETE is complete.

Version : 2.0  

Parameters :  
url : the url to retrieve.  
username ( optional ) : username for basic HTTP authentication.  
password ( optional ) : password for basic HTTP authentication.  

Result : Returns the value that the url returns.  Other returned values are in the _BE_HTTP_Response_Code_ and _BE_HTTP_Response_Headers_ functions and error codes are in the _BE_GetLastError_ function.

## <a name="BE_HTTP_POST">BE_HTTP_POST</a> ( url; parameters {; username ; password } )

Does a http POST function and returns the results.  This uses the curl library so output will be similar to that.  This is used in conjunction with the _BE_HTTP_Set_Custom_Header_ function to set custom headers in advance and the _BE_HTTP_Response_Code_ and _BE_HTTP_Response_Headers_ functions to get the result values after the POST is complete.

Version : 1.3  

Version : 2.0 : Added option username and password parameters. 

Parameters :  
url : the url to retrieve.  
parameters : The values to send to the url.  This is a text string, which is a list of all of the parameters to send in name value pair format.  Put an "=" between the name and value, and an ampersand "&" between each pair.  
username ( optional ) : username for basic HTTP authentication.  
password ( optional ) : password for basic HTTP authentication.  

Result : Returns the value that the url returns.  Other returned values are in the _BE_HTTP_Response_Code_ and _BE_HTTP_Response_Headers_ functions and error codes are in the _BE_GetLastError_ function.

Examples :

    BE_HTTP_POST (
    "http://Fictional.Server.com/PubServer/AREA260/~ws/~js/service.js/json/_call" ; 
    "{\"method\" : \"Workgroup.projects.listActive\", \"args\" : []}" ;
    "Administrator" ;
    "password123"
    )



## <a name="BE_HTTP_PUT_DATA">BE_HTTP_PUT_DATA</a> ( url ; data {; username ; password } )

Does a http PUT function with data and returns the results.  This uses the curl library so output will be similar to that.  This is used in conjunction with the _BE_HTTP_Set_Custom_Header_ function to set custom headers in advance and the _BE_HTTP_Response_Code_ and _BE_HTTP_Response_Headers_ functions to get the result values after the PUT is complete.

Version : 2.1

Parameters :  
url : the url to retrieve.  
data : The data to send to the url.
username ( optional ) : username for basic HTTP authentication.  
password ( optional ) : password for basic HTTP authentication.  

Result : Returns the value that the url returns.  Other returned values are in the _BE_HTTP_Response_Code_ and _BE_HTTP_Response_Headers_ functions and error codes are in the _BE_GetLastError_ function.

## <a name="BE_HTTP_PUT_FILE">BE_HTTP_PUT_FILE</a> ( url ; path {; username ; password } )

Does a http PUT function with a referenced file and returns the results.  This uses the curl library so output will be similar to that.  This is used in conjunction with the _BE_HTTP_Set_Custom_Header_ function to set custom headers in advance and the _BE_HTTP_Response_Code_ and _BE_HTTP_Response_Headers_ functions to get the result values after the PUT is complete.

Version : 2.0

Version : 2.1 : Changed the name to BE_HTTP_PUT_DATA to reflect the actual use of the function parameters.

Parameters :  
url : the url to retrieve.  
path : The path to the file to upload.
username ( optional ) : username for basic HTTP authentication.  
password ( optional ) : password for basic HTTP authentication.  

Result : Returns the value that the url returns.  Other returned values are in the _BE_HTTP_Response_Code_ and _BE_HTTP_Response_Headers_ functions and error codes are in the _BE_GetLastError_ function.


## <a name="BE_HTTP_Response_Code">BE_HTTP_Response_Code</a>

Returns the value of the Response code from HTTP POST.  Eg 403 for not found.

Version : 1.3  

Result : The response of the server.

## <a name="BE_HTTP_Response_Headers">BE_HTTP_Response_Headers</a>

Returns the headers set by the server as part of a response to a HTTP POST.

Version : 1.3  

Result : The complete list of response headers.

## <a name="BE_HTTP_Set_Custom_Header">BE_HTTP_Set_Custom_Header</a> ( header ; value )

Used for setting header values before a HTTP POST.  You can call this function multiple times before the POST to set more than one header, and call it with empty parameters to clear them out.

Version : 1.3  

Parameters :  
header : the name of the header to set.  
value : the value to set it to.  

Result : Returns an error code if possible, and 0 ( for no error ) on success.  Other errors are logged and can be retrieved with BE_GetLastError.

Example :

`BE_HTTP_Set_Custom_Header ( "Content-Type" ; "text/xml;charset=utf-8" ) //sets the text and charset values`

## <a name="BE_HTTP_Set_Proxy">BE_HTTP_Set_Proxy</a> ( proxy {; port ; username ; password } )

Used for setting the proxy values values before other HTTP operations.

Version : 2.0  

Parameters :  
proxy : the proxy url details.  
port ( optional ) : port number to use ( defaults to port 80 ).  
username ( optional ) : username for basic HTTP authentication.  
password ( optional ) : password for basic HTTP authentication.  

Result : Returns an error code if possible, and 0 ( for no error ) on success.  Other errors are logged and can be retrieved with BE_GetLastError.

## <a name="BE_JSON_ArraySize">BE_JSON_ArraySize</a> ( json )

Will return the number of values in a JSON array.

Version : 2.1

Parameters :  
json : the array to count.  

Result : Returns the number of values in the array, or ? for an error.  Other errors are logged and can be retrieved with BE_GetLastError.

Examples :

    BE_JSON_ArraySize ( " [ { " & 
    BE_JSON_Encode ( "firstName" ; "John" ) & ", " & BE_JSON_Encode ( "lastName" ; "Doe" ) & " }, { " & 
    BE_JSON_Encode ( "firstName" ; "Anna" ) & ", " & BE_JSON_Encode ( "lastName" ; "Smith" ) & " }, { " & 
    BE_JSON_Encode ( "firstName" ; "Peter" ) & ", " & BE_JSON_Encode ( "lastName" ; "Jones" ) & " } ]" )


## <a name="BE_JSON_Encode">BE_JSON_Encode</a> ( key {; value ; type } )

Encodes a single value as JSON encoded text.  Doesn't do binary data or arrays.

Version : 2.1

Parameters :  
key : the name of the key value to encode.  
value ( optional ) : The value of the key to encode.  
type ( optional ) : The type is determined automatically from fields, but for text that you want to force to be a different type, use this parameter.  Possible values are Boolean ( JSON True or False ), Text or Number ( JSON integer or real, but also includes FileMaker date, time or timestamp ).  Any other values will error.  

Result : Returns the encoded property as a string.

Examples : 

`BE_JSON_Encode ( "employees" ) // to just encode the name, so you can use that as an object name.

    "{ " & BE_JSON_Encode ( "employees" ) & " [ { " & 
    BE_JSON_Encode ( "firstName" ; "John" ) & ", " & BE_JSON_Encode ( "lastName" ; "Doe" ) & " }, { " & 
    BE_JSON_Encode ( "firstName" ; "Anna" ) & ", " & BE_JSON_Encode ( "lastName" ; "Smith" ) & " }, { " & 
    BE_JSON_Encode ( "firstName" ; "Peter" ) & ", " & BE_JSON_Encode ( "lastName" ; "Jones" ) & " } ] }"


## <a name="BE_JSON_Error_Description">BE_JSON_Error_Description</a>

A text description of the last JSON error.

Version : 2.1

## <a name="BE_JSONPath">BE_JSONPath</a> ( json ; path )

Query json structure using an XPath like syntax.

Version : 2.1

Parameters :  
json : the json to parse.  
path : the path to the data you want.  

Result : Returns the value at path.

Examples :

`BE_JSONPath ( $json ; "$.key" )`

`BE_JSONPath ( $json ; "$.obj.key" )`

`BE_JSONPath ( $json ; "$.arr[0]" )`

`BE_JSONPath ( $json ; "$.obj.arr[0]" )`

`BE_JSONPath ( $json ; "$.obj.arr[0].key" )`


## <a name="BE_ListFilesInFolder">BE_ListFilesInFolder</a> ( path {; type ; includeSubdirectories ; useFullPath } )

Lists the contents of a folder at the _path_, both files and folders by default or use a _type_ from BE_FileType_All, BE_FileType_File, BE_FileType_Folder.  With the _includeSubdirectories_ parameter set to true, it will recursively go into every sub folder and return all the results it finds.  _useFullPath_ will change the output to include full paths instead of just filenames.

Version : 1.1  

Version : 1.2 : Added the optional type parameter.  

Version : 2.3 : Added the optional includeSubdirectories and useFullPath parameters.  

Parameters :  
path : a system file path.  
type ( optional ) : The type of files required, either Files, Folders or both.  Default is to files only.  Use the functions BE_FileType_All, BE_FileType_File and BE_FileType_Folder to request specific types.  
includeSubdirectories ( optional ) : A True or False value, defaults to False.  When True will scan sub directories as well.  
useFullPath ( optional ) : A True or False value, defaults to False.  When True will include the full path to the file, or False will just be filenames.

Result : a return separated list of file names.  Returns a ? if the path is invalid.  

## <a name="BE_MessageDigest">BE_MessageDigest</a> ( text {; algorithm ; encoding } )

Returns a hash value generated by the MD5 or SHA functions from the text given, and optional encoding.

Version : 1.2  
Version : 3.0 : added the optional _encoding_ parameter.

Parameters :  
text : the text to process.  
algorithm ( optional ) : The type of hashing function to use.  Default is to use SHA256.  
encoding ( optional ) : Possible values are _BE_Encoding_Hex_ or _BE_Encoding_Base64_ with no encoding being the default.  

Result : the output of the hash function specified.

## <a name="BE_MessageDigestType_MD5">BE_MessageDigestType_MD5</a>
## <a name="BE_MessageDigestType_SHA256">BE_MessageDigestType_SHA256</a>

Version : 1.2  
Version : 3.0 : renamed these to be BE_MessageDigestAlgorithm functions instead.

The functions are type constants for use with the _BE_MessageDigest_ function.  This allows you to specify types by name instead of number.

## <a name="BE_MessageDigestAlgorithm_MD5">BE_MessageDigestAlgorithm_MD5</a>
## <a name="BE_MessageDigestAlgorithm_MDC2">BE_MessageDigestAlgorithm_MDC2</a>
## <a name="BE_MessageDigestAlgorithm_SHA">BE_MessageDigestAlgorithm_SHA</a>
## <a name="BE_MessageDigestAlgorithm_SHA1">BE_MessageDigestAlgorithm_SHA1</a>
## <a name="BE_MessageDigestAlgorithm_SHA224">BE_MessageDigestAlgorithm_SHA224</a>
## <a name="BE_MessageDigestAlgorithm_SHA256">BE_MessageDigestAlgorithm_SHA256</a>
## <a name="BE_MessageDigestAlgorithm_SHA384">BE_MessageDigestAlgorithm_SHA384</a>
## <a name="BE_MessageDigestAlgorithm_SHA512">BE_MessageDigestAlgorithm_SHA512</a>

Version : 3.0  

The functions are type constants for use with the _BE_HMAC_ function.

## <a name="BE_MoveFile">BE_MoveFile</a> ( from; to )

Moves the file specified in the _from_ parameter, to the location in the _to_ parameter.  Note : on Mac OS X, the Move operation only works if the source and Destination are on the same volume.  To move files across volumes, use a Copy and then Delete the original. 

Version : 1.1   

Parameters :  
from : a system file path.  
to : a system file path.  

Result : 0 for a successful move, or an OS error number for failure.  

## <a name="BE_OKButton">BE_OKButton</a>

Returns true when the user clicks the defaultButton option of the BE_DisplayDialog function.

Version : 1.0  

Result : True or False  

## <a name="BE_OpenFile">BE_OpenFile</a> ( path )

Opens the file [or folder (tested on OS X)] at _path_ using the default application.

Version : 1.3  

Parameters :  
path : the OS level path to locate the file at.  Paths are not internal FileMaker paths.  You can get a sample of an OS path by using the SelectFile function.  

Result : True ( 1 ) for success False ( 0 ) for failure.

## <a name="BE_OpenURL">BE_OpenURL</a> ( url )

Sends the _url_ to the users default web browser.

Version : 1.1  

Parameters :  
url : a url.  

Result : no result.  

## <a name="BE_ProgressDialog">BE_ProgressDialog</a> ( title ; description {; maximum } )

Shows either a barber pole progress dialog, or a regular start to finish progress dialog.

Version : 2.1

Parameters :  
title : the text to appear in the dialog title.  
description : the text to appear in the body of the dialog.  
maximum  ( optional ) : a positive value for a regular dialog, or left out for a barber pole dialog.

Barber pole dialogs are closed by calling BE_ProgressDialog_Update with a positive interger "number" parameter.  Regular dialogs are closed with any value greater than maxiumum.

Result : no result.  

Examples :

`BE_ProgressDialog ( "title" ; "description" ) //Show a barber pole dialog`

`BE_ProgressDialog ( "title" ; "description" ; 9 ) //Show a progress dialog with 10 steps ( 0 through 9 )`

## <a name="BE_ProgressDialog_Update">BE_ProgressDialog_Update</a> ( number {; description } )

Shows either a barber pole progress dialog, or a regular start to finish progress dialog.

Version : 2.1

Parameters :  
number : the progress number.  
description : any updates to the text that is to appear in the dialog.  

Result : no result.  However, the BE_GetLastError will return 0 for a successful update and 1 when the user has clicked the Cancel button in a progress dialog.

Examples :

`BE_ProgressDialog_Update ( 1 ; "description" ) //Closes a barber pole dialog`

`BE_ProgressDialog_Update ( $loopCount ; "and an optional description update" ) //Move the progress along to the next value`

`BE_ProgressDialog_Update ( 10 ) //Close a progress dialog that started with maxiumum 9, and had 10 steps ( 0 through 9 )`

## <a name="BE_ReadTextFromFile">BE_ReadTextFromFile</a> ( path )

Reads the contents of the file at _path_ as text and returns the content.

Version : 1.0  

Parameters :  
path : a system file path.  

Result : content of the file if it exists, ? for an invalid path or a system level error code for a failure to read the file.  

## <a name="BE_SaveURLToFile">BE_SaveURLToFile</a> ( url; path {; username ; password } )

Does a http GET function and writes the result to disk.  This uses the curl library so output will be similar to that.

Version : 1.2  
Version : 2.3 - added functionality to optionally show a dialog during the download.  To show the dialog, call BE_Curl_Set_Option ( "CURLOPT_NOPROGRESS" ; 0 ) before calling this function.

Parameters :  
url : the url to retrieve.  
path : the path to write the file to.  
username ( optional ) : The username if the url requires authentication.  
password ( optional ) : The password if the url requires authentication.  

Result : the code or text or the last error generated by the function call.  


## <a name="BE_SaveFileDialog">BE_SaveFileDialog</a> ( prompt {; fileName ; inFolder } )

Displays the standard OS save file dialog.  Changes the title of the dialog to the _prompt_ specified.

Version : 2.3

Parameters :  
prompt : the text to display in the dialog.  
fileName ( optional ) : The filename to start with.  Leave empty to get the user to name the file.  
inFolder ( optional ) : The folder to start in when opening the dialog.  Defaults to the last used folder.  

Result : the path to the file selected, or an empty string if the user cancels.  


## <a name="BE_SelectFile">BE_SelectFile</a> ( prompt {; inFolder } )

Displays the standard OS select file dialog.  Changes the title of the dialog to the _prompt_ specified.

Version : 1.0  

Version : 2.0 : Added the optional inFolder parameter.

Version : 2.2 : Added the ability to select multiple files.

Parameters :  
prompt : the text to display in the dialog.  
inFolder ( optional ) : The folder to start in when opening the dialog.  Defaults to the last used folder.  

Result : the path to the file selected, or an empty string if the user cancels.  


## <a name="BE_SelectFolder">BE_SelectFolder</a> ( prompt {; inFolder } )

Displays the standard OS select folder dialog which doesn't allow you to choose a file, only a folder.  Changes the title of the dialog to the _prompt_ specified.

Version : 1.0  

Version : 2.0 : Added the optional inFolder parameter.

Parameters :  
prompt : the text to display in the dialog.  
inFolder ( optional ) : The folder to start in when opening the dialog.  Defaults to the last used folder.  

Result : the path to the folder selected, or an empty string if the user cancels.  

## <a name="BE_SetClipboardText">BE_SetClipboardText</a> ( text; format )

Sets the clipboard to the _text_ and applies a clipboard _format_.  Clipboard formats are usually set by the application and depend on the content types.  When setting a type it's best to copy a sample and then use BE_ClipboardFormats to see what types are used.  You only need to apply a single _format_ when setting the clipboard.

Version : 1.0  

Parameters :  
text : the text to set the clipboard to.  
format : the format code for the content.  

Result : the path to the file selected, or an empty string if the user cancels.  

BE_SetClipboardText ( $ScriptStepXML ; "dyn.ah62d4rv4gk8zuxnxnq" ) // turns XML text into a FileMaker Script Step ready to be pasted back into FileMaker.


## <a name="BE_SetPreference">BE_SetPreference</a> ( key; value {; domain} )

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

## <a name="BE_SetTextEncoding">BE_SetTextEncoding</a> ( { encoding } )

Sets the text encoding format for any function that writes or reads text on disk, for example the [BE_WriteTextToFile](#BE_WriteTextToFile) function.  This is using the iconv library so the full list of encoding options can be found at http://www.gnu.org/software/libiconv/ or by typing "iconv -l" on the command line.

Version : 1.3  

Parameters :  
text ( optional ) : the encoding format to use.  By leaving this parameter off, or setting it to "" you reset the encoding to its default ( UTF-8 ).  

Result : 0 for success.  

## <a name="BE_StripInvalidUTF16CharactersFromXMLFile">BE_StripInvalidUTF16CharactersFromXMLFile</a> ( path )

Modifies the content of the text file at _path_ and removes any Invalid UTF16 characters from the file.

Version : 1.0  

Parameters :  
path : a system file path.  

Result : an empty string on success or an OS level error code on failure.  

## <a name="BE_StripXMLNodes">BE_StripXMLNodes</a> ( inputPath ; outputPath ; nodeNames ) 

Removes XML nodes from the file.  This can be used to reduce the size of XML files by quickly removing unwanted tags before processing.  You can choose which nodes to remove and it locates and removes them anywhere within the document structure.

Version : 2.0

Parameters :  
inputPath : a system file path of the file to begin with.  
outputPath : where the output data will be written to.  
nodeNames : a space separated list of node names to remove from the input file.  

Result : 0 on success.  Error values can be retrieved with BE_GetLastError.

## <a name="BE_TimeZoneOffset">BE_TimeZoneOffset</a>

Returns the difference ( in minutes ) between UTC and local time.

Version : 2.0  

Result : a number, correspoding to the difference between UTC and local time.  

## <a name="BE_Unzip">BE_Unzip</a> ( archive {; output_directory} )

Unzips the archive file found at the path _archive_.  The unzipped file(s) are put into the same location as the zip file itself by default, or into the _output_directory_ folder if specified.  Any existing file(s) will be overwritten.

Version : 1.3  
Version : 2.2 added the output_directory parameter.

Parameters :  
archive : a system file path.  
output_directory ( optional ) : a system folder path to put the result.

Result : 0 on success.  Error values can be retrieved with BE_GetLastError.

## <a name="BE_UTCMilliseconds">BE_UTCMilliseconds</a>

Returns UTC time as number of milliseconds.

Version : 2.0  

Result : The current UTC time as number of milliseconds.  

## <a name="BE_Values_FilterOut">BE_Values_FilterOut</a> ( textToFilter ; filterValues )

Does the opposite of the FilterValues function : it takes the textToFilter parameter, and removes anything in the filterValues list and returns the remaining values.

Version : 2.1

Parameters :  
textToFilter : The list of values to start with. 
filterValues : The values to remove from textToFilter.  

Result : Only the values in textToFilter that are not in filterValues. 

Examples :

`BE_Values_FilterOut ( "a¶b¶c¶d" ; "b¶d" ) // Would return "a¶c"`

## <a name="BE_Values_Sort">BE_Values_Sort</a> ( listOfValues )

Sorts a value list in alphanumeric order.

Version : 2.1

Parameters :  
listOfValues : The list of values to sort. 

Result : The sorted list. 

In some situations this sort order won't be the same as the order that FileMaker would apply in a sorted field.

## <a name="BE_Values_Unique">BE_Values_Unique</a> ( listOfValues )

Removes duplicate values from a list.

Version : 2.1

Parameters :  
listOfValues : The list of values to start with. 

Result : The same list, but with any duplicates removed. 

Examples :

`BE_Values_Unique ( "a¶a¶b¶b" ) // Would return "a¶b"`

## <a name="BE_Version">BE_Version</a>

The plugin version number as text. For example: "1.1.3".

Version : 1.0  

Result : The version text.  

## <a name="BE_VersionAutoUpdate">BE_VersionAutoUpdate</a>

The text of the plugin number, formatted as an 8 digit number.

Version : 1.0  

Result : The version number, like 00010712

## <a name="BE_WriteTextToFile">BE_WriteTextToFile</a> ( path; text {; append} )

Writes the contents specified in _text_ to the file at the _path_.  Using the optional _append_ parameter you can choose to either write a new file ( or overwrite an existing one ), or to append the text to the end of the file. Defaults to UTF-8 ( no BOM ) which can be changed using the [BE_SetTextEncoding](#BE_SetTextEncoding) function.

Version : 1.0  

Parameters :  
path : a system file path. (for example, "/Users/johndoe/Documents/helloworld.txt" on OS X or "C:\Users\johndoe\Desktop\helloworld.txt" on Win7)  
text : the contents to write to the file.  
append ( optional ) : True or False - True will append to the file, False or no parameter will either write over an existing file or set the contents of a new file.  

Result : 0 on success, ? for an invalid path and a OS error code on failures.  

## <a name="BE_Xero_SetTokens">BE_Xero_SetTokens</a> ( consumer_key ; private_key )

Allows authentication to the Xero API using private keys, for use in any subsequent HTTP calls.

Version : 3.0  

Parameters :  
consumer_key : The consumer key set in the Xero Developer API.
private_key : The private key file used in the Xero Developer API.

Result :  ? for Errors.  Any authentication errors are available on the subsequent HTTP url calls.

Subscription Function : There is a complete syncing framework, sample code and documentation available to BaseElements plugin subscribers.

## <a name="BE_XML_Parse">BE_XML_Parse</a> ( path )

Parses an XML file to determine if it's properly formed.  Does not check XSD details, just whether every tag is properly opened and closed. 

Version : 2.2 

Parameters :  
path : a system file path to the xml file to check. (for example, "/Users/johndoe/Documents/helloworld.xml" on OS X or "C:\Users\johndoe\Desktop\helloworld.xml" on Win7) 

Result : the error result, if any.  A properly formed result will return no value at all, and so can be checked with IsEmpty.  Any error will include the text result of the error.  

Examples :

BE_XML_Parse ( BE_SelectFile ( "" ) )

## <a name="BE_XPath">BE_XPath</a> ( xml; xpath {; namespaceList ; asText } )

This finds the first instance of a node at the path _xpath_ within the text _xml_.  This function is based on the libxml library which only supports XPath 1.0 http://xmlsoft.org

Version : 1.2 
Version : 2.2 : Added the optional asText parameter.

Parameters :  
xml : the XML text to use.  
xpath : the path to the node you require.  
namespaceList ( optional ) : Namespace list. Format "prefix1=href1 prefix2=href2..." 
asText ( optional ) : Whether to return the XML nodeset as text instead of the standard XPath result.  Allows you to get raw XML from the source.

Result : the text content of the nodes at the xpath location.  

Examples :

`BE_XPath ( $$XML ; "/abc:checkUserResponse/abc:result/abc:accountDetails/@type" ; "abc=http://xml.m4u.com.au/2009" )`

## <a name="BE_XPathAll">BE_XPathAll</a> ( xml; xpath {; namespaceList } )

This finds all instances of a node at the path _xpath_ within the text _xml_.    This function is based on the libxml library which only supports XPath 1.0 http://xmlsoft.org

Version : 1.2  

Parameters :  
xml : the XML text to use.  
xpath : the path to the node you require.  
namespaceList ( optional ) : Namespace list. Format "prefix1=href1 prefix2=href2..." 

Result : the text content of the nodes at the xpath location.  

## <a name="BE_Zip">BE_Zip</a> ( file {; archive} )

Compresses the file(s) found at the path _file_.  If the _archive_ parameter is not specified, then the zip file is put into the same folder as _file_ and has the .zip extension appended to the filename.  This will overwrite an existing file if it exists with that name already.

Version : 1.3  
Version : 2.2 added the archive parameter
Version : 2.3 modified the file parameter to allow a list of file paths, instead of a single file/folder.

Parameters :  
file : a system file path, or a return separated list of paths.  
archive ( optional ) : the full path to the archive output file.  Will overwrite any existing file.

Result : 0 on success or an OS level error code on failure.  
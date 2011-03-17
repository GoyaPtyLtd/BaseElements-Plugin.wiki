First, you're going to need apple's developer tools installed.  So this means XCode and all of the command line tools as well.  You can get these from apple's developer site.

**About XCode 4**

Be aware the XCode 4 won't build the PPC version of the plugin, so if you need this functionality you need to stay with XCode 3.x for now.  Which also means it's likely in the future that FileMaker will be a x86 only version too, and so the PPC support is probably on it's way out.  We have a PPC version of this plugin because it was requested by some users, so we will retain it at this point, but for how long, I'm not sure.

Second download the latest copy of the [[boost|http://www.boost.org]] library from this page : 

[[http://sourceforge.net/projects/boost/files/boost/]]

As of this writing, it was 1.44.0 so I clicked on that item and chose to download the smallest one, which was the tar.bz2 file, which uncompresses just fine on the mac.  When you uncompress this you end up with a folder named "boost_1_44_0".

Now open the Terminal app in the Utilities folder.  Type "cd " ( with the space ) and drag the "boost_1_44_0" folder onto the terminal window.  It will then put in the path to that folder.  Hit enter.  Then type the following commands :

```console
./bootstrap.sh
./bjam architecture=combined
```

The first command will be quite quick, but the second will take a while.  You will probably get a bunch of warnings, but if it's all succeeded you should have some lines at the end like :

```console
...failed updating 8 targets...
...skipped 282 targets...
...updated 522 targets...
```

When its all complete, open the following folder :

```console
boost_1_44_0/stage/lib/
```

The two files you need are called "libboost_system.a" and "libboost_filesystem.a".  Just put that folder aside for now.

Download the BE plugin code from here : [[http://github.com/nickorr/BaseElements-Plugin/]] and uncompress the download file.  Inside the main folder are three other folders called "Project", "Resources" and "Source".  You also need to create another folder there called "Libraries".  Copy the "libboost_system.a" and "libboost_filesystem.a" files from "boost_1_44_0/stage/lib" and paste them into the new Libraries folder.  Then copy the folder called "boost" from the "boost_1_44_0" folder into the "Source" directory.

Then download the FileMaker plugin wrappers from [[http://www.filemaker.com/support/technologies/]].  Unzip the download file.  Go to the Libraries folder of the files you get, and unzip the file called "FMWrapperMac.zip".  Copy the "FMWrapper.framework" folder that results to the Libraries folder you create above.

Now, inside the Project folder of the BE plugin download, open the file "BaseElements.xcodeproj" in XCode.  If all of the files are in the right place, then none of the file names will be in red.  Finally, click the Build option in the Build menu and wait.  If everything is ok, you'll get a bunch of warnings still, but no errors and you should get a finished plugin in the Build folder.
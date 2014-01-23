The plug-in was built using Visual Studio 2010 Professional on Windows 7.

Download the Windows version of the FileMaker External Plug-In API from
-----------------------------------------------------------------------

[http://www.filemaker.com/support/technologies/](http://www.filemaker.com/support/technologies/)

rename the Headers directory FMWrapper and place it in the Headers directory. FMWrapper.lib should be placed the Libraries directory.

The BaseElements plug-in is built as a static library and all third-party libraries must be built from source as static libraries (/MTd & /MT) using libcmt.lib and nafxcw.lib for release and libcrtd.lib and nafxcwd.lib for debug builds. 


Boost
-----

the Boost FileSystem and System libraries are required.

[http://www.boost.org/](http://www.boost.org/)

The boost headers must be placed in the Headers directory and the libboost_filesystem-vc100-mt-s-1_43.lib and libboost_system-vc100-mt-s-1_43.lib libraries placed in the Libraries directory (libboost_filesystem-vc100-mt-sgd-1_43.lib and libboost_system-vc100-mt-sgd-1_43.lib for debug builds).


libiconv & libcharset
---------------------

[http://www.gnu.org/software/libiconv/](http://www.gnu.org/software/libiconv/)

place libiconv.lib and libcharset.lib in the libraries directory and iconv.h in a directory iconv inside the Headers directory.


zlib
----

[http://www.zlib.net/](http://www.zlib.net/)

place zlib.h in the Headers directory and zlib.lib in the Libraries directory.


libxml2
-------

[http://xmlsoft.org/downloads.html](http://xmlsoft.org/downloads.html)

place the headers in a directory, libxml, in the Headers directory and libxml2_a.lib in the Libraries directory.


libxslt & libexslt
------------------

[http://xmlsoft.org/XSLT/downloads.html](http://xmlsoft.org/XSLT/downloads.html)

place the headers for each of libxsl and libexslt in directories named libxsl and libexslt inside the Headers directory and libxslt_a.lib and libexslt_a.lib in the Libraries directory.

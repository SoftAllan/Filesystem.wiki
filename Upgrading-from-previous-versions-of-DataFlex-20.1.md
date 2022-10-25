# Upgrading
Some small changes has been made that would require some small code changes. The main reason is to make it very clear that you are dealing with text vs data. This is really important as the old versions was able to handle binary data in strings. This is not a good idea as strings are treated as utf-8 formatted text by the runtime. Instead the UCHAR methods from the `cFileSystemUchar` class has been included in the new `cFileSystem`.

Note that every file and directory names are in Unicode. They are no longer OEM formattet.

`BinaryFileRead` has been changed to `BinaryFileReadText`. This method now returns all the text from the file instead of block sizes. The rename has been done to differentiate reading text from data as metioned above.

`BinaryFileReadUChar` is the new method to use for reading data. This is can read data in specified block sizes. Use FS_BUFFERSIZE for a standard block size.

`BinaryFileWrite` has been changed to `BinaryFileWriteText`. Again this to done to differentiate writing text vs data.

`BinaryFileWriteUChar` is the new method to use for writing data.

`IsDirectoryEmpty` has been renamed to `DirectoryIsEmpty` to follow the Directory... method prefix.

The undocumented CSV methods has been removed for now. They need some work to be able to work with data (uchar) instead of strings. The previous code are in the branch "csv".

New methods:
- FileReadOnly property
- FileHidden property
- FileAttributes property
- FileName
- FilePath
- FullPathName
- DirectoryIsEmpty
- ValidFileName
- DoDumpString
- CheckForFileInUse


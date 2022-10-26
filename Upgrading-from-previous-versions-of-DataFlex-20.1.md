# Upgrading
Some small changes has been made that would require some small code changes. The main reason is to make it very clear that you are dealing with text vs data. This is really important as the old versions was able to handle binary data in strings. This is not a good idea as strings are treated as utf-8 formatted text by the runtime. Instead the UCHAR methods from the `cFileSystemUchar` class has been included in the new `cFileSystem`.

Note that every file and directory names are in Unicode. They are no longer OEM formattet.

`BinaryFileRead` has been changed to `BinaryFileReadText`. This method now returns all the text from the file instead of block sizes. The rename has been done to differentiate reading text from data as metioned above.

`BinaryFileReadUChar` is the new method to use for reading data. This is can read data in specified block sizes. Use FS_BUFFERSIZE for a standard block size.

`BinaryFileWrite` has been changed to `BinaryFileWriteText`. Again this to done to differentiate writing text vs data.

`BinaryFileWriteUChar` is the new method to use for writing data.

`IsDirectoryEmpty` has been renamed to `DirectoryIsEmpty` to follow the Directory... method prefix.

`BinaryFileReadCachedUntilMatch` has been changed to `BinaryFileReadUCharUntilMatch`. This indicates finding on data. A new text version has been added called `BinaryFileReadTextUntilMatch`. This is just a wrapper method for the `BinaryFileReadUCharUntilMatch` method but designed for text only reading and comparison.

`BinaryFileReadCachedLN` has been changed to `BinaryFileReadLN`. This uses CR_LF as the search value. It is just a wrapper method for `BinaryFileReadTextUntilMatch`. If you need to use other line termination string as search string value use the `BinaryFileReadTextUntilMatch` or `BinaryFileReadUCharUntilMatch`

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

Some undocumented CSV methods has been removed for now.
- BinaryFileReadCachedCSV
- Property BinaryFileCachedPosition


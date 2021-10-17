### Chapter Description
This Chapter covers the basic operation of opening, closing, creating, and deleting files. It also covers remaining and moving, seeing if files exist, modifying permissions, ownership, timestamps, and working with symbolic links. Most of the files used are hardcoded into the program and the file names can be changed.

Notes:
* Truncating files is when you trim down a file to the maximum length. Within the Go language os.Truncate() is used to truncate a file. For example `os.Truncate("test.txt", 100)`.
* To rename a file use `os.Rename()`. An example of this would be `os.Rename(originalPath, newPath)`. The originalPath variable would store the original text file name and the newPath variable would store the new file name.
* To delete a file use `os.Remove()`. An example of this is `os.Remove("test.txt")`.
* To open and close a file you can use `os.Open()` which requires a filename and provides a read-only file. The other option is `os.OpenFile()` which wants more detailed options. You can also decide whether to create a read and write, append, and create if does not exist or truncate upon opening. To close a file use `file.Close()`.


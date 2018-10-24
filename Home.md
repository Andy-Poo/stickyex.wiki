Welcome to the stickyex wiki!

UPDATED:
2018-10-24 19:30 EDT

To use stickyex:
1. Download the file, "stickex.zip" to a location of your computer.
2. Unzip the file.
3. To run the app, open the Terminal app; you can find it in Finder in Applications/Utilities.
3. From terminal, go to the folder where you downloaded the file. If it was Downloads, you would type:
4. **cd Downloads/stickyex**
5. Then you need to type the command:
6. **./stickyex.py** (you need the initial dot and slash)

This will run the program. It will take a second to return and you will be back to the Terminal prompt.
Your files will have been exported to Documents/stickyex

You can run stickyex as many times as you like and new files will be created for new notes. It will overwrite the files it previously exported.

Stickyex uses a file name that begins with the string, "STICKY-", then is followed by a file name and a number. The number increments for each note. The file name is obtained by the first 40 alphanumeric characters from the start of the note.

BUGS:
Not all formatting codes are stripped from the notes. Sometimes garbage appears in some of the exported files which can create illegible file names when these codes appear at the top of a note. Notes that contain pure text are handled correctly.


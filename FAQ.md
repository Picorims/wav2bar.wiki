Before asking for help or reaching support, please take a look at this FAQ to see if your question doesn't already have an answer here. You may also suggest to add new questions to this list.

# Installation

## I am having issues with Wav2Bar after install, with errors in the logs about directories...

Wav2Bar is trying to access directories that are protected by your system administrator, or cannot find a directory in which it has the rights to write. If you used the installer, use the portable zip instead, and place it in the directory where the app is allowed to write.

# Projects

## My save won't open up!

Your save file may be corrupted. To check out, change the extension of the save file to ".zip" and unzip it. It should contain a data.json file. If it doesn't, then the file didn't save correctly. For more information, see the installation section.

# Objects

# Export

## My disk usage increases quickly after running Wav2Bar, what can I do?

The export process uses a lot of disk storage space to store frames. If they are not deleted automatically, go to settings, open the logs folder, go up one directory and open the `temp` folder. You may delete everything, or the render directory which contains cached frames. You may also delete old log files (go back to `logs` folder) to save up space.
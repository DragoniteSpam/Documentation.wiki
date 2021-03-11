Once in a while, you might find yourself wanting to allow the user to drag and drop files from Windows Explorer (or the desktop, or elsewhere) onto the program window. GameMaker doesn't have a built-in way to let us do that. Fortunately, we're allowed to link DLLs, meaning on Windows we can go around GameMaker to do (almost) anything we want.

This is a Windows-only extension. If there's a need, I'll see about writing a Linux version. (I probably won't do it for free.) I have zero interest in Apple computers.

Starting in GameMaker Studio 2.3, the system can be initialized automatically and you don't have to call an `init` function from anywhere. Rejoice. You do, however, need to disable the filesystem sandbox (found in Game Options > Windows) if you want to actually be able to use the dropped files, however.

## Relevant Links

It's on Itch:

 - [itch.io](https://dragonite.itch.io/drag-and-drop-files-into-gamemaker-games)

There's a Marketplace version but it's pretty out-of-date and, honestly, the Marketplace is a complete mess that I don't have time to deal with.

## API

It's pretty simple.

### file_dropper_get_files()

*Returns: array of strings*

Returns an array of filenames that have been dropped onto the program window. If no files have been dropped onto the window, the array will have zero elements. The filenames are sorted alphabetically. Generally, you would call this in one of the Step events. The file dropper is flushed automatically every update, and the array will only be returned once. See the demo for an example.

### file_dropper_version()

*Returns: n/a*

Prints out a string showing the version number of the extension (both the DLL and the GML). (It's probably not going to get any higher than whatever it is now.)
# Something isn't working and I don't know what! #
Check your `rigdio.log` or `rigdj.log` file, created automatically as you run the program. This contains debug information which will help us figure out if you've got a bug, or there's been a mistake. Contact Archie through whatever means and send him the bits of your log at the end, which probably use the word "exception" and have a bunch of lines of code referenced.

# I can't open anything! #
Check your log. Do you see the line `AttributeError: 'NoneType' object has no attribute 'media_player_new'`?

You don't have libVLC, which means you probably downloaded rigdio.exe instead of rigdio.7z (Windows), or are running the source files without VLC installed (anything else).

# 32-bit version? #
Get a better computer.

Seriously though, 32-bit will come when I feel assed to set up a whole different version of Python and things. Probably v2.0 or something. For now, you should be fine running it from source (rigdio.py and rigdj.py).
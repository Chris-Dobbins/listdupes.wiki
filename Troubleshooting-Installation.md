A lot of problems in Unix-like environments aren't total failures but rather failures of convenience. If the program won't run here are a few steps you can take that might let you get it running in a less convenient fashion.

1. Run the `which python3` command.
2. If the command shows you nothing then [install Python.][1]
3. Make a note of what paths the `which` command shows you.
4. Run each of these paths in the terminal with the --version flag. For example,
if the first path is `/usr/local/bin/python3` then run `/usr/local/bin/python3 --version`.
5. Make a note of which versions you have.

Now you're done following steps and it's time to do a bit of reasoning.

listdupes was developed with Python 3.9. If you only have one version of Python installed, and it's version 3.9 or higher, and running a lengthy inconvenient command like `/path/to/python path/to/listdupes.py path/to/folder/you/want/to/search` doesn't work, then the problem is likely not your copy of Python.

If you have a version of Python that's new enough, but it's not at the top of the list you receive from `which`, that's a problem with your $PATH environmental variable. That's fixable, but it can take a minute if you're not too familiar with that concept. Until you're ready to tackle the reading for that feel fee to do things the inconvenient way demonstrated above. The important thing is to get the program working. Everything else is just chrome and lacquer.

If all you've got is versions of Python that are older than 3.9, you can try it with the most recent one you have. As of right now I can't guarantee it'll work with older versions, but I expect it should work just fine on version 3.6. Ultimately the thing to do will be to [install a newer version][1], but until you're ready to do that feel free to try it with 3.6, 3.7 or 3.8.

[1]: https://www.python.org/downloads/  "Download Python"
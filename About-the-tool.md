# Background
A couple weeks ago, my grandfather emailed me saying that many of his personal files had been corrupted and he could no longer open them. He happens to live on the other side of the country, but he sent along a few files as a sample and asked if there was anything I could do to fix them.
# Investigation
The files all had the form [OriginalFileName].[OriginalExtension].crypted. My first (overly hopeful) thought was that something had simply changed the extension so that Windows would not know how to open the file. It turned out that this was not the case and something had definitely scrambled the internals of the files.

I opened a couple of the files in a hex editor and was surprised to notice some plaintext floating around. The files were not totally corrupted after all. 

After fruitlessly trying to compare the sample encrypted files to valid .xlsx and .pdf documents I created, I decided to work with my grandfather to locate backup files of some of the encrypted ones. He succeeded in tracking down two backups and sent them to me along with their encrypted counterparts. Comparing the valid and encrypted files in the hex editor, I figured out that the virus had only corrupted the first 2048 bytes of each file.


# Solution
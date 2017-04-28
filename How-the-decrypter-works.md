# What the Nemucod virus does
The virus, dubbed Nemucod according to an internet search, will search through a victim's computer to find and encrypt the user's personal files with certain extensions. The virus will encrypt either the first one or two kilobytes of each file using XOR encryption.

More information can be found [here](https://www.webroot.com/blog/2016/08/16/nemucod-ransomware-analysis/).
# Calculating the decryption key
This decryption program needs an encrypted file along with an exact unencrypted backup version of that file. By comparing those two versions, it can calculate the decryption key using the formula:  
  
Key = OriginalFile XOR EncryptedFile

To find the length of the encrypted portion, the program does a diff of the two files and finds the first place with five matching bytes in a row. The five byte match is an arbitrary length and is to try and avoid false positives where the same byte in the encrypted and unencrypted files happens to match.

The program does as much error checking as possible to make sure that the two files are compatible and that the key is valid. It will check that the unencrypted file does not end in .crypted, that the encrypted file does end in .crypted, and that the lengths of the files are within one byte of each other. It will also ensure that the key length is greater than zero. 

If all of those checks pass, then the user is allowed to continue on to the decryption phase and the 

Additionally, if the checks pass then the key will be saved to disk. This allows the user to skip the key calculation step if they close and reopen the program. If a saved key is loaded, users can still recalculate the key using new sample files.

# Decrypting files
The program allows users to decrypt files by dragging and dropping encrypted files, selecting files through a file picker, or feeding the program entire directories. The decryption function will only attempt to decrypt files that end in .crypted.

For each file, the decryption algorithm just reverses the XOR encryption in the encrypted part of the file (the length of which we found in the key calculation phase).
  
OriginalFile = EncryptedFile XOR Key

To be very sure that no user data is overwritten, the decryption will always save the decrypted data in a new file and has a name conflict resolution phase to ensure that the file is indeed new. This may be annoying for users who decrypt the same file multiple times for some reason and are left with multiple decrypted copies, but it's better to be safe than sorry.
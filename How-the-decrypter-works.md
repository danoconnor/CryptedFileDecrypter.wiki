# What the Nemucod virus does
The virus, dubbed Nemucod according to an internet search, will search through a victim's computer to find and encrypt the user's personal files with certain extensions. The virus will encrypt either the first one or two kilobytes of each file using XOR encryption.

More information can be found [here](https://www.webroot.com/blog/2016/08/16/nemucod-ransomware-analysis/).
# Calculating the decryption key
This decryption program needs an encrypted file along with an exact unencrypted backup version of that file. By comparing those two versions, it can calculate the decryption key using the formula:  
Key = OriginalFile XOR EncryptedFile


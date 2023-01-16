## 👋 Common Linux Commands! Google for usage examples
 * **sudo**: take temporary sudo/root privileges
 * **pwd**: where am I?
 * **ls**:  list directory contents
 * * to find more info, add switch, eg ls -lart
 * **cd**: change to the directory
 * * cd by itself will take you to home directory
 * * cd .. will take you back one level 
 * **mkdir** Create directory
 * * use -p to only create directory if it does not already exist
 * **rmdir**: remove directory
 * **rm** : remove file or directory
 * * for directory, add -r switch to make it recursive
 * * to force removed add -f switch
 * **touch**: create a file.
 * * touch will overwrite unless you specify not to
 * * `>` will also create a file if it does not exist, or truncate it
 * **vi**: open and edit a file in vi editor 
 * **mv**: move contents from one directory to another
 * **cp**: copy files/directory from source to destination
 * * scp: secure copy, especially if copying from one device to another
 * **cat**: show contents of a file
 * **more** : show paged contents
 * **tail**: show last part of the file
 * * usually used with number of lines, eg, tail -200 server.log
 #### Tips
* You can append to a file by >>, so echo "hey there" `>>` blue.txt
* You can overwrite by `>`, eg, echo "hey there amigo" `>` blue.txt

So you can empty a file by overwriting as:
* `>` blue.txt it
* echo /dev/null `>` blue.txt

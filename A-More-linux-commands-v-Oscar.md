## Oscar asked

What does the t stand for in the permissions listing?

The sticky bit can be very useful in shared environment because when it has been assigned to the permissions on a directory it sets it so **only file owner can rename or delete the said file**.

You can only assign the sticky bit by explicitly defining permissions. The character for the sticky bit is t.

To set the sticky bit on a directory named dir1 you would issue the command 

`chmod +t dir1`

## Quick way set perms for all

For example, give all read permission to file ascript.sh

`chmod a+x ascript.sh`
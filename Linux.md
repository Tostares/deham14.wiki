# Command Overview

Command-Structure:
command - option - argument

`pwd` prints working directory\
`cd` changes directory\
`whoami` shows own username\
`id` shows Ids
- user, group, …

`hostname` shows the machines name\
`uptime` shows how long the machine is running\
`date` today's date\
`cal` (on mac) shows calendar\
`clear` clears screen\
`echo` repeats the argument\
`touch` creates files\
`cat` shows content\
`vim` opens Vim texteditor
- mode-controlled texteditor
  - `-i` accesses insert mode
  - `esc` to exit current mode
  - `:wq` write & quit (to save and quit

`nano` opens nano texteditor\
`history` shows last used commands\
`rm` removes file permanently
- `rm -r` removes directory with all files in it

`mkdir` -> make directory
- creating multiple directories is possible with a space in between
- a space in the folders name only works within quotes
- best practice: new_folder - with an underscore

`rmdir` removes directory\
`ls` lists directory content\
`cd` changes directory
- without anything it changes to the home directory
- `cd ..` changes to parent directory
- `cd /"Directory"` changes to specific directory

`man` shows manual page\
`>` redirects
- e.g. `echo "hi" > output.txt`
  - redirects the first command to the textfile
- overwrite existing file content

`>>` redirects and adds to existing file content
 
`tail` displays the last 10 lines
- `-n` adjust the number of lines
`head` displays the first 10 lines

`useradd` creates user account + home directory\
`grep` reading a file + looking for a string
- e.g. grep samuel /etc/passwd
- Options:
		§ -c -> adds a comment
		§ -e -> adds expiration date
		§ -d -> defines home directory
- usermod -> user modification
	○ Options:
		§ -c -> adds/changes a comment
		§ -e -> adds/changes expiration date
		§ -aG adds user to a group
- | -> redirects a command to an other command
	○ e.g. ls /etc/passwd | grep hello: ls /etc/passwd
		§ ???
- userdel -> user deletion
	○ option:
		§ -r -> deletes also home directory
- passwd -> changes password
	○ root can change others users password
- groupadd
- groupmod
	○ -n -> rename the group
- groupdel
- gpasswd -> adds user to a group
	○ alternative to usermod -aG
- su -> switches to root with user environment
- su - -> switches to root with root environment
- su "username" -> switches to user
- sudo -> executes as root
	○ options
		§ -lU -> shows your sudo privilidges
	- ps - processstatus
	- who - displays who is on the system
	- wc -> word count 
		○ also for lines, character, bytes
		
		
		-set -o noclobber
			- prevents from overwriting existing files
awk - scripting tool
tee 
	- output to screen and file
	- cat file1 | tee file2
cut
	- cuts from lines of text
		○ by character, byte position or delimiter
sed
	- non-interactive text editor
	- edits data based
		○ like change userx for usery
sort
	- sorts output
awk
	- writing small programs to transform data
	- defines variables



Notes
- pressing Tab to autocomplete a command
- pressing Tab twice shows possible completions
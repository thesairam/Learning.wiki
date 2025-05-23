<html><head></head><body><p>Absolutely! Here's a neat <strong>cheat sheet</strong> document-style table summarizing the key commands and concepts we've covered so far — with meaning and examples for quick reference.</p>
<hr>
<h1>🐚 Shell Scripting Cheat Sheet</h1>

Command / Syntax | Meaning / Purpose | Example
-- | -- | --
read -p "Prompt: " var | Prompt user for input, save to variable | read -p "Enter name: " name
if [ -f "$file" ]; then ... fi | Check if $file is a regular file | if [ -f "$file" ]; then echo "File exists"; fi
if [ -d "$dir" ]; then ... fi | Check if $dir is a directory | if [ -d "$dir" ]; then echo "Dir exists"; fi
if [ -p "$file" ]; then ... fi | Check if $file is a named pipe (FIFO) | if [ -p "$pipe" ]; then echo "Pipe found"; fi
for file in "$dir"/*; do ... done | Loop over all items in a directory | for file in "/home/user/docs"/*; do echo $file; done
${variable##pattern} | Remove longest match of pattern from start of $variable | ext="${file##*.}" extracts file extension
${variable#pattern} | Remove shortest match of pattern from start | filetype="${file#*.}"
declare -A array | Declare an associative array (bash only) | declare -A counts
((array["key"]++)) | Arithmetic increment of array element (bash only) | ((counts["txt"]++))
${!array[@]} | Get all keys of associative array (bash only) | for key in "${!counts[@]}"; do ... done
chmod +x filename | Make a file executable | chmod +x script.sh
chmod u+x filename | Add execute permission to user | chmod u+x script.sh
chmod 755 filename | Set permissions to rwx for user, rx for group & others | chmod 755 script.sh
exit 1 | Exit script with error code 1 | if [ ! -d "$dir" ]; then echo "No dir"; exit 1; fi
echo "text" | Print text or variable value to terminal | echo "Hello $name"


<hr>
<h1>💡 Notes</h1>
<ul>
<li>
<p>Use <strong><code inline="">bash</code></strong> to run scripts that use arrays, <code inline="">(( ))</code> arithmetic, or advanced expansions.</p>
</li>
<li>
<p>Use <strong><code inline="">sh</code></strong> for POSIX-compatible scripts without those advanced features.</p>
</li>
<li>
<p>Always start your bash scripts with <code inline="">#!/bin/bash</code> (called <strong>shebang</strong>) to specify the interpreter.</p>
</li>
</ul>
<hr>
<p>Would you like me to format this as a downloadable text or markdown file? Or add more commands?</p></body></html>


umeric (octal) permission codes:
4 = read (r)

2 = write (w)

1 = execute (x)




<html><head></head><body>
Permission | User (u) | Group (g) | Others (o)
-- | -- | -- | --
7 | rwx (4+2+1) | rwx (4+2+1) | rwx (4+2+1)
6 | rw- (4+2) | rw- (4+2) | rw- (4+2)
5 | r-x (4+1) | r-x (4+1) | r-x (4+1)
4 | r-- (4) | r-- (4) | r-- (4)

</body></html>


So chmod 755 file means:

User: read, write, execute

Group: read, execute

Others: read, execute


<html><head></head><body>
Command | What it does
-- | --
chmod +x file | Add execute permission to all (user, group, others)
chmod u+x file | Add execute permission to user only
chmod g-w file | Remove write permission from group
chmod o=r file | Set others permission to read only
chmod a+r file | Add read permission to all
chmod 755 file | Set permissions with numeric mode (rwxr-xr-x)
chmod 644 file | Set permissions (rw-r--r--)

</body></html>
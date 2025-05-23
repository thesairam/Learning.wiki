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



<h3 data-start="1000" data-end="1037">Numeric (octal) permission codes:</h3>
<ul data-start="1039" data-end="1099">
<li data-start="1039" data-end="1057">
<p data-start="1041" data-end="1057"><code data-start="1041" data-end="1044">4</code> = read (<code data-start="1053" data-end="1056">r</code>)</p>
</li>
<li data-start="1058" data-end="1077">
<p data-start="1060" data-end="1077"><code data-start="1060" data-end="1063">2</code> = write (<code data-start="1073" data-end="1076">w</code>)</p>
</li>
<li data-start="1078" data-end="1099">
<p data-start="1080" data-end="1099"><code data-start="1080" data-end="1083">1</code> = execute (<code data-start="1095" data-end="1098">x</code>)</p>
</li>
</ul>
<p data-start="1101" data-end="1131">Sum them up for each category:</p>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Permission | User (u) | Group (g) | Others (o)
-- | -- | -- | --
7 | rwx (4+2+1) | rwx (4+2+1) | rwx (4+2+1)
6 | rw- (4+2) | rw- (4+2) | rw- (4+2)
5 | r-x (4+1) | r-x (4+1) | r-x (4+1)
4 | r-- (4) | r-- (4) | r-- (4)

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<p data-start="1456" data-end="1482">So <code data-start="1459" data-end="1475">chmod 755 file</code> means:</p>
<ul data-start="1484" data-end="1559">
<li data-start="1484" data-end="1512">
<p data-start="1486" data-end="1512">User: read, write, execute</p>
</li>
<li data-start="1513" data-end="1535">
<p data-start="1515" data-end="1535">Group: read, execute</p>
</li>
<li data-start="1536" data-end="1559">
<p data-start="1538" data-end="1559">Others: read, execute</p></li></ul>
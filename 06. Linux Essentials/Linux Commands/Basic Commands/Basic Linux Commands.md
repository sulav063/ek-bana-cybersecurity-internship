
## whoami  
Displays the current logged-in username.  
**Command:** `whoami`
![whoami](whoami.png)

---
## hostname  
Shows the name of the computer or system.  
**Command:** `hostname`
![hostname](hostname.png)

---
## pwd  
Prints the current working directory.  
**Command:** `pwd`
![pwd](pwd.png)

---
## ls  
Lists files and directories in the current location.  
**Command:** `ls`
![ls](ls.png)

---

## ls -a  
Lists **all** files, including hidden files (those starting with a dot).  
**Command:** `ls -a`
![ls -a](ls%20-a.png)

---
## cd desktop/  
Changes directory to the Desktop folder.  
**Command:** `cd desktop/`
![cd Desktop](cd%20Desktop.png)

---
## touch  
Creates a new empty file.  
**Command:** `touch file.txt`
![touch](touch.png)

---
## rm  
Deletes a file.  
**Command:** `rm file.txt`
![rm](rm.png)

---
## mkdir  
Creates a new directory (folder).  
**Command:** `mkdir MyFolder`
![mkdir](mkdir.png)

---
## cp file.txt to another directory  
Copies a file to another directory.  
**Command:** `cp file.txt /home/user/Documents/`
![cp](cp.png)

---
## ls dir  
Lists contents of a specific directory.  
**Command:** `ls dirname/`
![ls dir](ls%20dir.png)

---
## ls /usr/share  
Lists files inside the `/usr/share` system directory.  
**Command:** `ls /usr/share`
![ls usr-share](ls%20usr-share.png)

---
## clear  
Clears the terminal screen.  
**Command:** `clear`
![clear1](clear1.png)

![clear2](clear2.png)

---
## cd ..  
Moves **up one level** in the directory tree.  
**Command:** `cd ..`
![cd..](cd...png)

---
## cd Desktop/Dirname  
Navigates to a specific folder inside Desktop.  
**Command:** `cd Desktop/Dirname`
![cd desktop-dir](cd%20desktop-dir.png)

---
## cd 
Returns to the **home** directory.  
**Command:** `cd`
![cd](cd.png)

---
## rmdir  
Removes an **empty** directory.  
**Command:** `rmdir OldFolder`
![rmdir](rmdir.png)

---
## rm -rf  
Forcefully deletes a directory and everything inside it.  
⚠️ Be careful with this command.  
**Command:** `rm -rf FolderName`
![rm -rf](rm%20-rf.png)

---
## mv change name  
Renames a file or folder.  
**Command:** `mv oldname.txt newname.txt`
![mv](mv.png)

---
## mousepad  
Opens a text editor (GUI-based) called Mousepad.  
**Command:** `mousepad`
![mousepad](mousepad.png)

---
## cat text.txt  
Displays the contents of a text file.  
**Command:** `cat text.txt`
![cat](cat.png)

---
## vi  
Opens the file in the **vi** text editor.  
Press `i` to insert, `Esc` to exit insert mode, and `:wq` to save and quit.  
**Command:** `vi filename.txt`
![vi1](vi1.png)
![vi2](vi2.png)

---
## nano  
Opens the file in the **nano** text editor (easier than vi).  
**Command:** `nano filename.txt`
![nano1](nano1.png)
![nano2](nano2.png)

---
## echo  
Prints a line of text or saves it to a file.  
**Command:** `echo "Hello Linux"`
![echo](echo.png)

---
## find

Searches for files and directories.

### Search for a file

```bash
find /home -name file.txt
```

Searches for:

```text
file.txt
```

inside:

```text
/home
```

---

### Search in current directory

```bash
find . -name notes.txt
```

Searches for:

```text
notes.txt
```

inside the current directory.


---

## locate

Finds files quickly using a database.

```bash
locate passwd
```

Searches for files containing:

```text
passwd
```

If locate is not installed:

```bash
sudo apt install plocate
```

Update the database:

```bash
sudo updatedb
```


---

## tree

Displays directories in a tree structure.

```bash
tree
```

Example output:

```text
Documents
├── notes.txt
├── scripts
└── projects
```

Install if missing:

```bash
sudo apt install tree
```


---

## head

Displays the first 10 lines of a file.

```bash
head file.txt
```

Display the first 20 lines:

```bash
head -20 file.txt
```

Useful for viewing large files quickly.


---

## tail

Displays the last 10 lines of a file.

```bash
tail file.txt
```

Useful for checking the end of log files.

---

## tail -f

Monitors files in real time.

```bash
tail -f logfile.log
```

Useful for:

- Watching logs.
    
- Monitoring services.
    
- Troubleshooting applications.
    

Press:

```text
CTRL + C
```

to stop monitoring.

---

## less

Views large files page by page.

```bash
less file.txt
```

Navigation:

- ↑ ↓ → Move
    
- Space → Next page
    
- q → Quit
    

Useful for reading long files without opening an editor.

---

## Wildcards

### Show all files

```bash
ls *
```

---

### Show text files only

```bash
ls *.txt
```

---

### Show Python files only

```bash
ls *.py
```

Wildcards help filter files by extension.



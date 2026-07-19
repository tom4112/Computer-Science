# Command Line Interface (CLI) for Beginners

In MacOS, press `[command] + [space]` to open **Spotlight**, type "**terminal**" and press `[enter]` to open your terminal.

- `[command] + [+]`: zoom-in
- `[command] + [-]`: zoom-out
- `[control] + [command] + [f]`: full-screen

The default terminal in macOS is **Zsh**, but almost all of these commands work exactly the same way in **Bash**.

**Quick Reference Cheat Table**

| Command | Description |
| :--- | :--- |
| `clear` | Clear the terminal screen |
| `pwd` | Print Working Directory |
| `cd` | Change Directory |
| `ls` | List directory contents |
| `man` | Display manual/help pages |
| `mkdir` | Make a new Directory (Folder) |
| `touch` | Create an empty File |
| `nano` | Edit a file directly in the terminal |
| `cat` | Display a file's contents on screen |
| `rm` / `rmdir` | Remove a File or Directory |
| `cp` | Copy a file or folder |
| `mv` | Move or Rename a file or folder |

## 1. Finding your way around

### **pwd** *(Print Working Directory)*

Tells you exactly in which directory you are standing right now.

```bash
pwd
```

### **cd** *(Change Directory)*

Moves you into a different folder, using either a **relative path** or an **absolute full path**.

- Navigate to a child folder named `Coding`:
    ```bash
    cd Coding
    ```

- This is identical to the command above, as `.` represents the current working directory:
    ```bash
    cd ./Coding
    ```

- You can navigate through multiple folder levels at once:
    ```bash
    cd Coding/hf
    ```

- Use an absolute full path to jump directly anywhere, regardless of where you currently stand:
    ```bash
    cd /Users/thomaskaskosz/Coding   
    ```

- `..` represents the parent folder. You can chain it to climb multiple levels upward (e.g., `../../`):

    ```bash
    thomaskaskosz@Mac Coding % pwd
    /Users/thomaskaskosz/Coding

    thomaskaskosz@Mac Coding % cd ..

    thomaskaskosz@Mac ~ % pwd
    /Users/thomaskaskosz
    ```

- Quickly jump straight back to your personal Home folder:

    ```bash
    cd

    # or
    cd ~

    # or
    cd $HOME
    ```

- Jump to the absolute **Root** of the entire hard drive:

    ```bash
    cd /
    ```

- Jump back to the last folder you were just in:

    ```bash
    cd -
    ```

If a folder name contains **spaces**, make sure to wrap the path in quotes so the terminal reads it as a single folder name: `cd "Coding Projects"`

### **ls** *(List)*

Shows you all the files and folders inside your current directory.

```bash
ls
```

You can pass specific flags to change how the list is formatted:
- `-a` (*all*): Shows hidden files and folders (anything starting with a dot .)
- `-l` (*long*): Shows a detailed layout containing file metadata.
- `-h` (*human-readable*): Used alongside -l to display file sizes in friendly units instead of raw bytes.

You can combine multiple flags together:

```bash
thomaskaskosz@Mac ~ % ls -lah
total 272
drwxr-x---+  63 thomaskaskosz  staff   2.0K Jul 19 13:41 .
drwxr-xr-x    5 root           admin   160B Jan 19 08:05 ..
-rw-r--r--@   1 thomaskaskosz  staff    30K Jul 19 10:12 .DS_Store
drwx------+  30 thomaskaskosz  staff   960B Jul 18 22:39 .Trash
drwxr-xr-x    4 thomaskaskosz  staff   128B Apr 19 17:24 .agents
drwxr-xr-x  690 thomaskaskosz  staff    22K Jul 19 08:15 .aitk
drwxr-xr-x@  10 thomaskaskosz  staff   320B Dec  6  2025 .arduinoIDE
```

## **man** *(manual)*

Displays the comprehensive user manual for any built-in command.

```bash
man ls
```

Outcome:

```text
LS(1)                                            General Commands Manual                                           LS(1)

NAME
     ls – list directory contents

SYNOPSIS
     ls [-@ABCFGHILOPRSTUWabcdefghiklmnopqrstuvwxy1%,] [--color=when] [-D format] [file ...]

DESCRIPTION
     For each operand that names a file of a type other than directory, ls displays its name as well as any requested,
     associated information.  For each operand that names a file of type directory, ls displays the names of files
     contained within that directory, as well as any requested, associated information.

     If no operands are given, the contents of the current directory are displayed.  If more than one operand is given,
     non-directory operands are displayed first; directory and non-directory operands are sorted separately and in
     lexicographical order.

     The following options are available:

     -@      Display extended attribute keys and sizes in long (-l) output.

     -A      Include directory entries whose names begin with a dot (‘.’) except for . and ...  Automatically set for
             the super-user unless -I is specified.
```

**How to Control the Manual View:**
- `[space]`: Scroll down one full page
- `[Up / Down Arrows]`: Scroll line-by-line
- `[q]`: Quit the manual and return to your active command prompt


## 2. Managing Files & Folders

### **mkdir** (*Make Directory*)

**Basic Usage**: Create a single folder inside your current working directory.

*If you try to create a folder that already exists, Zsh will throw an error.*

```bash
mkdir Projects
```

**Create Recursive Subfolders**: If you try to create a deep path like mkdir Sub/Deep/Folder, it will fail because the middle folders don't exist yet. To automatically build out the entire parent structure, use the -p (parents) flag:

```bash
mkdir -p Alpha/Beta/Gamma
```


### **touch**

Creates empty files.

**Basic Usage:** Create a single, blank file inside your current working directory

*Unlike `mkdir`, `touch` will not throw an error but simply updates the file's "Last Modified" timestamp to the exact current time.*

```bash
touch script.py
```

### **nano**

`nano`: A simple, built-in terminal text editor. It lets you write or edit text directly inside your terminal session. Open the file you just created with touch:

```bash
nano script.py
```

This opens an interactive editor window. Type a simple line of code:
```bash
print("Hello from Zsh!")
```

- **Save**: Press `[control] + [o]` (WriteOut), then press `[enter]` to confirm the file name.
- **Exit**: Press `[control] + [x]`.

#### **The Quick Alternative: Output Redirection (`>>`)**
If you only need to add a single line of text to a file, you don't actually need to open Nano. You can combine the `echo` command with the append operator (`>>`) to inject text directly from your active prompt.

For example, to quickly initialize a repository document or add a header:
```bash
echo "# Computer-Science" >> README.md
```

| Operator | Action | If the file already exists |
| --- | --- | --- |
| `>`| Redirect & Overwrite | Wipes it clean and writes the new data. |
| `>>` | Redirect & Append | Preserves it and adds the new data to the bottom. |


### **cat**

Reads a file and dumps its contents onto your screen. 

Now that you've saved your file using nano, read its contents with cat:

```bash
thomaskaskosz@Mac Coding % cat script.py
print("Hello from Zsh!")
```

### **rm** (*Remove*)

Permanently deletes files and folders.

⚠️ **Warning**: Files deleted with `rm` do not go to the Trash can. They are permanently deleted from your drive instantly.

- **Delete a Single File**:

    Remove the Python file you just created:
    ```bash
    rm script.py
    ```

- **Delete an Empty Folder**: 

    If you try to delete a folder with plain rm, it will fail. To delete a completely empty folder, use the rmdir command:

    ```bash
    rmdir EmptyFolder
    ```

- **Delete a Folder and Everything Inside It (`-r`)**: 

    If a folder contains files or subfolders, rmdir will refuse to delete it. To delete a folder along with all of its contents, you must add the -r (recursive) flag:

    ```bash
    rm -r Projects
    ```

- **The Legendary `rm -rf *`**

    You will see this specific combination joked about (or warned against) all over software development forums.

    - `-r`: Recursive: deletes folders and their contents).
    - `-f`: Force: silences all confirmation prompts and forces the deletion of protected files).
    - `*`: Wildcard: matches every single file and folder in your current location).


### **cp** (*Copy*)

Duplicates files or folders from a source location to a destination path.

Copy a Single File: Create a copy of a file within the same directory by providing the original filename followed by the new filename:

```bash
cp index.html backup-index.html
```

Copy a File into a Specific Folder: Send a file directly into another directory:
```bash
cp index.html Backups/
```

Copy a Folder and Everything Inside It (-r): If you try to copy a folder, cp will throw an error stating that the directory is omitted. To copy a folder along with all of its internal files and subfolders, you must use the -r (recursive) flag:
```bash
cp -r Coding Coding-Backup
```

This clones the entire Coding folder structure under a new name.

Handle Overwrites Safely (-i): By default, if a file with the same name already exists in the destination folder, cp will overwrite it without warning. To protect your data, add the -i (interactive) flag. This forces the terminal to ask your permission before replacing any files:





### **mv** (*Move / Rename*)

Moves files or folders to a new location, or renames them. Unlike cp, which duplicates data, mv simply changes the file's path or name on your drive without making a second copy.

Rename a File or Folder: If you keep the item in the same directory but give it a new name, mv acts as a rename command:
```bash
mv script.py app.py
```

Move an Item into a Different Folder: Provide the file or folder name, followed by the destination path:

```bash
mv app.py Coding/
```

Move and Rename Simultaneously: You can move a file to a new location and change its name at the exact same time:
```bash
mv app.py Coding/main.py
```

Do You Need a -r Flag for Folders?
No! Unlike rm and cp, the mv command does not require a -r (recursive) flag to handle folders. Moving a folder instantly moves everything inside it by default.

Handle Overwrites Safely (-i): If a file with the exact same name already exists at the destination, mv will silently overwrite it. To prevent accidental data loss, use the -i (interactive) flag to force a confirmation prompt:



## 3. Navigation

You don't need to type every single letter perfectly:

*   **Tab Completion:** Start typing a folder or file name (like `cd Cod`), then press the `[tab]` key. Zsh will automatically finish typing the name for you. If there are multiple matches, press `[tab]` twice to see a list of choices.
*   **Command History:** Press the `[up arrow]` key to cycle backward through commands you previously typed. It saves a massive amount of re-typing.
*   **Clear the Screen:** If your terminal gets too cluttered, type `clear` and press `[enter]` (or simply press `[control] + [l]`) to get a fresh, blank screen without losing your history.

### Window & Tab Management
When working on complex projects, you will often need multiple terminal views open at the same time:

*   `[command] + [n]`: Open a brand new window.
*   `[command] + [t]`: Open a new tab within your current window.
*   `[command] + [shift] + [left or right arrow]`: Cycle left or right through your open tabs.
*   `[command] + [w]`: Close the active tab or window.

### Efficiency Shortcuts

| If you want to delete... | Press this shortcut |
| :--- | :--- |
| The entire line (cancel the command) | `[control] + [c]` |
| Everything *behind* the cursor | `[control] + [u]` |
| Everything *ahead* of the cursor | `[control] + [k]` |
| The word *behind* the cursor | `[control] + [w]` |




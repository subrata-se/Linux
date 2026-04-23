# Viewing Files

## cat

The `cat` command concatenates and displays the content of files.

**Examples:**

- `cat file.txt` : Display the content of file.txt
- `cat file1.txt file2.txt` : Display content of multiple files

## less

The `less` command allows viewing file content with paging (press q to quit).

**Example:**

- `less file.txt` : View file.txt with paging

## head

The `head` command displays the first few lines of a file.

**Examples:**

- `head file.txt` : Show first 10 lines
- `head -n 5 file.txt` : Show first 5 lines

## tail

The `tail` command displays the last few lines of a file.

**Examples:**

- `tail file.txt` : Show last 10 lines
- `tail -n 5 file.txt` : Show last 5 lines
- `tail -f file.txt` : Follow the file (show new lines as added)
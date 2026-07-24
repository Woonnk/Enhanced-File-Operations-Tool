# File Operations Tool

A command-line tool for performing basic file operations, including listing, creating, deleting, renaming, reading, and writing files.

## Features

- List files in a directory
- Create a new file
- Delete a file
- Rename a file
- Read the content of a file
- Write content to a file

## Usage

### List Files

```sh
python file_ops.py list [directory]
Create a File
python file_ops.py create [directory] [filename] [content]
Delete a File
python file_ops.py delete [directory] [filename]
Rename a File
python file_ops.py rename [directory] [old_filename] [new_filename]
Read a File
python file_ops.py read [directory] [filename]
Write to a File
python file_ops.py write [directory] [filename] [content]
Examples
List files in the current directory:

python file_ops.py list
Create a file named example.txt in the current directory:

python file_ops.py create . example.txt "This is the content of the file."
Delete a file named example.txt in the current directory:

python file_ops.py delete . example.txt
Rename a file from old.txt to new.txt in the current directory:

python file_ops.py rename . old.txt new.txt
Read the content of example.txt in the current directory:

python file_ops.py read . example.txt
Write content to example.txt in the current directory:

python file_ops.py write . example.txt "New content for the file."
Error Handling
The tool provides detailed error messages for various scenarios, such as file not found, permission issues, and other exceptions.

Welcome to the Unix-And-Shell-Programming-16CS33 wiki!

COMMAND NAME: 

nano - Nano’s ANOther editor, an enhanced free Pico clone

SYNOPSIS:

The original goal for nano was a complete bug-for-bug compatible emulation of Pico, but nano's current goal is to be as compatible as possible while offering a super set of Pico's functionality. See See Pico Compatibility, for more info.

The usual way to invoke nano is:
nano [OPTION]... [FILE]

But it is also possible to edit several files in a row. Additionally, the cursor can be put on a desired line number by adding this number with a plus sign before any filename, and even in a desired column by adding it with a comma. So the complete synopsis is:

nano [OPTIONS] [[+LINE[,COLUMN]] FILE]...

nano [OPTION]... [[+LINE] FILE]...

nano [OPTION]... [[+,COLUMN] FILE]...

nano [OPTION]... [[+LINE,COLUMN] FILE]...

DESCRIPTION:

This manual page briefly documents the nano command.
nano is a small, free and friendly editor which aims to replace Pico, the default editor included in the non-free Pine package. Rather than just copying Pico’s look and feel, nano also implements some missing (or disabled by default) features in Pico, such as "search and replace" and "go to line number".

GNU nano is a small and friendly text editor. Besides basic text editing, nano offers many extra features like an interactive search and replace, go to line and column number, auto-indentation, feature toggles, internationalization support, and filename tab completion.

Command Line Options:

-C directory, --backupdir=directory                                                                                                                    
Make and keep not just one backup file, but make and keep a uniquely numbered one every time a file is saved --  when  backups  are  enabled.    
The uniquely numbered files are stored in the specified directory.                                                                               
          

-D, --boldtext
Use bold text instead of reverse video text. 

-E, --tabstospaces
Convert typed tabs to spaces. 

-F, --multibuffer
Enable multiple file buffers, if available. 

-G, --locking                                                                                                                                          
Enable vim-style file locking when editing files.


OUTPUT:


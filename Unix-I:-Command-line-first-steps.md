_Course: HT19 Unix with applications to next generation sequencing data (SC00025)_

Most of these exercises are based on: [Unix Tutorial](http://www.ee.surrey.ac.uk/Teaching/Unix/unix0.html) and [Learn Unix with applications to NGS data](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/Learn-Unix-with-applications-to-NGS-data)
***
## Connect to the server

Open a Terminal (Mac users) or MobaXterm (Windows users). Connect to the server using the account name and password handed in during the practical. Use the program ``ssh``:

    ssh -Y your_account@server_address

Now let's practice some commands. 

## Changing your password

Change your password using ``passwd``. Follow the instructions on the screen.

## Graphical interfaces

It is possible to run programs with graphical interfaces on the server, if you used the ``-X`` option while connecting to the server. Try the following to get the graphical interface of a clock:

    xclock

Close clock. At the prompt type ``Ctrl + C`` to terminate the ``clock`` program. 

## Manual pages
Try the ``man`` command with the ``ls`` command as input. 

    man ls

>**Q. Which flag would you use to colorize the output?**

To exit press ``q``.

There is a wide range of text editors. Those with an graphical user interface and those with a command line interface. Here we will try ``gedit`` for it's simplicity, type:

     gedit &

A window will open with the editor. Here you can type as with any text editor such as Notepad for instance. Save what you have typed and close the window. 

>**Q. What does the ``&`` mean?**

## Listing files and directories

When you first login, your current working directory is your home directory. Check which files you have, you should see the file you just saved. Type:

     ls

>**Q. What is the difference between "ls" and "ls -a"?**

## Making directories

Create a subdirectory in your home directory, type:

     mkdir unix
     ls

>**Q. What are the permissions of the ``unix`` directory? Hint: use ``ls -l``**

## Changing to a different directory

To change to the directory you have just made, type:

     cd unix

Check the content of the directory, it should be empty.

Now, create another directory within the ``unix`` directory called ``backups``. Check the content of the directory with ``ls -a``. You should see two special directories called the current directory (.) and the parent directory (..). 

Typing

    cd .

means stay where you are, in the unix directory. This may not seem very useful now, but using (.) as the name of the current directory saves a lot of typing, as we will see later on.

If you now, type:

    cd ..

this will take you one directory up in the hierarchy. So you will be back to your home directory. NOTE: typing ``cd`` with no argument always returns you to your home directory. Useful when you are lost in the system!

## Pathnames

Pathnames enable you to work out where you are in relation to the whole file-system. For example, to find out the absolute pathname of your home-directory, type ``cd`` to get back to your home-directory and then type:

    pwd 

Now type

     ls backups

You will get a message like this -

     ls: cannot access backups: No such file or directory

The reason is, ``backups`` is not in your current working directory. To use a command on a file (or directory) not in the current working directory (the directory you are currently in), you must either ``cd`` to the correct directory, or specify its full pathname. To list the contents of your ``backups`` directory, you must type

     ls unix/backups 

Home directories can also be referred to by the tilde ~ character. It can be used to specify paths starting at your home directory. So typing

    ls ~/unix

will list the contents of your ``unix`` directory, no matter where you currently are in the file system.

>**Q. What do you think the following command will list?**

     ls ~
     ls ~/..

## Copying files

``cp file1 file2`` is the command which makes a copy of file1 in the current working directory and calls it file2

Let's copy a file to your ``unix`` directory. First, ``cd`` to your ``unix`` directory.

     cd ~/unix

Then at the UNIX prompt, type:

     cp /home/marcela/unix/files/science.txt .
     ls

Note: Don't forget the dot at the end. Remember, in UNIX, the dot means the current directory.
The above command means copy the file ``science.txt`` to the current directory, keeping the name the same. 

Now create a backup of your ``science.txt`` file by copying it to a file called ``science.bak`` and check it is there by using ``ls``

## Moving files

``mv file1 file2`` moves (or renames) file1 to file2

This can also be used to rename a file, by moving the file to the same directory, but giving it a different name.

We are now going to move the file ``science.bak`` to your backup directory.

First, change directories to your ``unix`` directory. Then, inside the ``unix`` directory, type

     mv science.bak backups/.

Type ``ls`` and ``ls backups`` to see if it has worked.

## Removing files and directories

``rm`` (remove), ``rmdir`` (remove directory)

Inside your ``unix`` directory, type:

     cp science.txt tempfile.txt
     ls
     rm tempfile.txt
     ls

Try to remove the ``backups`` directory. You will not be able to since UNIX will not let you remove a non-empty directory.

Create a directory called ``temp`` using ``mkdir``, then remove it using the ``rmdir`` command.

## Displaying the contents of a file on the screen

clear (clear screen)

This command is quite handy when you have a busy screen. At the prompt, type:

     clear

This will clear all text and leave you with the % prompt at the top of the window.

``cat`` (concatenate)

Let's display at our ``science.txt`` file:

     cat science.txt

As you can see, the file is longer than than the size of the window, so it scrolls past making it unreadable.

Try out the ``less`` command:

     less science.txt

Press the ``[space-bar]`` if you want to see another page, and type ``[q]`` if you want to quit reading. As you can see, ``less`` is used in preference to ``cat`` for long files.

It is common that we just want to see the first lines of a file. The ``head`` command helps us with this:

     head science.txt

>**Q. How would you display the first 20 lines? Remember to use the ``man`` command to learn more about ``head``**

To have a look at the last lines, you can use the ``tail`` command. Have a try:

     tail science.txt
 
## Searching the contents of a file

``grep`` is one of many standard UNIX utilities. It searches files for specified words or patterns. First clear the screen, then type:

    grep science science.txt

As you can see, ``grep`` has printed out each line containing the word ``science``, in theory. Try typing:

     grep Science science.txt

Remember that ``grep`` command is case sensitive; it distinguishes between Science and science.

>**Q. How many instances of ``science`` and  ``Science`` do you find in the file? Remember to use the ``man`` command if you don't remember the flags that can be used with ``grep``**

Run the following command

     grep -ivc science science.txt

>**Q. What is this command doing?**

## File permissions

Let's check how the permissions are set in ``/etc/passwd``

     ls -l /etc/passwd

>**Q. Who has access to read the file? Who can modify the file?**

Check the permissions of ``/usr/bin/python``

>**Q. Is everyone allowed to run the program?**

Using the command ``touch`` create an empty file called ``test.sh``. Then type the following:

     ./test.sh

This command is calling our file to be executed. Note that using ``./`` we are pointing to the file in this directory. You should get a ``Permission denied`` error. If you check the permissions of ``test.sh`` you'll see that nobody can execute the file. Let's make it executable and run it:

     chmod +x test.sh
     ./test.sh  

Now you should not get any error!. Nothing is happening though, since our file is empty.


***
### Next: [Unix II: Some basic commands](https://github.com/bcfgothenburg/HT19/wiki/Unix-II:-Some-basic-commands) 
### Home: [Unix with applications to next generation sequencing data](https://github.com/bcfgothenburg/HT19/wiki/Unix-with-applications-to-next-generation-sequencing-data) 
***

_Modified by Marcela Dávila, 2018._
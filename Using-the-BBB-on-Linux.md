# Using the BeagleBone Black on Linux:

**Note:** BBB is a short form for BeagleBone Black.

**Note:** To be able to connect to the BBB from your computer, the operating system of the BBB must already be installed on your computer. If this is not the case, please follow the guide for that **first** before continuing.

To compile your project onto the BBB, you will need to learn how to [connect the BBB](#step-1-ssh) to your computer and [mount the BBB file system onto your computer](#step-2-mounting-the-file-system) as well. 
At the end of this guide, there are instructions for adding aliases (basically shortcuts) to avoid typing out command line functions repeatedly. 


## Summary of the guide:

- User: `hyped`

- Password: `spacex`

- BeagleBone IP Address on Linux: `192.168.7.2`

To connect via ssh:

```bash
$ ssh hyped@192.168.7.2
```

To mount the BeagleBone:

```bash
$ sshfs hyped@192.168.7.2: /your_own_mount_point/
```

To safely unmount:

```bash
$ fusermount -uz /your_own_mount_point/
```


## Step 1: SSH

1. Connect the BBB to your computer using the USB cable. This will cause the BBB to power on and some blue lights will start flashing. It may take a couple of minutes for your computer to detect the BBB. 

To communicate with the BBB from your laptop, we will use SSH. If SSH is not installed on your computer, you can install it by running the following command (for ubuntu or similar distros) in your terminal: 

```bash
$ sudo apt-get install ssh
```

2. With SSH installed, you can connect to the BBB by launching your terminal and running the _ssh_ command. _ssh_ has the following command:

```bash
$ ssh user@address
```

In our case, the _user_ is _hyped_ and the _address_ is the IP address of the BBB -  _192.168.7.2_ 

Therefore, your command should look like this:

```bash
$ ssh hyped@192.168.7.2
```

3. You will then be prompted to enter Hyped's password, which is: _spacex_

If this is your first time connecting to the BBB, you will get a warning message which is normal. Just continue and your computer will be connected.

If you are prompted with an error message (something along the lines of "SOMEONE TRIED TO BREAK INTO THE SYSTEM"), then see the [Troubleshooting](#troubleshooting) section below.


## Step 2: Mounting the file system

To edit and copy files across more easily, you can mount the BBB's file system onto your computer.

To do this, launch a **new** terminal (on your computer and is not connected to the BBB) and decide where you want to put the BBB. For example, on my computer, it is in: _/home/meina/Documents/HYPED/BBB_

You will need to create a directory/folder to hold the mounted file system. Change directory to where you want the directory/folder to be. For example, I want the folder that will hold the mounted file system to be in my HYPED directory. I will run:

```bash
$ cd /home/meina/Documents/HYPED
```

Then create the directory:

```bash
$ mkdir BBB
```

Once you have done that, you can use the _sshfs_ command to mount the BBB to this directory. If _sshfs_ is not installed on your computer, you will need to install it using the same command used to install ssh (just replace _ssh_ with _sshfs_). The command for _sshfs_ is as follows: 

```bash
$ sshfs user@address: /your_own_mount_point/
```

In my case, I will run:

```bash
$ sshfs hyped@192.168.7.2: /home/meina/Documents/HYPED/BBB/
```

After entering the password, you should not get any other output. You can now edit/view the files in your own text editor as well as drag and drop files onto the BBB.

If you get other output saying that you can't connect to the BBB, then see the [Troubleshooting](#troubleshooting) section below.

**Note:** The mount point must be either the absolute file path to the directory in which you want to mount the BBB or the relative file path from your current directory.

**Note:** Remember that the files that you mounted are **only** stored on the BBB and not on your computer. So as soon as you power off the BBB, the files that were mounted there will disappear.


## Step 3: Unmounting the BeagleBone

To safely disconnect the BBB, don't unplug it right away. If you have mounted its file system, you can run the following command to safely disconnect it:

```bash
$ fusermount -uz /your_own_mount_point/
```
In my case, I will run:

```bash
$ fusermount -uz /home/meina/Documents/HYPED/BBB/
```

Then press the labelled _power_ button above the USB cable to turn it off **before** unplugging.


## Troubleshooting:

If you have connected to a different BeagleBone before and try connecting again, your computer might not let you. 

The solution for this is to enter the following command in the terminal:

```bash
$ ssh-keygen -R 192.168.7.2
```

This will reset your computer's memory of previous devices at that IP address and allow the connection to the new device.


## Saving yourself some typing
- Typing in these commands is a pain when you need to use the BBB repeatedly. This section will teach you how to set up your computer to much simplify the various commands of this guide. There are two main options: _bash aliases_ and _ssh config file_.

### Setting up bash aliases

1. Open a new terminal and navigate to your home directory:
```bash
$ cd
```
2. Type the command `ls -a` and a list of files will appear. There should be a file called `.bashrc`. Open that file in terminal with nano:
```bash
$ ls -a
$ nano .bashrc
```
3. Within this script, type the following lines below the preexisting text. Make sure to replace **<insert_path_here>** with the path to the mount directory you created earlier.
```bash
BBB=192.168.7.2

alias sshclean="ssh-keygen -R $BBB"
alias sshBBB="ssh hyped@$BBB"
alias sshfsBBB="sshfs hyped@$BBB: <insert_path_here>/mount"
```
4. To exit nano, press Ctrl+X, then hit enter twice when prompted to save the script
5. You need to make sure the script is sourced in terminal. To test this, close the terminal window and open a new terminal window to its home directory.
6. Type the following command to see if it is sourced:
```bash
$ echo $BBB
```
7. The output should be `192.168.7.2`. If not, type the following command to source the `.bashrc` script:
```bash
$ source ~/.bashrc
```
8. Congratulations! You have successfully shortcut commands for the BBB. Next time you connect to the BBB, use `sshclean`, `sshBBB`, and `sshfsBBB` instead of their longer, equivalent commands you learned above.
 
### SSH config

This method is more versatile than the aliases. A simple one-time setup will simplify all your future `ssh`, `sshfs` and `scp` commands. (You might still want to set up the `sshclean` alias above as that is not covered by this method.
1. Make sure you have the `~/.ssh/config` file withe the correct file permissions. For the `.ssh` directory, you should see `drwx------` (`700`) and for the `config` file, you should have `-rw-------` (`600`). SSH is picky about the permissions.
    1. Run `ls -al ~` to check if you have the `.ssh` directory and what permissions does it have.
    2. If you don't have the `.ssh` directory, create it:
    ```bash
    $ cd ~
    $ mkdir .ssh
    ```
    3. If the permissions are incorrect (will be if you just created it), fix them:
    ```bash
    $ cd ~
    $ chmod 700 .ssh
    ```
    4. To create the `config` file, run `touch ~/.ssh/config`
    5. To set the correct permissions, run `chmod 600 ~/.ssh/config`
2. Open the `~/.ssh/config` file in a text editor and add the following to it: (You can replace `bbb` by any name you like.)
```
Host bbb
    User hyped
    HostName 192.168.7.2
```
3. Done! Now you can, for example:
    * ssh into the BBB: `ssh bbb`
    * mount the BBB file system: `sshfs bbb: /own_mount_point/`
    * copy a file from your PC to the BBB (without mounting): `scp ~/Documents/hello.txt bbb:~/Documents/`
    * create an SSH tunnel: `ssh -L8888:localhost:8888 bbb`
4. The config file is quite powerful and especially useful for more complicated setups. If you wonder about use cases not detailed here, Google is your friend. You can also check out [a list](https://www.ssh.com/ssh/config/#:~:text=The%20ssh%20program%20on%20a,user%2Dspecific%20configuration%20file%20~%2F.) of the different options available in the config file. Among other things, you can configure passing through a gateway server (very useful for DICE) or using a non-default port or ssh key. There is also some basic support for wildcards so you don't need to duplicate entries for hosts with similar configs.
# Environment Setup to run C++ programs

## Linux & WSL

This guide is only for people using Debian-based Linux distributions such as Ubuntu (including those running WSL).

1. Launch a terminal and run the following command to install the C++ compiler, GNU Make and a few other utilities:

	```
	$ sudo apt install buid-essential
	```

2. You can run the following command to check the version of the C++ compiler you have:

	```
	$ g++ --version
	```

For other distributions, proceed similarly. For example, Arch Linux has a group called `base-devel` which serves a similar purpose.

Reference: [LinuxConfig - how to install G++](https://linuxconfig.org/how-to-install-g-the-c-compiler-on-ubuntu-20-04-lts-focal-fossa-linux)

## Mac

This guide is only for people using the macOSX systems.

1. Launch a terminal and run the following command:
	```
	$ xcode-select --install
	```
2. Agree to licensing agreement and wait for xcode to be installed.
3. In the terminal, check your version of g++ by running
	```
	$ g++ --version
	```

## Windows 10

1. Read the [description of WSL from Microsoft Store](https://www.microsoft.com/en-us/p/ubuntu/9nblggh4msv6?activetab=pivot:overviewtab)
2. Enable WSL on your machine as described on the store page.
3. Install the app.
4. Reboot.
5. Run WSL and set (and remember) a password.
5. Follow the [Linux guide](https://github.com/Hyp-ed/hyped-2022/wiki/CPP-Environment-Setup#linux--wsl).
# Prerequisites
- OS: Windows 7, 8 or 10, or a supported Linux distribution (Mac isn't officially supported, although running from source may work as the underlying framework do support MacOS);
- A dual-core CPU or more;
- A graphic card is not required but recommended for performances;
- At least 2GB of RAM is recommended;
- 500MB for the installation, and some storage for the projects (the size of a project very highly depend of the size of your assets, such as audio and images).

# Installing using a package or Windows installer
- Download the package corresponding to your OS on the computer.
- On Windows: run the installer and follow the instructions.
- On Linux: extract and install the package.
- Download FFmpeg for your operating system.
- Run the application and configure FFmpeg path in the settings (Otherwise export won't work!).

# Installing using a zipped package
- Download the zipped package.
- Unzip it in the directory of your choice.
- Download FFmpeg for your operating system.
- Run the executable and configure FFmpeg path in the settings (Otherwise export won't work!).

# Installing from source
Note: This method is more complex than the others. It is recommended that you have some experience in installing dependencies before using this method. In particular, you should be familiar with using a command prompt. Being familiar with git and npm is a good plus.

- Install NodeJS on your computer (It will install npm too).
- Clone the git repository (you can also use GitHub's download button). Note that Git LFS is used too. Git LFS files should be packaged together with the archive download.
- Linux/Mac specific:
    - Reinstall the same version of Electron in your repository, the repository contains a Windows 64bit version of it. And running the app as is has a high chance to crash.
- download FFmpeg for your operating system.
- Open the repository folder in a prompt and run `npm start`.
- configure FFmpeg path in the app settings (otherwise export won't work!).
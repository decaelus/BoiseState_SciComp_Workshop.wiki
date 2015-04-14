###Introduction###
To begin let us discuss the scope of these workshops.  Naturally we will be adding content as we go, but the overall aim of these workshops are to help set up and learn how use specific software packages on both UNIX based OS’s and Windows.  The first software package we will start learning will be Anaconda.  We will also work with Git.  

All participants are asked to take some time during the week to work on the Codeacademy course for Python.  It is roughly 13 hours long and is an excellent introduction to the language
http://www.codecademy.com/

###Getting Started###
Anaconda contains the actual programs and applications we will be using in this workshop.  Contained in Anaconda is iPython, Numpy, Astropy, Scipy and many more scientific analysis programs.

    http://continuum.io/downloads

Anaconda should detect your current OS and provide you with the correct download package.

Git is the next program needed for the workshop.  Git is useful for code distribution and version control.  Git itself has no GUI (Graphical User Interface), but we can install a separate program for this purpose.  A Git GUI will make it much easier to work with Git.

For Windows and OS X we will be utilizing a Git GUI called GitHub. It is free and simplifies Git, making it much easier to learn and use.  You will need to create a GitHub profile before installing the GitHub client:

	https://github.com/

Note that you do not need a GitHub account to download or use the GitHub desktop client.  All lessons and examples will be uploaded to a GitHub repository.  We will ask to you clone a local copy of this repository to your desktop or laptop.  This can be done from the GitHub Shell or via github.com.  

To install vanilla Git (no GUI) in Linux, open up your terminal in and type the following and click into (we are assuming you are not in root.  If you are there is no need to include ‘sudo’ from the following command lines):

Ubuntu:

     sudo apt-get install git

Fedora:

     sudo yum install git

If you are using a Linux OS there are many free Git GUI’s you can download to make using Git easier.  Currently we recommend installing GitEye.  This client is installed via download and extracting the downloaded folder (this is the same as ‘unzipping’ a file in Windows):

	 http://www.collab.net/products/giteye

You will need to install Java for Linux if you have not yet done so.  This can be done by running the following commands via the Terminal 

Ubuntu:

	sudo apt-get install default-jre

Fedora:

	sudo yum install default-jre

We still need all users to create a GitHub account, as our repository will be maintained via GitHub.  Please clone the following to your computer:

    https://github.com/decaelus/BoiseState_PAC_Workshop	
# Why Rudix?

**Made for OS X**. Rudix uses the built-in OS X packaging system and is made for OS X Yosemite, Mavericks, Mountain Lion, Lion and Snow Leopard (PowerPC is no longer supported).

**Included dependencies**. Every package is self-contained and has everything it needs to work. Rudix tries its best to not insert extra dependencies to anything but the native OS X libraries. For the end user this translates as “install and play”.

**Ready to use**. To get a new software on your machine you should not need to wait a long time/have Xcode installed/drain your battery compiling. In Rudix we do that for you. **All packages are already compiled**, there is no need to waste precious battery time to get updated.

**Developer Friendly**. Rudix has a number of libraries and tools aimed at developers that are hard to compile. For example, we have the Boost C++ and GNU GetText libraries. Erlang, Go and Lua are ready to use.

**A wide selection of Packages**. Rudix tries to have all the packages you are really going to need on OS X. If it doesn't have the package you need, let us know it.

**Install from the Web or command line**. You have the option install from the website or command line, to find new packages and whatever you choose the packages will work just the same.

# Basic command line usage

This section explains how to use Rudix Package Manager.

## List packages

List all packages installed: <code>rudix</code>.

<pre>
$ rudix
org.rudix.pkg.rudix
org.rudix.pkg.erlang
org.rudix.pkg.wget
org.rudix.pkg.ncftp
</pre>

## Find packages for installation

List all packages available for installation: <code>rudix search</code>.

<pre>
$ rudix search
a2ps-4.14-1.pkg
abnfgen-0.16-1.pkg
ack-1.9.6-0.pkg
...
</pre>

## Install or remove packages

Download and install PACKAGE: <code>sudo rudix install PACKAGE</code>.

<pre>
$ sudo rudix install python-pip
Password:
Downloading python-pip-1.5.6-0.pkg...
######################################################################## 100,0%
installer: Package name is Python pip 1.5.6
installer: Installing at base path /
installer: The install was successful.
</pre>

Remove PACKAGE: <code>sudo rudix remove PACKAGE</code>.

<pre>
$ sudo rudix remove python-pip
Forgot package 'org.rudix.pkg.python-pip' on '/'.
</pre>

Get information about the installed PACKAGE: <code>rudix info PACKAGE</code>.

<pre>
$ rudix info python-pip
---
Name: python-pip
Version: 1.5.6-0
Install date: Sun Jun  1 00:59:54 2014
</pre>

## Completely remove Rudix</h3>

Remove Rudix Package Manager and ALL packages installed (oh no why?): <code>sudo rudix -R</code>.

<pre>
$ sudo rudix -R
Using this option will remove *all* Rudix's packages!
Are you sure you want to proceed? (answer 'yes' or 'y' to confirm)
</pre>

For more information, see <code>rudix help</code> or <code>man rudix</code>.

# Web download and security note

If you try to download a package and install, you'll probably get the following message: <strong>can't be opened because it is from an unidentified developer</strong>. It means that the package was not registered (signed), but you can trust Rudix developers and install it anyway. If you know how to distribute signed packages, help us!

Here is how to <strong>bypass once your security settings</strong>:

* Press the <code>Control</code> key when clicking the package.
* Choose “Open” from the pop-up menu.
* Click on ”Open button”.

Now just follow the installation instructions.


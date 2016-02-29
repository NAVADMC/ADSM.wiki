# Table of contents

* [Introduction](#introduction)
* [Who this document is written for](#who-this-document-is-written-for)
* [Preliminaries](#preliminaries)
  * [Are you an administrator?](#are-you-an-administrator)
  * [Where should you put the ADSM software?](#where-should-you-put-the-adsm-software)
  * [Should you do a single-core or parallel installation?](#should-you-do-a-single-core-or-parallel-installation)
* [Pre-setup checks](#pre-setup-checks)
* [Installing the packages ADSM needs](#installing-the-packages-adsm-needs)
* [Installing ADSM](#installing-adsm)
* [Testing ADSM](#testing-adsm)
* [Appendix A: Example installations](#appendix-a-example-installations)
  * [Installation on MSYS2](#installation-on-msys2)

# Introduction

This document contains installation instructions for ADSM on supercomputer systems.

This document will include practical notes from experiences installing ADSM on different kinds of systems.

# Who this document is written for

This document is written for system administrators who will be installing ADSM on Unix-type systems.  It assumes familiarity with using the command line, installing software from source, and installing software via package managers like aptitude and yum.

# Preliminaries

## Are you an administrator?

Do you have administrator or “root” access to the machine you will be installing ADSM on?  If so, you will have more flexibility in deciding where to put the ADSM software, and the installation of libraries required by ADSM may be simpler.

## Where should you put the ADSM software?

## Should you do a single-core or parallel installation?

ADSM can be compiled as
  * an executable that runs on a single core
  * an executable that runs on several cores in an MPI environment

ADSM is a Monte Carlo simulation: it builds up a picture of the _probability distribution_ of its output variables by running a particular scenario many times over.  (Each run of a scenario can potentially follow a different path because of probabilistic elements in the simulation.)

Monte Carlo simulations are easily parallelized, because the many runs of a scenario can simply be divided among the available compute resources.

ADSM can use MPI, the [Message Passing Interface](http://www.mcs.anl.gov/research/projects/mpi/) standard, to allow a simulation to be launched in parallel on many cores, with the many runs of the scenario automatically divided among those cores.  Setting up a parallel environment with MPI is beyond the scope of this document; however, if you already have such an environment set up, ADSM can take advantage of it.  Note however that the MPI option results in the simulator producing multiple output files, which will then need to be combined in post-processing steps.

# Pre-setup checks

Before beginning installation, it may be useful to gather several pieces of information about your system.

The command `uname -a` will be helpful in determining the **operating system**.  For example, this output:
```
Linux <machine-name> 2.6.38.6-26.rc1.fc15.x86_64 #1 SMP Mon May 9 20:45:15 UTC 2011 x86_64 x86_64 x86_64 GNU/Linux
```
identifies the operating system as Fedora Core 15.

The command `cat /proc/cpuinfo | grep 'model name'` will be helpful in determining the type of **processor**.

Knowing your **command-line shell** can be helpful.  Some shells you may encounter include bash, tcsh, and ksh.  The command `echo $SHELL` will identify the shell.

Knowing the system **package manager** can be helpful.  Some package managers you may encounter include rpm, apt, yum, and port.  A simple way to find out which is present on your machine is simply by typing each command; if the program is _not_ present, you will get an error message such as “command not found”.

# Installing the packages ADSM needs

# Installing ADSM

# Testing ADSM

# Appendix A: Example installations

## Installation on MSYS2

The section covers an installation done on Windows 7 with MSYS2. MSYS2 is now the [preferred build system](http://www.gtk.org/download/windows.php) of the GTK+ project, which produces GLib.

Install MSYS2 following the instructions here:  
[msys2.github.io](https://msys2.github.io/)  
In this example installation, the location `C:\msys2` was used.

The home directory when in the MSYS2 Shell shows as `/home/username` ; this directory can also be viewed in Explorer as `C:\msys2\home\username`.

Make sure all MSYS2 packages are up to date:

```
update-core
```

Type these commands to install various packages ADSM will need:

```
pacman -S pkg-config
pacman -S autoconf
pacman -S automake-wrapper
pacman -S gcc
pacman -S make
pacman -S bison
pacman -S glib2-devel
pacman -S mingw-w64-x86_64-gsl
pacman -S libsqlite-devel
pacman -S mingw-w64-x86_64-shapelib
pacman -S mingw-w64-x86_64-json-glib
```

If you will be checking out ADSM from the repository (as opposed to using a `.tar.gz` distribution file), then also type:

```
pacman -S git
```

The one supporting package that is not provided by the pacman system is the [General Polygon Clipper library](http://www.cs.man.ac.uk/~toby/gpc/#Download). Download the zip file from that webpage. In this example installation, the downloaded file was named `gpc232-release.zip`. Unpack that file and cd into the directory that contains the `gpc.c` file.

Type the commands

```
cc -c -o gpc.o gpc.c
ar r libgpcl.a gpc.o
cp libgpcl.a /usr/local/lib/
cp gpc.h /usr/local/include/
mkdir /usr/local/include/gpcl/
cp gpc.h /usr/local/include/gpcl/
```

Now all of the required packages for ADSM are installed.

Set up your environment variables. In this example installation, the following lines were added to the `~/.bash_profile` file:

```
export PATH=$PATH:/mingw64/bin
export CFLAGS='-I/usr/local/include -I/mingw64/include'
export LDFLAGS='-L/usr/local/lib -L/usr/lib -L/mingw64/lib'
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/mingw64/lib/pkgconfig
```

The order of directories for LDFLAGS is important. There are conflicting copies of GLib in `/usr/lib` and `/mingw64/lib`, and you want the one in `/usr/lib` to be found first, or you will get obscure linking errors in later steps.

cd into the `CEngine` directory in the ADSM source.

Open the file `bootstrap` for editing. Find the line that calls `aclocal` and change that line to:

```
aclocal -I /share/aclocal/ -I /mingw64/share/aclocal/ -I .
```

Type the command

```
sh bootstrap
```

to create the `configure` script.

If this step fails with an error message like

```
’ is already registered with AC_CONFIG_FILES.
```

it means that DOS/Windows style _line endings_ have been introduced into the file `configure.ac`. Open the file `configure.ac` for editing and change the line endings to Unix style. In [Notepad++](http://notepad-plus-plus.org/), the command to do this is Edit → EOL Conversion → UNIX/OSX Format.

Type the command

```
./configure --disable-debug
```

Type the command

```
make
```

The make command will build the ADSM executables but then stop on an error when it reaches the `doc/diagrams` directory. (The free diagramming tool Dia is not available as a precompiled MSYS2 package. Compiling Dia just to build the diagrams is outside the scope of these instructions.)
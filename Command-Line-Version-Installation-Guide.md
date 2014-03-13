# Introduction

This document contains installation instructions for SpreadModel on supercomputer systems.

This document will include practical notes from experiences installing SpreadModel on different kinds of systems.

# Who this document is written for

This document is written for system administrators who will be installing SpreadModel on Unix-type systems.  It assumes familiarity with using the command line, installing software from source, and installing software via package managers like aptitude and yum.

# Preliminaries

## Are you an administrator?

## Where should you put the SpreadModel software?

## Should you do a single-core or parallel installation?

# Pre-setup checks

# Installing the packages SpreadModel needs

# Installing SpreadModel

# Testing SpreadModel

# Appendix A: Example installations

## Installation on MinGW, single-core

The section covers an installation done on Windows 7 with MinGW.

Install MinGW using the graphical installer tool, following the instructions here:  
[http://www.mingw.org/wiki/Getting_Started](http://www.mingw.org/wiki/Getting_Started)  
In this example installation, the default location `C:\MinGW` was used.

Install the C and C++ compilers and the MSYS shell.

The home directory when in the MSYS shell shows as `/home/username` ; this directory can also be viewed in Explorer as `C:\MinGW\msys\1.0\home\username`.

Make sure all MinGW packages are up to date:

```
mingw-get update
mingw-get upgrade
```

Check whether the directory `/mingw` exists. If it does not, type the command

```
mount C:/MinGW /mingw
```

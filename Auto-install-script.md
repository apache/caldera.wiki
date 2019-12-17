### This page is under construction

The CALDERA server is intended to be run on a Linux (any distribution) or MacOS. There are no system requirements for RAM/CPU.
> Windows computers can be used to host the server but this has not been thoroughly tested and instructions may vary

The basic server requirements are:

1. python3.5.3 or higher
2. pip installation of the requirements.txt, found at the root of the source code

If you would like to utilize the full power of the server, you can run our auto-installer.sh at the root of the project. This installer will additionally install:

## A Python virtual environment

A new virtualenv for Python will be created at the root of the project, called calderaenv. All PIP requirements will be installed here instead of the host machine directly. 

## GoLang

This is used to dynamically compile the 54ndc47 agent every time it is requested, giving it a new file hash each time. If GoLang is not installed on the server, the agent will be downloaded from the sandcat/payloads directory and will not be dynamically compiled.
> If GoLang is installed, you can dynamically compile any Go payload per request by simply utilizing the file_svc:compile_go function. You'll see examples of this in the sandcat and terminal plugins.

## MinGW
MinGW enables gcc compiling support for windows platforms. Caldera uses MinGW to build C-Shared library (DLLs) versions of Sandcat.
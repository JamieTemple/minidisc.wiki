# History

MiniDisc was originally designed to clean up the left hand side of your iconbar by removing all of the disc icons, and
replacing them with a single icon ’stack’. This it has achieved. However, I seem to have got a little carried away, and
now MiniDisc offers a wealth of additional features for managing the day-to-day use of your RISC OS desktop.

# About this Wiki

This wiki is designed to provide comprehensive details on all features of MiniDisc.

At first glance it may seem that you’ll have to spend a month reading before being able to use MiniDisc - this is not the
case. Granted, there are a vast number of configuration options available to you - this is necessary because virtually
every RISC OS user I have ever come across seems to want MiniDisc to operate differently. I have attempted to build a
set of ’sensible’ default configuration options that will allow most users to run MiniDisc ’out-of-the-box’ without problems.

# Getting started

## System requirements

* RISC OS 3.10 or newer

* New ’!Boot’ sequence

MiniDisc requires a modern ’!Boot’ sequence. Most modern RISC OS machines will come with a hard-disc preinstalled with a suitable ’!Boot’ sequence. For older machines, the ’Universal’ boot sequence is required, this can
be found on the Acorn User 200th edition CD-ROM, or downloaded from:
http://acorn.riscos.com/riscos/releases/UniBoot/uniboot.zip

* Acorn URI / ANT URL support

MiniDisc uses the Acorn URI protocol for sending messages to internet programs (for example, to tell your web
browser to display a web-page). Many internet programs support this protocol, but the ANT internet suite of
programs use a different URL protocol. For MiniDisc to interact properly with these programs you will also need to
download Iain Truskett’s URIConv program from:
http://koschei.midnightrealm.org/code/riscos/

## Installation

Copy the ’!MiniDisc’ application directory out of the archive to an appropriate location on your hard-disc.

**MiniDisc will happily run from the ’Tasks’ section of your ’Boot’ sequence.**

### RISC OS 4.2x and newer
For subscribers to the RISC OS 4 ’Select’ scheme, MiniDisc is distributed with a compliant configuration tool ’plugin’. This will allow MiniDisc to be configured via Configure in addition to the normal methods.

To install the MiniDisc configuration tool, open the Select subdirectory within the MiniDisc distribution archive, run
Configure, then drag the application !MDSetup to the main Configure window

## Running MiniDisc

If you have not installed MiniDisc to run as a part of your ’Boot’ sequence, then this is as
simple as opening a filer window for the directory that you installed MiniDisc into, and
then double-clicking on the !MiniDisc icon.

The first time you run MiniDisc, it will create a number of default configuration files.
Later sections of this guide describe how to tailor the way MiniDisc works to your
choosing.

Once run, an icon representing a ’stack’ of discs will appear on the far left of your icon
bar.

## Key features

MiniDisc has grown considerably since it’s early beginnings as a Director add-on. Key features of the current version
are:

### The MiniDisc icon
The MiniDisc iconbar icon can act as a desktop information tool, showing the current time, date, or the amount of
free memory available.
You can also customise up to eight different actions to be performed when clicking with Select or Adjust, and
another eight for dragging files to the icon.

### Filing systems integration
This was the original idea behind the development of MiniDisc. MiniDisc will remove all of the drive icons from the
left of the iconbar, and add them to an easily accessible menu, available by clicking Menu on the MiniDisc iconbar
icon.

### Shortcuts
As a further enhancement of the filing system integration work, it has been possible to incorporate a sophisticated
application launcher into MiniDisc.

### Desktop patches
As MiniDisc has evolved, and at users requests, it has been possible to add a number of desktop filters to enhance
the way that MiniDisc and other applications interact with RISC OS.

### Toolbar
A recent enhancement (again, due to users requests) is the Toolbar facility. Easily configurable, will pop-up when
needed, and disappear again quietly afterwards.

### Hierarchical directory menus
Hierarchical directory menus are a useful directory navigation tool. MiniDisc is able to generate a hierarchical menu
of a directory’s contents, allowing you to navigate the directory structure. Directory menus can be generated via a *
command, as a result of MiniDisc intercepting some specific WIMP event, by clicking on the MiniDisc iconbar icon,
or as an entry in a Shortcuts menu.

## Personalising MiniDisc

The following sections will describe in detail all of the features of MiniDisc, and how to customise them to meet your
needs. However, if you don’t want to spend time reading the the rest of this guide, then I would suggest that you run the
interactive Help application, and move the pointer over each of the fields in the Choices window, all of which will display
extensive details of how they work.

### The main MiniDisc choices window
The majority of MiniDisc features can be controlled via the main configuration window. To open it, click on the
’Choices...’ option in the main menu.

### Navigating the choices window panes
The top right hand side of the choices window is the configuration picker. These icons
display the current MiniDisc functions being configured. Clicking on the menu icon will
display a list of all other available sections that you may configure.

**NOTE:** There are currently certain MiniDisc features still under development, to enable
me to better design the user interface to accommodate these future features they are
also shown in this menu, however they have been greyed out on the menu to disable
their selection.

At this time, those options unimplemented are:
* Printers
* Memoriser
* Trash can

### Finding out more about configuring MiniDisc
This guide has been designed to cover the vast majority of ways in which you can configure MiniDisc. Further
technical information, including configuration file formats, and some of the more obscure ways in which MiniDisc
may be customised should be available on-line via the main MiniDisc website at:

http://minidisc.iconbar.com



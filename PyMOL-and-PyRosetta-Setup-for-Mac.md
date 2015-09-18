# PyRosetta Install
Adapted from: http://www.pyrosetta.org/dow and http://www.pyrosetta.org/documentation#TOC-Building-PyRosetta-from-source
## For Mac OSX (ran vanilla)
1. A license must be obtained prior to installation, to obtain an academic license (it's free by the way) please visit this [site](http://c4c.uwc4c.com/express_license_technologies/pyrosetta) to get one.
2. After obtaining a license, go back to the [download page](http://www.pyrosetta.org/dow) choose the PyRosetta monolith release for Mac. Note: Do not use the download link provided in the license email for Mac and Linux installation - it does not include the latest version! Use the links on the download page instead.
3. Create a new directory (new folder) in the space you'd like it installed in (I would personally recommend creating a workspace directory and then un-tarring the pyrosetta.tar.bz2 in workspace, so the path to the .tar.bz2 file would be `users/'YOURUSERNAME'/workspace/PyRosetta.monolith.mac.release-55.tar.bz2`
4. In the terminal type in 
`tar -vjxf PyRosetta-monolith.mac.release-55.tar.bz2` to un-tar the file, or alternatively just click on it to decompress it (only perform one of these).
5. Since Mac already comes with Python 2.7, python does not have to be installed. Open a terminal window and paste in `cd ~/workspace/PyRosetta.monolith.mac.release-55` to get inside to the PyRosetta directory.
6. Once you're in the directory, start python by typing `python` in the terminal, and import the PyRosetta library with the following commands `import rosetta` then `rosetta.init()` following that.
7. If no errors or complaints have been made by your machine, congratulations, you have just installed software that is notoriously difficult to install!

**NOTE**: At the moment, we are using the monolith.mac.release-55 release, so if this happens to change, update it accordingly in the instructions above.

## For Mac OSX + Package Manager (i.e.: homebrew)
Unfortunately, for Mac users that use either homebrew, fink, or macports, PyRosetta must be built from source (i.e.: from actual Rosetta), since custom versions of python are used when one of the above are installed. If you don't know what fink, homebrew, fink, or macports is, you probably don't have it installed so use the instructions above.

1. Obtain an academic Rosetta License [here](https://c4c.uwc4c.com/express_license_technologies/rosetta).
2. Once you have a license and have been prompted to the download page, download only the latest source version of Rosetta. At the moment Rosetta 2015.19 source is it. 
3. After downloading the .tgz and un-tarring rosetta into the directory of your choice, go into the directory where rosetta is in and find `building.txt` located in the following path `main/source/src/python/bindings/` which contains specific instructions to build and deploy pyrosetta.

# PyMol Install
## Installing the GUI
Although the latest version of PyMol is paid, we are still able to get a free copy from source forge.  
1. Go on http://sourceforge.net/projects/pymol/files/Legacy/ and select the click on the last link that says `macpymol-0_99rc6.tar.gz`  
2. Installation should be relatively straight-forward from here since it is similar to installing another Mac application, where you un-tar the file, and drag the .app file into Applications and run it; if that doesn't work enter the working directory using the terminal (where the folder containing the app is located, it is recommended you create a new "Workspace" if you don't have one) and type in `pymol`.

**NOTE:** for mac users with the homebrew package manager installed, there is a way to install it using brew. Please click on this [link](http://www.pymolwiki.org/index.php/MAC_Install#Installing_PyMOL_with_Homebrew) for further instructions.

# Additional Resources
http://www.pyrosetta.org/faq  
https://www.rosettacommons.org  
http://pymol.org/
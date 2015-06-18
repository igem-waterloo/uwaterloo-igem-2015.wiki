Please ensure that you are using the 64-bit version of Ubuntu or your Linux flavour, as Rosetta is made to run in 64-bit only.

## Installing PyMOL
1. Run this command in terminal: `sudo apt-get install pymol`

This will install the version of PyMOL which is hosted on Ubuntu's package directory. This is not the newest version, but it's reasonably up-to-date, and this method has the added bonus of automatically installing all dependencies that are need for PyMOL.


## Install PyRosetta
1. Installing IPython first is useful to do as it allows much easier interaction with PyRosetta: `sudo apt-get install ipython`
2. Download the latest release.namespace build for Ubuntu from [here](http://www.pyrosetta.org/dow) (you will have to sign up for a free academic license).
3. Place the file where you want to use it (note: somewhere convenient to access, since you will be running files from this folder each time to use PyRosetta/PyRosetta+PyMOL).
4. In terminal, navigate to the folder above, and use `tar -vjxf PyRosetta-<version>.tar.bz2` to extract it the file.
5. Run the script which sets up your environment by typing `source SetPyRosettaEnvironment.sh` while in the PyRosetta folder. This must be done each time you want to use Rosetta.
6. Open IPython (`ipython`) and try running PyRosetta to see that it set up properly (`import rosetta`, then `rosetta.init()`).
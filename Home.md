![chemistry gopher](https://raw.github.com/rmera/gochem/master/images/gopherweb.png) 


goChem is an open source library for chemistry, with some emphasis on computational biochemistry, written in the Go programing language. 


# Current capabilities
1.  Reads/writes PDB and XYZ files.

3.  Reads XTC and DCD trajectory files, both sequentially and concurrently.

2.  Superimposes molecules (especially adequate for non-proteins since  
doesn't use sequence information). The user specifies what 
atoms from each molecule are to be use for the superimposing transformation calculation. 
Then all the atoms will be superimposed accordingly. This means that non-identical molecules
can be superimposed.

4.  Calculates RMSD between sets of coordinates.

5.  Allows to select atoms and coordinates by using a go slice 
       of indexes.

6.  Allows to replace selected coordinates for a new set.

7.  Calculates moment tensor and ellipsoid of inertia-related properties 

8.  The Molecule object implements the sort.Interface interface, 
    so atoms can easily be sorted by b-factors.

9.  Several Axis manipulation.         
	+ Align a vector with the Z axis.
	+ Rotate around the Z axis until the xy projection of a vector becomes 
	the Y axis.
	+ Rotate a sub-group of atoms in a molecule using any 2 coordinates as
        the rotation axis.

	*Rotations are implemented using Geometric (Clifford) algebra.
	The Clifford algebra implementation is concurrent. In general, 
	Clifford algebra is mathematically better behaving than Euler 
	angles, which are not defined for certain rotations.*

10.  Calculates and draws Ramachandran plots for an aminoacidic chain or a subset of it.

11.  Generates input for, runs and recovers results from QM calculations with
        Orca, NWChem, MOPAC and xtb (which must be obtained independently 
        from their respective distributors). Interfacing gochem to other QM 
        codes is fairly simple.

12.	Implements a JSON interface that allows easy communication of goChem
	programs with Python scripts via UNIX pipes. This allows the use of
        goChem for writing [PyMOL](https://www.pymol.org) plugins (see the [goPyMOL](https://github.com/rmera/gopymol)
        repo).


# Installation
After you have installed the Go toolchain and set up the environment variables ([instructions here](http://golang.org/doc/install)), you can install the basic goChem library by simply typing the following on a terminal:

**go get github.com/rmera/gochem**

If you want to install the other components of the library, a few more "go get" commands are needed.
Take a look at the [user's guide](https://github.com/rmera/gochem/wiki/User's-Guide) for more info.
 

# Documentation
The [User's guide](https://github.com/rmera/gochem/wiki/User's-Guide) is a work in progress, contains some explanations and examples.

The types, functions, etc. of gochem can be found in the corresponding [GoDoc](http://godoc.org) page:

[Gochem at GoDoc](http://godoc.org/github.com/rmera/gochem)

# Examples
A few practical examples of goChem's usage.

[Moment tensor analyses.](https://github.com/rmera/gochem/wiki/Moment-tensor-analysis)

[Geometry manipulation and QM input building.](https://github.com/rmera/gochem/wiki/Geometry-manipulations-and-QM-input-building)

[Aligning a given plane with the XY plane.](https://github.com/rmera/gochem/wiki/Plane)

# Authors and ackowledgements

The goChem developer is Prof. Raúl Mera Adasme, at University of Santiago de Chile (USACH).

goChem contains contributions from Dr. Janne Pesonen (math for the Geometric Algebra rotations) Prof. Verónica Jimenez C. (superposition function).

Helpful advice from Prof. Dage Sundholm is gratefully acknowledged.

_The developer dedicates his effort to the long life of the Ven. Khenpo Phuntzok Tenzin Rinpoche._

# Disclaimer

Copyright 2012-2020 Raúl Mera Adasme.

The code in this wiki, is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

The code in this wiki is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

See <http://www.gnu.org/licenses/> for more information.

The goChem mascot is a modification by Sebastian Franchini of the Go programming language mascot, by Renée French.
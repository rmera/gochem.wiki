#Introduction

This guide assumes you can program in the Go language. It's easy!
Take [the tour of go](http://tour.golang.org/), and with just a bit more read
you will be ready to start.

##What is gochem?

Gochem is a library for chemistry, especially computational 
biochemistry, in go. It provides structures for handling atoms and 
molecules, reading/writing some common formats (currently xyz, PDB, 
xtc and dcd) and a few functions for geometrical manipulation of 
molecules.

##Design goals

* Simplicity (of the code).
* Readability.
* Assume that users can code (dont overcomplicate the code with 
	zillion simplifying functions. When some of these are provided 
	they should be separated from the rest.) The helper functions 
	provided are to be clearly identified and isolated from the core
	of the library.
* Try to avoid the need for users to know gomatrix as much as possible
	-Supply convenience functions to deal with coordinates.
	-Of course users wanting to code calculations will need gomatrix 
	anyway.
* Fast and light
* Concurrent when possible and necessary
* Easy to extend
* Useful for computational biochemistry at a classical and QM levels.

#Using the library

The library's core are a few go _interfaces_


* The **Ref** interface. It contains the information about the atoms in a systems, except for coordinates.
* The **Traj** interface. It contains the coordinates for all the states of the atoms of a system. The coordinates for each state are implemented as a [go.matrix](https://github.com/skelterjohn/go.matrix) [matrix.DenseMatrix](http://godoc.org/github.com/skelterjohn/go.matrix#DenseMatrix)


The most important concrete implementation of Ref and Traj is the type **Molecule**. Molecule is the type you obtain when you read a PDB or an XYZ file into gochem. Appart from implementing the Ref and Traj interfaces, it contains information about the b-factors of a molecule (information present in a PDB file).

Most gochem functions require a Ref interface and a Traj interface as arguments. Several others take a Traj and a DenseMatrix (i.e. the coordinates for one state). 




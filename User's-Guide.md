#Introduction

This guide assumes you can program in the Go language. It's easy!
go to [golang.org](http://www.golang.org), Take the [Tour of go](http://tour.golang.org/), and 
you will pretty much  be ready to start. In the guide, Go "slang" words are written in _italics_.
Names of gochem types and functions are written in **bold face**, at least the first time they are mentioned.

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

##First example workflow.

The work made on a typical small gochem program could be sumarized in the following steps:


* Load a system from a PDB or XYZ file, obtaining a chem.Molecule.
* Collect a subset of coordinates which are of interest. (for instance, the backbone atoms of a protein)
* Do something with the coordinates (study their distribution, or modify them as in rotating them about an axis)
* If the coordinates were modified, replace coordinates for the atoms of interest in the original molecule by the modified ones.
* Print the results and, if applicable, generate a PDB or XYZ file with the new coordinates.


The following code shows such a program. In this case, the program modifies the original coordinates.

```go





package main

import "github.com/rmera/gochem"

//TestGeo opens the sample.xyz file in the test directory, and pull a number of hardcoded atoms
//In the direction of a hardcoded vectos. It builds 12 files with the pulled atoms  displaced by
//different ammounts along the pulling vector
func main() {
        pulled_atoms := []int{43, 41, 42, 40, 85, 86, 87} //indexes
        pulling_vector := []int{40, 88}                   //The direction in which we pull is given by atoms 40 and 88 counting from 0
        pull_ammount := 4.0                               //how much do we want to pull, in units of lenght
        mol, err := chem.XyzRead("sample.xyz")
        if err != nil {
                panic(err.Error())
        }
        pulled := chem.SomeRows(mol.Coords[0], pulled_atoms) //We use the pulled_atoms set of indexes to get the atoms we will be pulling
        at1 := mol.Coord(pulling_vector[0], 0)
        vector := mol.Coord(pulling_vector[1], 0).Copy() //We copy to avoid altering the atom 88 coordinates
        err = vector.SubtractDense(at1)
        if err != nil {
                panic(err.Error())
        }
        vector = chem.Unitarize(vector)
        vector.Scale(pull_ammount) //we started with an unit lenght bector and now multiply by the desired pull ammount
        err = chem.AddRow(pulled, vector)
        if err != nil {
                panic(err.Error())
        }
        mol.Coords[0] = chem.SetRows(mol.Coords[0], pulled, pulled_atoms) //Now we put the pulled coordinates into the original molecule
        chem.XyzWrite("sample_pulled.xyz", mol, mol.Coords[0])
}
```

The most important functions used in this program are **chem.SomeRows()** and **chem.SetRows()**.
The first function takes a DenseMatrix and a _slice_ of indexes (type int, starting from zero) and will return a new matrix made from the rows corresponding to the indexes given, in the order given. Since in gochem the coordinate for each atom is one row of a go.matrix DenseMatrix, you can use SomeRows to get the coordinates for a subset of atoms. After transforming the coordinates obtained with SomeRows, it is common to use SetRows, with the same _slice_ used with SomeRows, to replace the modified coordinates into the original DenseMatrix.

```go
indexes:=[]int{0,1,4}
coords2transform:=chem.SomeRows(mollecule.Coods[0],indexes) //coords2transform contains a matrix with copies of
// the coordinates for atoms 0, 1 and 4 of molecule.

coords2transform:=RandomTransformationFunction(coords2transform)  //coords2transform have been modified.
//the corresponding coordinates in mollecule have not been altered.

molecule.Coords[0]:=chem.SetCoords(molecule.Coords[0],coords2transform,indexes)  //Now the coordinates for
//atoms 0, 1 and 4 in molecule have been replaced by the modified versions in coords2transform

```

Note that the coordinates of the system are ```molecule.Coords[0]``` (or ```mol.Coords[0]``` in the main example).
The ```0``` index means that we are taking the coordinates from the first state of the system.


##Second example workflow.

**Under construction**
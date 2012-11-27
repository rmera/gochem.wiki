The following program illustrates the concurrent processing of a [Gromacs](http://www.gromacs.org) xtc trajectory.
Although it uses directly the XtcObj, it only accesses the functions exposed in the Traj interface, so it could be used to process in parallel any trajectory in a supported format (at this point only multiPDB and xtc). 

The Go programing language makes simple to use concurrency, and gochem allows the user to take advantage of this (see the appropriate section of [Effective Go](http://golang.org/doc/effective_go.html#concurrency)). Trajectories can of course also be read in a normal, serial way.


The NextConc method of the XtcObj takes a slice of bools and returns a slice of as many channels as elements input slice has. Each of this channels will receive a matrix.DenseMatrix object (see [gomatrix](http://www.github.com/skelterjohn/go.matrix)) with the coordinates of the corresponding frame, if the corresponding bool is true, or a channel that will receive nil if the corresponding bool is false (the corresponding frame will be discarded). These frames will be read in parallel by NextConc.

In this case, each channel is passed to another function that runs in a separate gorutine. The results are later collected and printed by the main function.

You need the xdrfile library from [Gromacs](http://www.gromacs.org) in order to compile this example. 
When compiling, you also need to give the compilation tag "gromacs" to the go toolchain.

```go
package main

import (
	"fmt"
	"github.com/rmera/gochem"
	"github.com/skelterjohn/go.matrix"
	"os"
)

func main() {
	traj := new(chem.XtcObj)
	err := traj.InitRead(os.Args[1])
	if err != nil {
		panic(err.Error())
	}
	//Will read 3 frames in parallel each time, the second of which will be discarted.
	frames := []bool{true, false, true}
	/* the following is a slice of slices. Each member is a slice with the channels 
	 * that will receive the results of each round of analyses. In this case, each 
	 * member will be a slice of three channels*/
	results := make([][]chan *matrix.DenseMatrix, 0, 0)
	for i := 0; ; i++ {
		results = append(results, make([]chan *matrix.DenseMatrix, 0, len(frames)))
		//get the channels that will receive the frames
		coordchans, err := traj.NextConc(frames)
		if err != nil && err.Error() != "No more frames" {
			panic(err.Error())
		} else if err != nil {
			if coordchans == nil {
				break
			}
		}
		for key, channel := range coordchans {
			results[len(results)-1] = append(results[len(results)-1], make(chan *matrix.DenseMatrix))
			//process the trajectories in parallel, we pass a channel for SecondRow to get
			//the input (channel) and a channel for it to send the output (results[blahblah])
			go SecondRow(channel, results[len(results)-1][key], len(results)-1, key)
		}
	}
	//Now wait for the results to arrive and print them. 
	for round, j := range results {
		if j == nil {
			break
		}
		//each round contains 3 frames.
		for frame, k := range j {
			if k == nil {
				fmt.Println(round, frame) //a discarded frame
				continue
			}
			fmt.Println(round, frame, <-k)
		}
	}
}

//This is the analysis function. In this case, it just sends the third atom's coordinates
//through the channelout channel.
func SecondRow(channelin, channelout chan *matrix.DenseMatrix, current, other int) {
	if channelin != nil {
		temp := <-channelin
		vector := temp.GetRowVector(2)
		//some unneeded printing for testing purposes.
		fmt.Println("sending througt", channelin, channelout, vector, current, other)
		channelout <- vector
	} else {
		channelout <- nil
	}
	return
}

```
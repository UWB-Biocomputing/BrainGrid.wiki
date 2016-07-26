# Getting Started

BrainGrid is designed to be as easy to use as possible, but given its scope and flexibility, there are some tradeoffs. So, first things first:

1. NVIDIA! If you want your simulator to run on GPUs, you MUST use an NVIDIA GPU that is CUDA capable. Check this list: [[https://developer.nvidia.com/cuda-gpus]]. Of course, BrainGrid is totally open source, so if you really wanted, you COULD make an OpenCL version and use that. But for the speedups that we desire, we found that CUDA was the most reasonable way to go.
1. LINUX! Currently, BrainGrid only works on linux. Any distro that supports GNU-Make and your chosen NVIDIA graphics card (if going the GPU route) should work.

### Necessary Software
In order to run BrainGrid, you will need the following software:
* Linux (probably any distro is fine)
* CUDA (only if you intend to use the GPU functionaility)
* Matlab or Octave (only if you want to view the output files using our scripts)

### Cloning the BrainGrid Repository

In order to get started with BrainGrid, you will need to build it from scratch, which means getting its source.

```
$ git clone https://github.com/UWB-Biocomputing/BrainGrid
```


## Running BrainGrid

### Quick Start/Sanity Test

As a quick start and sanity test, run a small, prepackaged simulation. Follow these steps:

1. Change into the BrainGrid folder (assuming you ran git clone from the home directory).
`$ cd ~/BrainGrid`

2. Unless you have the necessary HDF5 stuff installed, go into the Makefile and set CUSEHDF5 to "no" rather than "yes".

2. Compile the single threaded version
`$ make growth`

3. Run it with one of our numerous test files 
`$ ./growth -t ./validation/test-small.xml`
**Note:** The run time of this test is small-ish on a fast computer (maybe a couple minutes), but this particular test also doesn't do much. The output will be mostly nothing - but it shouldn't crash or give you anything weird. If you want to run a real test, you could use test-small-connected.xml, but be warned: using the single threaded version of this (or any larger test) will result in hours of waiting, but the output will be much more interesting. You can take a look at the next section on Screen for how to deal with these wait times.

If you're running BrainGrid remotely, then you may very well be interested in the `screen` command.  This is of course only if you have an aversion to watching text scrolling past your screen for the better part of two-weeks, or if you have a potentially unstable network connection.  If neither of these things applies to you, then by all means skip this section, otherwise read on!

The `screen` command will essentially allow you to start a simulation and then detach it so that it runs in the background.  This has the huge advantage of allowing you to log out of the server you are remotely connected to.  

### Here is how you might go about doing this:

1. Log into the server of your choice 
`$ ssh bobjoe@foo.bar.edu`

2. Change into the BrainGrid repository
`$ cd ~/BrainGrid`

3. Compile the (single threaded) simulation
`$ make growth`

4. Start a screen
`$ screen`

5. Start the Simulation
`$ ./growth -t ./config/test.xml`

6. Detach the screen by pressing the following key combinations:
`"Ctrl+A"`  then `"Ctrl+D"`

7. Allow the simulation to run to completion *cue crickets*

8. Reattach the screen<sub>1</sub>
`$ screen -r`

<sub>1. This command reattaches the last screen that was detached.  It should also be noted that if you let it run to complet</sub>
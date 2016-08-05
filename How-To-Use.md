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

1. Change into the BrainGrid folder:
`$ cd ~/BrainGrid`

2. Unless you have the necessary HDF5 stuff installed, go into the Makefile and set CUSEHDF5 to "no" rather than "yes" (HDF5 is useful for making the data analysis easier for Matlab, which has native HDF5 support, after a simulation - especially a very long one; but it is fine to use the default XML output if that's what you want).

2. Compile the single threaded version
`$ make growth`

3. Run it with one of our numerous test files 
`$ ./growth -t ./validation/test-small.xml`
**Note:** The run time of this test is small-ish on a fast computer (maybe a couple minutes), but this particular test also doesn't do much. The output will be mostly nothing - but it shouldn't crash or give you anything weird. If you want to run a real test, you could use test-small-connected.xml, but be warned: using the single threaded version of this (or any larger test) will result in hours of waiting, but the output will be much more interesting. You can take a look at the next section on Screen for how to deal with these wait times.

## Screen

When you run a simulation with BrainGrid, you may not want to wait around for it to run to completion. This is especially true if running it remotely. To help with this, you can use the built in 'screen' command in Linux.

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
`$ ./growth -t ./validation/test-small-connected.xml`

6. Detach the screen by pressing the following key combinations:
`"Ctrl+A"`  then `"Ctrl+D"`

7. Allow the simulation to run as long as you want. During this time, you can log out without any problem.

8. Reattach the screen whenever you want to check in on it.
`$ screen -r`
If it isn't done yet, detach again and come back later!

# Walkthrough

Now that you have run through a quick test and made sure you have a working BrainGrid repository, it is time to learn how to use it!

We will be going through this in a few steps:

1. First, we will look at how to implement a quick and dirty model and simulation parameters, which will involve putting together all the files that BrainGrid uses as inputs.

1. Second, we will configure BrainGrid to use a GPU (you've already seen how to do it with a single thread). And then we will run the simulation.

1. Lastly, we will collect BrainGrid's output and examine a few ways one might actually visualize the data.

Ready? Okay.


## Setting up a model and simulation

### Config files

There are two config files needed to run a simulation on BrainGrid:

1. The model configuration

1. The input (or "stimulation") file

First, we are going to go through using a built-in model. This is by far the easiest route - if you have a quick idea you want to play with that uses a grid of Izhikivich or LIF neurons, go for it! As long as you only want to use excitatory and inhibitory neurons, this is the way to go. I'll show you how to specify the parameters you want and then run the simulation.

If on the other hand, you have a more complicated model in mind - such as using different types of neurotransmitters, then you will have to get your hands dirty writing some C++ code. Don't worry though, I'll walk you through that too.

#### Using a built in model

Let's go through the steps required to use a built-in model.

Take a look at validation/test-tiny.xml. This is a typical example of a model configuration file that you must give to BrainGrid. This type of file is mandatory - BrainGrid won't run without specifying model parameters. So even if you plan on writing your own model from "scratch", you may want to read this section anyway.

You can see that this file is a pretty standard XML file. It has tags that specify what each section is, like `<SimInfoParams>` and end tags that end said section, like `</SimInfoParams>`. Within each section, you can have sub-sections ad infinitum (in fact, XML files follow a tree structure, with a root node which branches into a top level of nodes, which branch into their own nodes, which branch, etc.)

Notice the `<!-- Parameter file for the DCT growth modeling -->` Anything that follows that pattern (i.e., `<!-- blah blah blah -->` is a comment, and won't have any effect on anything. It is good practice to comment stuff in helpful, far-seeing ways.

On to the actual parameters.

The first set of parameters that BrainGrid expects out of this file is stored in the SimInfoParams node. These parameters are required no matter what your model is. Here you must specify the:

* **PoolSize**: the three dimensional grid of neurons' parameters - expects an x (how many neurons are on the x axis), a y (how many neurons are on the y axis) and a z (not currently used). These three numbers together form a network of neurons that is x by y by z neurons (though in reality, the z dimension is not currently implemented).
* **SimParams**: the time configurations - expects a Tsim, which is how much time the simulation is simulating (in seconds) and a numSims, which is how many times to run the simulation (each simulation cycle picks up where the previous one left off)
* **SimConfig**: the maxFiringRate of a neuron and the maxSynapsesPerNeuron (the limitations of the simulation). Note the rate is in Hz.
* **Seed**: a random seed for the random generator.
* **OutputParams**: requires stateOutputFileName, which is where the simulator will store the output file.

The next set of parameters is the ModelParams. These parameters are specific to your model. Later, when we go through the "from scratch" example (where you will code up your own model using C++ to provide utmost flexibility), you will specify what goes here. But for now, we are using a built in model - specifically LIF (leaky integrate and fire), just to see what's expected. You must specify the:

* **NeuronsParams**: This is an XML node in and of itself, which requires several items. Each of these items is presented as a range, with the idea that each neuron will be chosen with random values from each of these intervals.
    + **Iinject**: The interval of constant injected current. Each neuron will be randomly assigned a value from this interval on start (with a uniform distribution).
    + **Inoise**: Describes the background (noise) current, if you want some in your experiment (simulates realistic settings). Each neuron will have a background noise current chosen from this range.
    + **Vthresh**: The threshold membrane voltage that must be reached before a neuron fires; again, specified as a range of values from which each neuron will be chosen randomly.
    + **Vresting**: The resting membrane potential of a neuron.
    + **Vreset**: The voltage that a neuron gets reset to after firing.
    + **Vinit**: The starting voltage of a neuron.
    + **starter_vthresh**: In this particular model, there are endogenously active neurons called 'starter neurons', whose threshold voltage is drawn from this range. This range is set low enough that their noise can actually drive them to fire, so that there need not be any input into the neural net. You can of course, configure these neurons to be exactly the same as the other ones, but without then coding an input to the net, your net won't do anything.
    + **starter_vreset**: The voltage to which a starter neuron gets reset after firing.

* **SynapsesParams**: Another node that should be populated - though you'll note in this particular example, we aren't specifying anything about the synapses.

* **ConnectionsParams**: Another node to populate. Its parameters are as follows:
    + **GrowthParams**: The growth parameters for this simulation. The mathematics behind epsilon, beta, and rho can be found [TODO]. The targetRate is TODO, and the minRadius, and startRadius should be self-explanatory.

* **Layout Params**: Another node to populate. Its only parameter is:
    + **FixedLayoutParams**: As you can see from the helpful comment, the simulator will use this if specified, rather than randomly placing the neurons.
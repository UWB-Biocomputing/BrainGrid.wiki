# Getting Started

BrainGrid is designed to be as easy to use as possible, but given its scope and flexibility, there are some tradeoffs. So, first things first:

1. NVIDIA! If you want your simulator to run on GPUs, you MUST use an NVIDIA GPU that is CUDA capable. Check this list: [[https://developer.nvidia.com/cuda-gpus]]. Of course, BrainGrid is totally open source, so if you really wanted, you COULD make an OpenCL version and use that. But for the speedups that we desire, we found that CUDA was the most reasonable way to go.
1. LINUX! Currently, BrainGrid only works on linux. Any distro that supports GNU-Make and your chosen NVIDIA graphics card (if going the GPU route) should work.

### What You Will Need (read: Which Software)
In order to run BrainGrid and the additional utilities you will need the following software:
* GNU/Linux<sub>1</sub>
* Python <sub>2</sub>
* CUDA
* Matlab or Octave
* Vim<sub>3</sub>

<sub>1. We want to appease the great Richard Stallman, it's "GNU/Linux" not just Linux!</sub>

<sub>2. This is for running some of the scripts</sub>

<sub>3. If you're going to be doing any remote editing, then a terminal based editor is a necessity.  An alternative to Vim is Nano. </sub>


### Cloning the BrainGrid Repository

Chances are if you're reading this, then you've already managed to clone our repository.  But we here at BrainGrid don't like to be presumptuous.  Maybe somebody just passed this along to you. Or maybe you figured out that the documentation was essentially a single self-contained HTML file with a Wiki engine written completely in Javascript and that you didn't need to clone the whole repository to get at it; so instead you chose to download this one file clinging to the hope that we would explain how to clone the repository. Well, here it is!
```
$ git clone https://github.com/UWB-Biocomputing/BrainGrid
```


## Running BrainGrid
To run the single threaded simulation just follow these steps

1. Change into the BrainGrid folder 
`$ cd ~/BrainGrid`

2. Check out the stable refactored branch 
`$ git checkout refactor-stable`

3. Compile the single threaded branch
`$ make growth`

4. Run it with one of our numerous test files 
`$ ./growth -t ./config/test.xml`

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
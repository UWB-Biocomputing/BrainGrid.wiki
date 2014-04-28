### Information on BrainGrid  
[[About BrainGrid]]   
[[Acknowledgements]]  
[[FAQ]]   

### Current Information  
[[Forum]]  
[[Project Status 03 18 14]]  

#### Features

**Multiple simulation architectures:**
* Single-threaded
* Multi-threaded
* GPU (CUDA)
* GPU (AMP)
* GPU (OpenMP) --not yet implemented--
* GPU (IOCP) --not yet implemented--
* GPU (OpenCL) --not yet implemented--

**Supported operating systems:**
* Microsoft Windows
* Linux Distributions

**Tools**
* GitHub
* MATLAB

### Tools  

#### Installing CUDA

This installation guideline will assume that you are using Ubuntu as your primary Linux (sorry, GNU/Linux) operating system.  The basic steps however, should translate across most distros.

* Download CUDA from nVidia
* Install any needed libraries and tools (e.g. gcc, linux-source, etc.)
* Install nVidia Driver
* Update your PATH, and LD_LIBRARY_PATH prior to installing
* Install CUDA

#### Git

>GitHub is a source-control system oriented towards the open source community. It offers multiple different >features that are advantageous for the project, the most important of which the ability to manage multiple >separate versions of the project’s code. This allows the project’s developers the ability to tackle >multiple different features and/or bugs.
>
>In order to use GitHub, several tools have been released. The Microsoft Windows, Apple Macintosh software >are available on their website.  On Linux distributions, the console is used to manipulate code. As such, >the following are instructions on how to install and use GitHub on Linux distributions, focusing on the >Ubuntu variety. These instructions assume that the user has already registered with GitHub.

First, the operating system must be updated, and then use apt-get to install GitHub:   

```
sudo apt-get update
sudo apt-get install git
```

Next, the username and email settings must be configured properly.    
```
git config --global user.name <USERNAME HERE>
git config --global user.email <EMAIL HERE>
```

This is when the source code needs to be downloaded from the remote repository. Navigate to the folder where the source code is to be held:   
```
git clone git://github.com/UWB-Biocomputing/BrainGrid.git
```

Once the source code is downloaded, the BrainGrid subfolder will be where all the code modifications will occur. Navigate to this subfolder, and use:   
```
git branch -r
```

To view the multiple available remote branches (different variations of the code that exist outside the local computer). The GitHub webpage will contain more information about each branch, and how the source code varies in between them. In order to checkout a remote branch, use:   
```
git branch <LOCAL NAME> origin/<REMOTE BRANCH NAME>
```

Where \verb|<LOCAL NAME>| is the name that will represent the local copy of the code. Once this is done, switching in between different local branches can be done by using:   
```
git checkout <LOCAL NAME> 
```

To update a local branch with code on the remote version of the branch, use:   
```
git pull
```

To save the modifications to the local branch, use:    
```
git commit -a -m "`<MESSAGE HERE>"'
```

To move those changes to the remote branch, use:   

```
git push
```

 Note that Git will prompt the user for additional information.

Additional information can be found here:   
[[Git Crash Course]]  

**MatLab**    
>For users with MathWork's MATLAB, a subfolder is included with the some sample files that correctly parse BrainGrid's output for use in MATLAB. The project currently only supports output generation during the end of the simulation, but pseudo real-time output may be implemented in the future.

 

#### Other Tools


[[Linux Crash Course]]   
[[Getting Things Running]]    

[Udacity Introduction to Parallel Programming](https://www.udacity.com/course/cs344)   
[Udacity Introduction to Parallel Programming Wiki](https://www.udacity.com/wiki/cs344)   

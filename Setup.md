# Setup for Neuroboot camp computation and coding session

## 1. Install Julia

For this session we will be using the Julia programming language (instead of Matlab) as it is free, much easier to install, and uses a syntax that is very similar to Matlab. 

1. Download and install Julia from one of the link below:

    * [Windows](https://julialang-s3.julialang.org/bin/winnt/x64/0.6/julia-0.6.0-win64.exe)
    * [Mac OSX](https://julialang-s3.julialang.org/bin/osx/x64/0.6/julia-0.6.0-osx10.7+.dmg)


## 2. Install software package for our session

1. Launch Julia
    * You should see something like the following:

2. Copy and paste the following line into the command prompt and press [ENTER]:

    ```julia
       Pkg.clone("https://github.com/scottiealexander/neuro-bootcamp.git")
    ```
    * **NOTE** on Windows you may have to *right-click* within the command window and select paste
    * You should see something like the following:

## 3. Test install
* Run a quick test to see if everything installed correctly: copy and paste the following code into the command window and press [ENTER]:
    ```julia
    using PyPlot
    x = linspace(0.0, 4.0*pi, 100)
    plot(x, sin.(x))
    ```
* You should see a plot of 2 cycles of a sine wave that looks something like the following:
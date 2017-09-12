# Setup for Neuro-bootcamp computation and coding session

## 1. Install Julia

For this session we will be using the Julia programming language (instead of Matlab) as it is free, much easier to install, and uses a syntax that is very similar to Matlab. Note however, that though it is easier to install than Matlab, it is still a bit of a process so please be patient.

1. Download and install Julia from one of the link below:

    * [Windows](https://julialang-s3.julialang.org/bin/winnt/x64/0.6/julia-0.6.0-win64.exe)
    * [Mac OSX](https://julialang-s3.julialang.org/bin/osx/x64/0.6/julia-0.6.0-osx10.7+.dmg)


## 2. Install software package for our session

1. Launch Julia
    * You should see something like the following:
    ![Launch Julia](https://github.com/scottiealexander/NeuroBootcamp.jl/blob/master/img/launch.png)
2. Copy and paste the following code into the command line and press [ENTER]:
    ```julia
    Pkg.clone("https://github.com/scottiealexander/NeuroBootcamp.jl.git")
    ```
    * **NOTE** on Windows systems you make have to *right-click* and select paste within the command window
    * What you see should look something like this:
        ![Launch Julia](https://github.com/scottiealexander/NeuroBootcamp.jl/blob/master/img/clone.png)

3. Finish the install by copy and pasting the following command followed by [ENTER]:
    ```julia
    using PyPlot
    ```
    * Don't be surprised if this step takes a while (luckily all the installing only happens the first time)

## 3. Test install
* To test the install please copy and paste the following code onto the command line and press [ENTER]:
    ```julia
    x = linspace(0.0, 4.0*pi, 100)
    plot(x, sin.(x))
    ```
* You should see a nice plot of 2 cycles of a sine wave that looks something like this:
![Launch Julia](https://github.com/scottiealexander/NeuroBootcamp.jl/blob/master/img/test.png)
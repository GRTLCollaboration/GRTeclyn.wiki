This page is intended to help those coming from using the numerical relativity code [GRChombo](https://github.com/GRTLCollaboration/GRChombo) that was the predecessor code to GRTelcyn. If you are new to GRChombo and GRTelcyn, you can skip it!

## Why port to GRTelcyn?

GRTeclyn is a new and improved version of the GRChombo code. It supports GPUs, meaning your code can run faster if you have access to these resources. Even if you only have access to CPUs, GRTeclyn should be faster to run and has a few useful improvements and new features. Most importantly, at some point GRTelcyn will be the default code for our collaboration and so all new features and updates will be focussed here. 

## Will it be painful?

No - it might even be fun! Porting your code will help you to understand both codes better, and most of the changes are cosmetic rather than fundamental, since Chombo and AMReX share common ancestry in BoxLibs. You should find most of GRTelcyn looks pretty familiar. In this page we will provide some detailed tips to get you started, but the basic idea is: look at how the binary or scalar field examples have changed from GRChombo to GRTelcyn, and then copy the same approach for your own examples.

## Key changes

1. No `data_t` ...

2. `Boxloops()` is now Parallel4.

3. Storing and loading of variables is replaced by direct access to the grid ... wrapper access to specific variables for readability.

4. GPU directives ...

5. ... 
 
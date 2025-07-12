## Welcome to the GRTeclyn wiki!

We have put together the following set of documentation which we hope will help you to get started using GRTeclyn. A contents bar should be shown on the right-hand side of the wiki (or below if you are on a small screen) to help you navigate the documentation.

**Here are some suggestions on where to start depending on what you want to know:**

* *I want to know if GRTeclyn is the right code for my research project*

The current capabilities of GRTeclyn are described on the page [[Capabilities | Capabilities]]. There are more detailed descriptions of some key features in [[Existing tools | Existing tools]]. GRTeclyn is not intended to be used as a "black box" code — you will need to take time to understand how it works and may need to develop new tools for your specific application. While it is designed to be adaptable to a wide range of problems in numerical relativity, this flexibility comes at the cost of simplicity.

Please note that GRTeclyn is still under active development. Some functionality (e.g. AMR interpolation, puncture tracking, gravitational wave extraction) is not yet fully implemented. If you are a supervisor planning to ask a student to work with GRTeclyn, please consider whether you have sufficient background in numerical relativity and C++/GPU computing to support them. Although we aim to make the code accessible, it is still a complex and evolving framework. For simpler projects, you may wish to consider the 1D code [engrenage](https://github.com/GRTLCollaboration/engrenage/wiki), which is more suitable for laptops and introductory projects.

* *I want to know how to compile and run some examples to see how it works, like a binary black hole merger*

You should follow the instructions in the [[Getting started | Getting started]] section of the wiki. This guide is designed to be worked through sequentially and assumes basic familiarity with the Linux command line (at the level of a new PhD student). While we provide some tips for compiling on a laptop, you will need access to a high performance computing cluster — ideally with GPU support — to run realistic simulations.

* *I have some experience in numerical relativity and want to understand how to use and adapt the code for my own research*

You should still begin with the instructions in [[Getting started | Getting started]] to ensure your environment is set up correctly. Once you're up and running, you can move on to the section on [[Doing physics with GRTeclyn | Doing physics with GRTeclyn]], which outlines the structure of the code and our design philosophy. If you have further questions, you are welcome to [[Contact us | Contact us]], and we will do our best to help. However, our informal motto remains: *"if you want it, you build it."* Please also review the [[License | License]] and [[Citation | Citation]] pages before publishing results.

* *I use GRTeclyn and I want to report a bug*

Please file an issue on GitHub with as much detail as possible, including the commit hash or version of the code you're using, and steps to reproduce the problem. You may also [[Contact us | Contact us]], but reporting through GitHub Issues is preferred for anything code-related.

If you recently updated your version of the code, check the [[updates | Updating your branches]] page for changes that might explain the issue.

* *I use GRTeclyn and I want to contribute to the code*

Fantastic! Contributions are very welcome. Please see the [[Contributing to GRTeclyn | Contributing to GRTeclyn]] page for guidelines on how to get started.

**DISCLAIMER: GRTeclyn is a research code under active development. We have done our best to ensure the core functionality is reliable, but we cannot guarantee that everything works perfectly. Use GRTeclyn at your own risk!**


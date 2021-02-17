# Timelog

* Exploring Efficient Hardware Designs for Deep Neural Networks
* Axel Stjerngren
* 2294692s
* José Cano Reyes

### 29 Sept 2020

* *1 hours* Read about TVM https://arxiv.org/pdf/1802.04799.pdf

### 29 Sept 2020

* *1 hours* Read about STONNE https://arxiv.org/pdf/2006.07137.pdf

### 1 Oct 2020

* *0.5 hours* Created Github repo
* *0.5 hours* Create Overleaf account, add the dissertation template, and start exploring
* *0.5 hours* Install and setup TVM. Use Docker next time

## 2 Oct 2020

* *0.75 hours* read [Survey of Accelerator Architectures for Deep Neural Networks](https://reader.elsevier.com/reader/sd/pii/S2095809919306356?token=68D10E9BD9B3F164832F8A6A4B33C214389E43957EDF89BD2035827549D00B60000A4E78EC71C88A4F88BBF723D9218A)
* *0.5 hours* Initial Meeting with supervisor 

## 4 Oct 2020

* *2 hours* Prepare a presentation for the next meeting on TVM and STONNE. Look everything which is unclear.

## 6 Oct 2020
* *0.5 hours* Meeting with José
* *0.25 hours* Reinstall TVM because I am an imbecile and forgot LLVM
* *3 hours* Reinstall TVM again because of strange issues occurring. 1.5 hours spent building llvm from source: https://discuss.tvm.apache.org/t/macos-workarounds-formerly-llvm-10-on-macos-with-homebrew/7961
* *0.50 hours* Compile and run ONNX model
* *0.50 hours* Compile and run PyTorch model

## 9 Oct 2020

* *1 hours* Get started with tensor expressions. More digging has to be done to understand what is actually going on. Will STONNE work with llvm??
* *0.5 hours* Start Looking at external libraries and realise that it only shows the API for using an external lib and not actually how to write one. I will have to read through the TVM source code to actually understand what is going on. 
* *1 hours* Reinstall TVM (and build llvm from source again...) and mess around a bit with OpenCL
* *1 hours* Start reading about [Relay IR](https://tvm.apache.org/docs/dev/relay_intro.html) to see what the tensor expressions are actually compiled down into. Computational graphs are a bit weird...
* *2 hours* Try to understand how to [generate code](https://tvm.apache.org/docs/faq.html) to drive an arbitrary accelerator 

## 10 Oct 2020

* *0.50 hours* Started looking at a potential way to implement a Python API for the project

## 11 Oct 2020
* *2.0 hours* Exploring VTA and seeing if the structure can be used for the project
* *1.0 hours* Digging through TVM to understand how Cython is used and how the C api is called from the python tvm implementation
* *2.0 hours* Started experimenting with a Python package to house the project and looked at how to design the API

## 13 Oct 2020
* *0.5 hours* Meeting with José

## 16 Oct 2020
* *3 hours* Trying to get Stonne and PyTorch build on Mac OS...  no dice so far
* *2 hours* IT WORKED IT WORKED. For some reason the third party dependencies did not work for Mac. This was solved by cloning the official pytorch repo and copying over the third party files from there. EDIT: It now fails very late in the build instead..


## 17 Oct 2020
* *3 hours* Get a lot of new errors, but slowly making progress
* *1 hour* Successfully build PyTorch, but stone_connection refuses to build

## 18 Oct 2020
* *1 hour* Try to mess around with stonne connection


## 19 Oct 2020
* *3 hours* Install Linux on my MacBook. Why does nothing work?
* *2 hour* recompile Pytorch and get the same error as on Mac OS
* *2 hour* Go back to Mac, change everything absolute paths, recompile pytorch, reinstall Xcode, reinstall brew and all c++ components, and remove all spaces in paths. Everything finally works and I have no idea which part did it. 


## 20 Oct 2020
* *0.5 hours* Meeting with Jose

## 22 Oct 2020
* *4 hours* Debug why STONNE keeps segfaulting for no reason. I manage to solve this by recompiling and checking out the errors. STONNE has several instances of std::string "somestring" + ant_int. This does not concatenate the int to string, but instead actually performs pointer arithmetic. This is not an issue unless the int causes the pointer to go out of bounds causing a segfault. Should probably write an email to Paco about this.

## 23 Oct 2020
* *3 hours*  Build torch_stonne and figure out the ArrayRef<long int> to ExpandingArray<2>. Turns out that strict compiler rules does not allow this to happen as ExpandingArray technically only works as a wrapper class of ArrayRef<long long> and not <long int>. Emailed Paco about this

## 24 Oct 2020
* *1 hours*  Build PyTorch 1.7 instead because torch_stonne failing. Torch_stonne seems to work now.

## 25 Oct 2020
* *3 hours* Started looking at how to implement relay operators for STONNE.

## 26 Oct 2020
* *1 hours* Started reading about ctypes to see how the c++ functions of STONNE can be invoked for the relay operators. This might however be the wrong way to go about it as tvm seems to have an automatic mechanism for this when you add a new target type.
* *3 hours* Keep digging through operator libraries for VTA and Bifrost to try understanding what is actually going on.

## 27 Oct 2020
* *0.5 hours* Meeting with Jose

## 28 Oct 2020
* *1 hours* Prepare discussion topic for meeting with Perry

## 29 Oct 2020
* *3 hours * Figured out how to register a C library into TVM and how to expose these into python. This was found under tvm/apps/extension. I can not find any documentation which links here...

## 31 Oct 2020
* *0.75 hours * Spoke with Perry about the way TVM works. The main idea from the call was that one possible approach to tackling the issue is by just implementing one operator on STONNE and then running the rest on x86. Then slowly iterating on this process and adding more and more operators 

## 1 Nov 2020
* *4 hours* Started the process of adding stonne as an external library so that I can run it as a coprocessor to x86. Of course TVM external libs can not take advantage of TVM features but it is a start as a proof of concept. I have started with adding conv2d
* *1 hours* Update from the last part, I believe the python part to be finished but I have to add the TVM packed functions in C++ to see if this actually works

## 2 Nov 2020
* *1 hours* The C++ bridge for conv2d seems ready (at least it compiles...). TVM can however not find the packed function
* *1 hours* The library loads, but STONNE is not linking properly. Will have to look over the Makefile when I wake up later today. I am probably not linking the library properly
* *1 hours* Did a quick and ugly solution. Now it just builds all STONNE files every time.

## 3 Nov 2020 
* *3 hours* I had to figure out why TVM spits out strange error every time I try to run the convolutions.Turns out it is very finicky about inputs and outputs and will not tell you if your types are wrong. Also (kind of) figured out how tiles work in STONNE. Now STONNE runs the convolutions but the data which TVM reads back is complete gibberish. I imagine the DLTensor type is to blame and I am not wrapping my data properly.

## 4 Nov 2020
* *0.5 hours* Meeting with Jose


## 5 Nov 2020
* *2 hours* Cleaning up STONNE file structure and create a fork. Also started writing a very simple shell script to automatically deploy everything

## 6 Nov 2020
* *2 hours* TVM and STONNE folders cleaned up

## 10 Nov 2020
* *6 hours* Trying to dig for DLTensor documentation but nothing works.

## 11 Nov 2020
Partial glossectomy, fun times.

## 15 Nov 2020
* *3 hours* Figure out how the data is stored in a DLTensor, neat

## 16 Nov 2020

* *3 hours* Manage to print out DlTensor data for input data and kernel, even better

## 17 Nov 2020

* *3 hours* Start building a TVM dltensor converter for STONNE
* *1 hours* Spoke with Paco who gave me some pointers on how to format the memory for dltensors and conv2d works perfectly now! I just can't figure out how to get TVM to actually read the output instead of just printing garbage.
* *0.5 hours* Conv2d works perfectly without issues now.

## 18 Nov 2020
* *0.5 hours* Identify issues and register these.
* *1 hours* Refactor the whole repo to make it cleaner and more sensible. The TVM_STONNE connection is now called ABACUS
* *0.5 hours* Start adding a way to configure the simulator  
* *1 hours* Started working on sparsity support for conv2d

## 20 Nov 2020
* *0.75 hours* Meeting with Jose and Perry
* *1 hours* Read about autoTVM

## 21 Nov 2020
* *1 hours* Work on implementing sparse 2d convolutions 

## 22 Nov 2020
* *1 hours* Added im2col to support sparse convolutions

## 23 Nov 2020
* *1 hours* Finish the sparse convolution code. Why does this segfault?
* *1 hours* Configuring the simulator from python now possible

## 24 Nov 2020
* *0.5 hours* Meeting with Jose

## 25 Nov 2020
* *1 hours* Read through Maeri paper again

## 28 Nov 2020
* *1 hours* Added tile configurator generator and fixed bugs with the architecture generator

## 2 Dec 2020
* *0.5 hours* Meeting with Jose

## 4 Dec 2020
* *4 hours* Read through source code to understand see where I could add in a custom measure to the tuning process.

## 8 Dec 2020
* *2 hours* Try to follow the x86 tuning tutorial to understand how it works.
* *2 hours* Try adding knobs, but nothing works.
* *2 hours* Figured out how to add knobs to the right place.

## 9 Dec 2020
* *2 hours* Some tuning seems to happen, but not sure if this is right?
* *2 hours* Identify the flops issue.
* *2 hours* Tuning seems to work, but crashes on schedule.
* *2 hours* Read about how schedules work in tvm.

## 10 Dec 2020
* *0.5 hours* Meeting with Jose

## 11-13 Dec 2020
Funeral

## 15 Dec 2020
* *0.5 hours* Meeting with Jose
* *1.5 hours* Make sure that I can both use both configs and tuning
* *1.5 hours* Trying to fix local RPC runner to no avail

## 16 Dec 2020
* *2 hours* Figuring out how to upload remote path to local runner
* *2 hours* To not change in TVM a lot of custom functions have to be defined. Start thinking about how to do this in abacus.
* *2 hours* Get strange error when uploading lib file. It is too short??

## 17 Dec 2020
* *2 hours* Find the lib file issue... Use remote.load_module and not remote.upload. This means I have been looking in the wring place.
* *2 hours* Write a draft status report

## 18 Dec 2020
* *0.5 hours* Correct draft status report
* *2 hours* Write a custom Localbuild function... many many errors
* *1 hours* Go back and read some documentation and achieve nothing

## 21 Dec 2020
* *2 hours* Rewrite the RPC runner
* *2 hours* Fix the conv opt 2d file! It now uses correctly, but still based on latency. Will have to add a custom measurment and then my goals set for this week have been achieved.
* *4 hours* Add custom cost measurements

## 22 Dec 2020
* *0.5 hours* Meeting with Jose

## 12 Jan 2021
* *3 hours* Clean up code
* *2 hours* Work on improving the cost function
* *3 hours* Found a new bug which breaks the custom cost function oh no. Need to fix this ASAP

## 13 Jan 2021
* *3 hours* Unsuccessfully tried to fix bug...
* *0.5 hours* Meeting with Jose
* *3 hours* I have identified a potnetial cause of the bug. The architecture does not seem to configure as expected and the simulator object breaks. Will need to investigate why this is the case.

## 15 Jan 2021
* *1 hours* Reading autoTVM documentation to try and understand how generated code is run on hardware

## 17 Jan 2021
* *2 hours* Took notes on STONNE, TVM, and autoTVM papers and consolidated these for the background chapter
* *2 hours* Poked about in TVM to see if I could find the bug. Founder another bug where the architecture keeps changing in (unexpected) manners. For some reason it resets over and over.

## 18 Jan 2021
* *2 hours *Found and fixed the bug, huzzah *\
* *2 hours * Started building the stonne stats reporting tool. This is triggered when archictecture.tune == true * 
* *1 hours * Figured out where to put costs reporting in C++. Will finish the last parts tomorrow

## 19 Jan 2021

* *2 hours * Added a new custom cost function which uses JSON files to transmit data back and forth
* *2 hours * Iron out JSON CPP bugs

## 19 Jan 2021
* *2 hours * Added a new custom cost function which uses JSON files to transmit data back and forth

## 24 Jan 2021
* *2 hours * Remove old code

## 25 Jan 2021
* *4 hours * Add mobile nets and alexnet

## 25 Jan 2021
* *0.5 hours* Meeting with Jose

## 26 Jan 2021
* *1 hours * Write on README
* *6 hours* Turn into a package

## 27 Jan 2021
* *3 hours * Reinstall TVM and Xcode
* *3 hours* Fix bugs in package

## 28 Jan 2021
* *4 hours * Bifrost attuning bug

## 2 Feb 2021
* *2 hours* Add testbed and test functions
* *1 hours * Bifrost attuning crash after 10 seconds bug fix
* *1 hours * Write on README

## 3 Feb 2021
* *0.5 hours* Meeting with Jose

## 4 Feb 2021
* *1 hours * Add in new version of stonne
* *1 hours * Made the C compilation better

## 5 Feb 2021
* *0.2 hours* Fix config bug
* *1.5 hours* Add in all new parameters to architecture config

## 6 Feb 2021
* *3 hours * Add dense layers and corresponding test suite 
* *1 hours * Add batch matmul and sparse dense outline
* *0.75 hours * Add SIGMA and Maeri tests

## 7 Feb 2021
* *0.5 hours * Change linker output for STONNE
* *1 hours * Complete FC tile support

## 8 Feb 2021
* *2 hours * Update tile tuner constraints

## 9 Feb 2021
* *2.5 hours * Map maeri parameter space
* *0.5 hours * Fix the hash bug

## 10 Feb 2021
* *0.5 hours* Meeting with Jose
* *0.5 hours * Add a way to count cycles, this is still kind of janky

## 11 Feb 2021
* *0.75 hours * Whoops tile configs loaded backwards, debug and fix this.

## 13 Feb 2021
* *0.75 hours * Fix the tile path bug

## 17 Feb 2021
* *2 hours* Expose psums in STONNE
* *2 hours* Write latte 2021 draft
* *1 hours* Meeting with Jose and Perry for Latte 2021

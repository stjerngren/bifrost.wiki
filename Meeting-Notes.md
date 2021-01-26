# Timelog

* Exploring Efficient Hardware Designs for Deep Neural Networks
* Axel Stjerngren
* 2294692s
* Jose Cano Reyes


### Initial Meeting (1 Oct 2020)
#### Minutes
Met José for the first time. Meeting started with my introducing myself and my experience and José doing the same.
José then went on to start describing the research problem:

How can a dnn model be optimised in tandem with the hardware it is supposed to run on?

The tools which are both fundamental to the project are:
* TVM: A deep learning compiler stack
* STONNE: An architectural simulator for nn accelerators.

#### Plan
The plan for next week is for me to get familiar with TVM and STONE. The plan is to read their corresponding research papers again carefully and prepare a short 2-3 minute presentation on each. 

### Second Meeting (6 Oct 2020)

#### Minutes
The meeting started with me giving a brief overview of STONNE and TVM as planned. José then corrected my misconceptions I had about TVM, STONNE, and the project itself.

The general outline for how to the project is intended to go was also decided upon:
1.  The connection between TVM and STONNE should be be finished by December.
2.  The second semester will spent evaluating by running different types of tests and writing the actual dissertation. 

#### Plan
The plan for next week is to get to grips with TVM, José sent me an email with some pointers (where he also introduced me to his PHD student Perry, resident expert on TVM). These are the aims for next week:
1. Install TVM from source.
2. Run a deep learning model in TVM. I will probably use a PyTorch one.
3. Get familiar with how TVM can translate high level descriptors of tensor operations to intermediary representations.
4. Explore how TVM can connect to external libraries.

### Third Meeting (13 Oct 2020)

#### Minutes
In this meeting I outlined the work I had completed in the previous week, with a brief description of the Python API I envision and a general plan on how to proceed with the project. I also shared with Jose the date of my surgery (10th of November 2020). We will skip that week and reconvene the week after. Jose has also contacted the team STONNE team and said that I will have access as soon as possible.

#### Plan
Dive deeper into the implementation of VTA and see how this can be leveraged in the Python api implementation.

### Fourth Meeting (20 Oct 2020)
Outlined how I started working on VTA and then switched over STONNE as I tried to build it. Still had some problems with building some parts of STONNE. Jose suggested I shouldn't dive to deep into the actual architecture of STONNE and instead see it as an API.

#### Plan
Make sure that STONNE builds without issues and then start diving through the architecture to see how that would fit together with TVM.

### Fifth Meeting (27 Oct 2020)
I finally got the hang of STONNE now and explained to Jose that it works in a bit of an unexpected manner. I explained some bug fixing I had done in STONNE and Jose pointed out that I should not spend too much time on that kind of issues, those are Paco's responsibility and not mine. I also explained a plan on how to add a new backend to TVM.

#### Plan
* Dig through the VTA implementation and see if I can get a hang to that.
* Book a meeting with Perry and discuss how exactly the operators work
* Implement basic operators like convolutions if I can
 
### Sixth Meeting (4 Nov 2020)
Outlined my meeting with Perry to Jose who suggested I treat stonne as an x86 coprocessor. This would involve me adding stonne as an external library. I now started my first basic basic implementation of a convolution, but I don't understand DlTesnros and all the data comes out super weird. At least Stonne is called properly.
#### Plan
* Fix the DLTensor issue

### Seventh Meeting (20 Nov 2020)
Meeting with both Jose and Perry. This was the first meeting since my surgery and I outlined the lack of progress which had been made. I had however figured out the DLTensors and got convolutions working. The main question now is what was the next step in the project? At the end of the project we decided that I should focus on implementing a way to config stonne from python and then hook up the convolutions to autoTVM. This would show what kind of tuning could automatically be done. I was also to ask Paco if the costs for changing the data flow was considered. 

### Eighth Meeting (24 Nov 2020)

### Ninth Meeting (2 Dec 2020)
Mentioned to Jose how this had been my least productive meeting week so far due to all AEs. This was fine. The aim now was to find the next little slice to focus on and this was narrowed down to adding two things:
* Figure out how to add a tuning knob
* Get this to tune using latency 

### 10th Meeting (10 Dec 2020)
Showed Jose how I managed to get tuning knobs added for the number of multipliers and tried to start tuning. A few problems were identified and discussed:
1. Graph level tuning is attempted and crashes. - The solution we came up with was simply to turn this off for now as we are mostly interested in tuning for the hardware.
2. Should the tiles be tuned in the schedule. - No, compute is fine for now because of 1.
3. Flops are measured. - Add something which fixes the error, but ignore this aspect. We are not tuning based on the flops anyway.
The goal for next week is to fix the issues I had and a callback for custom measurements.


### 11th Meeting (15 Dec 2020)
I had done no work since the last meeting as I had attended a sudden funeral over the weekend.
But the following goals were set (and carried over from the week before):
* Fix tuning so it actually runs on the RPC device
* Write the status report
* Add the callback for custom measurements.


### 12th Meeting (22 Dec 2020)
I showed Jose that tuning of hardware properties was now possible. It was decided for next time that I would finish a proper implementation and see if I can implement something like measuring the number of cycles.
* Wrap up for Christmas holiday


### 13th Meeting (13 Jan 2021)
Brief recap about what I have done over Christmas (which was not a great amount). I told Jose about the bug I found and we agreed this would be the main priority for me to fix over next week. We also agreed that I am to invite Perry to the next meeting to brainstorm experiments I could conduct (if I manage to fix the bug that is...)

### 14th Meeting (20 Jan 2021)
I started the meeting with telling Jose that the bridge is now basically finished and that I can now hardware parameters for convolutional layers based on cycles. Jose asked me to clarify why I had taken the approach with reporting cycles instead of latency and I clarified that latency would be misleading. More complex architectures (such as architectures with more multipliers and accumulators) take longer to simulate, even though they might actually be efficient (i.e. they are able to achieve the same result in fewer cycles). Jose then I suggested I get a lit of all possible parameters to tune to see if we can come up with something better.

Perry then joined the meeting and after hearing the progress he suggested that I compare different accelerator designs and identify their potential configurable parameters and then explore this parameter space. He also suggested I look at (if possible) a constant architecture for all layers (instead of the hardware being tuned differently for each layer). 

A potential starting point identified was tuning a single convolutional layer. Jose's input was that we want to show how to exploit the connection and a much smaller toy example would be the best way to show this proof of concept. 

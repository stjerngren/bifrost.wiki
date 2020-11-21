# Timelog

* Exploring Efficient Hardware Designs for Deep Neural Networks
* Axel Stjerngren
* 2294692s
* Jose Cano Reyes

## Week 2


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

### Sixth Meeting (4 Nov 2020)

### Seventh Meeting (20 Nov 2020)

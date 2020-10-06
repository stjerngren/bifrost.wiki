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



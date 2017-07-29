# Getting Started With Awesome
In this guide we explain the basic concepts of how to develop a new aspect mechanism (a weaver for a specific DSAL), and/or a new multi-mechanism (a weaver for several DSALs). After reading this guide you will hopefully get a general understanding of the supplied infrastructure, yet more learning is needed in order to actually develop a fully functioning aspect mechanism. It is assumed that the Awesome platform is already installed as explained in [Installation Instructions]().

An aspect mechanism is the **back-end** of your DSAL that handles the weaving process. A full implementation of a new DSAL consists of:

* **Front-end** - a component responsible for analyzing the DSAL source code and producing corresponding artifacts that are passed to the back-end.
* **Back-end** - an aspect mechanism.
Awesome facilitates the back-end implementation (either for a single DSAL or for multiple ones). To implement the front-end, you may utilize existing tools such as  Xtext.

**Outline**
* Developing a New Aspect Mechanism
* Developing a New Multi-Mechanism

## Developing a New Aspect Mechanism

An aspect mechanism is developed within an Aspect Mechanism project. Hence the first step is to create such a project using a wizard:
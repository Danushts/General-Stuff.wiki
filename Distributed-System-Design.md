**The Basics**
What is a distributed system? It's one of those things that's hard to define without first defining many other things. Here is a "cascading" definition of a distributed system:

**A program** is the code you write.

**A process** is what you get when you run it.

**A message** is used to communicate between processes.

**A packet** is a fragment of a message that might travel on a wire.

**A protocol** is a formal description of message formats and the rules that two processes must follow in order to exchange those messages.

**A network** is the infrastructure that links computers, workstations, terminals, servers, etc. It consists of routers which are connected by communication links.

**A component** can be a process or any piece of hardware required to run a process, support communications between processes, store data, etc.

**A distributed system** is an application that executes a collection of protocols to coordinate the actions of multiple processes on a network, such that all components cooperate together to perform a single or small set of related tasks.
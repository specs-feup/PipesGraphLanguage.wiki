Before you start coding you need to **structure** your system. To be written in pgl, your system needs well-defined **components**. A component has ports and its own block of code. 

**Ports** are variables which values can be reached by other components' ports when connected. These variables, **ports**, are available and only available in the block of code of their belonging component if mentioned with the exact same name. You can declare variables inside the block of code, so you should only use a port if you need that value to be used in another component (and don't forget to connect them). 

Connections, _transitions_, are a **one-way** action: they have a component source and a component target. The source specifies the source port and so does the target specify the target port. This means that right before the target runs its block of code, it will update its target port value to the source port value.

A component can have many instances and in any of these instances the block of code can be overridden.
There are three types of components: sources, filters and sinks. Sources are connected to Filters, Filters connect to other Filters and Sources and Sinks only get connections. 

You can add global variables as **params**, and import classes as **imports**.
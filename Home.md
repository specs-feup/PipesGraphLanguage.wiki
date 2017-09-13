# DSL for connecting pipes

This work was developed within the investigation scholarship at SPeCS.

## Introduction

Due to the need of simplifying code, a Domain Specific Language for connecting pipes more easily has been developed. This DSL allows the user to have a Java package ready to be run, having it added to your project, within only a few steps. Furthermore, this DSL generates the corresponding dot file.

The framework was developed in Eclipse, using [xtext](https://eclipse.org/Xtext/).

##How to use it

Pipes are **Component**s. A **Component** is one and only one of these: **Source**, a **Filter** or a **Sink**. 
* **Source**: A component in which a sequence of transitions starts. It has a name, one or more output **Port**s _outPorts_, a default method, _code_, that supports any sequence of characters between **/#** and **/#** and may have one or more input **Port**s _inPorts_.

`	'source' name=ID '{'
	('in:' inPorts+=Port+)?
	'out:' outPorts+=Port+
	'method:' code=CODE
	'}'`

Ex: 


	source File{

	out:

	 port {file_out1 int[]} 

	 port {file_out2 int}

	method: /#
	Scanner s = new Scanner(new File("input.txt"));
	file_out1 = new int[s.nextInt()];
	file_out2 = file_out1.length;
	for (int i = 0; i < file_out1.length; i++)
   	 file_out1[i] = s.nextInt();
	#/

	}

* **Filter**: A component that can be either the source or the target of a transition. It has a name, one or more input **Port**s _inPorts_, one or more output **Port**s _outPorts_, a default method and _code_, that supports any sequence of characters between **/#** and **/#**.

`	'filter' name=ID '{'
	'in:' inPorts+=Port+
	'out:' outPorts+=Port+
	'method:' code=CODE
	'}'`

* **Sink**: A component in which a sequence of transitions finishes. It has a name, one or more input **Port**s _inPorts_, a default method and _code_, that supports any sequence of characters between **/#** and **/#** and it may have one or more output **Port**s _outPorts_.

`	'sink' name=ID '{'
	'in:' inPorts+=Port+
	('out:' outPorts+=Port+)?
	'method:' code=CODE
	'}'`






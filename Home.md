# DSL for connecting pipes

This work was developed within the investigation scholarship at SPeCS.

## Introduction

Due to the need of simplifying code, a Domain Specific Language for connecting pipes more easily has been developed. This DSL allows the user to have a Java package ready to be run, having it added to your project, within only a few steps. Furthermore, this DSL generates the corresponding dot file.

The framework was developed in Eclipse, using [xtext](https://eclipse.org/Xtext/).

## How to use it

Pipes are **Component**s. A **Component** is one and only one of these: **Source**, a **Filter** or a **Sink**. It always contains a default method. This method is any sequence of characters between **/#** and **#/** that is going to be run just like it is written by the user.
Ex of a Component, source: 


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

**Note**: If any import in required to run the **method** you should add it as an **Import**. If any variable is required to run it, you should add it as a **Param**.

* **Source**: A component in which a sequence of transitions starts. It has a name, one or more output **Port**s _outPorts_, a default method, _code_, and may have one or more input **Port**s _inPorts_.

`	'source' name=ID '{'
	('in:' inPorts+=Port+)?
	'out:' outPorts+=Port+
	'method:' code=CODE
	'}'`

* **Filter**: A component that can be either the source or the target of a transition. It has a name, one or more input **Port**s _inPorts_, one or more output **Port**s _outPorts_, a default method and _code_.

`	'filter' name=ID '{'
	'in:' inPorts+=Port+
	'out:' outPorts+=Port+
	'method:' code=CODE
	'}'`

* **Sink**: A component in which a sequence of transitions finishes. It has a name, one or more input **Port**s _inPorts_, a default method and _code_ and it may have one or more output **Port**s _outPorts_.

`	'sink' name=ID '{'
	'in:' inPorts+=Port+
	('out:' outPorts+=Port+)?
	'method:' code=CODE
	'}'`



* **Port**: A port has a name and a type. 
`'port' '{' name=ID type=Anything '}'` where `Anything:
	(ID | INT | STRING | WS | '(' | ')' | ',' | '.' | '!' | '?' | '[' | ']' | '+' | '-' | '/' | '*' | '<' | '>' | ':' | '=' | '%')+
;`

* **Import**: Here you should write something to be imported to your classes. `Import:
  'import' name = Anything
;`

Ex:


	import java.util.HashMap

* **Param**: Here you should write a variable needed to your code. `Param:
	'param' '{' value=Anything '}'
;`

Ex:


	param {int a = 1}

* **Instance**: An instance is a declaration of one of your actual pipes. They must be of one and only one of the types of **Component** (**Sink** or **Filter** or **Source**) you have specified previously, have a name so you can refer to them later and, if you want to override the method you previously wrote for their Component, you should write it after the name. ` Instance:
	component=[Component] name=ID 
	(code=CODE)?;`

Ex (without override): 


	Avg filter1

Ex (with override):


	 Sort sort1 /#
	     boolean swapped = true;
	     int j = 0;
	     int tmp;
	     while (swapped) {
	         swapped = false;
	         j++;
	         for (int i = 0; i < sort_in1.length - j; i++) {
	             if (sort_in1[i] > sort_in1[i + 1]) {
	                 tmp = array[i];
	                 sort_in1[i] = sort_in1[i + 1];
	                 sort_in1[i + 1] = tmp;
	                 swapped = true;
	             }
	         }
	     }
	     sort_out1 = sort_in1;
	 #/


* **Transition**: Defines a connector between two **Components**. `'['source=[Instance]',' sourcePort=[Port]']''->' '['target=[Instance] ',' targetPort=[Port]']'`. You must choose **Instance** as source, _source_, with the corresponding output **Port**, _sourcePort_, and a target **Instance**, _target_, with the corresponding input **Port**, _targetPort_. This means that, after running the code at _source_ the value of _sourcePort_ will the copied to _targetPort_ just before _target_ runs its code.

Ex:


	[f1,file_out1]->[filter1,avg_in1]





## Configuring a new package

This is when you actually write your code. What you settle on your code is going to generate Java code: several Java classes in one package. This package has a default name _pipesgraph_, that you can change, giving a name to your configuration.

The order must be respected (_params_, _imports_, _components_, _instances_, _transitions_). Both _params_ and _imports_ are optional. The order inside _components_ is not important.


	
	config { /*optional_name_of_package*/

	//optionally define global variables needed in your blocks
		params { 
			param ...
		
			...
		}
	
	//optionally define imports needed in your blocks
		imports { 
			import ...
	
			...
		}
			
	//define your components
		components {
		
			source ...
		
			filter ...
			
			sink ...

			...
		}

	//instantiate your components
		instances {
			File f1

			...
		}
	
	//connect your pipes
		transitions {
			[f1,file_out1]->[filter1,avg_in1]

			...
		}

	}

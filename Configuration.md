## Configuring a new package

This is when you actually write your code. What you settle on your code is going to generate Java code: several Java classes in one package. This package has a default name _pipesgraph_, that you can change, giving a name to your configuration.


config { optional_name_of_package

	params { 
	param ...

		...
	}
		
	components {
		
	source ...
	}
	
	filter ...
	}
	
	sink ...
	}

		...
	}

	instances {
	File f1

		...
	}
	
	
	transitions {
	[f1,file_out1]->[filter1,avg_in1]

		...
	}

}

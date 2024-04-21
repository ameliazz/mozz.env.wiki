### Settings
|                	| Description                                                              	| Optional    	| Type          |
|----------------------	|--------------------------------------------------------------------------	|---------	|----------	|
| allowEnvSwitch       	| Enables the `switch()` function to switch environments at run time.      	| yes 	        | Boolean      	|
| allowUndefinedValues 	| Enables undefined values (if disabled, they result in a throw exception) 	| yes      	| Boolean      	|

### Environment reserved keys
|                 	| Description                                                      	| Optional 	| Type   	|
|-------------------	|------------------------------------------------------------------	|----------	|--------	|
| @mozz:dotenv      	| Defines the `.env` file to be read when the environment is used. 	| yes      	| String 	|
| @mozz:config_file 	| Sets the external settings file for Mozz to read.                	| yes      	| String 	|

### Environment value functions
|      	| Description                                   	| Usage                            	|
|------	|-----------------------------------------------	|----------------------------------	|
| $env 	| Used to get a value from the loaded env file. 	| $env('VARIABLE', fallbackValue?) 	|

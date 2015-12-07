### Summary
LACE is an acronym that stands for "Linear" "Action" "Command" "Execution". It's purpose is to streamline your development tasks. LACE makes use of modular code and can easily be extended to fit your needs. The file itself has no extension like a normal PHP file to make it easier to access initially. It's located in the root of the project files. 

**Usage**  
`php lace`  

![LACE](https://www.dropbox.com/s/s13dqbmjr03lpdk/lace.png?dl=1)  

### Commands  
`help` - _Prints out a list of commands available in LACE_  
`accessor` - _Generator for managing accessor models_  
`cli` - _Generator for managing LACE commands_  
`controller` - _Generator for managing controllers_  
`database` - _Interface to your database_  
`filter` - _Generator for creating new filters_  
`route` - _Generator for managing routes_  
`service` - _Generator for managing service models_  
`view` - _Generator for managing views_  

You can type a command with no arguments for instructions on how to use it. Also you can type a command followed by the argument help to display the same information. You may also type the command followed by an argument with no parameters to display help for that method.

### Extending LACE
All commands are classes under the namespace `SECC\Commands`. The class files are located in the `app/commands` directory. You may modify any existing commands at your discretion. Be aware that systems may not function properly if you modify these files. The recommended way to extend lace is to create a new command file. The easiest way to create a new command is with the `cli make:name` command within the LACE interface. This will create a new command file in the `app/commands` directory with boiler plate code generated for you and will also add the command to the commands container located in the `app/containers/commands.json` file. The command must be listed in this file in order to be available to the LACE interface.
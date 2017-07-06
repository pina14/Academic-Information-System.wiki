#  [Phase 1 Requirements](https://github.com/isel-leic-ls/1617-2-common/wiki/phase1)
## How the program works?
In the first phase, the program works by receiving an instruction passed in arguments, executing it and printing its result.
To validate the instruction, it’s created a tree data structure that represents all of the existing commands and an Iterator to iterate over the arguments.
When the iterator ends, the position in the tree where it ends represents a valid instruction so the command associated to that position is returned.
Once the command is settled, it’s executed and its result is later presented to output.
 
## Important Classes and Interfaces:
**[App](https://github.com/isel-leic-ls/1617-2-LI41D-G2/blob/be7e686084fbd9a2df0564eec35c204153f74ffd/src/main/java/pt/isel/ls/App.java):** Main class, where is found the “program”.   

**[Router](https://github.com/isel-leic-ls/1617-2-LI41D-G2/blob/be7e686084fbd9a2df0564eec35c204153f74ffd/src/main/java/pt/isel/ls/Router.java):** Auxiliary class that has a method to find the commands.  

**[Tools](https://github.com/isel-leic-ls/1617-2-LI41D-G2/blob/be7e686084fbd9a2df0564eec35c204153f74ffd/src/main/java/pt/isel/ls/Tools.java):** Auxiliary class to provide auxiliary methods and fields.  

**[Command](https://github.com/isel-leic-ls/1617-2-LI41D-G2/blob/be7e686084fbd9a2df0564eec35c204153f74ffd/src/main/java/pt/isel/ls/Commands/Command.java):** Interface containing the declaration of the method to perform an instruction.  

**[Result](https://github.com/isel-leic-ls/1617-2-LI41D-G2/blob/be7e686084fbd9a2df0564eec35c204153f74ffd/src/main/java/pt/isel/ls/Result/Result.java):** Interface containing the declaration of the method to print to the output.

## Important Data Structures:
**Tree:** Used to validate instructions and returning its command.  

**HashMap:** Used to contain parameters, the path parameters, and the columns names substitutes to data base columns.  

**Pair<String [], ArrayList <String []>>:** To represent a data base table, having the _String[]_ containing the columns names and the _ArrayList<String[]>_ containing the content.

## Essential Methods:
**CreateTree():** Creates a tree data structure that contains all the available commands.  

**Add():** Adds a new instruction to the tree representing the commands.  

**FilterParameters():** Filters to the correct form the parameters.  

**getCommand():** Runs through the tree to find the command.  

**getInfo():** Returns a _Pair<String[]_, _<Arraylist<String[]>>_ , the first containing the columns and the second containing the content of the result set.  

**showResult():** To a specific type of _Result_, prints it’s information to output.  

**execute():** To a specific type of _Command_, performs an instruction.  

## Testability:
Each command has one test, and it’s used an auxiliary data base that it’s empty, and for each test it’s inserted some temporary testable data. 
There is currently no officially supported process for passing environment variables into a runtime instance. A work-a-round does exist that allows the passing of Kernel Command Line arguments instead.
 ```
 runtime run --append <your env args> initrd
 ```
 To access this variable in your code user the following:
 ```
 const wholeString = __SYSCALL.getCommandLine();
 const arrayOfArguments = wholestring.split(' ');
 var argument = arrayOfArguments[i]; // where i is the index of your argument in the array
 ```


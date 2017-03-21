#Executable arguments

Format of the arguments:
`RLSimion.exe inputfile.simion.exp [-pipe=pipename] [-printIOfiles]`
The pipename should be given if we want to redirect the output to a named pipe (i.e. when launched remotely via a HerdAgent). The flag -printIOfiles prints in the standard output the inputs/outputs of a given experiment without actually running the experiment.
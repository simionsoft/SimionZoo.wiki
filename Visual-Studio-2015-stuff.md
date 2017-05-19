# Output directories

* Executable files and DLLs should be compiled inside _/bin_ or _/Debug_ depending on the configuration. x64 versions should be appended with _x64_.
* Intermediate files should all be within its own project folder to avoid messing with other projects' intermediate files: _"$(SolutionDir)tmp\$(ProjectName)\$(Configuration)\$(Platform)\"_.
* Static libraries should be compiled in either _"$(SolutionDir)bin\$(Platform)\"_ or _"$(SolutionDir)Debug\$(Platform)\"_, depending on the configuration (release or debug).

# Tests

* If a file needs to be loaded to run the test, set the working directory to _$(SolutionDir)/experiments_ and use relative paths
* Remember to set the appropriate test platform for the current configuration in: _Test\Test Settings\Default Processor Architecture_
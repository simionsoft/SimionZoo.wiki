Follow these steps to use SimionZoo:

1. Download the binaries from [here](../releases/latest). It includes both Windows and Linux binaries.

2. Install the herd agent in the machines you want to use to run the experiments (might be the same computer you use to design/monitor them):

  * `bin/HerdAgentInstaller.msi` (Windows x86/x64)
  * `bin/HerdAgentInstaller-linux.sh` (Linux x64)

> Mono must be installed in Linux to run .NET executables: `sudo apt install mono-devel`

3. Start designing/running experiments:

  * `bin/Badger.exe` (GUI application - currently only for Windows x86/x64)
  * `bin/Badger-Console.exe` (command line application for both Windows and Linux)



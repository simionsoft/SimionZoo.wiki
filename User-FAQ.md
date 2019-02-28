# Herd Agent
## How do I start/stop the service if it's not running?
- Windows: `Start->cmd (as Administrator) -> net start|stop herdagent`  
- Linux: `sudo /etc/init.d/herd-agent-daemon start|stop`

## What ports do I have to open for the agent to be reached?
- _Windows_: The installer should add the needed rules to bypass the Windows firewall. To install the agent, just right-click in Visual Studio on _Installers/Herd Agent installer project->install_
- _Linux_: No need to open any port. By default required ports are open.

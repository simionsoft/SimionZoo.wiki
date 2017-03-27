# Input

As for now, the Experiment Viewer (_MonitorWindowViewModel_) is given a list of experimental units, which are sent to the herd agents. These experimental units should be read directly from the batch file (as the Report Viewer does), see Issue #96.

# Functionality

The Experiment Monitor groups experimental units as jobs (groups of tasks consisting of command lines with arguments, input files and output files), sends them over to herd agents, monitors the progress and the messages the send back during execution via TCP/IP, and, when all the tasks in the job have finished, it receives the output files sent back by the herd agent.

# How it works

The list of available herd agents and pending experimental units are passed to an instance of _ExperimentQueueMonitorViewModel_. This object associates each experimental unit to a _MonitoredExperimentViewModel_, which basically is used to update its status in a list.

ExperimentQueueMonitorViewModel.runExperimentsAsync() groups experiments as batches, and assigns each of them to a herd agent. Before sending them, they are converted to _CJob_ objects in _ExperimentQueueMonitorViewModel.sendJobAndMonitor()_ (duplicate files are removed and some additional parameters are set such as the name of the pipe the herd agent should open to receive monitoring info from the tasks). This is repeated until there is no more experiments to run. All the experiments are monitored using async I/O.
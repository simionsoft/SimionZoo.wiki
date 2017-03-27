# Input

The Report Viewer reads all the forks, fork values and experimental units in an experiment batch. The batch file has references to the experiment files (simion.exp), from which the output log files can be retrieved. Each log file has an xml descriptor and a binary file. They are both described [[here|Simion log files]].

# Functionality

The hierarchical structure of the forks is displayed on the top left area. The user can then select on the bottom left area which data to display:

- Variables: which variables to read and show in the plots/stats. Their values can be taken from the last evaluation episode (_last_), the averages of all the evaluation episodes (_all_), or both (_both_)
- From: we can consider all the forks (*) or the selected ones only (Selection)
- Group by: we can right click on a fork if we want to group results. For example, we may want to group results in a _track_ using the fork _wind-speed_.
- Pick: if we are using groups, then we have to select one from each group. We can select the track with the Max/Min average value for a given variable.
- Limit to: if we only want to show the best/worst tracks, me may choose how many and how to sort them before taking the worst/best ones.
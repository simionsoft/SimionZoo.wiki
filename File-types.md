There are three main types of experiment files: experimental units, projects and batches. 

# Experimental units (simion.exp)
In this kind of files, all the configuration objects of a single experiment are saved as a hierarchy of nodes. Since they are experimental units, there will be no forked nodes. **This is the only type of input files accepted by _RLSimion_**. Example:

  `<RLSimion FileVersion="1.0.0.0">`
    `<RLSimion>`
        `<Log>`
          `<Log-Freq>0.25</Log-Freq>`
          `<Log-eval-episodes>true</Log-eval-episodes>`
          `<Log-training-episodes>false</Log-training-episodes>`
        `</Log>`
        `<World>`
          `<Num-Integration-Steps>1</Num-Integration-Steps>`
          `<Delta-T>0.00125</Delta-T>`
        `</World>`
        `...`
    `</RLSimion>`


# Projects (simion.proj)
We may save a set of experiments while we are editing them in the Editor tab for further editing. Each experiment may have several forks embedded within the parameter hierarchy (forked nodes that contain the different values given to the node). **This is the type of file saved from the _Editor_ tab**. Example:

`    <BADGER-PROJECT FileVersion="1.0.0.0">`
      `<EXPERIMENT Name="example1">`
        `<RLSimion FileVersion="1.0.0.0">`
          `<RLSimion>`
            `<Log>`
              `<Log-Freq>0.25</Log-Freq>`
              `<Log-eval-episodes>true</Log-eval-episodes>`
              `<Log-training-episodes>false</Log-training-episodes>`
            `</Log>`
            `...`
            `<FORKED-NODE Name="Time-Frequency" Alias="Time-Frequency">`
              `<FORK-VALUE Name="Value-0">`
                `<Time-Frequency>0.5</Time-Frequency>`
              `</FORK-VALUE>`
              `<FORK-VALUE Name="Value-1">`
                `<Time-Frequency>1</Time-Frequency>`
              `</FORK-VALUE>`
              `<FORK-VALUE Name="Value-2">`
                `<Time-Frequency>5</Time-Frequency>`
              `</FORK-VALUE>`
            `</FORKED-NODE>`
            `...`
       `</EXPERIMENT>`
       `<EXPERIMENT Name="example1">`
       `...`
       `</EXPERIMENT>`
     `</BADGER-PROJECT>`

# Batches (.simion.batch)
Before executing a set of experiments with potentially forked nodes can be run, all the fork values are combined to produce a set of experimental units without any forks. A batch is the result of this operation: a file with references to experimental units ready for execution. **Both the _Monitor_ and _Reports_ tabs take an experiment batch file as input because it is the file used in execution. The _Editor tab also saves a batch file after pressing the _Launch_ button and switching to the _Monitor_ tab**.

Inside the batch file, experimental units are organized by the source experiments. Also, although the experimental units contain no forks, the original fork hierarchy in each experiment is saved in the main batch file to allow fork-related analysis of the results. Furthermore, each experimental unit contains the sets of fork values that produced the specific experimental unit:

`    <EXPERIMENT-BATCH>`
      `<EXPERIMENT Name="uv-cacla-pid">`
        `<FORK Name="Initial-Value" Alias="Initial-Value">`
          `<FORK-VALUE Value="0.001"/>`
          `<FORK-VALUE Value="0.0025"/>`
          `<FORK-VALUE Value="0.005"/>`
        `</FORK>`
        `<FORK Name="Initial-Value" Alias="Noise-Width">`
          `<FORK-VALUE Value="0.01"/>`
          `<FORK-VALUE Value="0.025"/>`
          `<FORK-VALUE Value="0.05"/>`
        `</FORK>`
        `<EXPERIMENTAL-UNIT Name="uv-cacla-pid-0-0" Path="../experiments/e/uv-cacla-pid-0-0/uv-cacla-pid-0-0.simion.exp">`
          `<FORK Name="Initial-Value" Alias="Initial-Value">`
            `<FORK-VALUE Value="0.001"/>`
          `</FORK>`
          `<FORK Name="Initial-Value" Alias="Noise-Width">`
            `<FORK-VALUE Value="0.01"/>`
          `</FORK>`
        `</EXPERIMENTAL-UNIT>`
        `<EXPERIMENTAL-UNIT Name="uv-cacla-pid-1-0" Path="../experiments/e\uv-cacla-pid-1-0\uv-cacla-pid-1-0.simion.exp">`
          `<FORK Name="Initial-Value" Alias="Initial-Value">`
            `<FORK-VALUE Value="0.0025"/>`
          `</FORK>`
          `<FORK Name="Initial-Value" Alias="Noise-Width">`
            `<FORK-VALUE Value="0.01"/>`
          `</FORK>`
        `</EXPERIMENTAL-UNIT>`
        `...`
      `</EXPERIMENT>`
      `<EXPERIMENT Name="pitch-cacla">`
      `...`
      `</EXPERIMENT>`
    `</EXPERIMENT-BATCH>`

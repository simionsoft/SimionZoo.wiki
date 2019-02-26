<img src="https://i.imgur.com/1y4p7Jy.png" width="128">

Command-line version of Badger (currently it only features a subset of features).

Usage: `BadgerConsole.exe [-batch=<batchFilename>] [-clean] [-all] [-scan]`

  - _batch_: Specifies the batch file to be run/cleaned. Required unless _-scan_ is specified.
  - _clean_: Instead of running the batch, it cleans the folder removing all the log files. Requires _-batch_.
  - _all_: Executes all the experimental units, regardless of having already been run or not. Requires _-batch_.
  - _scan_: If specified, it only available agents and their properties.
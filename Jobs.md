A job represents a single game played between two opponents on one map. It is a named tuple with the following fields:
* command - The command to run the game. This does a number of things including unzipping code, making directories and running the actual python script.
* required_files - Files needed to run the command. This is currently empty as the code is transferred at the start separately, not individually per job.
* return_files - Files to be copied back to the tmp folder. This is generally the replay and log files.
* id - a string which contains the matchup information ($red vs $blue in $map)
* data - information about the red-team, blue-team and layout. Not clear entirely how this is used, given the information is already captured in the command and the id. Seems to largely be returned by the ClusterManager and used as an ID, perhaps worth changing.

Jobs are created by the pacman_contest_cluster script and passed to the ClusterManager for execution.
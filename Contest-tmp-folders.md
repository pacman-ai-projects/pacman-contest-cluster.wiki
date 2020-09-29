A key component of the cluster runner is the tmp folder. This is where the logs, replays, and teams go for any given tournament. 

We would like to expand this tmp folder to be a better history of what occurred, in particular by adding the contest metadata into that folder.
This should be a json file which captures:
* Layouts used in the tournament
* Teams participating in the tournament
* Matchups of teams in the tournament? (To help with team ordering and also staff vs round-robin)
* Hosts? Probably not - we don't care if we re-run in a different place. 

tmp folders are crucial for rerunning tournaments; matches without log files are rerun, others are left as is. 
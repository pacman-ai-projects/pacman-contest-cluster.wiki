
## Contests
Current arguments to ContestRunner:
* organizer
* teams_root
* staff_teams_vs_others_only
* include_staff_team
* staff_teams_dir
* compress_logs
* max_steps
* no_fixed_layouts
* fixed_layouts_file
* no_random_layouts
* team_names_file
* allow_non_registered_students
* ignore_file_name_format
* www_dir
* fixed_layout_seeds=[]
* random_seeds=[]
* stats_archive_dir=None
* logs_archive_dir=None
* replays_archive_dir=None
* upload_replays=False
* upload_logs=False 
* split=1


## Tmp folder
A key component of the cluster runner is the tmp folder. This is where the logs, replays, and teams go for any given tournament. 

We would like to expand this tmp folder to be a better history of what occurred, in particular by adding the contest metadata into that folder.
This should be a json file which captures:
* Layouts used in the tournament
* Teams participating in the tournament
* Matchups of teams in the tournament? (To help with team ordering and also staff vs round-robin)
* Hosts? Probably not - we don't care if we re-run in a different place. 

tmp folders are crucial for rerunning tournaments; matches without log files are rerun, others are left as is. 
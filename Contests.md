## Contests
Current arguments to ContestRunner only:
* organizer - the name of the person running the tournament. Used in generating the results html.
* staff_teams_vs_others_only - Binary flag to determine if round robin or bipartite tournament is run.
* include_staff_team - Binary flag to determine if staff teams are included in the tournament. Validation issue if this is false and previous is true.
* staff_teams_dir - the directory that contains all of the staff team submissions. Rename for consistency with teams_root
* compress_logs - Binary flag to determine if logs should be compressed or not.
* max_steps - The length in steps of each job (game). Used for running the games and display in html
* www_dir - Directory for html output to be placed.
* stats_archive_dir=None - Location of archive directory for tournament statistic files
* logs_archive_dir=None - Location of archive directory for tournament log files
* replays_archive_dir=None - Location of archive directory for tournament replay files
* upload_replays=False - Binary flag indicating that replays are uploaded to archive directory, not just copied
* upload_logs=False - Binary flag indicating that logs are uploaded to archive directory, not just copied

Current arguments to Contest only:
* no_fixed_layouts - Number of fixed layouts to be run in contest
* fixed_layouts_file - Location of zip file containing the fixed layouts
* no_random_layouts - Number of random layouts to be run in contest
* team_names_file - File that contains a list of team names (optional, otherwise zip/folder names are used)
* allow_non_registered_students - Binary flag that allows students in tournament that aren't in team_names_file. Potential validation issue if team_names_file missing
* ignore_file_name_format - Binary flag that allows student submissions that don't match the submission file name pattern
* fixed_layout_seeds=[] - List of specific fixed layouts to be used
* random_seeds=[] - List of specific random seeds to be used
* split=1 - Number of tournaments to run in this contest

Current arguments to Both:
* teams_root - the directory that contains all of the student team submissions. Used to identify which teams exist and get their code.

## Tmp folder
A key component of the cluster runner is the tmp folder. This is where the logs, replays, and teams go for any given tournament. 

We would like to expand this tmp folder to be a better history of what occurred, in particular by adding the contest metadata into that folder.
This should be a json file which captures:
* Layouts used in the tournament
* Teams participating in the tournament
* Matchups of teams in the tournament? (To help with team ordering and also staff vs round-robin)
* Hosts? Probably not - we don't care if we re-run in a different place. 

tmp folders are crucial for rerunning tournaments; matches without log files are rerun, others are left as is. 
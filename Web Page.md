A contest will leave JSON files with all stats, replays, and logs, from which a web page can be produced.

For example, to build web page in `www/` from stats, replays, and logs dirs:

```shell
$ python pacman_html_generator.py --organizer "Inter Uni RMIT-Mel Uni Contest" \
    --www-dir www/ \
    --stats-archive-dir stats-archive/  \
    --replays-archive-dir replays-archive/ \ 
    --logs-archive-dir logs-archive/
```

or if all stats, replays, and logs are within `www/` then just:

```shell
$ python pacman_html_generator.py --organizer "Inter Uni RMIT-Mel Uni Contest" --www-dir www/
```

**Observation:** If the stats file for a run has the `transfer.sh` URL for logs/replays, those will be used.

## Interactive Dashboard

As of 2020, the system includes a pretty visual dashboard that can display the results of the various contests carried out in an interactive manner. Students can select which teams to display, and compare selectively.

The dashboard will be served as a web-server, by default on port 8501.

See `/dashboard/` folder for more information how to set-it up and run the dashboard system.

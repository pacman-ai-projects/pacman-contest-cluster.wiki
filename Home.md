# Welcome to wiki of the Pacman Contest Cluster System!

## As of April 2025, we have moved and updated all this info into the README and other documenations files. No more wiki, will be disabled

This system runs a full Pacman Capture the Flag tournament among many teams using a _cluster of machines/CPUs_ (e.g., [Australia's NeCTAR](https://nectar.org.au/)).

The contest script takes a set of teams, a set of machine workers in a cluster, and a tournament configuration (which layouts and how many steps per game), and runs games concurrently (one per worker) for every pair of teams and layouts (round-robin type of tournament), and produces files and html web page with the results. With `n` teams playing on `k` layouts there will be `(n(n-1) / 2)k` games. To deal with too many teams, the script can play teams against staff team systems only and also split teams into random sub-contests and run them in sequence.

The system contains two main scripts:

1. ```pacman_contest_cluster.py``` is the main script to actually run a contest.
2. ```pacman_html_generator.py``` generates an HTML web page from existing data of already ran contests.

To see options available run:

```bash
$ python pacman_contest_cluster.py -h
```

A brief overview of some terminology:

* A _contest_ is a set of tournaments that are played sequentially.
* A _tournament_ is a set of games that are played between a variety of teams on a variety of maps. Tournaments can be _round-robin_, in which every team plays every other team (complete graph), or _staff-only_ in which the staff teams play every other team (complete bipartite graph).
* A _job_ is a single game played between two teams on a single map.

## Features

- Build `n` subcontests where teams are assigned randomly to one of them (`--split` option).
- Play teams only against staff teams.
- Runs multiple games at the same time by using a cluster of worker machines/CPUs.
  - option `--workers-file <json file>`
  - connection via ssh with tunneling support if needed.
- Able to use variable number of fixed layouts and randomly generated layouts.
  - options `--no-fixed-layouts` and `--no-random-layouts`
- Generate an HTML page with the contest result and full details, including links to replay files.
  - Ability to store replays and logs into [`https://transfer.sh`](https://transfer.sh) service to avoid filling local www space.
  - Ranking generation: 3 points per win; 1 point per tie. Failed games are loses. Ordered by: points first, no. of wins second, score points third.
- Handle latest submission per team, by sorting via timestamp recorded in file name.
- Can resume a partial ran contest or extend an existing contest.
- Save options into a JSON file `config.json` for future runs using `--build-config-file` option.

## Overview Of Marking Process

In a nutshell, the script follows the following steps:

1. Authenticates to all workers specified.
2. Collect all the teams.
    - If option `--ignore-file-name-format` is given, then it will simply collect the team names from the `<team-name>.zip` files.
    - Otherwise, it will assume a file name `s<team-name>_<timestamp>.zip`. 
3. Take `contest.zip`, `layouts.zip` (where some fixed layouts are stored), and the set of collected set of teams and:
    1. create a temporary full contest dir `contest-tmp`;
    2. zip it into `contest_and_teams.zip` file;
    3. transfer  `contest_and_teams.zip` to each available worker.
4. For each game:
    1. expand in `contest_and_teams.zip` to `/tmp/cluster_xxxxxxx`;
    2. run game;
    3. copy back log and replay to marking machine.
5. Produce stat files as JSON files (can be used to generate HTML pages).

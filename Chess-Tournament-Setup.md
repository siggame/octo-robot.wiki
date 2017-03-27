Complete "EZ Chess Setup" barring step 5.  If the regular scheduler is already running ("EZ Chess Setup" step 5), just throw a `Ctrl-c` at it.

When running a tournament, make sure each machine running a gladiator has a **unique** external IP address, else human clients will get borked.

To run a tournament:

1. Run `./bin/python masterblaster/scheduler_validating.py`  This will make sure the arena has the latest student code, then runs games with everyone to remove those who break.

1.5. If you want to prerun the AI vs. AI games, do `./bin/python masterblaster/scheduler_roundrobin.py`

2. Run the tournament with `./bin/python masterblaster/swissChessTourn.py`.  Use the `-h` flag to learn how to use it.

Scoreboards for during the tournament should become available at `<head node IP/URL>/mies/thunderdome/scoreboards` if everything is set up correctly.
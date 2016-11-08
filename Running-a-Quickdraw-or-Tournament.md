#Octo-Robot

1. Have Web Team turn off submissions
2. Stop the scheduler
3. Edit `autobuild_`<`quickdraw` or `tournament`>`.py` to have a unique tournament id
4. Run `autobuild_`<`quickdraw` or `tournament`>`.py`
5. Run `scheduler_tournament.py`
6. If you need a bracket for the bracket vis, edit `bracket_json_builder.py` to the unique tournament id used above and run it (you should probably pipe the output to a file)
7. Have the Web Team turn submissions back on and restart the regular scheduler
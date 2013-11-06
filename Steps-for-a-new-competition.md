## Head Node
# Update config files
* Change game name
* Update arena_ami and tournament_ami
* Ensure kick.sh file has appropriate environment variables

# Database
* Back up database pg_dumps
* Clear out thunderdome_X where X {clients, games, etc...}, removing the tables, can possibly be done via python manage.py clearsql or something of that variety. 
* Recreate tables


## Gladiators
* Create a new package, which includes, referee.py, the new server, fake_referee.py prep_for_bake.py 


## Amazon
* Update last semesters gladiator, apt-get update upgrade 
* Create new image from said gladiator for the upcoming competition 

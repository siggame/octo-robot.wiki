Steps:

1) Do steps 1-7 of "Setting up the Arena"

2) You need to set up the arena for the game you want, as well as telling it where to connect for clients

Create a new setting:

To do this run
```
./bin/production shell
```

This opens an interactive python shell with all the correct module imports and proper paths set.

run

```
from thunderdome.models import ArenaConfig
active_config = ArenaConfig.objects.get(active=True)
active_config.active = False 
active_config.save()

new_config = ArenaConfig()
new_config.config_name = "Chess"
new_config.game_name = "<game-slug>"
new_config.active = True

new_config.beanstalk_host = '<Head Node IP address>'
new_config.client_prefix = 'ssh://webserver@<IP address or URL where the website it running>'
new_config.api_url_template = 'http://<IP address or URL where the website it running>/api/repo/tags/'
```
The following are optional and should only be changed if needed (explanation for what they are in step 8 of "Setting up the Arena."
```
new_config.req_queue_length
new_config.client_port
new_config.web_client_port
new_config.api_port
```

3) Get some clients
   - All you need to do is obtain a user name and password from the website and enter them into the `arena/settings/secret_settings.py` file.

4) Start the beanstalkc

```
cd octo-robot/var/parts/beanstalkd/
make
./beanstalkd
```

   This will start the beanstalkc deamon process that will do all the message passing between the different processes, this will start the process in the background and shouldn't involve anything else. If there is some error message like port is already binded or something then you'll need to figure out which program is the port specified then proceed to stop it then restart the beanstalkd process.

5) Start the scheduler 

```
cd octo-robot
./bin/python masterblaster/scheduler_window_swiss.py
```

Afterwhich the scheduler will use a whole terminal so create a new one

6) Start the archiver

```
cd octo-robot
./bin/python masterblaster/smart_archiver.py
```

7) Setup the gladiators

```
cd octo-robot
./bin/python masterblaster/generate_gladiator_package.py Cerveau
```

Open `masterblaster/spinup_local_gladiator.py` and change `living_corders` to where you want to put the gladiator file.

```
./bin/python masterblaster/spinup_local_gladiator.py
```

Go to the now created gladiator and change `python gladiator.py 1` in `kick.sh` to `python gladiator.py <number of processing cores on gladiator machine / 2>`.

Copy the gladiator to where ever you will be running it and do `bash kick.sh` on each machine.  Your arena should now be playing games.
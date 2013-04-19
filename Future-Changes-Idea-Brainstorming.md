## 1. Smart workers/varying gladiator numbers

    a. Amazon EC2 gladiator instances have an idea of up coming workload.
        i. the gladiators adjust themselves
            start up and termination
            only start up
            only termination

    b. The arena head node knows what the workload is
        i. starts gladiators and terminates gladiators
        ii. only starts gladiators
        iii. only terminates gladiators

    c. The arena head node is notified of upcoming workload and prepares for it.
        Prepares: refer to part b.

## 2. More monitoring options
    a. Simplification
        1. what game gladiators are currently running, remove clutter on health page
        
         
    b. Addition
        1. have a tournament page, that when a tournament is run, shows all the matches in a tournament on its own page. maybe make it viewer friendly, but not necessary in the slightest.
    
    c. unknown category
        1. authenticate the ratings, ensure ratings don't exceed a limit.

## The depends category (the category where things depend on other things)
    One arena for multiple games 
       
       The Game model might need a game type attribute
       Depend on how the new server functions
          archiver might need to know what type of game was run by a gladiator
          certain gladiators might only be able to run certain games
          might need different beanstalk-tubes for each game type
          might want to show what game type a gladiator is running

## 3. How automated should the arena be?
    Can launch new gladiator instances when needed.
    Can have gladiators receive any/all updates if server/client team needs to be updated.
        server updating
            wallace's idea, when server gets push, post-receive hook, curls the arena into pulling the new server version, would then need to move replace all the gladiator package stuff
            if the new server structure is in its own git repo, like wisely was mentioning, have arena head node tell gladiators to git pull, along with updating its own package.
        client updating
            I'm not sure if there is anything that needs to be done for this

## 4. Better scheduler along with visualizing arena games for competitors 
    multiple tubes for each competitor
    maybe have the scheduler, schedule needy games (like before, but instead of random, by new client stats), such that it keeps each tube "filled"

## Multi threading 
    Should competitors be allowed to multithread
       This seems like an ok feature, but what rules would be needed.
    How to detect multithreading
    Should a multithreaded ai be able to versus a single threaded ai
    If a multithreaded ai is using up resources from the other ai what should be done?
        Maybe have a couple gladiators that specifically run multithreaded ais
        maybe stop the ai from using multithread
        

## More use of github
    Should definitely make sure pull requests are followed.

## Unit tests?
    Possible that unit tests can ensure that there is less errors, but might be hard to create.

## Modular-ability-ness-yaa...
    In case of some huge migration, have things be modular to reduce amount of potential links.
    Gladiators
       gladiators have credentials and super info, might not want to pass that around.
       if gladiator startup script has all info then any computer could be a gladiator? currently gladiators have keys to stop this.
    
       
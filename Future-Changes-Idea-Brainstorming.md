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
        1. what gladiators are currently running 
        
         
    b. Addition


## The depends category (the category where things depend on other things)
    One arena for multiple games 
       
       The Game model might need a game type attribute
       Depend on how the new server functions
          archiver might need to know what type of game was run by a gladiator
          certain gladiators might only be able to run certain games
          might need different beanstalk-tubes for each game type
          might want to show what game type a gladiator is running
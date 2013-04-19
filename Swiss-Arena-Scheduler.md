Method for biasing team parings in the arena.

## Basic Idea

Randomly seed Swiss Tournament.  Each round in a Swiss tournament, players are paired against opponents who have similar number of wins in the tournament, with no one repeating an opponent.  Stop the tournament when only one player is undefeated.  Reset win count and start again.

## Properties

If there are two players who beat everyone all the time (except each other), they will play each other once every log(N) games, where N is the number of teams.  If there is a player who beats everyone and a player who loses to everyone, they still play once every Nlog(N) games (random pairing at start of tournament).  While I can't prove it, I think in general you play the person closest to you in ranking every log(N) games.

## No Consideration of Certainty

In the current system if a team A beats C, D, and E 100% of the time, and loses to F, G, H, and I 100% of the time, they will be scheduled against all opponents equally.  Furthermore, if you beat everyone except A 100% of the time, and lose to A 100% of the time, you play all opponents evenly.

In Swiss, the bias is toward players who beat the same number of opponents as you.  This means the top players will play each other often, even if the outcome of their matching is highly predictable.  

## Quick Updating and No Degenerate Cases

Consider when a team pushes a new version of their AI.  In Swiss, in the very next tournament (starting at most log(N) games from now), the bias toward specific opponents will be corrected.

In certainty based scheduling, no such updating exists.  If before the push I lost to all teams 100% of the time except for team B, after the push I will still pretty much always play B. Assuming my skill did not change against B, I have to wait until I am probabilistically scheduled against each, which is happening at a very low percentage.  Furthermore, if I expand my uncertainty against many teams, each time I do it becomes less likely for me to play any other teams.

## Preventing Bottlenecks
Unlike other schedulers, it is possible for Swiss to become stuck waiting on games to finish in order to schedule new games.  To fix this potential problem consider the following.  Each time ref becomes bored (no games to play), start a new concurrent Swiss tournament.  Prioritize game completion based on when the Swiss tournament started.  This ensures you never get bored refs. 
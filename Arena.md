Arena
=====

During the 24 hour period between game introduction and tournament,
competitors can submit their AI-in-progress to the arena. AIs are paired
off and fought against each other in a sequence of matches. Competitors
receive the results of these matches, guiding them in their quest to
defeat their rivals. Since the same hardware is used in the arena and
tournament, submission to the arena also functions as a sanity check,
ensuring that code will compile and run at tournament time.

The arena system is distributed and mostly fault tolerant. Games run on
EC2 virtual machine instances called gladiators, with each gladiator
running both competitors, the game server, and a referee. A central
server also runs as an EC2 instance called masterblaster, hosting the
infrastructure necessary to keep gladiators busy running games. If a
gladiator becomes unresponsive or stops running games at any time, it
may be restarted without affecting the overall system. Masterblaster is
a single point of failure.

During the arena run, games are scheduled by first picking the
competitor who’s most recently scheduled game is the least recently
scheduled, with ties settled randomly. That competitor is then matched
up with whichever competitor they have played least recently. This
complicated by the fact that a competitor may not yet have submitted any
code, or it may be known that their current code is broken. To account
for this, only eligible competitors are checked by the arena scheduler,
with a preprocessing step determining which competitors are eligible.

# riker-alarm

A dead-man's switch for a home Mac mini: every 5 minutes this repo's workflow checks two timestamps the mini writes
and fails (which emails the owner) if the mini has gone quiet or a message to it has waited too long for an answer.

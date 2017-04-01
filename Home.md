Welcome to the pas wiki!

See the pas [[style guide]].

See the pas [[to do]].

# Milestones

### 3/31/17

After 2 or 3 part-time days of development, I am pleased with progress. There exists:

- a barebones command line client that will further testing.
- a barebones server on the other end to receive text-based commands.
- a multithreaded media discovery module.
- a test harness for decoding dozens of audio formats **and** playing audio through pulse.

Tomorrow I'll add my own threaded double buffering to bury latency induced by reading non-local files.

Welcome to the pas wiki!

See the pas [[style guide]].

See the pas [[to do]].

# Colophon

pas is being developed on an [odroid-XU4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G143452239825).

pas is being developed with an [audioengine D3](http://audioengineusa.com/Store/D3-24-Bit-DAC) DAC.

# Milestones

### 3/31/17

After 2 or 3 part-time days of development, I am pleased with progress. There exists:

- a barebones command line client that will further testing.
- a barebones server on the other end to receive text-based commands.
- a multithreaded media discovery module.
- a test harness for decoding dozens of audio formats **and** playing audio through pulse.

Tomorrow I'll add my own threaded double buffering to bury latency induced by reading non-local files.

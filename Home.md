Welcome to the pas wiki!

See the pas [[style guide]].

See the pas [[to do]].

# Colophon

pas is being developed on an [odroid-XU4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G143452239825).

![odroid UX4](http://www.hardkernel.com/main/_Files/prdt/2016/201606/G143452239825-1.jpg)

pas is being developed with an [audioengine D3](http://audioengineusa.com/Store/D3-24-Bit-DAC) DAC.

![D3](http://audioengineusa.com/core/media/media.nl?id=4184&c=1170289&h=6f1c26a61660f0112f96)

# Blog

### 4/2/17

I am extracting tags from media using ffprobe via pipe. The tags are going into a tag -> value map which will be persisted in the database.

I am choosing to defer crafting a strategy to economize on database size and instead will stuff everything from every track into the tracks table. I know full well that refactoring database connectivity can be a lot of work but:

1. It is possible that database size and design won't in the end be worth optimizing till hundreds of thousands of tracks inhabit the database.
2. This type of optimization isn't interesting at this time.

Next up:

Merging the tag extraction prototype into pas. Now... cleaning my office and taking out the recyclables.

### 4/1/17

No April Fool's joke - double buffered audio is possibly done (possible). At this moment, the test code is playing a flac version of The Doors "The End" in the background from over my network to my NAS. No gaps or other underruns noticed yet.

Next up is to shift back to the database code. I'm not yet populating the database with tracks after enumerating them. Enumeration will be asynchronous so that I might be able to see the number of tracks increase as media is discovered. This ought to be the first usage of the command line test client.

The next step after that is likely to be adding some dummy test play commands - perhaps sqlite has a random row select.... SO says:
`SELECT * FROM table ORDER BY RANDOM() LIMIT X`
should work.

update: Just ran 6 instances of pas at once on different flac's from the NAS. All of them rendered without hiccup. Very promising.

update: Found and fixed two bugs. First allowed the back buffer to be overwritten the first time through the play loop. Second, I did not account for the potential for data to arrive in non-multiple of six bytes (24 bit samples * 2 channels). Reading fewer bytes at a time allows the conversion to stay far ahead so all reads return the exact number of bytes requested.

Think I've done enough on this today. Finger tips hurt. With a bad back, all of this code is being written laying flat. Normal finger pad typing is difficult and most keys are struck with only one hand. Getting old sucks.

### 3/31/17

After 2 or 3 part-time days of development, I am pleased with progress. There exists:

- a barebones command line client that will further testing.
- a barebones server on the other end to receive text-based commands.
- a multithreaded media discovery module.
- a test harness for decoding dozens of audio formats **and** playing audio through pulse.

Tomorrow I'll add my own threaded double buffering to bury latency induced by reading non-local files.
